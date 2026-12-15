# Kustomize cheatsheet

> Customize plain Kubernetes YAML per environment **without templates**: a base plus
> overlays that patch it. Built into `kubectl` (`-k`), and used natively by Argo CD and Flux.

## Mental model

- **A `kustomization.yaml` lists resources and transformations.** Output = plain YAML.
- **Base + overlays:** `base/` holds what every environment shares; `overlays/staging`
  and `overlays/prod` reference the base and change only what differs.
- **Transformers** apply across everything: namespace, labels, name prefix, image tags.
- **Generators** create ConfigMaps/Secrets from files and add a **content hash** to the name.
  A changed config means a new name, which rolls the pods.
- **No logic:** no loops, no conditionals. When you need those, use Helm (or both: Helm for
  third-party charts, Kustomize for your own apps).

## Install & verify

```bash
kubectl version --client          # kubectl embeds kustomize
kustomize version                 # standalone: newer features first
kubectl kustomize overlays/prod   # render without applying
```

## Everyday commands

| Command | What it does |
|---|---|
| `kubectl kustomize <dir>` / `kustomize build <dir>` | Render to stdout |
| `kubectl apply -k <dir>` | Render and apply |
| `kubectl diff -k <dir>` | What would change in the cluster |
| `kubectl delete -k <dir>` | Delete what it renders |
| `kustomize build <dir> \| kubeconform -strict -summary` | Validate the output |
| `kustomize edit set image app=reg/app:1.2.3` | Bump an image (CI-friendly) |
| `kustomize edit add resource deploy.yaml` | Add a resource |
| `kustomize create --autodetect` | Generate a kustomization from the YAML in a folder |

## Layout

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── staging/
    │   ├── kustomization.yaml
    │   └── replicas.yaml
    └── prod/
        ├── kustomization.yaml
        └── resources.yaml
```

**base/kustomization.yaml**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs: {app.kubernetes.io/part-of: shop}
    includeSelectors: false      # don't touch immutable selectors
```

**overlays/prod/kustomization.yaml**
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: prod
resources:
  - ../../base
images:
  - name: registry.example.com/team/api        # the name used in the base
    newTag: 1.4.2                              # or: digest: sha256:…
replicas:
  - name: api
    count: 4
configMapGenerator:
  - name: api-config
    literals: [LOG_LEVEL=info]
    files: [config/app.yaml]
patches:
  - path: resources.yaml                       # strategic merge patch
  - target: {kind: Deployment, name: api}      # JSON 6902 patch
    patch: |-
      - op: replace
        path: /spec/template/spec/containers/0/imagePullPolicy
        value: IfNotPresent
```

**overlays/prod/resources.yaml** (strategic merge: only the fields you change)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: api}
spec:
  template:
    spec:
      containers:
        - name: app
          resources:
            limits: {memory: 512Mi}
```

## Recipes

**Bump an image in CI, GitOps-style**
```bash
cd k8s/overlays/staging
kustomize edit set image registry.example.com/team/api=registry.example.com/team/api@sha256:$DIGEST
git commit -am "deploy(api): staging → $DIGEST" && git push      # Argo CD/Flux applies it
```

**Patch many objects at once**
```yaml
patches:
  - target: {kind: Deployment, labelSelector: "app.kubernetes.io/part-of=shop"}
    patch: |-
      - op: add
        path: /spec/template/spec/enableServiceLinks
        value: false
```

**Generate a ConfigMap from a shared script outside the overlay**
Kustomize refuses files outside the kustomization root. Put the kustomization in a parent
folder that contains both, or use a component.

**Reusable optional features: components**
```yaml
# components/debug/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches: [{path: debug-env.yaml}]
# overlays/dev/kustomization.yaml
components: [../../components/debug]
```

**Helm chart inside Kustomize** (needs `--enable-helm`)
```yaml
helmCharts:
  - {name: redis, repo: https://charts.bitnami.com/bitnami, version: 20.1.0, releaseName: cache, valuesFile: redis-values.yaml}
```
```bash
kustomize build --enable-helm overlays/prod
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `security; file … is not in or below …` | File outside the kustomization root | Move the kustomization up, or copy the file in |
| Patch silently does nothing | Name/kind in the patch doesn't match | Render and grep; check `metadata.name` and `apiVersion` |
| `no matches for Id …` | Target not in resources | Check the `resources:` list / paths |
| Image not replaced | `images.name` ≠ the image name in the YAML (without the tag) | Match exactly, including registry |
| ConfigMap change doesn't roll pods | Generator hash disabled, or it's a plain resource | Use `configMapGenerator` (hash on) |
| `kubectl apply -f dir/` fails on `kustomization.yaml` | It's not a Kubernetes object | `kubectl apply -k dir/` |

## Security & best practices

- **Pin bases**: remote bases by tag or commit (`?ref=v1.2.0`), never a moving branch.
- **Don't generate real Secrets from files in Git.** Use SOPS (KSOPS), Sealed Secrets or External
  Secrets ([24-secrets-management.md](24-secrets-management.md)).
- **Render and scan the output in CI** (`kustomize build | checkov -f -` / kubeconform), not
  just the base.
- **Keep overlays small**: if an overlay rewrites half the base, the base is wrong.

## Gotchas

- `commonLabels` (deprecated) also edits **selectors**, which are immutable: changing it
  breaks existing Deployments. Use `labels:` with `includeSelectors: false`.
- `namespace:` overrides every namespaced object, including ones you meant elsewhere.
- kubectl's embedded kustomize lags the standalone binary: features can differ.
- Strategic-merge patches merge lists by key (`name` for containers): a typo in the container
  name **adds** a container.

# Helm cheatsheet

> The Kubernetes package manager: templated charts, versioned releases, one-command upgrades
> and rollbacks. The standard way to ship third-party software, and often your own apps.

## Mental model

- **Chart** = templates + `values.yaml` + `Chart.yaml` metadata. **Release** = a chart
  installed into a namespace under a name. **Revision** = each upgrade of a release.
- **Rendering = Go templates + values.** Values come from `values.yaml`, then `-f` files in
  order, then `--set` (last wins).
- **Helm stores release state in Secrets** in the release namespace (`sh.helm.release.v1.*`).
  That is what makes `rollback` and `history` work.
- **Helm 3+ has no server side (no Tiller)**: it uses your kubeconfig and RBAC.
- **Charts are distributed from repos or OCI registries** (`oci://…`), versioned with SemVer.

## Install & verify

```bash
helm version
source <(helm completion bash)
helm repo add bitnami https://charts.bitnami.com/bitnami && helm repo update
helm plugin install https://github.com/databus23/helm-diff      # highly recommended
```

## Everyday commands

### Releases
| Command | What it does |
|---|---|
| `helm upgrade --install api ./chart -n shop --create-namespace -f values-prod.yaml` | Install or upgrade (idempotent: use this in CI) |
| `… --atomic --timeout 5m` | Roll back automatically if it doesn't become ready |
| `… --wait` | Wait for resources to be ready |
| `helm list -A` | Releases in all namespaces |
| `helm status api -n shop` | Release state and notes |
| `helm history api -n shop` | Revisions |
| `helm rollback api 3 -n shop` | Back to revision 3 |
| `helm uninstall api -n shop` | Remove the release |
| `helm get values api -n shop [--all]` | Values used (user-supplied / computed) |
| `helm get manifest api -n shop` | What was actually applied |
| `helm diff upgrade api ./chart -f values-prod.yaml` | Preview changes (plugin) |

### Charts
| Command | What it does |
|---|---|
| `helm create mychart` | Scaffold a chart |
| `helm template api ./chart -f values.yaml` | Render locally (no cluster needed) |
| `helm template … --debug` | Render, showing errors with context |
| `helm lint ./chart --strict -f values-prod.yaml` | Lint |
| `helm show values bitnami/redis > redis-values.yaml` | A chart's default values |
| `helm search repo redis --versions` | Versions in added repos |
| `helm pull bitnami/redis --version 20.1.0 --untar` | Download a chart to inspect |
| `helm dependency update ./chart` | Fetch subcharts into `charts/` (+ `Chart.lock`) |
| `helm package ./chart` | Build `mychart-0.1.0.tgz` |
| `helm push mychart-0.1.0.tgz oci://registry.example.com/charts` | Publish to an OCI registry |
| `helm install x oci://registry.example.com/charts/mychart --version 0.1.0` | Install from OCI |

## Chart anatomy

```
mychart/
├── Chart.yaml          # name, version (chart), appVersion (app), dependencies
├── values.yaml         # defaults: document every key
├── values.schema.json  # optional: validate values (types, required)
├── templates/
│   ├── _helpers.tpl    # named templates: names, labels
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── networkpolicy.yaml
│   ├── NOTES.txt       # printed after install
│   └── tests/test-connection.yaml
└── .helmignore
```

**Template patterns you'll use constantly**
```yaml
metadata:
  name: {{ include "mychart.fullname" . }}
  labels: {{- include "mychart.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}   # roll on config change
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}{{ if .Values.image.digest }}@{{ .Values.image.digest }}{{ else }}:{{ .Values.image.tag | default .Chart.AppVersion }}{{ end }}"
          {{- with .Values.resources }}
          resources: {{- toYaml . | nindent 12 }}
          {{- end }}
          env:
            - name: DB_HOST
              value: {{ required "db.host is required" .Values.db.host | quote }}
      {{- if .Values.networkPolicy.enabled }}
      ...
      {{- end }}
```

| Function | Use |
|---|---|
| `default "x" .Values.y` | Fallback value |
| `required "msg" .Values.y` | Fail rendering if missing |
| `quote`, `toYaml`, `nindent N` | Safe strings, nested YAML, indentation |
| `include "name" .` | Call a named template (pipeable, unlike `template`) |
| `with`, `range`, `if/else` | Scope, loops, conditionals |
| `tpl .Values.x .` | Render a value that itself contains templates |
| `lookup "v1" "Secret" ns name` | Read live cluster objects (empty in `helm template`) |

## Recipes

**Per-environment values**
```bash
helm upgrade --install api ./chart -n staging -f values.yaml -f values-staging.yaml \
  --set image.digest="$DIGEST" --atomic --timeout 5m
```

**CI: lint, render, scan, then deploy**
```bash
helm lint ./chart --strict -f values-prod.yaml
helm template api ./chart -f values-prod.yaml > rendered.yaml
kubeconform -strict -summary rendered.yaml
checkov -f rendered.yaml --framework kubernetes      # or: checkov -d ./chart --framework helm
helm upgrade --install api ./chart -f values-prod.yaml --atomic
```

**Validate values with a schema** (`values.schema.json`)
```json
{"type": "object", "required": ["image"],
 "properties": {"replicaCount": {"type": "integer", "minimum": 1}}}
```

**Hooks: run a migration before an upgrade**
```yaml
metadata:
  annotations:
    "helm.sh/hook": pre-upgrade,pre-install
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
```

**Release stuck in `pending-upgrade`**
```bash
helm history api -n shop                 # find the last "deployed" revision
helm rollback api <rev> -n shop
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `another operation (install/upgrade/rollback) is in progress` | A previous run was interrupted | `helm rollback` to the last good revision |
| `cannot re-use a name that is still in use` | Release exists (maybe failed) | `helm upgrade --install`; or uninstall |
| `rendered manifests contain a resource that already exists` | Object created outside Helm | Delete it, or adopt it (labels `app.kubernetes.io/managed-by=Helm` + annotations `meta.helm.sh/release-name/-namespace`) |
| `nil pointer evaluating interface {}.x` | Missing nested value | Use `default`, `with`, or define it in `values.yaml` |
| YAML parse error after render | Indentation in templates | `helm template --debug`; use `nindent` |
| Upgrade succeeds but pods don't roll | Only a ConfigMap changed | `checksum/config` annotation |
| `UPGRADE FAILED: … field is immutable` | Selector/labels changed | Keep selectors stable; recreate if you must |

## Security & best practices

- **Pin chart versions** (`--version`, `Chart.lock`), and **verify provenance** where you can
  (`helm verify`, cosign for OCI charts).
- **Read third-party charts before installing**: `helm template` and scan. Defaults are often
  not hardened (root, no NetworkPolicy, no limits).
- **Never put secrets in `values.yaml` in Git.** Use External Secrets, SOPS
  (`helm-secrets`), or references to existing Secrets (`existingSecret:`).
- **Harden by default in your own charts**: securityContext, resources, NetworkPolicy
  enabled, `automountServiceAccountToken: false`; let values loosen, not tighten.
- **`--atomic` in CI** so a broken release rolls back by itself.
- **Release Secrets contain the full values**: whoever can read Secrets in the namespace can
  read your values.

## Gotchas

- `version` (the chart's) ≠ `appVersion` (the app's). Bump `version` on any chart change.
- `--set a.b=1,c=2` parses commas and types: use `--set-string` or `-f` for anything tricky.
- `helm template` can't see the cluster: `lookup` returns empty and capabilities are defaults.
- `helm uninstall` keeps PVCs from StatefulSets (good), and deletes everything else in the release.
- Values files merge **maps** but **replace lists** entirely.
- CRDs in `crds/` are installed once and **never upgraded** by Helm.

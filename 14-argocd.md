# Argo CD cheatsheet

> GitOps continuous delivery for Kubernetes: Argo CD watches Git and keeps clusters matching
> it. Deployments become pull requests; drift is detected and corrected.

## Mental model

- **Git is the source of truth.** An **Application** says "render *this path* at *this
  revision* of *this repo* and apply it to *this cluster/namespace*".
- **Sync status** (does the cluster match Git: `Synced` / `OutOfSync`) and **health status**
  (are resources working: `Healthy` / `Progressing` / `Degraded`) are two separate things.
- **Argo CD pulls**: CI never needs cluster credentials. CI builds and pushes the image,
  then commits the new tag/digest to the config repo.
- **Projects (AppProject)** limit which repos, clusters, namespaces and kinds an app may use:
  the multi-tenant guardrail.
- **ApplicationSet** generates many Applications from a template (per cluster, per folder,
  per PR).

## Install & verify

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
# (pin a version tag instead of "stable" for real installs, or use the Helm chart argo/argo-cd)
argocd admin initial-password -n argocd
kubectl -n argocd port-forward svc/argocd-server 8443:443
argocd login localhost:8443 --username admin --insecure   # local only; use real TLS otherwise
argocd account update-password
```

## Everyday commands

| Command | What it does |
|---|---|
| `argocd app list` | Apps with sync and health status |
| `argocd app get shop` | Details, resources, conditions |
| `argocd app diff shop` | Git vs live |
| `argocd app sync shop` | Sync now |
| `argocd app sync shop --resource apps:Deployment:api` | Sync one resource |
| `argocd app wait shop --health --sync --timeout 300` | Block until healthy (CI) |
| `argocd app history shop` | Deployed revisions |
| `argocd app rollback shop <id>` | Roll back (disables auto-sync until re-enabled) |
| `argocd app set shop --revision v1.4.2` | Point at another revision |
| `argocd app manifests shop` | Rendered manifests |
| `argocd app logs shop --kind Deployment --name api` | Logs of an app's pods |
| `argocd app terminate-op shop` | Stop a stuck sync |
| `argocd app delete shop` | Delete the app (cascades resources by default) |
| `argocd repo add https://github.com/org/config.git --username x --password <token>` | Register a private repo |
| `argocd cluster add <kube-context>` | Register another cluster |
| `argocd proj list` / `argocd proj get default` | Projects |

## An Application, declaratively (the way to do it)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: shop-staging
  namespace: argocd
  finalizers: [resources-finalizer.argocd.argoproj.io]   # delete resources with the app
spec:
  project: shop
  source:
    repoURL: https://github.com/org/shop-config.git
    targetRevision: main
    path: overlays/staging            # Kustomize detected automatically
    # helm:
    #   valueFiles: [values-staging.yaml]
  destination:
    server: https://kubernetes.default.svc
    namespace: shop-staging
  syncPolicy:
    automated:
      prune: true                     # delete what was removed from Git
      selfHeal: true                  # revert manual changes in the cluster
    syncOptions:
      - CreateNamespace=true
      - ServerSideApply=true
    retry:
      limit: 5
      backoff: {duration: 10s, factor: 2, maxDuration: 3m}
```

**App of apps / ApplicationSet per environment**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata: {name: shop, namespace: argocd}
spec:
  generators:
    - list:
        elements:
          - {env: staging, ns: shop-staging}
          - {env: prod,    ns: shop-prod}
  template:
    metadata: {name: 'shop-{{env}}'}
    spec:
      project: shop
      source: {repoURL: https://github.com/org/shop-config.git, targetRevision: main, path: 'overlays/{{env}}'}
      destination: {server: https://kubernetes.default.svc, namespace: '{{ns}}'}
      syncPolicy: {automated: {prune: true, selfHeal: true}}
```

## Recipes

**Order resources: sync waves and hooks**
```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "-1"          # lower waves first (DB before app)
---
metadata:
  annotations:
    argocd.argoproj.io/hook: PreSync            # e.g. a migration Job
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
```

**Ignore fields another controller owns (e.g. HPA replicas)**
```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers: [/spec/replicas]
```

**The CI → GitOps handoff**
```bash
# in CI, after pushing and signing the image:
git clone https://x-access-token:$TOKEN@github.com/org/shop-config.git && cd shop-config/overlays/staging
kustomize edit set image registry.example.com/team/api@sha256:$DIGEST
git commit -am "deploy(api): $DIGEST" && git push       # Argo CD syncs it
```
For promotion to prod, open a PR to the prod overlay instead of pushing.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Always `OutOfSync` | Server-side defaults/mutations differ from Git | `argocd app diff`; `ignoreDifferences`; `ServerSideApply=true` |
| `Progressing` forever | Resource never becomes healthy (probe, Pending) | `kubectl describe` the resource; custom health checks for CRDs |
| `ComparisonError: … repository not accessible` | Repo credentials / SSH known hosts | `argocd repo list`; re-add credentials |
| Sync fails on CRD-based resources | CRD not installed yet | Sync wave the CRDs first; `SkipDryRunOnMissingResource=true` |
| Manual change reverted | `selfHeal: true` (working as designed) | Change Git, not the cluster |
| App deleted but resources remain | No finalizer | Add `resources-finalizer.argocd.argoproj.io` |

## Security & best practices

- **Change the admin password, then disable the local admin** and use SSO (OIDC) with RBAC
  (`argocd-rbac-cm`).
- **AppProjects per team**: restrict `sourceRepos`, `destinations` and cluster-scoped kinds.
  Don't let everything live in `default`.
- **Repo credentials are read-only** deploy keys/tokens.
- **No plain Secrets in Git**: Sealed Secrets, SOPS (via a plugin) or External Secrets
  Operator.
- **Verify what you deploy**: signed commits (GnuPG keys in the project), signed images
  enforced by an admission policy (Kyverno/Sigstore policy-controller).
- **Don't expose the API/UI publicly** without SSO; keep it behind your ingress with TLS.
- **Promotion by PR** to prod paths with required reviews: that's your change management.

## Gotchas

- Rollback turns **off** auto-sync; re-enable it after fixing Git.
- `prune: true` deletes anything removed from Git, including a resource you moved to another
  path, unless both apps sync in the right order.
- Helm charts are **rendered by Argo CD** (`helm template`): Helm hooks become Argo hooks, and
  `helm list` shows nothing.
- Default reconciliation is every ~3 min; add a Git webhook for instant syncs.

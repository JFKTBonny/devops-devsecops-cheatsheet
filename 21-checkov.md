# Checkov cheatsheet: IaC scanning

> Policy-as-code scanner for infrastructure: Terraform, Kubernetes, Helm, Kustomize,
> Dockerfiles, CloudFormation, GitHub Actions and more. Over a thousand built-in checks
> (CIS, best practices), plus your own.

## Mental model

- **Checks have IDs**: `CKV_K8S_*` (Kubernetes), `CKV_DOCKER_*`, `CKV_AWS_*`, `CKV2_*`
  (graph checks across resources), `CKV_GHA_*`, `CKV_SECRET_*`.
- **Frameworks** select the parsers: `--framework dockerfile kubernetes helm terraform`.
  `-d` scans a directory, `-f` scans files.
- **Exit code 1 if any check fails**, unless `--soft-fail`. That is the gate.
- **Suppressions live next to the resource**, with a reason: inline comments for
  Terraform/Dockerfile, `checkov.io/skip<N>` annotations for Kubernetes.
- **A baseline** lets you adopt it on legacy code: fail only on *new* findings.

## Install & verify

```bash
pipx install checkov          # or: docker run --rm -v "$PWD:/src" -w /src bridgecrew/checkov -d .
checkov --version
checkov --list --framework kubernetes | head      # all checks for a framework
```

## Everyday commands

| Command | What it does |
|---|---|
| `checkov -d .` | Scan a directory, every framework detected |
| `checkov -d . --framework kubernetes dockerfile` | Only some frameworks |
| `checkov -f Dockerfile` / `-f deploy.yaml` | Specific files |
| `checkov -d . --compact --quiet` | Only failed checks, no code blocks (CI logs) |
| `checkov -d . --check CKV_K8S_20,CKV_K8S_28` | Run only these checks |
| `checkov -d . --skip-check CKV_K8S_43` | Skip a check globally (prefer inline skips) |
| `checkov -d . --skip-path tests/` | Skip paths |
| `checkov -d . --hard-fail-on HIGH --soft-fail-on LOW` | Severity-based gating (needs severity data) |
| `checkov -d . -o sarif --output-file-path reports/` | SARIF report (`cli`, `json`, `junitxml`, `cyclonedx`…) |
| `checkov -d . -o cli -o sarif --output-file-path console,reports/` | Console and file at once |
| `checkov -d . --create-baseline` | Write `.checkov.baseline` |
| `checkov -d . --baseline .checkov.baseline` | Fail only on findings not in the baseline |
| `checkov -d tf/ --download-external-modules true` | Resolve remote Terraform modules |
| `checkov -f tfplan.json --framework terraform_plan` | Scan a Terraform plan (resolved values) |
| `checkov -d . --external-checks-dir policies/` | Load custom checks |

## Suppressions, with a reason

**Kubernetes**: annotations on the object (`metadata.annotations`):
```yaml
metadata:
  annotations:
    checkov.io/skip1: CKV_K8S_21=Namespace is supplied by kustomize per environment
    checkov.io/skip2: CKV_K8S_43=Image tag set by the pipeline, signed with cosign
```

**Terraform**: inside the resource:
```hcl
resource "aws_s3_bucket" "public_site" {
  #checkov:skip=CKV_AWS_20:Public static website by design; no sensitive content
  bucket = "org-site"
}
```

**Dockerfile**: a comment:
```dockerfile
#checkov:skip=CKV_DOCKER_2:Healthcheck provided by the Kubernetes probes
```

## Kubernetes checks you'll meet most (and the fix)

| Check | Meaning | Fix |
|---|---|---|
| CKV_K8S_20 | Containers allow privilege escalation | `allowPrivilegeEscalation: false` |
| CKV_K8S_22 | Root filesystem writable | `readOnlyRootFilesystem: true` + `emptyDir` for writable paths |
| CKV_K8S_23 / 40 | May run as root / low UID | `runAsNonRoot: true`, `runAsUser: 10001` |
| CKV_K8S_28 / 37 | Capabilities not dropped | `capabilities: {drop: ["ALL"]}` |
| CKV_K8S_31 | No seccomp profile | `seccompProfile: {type: RuntimeDefault}` |
| CKV_K8S_8 / 9 | No liveness / readiness probe | Add probes |
| CKV_K8S_10–13 | No CPU/memory requests or limits | `resources:` |
| CKV_K8S_14 / 43 | Image tag `latest` / not by digest | Pin by digest (or skip with a reason if the pipeline sets it) |
| CKV_K8S_15 | `imagePullPolicy` not `Always` | `Always`, or digests + skip with a reason |
| CKV_K8S_21 | Default namespace | Set `namespace`, or skip if kustomize/`-n` sets it |
| CKV_K8S_35 | Secrets as env vars | Mount Secrets as files |
| CKV_K8S_38 | ServiceAccount token mounted | `automountServiceAccountToken: false` |

## Recipes

**Pipeline gate**
```bash
checkov -d . --framework dockerfile kubernetes helm terraform \
  --compact --quiet -o cli -o sarif --output-file-path console,reports/
```

**Scan what you actually deploy: rendered Helm/Kustomize**
```bash
helm template app ./chart -f values-prod.yaml > /tmp/rendered.yaml
checkov -f /tmp/rendered.yaml --framework kubernetes
kustomize build overlays/prod | checkov -f /dev/stdin --framework kubernetes   # or write to a file first
```

**A custom check in YAML** (`policies/require-team-label.yaml`)
```yaml
metadata:
  id: CKV2_CUSTOM_1
  name: Deployments must have a team label
  category: GENERAL_SECURITY
definition:
  cond_type: attribute
  resource_types: [Deployment]
  attribute: metadata.labels.team
  operator: exists
```
```bash
checkov -d k8s/ --external-checks-dir policies/
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Skip annotation ignored | Wrong place (pod template vs top-level metadata) or format | `checkov.io/skipN: CKV_ID=reason` on the object's own `metadata.annotations` |
| Helm chart not scanned | `helm` binary missing | Install helm, or scan the rendered output |
| Terraform modules not checked | Remote modules not downloaded | `--download-external-modules true` |
| Terraform variables not resolved | Static analysis of HCL | Scan the plan JSON (`terraform_plan` framework) or pass `--var-file` |
| Results differ between versions | New checks added | Pin the Checkov version in CI; upgrade deliberately |
| Too many findings on legacy code | Adoption | `--create-baseline` once, then `--baseline` |

## Security & best practices

- **Fix first, skip second.** A skip needs a reason someone else can verify, next to the code.
- **Scan rendered manifests** for Helm/Kustomize: values and patches change the result.
- **Gate in CI, and shift left** with a pre-commit hook (`checkov` has one) or IDE plugin.
- **Pin the version**: new releases add checks, which can turn a green build red without a
  code change. Upgrade on purpose.
- Combine with **admission control** (Kyverno/Gatekeeper/PSA) so what Checkov enforces in CI
  is also enforced in the cluster.

## Gotchas

- `--skip-check` on the command line hides the check **for everything**: prefer per-resource
  skips.
- `--soft-fail` makes the gate decorative: use only while adopting, with a deadline.
- Kustomize directories are detected and scanned as Kustomize, which needs `kustomize` or
  `kubectl` in the image.
- Graph checks (`CKV2_*`) consider relationships, so a finding can point at a resource you
  didn't touch.

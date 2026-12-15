# Trivy cheatsheet

> One scanner for most of the supply chain: OS and library vulnerabilities (SCA), secrets,
> IaC misconfigurations, licenses, SBOMs, container images and live Kubernetes clusters.

## Mental model

- **Targets**: `image`, `fs` (a project folder), `repo` (a Git URL), `config` (IaC only),
  `sbom`, `rootfs`, `k8s` (a cluster).
- **Scanners**: `vuln`, `secret`, `misconfig`, `license`, chosen with `--scanners`. The
  defaults differ per target (`image`/`fs`: vuln + secret).
- **A vulnerability DB is downloaded and cached** (`~/.cache/trivy`). In CI, cache it or use
  a mirror, or every run downloads it again.
- **Gate with `--exit-code 1 --severity HIGH,CRITICAL --ignore-unfixed`**: fail only on
  serious issues you can actually fix.
- **Accepted risks go in `.trivyignore`** (or a VEX document) with a reason and an expiry.

## Install & verify

```bash
trivy --version
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock -v ~/.cache/trivy:/root/.cache/trivy aquasec/trivy:<version> image app:1.0
```

## Everyday commands

| Command | What it does |
|---|---|
| `trivy image app:1.0` | Scan an image (OS packages + app dependencies + secrets) |
| `trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 app:1.0` | The CI gate |
| `trivy image --input app.tar` | Scan a saved image (no daemon needed) |
| `trivy image --pkg-types os app:1.0` | Only OS packages (`library` for app deps) |
| `trivy fs .` | Scan a project: lockfiles (npm, pip, go.mod, Maven…) + secrets |
| `trivy fs --scanners vuln,secret,misconfig .` | Everything for a folder |
| `trivy config .` | IaC misconfigurations (Dockerfile, Kubernetes, Helm, Terraform, CloudFormation) |
| `trivy config --severity HIGH,CRITICAL --exit-code 1 k8s/` | IaC gate |
| `trivy repo https://github.com/org/repo` | Scan a remote repo |
| `trivy k8s --report summary` | Scan the current cluster (workloads, configs, RBAC) |
| `trivy image --format cyclonedx --output sbom.json app:1.0` | Generate an SBOM |
| `trivy sbom sbom.json` | Scan an existing SBOM |
| `trivy image --scanners license --severity HIGH,CRITICAL app:1.0` | License compliance |
| `… --format sarif --output trivy.sarif` | SARIF (also `json`, `table`, `cyclonedx`, `spdx-json`, `template`) |
| `… --skip-dirs node_modules,tests` | Skip paths |
| `trivy clean --scan-cache` / `--vuln-db` | Clear caches |

## Recipes

**The pipeline: three Trivy stages**
```bash
# 1. SCA on the source, before building
trivy fs --scanners vuln,secret --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
  --format sarif --output reports/trivy-fs.sarif .
# 2. IaC
trivy config --severity HIGH,CRITICAL --exit-code 1 .
# 3. The built image, before pushing
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
  --format sarif --output reports/trivy-image.sarif "$IMAGE"
```

**Show everything, fail on what matters** (two passes, one DB download)
```bash
trivy image --format table "$IMAGE"                                     # full report, informational
trivy image --skip-db-update --severity CRITICAL --exit-code 1 "$IMAGE" # gate
```

**Accept a risk with a reason and an expiry** (`.trivyignore.yaml`)
```yaml
vulnerabilities:
  - id: CVE-2025-12345
    paths: ["usr/lib/libfoo.so"]
    statement: "Not reachable: we never call the affected parser. Owner: platform team."
    expired_at: 2027-03-31
```
```bash
trivy image --ignorefile .trivyignore.yaml "$IMAGE"
```

**Air-gapped / rate-limited CI: cache the DB**
```bash
export TRIVY_CACHE_DIR=/ci-cache/trivy
trivy image --download-db-only                        # once per day, in a scheduled job
trivy image --skip-db-update --skip-java-db-update "$IMAGE"
# or mirror: --db-repository registry.example.com/mirror/trivy-db
```

**Find which layer brought a vulnerable package**
```bash
trivy image --format json "$IMAGE" | jq -r '.Results[].Vulnerabilities[]? | select(.Severity=="CRITICAL") | "\(.PkgName) \(.InstalledVersion) → \(.FixedVersion) \(.Layer.DiffID)"'
docker history --no-trunc "$IMAGE"
```

## Reading results: what to do about a finding

| Situation | Action |
|---|---|
| Fixed version exists, OS package | Rebuild on a newer base image; or `apt-get upgrade` in the Dockerfile |
| Fixed version exists, library | Bump the dependency (lockfile), run tests |
| No fix yet (`--ignore-unfixed` hides it) | Track it; consider a different base (distroless, alpine) |
| Not exploitable in your context | `.trivyignore.yaml` with a statement + expiry, or a VEX document |
| Vulnerable tool only used at build time | Multi-stage build: keep it out of the runtime image |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `TOOMANYREQUESTS` downloading the DB | Registry rate limit (ghcr.io) | Cache the DB; `--db-repository` mirror |
| Slow first run | DB + Java DB download | Persist `TRIVY_CACHE_DIR` |
| Finds nothing in an app | No lockfile (`requirements.txt` without pins, no `package-lock.json`) | Commit lockfiles; scan the image (installed packages) |
| Different results locally vs CI | Different DB age | `trivy --version` shows the DB date; update both |
| `unable to inspect the image` | No daemon access | `--input image.tar`, or mount the socket, or scan from the registry |
| Misconfig scan flags things you've handled | Checks don't see context | Inline `# trivy:ignore:AVD-KSV-0014` with a reason, or `.trivyignore` |

## Security & best practices

- **Scan in three places**: source (PR), image (before push), registry/cluster (continuously,
  because new CVEs appear for old images).
- **Gate on fixable HIGH/CRITICAL**; report the rest; and set a rebuild cadence so base-image
  fixes actually arrive.
- **Every ignore has a statement, owner and expiry.** Review `.trivyignore` like code.
- **Generate and keep SBOMs** for every release, so you can answer "are we affected?" in
  minutes when the next big CVE lands.
- **Pin the Trivy version** in CI (there was a 2025 supply-chain incident around a scanner
  action: pin by digest/SHA).

## Gotchas

- `--ignore-unfixed` hides real risk: review the full report periodically.
- The default `image` scanners don't include `misconfig`: Dockerfile checks need
  `trivy config`.
- `trivy fs` reads lockfiles; it does **not** resolve unpinned dependency ranges.
- Severity comes from vendor/NVD data and can differ between distros for the same CVE.

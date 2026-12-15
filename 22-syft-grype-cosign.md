# Syft, Grype & Cosign cheatsheet: software supply chain

> **Syft** lists what's inside an artifact (SBOM). **Grype** matches that against known
> vulnerabilities. **Cosign** signs images and attestations, and verifies them before deploy.
> Together they answer: *what are we shipping, is it vulnerable, and is it really ours?*

## Mental model

- **SBOM (Software Bill of Materials)** = the full list of packages and versions in an image
  or project. Formats: **CycloneDX** and **SPDX** (both JSON).
- **Scan the SBOM, not just the image**: when a new CVE appears, re-scanning stored SBOMs
  tells you in seconds which releases are affected.
- **Sign the digest, never the tag.** A signature is stored in the registry next to the image
  (`sha256-<digest>.sig`).
- **Key-based** (you manage a key pair) vs **keyless** (an OIDC identity from CI is turned
  into a short-lived certificate by Fulcio, and logged in the Rekor transparency log).
- **Attestations** = signed statements *about* an image (its SBOM, its provenance, scan
  results). Admission controllers can require them.

## Install & verify

```bash
syft version; grype version; cosign version
```

## Syft: SBOM generation

| Command | What it does |
|---|---|
| `syft scan app:1.0` | Table of packages in a local image |
| `syft scan registry:reg.example.com/team/app@sha256:…` | Straight from a registry (no daemon) |
| `syft scan dir:. -o cyclonedx-json=sbom.cdx.json` | SBOM of a project folder |
| `syft scan app:1.0 -o spdx-json=sbom.spdx.json -o table` | Several outputs at once |
| `syft scan app:1.0 --scope all-layers` | Include packages deleted in later layers |
| `syft scan dir:. --exclude './tests/**'` | Exclude paths |
| `syft convert sbom.cdx.json -o spdx-json` | Convert formats |
| `syft attest --key cosign.key reg/app@sha256:…` | Generate and attach an SBOM attestation |

## Grype: vulnerabilities from images or SBOMs

| Command | What it does |
|---|---|
| `grype app:1.0` | Scan an image |
| `grype sbom:sbom.cdx.json` | Scan an SBOM (fast, no image needed) |
| `grype dir:.` | Scan a folder |
| `grype app:1.0 --fail-on high` | Exit non-zero on HIGH or worse (gate) |
| `grype app:1.0 --only-fixed` | Only vulnerabilities with a fix |
| `grype app:1.0 -o sarif > grype.sarif` | SARIF (`json`, `cyclonedx`, `table`) |
| `grype db status` / `grype db update` | Vulnerability DB state |

Ignore rules (`.grype.yaml`):
```yaml
ignore:
  - vulnerability: CVE-2025-12345
    reason: "Not reachable: parser never used. Review by 2027-03-31"
```

## Cosign: signing and verification

### Key-based
| Command | What it does |
|---|---|
| `cosign generate-key-pair` | `cosign.key` (encrypted with `COSIGN_PASSWORD`) + `cosign.pub` |
| `cosign generate-key-pair k8s://ci/cosign` | Store the key pair in a Kubernetes Secret |
| `cosign sign --yes --key cosign.key reg/app@sha256:<digest>` | Sign (non-interactive) |
| `cosign verify --key cosign.pub reg/app@sha256:<digest>` | Verify (exit 1 if invalid) |
| `cosign attest --yes --key cosign.key --type cyclonedx --predicate sbom.cdx.json reg/app@sha256:…` | Attach a signed SBOM |
| `cosign verify-attestation --key cosign.pub --type cyclonedx reg/app@sha256:…` | Verify the attestation |
| `cosign tree reg/app@sha256:…` | Show attached signatures/attestations/SBOMs |
| `cosign sign --yes --key cosign.key --tlog-upload=false …` | Private infra: skip the public Rekor log |
| `cosign sign-blob --yes --key cosign.key --bundle file.bundle file.tgz` | Sign a file (release artifact) |

### Keyless (OIDC, e.g. GitHub Actions)
```bash
cosign sign --yes reg/app@sha256:<digest>          # identity from the CI OIDC token
cosign verify reg/app@sha256:<digest> \
  --certificate-identity "https://github.com/org/repo/.github/workflows/release.yml@refs/heads/main" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```
Keyless verification is *who signed* (identity + issuer), not *which key*.

## Recipes

**Pipeline: build → scan → SBOM → push → sign → attest**
```bash
docker build -t "$IMAGE" .
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 "$IMAGE"
syft scan "$IMAGE" -o cyclonedx-json=reports/sbom.cdx.json
docker push "$IMAGE"
DIGEST_REF=$(docker inspect --format '{{index .RepoDigests 0}}' "$IMAGE")      # reg/app@sha256:…
cosign sign --yes --key env://COSIGN_KEY "$DIGEST_REF"                         # key from a CI secret
cosign attest --yes --key env://COSIGN_KEY --type cyclonedx --predicate reports/sbom.cdx.json "$DIGEST_REF"
```

**Verify before every deploy**
```bash
cosign verify --key cosign.pub "$DIGEST_REF" > /dev/null || { echo "unsigned image: refusing to deploy"; exit 1; }
kubectl set image deployment/app app="$DIGEST_REF"
```

**Enforce in the cluster** (Kyverno `verifyImages`)
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata: {name: verify-signatures}
spec:
  validationFailureAction: Enforce
  rules:
    - name: signed-by-ci
      match: {any: [{resources: {kinds: [Pod]}}]}
      verifyImages:
        - imageReferences: ["registry.example.com/team/*"]
          attestors:
            - entries:
                - keys:
                    publicKeys: |-
                      -----BEGIN PUBLIC KEY-----
                      …
                      -----END PUBLIC KEY-----
```

**"Are we affected by CVE-X?" across all releases**
```bash
for s in sboms/*.cdx.json; do grype "sbom:$s" -o json | jq -r --arg f "$s" '.matches[] | select(.vulnerability.id=="CVE-2026-0001") | $f'; done | sort -u
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `cosign sign` prompts and hangs in CI | Interactive confirmation for the tlog | `--yes`; set `COSIGN_PASSWORD` for encrypted keys |
| Signature "not found" on verify | Signed a different digest (the tag moved) | Always sign and verify `@sha256:` references |
| `UNAUTHORIZED` writing signatures | Registry login missing for cosign | `cosign login` or a docker login it can read |
| Keyless verify fails | Identity/issuer mismatch | Copy the exact identity from `cosign verify --output text` errors |
| Syft finds few packages | Static binary / distroless | Expected; Go binaries embed module info, which Syft reads |
| Grype vs Trivy disagree | Different DBs and matchers | Normal; pick one as the gate, use the other for a second opinion |

## Security & best practices

- **Sign in CI only, from a protected branch**: developers' laptops never hold the signing key.
  Prefer keyless (no key to steal) or a KMS key (`--key awskms://…`, `gcpkms://`, `hashivault://`).
- **Verify at deploy and at admission**: a signature nobody checks protects nothing.
- **Store SBOMs with each release** (as attestations and in an artifact store), and re-scan
  them on a schedule.
- **Aim for SLSA provenance** (build attestation: who built what, from which commit) on top of
  signatures.
- **Rotate keys with an overlap period**: verify with old + new during the transition.

## Gotchas

- Re-tagging an image keeps its digest, so signatures still apply. Rebuilding changes the
  digest, so it needs a new signature.
- `--tlog-upload=false` means no transparency log: verification must use
  `--insecure-ignore-tlog` and loses that guarantee.
- Registries that garbage-collect untagged manifests may delete `.sig`/`.att` objects:
  check your registry's retention policy.
- A signature proves origin, not safety: still scan.

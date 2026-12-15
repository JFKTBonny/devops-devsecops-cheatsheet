# Gitleaks cheatsheet: secrets scanning

> Finds hard-coded secrets (API keys, tokens, private keys, passwords) in Git history, files
> and staged changes. Run it first in every pipeline, and before every commit.

## Mental model

- **Rules are regexes plus keywords plus entropy** in a TOML config. The built-in rules cover
  hundreds of providers (AWS, GitHub, Slack, Stripe, private keys…).
- **Three targets** (v8.19+ commands): `gitleaks git` (commits/history), `gitleaks dir`
  (files on disk, no Git needed), `gitleaks stdin`.
- **A leaked secret in history is still leaked**, even if a later commit deletes it.
  Scanning history matters.
- **Every finding has a fingerprint** (`commit:file:rule:line`), which is what you put in
  `.gitleaksignore` to accept a known false positive.
- **Exit code 1 on findings** (configurable): that is what makes it a gate.

## Install & verify

```bash
gitleaks version                     # v8.x
docker run --rm -v "$PWD:/repo" zricethezav/gitleaks:latest git /repo   # pin a version tag in CI
```

## Everyday commands

| Command | What it does |
|---|---|
| `gitleaks git .` | Scan the whole history of the repo |
| `gitleaks git --log-opts="origin/main..HEAD" .` | Only commits not yet on main (fast PR scan) |
| `gitleaks git --log-opts="--all" .` | All branches and refs |
| `gitleaks git --staged .` | Only staged changes (pre-commit) |
| `gitleaks git --pre-commit .` | Uncommitted changes |
| `gitleaks dir .` | Files on disk (e.g. a build output or a non-Git folder) |
| `gitleaks dir path/to/file.env` | One file |
| `cat dump.txt \| gitleaks stdin` | Scan piped content |
| `… --redact` | Hide secret values in output and reports (**always in CI**) |
| `… -v` | Print each finding |
| `… --report-format sarif --report-path gitleaks.sarif` | SARIF for GitHub/Jenkins Warnings NG (`json`, `csv`, `junit` also) |
| `… --config .gitleaks.toml` | Custom config |
| `… --baseline-path gitleaks-baseline.json` | Report only findings not in the baseline |
| `… --exit-code 0` | Report without failing (adoption phase only) |
| `… --max-target-megabytes 5` | Skip big files |

## Configuration

```toml
# .gitleaks.toml
[extend]
useDefault = true                    # keep all built-in rules

[[rules]]
id = "internal-api-token"
description = "Internal API token"
regex = '''itk_[a-zA-Z0-9]{32}'''
keywords = ["itk_"]

[allowlist]
description = "Test fixtures and generated files"
paths = ['''(^|/)testdata/''', '''\.lock$''']
regexes = ['''EXAMPLE[_-]?KEY''']
```

**Accept a specific false positive** (`.gitleaksignore`, one fingerprint per line):
```
a1b2c3d4…:tests/fixtures/fake.pem:private-key:1
```
Or inline, on the line itself: `password = "not-a-secret"  # gitleaks:allow`

## Recipes

**Pipeline gate (Jenkins / any CI)**
```bash
gitleaks git --redact --no-banner --exit-code 1 \
  --report-format sarif --report-path reports/gitleaks.sarif .
```

**Pre-commit hook** (`.pre-commit-config.yaml`)
```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```
```bash
pre-commit install
```

**Adopting it on an old repo: baseline, then fix forward**
```bash
gitleaks git --redact --report-format json --report-path gitleaks-baseline.json . || true
# review the baseline: rotate anything real, then gate on NEW findings only:
gitleaks git --redact --baseline-path gitleaks-baseline.json .
```

**Scan an image's filesystem for baked-in secrets**
```bash
mkdir rootfs && docker export $(docker create app:1.0) | tar -x -C rootfs
gitleaks dir --redact rootfs
```

## When it finds a real secret

1. **Rotate/revoke it immediately.** Removing it from Git does not un-leak it.
2. Check the provider's logs for use of the credential.
3. Remove it from the code and load it from a secret store or CI credential.
4. Optionally rewrite history (`git filter-repo`), but only *after* rotating.
5. Add a rule if it was an internal format the defaults missed.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Finds nothing in CI | Shallow clone (`fetch-depth: 1`) | Fetch full history, or scan a commit range you have |
| `unknown command "detect"` | Old docs; v8.19+ renamed commands | `detect` → `git`/`dir`; `protect` → `git --staged` |
| Too many false positives in tests | Fixtures look like keys | Path allowlist for fixtures, `# gitleaks:allow` on single lines |
| Real secret not detected | Internal format with no rule | Add a custom `[[rules]]` entry |
| Slow on big repos | Full history every run | Scan `origin/main..HEAD` on PRs, full history nightly |

## Security & best practices

- **Always `--redact`** in CI so reports and logs don't re-leak the secret.
- **Layered defence:** pre-commit hook (developer), pipeline gate (every PR), GitHub push
  protection / scheduled full-history scans (organization).
- **Allowlists are code**: review them in PRs, with a comment explaining each entry.
- **Never "fix" a finding by adding it to the allowlist without rotating it** if it was ever
  real.
- Pair it with a second engine (TruffleHog, which can *verify* live credentials) for
  high-value repos.

## Gotchas

- A secret in a **deleted branch** may still be in the remote's reflog and forks.
- `.gitleaksignore` fingerprints contain the commit SHA, so rebasing changes them.
- Base64- or URL-encoded secrets are decoded only up to `--max-decode-depth`.
- Allowlisting by `paths` can hide a real secret someone later adds to that path.

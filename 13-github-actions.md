# GitHub Actions cheatsheet

> CI/CD that lives next to the code: YAML workflows triggered by repo events, run on hosted
> or self-hosted runners. Powerful, and an attack surface: harden it.

## Mental model

- **Workflow** (`.github/workflows/*.yml`) → **jobs** (run in parallel by default, each on a
  fresh runner) → **steps** (shell commands or reusable **actions**).
- **Triggers (`on:`)**: `push`, `pull_request`, `workflow_dispatch` (manual), `schedule`,
  `release`, `workflow_call` (reusable workflows).
- **`GITHUB_TOKEN`** is created per run; its permissions come from `permissions:`. Default
  them to read-only.
- **Contexts and expressions**: `${{ github.ref }}`, `${{ secrets.X }}`, `${{ needs.build.outputs.digest }}`.
- **Actions are third-party code running with your secrets.** Pin them by commit SHA.

## Install & verify

```bash
gh workflow list; gh run list -L 5
brew install act        # or download: run workflows locally (approximation)
actionlint              # lint workflow files: catches expression and shell errors
```

## A hardened CI workflow

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read                         # least privilege for every job by default
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    strategy:
      fail-fast: false
      matrix:
        python: ["3.12", "3.13"]
    steps:
      - uses: actions/checkout@<full-commit-sha>          # v4.x, pinned
        with: {persist-credentials: false}
      - uses: actions/setup-python@<full-commit-sha>
        with: {python-version: "${{ matrix.python }}", cache: pip}
      - run: pip install -r requirements-dev.txt
      - run: pytest --cov --cov-report=xml
      - uses: actions/upload-artifact@<full-commit-sha>
        if: always()
        with: {name: coverage-${{ matrix.python }}, path: coverage.xml}

  image:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      packages: write                    # push to GHCR
      id-token: write                    # OIDC: keyless cosign / cloud login
    steps:
      - uses: actions/checkout@<full-commit-sha>
      - uses: docker/login-action@<full-commit-sha>
        with: {registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}"}
      - id: build
        uses: docker/build-push-action@<full-commit-sha>
        with: {push: true, tags: "ghcr.io/${{ github.repository }}:${{ github.sha }}"}
      - uses: sigstore/cosign-installer@<full-commit-sha>
      - run: cosign sign --yes "ghcr.io/${{ github.repository }}@${{ steps.build.outputs.digest }}"
```

## Everyday syntax

| Snippet | What it does |
|---|---|
| `on: {push: {paths: ['services/api/**']}}` | Only when these paths change |
| `if: github.event_name == 'pull_request'` | Conditional job/step |
| `if: failure()` / `always()` / `success()` | Run on failure / always |
| `needs: [build, test]` | Job dependencies |
| `outputs: {digest: ${{ steps.build.outputs.digest }}}` | Pass data between jobs |
| `echo "name=value" >> "$GITHUB_OUTPUT"` | Set a step output |
| `echo "PATH_ADD=/x" >> "$GITHUB_ENV"` | Set env for later steps |
| `echo "### Summary" >> "$GITHUB_STEP_SUMMARY"` | Markdown on the run page |
| `environment: production` | Protected environment: approvals, scoped secrets |
| `services: {postgres: {image: postgres:18, ports: ['5432:5432']}}` | Sidecar containers for tests |
| `uses: ./.github/workflows/reusable.yml` + `secrets: inherit` | Call a reusable workflow |
| `actions/cache` with `key: ${{ hashFiles('**/package-lock.json') }}` | Dependency cache |

## Recipes

**Cloud login without static keys (OIDC → AWS)**
```yaml
permissions: {id-token: write, contents: read}
steps:
  - uses: aws-actions/configure-aws-credentials@<sha>
    with:
      role-to-assume: arn:aws:iam::<acct>:role/gha-deploy
      aws-region: eu-west-1
```
The IAM role trusts only `repo:<org>/<repo>:ref:refs/heads/main` (the `sub` claim).

**Security scans uploaded to the Security tab**
```yaml
permissions: {contents: read, security-events: write}
steps:
  - uses: aquasecurity/trivy-action@<sha>
    with: {scan-type: fs, format: sarif, output: trivy.sarif, severity: "HIGH,CRITICAL", exit-code: "1"}
  - uses: github/codeql-action/upload-sarif@<sha>
    if: always()
    with: {sarif_file: trivy.sarif}
```

**Manual deploy with an input**
```yaml
on:
  workflow_dispatch:
    inputs:
      env: {type: choice, options: [staging, production], required: true}
```
```bash
gh workflow run deploy.yml -f env=staging
```

**Debug a failing run**
```bash
gh run view <id> --log-failed
gh run rerun <id> --debug          # enables runner and step debug logging
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Resource not accessible by integration` | `GITHUB_TOKEN` lacks a permission | Add it in `permissions:` at job level |
| Secrets empty in PR from a fork | By design: fork PRs get no secrets | Don't need secrets for PR checks; never use `pull_request_target` to work around it carelessly |
| Workflow doesn't trigger | `paths`/`branches` filters, or triggered by `GITHUB_TOKEN` (no recursion) | Check filters; use a PAT/App token for chained workflows |
| `${{ }}` evaluates oddly | Expression typing (strings vs booleans) | `actionlint`; compare explicitly |
| Cache never restores | Key changes every run | Key on lockfile hash; add `restore-keys` |
| Job hangs | No `timeout-minutes` (default 6 h) | Always set `timeout-minutes` |

## Security & best practices

- **`permissions: contents: read` at the top**, and grant more per job only where needed.
- **Pin third-party actions by full commit SHA** (Dependabot can bump them). Tags can be moved.
- **Never interpolate untrusted input into `run:`** (`${{ github.event.pull_request.title }}`).
  That is script injection. Pass it through `env:` and quote `"$TITLE"`.
- **`pull_request_target` and `workflow_run` run with secrets on untrusted code**: avoid them,
  or never check out the PR head in them.
- **OIDC over long-lived cloud keys**; protected `environment`s with required reviewers for prod.
- **Self-hosted runners**: ephemeral, never for public repos, isolated network.
- **`persist-credentials: false`** on checkout unless a later step pushes.
- Enable **secret scanning + push protection**, **Dependabot**, and **CodeQL**.

## Gotchas

- Jobs don't share files: use artifacts or caches.
- `GITHUB_TOKEN` events don't trigger other workflows (loop protection).
- `schedule` runs on the default branch only, and can be delayed or skipped under load.
- Matrix jobs with `fail-fast: true` (the default) cancel siblings on the first failure.
- `actions/checkout` does a shallow clone (`fetch-depth: 1`): tools needing history (Sonar
  blame, gitleaks over history, versioning) need `fetch-depth: 0`.

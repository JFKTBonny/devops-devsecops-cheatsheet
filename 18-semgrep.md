# Semgrep cheatsheet: SAST

> Fast, rule-based static analysis for 30+ languages. Finds injection, insecure crypto,
> hard-coded secrets, dangerous APIs and your own team-specific bad patterns, in seconds.

## Mental model

- **Rules look like the code they match**, with metavariables (`$X`) and `...`. Simpler than
  regex-based linters, and they understand syntax.
- **Rulesets (registry configs)** like `p/ci`, `p/owasp-top-ten`, `p/python`, `p/secrets`, or
  `auto` (picks by language). Your own rules live in YAML in the repo.
- **Severity = ERROR / WARNING / INFO.** Gate on what's high-confidence; review the rest.
- **The open-source engine is single-file analysis.** Cross-file/taint and supply-chain
  features are in the commercial platform. OSS is still excellent for a CI gate.
- **`--error`** makes findings exit non-zero: that's the gate.

## Install & verify

```bash
pipx install semgrep         # or: docker run --rm -v "$PWD:/src" semgrep/semgrep semgrep scan …
semgrep --version
```

## Everyday commands

| Command | What it does |
|---|---|
| `semgrep scan --config auto` | Recommended rules for the languages detected |
| `semgrep scan --config p/ci --error` | CI ruleset, fail on findings |
| `semgrep scan --config p/owasp-top-ten --config p/secrets` | Several rulesets |
| `semgrep scan --config .semgrep/` | Your own rules |
| `… --severity ERROR` | Only ERROR-level rules (repeat the flag for more levels) |
| `… --sarif --output semgrep.sarif` | SARIF report (also `--json`) |
| `… --exclude 'tests/' --exclude '*.min.js'` | Skip paths (also `.semgrepignore`) |
| `… --exclude-rule <rule-id>` | Skip one rule |
| `… --baseline-commit origin/main` | Only findings introduced since that commit |
| `… --metrics off` | No telemetry (needed with some local configs) |
| `semgrep --test .semgrep/` | Run tests for your custom rules |
| `semgrep scan --config r.yaml --dryrun --autofix` | Preview autofixes |

## Writing a rule

```yaml
# .semgrep/no-shell-true.yaml
rules:
  - id: subprocess-shell-true
    languages: [python]
    severity: ERROR
    message: >-
      subprocess with shell=True and a non-literal command allows command injection.
      Pass a list of arguments instead.
    patterns:
      - pattern: subprocess.$FUNC($CMD, ..., shell=True, ...)
      - pattern-not: subprocess.$FUNC("...", ..., shell=True, ...)
    metadata:
      cwe: ["CWE-78: OS Command Injection"]
      owasp: ["A03:2021 - Injection"]
```

| Operator | Meaning |
|---|---|
| `pattern` | Match this |
| `patterns` | All must match (AND) |
| `pattern-either` | Any matches (OR) |
| `pattern-not` | Exclude matches |
| `pattern-inside` / `pattern-not-inside` | Only within / outside a context |
| `metavariable-regex` | Constrain `$X` with a regex |
| `fix:` | Autofix replacement |

**Test your rule**: annotate an example file next to it:
```python
# ruleid: subprocess-shell-true
subprocess.run(user_cmd, shell=True)
# ok: subprocess-shell-true
subprocess.run(["ls", "-l"])
```

## Recipes

**CI gate (fail on ERROR, report everything)**
```bash
semgrep scan --config p/ci --config .semgrep/ --metrics off \
  --sarif --output reports/semgrep.sarif \
  --severity ERROR --error
```

**PRs: only new findings**
```bash
git fetch origin main
semgrep scan --config p/ci --baseline-commit "$(git merge-base origin/main HEAD)" --error
```

**Suppress a reviewed false positive, with a reason**
```python
requests.get(url, verify=False)  # nosemgrep: python.requests.security.disabled-cert-validation -- internal test stub only
```

**Language-specific companions** (run alongside Semgrep)

| Language | Tool | Command |
|---|---|---|
| Python | Bandit | `bandit -r src -ll -f sarif -o bandit.sarif` |
| Go | gosec | `gosec -fmt sarif -out gosec.sarif ./...` |
| JavaScript/TS | eslint-plugin-security | `npx eslint .` |
| Java | SpotBugs + FindSecBugs | via Maven/Gradle plugin |
| C# | Security Code Scan / Roslyn analyzers | `dotnet build -warnaserror` |

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Too noisy | Broad ruleset (`auto`, all of `p/…`) | Start with `p/ci`; gate on ERROR; tune with `--exclude-rule` |
| Registry configs fail offline | `p/…` downloads rules at run time | Vendor rule YAML files into the repo (`--config .semgrep/`), or allow egress to semgrep.dev |
| Generated/minified files flagged | Not excluded | `.semgrepignore` (gitignore syntax) |
| Finding inside a test fixture | Tests contain intentionally bad code | Exclude test paths for those rules |
| Rule doesn't match | Pattern too specific | `semgrep --config r.yaml --debug`; try the Playground |

## Security & best practices

- **Gate on high-confidence ERROR rules from day one; report the rest** and burn the
  backlog down.
- **Every `nosemgrep` has the rule ID and a reason**: review them in PRs.
- **Encode your incidents as rules**: once a bug class has hit you, write a rule so it never
  merges again.
- **Pin rules** for reproducible results (vendored YAML or a fixed registry version).
- SAST complements, not replaces: SCA ([20-trivy.md](20-trivy.md)), DAST
  ([23-owasp-zap.md](23-owasp-zap.md)) and code review.

## Gotchas

- `--severity` filters which **rules run**, so findings from other severities simply don't appear.
- `--config auto` sends metrics by default and needs network access.
- `nosemgrep` without a rule ID silences **all** rules on that line.
- OSS Semgrep doesn't follow data across files: a tainted value passed through a helper in
  another file isn't caught.

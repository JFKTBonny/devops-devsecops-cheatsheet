# OWASP ZAP cheatsheet: DAST

> Dynamic application security testing: ZAP attacks the **running** app over HTTP the way
> an attacker would, finding missing headers, XSS, injection, insecure cookies and
> misconfigurations that static tools can't see.

## Mental model

- **Black-box, against a deployed environment** (staging, an ephemeral review app), never
  production unless explicitly authorized.
- **Spider/crawl → passive scan → active scan.** Passive only *observes* responses (safe,
  fast). Active *sends attacks* (slower; it can create data and break things).
- **Three packaged scans** in the Docker image:

  | Scan | What it does | Typical use |
  |---|---|---|
  | `zap-baseline.py` | Spider + **passive** only, a few minutes | Every pipeline run |
  | `zap-full-scan.py` | Spider + **active** attack | Nightly / pre-release, on staging |
  | `zap-api-scan.py` | Driven by an OpenAPI/GraphQL/SOAP definition | APIs (SPAs and JSON backends) |

- **Exit codes**: `0` pass, `1` at least one FAIL, `2` at least one WARN (and no FAIL),
  `3` other error. The rules file decides which alerts are FAIL, WARN or IGNORE.
- **Authentication is the hard part**: without it you scan the login page only.

## Install & verify

```bash
docker pull zaproxy/zap-stable          # pin a version tag in CI
docker run --rm zaproxy/zap-stable zap-baseline.py -h
```

## Everyday commands

| Command | What it does |
|---|---|
| `docker run --rm -v "$PWD:/zap/wrk:rw" zaproxy/zap-stable zap-baseline.py -t https://staging.example.com -r report.html` | Baseline scan, HTML report |
| `… zap-baseline.py -t URL -J report.json -w report.md -x report.xml` | JSON / Markdown / XML reports |
| `… zap-baseline.py -t URL -m 5` | Spider for up to 5 minutes |
| `… zap-baseline.py -t URL -a` | Include the AJAX spider (JavaScript apps) |
| `… zap-baseline.py -t URL -g gen.conf` | Generate a rules file with every rule at WARN |
| `… zap-baseline.py -t URL -c rules.conf` | Use your rules file (FAIL/WARN/IGNORE per rule) |
| `… zap-baseline.py -t URL -I` | Don't fail on warnings (exit 0 unless FAIL) |
| `… zap-full-scan.py -t URL -r full.html` | Active scan **⚠** (staging only) |
| `… zap-api-scan.py -t https://staging/openapi.json -f openapi -r api.html` | API scan from OpenAPI |
| `… -z "-config replacer.full_list(0).matchstr=Authorization …"` | Pass ZAP options (e.g. inject an auth header) |

## Rules file

`gen.conf` → edit → `rules.conf`. Format: `<rule-id>\t<ACTION>\t(<name>)`:
```
10020	FAIL	(Missing Anti-clickjacking Header)
10021	FAIL	(X-Content-Type-Options Header Missing)
10038	FAIL	(Content Security Policy Header Not Set)
10054	WARN	(Cookie without SameSite Attribute)
10096	IGNORE	(Timestamp Disclosure - Unix)
```
Commit it next to the pipeline, with a comment for every IGNORE.

## Recipes

**Pipeline stage: baseline on staging, fail on FAIL rules**
```bash
mkdir -p reports && chmod 777 reports            # the container runs as user zap (uid 1000)
docker run --rm -v "$PWD/reports:/zap/wrk:rw" zaproxy/zap-stable \
  zap-baseline.py -t "$STAGING_URL" -c rules.conf -I \
  -r zap.html -J zap.json
```

**Scan with authentication: inject a header for every request**
```bash
docker run --rm -v "$PWD:/zap/wrk:rw" zaproxy/zap-stable zap-api-scan.py \
  -t "$STAGING_URL/openapi.json" -f openapi -r api.html \
  -z "-config replacer.full_list(0).description=auth \
      -config replacer.full_list(0).enabled=true \
      -config replacer.full_list(0).matchtype=REQ_HEADER \
      -config replacer.full_list(0).matchstr=Authorization \
      -config replacer.full_list(0).replacement=Bearer\ $TOKEN"
```
For form logins and multi-step flows, use the **Automation Framework** (`zap.sh -cmd -autorun plan.yaml`) with an authentication context.

**Reach a service on the CI host / a kind port-forward**
```bash
docker run --rm --network host -v "$PWD:/zap/wrk:rw" zaproxy/zap-stable zap-baseline.py -t http://127.0.0.1:8085
```

## Common findings and fixes

| Alert | Fix |
|---|---|
| Content Security Policy not set | Add a CSP header (start with `default-src 'self'`) |
| Missing anti-clickjacking header | `Content-Security-Policy: frame-ancestors 'none'` (or `X-Frame-Options: DENY`) |
| X-Content-Type-Options missing | `X-Content-Type-Options: nosniff` |
| Strict-Transport-Security not set | `Strict-Transport-Security: max-age=31536000; includeSubDomains` (HTTPS only) |
| Cookie without Secure / HttpOnly / SameSite | Set all three on session cookies |
| Server leaks version (`Server`, `X-Powered-By`) | Remove the headers (`app.disable('x-powered-by')`, `server_tokens off`) |
| Application error disclosure | Generic error pages; no stack traces in responses |

Express apps: `helmet()` covers most headers; nginx: `add_header … always;` in the server block.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Report almost empty | Spider found no links (SPA, API, auth wall) | `-a` (AJAX spider), API scan with OpenAPI, authenticate |
| `Permission denied` writing reports | Volume not writable by uid 1000 | `chmod 777` the output dir, or `-u $(id -u)` |
| Can't reach target | Container network vs host | `--network host`, or a reachable hostname |
| Build fails on WARN | Exit code 2 | `-I` to fail only on FAIL rules |
| Active scan breaks staging data | It submits forms and fuzzes inputs | Use a dedicated, resettable environment |
| Scan too slow | Large site, full scan | Limit with `-m`, scope contexts, or use the baseline in PRs |

## Security & best practices

- **Only scan what you own and are authorized to test.** Active scanning is an attack.
- **Baseline on every deploy to staging, full/API scan nightly**, with findings going to the
  same tracker as SAST/SCA.
- **Rules file in version control**: every IGNORE has a reason.
- **Authenticated scanning** for anything behind a login, with a dedicated test user.
- **Fix headers centrally** (reverse proxy or middleware), so every app gets them.

## Gotchas

- Exit code 2 (warnings) is non-zero: CI treats it as failure unless you use `-I`.
- `zap-baseline.py` never attacks: a clean baseline does **not** mean "no SQL injection".
- Rate limiters and WAFs in staging can block ZAP: allowlist the scanner or expect gaps.
- ZAP follows links off-scope if allowed: set contexts to avoid scanning third parties.

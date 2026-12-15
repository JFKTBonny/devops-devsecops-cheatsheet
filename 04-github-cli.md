# GitHub CLI (`gh`) cheatsheet

> Pull requests, workflow runs, issues, releases and the full GitHub API from the terminal.
> Ideal for scripting repo hygiene and debugging CI without a browser.

## Mental model

- **`gh` works on the repo of the current directory**; use `-R owner/repo` for another one.
- **High-level commands** (`gh pr`, `gh run`, `gh release`) cover daily work; **`gh api`**
  reaches everything else (REST and GraphQL), already authenticated.
- **`--json` + `--jq`** turn any listing into script-ready data.
- **Auth is a token**, stored by `gh auth login`. In CI, `GH_TOKEN` is used instead.

## Install & verify

```bash
gh --version
gh auth login                    # browser or token; choose SSH or HTTPS for git
gh auth status                   # which account, which scopes
gh auth refresh -s admin:repo_hook   # add a scope later
```

## Everyday commands

### Pull requests
| Command | What it does |
|---|---|
| `gh pr create --base develop --fill` | PR from current branch, title/body from commits |
| `gh pr create --draft --title "…" --body-file pr.md` | Draft PR from a file |
| `gh pr list --state open --author @me` | My open PRs |
| `gh pr status` | PRs relevant to you and the current branch |
| `gh pr view 12 --web` | Open in browser |
| `gh pr diff 12` | The diff in the terminal |
| `gh pr checkout 12` | Check out someone's PR locally |
| `gh pr checks 12 --watch` | Follow CI checks until they finish |
| `gh pr review 12 --approve` / `--request-changes -b "…"` | Review |
| `gh pr comment 12 -b "…"` | Comment |
| `gh pr merge 12 --squash --delete-branch` | Merge (respects branch protection) |
| `gh pr ready 12` | Mark draft as ready |

### Actions runs
| Command | What it does |
|---|---|
| `gh run list -L 10` | Recent workflow runs |
| `gh run watch` | Follow the latest run live |
| `gh run view <id> --log-failed` | Only the logs of failed steps |
| `gh run rerun <id> --failed` | Re-run failed jobs |
| `gh workflow run deploy.yml -f env=staging` | Trigger `workflow_dispatch` with inputs |
| `gh run download <id> -n report` | Download an artifact |

### Repo, issues, releases, secrets
| Command | What it does |
|---|---|
| `gh repo clone owner/repo` | Clone |
| `gh repo view --web` | Open the repo |
| `gh issue create -t "…" -b "…" -l bug` | New issue |
| `gh issue list -l bug -s open` | Filter issues |
| `gh release create v1.2.0 --generate-notes dist/*` | Release with auto notes and assets |
| `gh secret set REGISTRY_TOKEN < token.txt` | Set an Actions secret (from stdin, not argv) |
| `gh secret list` | List secret names |
| `gh variable set ENV -b staging` | Set an Actions variable |

### The API
| Command | What it does |
|---|---|
| `gh api repos/{owner}/{repo}` | REST GET; `{owner}/{repo}` filled from cwd |
| `gh api repos/{owner}/{repo}/hooks --jq '.[] \| {id, events, url: .config.url}'` | Webhooks and their events |
| `gh api repos/{owner}/{repo}/hooks/<id>/deliveries --jq '.[0:5][] \| {status_code, event, delivered_at}'` | Recent webhook deliveries |
| `gh api -X PATCH repos/{owner}/{repo}/hooks/<id> -f 'events[]=push' -f 'events[]=pull_request'` | Change webhook events |
| `gh api repos/{owner}/{repo}/branches/main/protection` | Branch protection rules |
| `gh api --paginate repos/{owner}/{repo}/pulls?state=closed --jq '.[].number'` | Paginate automatically |
| `gh api graphql -f query='{ viewer { login } }'` | GraphQL |

## Recipes

**Wait for checks, then merge, in a script**
```bash
gh pr checks "$PR" --watch --fail-fast && gh pr merge "$PR" --squash --delete-branch
```

**Every open PR with failing checks**
```bash
gh pr list --json number,title,statusCheckRollup \
  --jq '.[] | select(any(.statusCheckRollup[]; .conclusion=="FAILURE")) | "\(.number) \(.title)"'
```

**Why didn't my PR trigger CI?** (webhook-based CI such as Jenkins)
```bash
gh api repos/{owner}/{repo}/hooks --jq '.[] | {id, active, events}'   # is pull_request subscribed?
gh api repos/{owner}/{repo}/hooks/<id>/deliveries --jq '.[0:5][] | {event, status_code}'
```

**Delete remote branches whose PRs are merged**
```bash
gh pr list --state merged --json headRefName --jq '.[].headRefName' \
  | xargs -r -I{} git push origin --delete {}
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `HTTP 403 … Resource not accessible` | Token lacks a scope | `gh auth refresh -s <scope>`; in Actions set `permissions:` |
| `no checks reported` | CI not triggered | Webhook events/deliveries, workflow `on:` filters, CI server up? |
| Wrong repo targeted | Run outside the repo / fork remote | `-R owner/repo`; `gh repo set-default` |
| Merge refused | Branch protection | Read `gh pr view --json mergeStateStatus,reviewDecision` |

## Security & best practices

- Prefer **fine-grained tokens** scoped to repos and permissions, with an expiry.
- Feed secrets via **stdin** (`gh secret set X < file`), never as command arguments.
- `gh` can merge: in automation, keep humans or branch protection as the gate. **Never use
  admin bypass** to skip required reviews.
- Audit webhooks and deploy keys regularly: `gh api repos/{owner}/{repo}/keys`.

## Gotchas

- `gh pr create --fill` uses the **first** commit's message when there are several. Write
  your own title for multi-commit PRs.
- `--jq` uses gojq: nearly jq, with small differences.
- `gh pr checks` exits non-zero when checks fail: handy in scripts, surprising with `set -e`.
- GitHub's webhook "push" event does **not** fire for opening a PR: subscribe to `pull_request`.

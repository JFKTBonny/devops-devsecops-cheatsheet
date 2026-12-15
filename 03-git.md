# Git cheatsheet

> Version control for code, config and infrastructure. In GitOps, Git *is* the source of
> truth, so knowing how to inspect, fix and recover history is a core ops skill.

## Mental model

- **Three places:** working tree (your files) → index/staging (`git add`) → repository
  (`git commit`). Most confusion is about which one a command touches.
- **A commit is a snapshot plus a pointer to its parent.** Branches and tags are just names
  that point at commits; `HEAD` points at what you have checked out.
- **Nothing committed is lost for ~90 days**: `git reflog` remembers where `HEAD` has been.
- **Local vs remote:** `origin/main` is your last *fetched* copy of the remote, not live.
- **Rewriting history is fine locally and dangerous once shared.** Never force-push a shared
  branch without `--force-with-lease` and agreement.

## Install & verify

```bash
git --version
git config --global user.name "<Name>"
git config --global user.email "<email>"
git config --global init.defaultBranch main
git config --global pull.rebase true          # linear history on pull
git config --global fetch.prune true          # drop deleted remote branches
git config --global rerere.enabled true       # remember conflict resolutions
git config --global core.autocrlf input       # Linux/macOS; on Windows: true
```

## Everyday commands

| Command | What it does |
|---|---|
| `git status -sb` | Short status with branch tracking info |
| `git switch -c feature/x` | New branch from current |
| `git switch -c fix/y origin/develop` | New branch from a remote branch |
| `git add -p` | Stage hunk by hunk (review what you commit) |
| `git commit -m "feat(api): add health endpoint"` | Commit (Conventional Commits style) |
| `git commit --amend --no-edit` | Add staged changes to the last commit |
| `git fetch --all --prune` | Update remote refs |
| `git pull --rebase` | Fetch + replay your commits on top |
| `git push -u origin HEAD` | Push and set upstream |
| `git push --force-with-lease` | Safe force-push (fails if remote moved) |
| `git log --oneline --graph --decorate -20` | Compact history graph |
| `git log -p -- path/file` | History of one file with diffs |
| `git log -S 'password' --all` | Commits that added/removed a string (pickaxe) |
| `git log origin/main..HEAD` | Commits you have that main doesn't |
| `git diff` / `git diff --staged` | Unstaged / staged changes |
| `git diff main...feature` | What the branch changed since it forked |
| `git show <sha> --stat` | One commit, files changed |
| `git blame -w -C path` | Who changed each line (ignore whitespace, detect moves) |
| `git stash push -m "wip" -u` | Shelve changes incl. untracked |
| `git stash list` / `pop` / `drop` | Manage stashes |
| `git tag -a v1.2.0 -m "v1.2.0"` + `git push --tags` | Annotated release tag |
| `git branch -vv` | Branches with upstream and ahead/behind |
| `git branch --merged main \| grep -v main \| xargs -r git branch -d` | Delete merged local branches |

## Recipes

**Undo, by situation**
| Situation | Command |
|---|---|
| Discard changes to a file | `git restore path` |
| Unstage a file | `git restore --staged path` |
| Undo last commit, keep changes | `git reset --soft HEAD~1` |
| Throw away last commit **⚠** | `git reset --hard HEAD~1` |
| Undo a pushed commit (safe) | `git revert <sha>` |
| Revert a merge commit | `git revert -m 1 <merge-sha>` |
| Recover a "lost" commit/branch | `git reflog` → `git switch -c rescue <sha>` |

**Clean up a branch before a PR**
```bash
git fetch origin
git rebase -i origin/develop      # squash/fixup/reword
# fix conflicts → git add <file> → git rebase --continue   (or --abort)
git push --force-with-lease
```

**Fixup commits that squash themselves**
```bash
git commit --fixup <sha>
git rebase -i --autosquash origin/main
```

**Bring one commit to another branch**
```bash
git switch release/1.2 && git cherry-pick -x <sha>
```

**Find the commit that broke it**
```bash
git bisect start; git bisect bad; git bisect good v1.1.0
git bisect run ./test.sh          # automatic: exit 0 = good
git bisect reset
```

**Work on two branches at once**
```bash
git worktree add ../hotfix origin/main     # a second checkout, same repo
git worktree remove ../hotfix
```

**A secret was committed**
1. **Rotate the secret first.** Assume it is compromised the moment it was pushed.
2. Remove it from history: `git filter-repo --path secrets.env --invert-paths` (or
   `--replace-text`), then force-push and ask everyone to re-clone.
3. Add a pre-commit secrets scan (see [17-gitleaks.md](17-gitleaks.md)).

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `rejected … (non-fast-forward)` | Remote has commits you don't | `git pull --rebase`, then push |
| `detached HEAD` | You checked out a commit/tag | `git switch -c <branch>` to keep work |
| Merge conflict | Both sides changed the same lines | Edit, `git add`, `--continue`; `git checkout --theirs/--ours <file>` for whole files |
| File in `.gitignore` still tracked | It was committed before | `git rm --cached <file>` |
| Huge repo / slow clone | Big binaries in history | `git clone --filter=blob:none`; Git LFS for binaries |
| Line-ending noise in diffs | CRLF vs LF | `.gitattributes`: `* text=auto eol=lf` |
| `Permission denied (publickey)` | SSH key not loaded / not on account | `ssh -T git@github.com`, `ssh-add -l` |

## Security & best practices

- **Protect main/release branches**: required reviews, required status checks, no force-push,
  signed commits if your org needs them.
- **Sign commits/tags**: `git config --global gpg.format ssh`, `user.signingkey ~/.ssh/id_ed25519.pub`,
  `commit.gpgsign true`.
- **Pre-commit hooks** (`pre-commit` framework): gitleaks, linters and formatters before code
  leaves the laptop.
- **`.gitignore` secrets by default**: `.env`, `*.pem`, `*.key`, `kubeconfig`, `*.tfstate`.
- **Small, focused commits** with clear messages make reverts and audits possible.
- Prefer **`--force-with-lease`** over `--force`, always.

## Gotchas

- `git pull` without `--rebase` creates merge bubbles; set `pull.rebase true`.
- `git reset --hard` also deletes **uncommitted** work, and reflog can't bring that back.
- `git stash` does not include untracked files unless `-u`.
- `main..feature` (two dots) vs `main...feature` (three dots) mean different things in `log`
  vs `diff`.
- Rebasing a branch others have pulled rewrites their history too.

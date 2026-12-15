# Linux & shell cheatsheet

> The daily toolbelt: navigating, finding, processing text, managing processes and services,
> reading logs. Every other tool sits on top of this.

## Mental model

- **Everything is a file**: devices, sockets, `/proc/<pid>/…` process info. `cat`, `ls` and
  `grep` work on all of them.
- **Small tools, joined by pipes.** `stdout` of one feeds `stdin` of the next. `stderr`
  (fd 2) is separate: `2>&1` merges it.
- **Exit codes are the API.** `0` = success, anything else = failure. `&&`, `||`, `set -e`
  and every CI system read them.
- **systemd runs the services, journald keeps their logs.** `systemctl` + `journalctl`.
- **Permissions are user / group / other × read / write / execute**, plus capabilities and
  SELinux/AppArmor on top.

## Install & verify

```bash
uname -a                 # kernel and architecture
cat /etc/os-release      # distribution and version
echo $SHELL; bash --version
sudo apt install -y jq yq ripgrep fd-find tree htop ncdu   # Debian/Ubuntu power tools
```

## Everyday commands

### Files & search
| Command | What it does |
|---|---|
| `ls -lah` | List with sizes, hidden files, permissions |
| `tree -L 2 -a -I node_modules` | Directory tree, 2 levels, skip a folder |
| `find . -name '*.yaml' -mtime -1` | YAML files changed in the last day |
| `find . -type f -size +100M` | Big files |
| `grep -rn --include='*.py' 'TODO' .` | Recursive search with line numbers |
| `rg 'pattern' -g '!vendor'` | ripgrep: much faster, respects `.gitignore` |
| `du -sh * \| sort -h` | What takes the space here |
| `df -hT` | Free space per filesystem |
| `ncdu /var` | Interactive disk-usage explorer |
| `stat file` | Owner, permissions, timestamps, inode |
| `file binary` | What kind of file it really is |

### Text processing
| Command | What it does |
|---|---|
| `head -n 20` / `tail -n 50 -f app.log` | Start / end of a file, follow it |
| `less +F app.log` | Follow, `Ctrl-C` to scroll, `F` to follow again |
| `cut -d: -f1 /etc/passwd` | Field 1, `:`-separated |
| `awk '{print $1, $NF}'` | First and last column |
| `awk -F, '$3 > 100 {sum+=$3} END {print sum}'` | Filter and sum a CSV column |
| `sed -n '10,20p' file` | Print lines 10–20 |
| `sed -i 's/old/new/g' file` | In-place replace (**⚠** GNU syntax; macOS needs `-i ''`) |
| `sort \| uniq -c \| sort -rn \| head` | Top N most frequent lines |
| `tr -d '\r'` | Strip Windows line endings |
| `diff -u a b` / `colordiff` | Unified diff |
| `xargs -r -n1 -P4` | Run one command per input line, 4 in parallel |

### jq & yq (JSON / YAML)
| Command | What it does |
|---|---|
| `jq .` | Pretty-print |
| `jq -r '.items[].metadata.name'` | Raw strings from an array |
| `jq '.[] \| select(.status=="FAILED")'` | Filter objects |
| `jq -c '{name, id}'` | Reshape, one object per line |
| `jq -n --arg p "$PASS" '{password: $p}'` | Build JSON safely (no quoting bugs) |
| `yq '.spec.replicas' deploy.yaml` | Read a YAML field (mikefarah/yq v4) |
| `yq -i '.spec.replicas = 3' deploy.yaml` | Edit in place |
| `yq -o json file.yaml` | YAML → JSON |

### Processes & resources
| Command | What it does |
|---|---|
| `ps aux --sort=-%mem \| head` | Top memory users |
| `pgrep -af java` | Find processes by name, show command line |
| `top` / `htop` | Live view (`P` CPU, `M` memory, `k` kill) |
| `kill -TERM <pid>` then `kill -KILL <pid>` | Ask politely first, then force |
| `lsof -i :8080` | Who holds port 8080 |
| `lsof -p <pid>` | Files and sockets a process has open |
| `free -h`, `vmstat 1`, `iostat -xz 1` | Memory, CPU/run queue, disk I/O |
| `uptime` | Load average: compare with `nproc` |
| `nohup cmd > out.log 2>&1 &` | Keep running after logout |
| `timeout 30s cmd` | Kill it if it takes longer |

### systemd & logs
| Command | What it does |
|---|---|
| `systemctl status nginx` | State, PID, last log lines |
| `systemctl restart\|reload\|enable --now nginx` | Control and start at boot |
| `systemctl list-units --failed` | What is broken |
| `systemctl cat nginx` | The unit file actually in use (with drop-ins) |
| `sudo systemctl edit nginx` | Add an override drop-in (survives upgrades) |
| `journalctl -u nginx -f` | Follow a unit's logs |
| `journalctl -u nginx --since '1 hour ago' -p err` | Errors in the last hour |
| `journalctl -b -1 -p warning` | Warnings from the previous boot |
| `journalctl --disk-usage` / `--vacuum-time=7d` | Log size / trim |

### Users, permissions, SSH
| Command | What it does |
|---|---|
| `id`, `groups` | Who am I, which groups |
| `sudo usermod -aG docker $USER` | Add to a group (log in again) |
| `chmod 600 key`, `chmod u+x script.sh` | Permissions |
| `chown -R app:app /srv/app` | Ownership |
| `ssh-keygen -t ed25519 -C "<comment>"` | Modern SSH key |
| `ssh -J bastion user@private-host` | Jump through a bastion |
| `ssh -L 5432:db.internal:5432 bastion` | Local port-forward to a private DB |
| `scp -r dir host:/tmp/` / `rsync -avz --delete src/ host:dst/` | Copy / sync |

## Recipes

**A safe bash script header**
```bash
#!/usr/bin/env bash
set -Eeuo pipefail          # exit on error, unset vars, failed pipes
IFS=$'\n\t'
trap 'echo "failed at line $LINENO" >&2' ERR
tmp="$(mktemp -d)"; trap 'rm -rf "$tmp"' EXIT
```

**Retry with back-off**
```bash
retry() { local n=0; until "$@"; do (( ++n >= 5 )) && return 1; sleep $(( 2 ** n )); done; }
retry curl -fsS http://localhost:8080/health
```

**Wait for a port**
```bash
until nc -z localhost 5432; do echo waiting; sleep 2; done
```

**Top IPs in an access log**
```bash
awk '{print $1}' /var/log/nginx/access.log | sort | uniq -c | sort -rn | head
```

**Find what filled the disk in the last day**
```bash
sudo find / -xdev -type f -mmin -1440 -size +50M -printf '%s %p\n' 2>/dev/null | sort -rn | head
```

**Deleted but still open files holding disk space**
```bash
sudo lsof +L1 | grep deleted        # restart the owner process to free the space
```

**Cron with logging and locking**
```cron
*/5 * * * * flock -n /tmp/job.lock /opt/job.sh >> /var/log/job.log 2>&1
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `No space left on device` but `df` shows space | Inodes exhausted | `df -i`; delete many small files (caches, sessions) |
| Disk full, `du` doesn't add up | Deleted files still open | `lsof +L1`, restart that process |
| `Permission denied` running a script | No exec bit or `noexec` mount | `chmod +x`; `mount \| grep noexec`; `bash script.sh` |
| `/usr/bin/env: 'bash\r'` | Windows line endings | `sed -i 's/\r$//' script.sh` |
| High load, low CPU | Processes waiting on I/O | `iostat -xz 1`, `vmstat 1` (`wa` column) |
| Service won't start | Read its logs first | `journalctl -u <svc> -n 50 --no-pager` |
| `Address already in use` | Another process holds the port | `ss -ltnp \| grep :8080` |
| OOM kills | Out of memory | `journalctl -k \| grep -i 'killed process'`; `dmesg -T` |

## Security & best practices

- **Quote every variable**: `"$var"`. Unquoted variables split on spaces and expand globs:
  this causes bugs and injection.
- **Lint scripts with `shellcheck`** in CI; treat warnings as errors.
- **Never put secrets on the command line**: they show up in `ps` and shell history. Use files
  with `chmod 600`, stdin, or environment from a secret store. Commands starting with a space
  are kept out of history with `HISTCONTROL=ignorespace`.
- **Least privilege**: use specific `sudo` rules, not `ALL`. Use service users with no
  login shell (`/usr/sbin/nologin`).
- **SSH**: keys only (`PasswordAuthentication no`), no root login, ed25519 keys, `fail2ban`.
- **systemd hardening** for your own services: `NoNewPrivileges=yes`, `ProtectSystem=strict`,
  `PrivateTmp=yes`, `User=`. Check with `systemd-analyze security <unit>`.
- **Patch**: `unattended-upgrades` on Debian/Ubuntu, and know your reboot policy.

## Gotchas

- `cmd | tee file` hides `cmd`'s exit code unless `set -o pipefail` is on.
- `rm -rf "$DIR/"` with `DIR` empty means `rm -rf /`. Use `${DIR:?}` to fail on empty.
- `sudo echo x > /root/f` fails: the redirection runs as you. Use `echo x | sudo tee /root/f`.
- `cron` runs with a minimal `PATH` and no profile: use absolute paths.
- `grep -r` follows nothing in `.gitignore`; `rg` skips ignored files (use `-uu` to include them).

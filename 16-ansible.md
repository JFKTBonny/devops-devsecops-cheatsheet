# Ansible cheatsheet

> Agentless configuration management and automation over SSH: describe the state of servers
> in YAML playbooks, and run them idempotently, many hosts at once.

## Mental model

- **Inventory** (which hosts, in which groups) + **playbook** (what state they should be in)
  → Ansible connects over SSH and runs **modules** on each host.
- **Idempotent modules**: run a playbook twice and the second run reports `ok`, not
  `changed`. Prefer modules over `shell:`, because modules know the state.
- **Roles** package tasks, handlers, templates, defaults and files for reuse; **collections**
  distribute roles and modules (`ansible-galaxy`).
- **Variables have a precedence order** (~22 levels). In practice: role defaults <
  group_vars < host_vars < play vars < `-e` extra vars (highest).
- **Handlers** run once at the end of a play, only if notified (restart after a config change).

## Install & verify

```bash
pipx install --include-deps ansible     # or: python -m pip install ansible
ansible --version
pipx inject ansible ansible-lint        # linter
ansible-galaxy collection install -r requirements.yml
```

## Everyday commands

| Command | What it does |
|---|---|
| `ansible all -i inventory.ini -m ping` | Connectivity + Python check on all hosts |
| `ansible web -m shell -a 'uptime'` | Ad-hoc command on a group |
| `ansible db -b -m apt -a 'name=postgresql state=present'` | Ad-hoc module with sudo (`-b`) |
| `ansible all -m setup -a 'filter=ansible_distribution*'` | Gather facts |
| `ansible-playbook site.yml -i inventories/prod` | Run a playbook |
| `ansible-playbook site.yml --check --diff` | Dry run, show what would change |
| `… --limit web01` | Only some hosts |
| `… --tags nginx` / `--skip-tags slow` | Only some tasks |
| `… -e version=1.4.2` | Extra variables (highest precedence) |
| `… --start-at-task 'Install nginx'` | Resume from a task |
| `… --step` | Confirm each task |
| `… -vvv` | Verbose (connection debugging) |
| `ansible-playbook site.yml --syntax-check` / `--list-tasks` / `--list-hosts` | Inspect without running |
| `ansible-inventory -i inv --graph` | Show groups and hosts |
| `ansible-doc ansible.builtin.copy` | Module documentation |
| `ansible-lint` | Lint playbooks and roles |

## Inventory & layout

```ini
# inventories/prod/hosts.ini
[web]
web01 ansible_host=10.0.1.10
web02 ansible_host=10.0.1.11

[db]
db01 ansible_host=10.0.2.10

[prod:children]
web
db

[all:vars]
ansible_user=deploy
ansible_python_interpreter=/usr/bin/python3
```

```
inventories/prod/{hosts.ini, group_vars/web.yml, host_vars/db01.yml}
roles/nginx/{tasks,handlers,templates,defaults,files,meta}/
site.yml
requirements.yml
ansible.cfg
```

## A playbook, done right

```yaml
- name: Configure web servers
  hosts: web
  become: true
  vars:
    nginx_worker_connections: 2048
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Deploy nginx config
      ansible.builtin.template:
        src: nginx.conf.j2
        dest: /etc/nginx/nginx.conf
        owner: root
        mode: "0644"
        validate: nginx -t -c %s          # never push a broken config
      notify: Reload nginx

    - name: Ensure nginx is running and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

## Recipes

**Secrets with Ansible Vault**
```bash
ansible-vault create group_vars/prod/vault.yml          # encrypted file
ansible-vault edit group_vars/prod/vault.yml
ansible-vault encrypt_string 's3cr3t' --name 'db_password'   # inline encrypted value
ansible-playbook site.yml --ask-vault-pass                  # or --vault-password-file ~/.vault_pass (chmod 600)
```
Convention: `vault_db_password` in `vault.yml`, referenced as `db_password: "{{ vault_db_password }}"`.

**Rolling update, 25 % at a time, stop on failures**
```yaml
- hosts: web
  serial: "25%"
  max_fail_percentage: 0
  pre_tasks:
    - name: Drain from load balancer
      ansible.builtin.uri: {url: "http://lb/api/drain/{{ inventory_hostname }}", method: POST}
      delegate_to: localhost
```

**Run something only when needed**
```yaml
- name: Initialize DB once
  ansible.builtin.command: /opt/app/bin/init-db
  args:
    creates: /var/lib/app/.initialized          # skip if the file exists → idempotent
```

**Test roles with Molecule**
```bash
pipx install molecule && molecule init scenario && molecule test
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `UNREACHABLE … Permission denied (publickey)` | Wrong user/key | `ssh -i key user@host` manually; set `ansible_user`, `--private-key` |
| `Missing sudo password` | `become` needs a password | `-K` (`--ask-become-pass`) or a NOPASSWD rule |
| `/usr/bin/python: not found` | No Python on target | `ansible_python_interpreter=/usr/bin/python3`; bootstrap with `raw:` |
| Task always `changed` | `shell`/`command` without guards | Use a module, or `creates:`/`changed_when:` |
| Variable has an unexpected value | Precedence | `ansible -m debug -a var=myvar host`; check `-e` and host_vars |
| Slow runs | Fact gathering, SSH setup | `gather_facts: false` where possible, `pipelining = True`, ControlPersist |
| Template error `undefined variable` | Missing var | `{{ x \| default('y') }}`; define it in defaults |

## Security & best practices

- **Vault every secret**; keep the vault password in a secret manager or CI secret, never in
  the repo. Use `no_log: true` on tasks that handle secrets.
- **SSH keys only, dedicated automation user**, `become` only where needed.
- **`--check --diff` in CI on PRs**, apply on merge. Use `ansible-lint` in the pipeline
  (production profile).
- **Pin collections and roles** in `requirements.yml` with versions.
- **Use FQCNs** (`ansible.builtin.copy`), not short names: they're explicit and lint-clean.
- **Validate configs before replacing them** (`validate:` parameter).

## Gotchas

- YAML: `mode: 0644` without quotes is an octal **number** that can be misread; always quote
  `"0644"`.
- `when:` takes a raw Jinja expression: no `{{ }}`.
- Handlers run at the **end of the play**: use `meta: flush_handlers` to run them earlier.
- `command` doesn't use a shell (no pipes or `>`); `shell` does, and can be injected.
- Facts and `hostvars` from hosts outside `--limit` aren't gathered.

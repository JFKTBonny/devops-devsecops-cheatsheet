# DevOps & DevSecOps cheatsheets

Practical, copy-paste-ready reference sheets for the tools a DevOps / DevSecOps engineer uses
every day. They are written from the field: the commands you actually type, the recipes that
solve real tickets, the failures you will meet and how to read them, and the security
defaults worth having from day one.

## How every sheet is organised

Every file follows the same layout, so you always know where to look:

| Section | What you find there |
|---|---|
| **Mental model** | The 4–6 ideas that make the tool make sense. Read once, and the commands stop being magic |
| **Install & verify** | Getting it, checking the version, shell completion |
| **Everyday commands** | Tables: command → what it does. The 80 % you type daily |
| **Recipes** | Short, complete solutions to real tasks |
| **Troubleshooting** | Symptom → likely cause → fix |
| **Security & best practices** | The DevSecOps angle: hardening, least privilege, what to gate on |
| **Gotchas** | Things that bite even experienced people |

Conventions: `<angle brackets>` are placeholders; `$` lines are shell; `#` after a command is
a comment; anything destructive is marked **⚠**.

## The sheets

### Foundations
| File | Tool |
|---|---|
| [01-linux-shell.md](01-linux-shell.md) | Linux, Bash, systemd, jq/yq: the daily toolbelt |
| [02-networking-troubleshooting.md](02-networking-troubleshooting.md) | curl, dig, ss, nc, openssl, tcpdump, mtr |
| [03-git.md](03-git.md) | Git: daily flow, history surgery, recovery |
| [04-github-cli.md](04-github-cli.md) | `gh`: PRs, runs, API, releases from the terminal |

### Containers & Kubernetes
| File | Tool |
|---|---|
| [05-docker.md](05-docker.md) | Docker & Dockerfiles: build, run, debug, harden (+ hadolint, dive) |
| [06-docker-compose.md](06-docker-compose.md) | Docker Compose: multi-container apps locally |
| [07-kubectl.md](07-kubectl.md) | kubectl: the Kubernetes CLI |
| [08-kubernetes-manifests.md](08-kubernetes-manifests.md) | Writing production-grade manifests: probes, security, NetworkPolicy |
| [09-kustomize.md](09-kustomize.md) | Kustomize: overlays without templates |
| [10-helm.md](10-helm.md) | Helm: charts, releases, templating |
| [11-kind-k3d.md](11-kind-k3d.md) | Local clusters: kind, k3d, minikube |

### CI/CD & GitOps
| File | Tool |
|---|---|
| [12-jenkins.md](12-jenkins.md) | Jenkins: declarative pipelines, JCasC, credentials, CLI |
| [13-github-actions.md](13-github-actions.md) | GitHub Actions: workflows, OIDC, hardening |
| [14-argocd.md](14-argocd.md) | Argo CD: GitOps delivery to Kubernetes |

### Infrastructure as Code & config
| File | Tool |
|---|---|
| [15-terraform.md](15-terraform.md) | Terraform / OpenTofu: plan, apply, state |
| [16-ansible.md](16-ansible.md) | Ansible: inventories, playbooks, vault |

### Cloud
| File | Tool |
|---|---|
| [33-aws-cli.md](33-aws-cli.md) | AWS CLI v2: SSO, IAM, EC2, S3, ECR/ECS/EKS, logs, secrets, cost |

### DevSecOps: security in the pipeline
| File | Tool | Pipeline stage |
|---|---|---|
| [17-gitleaks.md](17-gitleaks.md) | Gitleaks | Secrets scanning |
| [18-semgrep.md](18-semgrep.md) | Semgrep | SAST |
| [19-sonarqube.md](19-sonarqube.md) | SonarQube | Code quality + SAST + quality gate |
| [20-trivy.md](20-trivy.md) | Trivy | SCA, image, IaC and cluster scanning |
| [21-checkov.md](21-checkov.md) | Checkov | IaC scanning |
| [22-syft-grype-cosign.md](22-syft-grype-cosign.md) | Syft, Grype, Cosign | SBOM, vulnerability matching, signing |
| [23-owasp-zap.md](23-owasp-zap.md) | OWASP ZAP | DAST |
| [24-secrets-management.md](24-secrets-management.md) | SOPS + age, Vault, Kubernetes Secrets | Secrets at rest and at runtime |

### Observability
| File | Tool |
|---|---|
| [25-prometheus.md](25-prometheus.md) | Prometheus & PromQL, alerting rules |
| [26-grafana-loki.md](26-grafana-loki.md) | Grafana, Loki & LogQL |

### Edge & networking services
| File | Tool |
|---|---|
| [27-nginx.md](27-nginx.md) | Nginx: reverse proxy, TLS, rate limits |
| [28-cloudflare-tunnel.md](28-cloudflare-tunnel.md) | cloudflared: publish services without opening ports |

### Data services (what your apps depend on)
| File | Tool |
|---|---|
| [29-postgresql.md](29-postgresql.md) | PostgreSQL: psql, roles, backups, performance |
| [30-redis.md](30-redis.md) | Redis: redis-cli, memory, persistence, ACLs |
| [31-kafka.md](31-kafka.md) | Apache Kafka: topics, consumer groups, lag |
| [32-rabbitmq.md](32-rabbitmq.md) | RabbitMQ: queues, exchanges, diagnostics |

## Where each tool fits in a DevSecOps pipeline

```mermaid
flowchart LR
  A[Commit] --> B[Secrets<br/>Gitleaks]
  B --> C[Build + unit tests<br/>coverage]
  C --> D[SAST<br/>Semgrep · SonarQube]
  D --> E[SCA<br/>Trivy fs · pip-audit · npm audit]
  E --> F[IaC<br/>Checkov · Trivy config]
  F --> G[Image build<br/>Docker · hadolint]
  G --> H[Image scan<br/>Trivy image · Grype]
  H --> I[SBOM<br/>Syft]
  I --> J[Push + sign<br/>Cosign]
  J --> K[Deploy staging<br/>Helm · Kustomize · Argo CD]
  K --> L[DAST<br/>OWASP ZAP]
  L --> M[Promote to prod<br/>verify signature]
  M --> N[Observe<br/>Prometheus · Loki · Grafana]
```

**Principles a senior engineer applies across all of them:**

1. **Shift left, but gate right.** Run the fast checks on every commit, and block a release on
   the strict ones. A gate nobody can fail is decoration.
2. **Fail on what you will fix.** Gate on `HIGH,CRITICAL` with a fix available. Track the
   rest. A wall of unfixable findings trains people to ignore the scanner.
3. **Every exception has a reason and an owner.** Skips, ignores and baselines are written
   down next to the code, with *why*, never silently.
4. **Pin everything.** Base images by digest, actions by SHA, tools by version, Helm charts by
   version. Reproducible builds are secure builds.
5. **Least privilege everywhere.** Non-root containers, read-only filesystems, scoped tokens,
   default-deny networking, short-lived credentials (OIDC) over static keys.
6. **Make the safe path the easy path.** Templates, shared libraries and defaults that are
   already hardened beat a wiki page of rules.

# Secrets management cheatsheet: SOPS + age, Vault, Kubernetes Secrets

> Where secrets live, how they reach the app, and how to rotate them, without ever committing
> one in plain text. The difference between a minor incident and a breach is often here.

## Mental model

- **Three phases:** at rest (stored encrypted), in transit (delivered over TLS, just in time),
  in use (in the process: as a file or an env var, as briefly as possible).
- **Pick by maturity:**

  | Approach | When |
  |---|---|
  | CI secret store (Jenkins credentials, GitHub secrets) | Pipeline-only secrets |
  | **SOPS + age** (encrypted files in Git) | Small teams, GitOps, no extra infrastructure |
  | **Sealed Secrets** | GitOps on one cluster: encrypt with the cluster's public key |
  | **External Secrets Operator** + a vault / cloud secret manager | Many teams/clusters; central rotation and audit |
  | **HashiCorp Vault** (dynamic secrets) | Short-lived DB/cloud credentials generated on demand |

- **Kubernetes Secrets are base64, not encryption.** Turn on encryption at rest and limit
  who can `get secrets`.
- **Rotation is the real test**: if you can't rotate a secret in an hour, you don't control it.

## Install & verify

```bash
sops --version                     # getsops/sops
age --version; age-keygen --version
vault version                      # HashiCorp Vault CLI
kubectl get crd externalsecrets.external-secrets.io   # is External Secrets Operator installed?
kubeseal --version                 # Sealed Secrets CLI, if you use it
```

## SOPS + age

```bash
age-keygen -o ~/.config/sops/age/keys.txt            # private key: keep it safe (and backed up)
grep 'public key' ~/.config/sops/age/keys.txt         # age1… → goes into .sops.yaml
```

```yaml
# .sops.yaml: which files get encrypted, for whom
creation_rules:
  - path_regex: secrets/prod/.*\.ya?ml$
    encrypted_regex: ^(data|stringData)$             # only encrypt the values, keep keys readable
    age: age1prodkey…,age1breakglass…
  - path_regex: secrets/.*\.ya?ml$
    age: age1devkey…
```

| Command | What it does |
|---|---|
| `sops -e -i secrets/prod/db.yaml` | Encrypt in place |
| `sops secrets/prod/db.yaml` | Open decrypted in `$EDITOR`, re-encrypt on save |
| `sops -d secrets/prod/db.yaml` | Decrypt to stdout |
| `sops -d secrets/prod/db.yaml \| kubectl apply -f -` | Apply without writing plaintext to disk |
| `sops exec-env secrets/app.env './run.sh'` | Run with decrypted values as env vars |
| `sops updatekeys secrets/prod/db.yaml` | Re-encrypt for the recipients now in `.sops.yaml` |
| `sops -r -i secrets/prod/db.yaml` | Rotate the data key |

GitOps integration: Flux decrypts SOPS natively; Argo CD via KSOPS / helm-secrets; Helm via
the `helm-secrets` plugin.

## Kubernetes Secrets, done properly

```bash
# create from a file or stdin, never from a literal on the command line (shell history, ps)
kubectl create secret generic db --from-env-file=/dev/stdin --dry-run=client -o yaml <<'EOF' | kubectl apply -f -
DB_PASSWORD=…
EOF
kubectl get secret db -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
kubectl auth can-i get secrets -n prod --as=system:serviceaccount:prod:app      # should be "no"
```

```yaml
# mount as files (preferred): rotated values appear without a restart (subPath excepted)
volumes:
  - name: db
    secret: {secretName: db, defaultMode: 0400}
containers:
  - volumeMounts: [{name: db, mountPath: /run/secrets/db, readOnly: true}]
```

**External Secrets Operator**: Git holds a pointer, the operator fetches the value:
```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata: {name: db}
spec:
  refreshInterval: 1h
  secretStoreRef: {kind: ClusterSecretStore, name: vault}
  target: {name: db}
  data:
    - secretKey: DB_PASSWORD
      remoteRef: {key: shop/prod/db, property: password}
```
(Check which ESO API version your cluster serves: older releases use `v1beta1`.)

## HashiCorp Vault essentials

```bash
export VAULT_ADDR=https://vault.example.com
vault login -method=oidc
vault kv put secret/shop/prod/db password="$(openssl rand -hex 24)"
vault kv get -field=password secret/shop/prod/db
vault kv metadata get secret/shop/prod/db        # versions
vault kv rollback -version=3 secret/shop/prod/db
```

| Concept | Meaning |
|---|---|
| KV v2 | Versioned key/value secrets |
| Auth methods | How clients prove identity: `kubernetes` (ServiceAccount token), `oidc`, `jwt` (CI), `approle` |
| Policies | HCL: which paths an identity may read/write |
| Dynamic secrets | `database` engine creates a DB user per lease, revoked on expiry |
| Leases / TTL | Every token and dynamic secret expires |

Minimal policy:
```hcl
path "secret/data/shop/prod/*" { capabilities = ["read"] }
```

## Recipes

**Secret scattered in env vars → files**: read `DB_PASSWORD_FILE` if set, else `DB_PASSWORD`.
This is the convention many official images use (`POSTGRES_PASSWORD_FILE`).

**Generate strong secrets**
```bash
openssl rand -hex 32                        # 64 hex chars: URL-safe, no escaping problems
openssl rand -base64 32 | tr -d '/+=' | cut -c1-32
```

**Rotate a database password with zero downtime**
1. Create the new password as a second credential (or a second user).
2. Update the secret store → apps reload or restart (`kubectl rollout restart`).
3. Verify that every app has connected with the new one.
4. Revoke the old one.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `sops: no matching creation rules` | Path doesn't match `.sops.yaml` | Fix `path_regex`; run from the repo root |
| `failed to get the data key` | Your age key isn't a recipient | Someone with access runs `sops updatekeys` |
| Pod `CreateContainerConfigError` | Secret or key missing | `kubectl describe pod`; check names/keys |
| Rotated secret not picked up | Env vars only update on restart | Restart, or mount as files and reload |
| ExternalSecret `SecretSyncedError` | Store auth or path wrong | `kubectl describe externalsecret`; check the policy |

## Security & best practices

- **Never commit plaintext secrets**: gitleaks pre-commit + CI gate
  ([17-gitleaks.md](17-gitleaks.md)).
- **Encrypt etcd at rest**; RBAC so apps can't list Secrets; separate namespaces per trust zone.
- **Least privilege per consumer**: one Secret per app with only its keys, so a compromise
  doesn't spread.
- **Short-lived over long-lived**: OIDC for CI → cloud, Vault dynamic DB credentials, expiring
  tokens.
- **Audit and alert** on secret reads in Vault and cloud secret managers.
- **Break-glass key**: an offline recipient (age/KMS) for disaster recovery, stored safely.
- **Never log secrets**: mask in CI, `no_log` in Ansible, redact in scanners.

## Gotchas

- `kubectl get secret -o yaml` output is decodable by anyone: don't paste it in tickets.
- `stringData` is write-only convenience; reads always come back as base64 `data`.
- A secret passed as a command argument is visible in `ps` and shell history.
- Removing a secret from Git doesn't remove it from history: **rotate**.
- Secret volumes with `subPath` do **not** receive updates.

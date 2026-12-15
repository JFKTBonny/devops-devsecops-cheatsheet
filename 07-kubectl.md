# kubectl cheatsheet

> The Kubernetes CLI: inspect, deploy, debug and operate workloads. Fluency here is the
> single biggest speed-up in incident response.

## Mental model

- **Declarative:** you submit desired state (YAML); controllers keep reconciling actual state
  towards it. `kubectl apply` = "make it look like this".
- **Ownership chain:** Deployment → ReplicaSet → Pods. Fix the Deployment, not the pod: pods
  are cattle and get replaced.
- **Services** give stable names/IPs that load-balance to pods selected by **labels**.
  Labels and selectors are the glue of everything.
- **Context = cluster + user + default namespace**, stored in a kubeconfig. Always know which
  one you are on.
- **Events tell you why**: scheduling failures, image pulls, probe failures. `describe` shows
  them.

## Install & verify

```bash
kubectl version                 # client + server; stay within one minor version of the server
source <(kubectl completion bash); alias k=kubectl; complete -o default -F __start_kubectl k
kubectl config get-contexts
kubectl config use-context <ctx>
kubectl config set-context --current --namespace=<ns>
export KUBECONFIG=~/.kube/config:~/.kube/other.yaml   # merge several files
```

Install `kubectx`/`kubens` and `k9s` for faster switching and a terminal UI.

## Everyday commands

### Look
| Command | What it does |
|---|---|
| `kubectl get pods -A -o wide` | All pods, all namespaces, with node and IP |
| `kubectl get all -n <ns>` | Common resources in a namespace (not *all*) |
| `kubectl get deploy,sts,svc,ing,netpol,pvc -n <ns>` | Several kinds at once |
| `kubectl get pods -l app=api --show-labels` | Filter by label |
| `kubectl get pods --field-selector status.phase!=Running -A` | Pods not running |
| `kubectl get pod <p> -o yaml` | Full live object |
| `kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}'` | Extract fields |
| `kubectl get pods -o custom-columns=NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount` | Your own columns |
| `kubectl get events -n <ns> --sort-by=.lastTimestamp` | Recent events, in order |
| `kubectl describe pod <p>` | Spec + status + **events** |
| `kubectl explain deploy.spec.strategy --recursive` | Built-in API docs |
| `kubectl api-resources` | Every kind, short name, namespaced or not |
| `kubectl top pods --sort-by=memory` / `top nodes` | Usage (needs metrics-server) |

### Logs & exec
| Command | What it does |
|---|---|
| `kubectl logs -f deploy/api` | Follow logs (one pod of the Deployment) |
| `kubectl logs -l app=api --all-containers --prefix --since=10m` | All pods of a label |
| `kubectl logs <p> -c <container> --previous` | Logs of the **crashed** previous container |
| `kubectl exec -it deploy/api -- sh` | Shell in a pod |
| `kubectl debug -it <p> --image=busybox --target=app` | Ephemeral debug container (distroless pods) |
| `kubectl debug node/<n> -it --image=ubuntu` | Shell on a node (host filesystem at `/host`) |
| `kubectl port-forward svc/api 8080:80` | Local port → Service |
| `kubectl cp <p>:/tmp/dump.hprof ./dump.hprof` | Copy files (needs `tar` in the container) |

### Change
| Command | What it does |
|---|---|
| `kubectl apply -f k8s/` / `-k overlays/prod` | Apply files / a kustomization |
| `kubectl diff -f k8s/` | What apply *would* change |
| `kubectl apply -f x.yaml --dry-run=server` | Validate against the API server (admission included) |
| `kubectl delete -f x.yaml` | Delete what the file defines |
| `kubectl set image deploy/api app=reg/app:1.2.3` | Change an image |
| `kubectl rollout status deploy/api --timeout=180s` | Wait for a rollout (CI-friendly) |
| `kubectl rollout history deploy/api` | Revisions |
| `kubectl rollout undo deploy/api [--to-revision=3]` | Roll back |
| `kubectl rollout restart deploy/api` | Restart pods gracefully (e.g. after a Secret change) |
| `kubectl scale deploy/api --replicas=3` | Scale |
| `kubectl set env deploy/api LOG_LEVEL=debug` | Change env (triggers rollout) |
| `kubectl label / annotate <kind>/<name> k=v --overwrite` | Metadata |
| `kubectl patch deploy api -p '{"spec":{"replicas":2}}'` | Strategic merge patch |
| `kubectl wait --for=condition=available deploy --all -n <ns> --timeout=300s` | Block until ready |
| `kubectl wait --for=condition=complete job/migrate --timeout=120s` | Wait for a Job |

### Generate YAML instead of writing it
```bash
kubectl create deploy api --image=reg/app:1.0 --dry-run=client -o yaml > deploy.yaml
kubectl create secret generic db --from-literal=password=x --dry-run=client -o yaml
kubectl create job manual-run --from=cronjob/nightly
```

### Nodes & cluster
| Command | What it does |
|---|---|
| `kubectl get nodes -o wide` | Nodes, versions, IPs |
| `kubectl describe node <n>` | Capacity, allocated resources, taints, conditions |
| `kubectl cordon <n>` / `drain <n> --ignore-daemonsets --delete-emptydir-data` | Prepare for maintenance |
| `kubectl uncordon <n>` | Back in service |
| `kubectl auth can-i create deploy -n prod --as=system:serviceaccount:ci:deployer` | RBAC check |
| `kubectl auth whoami` | Who the API server thinks you are |

## Recipes

**Pod not starting: the 4-command triage**
```bash
kubectl get pod <p> -o wide                 # STATUS and RESTARTS
kubectl describe pod <p> | tail -20         # Events: scheduling, pulls, probes
kubectl logs <p> --previous                 # why the last attempt died
kubectl get events -n <ns> --sort-by=.lastTimestamp | tail
```

**Restart everything that mounts a Secret after rotating it**
```bash
kubectl create secret generic db --from-env-file=db.env --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deploy -l uses-db=true
```

**Delete all Evicted / Failed pods**
```bash
kubectl delete pods -A --field-selector=status.phase=Failed
```

**Decode a Secret**
```bash
kubectl get secret db -o jsonpath='{.data.password}' | base64 -d; echo
```

**Test a NetworkPolicy from a pod**
```bash
kubectl exec deploy/api -- sh -c 'nc -zvw3 postgres 5432'      # expected: open
kubectl run probe --rm -it --image=busybox --restart=Never -- nc -zvw3 postgres 5432   # unlabelled: expect timeout
```

## Troubleshooting

| Status / symptom | Likely cause | First check |
|---|---|---|
| `Pending` | No node fits (CPU/mem requests, taints, affinity, PVC unbound) | `describe pod` → Events (`FailedScheduling`) |
| `ImagePullBackOff` / `ErrImagePull` | Wrong name/tag, private registry, no `imagePullSecrets` | `describe pod`; try `docker pull` |
| `CrashLoopBackOff` | App exits on start (config, missing dependency) | `logs --previous` |
| `CreateContainerConfigError` | Missing Secret/ConfigMap or key | `describe pod` |
| `OOMKilled` (exit 137) | Memory limit too low or a leak | `describe pod` → Last State; raise the limit / profile |
| Running but `0/1 READY` | Readiness probe failing | `describe pod` (probe events); call the endpoint yourself |
| Service has no endpoints | Selector doesn't match pod labels / pods not ready | `kubectl get endpointslices -l kubernetes.io/service-name=<svc>` |
| `Forbidden … violates PodSecurity` | Pod not hardened for the namespace level | Add `runAsNonRoot`, `seccompProfile`, `drop: [ALL]`… |
| `Terminating` forever | Finalizers | `kubectl get <x> -o yaml \| grep -A3 finalizers` (remove only if you understand them) |
| `apply` always says `configured` | Server normalizes your YAML (e.g. empty lists) | `kubectl diff` shows the field |

## Security & best practices

- **Separate contexts and credentials per environment**; prod access is short-lived and audited.
  Show the context in your prompt (`kube-ps1`).
- **RBAC least privilege**: CI deploys with a ServiceAccount allowed only `patch` on its
  Deployments in its namespace. Check with `kubectl auth can-i --list --as=…`.
- **Use `--dry-run=server` and `kubectl diff` before `apply`** in pipelines.
- **Never `kubectl edit` in prod** as the change path: Git (GitOps) is the source of truth.
- **Secrets are base64, not encrypted**: enable encryption at rest, restrict `get secrets`,
  consider External Secrets / SOPS ([24-secrets-management.md](24-secrets-management.md)).
- **Pod Security Admission** `restricted` on app namespaces.

## Gotchas

- `kubectl get all` skips Secrets, ConfigMaps, Ingresses, PVCs, NetworkPolicies…
- `kubectl logs deploy/x` shows **one** pod; use `-l` for all of them.
- `kubectl delete pod` of a Deployment's pod just gets it recreated (often what you want).
- A changed ConfigMap/Secret is **not** picked up by env vars until pods restart.
- `-o yaml` of a live object includes `status`, `managedFields` and other server fields:
  don't commit it as-is (`kubectl neat` cleans it).
- `kubectl apply` with `-f dir/` fails on a `kustomization.yaml` in that dir: use `-k`.

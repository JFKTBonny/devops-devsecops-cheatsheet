# Local Kubernetes cheatsheet: kind, k3d, minikube

> Real clusters on a laptop or CI runner, created in seconds, to test manifests, charts,
> NetworkPolicies and operators before they reach a shared cluster.

## Mental model

| | kind | k3d | minikube |
|---|---|---|---|
| What runs | Upstream Kubernetes, nodes as Docker containers | k3s (lightweight distribution) in Docker | Kubernetes in a VM or container |
| Best for | CI, conformance, testing upstream behaviour | Fast multi-node dev, built-in load balancer & registry | Addons, driver choice, beginners |
| NetworkPolicy | Enforced (kindnet, recent versions) | Enforced (k3s embedded policy controller) | With a CNI that supports it (e.g. `--cni=calico`) |
| Ingress / LB | Extra setup (ingress-nginx, cloud-provider-kind) | Traefik + ServiceLB built-in | `minikube addons enable ingress`, `minikube tunnel` |

- **Images you build locally aren't in the cluster.** Load them (`kind load`,
  `k3d image import`) or push to a local registry.
- **Each tool writes a context into your kubeconfig and switches to it.** Check
  `kubectl config current-context` before you run anything destructive.

## Install & verify

```bash
kind version; k3d version; minikube version
```

## kind

| Command | What it does |
|---|---|
| `kind create cluster --name dev` | One-node cluster (context `kind-dev`) |
| `kind create cluster --config kind.yaml` | From a config (nodes, ports, version) |
| `kind get clusters` | List |
| `kind load docker-image app:local --name dev` | Copy a local image onto the nodes |
| `kind get kubeconfig --name dev > dev.kubeconfig` | Export a kubeconfig |
| `kind export logs ./logs --name dev` | All node/system logs (attach to CI failures) |
| `kind delete cluster --name dev` | Delete |

```yaml
# kind.yaml: multi-node, pinned version, host port for an ingress
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: dev
nodes:
  - role: control-plane
    image: kindest/node:v1.33.1@sha256:<digest>     # pin per kind release notes
    extraPortMappings:
      - {containerPort: 80, hostPort: 8080, protocol: TCP}
  - role: worker
  - role: worker
```

**Keep your main kubeconfig untouched**
```bash
export KUBECONFIG=$HOME/.kube/dev.kubeconfig
kind create cluster --name dev           # writes only into that file
```

## k3d

| Command | What it does |
|---|---|
| `k3d cluster create dev --agents 2 -p "8080:80@loadbalancer"` | 1 server + 2 agents, host 8080 → Traefik |
| `k3d cluster create dev --registry-create dev-registry:0.0.0.0:5001` | With a local registry |
| `k3d image import app:local -c dev` | Load a local image |
| `k3d cluster list` / `stop` / `start` / `delete dev` | Lifecycle |
| `k3d kubeconfig get dev` | Print its kubeconfig |
| `k3d cluster create dev --k3s-arg "--disable=traefik@server:0"` | Without Traefik |

Using the local registry:
```bash
docker tag app:local localhost:5001/app:1 && docker push localhost:5001/app:1
# in manifests: image: dev-registry:5001/app:1
```

## minikube

| Command | What it does |
|---|---|
| `minikube start --cpus 4 --memory 8g --kubernetes-version v1.33.1` | Start |
| `minikube addons enable ingress metrics-server` | Addons |
| `minikube image load app:local` | Load an image |
| `eval $(minikube docker-env)` | Build straight into minikube's Docker |
| `minikube service api -n shop --url` | URL for a NodePort Service |
| `minikube tunnel` | LoadBalancer Services get an IP |
| `minikube dashboard` | Web UI |
| `minikube stop` / `delete` | Lifecycle |

## Recipes

**A disposable cluster in CI**
```bash
kind create cluster --name ci-$BUILD_ID --wait 120s
trap 'kind export logs ./kind-logs --name ci-$BUILD_ID; kind delete cluster --name ci-$BUILD_ID' EXIT
kind load docker-image app:$SHA --name ci-$BUILD_ID
kubectl apply -k deploy/overlays/ci && kubectl wait --for=condition=available deploy --all --timeout=180s
./e2e.sh
```

**Deploy a whole stack and test it**
```bash
docker compose build                                    # reuse compose's build definitions
kind load docker-image --name dev app-a:local app-b:local
kubectl apply -k .
kubectl port-forward svc/gateway 8085:80 &
SHOP_URL=http://127.0.0.1:8085 ./e2e.sh
```

**Is `imagePullPolicy` the problem?** A loaded image with `:latest` or `Always` is pulled from
the internet and fails. Use a fixed tag + `IfNotPresent`.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ErrImagePull` for a local image | Not loaded, or `imagePullPolicy: Always` / `:latest` | `kind load …`; `IfNotPresent` with a fixed tag |
| Cluster creation hangs | Low resources / cgroup issues | `docker info`; free RAM; `--retain` and read logs |
| Pods `Pending` | Node resources exhausted | `kubectl describe node`; lower requests |
| `kubectl` talks to the wrong cluster | Tool switched your context | `kubectl config current-context` / `use-context` |
| Too many open files / inotify errors | Host limits | `sysctl fs.inotify.max_user_watches=524288 fs.inotify.max_user_instances=512` |
| Port in use on create | Mapped host port taken | Change `hostPort` / `-p` |

## Security & best practices

- Local clusters are **not hardened**: never expose their API or ports to a network.
- **Practise prod rules locally**: PSA `restricted`, NetworkPolicies, non-root images.
  Catching it on kind is cheaper than in staging.
- **Pin node images** by digest to match your production Kubernetes minor version.
- **Delete clusters you're done with**: they keep memory and disk.

## Gotchas

- kind nodes are containers: `docker restart` of the host can leave a cluster broken. Recreate
  it; that's the point of throwaway clusters.
- `localhost` inside the cluster is not your laptop; `host.docker.internal` may work on Docker
  Desktop only.
- Each `kind load` copies the full image to every node: slow for big images.
- k3s defaults (Traefik, ServiceLB, local-path storage) differ from managed clouds.

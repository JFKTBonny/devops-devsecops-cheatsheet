# Kubernetes manifests cheatsheet: production-grade YAML

> What a Deployment, Service and NetworkPolicy must contain before they're fit for production,
> and why each field is there. Copy the skeletons, and keep the comments.

## Mental model

- **Pick the right workload kind:**

  | Kind | Use for |
  |---|---|
  | Deployment | Stateless apps, interchangeable pods |
  | StatefulSet (+ headless Service + `volumeClaimTemplates`) | Databases and brokers that need a stable name and their own disk |
  | DaemonSet | One pod per node (agents) |
  | Job / CronJob | Run to completion |

- **Three probes answer three questions.** *startup*: has it finished booting? *readiness*:
  may it receive traffic now? *liveness*: is it stuck, so restart it?
- **Requests schedule, limits cap.** Requests reserve capacity on a node; a container over
  its memory limit is OOM-killed, and one over its CPU limit is throttled.
- **Security is mostly `securityContext`**: who the process runs as and what it may do.
  Pod Security Admission enforces it per namespace.
- **NetworkPolicies are allow-lists per pod.** Once a pod is selected by a policy with
  `Egress`/`Ingress` in `policyTypes`, everything not listed is denied.

## Install & verify

The tools that check manifests before they reach a cluster:

```bash
kubeconform -v                     # offline schema validation
kubectl version --client           # --dry-run=server needs a cluster
checkov --version                  # security policy checks (see 21-checkov.md)
kubectl explain deployment.spec.template.spec.securityContext   # field docs, from your cluster's API
```

## Deployment skeleton (hardened)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
  labels: {app: api, app.kubernetes.io/part-of: shop}
spec:
  replicas: 2
  revisionHistoryLimit: 5
  strategy:
    rollingUpdate: {maxUnavailable: 0, maxSurge: 1}     # never drop below desired capacity
  selector:
    matchLabels: {app: api}                             # immutable after creation
  template:
    metadata:
      labels: {app: api}
    spec:
      automountServiceAccountToken: false               # no API token unless the app calls the API
      enableServiceLinks: false                         # no FOO_SERVICE_HOST/PORT env injection
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile: {type: RuntimeDefault}
      terminationGracePeriodSeconds: 30
      topologySpreadConstraints:                         # spread replicas across nodes
        - maxSkew: 1
          topologyKey: kubernetes.io/hostname
          whenUnsatisfiable: ScheduleAnyway
          labelSelector: {matchLabels: {app: api}}
      containers:
        - name: app
          image: registry.example.com/team/api@sha256:<digest>
          imagePullPolicy: IfNotPresent
          ports: [{name: http, containerPort: 8080}]
          env:
            - {name: LOG_LEVEL, value: info}
          envFrom:
            - secretRef: {name: api-secrets}
          resources:
            requests: {cpu: 100m, memory: 128Mi, ephemeral-storage: 64Mi}
            limits:   {cpu: "1",  memory: 256Mi, ephemeral-storage: 128Mi}
          startupProbe:
            httpGet: {path: /health, port: http}
            periodSeconds: 5
            failureThreshold: 36          # up to 3 min to boot before liveness counts
          readinessProbe:
            httpGet: {path: /ready, port: http}     # checks dependencies (DB reachable)
            periodSeconds: 10
          livenessProbe:
            httpGet: {path: /health, port: http}    # process only: never check dependencies here
            periodSeconds: 20
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            privileged: false
            capabilities: {drop: ["ALL"]}
          volumeMounts:
            - {name: tmp, mountPath: /tmp}
      volumes:
        - name: tmp
          emptyDir: {sizeLimit: 64Mi}
```

## Service, PodDisruptionBudget, HPA

```yaml
apiVersion: v1
kind: Service
metadata: {name: api}
spec:
  selector: {app: api}
  ports: [{name: http, port: 80, targetPort: http}]
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata: {name: api}
spec:
  minAvailable: 1                 # node drains keep at least one pod serving
  selector: {matchLabels: {app: api}}
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: {name: api}
spec:
  scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: api}
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: {name: cpu, target: {type: Utilization, averageUtilization: 70}}
```

## NetworkPolicy: one rule per arrow

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: api}
spec:
  podSelector: {matchLabels: {app: api}}
  policyTypes: ["Ingress", "Egress"]
  ingress:
    - from: [{podSelector: {matchLabels: {app: gateway}}}]
      ports: [{protocol: TCP, port: 8080}]          # the POD port, not the Service port
  egress:
    - ports: [{protocol: UDP, port: 53}, {protocol: TCP, port: 53}]   # DNS, both protocols
    - to: [{podSelector: {matchLabels: {app: postgres}}}]
      ports: [{protocol: TCP, port: 5432}]
```

A namespace-wide default deny to start from:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: default-deny}
spec:
  podSelector: {}
  policyTypes: ["Ingress", "Egress"]     # no rules = deny all
```

## Namespace with Pod Security Admission

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

## Recipes

**Wait for a dependency: an init container**
```yaml
initContainers:
  - name: wait-for-postgres
    image: postgres:18-alpine@sha256:<digest>        # has pg_isready
    command: ["sh", "-c", "until pg_isready -h postgres -p 5432 -t 2; do sleep 2; done"]
    securityContext: {allowPrivilegeEscalation: false, readOnlyRootFilesystem: true, capabilities: {drop: ["ALL"]}}
    resources: {requests: {cpu: 10m, memory: 16Mi}, limits: {cpu: 100m, memory: 64Mi}}
```
Better still, the app retries its dependencies itself. Init containers cover apps that can't.

**A probe for a worker with no HTTP port**
```yaml
livenessProbe:
  exec:
    command: ["sh", "-c", "test $(( $(date +%s) - $(stat -c %Y /tmp/alive) )) -lt 30"]
  periodSeconds: 20
```
The worker touches `/tmp/alive` from its main loop.

**Graceful shutdown behind a load balancer**
```yaml
lifecycle:
  preStop:
    exec: {command: ["sleep", "5"]}      # let endpoints update before SIGTERM
```

**Validate before applying**
```bash
kubeconform -strict -summary k8s/*.yaml           # schema check, offline
kubectl apply --dry-run=server -f k8s/            # admission + PSA check
checkov -d k8s/ --framework kubernetes            # security policy check
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Restarts during slow boots | Liveness fires before the app is up | Add a `startupProbe` |
| Cascade of restarts when the DB blips | Liveness checks the DB | Liveness = process only; dependencies go in readiness |
| `Forbidden: violates PodSecurity "restricted"` | Missing securityContext fields | Add every field of the skeleton above |
| App crashes on read-only root | It writes to `/tmp`, cache or config dirs | `emptyDir` mounts on exactly those paths |
| Throttled, slow but no OOM | CPU limit too low | Raise the CPU limit or drop it (keep requests) |
| Rolling update causes errors | No readiness probe / no preStop | Readiness on dependencies + `preStop` sleep |
| Image env var like `KAFKA_PORT=tcp://…` breaks config | Service links | `enableServiceLinks: false` |

## Security & best practices

- **Every container**: non-root, read-only root, `drop: ["ALL"]`, no privilege escalation,
  seccomp `RuntimeDefault`, requests + limits. Enforce it with PSA `restricted` and policy-as-code
  (Kyverno/Gatekeeper/Checkov).
- **Images by digest** in production; `imagePullPolicy: IfNotPresent` with digests.
- **Default-deny NetworkPolicies** per namespace, then one allow rule per real flow. Test both
  open and blocked paths.
- **ServiceAccount per app**, token not mounted unless needed, RBAC scoped to the namespace.
- **Secrets as files** over env vars where you can (env leaks through `/proc` and crash dumps).
- **Labels**: use the recommended `app.kubernetes.io/*` set for tooling and cost allocation.

## Gotchas

- `selector.matchLabels` is **immutable**: changing it means deleting the Deployment.
- The API server drops empty lists (`egress: []`), so `apply` reports changes forever. Leave
  them out: `policyTypes` without rules already denies.
- A headless Service's name resolves only to **ready** pods: dependants fail to resolve during
  cold start.
- `fsGroup` changes ownership of the whole volume on mount: slow on big volumes
  (`fsGroupChangePolicy: OnRootMismatch`).
- Memory units: `Mi` (mebibytes) ≠ `M` (megabytes). `m` in CPU = millicores.

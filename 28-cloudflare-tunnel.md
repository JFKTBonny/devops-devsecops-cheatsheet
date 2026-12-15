# Cloudflare Tunnel (cloudflared) cheatsheet

> Publish a local or private service on a public hostname **without opening any inbound
> port**: `cloudflared` dials out to Cloudflare's edge, and traffic comes back through that
> connection. Great for home labs, webhooks into private CI, and zero-trust access.

## Mental model

- **Outbound only:** cloudflared opens connections to Cloudflare (port **7844**, QUIC/UDP or
  HTTP2/TCP). The router and firewall stay closed.
- **Tunnel → public hostname → origin service.** `shop.example.com` → tunnel → `http://gateway:8080`.
- **Two ways to manage it:**

  | | Remotely managed (token) | Locally managed (config file) |
  |---|---|---|
  | Routes defined in | Cloudflare dashboard | `config.yml` |
  | Started with | `tunnel run --token <T>` | `tunnel run <name>` with `credentials-file` |
  | Fits | Containers, Kubernetes | Git-managed config |

- **TLS terminates at Cloudflare's edge.** The origin can be plain HTTP inside your network,
  but the browser sees HTTPS, so the app must know it's behind HTTPS (secure cookies,
  redirects).
- **Cloudflare Access** can put SSO in front of any hostname: zero trust for admin UIs.

## Install & verify

```bash
cloudflared --version
docker run --rm cloudflare/cloudflared:<version> --version
```

## Everyday commands

| Command | What it does |
|---|---|
| `cloudflared tunnel login` | Authorize this machine for a zone (writes `cert.pem`) |
| `cloudflared tunnel create shop` | Create a tunnel (writes `<UUID>.json` credentials) |
| `cloudflared tunnel list` | Tunnels and their connections |
| `cloudflared tunnel info shop` | Connectors, versions, edge locations |
| `cloudflared tunnel route dns shop shop.example.com` | Create the CNAME to the tunnel |
| `cloudflared tunnel run shop` | Run a locally managed tunnel |
| `cloudflared tunnel run --token "$TUNNEL_TOKEN"` | Run a remotely managed tunnel |
| `cloudflared tunnel --url http://localhost:8080` | Quick throwaway tunnel on a random `trycloudflare.com` URL |
| `cloudflared tunnel ingress validate` | Validate `config.yml` |
| `cloudflared tunnel ingress rule https://shop.example.com/x` | Which rule a URL matches |
| `cloudflared tunnel cleanup shop` / `delete shop` | Remove stale connections / the tunnel |
| `cloudflared service install` | Run as a systemd service |

## config.yml (locally managed)

```yaml
tunnel: <TUNNEL-UUID>
credentials-file: /etc/cloudflared/<TUNNEL-UUID>.json
metrics: 0.0.0.0:2000                # /ready and Prometheus metrics
ingress:
  - hostname: shop.example.com
    service: http://localhost:8084
  - hostname: jenkins.example.com
    path: ^/github-webhook/          # only the webhook is public
    service: http://localhost:8080
    originRequest:
      connectTimeout: 10s
  - hostname: grafana.example.com
    service: http://localhost:3000   # protect with Cloudflare Access
  - service: http_status:404         # mandatory catch-all, last
```

## Recipes

**Docker Compose sidecar (token mode)**
```yaml
  tunnel:
    image: cloudflare/cloudflared:<version>@sha256:<digest>
    command: tunnel --no-autoupdate --metrics 0.0.0.0:2000 run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN:?}
    read_only: true
    user: "65532:65532"
    cap_drop: [ALL]
    restart: unless-stopped
    profiles: [tunnel]
```
In the dashboard, set the public hostname's service to the **compose service name**
(`http://gateway:8080`).

**Kubernetes Deployment** (token in a Secret, readiness on `/ready`)
```yaml
containers:
  - name: cloudflared
    image: cloudflare/cloudflared:<version>@sha256:<digest>
    args: ["tunnel", "--no-autoupdate", "--metrics", "0.0.0.0:2000", "run"]
    envFrom: [{secretRef: {name: cloudflared-secrets}}]       # TUNNEL_TOKEN
    readinessProbe: {httpGet: {path: /ready, port: 2000}}
```
NetworkPolicy egress: DNS, the origin Service, and TCP/UDP 7844 + TCP 443 to the internet.
Run 2 replicas for HA: one tunnel can have several connectors.

**GitHub webhook into a private Jenkins**
Route only `^/github-webhook/` (or `/jenkins/github-webhook/`) publicly, set a webhook secret
in GitHub and in Jenkins, and keep the Jenkins UI behind Access or off the tunnel.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Error **1033** | Tunnel not connected (cloudflared down) | Start it; `cloudflared tunnel info`; check egress to 7844 |
| Error **530** | Hostname points at a tunnel with no healthy connector, or DNS misrouted | Connector logs; `tunnel route dns` |
| **502** from Cloudflare | cloudflared can't reach the origin | `curl` the origin from the cloudflared host/container; service name/port |
| QUIC failures, `failed to dial` | UDP 7844 blocked | `--protocol http2` (TCP) |
| Login works locally but not publicly | App sets `Secure` cookies only on HTTPS, or the reverse | Trust the proxy, `X-Forwarded-Proto`, `COOKIE_SECURE=true` behind the tunnel |
| Real client IP missing | App sees cloudflared's IP | Read `CF-Connecting-IP` / `X-Forwarded-For` from trusted proxies only |

## Security & best practices

- **The tunnel token is a credential**: anyone with it can serve your hostname. Store it as a
  secret, rotate it if leaked (refresh it in the dashboard).
- **Expose the minimum**: specific hostnames and paths, catch-all `http_status:404`.
- **Put Cloudflare Access (SSO) in front of admin UIs**; use WAF/rate-limit rules for public apps.
- **Run cloudflared hardened**: non-root (65532), read-only, no capabilities, pinned digest,
  `--no-autoupdate` (update by redeploying a new pinned version).
- **One tunnel per environment/cluster**: don't let two places serve the same hostname.
- The origin still needs its own auth: the tunnel is transport, not authorization.

## Gotchas

- Two connectors running the same tunnel **load-balance** between them: a test copy can
  steal production traffic.
- `trycloudflare.com` quick tunnels are public and unauthenticated: demos only.
- Uploads over 100 MB are limited by Cloudflare's plan limits, not by your server.
- Websockets work, but long idle connections can be cut: send keep-alives.

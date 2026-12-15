# Docker cheatsheet

> Build, run, debug and harden containers. The image you build here is what every later
> stage scans, signs and deploys, so its quality decides a lot downstream.

## Mental model

- **Image = read-only layers + metadata; container = an image plus a writable layer plus a
  running process.** Remove the container and its writable layer is gone, so keep data in
  volumes.
- **Each Dockerfile instruction makes a layer, cached by its inputs.** Order instructions
  from least to most frequently changed (dependencies before source code).
- **A container is just an isolated process** (namespaces + cgroups). PID 1 must handle
  signals, or `docker stop` waits 10 s and kills it.
- **Tags are mutable, digests are not.** `nginx:1.27` can change tomorrow;
  `nginx@sha256:…` never does.
- **BuildKit** (the default builder) gives parallel stages, cache mounts and build secrets.

## Install & verify

```bash
docker version            # client and server
docker info               # storage driver, cgroup version, rootless?
docker buildx version     # BuildKit / multi-arch
sudo usermod -aG docker $USER   # ⚠ docker group = root-equivalent; consider rootless Docker
```

## Everyday commands

### Images
| Command | What it does |
|---|---|
| `docker build -t app:1.0 .` | Build from `./Dockerfile` |
| `docker build -f docker/Dockerfile --target runtime -t app .` | Other file, stop at a stage |
| `docker build --build-arg VERSION=1.2 --no-cache .` | Pass an arg, ignore the cache |
| `docker buildx build --platform linux/amd64,linux/arm64 -t reg/app:1.0 --push .` | Multi-arch build and push |
| `docker images` / `docker image ls --digests` | List, with digests |
| `docker history --no-trunc app:1.0` | Layers and the commands that made them |
| `docker inspect app:1.0 --format '{{.Config.User}} {{.Config.Entrypoint}}'` | Read metadata |
| `docker tag app:1.0 reg.example.com/team/app:1.0` | Add a name |
| `docker push` / `docker pull` | Registry transfer |
| `docker save app:1.0 -o app.tar` / `docker load -i app.tar` | Image to/from a file |

### Containers
| Command | What it does |
|---|---|
| `docker run -d --name web -p 8080:8080 app:1.0` | Run in background, publish a port |
| `docker run --rm -it app:1.0 sh` | Throwaway interactive shell |
| `docker run --rm -it --entrypoint sh app:1.0` | Override the entrypoint |
| `docker run -e KEY=val --env-file .env -v data:/data app` | Env and a named volume |
| `docker ps -a` | All containers, including stopped |
| `docker logs -f --tail 100 --timestamps web` | Follow logs |
| `docker exec -it web sh` | Shell into a running container |
| `docker exec -u 0 -it web sh` | As root (debugging only) |
| `docker cp web:/app/log.txt .` | Copy files out/in |
| `docker stats` | Live CPU/mem/IO per container |
| `docker top web` | Processes inside |
| `docker inspect web --format '{{.State.Health.Status}}'` | Health status |
| `docker inspect web --format '{{json .NetworkSettings.Networks}}' \| jq` | Networks and IPs |
| `docker stop web && docker rm web` | Stop (SIGTERM, then SIGKILL after 10 s) and remove |

### Cleanup
| Command | What it does |
|---|---|
| `docker system df` | What uses disk |
| `docker image prune` | Dangling images |
| `docker image prune -a --filter 'until=168h'` | **⚠** Unused images older than a week |
| `docker builder prune --keep-storage 20GB` | Trim the build cache |
| `docker system prune` | **⚠** Stopped containers, unused networks, dangling images |
| `docker volume prune` | **⚠** Unused volumes = data |

## A production Dockerfile, annotated

```dockerfile
# syntax=docker/dockerfile:1.7
# 1. Pin the base by digest: reproducible, and scanners know exactly what you ship
FROM python:3.13-slim@sha256:<digest> AS build
WORKDIR /app
# 2. Dependencies first: this layer is cached until requirements change
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --prefix=/install -r requirements.txt

FROM python:3.13-slim@sha256:<digest> AS runtime
# 3. Patch the OS layer, no recommends, clean lists in the same layer
RUN apt-get update && apt-get upgrade -y && rm -rf /var/lib/apt/lists/*
# 4. A dedicated non-root user with a fixed high UID (matches runAsUser in Kubernetes)
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app
WORKDIR /app
COPY --from=build /install /usr/local
COPY --chown=app:app src/ ./src/
USER 10001
EXPOSE 8080
# 5. A healthcheck the platform can use
HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request,sys; urllib.request.urlopen('http://127.0.0.1:8080/health')" || exit 1
# 6. Exec form: the app is PID 1 and receives SIGTERM
ENTRYPOINT ["python", "-m", "src.main"]
```

Plus a `.dockerignore`: `.git`, `node_modules`, `.env`, `*.pem`, tests, local build output.

## Recipes

**Run like production: hardened flags**
```bash
docker run --rm --read-only --tmpfs /tmp \
  --user 10001:10001 --cap-drop ALL --security-opt no-new-privileges \
  --memory 256m --cpus 0.5 --pids-limit 200 -p 8080:8080 app:1.0
```

**Build secrets without leaking them into layers**
```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
# Dockerfile:  RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

**Debug an image with no shell (distroless)**
```bash
docker run --rm -it --pid=container:web --network=container:web nicolaka/netshoot
docker debug web          # Docker Desktop / recent Docker: a toolbox attached to the container
```

**Lint and inspect**
```bash
docker run --rm -i hadolint/hadolint < Dockerfile     # Dockerfile linter (DL/SC rules)
#   ignore with a reason:  # hadolint ignore=DL3008   (above the line)
dive app:1.0                                           # layer-by-layer size explorer
```

**Get an image's digest for pinning**
```bash
docker buildx imagetools inspect python:3.13-slim --format '{{json .Manifest.Digest}}'
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Container exits immediately | Main process ended / crashed | `docker logs <c>`; `docker inspect <c> --format '{{.State.ExitCode}}'` |
| Exit code 137 | SIGKILL: OOM or `docker stop` timeout | `docker inspect --format '{{.State.OOMKilled}}'`; raise memory; handle SIGTERM |
| Exit code 139 | Segfault | Native lib / architecture mismatch (`--platform`) |
| `exec format error` | Wrong architecture, or a script without a shebang | Build for the right `--platform` |
| Stop takes 10 s | Shell-form CMD; PID 1 ignores SIGTERM | Exec form, or `--init` / tini |
| Cache never hits | `COPY . .` before installing dependencies | Copy dependency manifests first |
| `permission denied` on a volume | UID in container ≠ owner on host | `chown` to the container UID, or set `user:` |
| Can't reach the host from the container | `localhost` is the container | `host.docker.internal` (+ `--add-host=host.docker.internal:host-gateway` on Linux) |
| `no space left on device` | Images/cache piled up | `docker system df`, prune the build cache |

## Security & best practices

- **Non-root user with a fixed UID**, `--read-only` root, `--cap-drop ALL`,
  `no-new-privileges`. Never `--privileged`, never mount `/var/run/docker.sock` into
  untrusted containers (that is root on the host).
- **Minimal bases**: `-slim`, `-alpine`, distroless or `scratch`. Fewer packages = fewer CVEs.
- **Pin bases by digest** and rebuild regularly to pick up patches (Renovate/Dependabot).
- **Multi-stage builds**: compilers and build tools never reach the runtime image.
- **No secrets in images**: no `ENV PASSWORD=…`, no `COPY .env`. `docker history` shows them.
  Use BuildKit secrets.
- **Scan, SBOM, sign** every image in CI: [20-trivy.md](20-trivy.md),
  [22-syft-grype-cosign.md](22-syft-grype-cosign.md).
- **Resource limits** on every container (`--memory`, `--cpus`, `--pids-limit`).

## Gotchas

- `ADD` auto-extracts archives and fetches URLs: use `COPY` unless you mean that.
- `apt-get update` in its own `RUN` layer gets cached and goes stale: combine it with `install`.
- `-p 8080:8080` binds to **all interfaces** and bypasses UFW. Use `-p 127.0.0.1:8080:8080`
  for local-only.
- `latest` is just a tag, not "newest": never deploy it.
- Alpine uses musl, not glibc: some binaries (and DNS behaviour) differ.

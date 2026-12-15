# Nginx cheatsheet

> Web server, reverse proxy, TLS terminator, load balancer and rate limiter. Often the first
> thing a request touches, so it's also where many security headers and limits belong.

## Mental model

- **Contexts nest:** `main` → `events` / `http` → `server` (a virtual host, chosen by
  `listen` + `server_name`) → `location` (chosen by URI).
- **Location matching order:** exact `=` → longest prefix with `^~` → regex `~`/`~*` in file
  order → longest plain prefix.
- **Master + workers:** `nginx -s reload` re-reads config with **zero downtime** if it's valid.
  Always `nginx -t` first.
- **Directives inherit downward**, except `add_header`, which is **replaced** (not merged) if a
  lower level defines any `add_header`.
- **`proxy_pass` with or without a URI part** changes how the path is forwarded.

## Install & verify

```bash
nginx -v; nginx -V 2>&1 | tr ' ' '\n' | grep module     # version and compiled modules
sudo nginx -t                  # test config
sudo nginx -T                  # test and print the full effective config (all includes)
sudo systemctl reload nginx    # or: nginx -s reload
```

## Everyday commands

| Command | What it does |
|---|---|
| `nginx -t` | Validate syntax and files |
| `nginx -T \| less` | Dump the whole merged config |
| `nginx -s reload` | Graceful reload |
| `tail -f /var/log/nginx/access.log /var/log/nginx/error.log` | Watch logs |
| `curl -I -H 'Host: app.example.com' http://127.0.0.1/` | Test a vhost locally |
| `curl -vk --resolve app.example.com:443:127.0.0.1 https://app.example.com/` | Test TLS vhost before DNS |
| `openssl s_client -connect 127.0.0.1:443 -servername app.example.com` | Inspect the served certificate |

## Reverse proxy with TLS: a solid server block

```nginx
# /etc/nginx/conf.d/app.conf
upstream app_backend {
    server 127.0.0.1:8080;
    keepalive 32;
}

server {
    listen 80;
    server_name app.example.com;
    return 301 https://$host$request_uri;          # force HTTPS
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers off;
    ssl_session_cache shared:SSL:10m;

    server_tokens off;
    client_max_body_size 10m;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Content-Security-Policy "default-src 'self'; frame-ancestors 'none'" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout 60s;
    }
}
```

## Recipes

**Path prefix routing (e.g. `/jenkins/` to an app on 8080)**
```nginx
location /jenkins/ {
    proxy_pass http://127.0.0.1:8080;      # no URI part: /jenkins/x is forwarded as /jenkins/x
}
location /api/ {
    proxy_pass http://127.0.0.1:9000/;     # URI part "/": /api/x is forwarded as /x
}
```

**WebSockets**
```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }
location /ws/ {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 1h;
}
```

**Rate limiting a login endpoint**
```nginx
# http {} context
limit_req_zone $binary_remote_addr zone=login:10m rate=5r/m;
# server {} context
location = /login {
    limit_req zone=login burst=5 nodelay;
    limit_req_status 429;
    proxy_pass http://app_backend;
}
```

**Load balancing with health-aware failover**
```nginx
upstream api {
    least_conn;
    server 10.0.0.11:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.12:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.13:8080 backup;
}
```

**Let's Encrypt**
```bash
sudo certbot --nginx -d app.example.com                     # HTTP-01, edits the config
sudo certbot certonly --manual --preferred-challenges dns -d '*.example.com'   # wildcard (DNS-01)
sudo certbot renew --dry-run
```

**Structured JSON access logs** (for Loki/ELK)
```nginx
log_format json escape=json '{"time":"$time_iso8601","remote":"$remote_addr","method":"$request_method",'
                            '"uri":"$request_uri","status":$status,"bytes":$body_bytes_sent,'
                            '"rt":$request_time,"upstream_rt":"$upstream_response_time","ua":"$http_user_agent"}';
access_log /var/log/nginx/access.json json;
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `502 Bad Gateway` | Upstream down/refused, wrong port, SELinux | error.log: `connect() failed`; `curl` the upstream; `setsebool -P httpd_can_network_connect 1` |
| `504 Gateway Timeout` | Upstream too slow | Raise `proxy_read_timeout`, or fix the slow endpoint |
| `413 Request Entity Too Large` | Body over the limit | `client_max_body_size` |
| Wrong site served | `server_name` doesn't match; default server catches it | `nginx -T`; set `default_server` explicitly |
| Headers missing on some paths | `add_header` in a `location` replaces inherited ones | Repeat them, or use an `include` snippet |
| Redirect loop behind a proxy/CDN | App sees HTTP, redirects to HTTPS forever | Pass `X-Forwarded-Proto`; configure the app to trust it |
| App generates wrong URLs | Missing `Host` / prefix headers | `proxy_set_header Host $host`; app's base URL setting |
| `could not build server_names_hash` | Many/long names | `server_names_hash_bucket_size 128;` |

## Security & best practices

- **TLS 1.2+ only**, HSTS, OCSP stapling, auto-renewed certificates, expiry monitored.
- **Security headers** on every response (`always`), `server_tokens off`.
- **Rate-limit** auth endpoints and APIs; set body size and timeouts.
- **Don't expose admin backends** (Jenkins, Grafana…) without auth; restrict with `allow`/`deny`
  or an auth proxy / SSO.
- **Run as an unprivileged user**, keep config in Git, test with `nginx -t` in CI.
- **Real client IP behind a CDN/tunnel**: `set_real_ip_from <CDN ranges>; real_ip_header CF-Connecting-IP;`
  (only trust known proxy ranges).

## Gotchas

- A trailing slash in `proxy_pass` **changes the forwarded path**.
- `if` inside `location` is famously surprising ("if is evil"): prefer `map` and separate locations.
- Variables in `proxy_pass` require a `resolver` directive for DNS names.
- `nginx -s reload` with a broken config keeps the **old** config running, so check `nginx -t`
  output, not just the reload exit code.

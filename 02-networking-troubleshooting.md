# Networking troubleshooting cheatsheet

> "It can't connect" is half of all incidents. Work up the layers: name → route → port →
> TLS → HTTP. These tools answer each question in seconds.

## Mental model

- **Debug in layers, in order:** DNS (does the name resolve?), routing (can packets get
  there?), TCP (is something listening, is a firewall dropping?), TLS (does the certificate
  match and is it trusted?), application (what does it answer?).
- **Refused ≠ timeout.** *Connection refused* = the host answered and nothing listens on that
  port. *Timeout* = packets are dropped: a firewall, a security group, a NetworkPolicy, or a
  wrong route.
- **Where you run the test matters.** From your laptop, from the node and from inside the pod
  are three different networks.
- **Ports below 1024** need root or `CAP_NET_BIND_SERVICE`; containers usually listen on 8080.

## Install & verify

```bash
sudo apt install -y curl dnsutils iproute2 netcat-openbsd openssl tcpdump mtr-tiny nmap
# inside a cluster, a throwaway toolbox pod:
kubectl run net --rm -it --image=nicolaka/netshoot -- bash
```

## Everyday commands

### DNS
| Command | What it does |
|---|---|
| `dig +short example.com` | A records only |
| `dig example.com AAAA` / `MX` / `TXT` / `CNAME` | Other record types |
| `dig @1.1.1.1 example.com` | Ask a specific resolver (bypasses local cache) |
| `dig +trace example.com` | Follow the delegation from the root |
| `dig -x 203.0.113.10` | Reverse lookup |
| `getent hosts example.com` | Resolve the way applications do (`/etc/hosts` + nsswitch) |
| `resolvectl status` | Which DNS servers systemd-resolved uses |
| `cat /etc/resolv.conf` | Resolver config (in a pod: `search` domains, `ndots:5`) |

### Routing & interfaces
| Command | What it does |
|---|---|
| `ip -br a` | Interfaces and addresses, brief |
| `ip r` / `ip r get 10.0.0.5` | Routing table / which route a destination takes |
| `mtr -rwc 50 example.com` | traceroute + ping combined: where loss starts |
| `ping -c 4 host` | Reachability (ICMP is often blocked: not conclusive) |
| `ip neigh` | ARP table |

### Ports & sockets
| Command | What it does |
|---|---|
| `ss -ltnp` | Listening TCP sockets with process |
| `ss -tanp state established '( dport = :5432 )'` | Established connections to Postgres |
| `ss -s` | Socket summary (TIME-WAIT storms) |
| `nc -zv host 443` | Is the port open? |
| `nc -zvw3 host 5432` | Same, 3 s timeout |
| `timeout 3 bash -c '</dev/tcp/host/443' && echo open` | Port test with no tools installed |
| `nmap -Pn -p 22,80,443 host` | Scan a few ports (**only on hosts you own**) |

### HTTP with curl
| Command | What it does |
|---|---|
| `curl -fsS https://x/health` | Fail on HTTP errors, silent but show errors (script-friendly) |
| `curl -v https://x` | Full exchange: DNS, TLS, headers |
| `curl -I https://x` | Headers only |
| `curl -L` | Follow redirects |
| `curl -o /dev/null -sw '%{http_code} %{time_total}s\n' URL` | Status and timing |
| `curl --resolve app.example.com:443:10.0.0.5 https://app.example.com` | Hit a specific IP with the right SNI/Host |
| `curl -H 'Host: app.local' http://10.0.0.5/` | Test a virtual host before DNS exists |
| `curl -X POST -H 'Content-Type: application/json' -d @body.json URL` | POST a JSON file |
| `curl -c jar -b jar URL` | Keep cookies between calls |
| `curl --retry 5 --retry-all-errors --retry-delay 2 URL` | Retry in scripts |

### TLS & certificates
| Command | What it does |
|---|---|
| `openssl s_client -connect host:443 -servername host </dev/null` | Handshake, chain, verify result |
| `… \| openssl x509 -noout -subject -issuer -dates -ext subjectAltName` | Who, issuer, expiry, SANs |
| `openssl x509 -in cert.pem -noout -text` | Decode a certificate file |
| `openssl s_client -connect host:443 -tls1_2` | Does it accept TLS 1.2? |
| `openssl req -new -newkey rsa:2048 -nodes -keyout k.pem -out r.csr` | Key + CSR |
| `openssl rand -hex 32` | A strong random secret |

### Capture
| Command | What it does |
|---|---|
| `sudo tcpdump -i any -nn port 5432` | Watch Postgres traffic |
| `sudo tcpdump -i any -nn 'tcp[tcpflags] & tcp-syn != 0' and host 10.0.0.5` | Only SYNs: are connections even attempted? |
| `sudo tcpdump -i any -w cap.pcap` | Save for Wireshark |

## Recipes

**Curl timing breakdown: where is the time going?**
```bash
curl -o /dev/null -s -w 'dns %{time_namelookup}  tcp %{time_connect}  tls %{time_appconnect}  ttfb %{time_starttransfer}  total %{time_total}\n' https://example.com
```

**Days until a certificate expires**
```bash
end=$(echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
echo $(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 )) days
```

**From inside a Kubernetes pod**
```bash
kubectl exec -it deploy/app -- sh -c 'nslookup postgres; nc -zv postgres 5432'
kubectl debug -it pod/app-xyz --image=nicolaka/netshoot --target=app   # ephemeral container sharing the pod's network
```

**Find what listens on a port, and since when**
```bash
sudo ss -ltnp 'sport = :8080'; ps -o pid,lstart,cmd -p <pid>
```

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Could not resolve host` | DNS | `dig`, check `/etc/resolv.conf`; in a pod check CoreDNS and NetworkPolicy egress to port 53 **UDP and TCP** |
| `Connection refused` | Nothing listening, or bound to `127.0.0.1` only | `ss -ltnp`; bind the app to `0.0.0.0` |
| Timeout | Firewall / security group / NetworkPolicy drops | `tcpdump` on both ends; check rules |
| `SSL: certificate verify failed` | Missing intermediate, wrong CA, expired, clock skew | `openssl s_client` and read `Verify return code`; check `date` |
| `certificate is not valid for <name>` | SAN doesn't include the name | Reissue the cert, or call the right hostname |
| Works with IP, fails with name | SNI / Host-based routing | `curl --resolve` |
| Intermittent failures in Kubernetes | `ndots:5` search lookups, conntrack | Use FQDNs with a trailing dot, check CoreDNS logs |
| HTTP 502 / 504 at the proxy | Upstream down or too slow | Proxy error log; upstream health; timeouts |

## Security & best practices

- **Default deny** at every layer (cloud SG, host firewall, Kubernetes NetworkPolicy), then
  allow each needed flow explicitly.
- **Never `curl -k`** in scripts or CI: fix the trust chain (`--cacert`) instead.
- **TLS 1.2+ only**; test with `testssl.sh` or SSL Labs. Monitor certificate expiry.
- **Scan only what you own**: `nmap` against third-party hosts can be illegal.
- **Don't expose admin ports** (databases, Redis, RabbitMQ UI, Kubernetes API): use a VPN, a
  bastion, `kubectl port-forward` or a zero-trust tunnel.

## Gotchas

- `ping` failing proves nothing: ICMP is often blocked. Test the actual TCP port.
- `localhost` inside a container is the container itself, not the host.
- `nslookup` uses its own resolver logic; `getent hosts` matches what applications see.
- NetworkPolicy DNS rules need **both UDP and TCP 53**: large answers fall back to TCP.
- Kubernetes Service port ≠ container port: policies match **pod ports**.

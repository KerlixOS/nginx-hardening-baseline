<p align="center">
  <img src="./nginx.jpg" alt="Nginx Reverse Proxy Hardening Baseline" width="100%" />
</p>

# Nginx Reverse Proxy Hardening Baseline

A minimal, production-ready Nginx reverse proxy configuration applying 5 essential security controls out of the box.

## Included Controls
- `server_tokens off;` — Prevents leaking Nginx version numbers in HTTP headers and default error pages.
- `TLSv1.2 / TLSv1.3 & HSTS` — Disables legacy TLS protocols and enforces HTTPS with `Strict-Transport-Security`.
- `Security Headers` — Adds `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` to mitigate clickjacking and MIME sniffing.
- `limit_req_zone` — Applies per-IP rate limiting (`10r/s` with burst control) to throttle brute-force bots and L7 floods.
- `client_max_body_size 10m;` — Caps request payload size and timeouts to protect upstream apps from oversized payloads and Slowloris-style attacks.

## Usage
1. Replace `example.com`, certificate paths, and `proxy_pass` target with your environment values.
2. Validate the configuration before reloading:
```bash
sudo nginx -t && sudo systemctl reload nginx
```

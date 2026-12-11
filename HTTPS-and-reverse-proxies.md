# HTTPS and reverse proxies

Mailrise has up to three ports, and each handles encryption differently:

| Port | What | Encryption out of the box |
|---|---|---|
| 8443 | Web interface | **HTTPS** with a self-signed certificate |
| 8025 | SMTP input | none (optional TLS, see [Send email to Mailrise](Send-email-to-Mailrise#encryption-tls)) |
| 8000 | Apprise API input | none (optional HTTPS certificate) |

## Why the browser warns about the web interface

On first start, Mailrise creates its own certificate in the data folder so the login page is encrypted from day one. Browsers don't trust self-made certificates, so they warn once. The connection is still encrypted. You have three ways to get rid of the warning:

1. **Accept it** in your browser. Fine for a home network.
2. **Give Mailrise a real certificate** (below).
3. **Put a reverse proxy in front** that gets a Let's Encrypt certificate automatically (below). This is the most common choice if you already run one.

## Option 2: use your own certificate

Mount the certificate files and point Mailrise at them:

```yaml
services:
  mailrise:
    # ...
    environment:
      MAILRISE_WEB: "1"
      MAILRISE_WEB_CERTFILE: /certs/fullchain.pem
      MAILRISE_WEB_KEYFILE: /certs/privkey.pem
    volumes:
      - config:/config
      - data:/data
      - ./certs:/certs:ro
```

The files must be readable by uid 999. Restart Mailrise after renewing them.

## Option 3: behind a reverse proxy

A reverse proxy (Caddy, Nginx Proxy Manager, Traefik, SWAG…) receives HTTPS on port 443 with a trusted certificate and forwards to Mailrise. There are two ways to connect it:

- **Proxy to `https://mailrise:8443`** and tell the proxy not to verify Mailrise's self-signed certificate. Nothing changes in Mailrise.
- **Turn Mailrise's own TLS off** and proxy to plain HTTP. Simpler for most proxies:

```yaml
    environment:
      MAILRISE_WEB: "1"
      MAILRISE_WEB_TLS: "off"
      MAILRISE_WEB_PORT: "8080"
      MAILRISE_WEB_FORWARDED_ALLOW_IPS: "*"
    ports:
      - "8025:8025"
      # don't publish 8080: only the proxy should reach it
```

What these do:

| Variable | Why |
|---|---|
| `MAILRISE_WEB_TLS: "off"` | The proxy does HTTPS, so Mailrise serves plain HTTP. |
| `MAILRISE_WEB_PORT: "8080"` | Plain HTTP on a different port, to avoid confusion. |
| `MAILRISE_WEB_FORWARDED_ALLOW_IPS: "*"` | Trust the proxy's `X-Forwarded-*` headers, so Mailrise knows the original request was HTTPS and sees real client IPs (used for the login lockout). Use the proxy's IP instead of `*` if you can. |

**Important:** with TLS off, the web interface only works **through** the HTTPS proxy. Login cookies are marked Secure, so signing in over plain `http://server:8080` fails. And don't publish port 8080 to your network, or the admin pages would be reachable without encryption.

Put Mailrise and the proxy on the same Docker network so the proxy can reach it by the name `mailrise`.

### Caddy

```
mailrise.example.com {
    reverse_proxy mailrise:8080
}
```

### Nginx Proxy Manager

Add a **Proxy Host**: domain `mailrise.example.com`, scheme `http`, forward hostname `mailrise`, port `8080`. On the **SSL** tab request a Let's Encrypt certificate and turn on **Force SSL**.

### Traefik (labels)

```yaml
    labels:
      traefik.enable: "true"
      traefik.http.routers.mailrise.rule: "Host(`mailrise.example.com`)"
      traefik.http.routers.mailrise.entrypoints: "websecure"
      traefik.http.routers.mailrise.tls.certresolver: "letsencrypt"
      traefik.http.services.mailrise.loadbalancer.server.port: "8080"
```

### Nginx

```nginx
server {
    listen 443 ssl;
    server_name mailrise.example.com;
    # ssl_certificate ...; ssl_certificate_key ...;

    location / {
        proxy_pass http://mailrise:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## The Apprise API behind a proxy

The API on port 8000 is plain HTTP and can be proxied the same way (for example `notify.example.com` → `mailrise:8000`). Clients then use `apprises://user:pass@notify.example.com/alerts`. Alternatively give it a certificate directly under **Inputs** → **Apprise API**.

## SMTP with TLS through Traefik

Let's Encrypt certificates are easiest to renew in a proxy. Traefik can terminate TLS for raw TCP, so Mailrise can stay in plain mode while devices connect with TLS on port 465:

```yaml
services:
  mailrise:
    image: ghcr.io/thelosmos/mailrise:latest
    # ...
    labels:
      traefik.tcp.routers.mailrise.rule: "HostSNI(`*`)"
      traefik.tcp.routers.mailrise.tls: "true"
      traefik.tcp.routers.mailrise.tls.certresolver: "letsencrypt"
      traefik.tcp.routers.mailrise.tls.domains[0].main: "mail.example.com"
      traefik.tcp.routers.mailrise.entrypoints: "mailsecure"
      traefik.tcp.services.mailrise.loadbalancer.server.port: "8025"
```

and in `traefik.yml`:

```yaml
entryPoints:
  mailsecure:
    address: ":465"
```

Devices then connect to `mail.example.com`, port 465, with SSL/TLS (TLS on connect).

## Should I expose Mailrise to the internet?

Generally **no**. Mailrise is built for your local network. If devices outside your network need to send, prefer a VPN (WireGuard, Tailscale). If you must expose a port, require [SMTP logins](Send-email-to-Mailrise#require-a-login) and TLS, protect the API with a token, and never expose the web interface without a proxy and a strong password.

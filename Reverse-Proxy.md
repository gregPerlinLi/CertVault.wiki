# Reverse proxy

[中文](Reverse-Proxy-CN)

This page shows how to put nginx, Caddy, Traefik or a Kubernetes ingress in front of CertVault for HTTPS. It is for operators. CertVault itself only speaks HTTP, on port 1888.

## What the proxy has to do

1. Terminate TLS for the address in `SERVER_BASE_URL`, e.g. `https://certvault.example.com`.
2. Forward every path of that host to port 1888. CertVault has to be at the root of the host, not below a path.
3. Send the client address and the original scheme in `X-Forwarded-For` and `X-Forwarded-Proto`.
4. Serve `/pki/` over plain HTTP as well, without redirecting it to HTTPS.
5. Leave port 1999 (health and metrics) unpublished.

## Paths

The simplest correct rule is to forward everything. If your proxy needs a list, these paths belong to CertVault:

| Path | Purpose |
|---|---|
| `/`, `/dashboard`, `/assets` and other files | Web UI |
| `/api` | REST API, including sign-in, OIDC callbacks (`/api/v1/auth/oauth/callback/…`) and the API description (`/api/docs`) |
| `/oauth2` | Start of a sign-in with an OIDC provider |
| `/pki` | CA certificates, revocation lists and Apple profiles, public |
| `/mcp` | AI clients, if MCP is enabled |
| `/oauth` | OAuth server; `/oauth/consent` is a page of the web UI |
| `/device` | Page of the web UI where the CLI code is entered |
| `/.well-known` | OAuth discovery. If the proxy answers `/.well-known/acme-challenge` itself, forward the rest |
| `/swagger-ui`, `/devcenter-api` | API documentation at `/swagger-ui/index.html`; `/devcenter-api` redirects there |

Unknown paths return the web UI, so a missing rule often shows up as an HTML page where JSON was expected.

## Why /pki/ needs plain HTTP

Certificates contain the addresses of the issuing CA and of its revocation list (CRL). Clients fetch both while they are still deciding whether to trust a certificate, and some fail if the address uses HTTPS or redirects to it. Set the addresses to a name that you can keep for years, because they stay in each certificate until it expires:

```bash
PKI_BASE_URL=http://pki.example.com
PKI_CRL_BASE_URL=http://pki.example.com
```

`pki.example.com` can point to the same proxy. Everything under `/pki/` is signed, public data.

## nginx

```nginx
upstream certvault {
    server 127.0.0.1:1888;
}

server {
    listen 80;
    server_name certvault.example.com pki.example.com;

    location /pki/ {
        proxy_pass http://certvault;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location / {
        return 301 https://certvault.example.com$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name certvault.example.com;

    ssl_certificate     /etc/nginx/tls/tls.crt;
    ssl_certificate_key /etc/nginx/tls/tls.key;

    location / {
        proxy_pass http://certvault;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }

    location = /mcp {
        proxy_pass http://certvault;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
        proxy_read_timeout 120s;
    }
}
```

`tls.crt` must contain the certificate followed by its intermediate CAs. The block for `/mcp` is only needed for AI clients: answers may be streamed, so nginx must not collect them first.

Check and load the configuration with `nginx -t && nginx -s reload`.

## Caddy

```caddyfile
certvault.example.com {
	reverse_proxy 127.0.0.1:1888
}

http://certvault.example.com, http://pki.example.com {
	handle /pki/* {
		reverse_proxy 127.0.0.1:1888
	}
	handle {
		redir https://certvault.example.com{uri} permanent
	}
}
```

Caddy sets the forwarded headers itself and gets a public certificate if the host is reachable from the internet. To use a certificate from your own CA, add `tls /etc/caddy/tls.crt /etc/caddy/tls.key` to the first block. Check with `caddy validate --config /etc/caddy/Caddyfile`.

## Traefik

`traefik.yml`:

```yaml
entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"
providers:
  file:
    filename: /etc/traefik/dynamic.yml
```

`dynamic.yml`:

```yaml
http:
  routers:
    certvault:
      rule: "Host(`certvault.example.com`)"
      entryPoints: [websecure]
      service: certvault
      tls: {}
    certvault-pki:
      rule: "(Host(`certvault.example.com`) || Host(`pki.example.com`)) && PathPrefix(`/pki/`)"
      entryPoints: [web]
      service: certvault
    certvault-redirect:
      rule: "Host(`certvault.example.com`)"
      entryPoints: [web]
      middlewares: [to-https]
      service: certvault
  middlewares:
    to-https:
      redirectScheme:
        scheme: https
        permanent: true
  services:
    certvault:
      loadBalancer:
        servers:
          - url: "http://127.0.0.1:1888"
tls:
  certificates:
    - certFile: /etc/traefik/tls/tls.crt
      keyFile: /etc/traefik/tls/tls.key
```

Do not configure a redirect for the whole `web` entry point: it would also catch `/pki/`.

## Kubernetes ingress

The chart creates the ingress; [Deployment on Kubernetes](Deployment-Kubernetes) has a complete example with two hosts. The host for `/pki/` is not listed under `tls`, so that the ingress controller does not redirect it to HTTPS. If your controller redirects all hosts, turn that off for this one.

The ingress controller must see the real client address. If a load balancer in front of it replaces the address, every sign-in appears to come from the load balancer.

## Client addresses

`SERVER_FORWARD_HEADERS_STRATEGY` decides whether CertVault believes the forwarded headers. The address ends up in the sessions, the audit log and some rate limits.

| Value | Behaviour | Use it when |
|---|---|---|
| `native` (default) | Believes the headers if the connection comes from a private or loopback address | The proxy is on the same host or in a private network |
| `framework` | Believes the headers from everyone | The proxy reaches CertVault from a public address, and nobody else can reach port 1888 |
| `none` | Ignores the headers | There is no proxy |

With `native`, CertVault reads `X-Forwarded-For` from right to left and skips private addresses. If your users have private addresses, a client could therefore add a false address in front. Let the first proxy replace the header, as in the nginx example (`$remote_addr`), instead of appending to it.

## Check it

```bash
# 200, JSON with your address as "issuer" (only with the OAuth server enabled)
curl -s https://certvault.example.com/.well-known/oauth-authorization-server

# 200 over plain http, no redirect
curl -sI http://pki.example.com/pki/crl/<ca-uuid>.crl

# 301 to https
curl -sI http://certvault.example.com/
```

Then sign in and look at the address of your session under **Security**. It must be the address of your computer, not that of the proxy.

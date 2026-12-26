# 反向代理

[English](Reverse-Proxy)

本页说明如何用 nginx、Caddy、Traefik 或 Kubernetes Ingress 为 CertVault 提供 HTTPS。面向运维人员。CertVault 自身只提供 HTTP，端口为 1888。

## 代理需要做什么

1. 为 `SERVER_BASE_URL` 中的地址（例如 `https://certvault.example.com`）处理 TLS。
2. 把该域名下的所有路径转发到端口 1888。CertVault 必须位于域名根路径，不能放在子路径下。
3. 用 `X-Forwarded-For` 和 `X-Forwarded-Proto` 传递客户端地址和原始协议。
4. `/pki/` 同时通过普通 HTTP 提供，不要重定向到 HTTPS。
5. 不要对外开放端口 1999（健康检查与指标）。

## 路径

最稳妥的做法是全部转发。如果代理必须逐条列出，以下路径属于 CertVault：

| 路径 | 用途 |
|---|---|
| `/`、`/dashboard`、`/assets` 及其他文件 | 网页 |
| `/api` | REST API，包括登录、OIDC 回调（`/api/v1/auth/oauth/callback/…`）和 API 描述（`/api/docs`） |
| `/oauth2` | 发起第三方登录 |
| `/pki` | CA 证书、吊销列表和 Apple 描述文件，公开访问 |
| `/mcp` | AI 客户端（启用 MCP 时） |
| `/oauth` | OAuth 服务，其中 `/oauth/consent` 是网页的一部分 |
| `/device` | 输入 CLI 设备代码的网页 |
| `/.well-known` | OAuth 发现。如果代理自己处理 `/.well-known/acme-challenge`，请转发其余部分 |
| `/swagger-ui`、`/devcenter-api` | API 文档，位于 `/swagger-ui/index.html`，`/devcenter-api` 会跳转到这里 |

未知路径会返回网页，所以漏掉规则时，常见的现象是本该得到 JSON 却得到 HTML 页面。

## 为什么 /pki/ 要用普通 HTTP

证书中写有签发 CA 的下载地址，以及吊销列表（CRL，列出已作废证书的文件）的地址。客户端在判断是否信任证书的过程中就要下载它们，如果地址是 HTTPS 或被重定向到 HTTPS，有些客户端会下载失败。地址会一直留在证书中直到到期，请使用能保留多年的域名：

```bash
PKI_BASE_URL=http://pki.example.com
PKI_CRL_BASE_URL=http://pki.example.com
```

`pki.example.com` 可以指向同一个代理。`/pki/` 下的内容都是经过签名的公开数据。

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

`tls.crt` 要依次包含服务器证书和中间 CA 证书。`/mcp` 部分只有 AI 客户端需要：响应可能是流式的，nginx 不能先缓冲。

用 `nginx -t && nginx -s reload` 检查并加载配置。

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

Caddy 会自动设置转发头；如果域名可以从互联网访问，还会自动申请公共证书。要使用自己的 CA 签发的证书，在第一段中加入 `tls /etc/caddy/tls.crt /etc/caddy/tls.key`。用 `caddy validate --config /etc/caddy/Caddyfile` 检查。

## Traefik

`traefik.yml`：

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

`dynamic.yml`：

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

不要在整个 `web` 入口上配置重定向，否则 `/pki/` 也会被重定向。

## Kubernetes Ingress

Ingress 由 Chart 创建，[在 Kubernetes 上部署](Deployment-Kubernetes-CN)中有包含两个域名的完整例子。提供 `/pki/` 的域名没有列在 `tls` 下，这样 Ingress 控制器就不会把它重定向到 HTTPS。如果你的控制器会重定向所有域名，请为它单独关闭。

Ingress 控制器必须能看到真实的客户端地址。如果前面的负载均衡替换了地址，所有登录看起来都会来自负载均衡。

## 客户端地址

`SERVER_FORWARD_HEADERS_STRATEGY` 决定 CertVault 是否相信转发头。这个地址会出现在会话和审计日志中，部分限流也以它为准。

| 值 | 行为 | 适用情况 |
|---|---|---|
| `native`（默认） | 连接来自私有地址或本机时才相信转发头 | 代理在同一台主机或内网中 |
| `framework` | 相信任何来源的转发头 | 代理从公网地址连接，且其他人无法访问端口 1888 |
| `none` | 忽略转发头 | 没有代理 |

使用 `native` 时，CertVault 从右向左读取 `X-Forwarded-For`，并跳过私有地址。如果用户本身使用私有地址，客户端就可能在前面加上一个假地址。因此最外层的代理应当像 nginx 例子那样用 `$remote_addr` 覆盖这个头，而不是在后面追加。

## 检查

```bash
# 200，返回 JSON，issuer 是你的地址（仅在启用 OAuth 服务时）
curl -s https://certvault.example.com/.well-known/oauth-authorization-server

# 普通 http 下返回 200，没有重定向
curl -sI http://pki.example.com/pki/crl/<ca-uuid>.crl

# 301 到 https
curl -sI http://certvault.example.com/
```

然后登录，在**安全**页面查看自己会话的 IP 地址。它应当是你电脑的地址，而不是代理的地址。

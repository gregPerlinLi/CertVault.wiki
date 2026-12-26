# 应用授权（OAuth）

[English](Applications)

CertVault 可以作为 OAuth 2.1 授权服务器：AI 客户端等应用会打开你的浏览器，由你登录并选择允许的权限，应用不会接触到你的密码。每个用户都能为自己的账户授权应用；超级管理员可以查看和撤销所有人的授权，并修改相关设置。

本页讲的是其他应用访问 CertVault。如果要用外部账户登录 CertVault，见 [OIDC 提供商](OIDC-Providers-CN)。

## 处理授权请求

1. 在应用中发起连接。浏览器会打开**授权应用**页面，如未登录请先登录。
2. 核对是谁在请求（见下表）。
3. 在**允许此应用**下勾选权限。默认只勾选**只读**下的项目。
4. 点击**同意**；如果不是你发起的，点击**拒绝**。
5. 回到应用。

![名为 Example AI Client 的应用的授权页](images/app-consent.zh.png)

| 页面内容 | 说明 |
|---|---|
| **CertVault 官方** | 服务器内置的 CertVault CLI |
| **未验证的应用** | 其他所有应用。名称由应用自己填写，不能证明它的身份 |
| **当前账户** | 应用将以哪个账户的身份工作 |
| **应用来源** | 发布应用信息的网站，只有用网址标识自己的应用才会显示 |
| **授权后返回** | 授权结果发往哪里。`127.0.0.1` 或 `localhost` 表示你电脑上的程序 |
| **发起时间** | 请求的时间和来源 IP 地址 |

请求 10 分钟内有效，只能处理一次。之后页面会显示**请求已失效**，需要在应用中重新发起。

页面只列出你的角色能够授予的权限。应用的权限不会超过你账户当前的权限。

## 连接设备

在没有浏览器的电脑上，程序可以显示一个代码，由你在另一台设备上输入。服务器只对 CertVault CLI 提供这种方式。

> **注意：** CertVault CLI 2.0.0 还不支持这种登录方式，见 [CLI](CLI-CN)。

1. 打开 `https://certvault.example.com/device` 或终端中显示的链接，并登录。
2. 在**设备代码**中输入 8 个字母，点击**继续**。
3. 核对时间和 IP 地址是否与你的终端相符，勾选权限，点击**同意**。
4. 回到终端。

![连接设备页面，已输入代码](images/app-device.zh.png)

![CertVault CLI 的授权页](images/app-device-consent.zh.png)

只输入你自己终端里的代码。如果有人把代码发给你，那是想获得你账户的访问权限。输错 10 次后，最多需要等待 10 分钟。

## 查看和撤销应用

**我的账户 → API 与集成 → 已授权的应用**列出你授权过的应用，包括权限、授权的时间和来源，以及最近使用时间。

![已授权的应用：CertVault CLI 和一个 AI 客户端](images/app-list.zh.png)

1. 点击应用所在行的**撤销授权**。
2. 确认。应用会立即断开，需要重新授权才能使用。

如果要更改权限，请在应用中重新登录；列表中若还有旧的授权，再把它撤销。

修改密码不会撤销应用授权。如果账户可能已被盗用，请自行撤销。用户被删除时，其授权全部撤销。

超级管理员可以在**会话与令牌 → 已授权的应用**中查看所有用户的授权，并按应用或所有者搜索。

## 有效期

| 项目 | 有效期 | 能否修改 |
|---|---|---|
| 等待处理的请求、设备代码 | 10 分钟 | 否 |
| 授权码 | 2 分钟，只能用一次 | 否 |
| 访问令牌 | 1 小时 | **应用访问令牌有效期** |
| 刷新令牌 | 30 天，每次使用后重新计算 | **应用授权保持时间** |

应用会自动更新访问令牌。只要 30 天内至少使用一次，应用就会保持连接。

每个刷新令牌只能使用一次。如果已被替换的刷新令牌在 30 秒之后再次出现，说明它可能被人复制：CertVault 会撤销整个授权，并在[审计日志](Audit-Log-CN)中记录**检测到 OAuth 凭据重复使用**。

## 管理员设置

设置 `OAUTH_SERVER_ENABLED=true`（Helm：`oauthServer.enabled`）并重启，即可开启授权服务器。`SERVER_BASE_URL` 必须是对外的 https 地址，不带路径。每个授权都与这个地址绑定，更改地址后，所有应用都要重新授权。反向代理需要转发 `/oauth` 和 `/.well-known`，见[反向代理](Reverse-Proxy-CN)。

其余设置由超级管理员在**系统设置 → AI 客户端与 OAuth**中修改，不需要重启：

| 设置 | 环境变量 | 默认值 |
|---|---|---|
| **应用访问令牌有效期** | `OAUTH_ACCESS_TOKEN_TTL` | 1 小时 |
| **应用授权保持时间** | `OAUTH_REFRESH_TOKEN_TTL` | 30 天 |
| **允许客户端自行注册（DCR）** | `OAUTH_DCR_ENABLED` | 开启 |
| **读取客户端元数据文档（CIMD）** | `OAUTH_CIMD_ENABLED` | 开启 |
| **允许的元数据主机** | `OAUTH_CIMD_ALLOWED_HOSTS` | 空：任何公网主机 |

### 应用如何标识自己

- **CIMD**（客户端元数据文档）：应用提供一个网址，服务器从那里读取它的信息。授权页的**应用来源**会显示该网站的主机名。
- **DCR**（动态客户端注册）：应用先在你的服务器上注册，不需要访问外网。没有人授权的注册会在 7 天后删除。每个 IP 地址在每个副本上每小时最多注册 20 次。

许多客户端两种都支持，服务器提供 CIMD 时会优先使用。

### 何时关闭 CIMD

如果服务器无法直接访问客户端的网站，例如没有外网，或这些网站在你所在的地区无法访问，请关闭**读取客户端元数据文档（CIMD）**。读取文档时，服务器不使用 `https_proxy` 等代理变量。

出现这个问题时，连接会停在**无法处理授权请求**页面，服务器日志中有 `OAuth client metadata … not usable`。关闭 CIMD 后，客户端会改用 DCR，所以 DCR 要保持开启。之后在应用中移除此服务器，再重新添加。

关闭 CIMD 后，之前通过它授权的应用无法再更新访问令牌，需要重新授权。

如果只允许特定的客户端连接，可以在**允许的元数据主机**中填写它们的主机名，并关闭 DCR。两者都关闭时，只有 CertVault CLI 可以获得授权。

## 客户端开发者参考

CertVault 遵循 OAuth 2.1。所有客户端都是公开客户端：没有客户端密钥，必须使用 `S256` 方式的 PKCE。

| 端点 | 用途 |
|---|---|
| `GET /.well-known/oauth-authorization-server` | 授权服务器元数据（RFC 8414） |
| `GET /.well-known/oauth-protected-resource/mcp` | MCP 端点的元数据（RFC 9728） |
| `GET /.well-known/oauth-protected-resource/api` | REST API 的元数据 |
| `POST /oauth/register` | 动态客户端注册（RFC 7591） |
| `GET /oauth/authorize` | 授权请求 |
| `POST /oauth/device_authorization` | 设备代码（RFC 8628） |
| `POST /oauth/token` | 用授权码或刷新令牌换取令牌 |
| `POST /oauth/revoke` | 用授权的任一令牌撤销该授权（RFC 7009） |

- 令牌与一个资源绑定（RFC 8707）。自行注册或使用元数据文档的客户端，得到的令牌用于 `https://certvault.example.com/mcp`。只有客户端 `certvault-cli` 能得到用于 REST API（`https://certvault.example.com/api`）的令牌。自己的脚本请使用 [API 令牌](API-Tokens-CN)。
- scope 与令牌的具体权限同名。MCP 可用的有 `ssl:read`、`ca:read`、`tools`、`ssl:issue`、`ssl:renew`、`ssl:comment` 和 `ssl:privkey`。不传 `scope` 时会请求全部。用户可能只授予一部分，请以令牌响应中的 `scope` 为准。
- 返回地址必须是 https；或 `127.0.0.1`、`[::1]`、`localhost` 上的 http，端口不限；或使用 `cursor`、`vscode`、`vscode-insiders` 协议。
- 授权响应中包含 `iss`（RFC 9207），请与元数据中的 issuer 核对。
- 刷新时两个令牌都会更换，之前的访问令牌立即失效。请先保存新的令牌再使用。
- 未认证的 `/mcp` 请求会收到 401，响应头 `WWW-Authenticate` 中有元数据的地址。

### 浏览器流程

```mermaid
sequenceDiagram
    participant C as 应用
    participant B as 浏览器
    participant S as CertVault
    C->>S: POST /mcp，不带令牌
    S-->>C: 401 和元数据地址
    C->>S: 读取元数据
    S-->>C: 端点和 scope
    opt 客户端使用 DCR
        C->>S: POST /oauth/register
        S-->>C: client_id
    end
    C->>B: 打开 /oauth/authorize，带 PKCE challenge
    B->>S: 授权请求
    opt 客户端使用 CIMD
        S->>S: 从客户端的网站读取文档
    end
    S-->>B: 登录页和授权页
    B->>S: 同意，附所选权限
    S-->>B: 重定向，带 code、state 和 iss
    B->>C: 授权码
    C->>S: POST /oauth/token，带授权码和 PKCE verifier
    S-->>C: 访问令牌和刷新令牌
    C->>S: POST /mcp，带访问令牌
```

### 设备流程

```mermaid
sequenceDiagram
    participant C as 终端中的 CLI
    participant S as CertVault
    participant U as 用户的浏览器
    C->>S: POST /oauth/device_authorization
    S-->>C: device_code、user_code 和验证地址
    C->>U: 显示代码和地址
    loop 每 5 秒
        C->>S: POST /oauth/token，带 device_code
        S-->>C: authorization_pending
    end
    U->>S: 打开 /device，登录并输入代码
    S-->>U: 授权页
    U->>S: 同意，附所选权限
    C->>S: POST /oauth/token，带 device_code
    S-->>C: 访问令牌和刷新令牌
```

如果客户端请求过于频繁，会收到 `slow_down`。

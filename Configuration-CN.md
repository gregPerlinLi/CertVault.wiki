# 配置参考

[English](Configuration)

本页列出 CertVault 的全部设置，包括环境变量、对应的 Helm 值和默认值。面向运维人员；其中一部分也可以由超级管理员在网页中修改。

## 设置从哪里来

1. 在**系统设置**中保存的值优先，立即生效，其他副本约 10 秒内同步。
2. 其次是环境变量。Helm Chart 会把 values 转换成这些变量。它们只在启动时读取，修改后需要重启。
3. 都没有时使用默认值。

如果修改环境变量没有效果，多半是该项已在网页中修改过。页面会标出**已在网页修改**，选择**恢复为环境变量的值**即可还原。见[系统设置](System-Settings-CN)。

![系统设置中的登录与会话部分，每项下方标有对应的环境变量](images/ops-settings.zh.png)

表格中的“网页”表示该项也可以在**系统设置**中修改。默认值以 `prod` 配置为准，Chart 的默认值不同时写在“Chart：”之后。时长写作 `30s`、`15m`、`1h` 或 `7d`。

## 基本

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `springBoot.profile` | `dev` | 请使用 `prod`。`dev` 会开放全部管理端点，并内置一把公开的加密密钥 |
| `SERVER_BASE_URL` | `server.baseUrl` | 空；Chart：`http://127.0.0.1:1888` | 用户在浏览器中打开的地址，不带路径。用于 OIDC 回调、通行密钥、OAuth、私钥下载链接和证书中的 CA 链接 |
| `SERVER_FORWARD_HEADERS_STRATEGY` | `server.forwardHeadersStrategy` | `native` | 是否信任 `X-Forwarded-*`：`native`、`framework` 或 `none`，见[反向代理](Reverse-Proxy-CN) |
| `SPRING_SERVER_PORT` | `service.ports.business` | `1888` | 网页与 API 的端口 |
| `SPRING_API_DOCS_ENABLED` | `apiDocs.enabled` | `true` | 提供 API 文档：`/swagger-ui/index.html`，以及 `/api/docs` 处的描述文件 |

## 数据库

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `DATABASE_TYPE` | `database.type` | `mysql`；Chart：`postgresql` | `mysql` 或 `postgresql`，决定使用哪套迁移脚本 |
| `SPRING_DATASOURCE_DRIVER` | 由 Chart 设置 | `com.mysql.cj.jdbc.Driver` | PostgreSQL 使用 `org.postgresql.Driver` |
| `SPRING_DATASOURCE_URL` | 由 Chart 根据 `postgresql.*` 或 `mysql.*` 设置 | 无，必填 | JDBC 地址 |
| `SPRING_DATASOURCE_USERNAME` | `<db>.auth.username` 或 `<db>.external.username` | `cert_vault`；Chart：`certvault` | 数据库用户 |
| `SPRING_DATASOURCE_PASSWORD` | `<db>.auth.password` 或 `<db>.external.password` | 无，必填 | 数据库密码 |

`<db>` 为 `postgresql` 或 `mysql`。

## 密钥

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `SPRING_RSA_PRIVATE_KEY` | `encrypt.rsa.key.privateKey` | 无，必填；Chart：自动生成 | 加密数据库中的私钥和 OIDC 客户端密钥。有数据之后绝不能更换 |
| `SPRING_RSA_PUBLIC_KEY` | `encrypt.rsa.key.publicKey` | 由私钥推导 | 不需要填写 |
| `AUTH_JWT_PRIVATE_KEY` | `auth.jwt.privateKey` | 临时密钥；Chart：自动生成 | 为访问令牌签名。多副本时必填 |
| `AUTH_JWT_PUBLIC_KEY` | `auth.jwt.publicKey` | 由私钥推导 | 不需要填写 |

私钥可以是 PEM 文件内容（PKCS#1 或 PKCS#8）、PEM 文件的单行 Base64，或 DER 的 Base64。没有设置新变量时，旧名称 `SPRING_PRIVATE_KEY` 和 `SPRING_PUBLIC_KEY` 仍然有效。

没有设置 `AUTH_JWT_PRIVATE_KEY` 时，每次启动都会生成一把新密钥。

## 初始账户

只在该用户名还不存在时有用。

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `SUPERADMIN_USERNAME` | `init.superadmin.username` | `superadmin` | 用户名 |
| `SUPERADMIN_DISPLAY_NAME` | `init.superadmin.displayName` | `Default Superadmin` | 显示名称 |
| `SUPERADMIN_EMAIL` | `init.superadmin.email` | `superadmin@certvault.example` | 邮箱 |
| `SUPERADMIN_PASSWORD` | `init.superadmin.password` | 随机生成并写入日志；Chart：`changeme` | 密码 |

## 登录与会话

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `AUTH_ACCESS_TOKEN_TTL` | `auth.jwt.accessTokenTtl` | `15m` | 网页 | 访问令牌有效期，网页会自动续期 |
| `AUTH_REFRESH_TOKEN_TTL` | `auth.refreshToken.ttl` | `7d` | 网页 | 没有操作时登录保持多久 |
| `AUTH_SESSION_RETENTION_DAYS` | `auth.session.retentionDays` | `90` | 网页 | 已结束会话的记录保留天数，`0` 为永久 |
| `AUTH_JWT_ISSUER` | `auth.jwt.issuer` | `certvault` | | 访问令牌中的签发者 |
| `AUTH_REFRESH_COOKIE_SECURE` | `auth.refreshToken.cookieSecure` | `true` | | 登录 Cookie 只通过 HTTPS 发送。只有使用普通 HTTP 时才设为 `false` |
| `AUTH_REFRESH_COOKIE_NAME` | `auth.refreshToken.cookieName` | `CV_REFRESH` | | Cookie 名称 |
| `AUTH_REFRESH_COOKIE_SAME_SITE` | `auth.refreshToken.cookieSameSite` | `Strict` | | `Strict`、`Lax` 或 `None` |
| `AUTH_CORS_ALLOWED_ORIGINS` | `auth.cors.allowedOrigins` | 空 | | 允许调用 API 的其他网站来源，用逗号分隔。自带的网页不需要 |

## 通行密钥

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `AUTH_PASSKEY_ENABLED` | `auth.passkey.enabled` | `true` | 网页 | 允许使用通行密钥，需要带域名的 https 地址 |
| `AUTH_PASSKEY_RP_ID` | `auth.passkey.rpId` | `SERVER_BASE_URL` 的域名 | 网页 | 通行密钥所属域名。更改后已有的通行密钥全部失效 |
| `AUTH_PASSKEY_RP_NAME` | `auth.passkey.rpName` | `CertVault` | 网页 | 浏览器中显示的名称 |
| `AUTH_PASSKEY_ORIGINS` | `auth.passkey.origins` | `SERVER_BASE_URL` | 网页 | 允许使用通行密钥的完整网址，用逗号分隔 |

## 第三方登录（OIDC / OAuth2）

在**系统设置**中添加提供商，见[第三方登录](OIDC-Providers-CN)。使用 Helm 时也可以写在 `oidc.providers` 中。

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `ENABLE_OIDC` | `oidc.enabled` | `true`；Chart：`false` | 是否使用环境变量中的提供商，不影响在网页中添加的 |
| `AUTH_OAUTH_SUCCESS_REDIRECT` | `auth.oauthSuccessRedirect` | `/` | 登录完成后浏览器跳转的位置 |

`OIDC_CLIENT_ID`、`OIDC_TOKEN_URI` 等用于配置单个提供商的 `OIDC_…` 变量只在 `dev` 配置下有效。

## 证书与吊销

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `PKI_BASE_URL` | `pki.baseUrl` | `SERVER_BASE_URL` | 网页 | 证书中签发 CA 下载链接（AIA）的地址前缀，为空则不写入 |
| `PKI_CRL_BASE_URL` | `pki.crlBaseUrl` | 空 | 网页 | 证书中吊销列表的地址前缀，例如 `http://pki.example.com`，为空则不写入 |
| `PKI_CRL_VALIDITY` | `pki.crlValidity` | `7d` | 网页 | 每份吊销列表的有效期 |
| `PKI_POLICY_OIDS` | `pki.policyOids` | `2.23.140.1.2.2` | 网页 | 写入 SSL 证书的策略 OID，用逗号分隔 |
| `PKI_CPS_URL` | `pki.cpsUrl` | 空 | 网页 | 证书业务规则说明的网址 |
| `PKI_PROFILE_IDENTIFIER` | `pki.profileIdentifier` | `SERVER_BASE_URL` 域名的倒写 | 网页 | Apple 描述文件标识前缀，例如 `com.example.certvault` |

这些内容在签发时写入证书，其中的地址在证书到期前不会改变，所以请选择能长期保留的地址，并使用普通 http。

## 审计日志

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `AUDIT_RETENTION_DAYS` | `audit.retentionDays` | `180` | 网页 | 记录保留天数，`0` 为永久 |
| `AUDIT_STDOUT` | `audit.stdout` | `true` | 网页 | 同时以 JSON 写入日志，见[监控](Monitoring-CN) |

## MCP（AI 客户端）

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `MCP_ENABLED` | `mcp.enabled` | `false` | | 提供 `/mcp`，见 [MCP](MCP-CN) |
| `MCP_PROTOCOL` | `mcp.protocol` | `stateless` | | `stateless`（2025 系列版本）或 `modern`（2026-07-28 版本） |
| `MCP_RATE_LIMIT_PER_MINUTE` | `mcp.rateLimitPerMinute` | `60` | 网页 | 每个令牌每分钟在每个副本上的请求数，`0` 为不限制 |
| `MCP_ISSUE_RATE_LIMIT_PER_MINUTE` | `mcp.issueRateLimitPerMinute` | `10` | 网页 | 每个令牌每分钟签发或续期的证书数，`0` 为不限制 |
| `MCP_PRIVKEY_LINK_TTL` | `mcp.privkeyLinkTtl` | `10m` | 网页 | 一次性私钥下载链接的有效期，最长 `1d` |
| `MCP_REQUEST_STATE_SECRET` | `mcp.requestStateSecret` | 空 | | 仅用于多副本的 `modern`：至少 32 字节，各副本相同 |

## OAuth 服务（AI 客户端与 CLI）

| 环境变量 | Helm 值 | 默认 | 网页 | 含义 |
|---|---|---|---|---|
| `OAUTH_SERVER_ENABLED` | `oauthServer.enabled` | `false` | | 允许应用通过浏览器登录。`SERVER_BASE_URL` 必须是不带路径的 https 地址，否则服务无法启动 |
| `OAUTH_ACCESS_TOKEN_TTL` | `oauthServer.accessTokenTtl` | `1h` | 网页 | 应用访问令牌有效期 |
| `OAUTH_REFRESH_TOKEN_TTL` | `oauthServer.refreshTokenTtl` | `30d` | 网页 | 应用超过这段时间未使用，需要重新授权 |
| `OAUTH_CIMD_ENABLED` | `oauthServer.cimd.enabled` | `true` | 网页 | 从客户端的网站读取元数据，需要服务器能直接访问外网 |
| `OAUTH_CIMD_ALLOWED_HOSTS` | `oauthServer.cimd.allowedHosts`（列表） | 空 | 网页 | 允许的元数据主机，子域名写作 `*.example.com`；为空则允许任何公网主机 |
| `OAUTH_DCR_ENABLED` | `oauthServer.dcr.enabled` | `true` | 网页 | 允许客户端自行注册 |

## GeoIP

登录记录中的地点根据 IP 地址查询。

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `GEOIP_TYPE` | `geoip.type` | `ip-api.com` | `ip-api.com` 会把 IP 地址发送给该服务；`mmdb` 使用本地文件 |
| `GEOIP_FILE_PATH` | `geoip.mmdb.mountPath` 和 `geoip.mmdb.subPath` | 镜像中没有可用的默认值 | GeoLite2 City 数据库的路径，使用 `mmdb` 时必填 |

## 日志与管理端口

| 环境变量 | Helm 值 | 默认 | 含义 |
|---|---|---|---|
| `SPRING_LOGGING_LEVEL_COM_GREGPERLINLI_CERTVAULT` | `springBoot.logging.level.com_gregperlinli_certvault` | `info`；Chart：`debug` | CertVault 的日志级别。`debug` 会记录每条数据库查询及其参数 |
| `SPRING_LOGGING_LEVEL_ORG_SPRINGFRAMEWORK` | `springBoot.logging.level.org_springframework` | `warn` | 框架的日志级别 |
| `SPRING_MANAGEMENT_SERVER_PORT` | `service.ports.management` | `1999` | 健康检查和指标的端口，不要对外开放 |
| `SPRING_MANAGEMENT_ENDPOINTS_INCLUDE` | `management.endpointsInclude` | `health,info,prometheus` | 该端口提供的端点（仅 `prod` 配置） |
| `SPRING_MANAGEMENT_HEALTH_SHOW_DETAILS` | `management.healthShowDetails` | `when-authorized` | `always` 会显示数据库、磁盘和吊销列表的状态（仅 `prod` 配置） |

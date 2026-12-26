# 故障排查

[English](Troubleshooting)

本页按现象列出常见问题、原因和解决办法。网页中的问题可以由用户或管理员处理；涉及配置、日志和数据库的问题需要服务器权限。

先看日志：`docker compose logs certvault`、`journalctl -u certvault` 或 `kubectl -n certvault logs deployment/certvault-cert-vault`。服务无法启动时，原因在最后一行以 `Caused by` 开头的内容中。

## 服务无法启动

| 日志内容 | 原因与解决办法 |
|---|---|
| `Invalid encryption key configuration (encrypt.rsa.key.*)` | 没有设置 `SPRING_RSA_PRIVATE_KEY`，或它不是 RSA 密钥，例如还是占位内容 `changeme`。见[使用 Docker 部署](Deployment-Docker-CN) |
| `password authentication failed for user` | 数据库密码错误。只改配置不会改变已有数据库中的密码 |
| `Validate failed: Migrations have failed validation` | 见[数据库迁移错误](#数据库迁移错误) |
| `The OAuth server needs an https SERVER_BASE_URL` 或 `… without a path` | 把 `SERVER_BASE_URL` 设为不带路径的公开 https 地址，或关闭 `OAUTH_SERVER_ENABLED` |
| `Failed to load GeoIP database` | `GEOIP_TYPE` 为 `mmdb`，但 `GEOIP_FILE_PATH` 处没有文件。挂载文件，或把类型改为 `ip-api.com` |
| `mcp.protocol must be stateless or modern` | 更正 `MCP_PROTOCOL` |

## 数据库迁移错误

**刚安装或修改配置后出现 `Validate failed: Migrations have failed validation`**：`DATABASE_TYPE` 与实际数据库不符，不设置时为 `mysql`。让 `DATABASE_TYPE`、`SPRING_DATASOURCE_DRIVER` 和 `SPRING_DATASOURCE_URL` 对应同一种数据库。

**类型正确，但同时出现 `Migration checksum mismatch`**：数据库曾由另一个构建更新，其迁移文件与当前版本不同。请使用上次运行的那个版本的官方镜像，不要修改 `flyway_schema_history` 表。

**迁移中途失败**，例如数据库用户不能建表，或在 MySQL 上不能创建存储过程：授予权限，恢复升级前的备份，再重新启动。MySQL 不会撤销失败迁移中已完成的部分。

**首次启动使用 PostgreSQL 时出现 `already exists, skipping` 警告**：正常现象。

**`has a version … that is newer than the latest available migration`**：在较新的数据库上启动了旧版本，见[备份与升级](Backup-and-Upgrade-CN)。

## 登录

### 提示 Login failed, username or password error

用户名或密码错误，或账户已被删除。通过第三方登录创建的账户在设置密码之前没有密码。超级管理员可以在**用户**页面用**重置密码**设置新密码。

### 刷新页面后需要重新登录

浏览器没有保存登录 Cookie。

- 地址以 `http://` 开头：Cookie 只通过 HTTPS 发送。请配置带 HTTPS 的[反向代理](Reverse-Proxy-CN)。没有 HTTPS 的测试环境可以设置 `AUTH_REFRESH_COOKIE_SECURE=false`。
- 浏览器阻止或清除了本站的 Cookie：请允许。

### 重启后或不定时出现登录失效、报错

如果日志中有 `JWT signing key is not configured (auth.jwt.private-key), a temporary key pair is generated`，说明每次启动都使用新密钥，多副本时每个副本的密钥也各不相同。

- 单个服务：已打开的页面会自动获取新令牌，但当时正在进行的第三方登录和通行密钥请求会失败，需要重做。
- 多个副本：只要请求落到另一个副本，就会提示 `Invalid or expired access token.`

把 `AUTH_JWT_PRIVATE_KEY` 设为固定的密钥，所有副本相同。

如果日志中有 `Refresh token reuse detected, revoking session`，说明登录 Cookie 的旧副本被再次使用，例如恢复了浏览器配置文件。为安全起见会话已结束，重新登录即可。如果找不到原因，请修改密码。

另外，超过**登录保持时间**（默认 7 天）没有操作，会话也会结束。

### 通行密钥不可用

登录页没有通行密钥选项时，在日志中搜索 `Passkeys are not available:`，后面就是原因：

| 原因 | 解决办法 |
|---|---|
| `SERVER_BASE_URL is not set` | 设为公开访问的地址 |
| `browsers need https` | 使用 https 地址，普通 http 只适用于 `localhost` |
| `browsers need a host name, not an IP address` | 使用域名 |
| `… is not within the domain …` | **所属域名**必须是访问地址的域名或它的上级域名 |
| `auth.passkey.origins needs full addresses such as https://…` | 在**允许的访问地址**中填写带 `https://` 的完整网址 |

如果没有这一行，说明通行密钥被关闭（**启用通行密钥**），或浏览器不支持。

如果通行密钥以前可用、现在被拒绝，说明域名变了。已有的通行密钥无法迁移，请用密码登录后重新添加。

### 第三方登录（OIDC）的问题

错误信息会显示在登录页，也会出现在日志的 `OIDC login rejected` 或 `OIDC login failed` 之后。

| 信息或现象 | 原因与解决办法 |
|---|---|
| 提供商提示回调地址不正确 | 在提供商处登记 CertVault 提供商设置中显示的地址，必须完全一致：`https://<域名>/api/v1/auth/oauth/callback/<标识>`。如果域名不对，更正 `SERVER_BASE_URL` |
| `The email address of the external account is not verified.` | 提供商必须返回 `email_verified: true`。在那边验证邮箱，或调整提供商的配置 |
| `The external account does not provide an email address.` | 在授权范围中加入 `email`，并确认账户有邮箱。GitHub 账户的邮箱必须公开 |
| `authorization_request_not_found` | 超过了 10 分钟、Cookie 被阻止、发起登录的地址与 `SERVER_BASE_URL` 不同，或各副本的 JWT 密钥不同 |
| `OIDC Disabled`，或没有登录按钮 | 没有启用的提供商。`ENABLE_OIDC=false` 会关闭环境变量中的提供商 |
| 设置中显示**不可用**，提示 `The client secret cannot be read. Enter it again.` | RSA 密钥变了。重新填写客户端密钥，并查看[私钥无法解密](#私钥无法解密) |
| `The server could not read the configuration of …` | CertVault 服务器无法访问提供商。检查 DNS 和防火墙，或手动填写端点 |

更多内容见[第三方登录](OIDC-Providers-CN)。

### 客户端 IP 地址不正确

所有会话都显示代理或负载均衡的地址，或显示不可能的地址。

1. 代理必须发送 `X-Forwarded-For`。
2. `SERVER_FORWARD_HEADERS_STRATEGY=native` 只相信来自私有地址的代理。如果代理使用公网地址，改用 `framework`，并阻止直接访问端口 1888。
3. 如果用户可以伪造地址，让最外层的代理覆盖这个头，而不是追加。见[反向代理](Reverse-Proxy-CN)。

## 没有超级管理员能够登录

以下操作都需要服务器和数据库的访问权限，请先备份。命令针对[使用 Docker 部署](Deployment-Docker-CN)中的 PostgreSQL；在 MySQL 上把 `"user"` 写作 `` `user` ``。

### 修改系统设置之后

在网页中保存的设置是 `system_setting` 表中的记录。删除记录后会恢复为环境变量的值，不需要重启，约 10 秒内生效。

1. 查看改过哪些设置，以及修改人和时间：

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "SELECT setting_key, setting_value, updated_by, updated_at FROM system_setting;"
```

2. 删除有问题的设置，例如通行密钥的所属域名：

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "DELETE FROM system_setting WHERE setting_key = 'auth.passkey.rp-id';"
```

3. 等日志出现 `System settings applied`，再登录。

### 修改第三方登录之后

在网页中保存的提供商是 `oidc_provider` 表中的记录。

1. 查看记录：

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "SELECT provider_id, enabled, updated_by FROM oidc_provider;"
```

2. 如果环境变量或 Helm 中也有这个提供商，删除它的记录，约 10 秒内会重新使用环境变量中的配置：

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "DELETE FROM oidc_provider WHERE provider_id = 'oidc';"
```

3. 如果它只在网页中配置过，不要删除，否则配置会丢失。只是被停用时，把该记录的 `enabled` 改为 `true`；其他情况按下一节找回超级管理员密码，再到网页中修正。

### 忘记超级管理员密码

如果还有其他超级管理员可以登录，在**用户**页面使用**重置密码**即可。

否则请注意：修改 `SUPERADMIN_PASSWORD` **不会**重置密码。CertVault 启动时只检查 `SUPERADMIN_USERNAME` 指定的账户是否存在，存在就不做任何改动。可以利用这一点创建第二个超级管理员：

1. 把以下变量设为一个从未使用过的用户名并重启。`SUPERADMIN_USERNAME` 在 `compose.yaml` 中修改，另外两个在 `.env` 中修改，然后执行 `docker compose up -d`：

```bash
SUPERADMIN_USERNAME=recovery
SUPERADMIN_EMAIL=recovery@example.com
SUPERADMIN_PASSWORD=a-temporary-password
```

2. 等日志出现 `Super admin account created successfully`。如果是 `Super admin account already exists, skipping creation`，说明用户名已被占用（包括已删除的账户），请换一个。
3. 用 `recovery` 登录，打开**用户**页面，对原来的超级管理员使用**重置密码**。如果设备丢失，勾选**同时移除该用户的通行密钥**。
4. 把 `SUPERADMIN_USERNAME` 改回原来的用户名并重启。
5. 用原来的超级管理员登录，在**用户**页面删除 `recovery`。

使用 Helm 时，修改 `init.superadmin.username`、`init.superadmin.email` 和 `init.superadmin.password`，再执行 `helm upgrade`。

## 修改环境变量没有效果

该项已在网页中修改过，网页中的值优先。打开**系统设置**，找到标有**已在网页修改**的项目，选择**恢复为环境变量的值**。另外，有些变量在当前运行配置下不存在，见[配置参考](Configuration-CN)。

## 私钥无法解密

导出私钥、签发或续期时提示 `Uncaught Internal Server Error`，日志中有 `input too large for RSA cipher.` 或其他解密错误，也可能出现 `Failed to sign the CRL of CA …`。

原因是当前配置的 RSA 密钥不是加密这些私钥时使用的那一把。常见情况：迁移时生成了新密钥、恢复数据库时没有恢复密钥、删除了 Helm 保存密钥的 Secret，或最初运行时没有设置 `SPRING_PROFILES_ACTIVE=prod`。

1. 停止签发证书，避免用错误的密钥加密新数据。
2. 找回原来的密钥：备份、旧的 `.env`，或名为 `<release>-cert-vault-keys` 的 Secret。
3. 把 `SPRING_RSA_PRIVATE_KEY` 设为它并重启。

如果原来的密钥已经不在，保存的私钥就丢失了。已安装的证书在到期前仍可使用。你需要新建 CA；如果以前导出过 CA 私钥，也可以重新导入。

## 证书与 CA

### 浏览器不信任证书

浏览器和操作系统不认识私有 CA。

- 在每台访问该服务的设备上安装**根 CA**，见[导出与安装](Export-and-Install-CN)。Firefox 可能使用自己的证书库。
- iPhone 和 iPad 还需要在**设置 > 通用 > 关于本机 > 证书信任设置**中打开完全信任。
- 如果提示名称不匹配，说明证书中没有你访问的域名。请重新申请，并在主题备用名称中加入它。
- Apple 设备不支持 Ed25519，请为它们使用 RSA 或 EC。

### 有的程序正常，有的报错：缺少证书链

服务器只发送了自己的证书，没有发送中间 CA。部分浏览器会自己下载缺少的证书，其他程序大多不会，并报错 `unable to get local issuer certificate` 等。

1. 查看服务器发送的内容：`openssl s_client -connect www.example.com:443 -servername www.example.com -showcerts`
2. 重新导出证书，选择**完整链**，并安装该文件。

[证书工具](Certificate-Tools-CN)会对这样的文件显示**证书链不完整**。

### 提示 Certificate expiry cannot exceed CA expiry

证书的到期时间不能晚于签发它的 CA。请缩短有效期，或先续期 CA。对于中间 CA，提示为 `Sub CA expiry cannot exceed parent CA expiry`。

### CA 已过期

CA 过期后，它下面的所有证书都会被拒绝，即使证书本身还没到期。

1. 在 **CA 证书**页面续期。如果根 CA 也过期了，从根 CA 开始。续期不会更换密钥，已签发的证书仍可使用。
2. 续期根 CA 后，在所有设备上重新安装它。
3. 续期中间 CA 后，重新以**完整链**导出相关证书，并安装到服务器。

如果提示 `This CA was issued outside this platform and cannot be renewed here`，请向它的签发者申请新证书。见 [CA 证书](CA-Certificates-CN)。

### 已吊销的证书仍被接受

- 包括多数浏览器在内的许多程序不检查私有 CA 的吊销列表（CRL）。nginx 等服务器只有配置了 CRL 文件才会检查，而且需要定期重新下载。
- 如果签发时 `PKI_CRL_BASE_URL` 为空，证书中就没有吊销列表地址，下次续期时才会写入。
- 客户端会一直使用已下载的列表，直到其 `Next Update` 时间，默认最长 7 天。
- 吊销列表的地址必须能通过普通 http 访问，不能重定向到 https：

```bash
curl -s http://pki.example.com/pki/crl/<ca-uuid>.crl | openssl crl -inform DER -noout -lastupdate -nextupdate
```

见[吊销](Revocation-CN)。

### CRL 没有更新，健康检查为 DOWN

每次吊销后，以及剩余有效期不足一半时，CertVault 都会签署新的列表。如果列表是旧的：

- 日志中有 `Failed to refresh the CRL of CA` 或 `Failed to sign the CRL of CA`：多半是 RSA 密钥不对，见[私钥无法解密](#私钥无法解密)。
- CA 过期的时间已超过列表的有效期。CertVault 不再自动更新这样的列表，但健康检查仍会计入，所以 `/actuator/health` 为 `DOWN`。访问一次 `/pki/crl/<ca-uuid>.crl` 就会签署新的列表，状态恢复为 `UP`，直到这份列表再次到期。

## AI 客户端、OAuth 与 CLI

| 现象 | 原因与解决办法 |
|---|---|
| `The MCP endpoint is not enabled on this server.`（404） | 设置 `MCP_ENABLED=true` 并重启 |
| 客户端得到 HTML 页面，或找不到登录方式 | 代理没有转发 `/mcp`、`/oauth` 或 `/.well-known`，或没有启用 OAuth 服务（`OAUTH_SERVER_ENABLED`） |
| 401 `An API token with the mcp permission is required` 或 `Sign in with OAuth, or send an API token…` | 客户端没有发送令牌。在客户端中登录，或填写令牌 |
| 403 `The API token does not have the mcp permission` | 编辑令牌，加上 `mcp` 权限 |
| 403 `Requests from web pages are not accepted by the MCP endpoint.` | 客户端运行在浏览器中，请改用桌面或命令行客户端 |
| 429 `Too many MCP requests for this token` | 等一分钟，或调高**每分钟请求上限** |
| 所有应用都需要重新授权 | `SERVER_BASE_URL` 改变了，授权与该地址绑定 |

### 无法处理授权请求

![授权页提示无法识别此应用](images/ops-oauth-error.zh.png)

Claude Code 等客户端用一个网址表明身份，CertVault 会从该网址读取它的信息（CIMD）。如果服务器无法访问这个网址，就会出现上面的页面，日志中有：

```text
OAuth client metadata https://… not usable: …: Name or service not known
```

服务器会直接连接，不使用 `https_proxy` 等变量，并且拒绝内网地址。

1. 如果允许服务器访问互联网，放行到日志中该主机 443 端口的连接。
2. 如果不允许，在**系统设置**中关闭**读取客户端元数据文档（CIMD）**，并保持**允许客户端自行注册（DCR）**开启。
3. 在客户端中移除此服务器，再重新添加。

如果日志中没有这一行，说明客户端的注册已被清理（7 天内没有授权就会清理），只做第 3 步即可；也可能是**允许的元数据主机**中没有该主机。

更多内容见 [MCP](MCP-CN) 和[应用](Applications-CN)。

## 找不到 API 文档

地址是 `/swagger-ui/index.html`（`/devcenter-api` 会跳转到这里），机器可读的描述在 `/api/docs`。其他地址，例如 Helm 安装后显示的 `/swagger-ui.html`，打开的是 CertVault 网页。如果正确的地址也打不开，检查 `SPRING_API_DOCS_ENABLED` 和代理转发的路径。

# 系统设置

[English](System-Settings)

超级管理员可以在**管理** → **系统设置**中调整 CertVault 的运行参数，不需要重启。第三方登录也在此页配置，见[第三方登录](OIDC-Providers-CN)。

## 生效规则

- 在这里保存的值优先于环境变量和 Helm 配置。恢复为环境变量的值之前，修改环境变量不起作用。
- 保存后立即生效，其他副本在约 10 秒内同步。
- 有效期类的修改只影响之后产生的会话、令牌和链接；证书签发类的设置不会改变已有证书。
- 每次修改都会连同修改前后的值记入[审计日志](Audit-Log-CN)。
- 只有在网页上登录的超级管理员可以使用，API 令牌和应用不能访问。

## 修改设置

![系统设置页，有一项修改未保存](images/settings-page.zh.png)

1. 设置项。**未保存**表示修改尚未生效，**已在网页修改**表示当前值是在此页保存的
2. 对应的环境变量
3. 恢复为环境变量的值
4. 检查并保存所有修改

操作步骤：

1. 修改一项或多项设置。
2. 点击**检查并保存**。
3. 核对修改前后的值。
4. 输入账户密码后点击**保存**，或点击**使用通行密钥确认**。

![保存对话框，显示修改前后的值和密码输入框](images/settings-review.zh.png)

所有修改会一起保存；只要有一项无效，就都不会保存。点击**放弃修改**可以撤销尚未保存的内容。

## 恢复为环境变量的值

![在此页保存过的设置，下方有恢复链接](images/settings-overridden.zh.png)

1. 点击输入框下方的**恢复为环境变量的值：…**。
2. 点击**检查并保存**并确认。

这里显示的是环境变量的值；没有设置环境变量时，显示内置默认值。

## 所有设置

此页和环境变量都没有设置时，使用下表的默认值。在环境变量中，时长写作 `30s`、`15m`、`1h` 或 `7d`，多个值用英文逗号分隔。

### 登录与会话

| 设置 | 环境变量与键 | 默认值 | 说明 |
|---|---|---|---|
| 访问令牌有效期 | `AUTH_ACCESS_TOKEN_TTL`、`auth.jwt.access-token-ttl` | `15m` | 到期后页面会自动续期，一般不需要修改。范围 1m 到 1d。 |
| 登录保持时间 | `AUTH_REFRESH_TOKEN_TTL`、`auth.refresh-token.ttl` | `7d` | 超过这段时间没有使用，需要重新登录。范围 5m 到 365d。 |
| 登录历史保留天数 | `AUTH_SESSION_RETENTION_DAYS`、`auth.session.retention-days` | `90` | 从登录时间算起，0 为永久保留。缩短后，超期记录会在一小时内删除，无法恢复。范围 0 到 36500。 |

### 通行密钥

| 设置 | 环境变量与键 | 默认值 | 说明 |
|---|---|---|---|
| 启用通行密钥 | `AUTH_PASSKEY_ENABLED`、`auth.passkey.enabled` | 开启 | 关闭后已添加的通行密钥会保留，但不能使用。 |
| 所属域名 | `AUTH_PASSKEY_RP_ID`、`auth.passkey.rp-id` | 空 | 只填域名，例如 example.com；留空则使用访问地址的域名。更改后，已有的通行密钥全部失效。 |
| 显示名称 | `AUTH_PASSKEY_RP_NAME`、`auth.passkey.rp-name` | `CertVault` | 浏览器提示中显示的网站名称。 |
| 允许的访问地址 | `AUTH_PASSKEY_ORIGINS`、`auth.passkey.origins` | 空 | 完整网址，例如 https://cv.example.com，多个用逗号分隔；留空则使用服务器地址。 |

### AI 客户端与 OAuth

| 设置 | 环境变量与键 | 默认值 | 说明 |
|---|---|---|---|
| 每分钟请求上限 | `MCP_RATE_LIMIT_PER_MINUTE`、`mcp.rate-limit-per-minute` | `60` | 每个令牌在每个副本上的 MCP 请求数，0 为不限制。范围 0 到 100000。 |
| 每分钟签发上限 | `MCP_ISSUE_RATE_LIMIT_PER_MINUTE`、`mcp.issue-rate-limit-per-minute` | `10` | 每个令牌通过 MCP 签发或续期的证书数，0 为不限制。范围 0 到 100000。 |
| 私钥下载链接有效期 | `MCP_PRIVKEY_LINK_TTL`、`mcp.privkey-link-ttl` | `10m` | AI 客户端给出的一次性链接。范围 1m 到 1d。 |
| 应用访问令牌有效期 | `OAUTH_ACCESS_TOKEN_TTL`、`oauth-server.access-token-ttl` | `1h` | 到期后应用会自动续期。范围 1m 到 1d。 |
| 应用授权保持时间 | `OAUTH_REFRESH_TOKEN_TTL`、`oauth-server.refresh-token-ttl` | `30d` | 应用超过这段时间未使用，需要重新授权。范围 1h 到 365d。 |
| 允许客户端自行注册（DCR） | `OAUTH_DCR_ENABLED`、`oauth-server.dcr.enabled` | 开启 | 服务器无法访问外网时需要开启。 |
| 读取客户端元数据文档（CIMD） | `OAUTH_CIMD_ENABLED`、`oauth-server.cimd.enabled` | 开启 | 需要服务器能直接访问客户端的网站，否则请关闭。 |
| 允许的元数据主机 | `OAUTH_CIMD_ALLOWED_HOSTS`、`oauth-server.cimd.allowed-hosts` | 空 | 多个用逗号分隔，子域名写作 *.example.com；留空则允许任何公网主机。 |

### 证书签发

| 设置 | 环境变量与键 | 默认值 | 说明 |
|---|---|---|---|
| CA 证书下载地址 | `PKI_BASE_URL`、`pki.base-url` | `SERVER_BASE_URL` 的值 | 写入证书的 AIA 扩展，供客户端补全证书链；留空则不写入。 |
| 吊销列表地址 | `PKI_CRL_BASE_URL`、`pki.crl-base-url` | 空 | 写入证书的 CRL 分发点，应使用长期稳定的 http 地址；留空则不写入。 |
| 吊销列表有效期 | `PKI_CRL_VALIDITY`、`pki.crl-validity` | `7d` | 剩余不到一半时自动重新签发。范围 2h 到 365d。 |
| 证书策略 OID | `PKI_POLICY_OIDS`、`pki.policy-oids` | `2.23.140.1.2.2` | 写入 SSL 证书，多个用逗号分隔；留空则不写入。 |
| CPS 地址 | `PKI_CPS_URL`、`pki.cps-url` | 空 | 证书业务规则说明的网址，可留空。 |
| Apple 描述文件标识 | `PKI_PROFILE_IDENTIFIER`、`pki.profile-identifier` | 空 | 例如 com.example.certvault；留空则由服务器地址生成。更改后，设备会把新文件当作另一个描述文件。 |

### 审计日志

| 设置 | 环境变量与键 | 默认值 | 说明 |
|---|---|---|---|
| 审计日志保留天数 | `AUDIT_RETENTION_DAYS`、`audit.retention-days` | `180` | 0 为永久保留。缩短后，超期记录会在每天凌晨删除，无法恢复。范围 0 到 36500。 |
| 输出到控制台 | `AUDIT_STDOUT`、`audit.stdout` | 开启 | 同时把每条记录以 JSON 写入标准输出，供日志系统收集。 |

修改以下设置前请注意：

- **所属域名**（通行密钥）：已添加的通行密钥会全部失效，请先确认用户有其他登录方式。
- **登录历史保留天数**和**审计日志保留天数**：缩短后，超期记录会永久删除，前者在一小时内，后者在服务器时间 03:30。
- **吊销列表地址**：会一直保留在证书中，直到证书到期。请使用能长期保持不变的普通 http 地址，见[吊销](Revocation-CN)。
- **Apple 描述文件标识**：更改后，设备会把新文件当作另一个描述文件，不会替换已安装的。

保存通行密钥的设置时，系统会检查域名与访问地址是否相符，浏览器不接受的组合无法保存。

## 仍需通过环境变量修改的内容

以下内容只在启动时读取：

- 数据库连接
- 加密密钥和签名密钥
- 服务器地址（`SERVER_BASE_URL`）
- 跨域来源和登录 Cookie
- MCP 和 OAuth 服务的开关（`MCP_ENABLED`、`OAUTH_SERVER_ENABLED`）

见[配置参考](Configuration-CN)。

## 因设置有误而无法登录

在此页保存的每个值对应数据库 `system_setting` 表中的一行。删除该行后，约 10 秒内会恢复为环境变量的值，不需要重启。

1. 备份数据库。
2. 查看已保存的值：

```sql
SELECT setting_key, setting_value, updated_by, updated_at FROM system_setting;
```

3. 删除有问题的那一行，例如：

```sql
DELETE FROM system_setting WHERE setting_key = 'auth.passkey.rp-id';
```

各项的键见上表。直接在数据库中所做的修改不会出现在审计日志中。

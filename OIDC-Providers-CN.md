# 第三方登录

[English](OIDC-Providers)

用户可以用 Keycloak、Authentik、GitHub 等处已有的账户登录 CertVault。本页说明超级管理员如何接入这类提供商。用户看到的登录过程，以及第三方身份如何对应到账户，见[登录与通行密钥](Sign-In-and-Passkeys-CN)。

> **注意：** 只添加你信任的提供商。控制提供商的人，可以登录任何与其“已验证邮箱”相同的 CertVault 账户，包括超级管理员。能在提供商处登录的新用户，会自动获得一个角色为“用户”的账户。

## 准备工作

- `SERVER_BASE_URL` 必须是 CertVault 对外的 https 地址，回调地址由它生成。
- CertVault 服务器自身必须能访问提供商，仅浏览器能访问是不够的。
- 提供商必须返回邮箱；使用 OpenID Connect 时，邮箱还必须标记为已验证。

OpenID Connect（OIDC）是建立在 OAuth2 之上的登录协议。支持它的提供商会公开自己的端点地址，CertVault 可以自动读取。

## 添加提供商

1. 打开**系统设置**，找到**第三方登录（OIDC / OAuth2）**。
2. 点击**添加提供商**。
3. 填写**显示名称**和**标识**。标识是回调地址的一部分，添加后不能修改。
4. 复制回调地址，在提供商处为 CertVault 新建客户端并登记该地址。
5. 填写提供商给出的**客户端 ID** 和**客户端密钥**。
6. 填写**签发者地址**，点击**自动读取**，核对填入的端点。
7. 输入账户密码后点击**保存**，或点击**使用通行密钥确认**。
8. 在隐私窗口中打开登录页，试用新的按钮。确认可用之前，不要在原来的窗口退出登录。

按钮会立即出现，其他副本约 10 秒内同步。

![表单上半部分：名称、标识、回调地址和客户端](images/oidc-form-client.zh.png)

## 字段说明

| 字段 | 必填 | 说明 |
|---|---|---|
| 显示名称 | 是 | 登录页按钮上显示为“使用 … 登录” |
| 标识 | 是 | 小写字母、数字、`-` 和 `_`，最多 50 个字符，以字母或数字开头 |
| 图标 | 否 | https 地址，或上传不超过 40 KB 的图片（PNG、JPEG、SVG 或 WebP） |
| 回调地址 | 仅显示 | `SERVER_BASE_URL` 加上 `/api/v1/auth/oauth/callback/` 和标识 |
| 客户端 ID | 是 | CertVault 在提供商处的名称 |
| 客户端密钥 | 否 | CertVault 在提供商处的密码。只有提供商没有给出密钥时才留空 |
| 授权范围 | 是 | CertVault 请求的内容，用逗号分隔。包含 `openid` 时使用 OIDC，否则使用普通 OAuth2。默认为 `openid,email,profile` |
| 客户端认证方式 | 是 | 发送密钥的方式：HTTP Basic（默认）或 POST。**自动读取**会一并选好 |
| 签发者地址 | 否 | 提供商的地址，**自动读取**时需要 |
| 授权端点 | 是 | 浏览器跳转到此处登录 |
| 令牌端点 | 是 | 服务器在此换取令牌 |
| 用户信息端点 | 不含 `openid` 时 | 服务器在此读取用户资料 |
| 公钥地址（JWKS） | 含 `openid` 时 | 用来校验提供商令牌的公钥 |
| 用户标识字段 | 否 | 一般留空：OIDC 用 `sub`，OAuth2 用 `id` |
| 启用 | | 关闭后，登录页不再显示此方式 |

**自动读取**会访问签发者地址下的 `/.well-known/openid-configuration`。如果服务器无法访问，或文档中的签发者与填写的不一致，读取就会失败。请原样复制提供商给出的签发者地址。

## 示例：Keycloak

以下示例使用 Keycloak 26.0，realm 名为 `example`，CertVault 地址为 `https://certvault.example.com`。截图中是运行在 `http://localhost:18083` 的测试环境，正式环境中两者都必须使用 https。

### 在 Keycloak 中创建客户端

1. 在管理控制台中选择 realm，打开 **Clients**。
2. 点击 **Create client**。**Client type** 保持 OpenID Connect，在 **Client ID** 中填写 `certvault`，点击 **Next**。
3. 打开 **Client authentication**，保持勾选 **Standard flow**，点击 **Next**。
4. 在 **Valid redirect URIs** 中填写回调地址：`https://certvault.example.com/api/v1/auth/oauth/callback/keycloak`。
5. 点击 **Save**。
6. 打开 **Credentials** 标签页，复制 **Client Secret**。

![Keycloak 新建客户端的登录设置，已填写回调地址](images/oidc-kc-client.zh.png)

### 在 CertVault 中添加

1. 点击**添加提供商**，填写：

| 字段 | 值 |
|---|---|
| 显示名称 | `Keycloak` |
| 标识 | `keycloak` |
| 客户端 ID | `certvault` |
| 客户端密钥 | 刚才复制的值 |
| 签发者地址 | `https://keycloak.example.com/realms/example` |

2. 点击**自动读取**，四个地址会自动填好。
3. 确认身份后点击**保存**。

![表单下半部分，端点已从 Keycloak 读取](images/oidc-form-endpoints.zh.png)

### 测试登录

在 CertVault 登录页点击**使用 Keycloak 登录**，然后登录。

![Keycloak 的登录页](images/oidc-kc-login.zh.png)

测试结果如下：

| Keycloak 用户 | 登录前的 CertVault | 结果 |
|---|---|---|
| `emma.lin`，邮箱 `emma@example.com` 已验证 | 已有使用该邮箱的账户 `emma` | 登录为 `emma`，并建立关联 |
| `olivia`，邮箱 `olivia@example.com` 已验证 | 没有账户 | 新建账户 `olivia`，角色为用户 |
| `peter`，邮箱未验证 | 没有账户 | 拒绝登录，提示“The email address of the external account is not verified.” |

遇到最后一种情况时，请在 Keycloak 中为该用户打开 **Email verified**，或让用户在那里验证邮箱。

## 普通 OAuth2，例如 GitHub

有些提供商不支持 OIDC。此时授权范围不要包含 `openid`，并手动填写端点。以 GitHub 为例，先在 GitHub 创建 OAuth app，把回调地址填为 callback URL，然后在 CertVault 中填写：

| 字段 | 值 |
|---|---|
| 授权范围 | `read:user,user:email` |
| 签发者地址 | 留空 |
| 授权端点 | `https://github.com/login/oauth/authorize` |
| 令牌端点 | `https://github.com/login/oauth/access_token` |
| 用户信息端点 | `https://api.github.com/user` |
| 公钥地址（JWKS） | 留空 |
| 用户标识字段 | 留空 |

CertVault 从用户信息端点读取 `id`、`login`、`name` 和 `email`。如果没有返回邮箱，首次登录会被拒绝，提示“The external account does not provide an email address.”。对于 GitHub，用户需要在个人资料中设置公开邮箱。

OAuth2 不会说明邮箱是否已验证，CertVault 会直接采用，因此只能使用自身会验证邮箱的提供商。接入 GitHub 这类公共提供商后，任何有该处账户的人都能登录，并获得“用户”角色。

## 来自环境变量的提供商

![提供商列表，一个来自环境变量，一个在网页上添加](images/oidc-list.zh.png)

在应用配置或 Helm 中定义的提供商标有**环境变量**。定义方法见[配置参考](Configuration-CN)。

- **修改：** 点击铅笔图标，编辑后保存。之后以这里的配置为准，并标为**已覆盖环境变量**，再修改环境变量不起作用。
- **恢复：** 点击箭头图标**恢复为环境变量的配置**，确认身份后点击**恢复**。账户关联会保留。
- **停用：** 编辑并关闭**启用**，然后保存。这类提供商不能在此页删除。

`ENABLE_OIDC=false` 只关闭环境变量中的提供商，在此页添加或覆盖的仍然可用。

## 客户端密钥

- 密钥用服务器的 RSA 密钥加密保存，之后不会再显示。编辑时留空则沿用现有密钥。
- 如果把令牌端点改到另一台服务器，需要重新输入密钥，避免它被发送到无关的服务器。
- 如果更换过服务器的 RSA 密钥，提供商会标为**不可用**，重新输入密钥即可。

## 停用或删除提供商

如果只是暂时停用，请编辑提供商并关闭**启用**，账户关联会保留。

删除会移除提供商以及它与账户的所有关联。账户本身会保留，但没有密码和通行密钥的用户将无法登录，需要由超级管理员重置密码。已登录的用户不受影响。

1. 在列表中查看有多少个关联账户。
2. 点击垃圾桶图标。
3. 输入账户密码后点击**删除**，或点击**使用通行密钥确认**。

![删除提供商对话框，显示关联账户数](images/oidc-delete.zh.png)

如果以后重新添加，会像首次登录一样，按已验证的邮箱匹配账户。

## 常见问题

| 现象 | 检查内容 |
|---|---|
| 提示“读取失败” | 服务器能否访问签发者地址？地址是否完整？服务器是否信任其证书？ |
| 提供商提示回调地址无效 | 在提供商处登记的地址必须与表单中的完全一致，包括 https |
| “The email address of the external account is not verified.” | 在提供商处验证邮箱 |
| “The external account does not provide an email address.” | 授权范围中加上 `email`，并确认该用户设置了邮箱 |
| 登录页没有按钮 | 提供商是否已启用？是否标为**不可用**？ |
| 所有超级管理员都无法登录 | 见[故障排查](Troubleshooting-CN) |

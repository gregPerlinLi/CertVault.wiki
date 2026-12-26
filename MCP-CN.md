# AI 客户端（MCP）

[English](MCP)

通过模型上下文协议（MCP），OpenCode、Codex、Claude、Cursor、VS Code 等 AI 客户端可以查询、签发和续期你的 SSL 证书。管理员在服务器上启用 MCP 后，每个用户都能把客户端连接到自己的账户。

连接后可以这样提问：

- “我有哪些证书会在 30 天内到期？”
- “用 Web Issuing CA 给 api.example.com 签发一张 90 天的证书。”
- “浏览器为什么不接受这张证书？”（同时贴上证书内容）

客户端以你的身份工作：它能看到的证书与你相同，只能做你允许的事。它不能吊销或删除证书，也不能管理 CA、用户和绑定。私钥不会发送给它。

## 连接客户端

1. 打开**我的账户 → API 与集成**，第一栏就是**连接 AI 客户端**。
2. 保留 **OAuth 登录（推荐）**。如果没有这个选项，说明服务器只支持 API 令牌，见下文。
3. 选择你的客户端。
4. 点击**复制**，按配置上方的说明添加到相应位置。
5. 按配置下方的提示在客户端中登录，浏览器会打开授权页。
6. 核对应用和权限，点击**同意**。

![连接 AI 客户端一栏：MCP 地址、登录方式和 OpenCode 的配置](images/mcp-panel.zh.png)

如果显示**此服务器未启用 MCP**，请联系管理员开启。

### OAuth 登录的配置

面板会自动填入你的服务器地址。以 `https://certvault.example.com` 为例：

| 客户端 | 配置位置 | 登录方法 |
|---|---|---|
| OpenCode | 项目中的 `opencode.json`，或 `~/.config/opencode/opencode.json` | 运行 `opencode mcp auth certvault`，或在 OpenCode 中输入 `/mcps` |
| Codex | `~/.codex/config.toml` | 运行 `codex mcp login certvault` |
| Claude Code | 在终端中运行命令 | 在 Claude Code 中输入 `/mcp`，选择 certvault |
| Claude Desktop | `claude_desktop_config.json`，需要 Node.js | 重启 Claude Desktop，浏览器会打开授权页 |
| Cursor | `~/.cursor/mcp.json`，或项目中的 `.cursor/mcp.json` | 在 Cursor 的 MCP 设置中登录 |
| VS Code | `.vscode/mcp.json`，或使用 **MCP: Add Server** | 启动该服务器，按提示登录 |

OpenCode：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "certvault": { "type": "remote", "url": "https://certvault.example.com/mcp" }
    }
  }
}
```

Codex：

```toml
[mcp_servers.certvault]
url = "https://certvault.example.com/mcp"
```

Claude Code：

```bash
claude mcp add --transport http certvault https://certvault.example.com/mcp
```

Claude Desktop：

```json
{
  "mcpServers": {
    "certvault": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://certvault.example.com/mcp"]
    }
  }
}
```

Cursor：

```json
{ "mcpServers": { "certvault": { "url": "https://certvault.example.com/mcp" } } }
```

VS Code：

```json
{ "servers": { "certvault": { "type": "http", "url": "https://certvault.example.com/mcp" } } }
```

### 选择权限

![AI 客户端的授权页，默认只勾选了只读权限](images/app-consent.zh.png)

默认只勾选**只读**下的权限。如果需要 AI 签发、续期证书、修改备注，或为你生成私钥下载链接，请另外勾选。以后要更改权限，在客户端中重新登录即可。

应用的名称由应用自己填写，所以 CertVault 会标明**未验证的应用**。只有当你刚刚发起连接时才应同意。授权页的详细说明见[应用授权](Applications-CN)。

## 使用 API 令牌连接

自动化任务、不支持 OAuth 的客户端，或服务器没有提供 OAuth 登录时，可以使用令牌。

| | OAuth | API 令牌 |
|---|---|---|
| 配置中是否有密钥 | 没有 | 有，除非客户端支持从环境变量读取 |
| 权限 | 在授权页选择 | 编辑令牌时选择 |
| 何时失效 | 默认 30 天未使用，或被撤销 | 到期，或被吊销 |
| 是否需要浏览器 | 首次需要 | 不需要 |

1. 在**连接 AI 客户端**中选择 **API 令牌**。
2. 点击**创建 MCP 令牌**。它会创建名为 `MCP · <日期>` 的只读令牌，有效期 90 天。令牌值只显示一次，并自动填入下方配置。
3. 选择客户端，复制配置。

![连接 AI 客户端一栏，登录方式为 API 令牌](images/mcp-panel-token.zh.png)

配置与上文相同，只是多了请求头 `Authorization: Bearer cvt_...`。在 OpenCode 中请保留 `"oauth": false`，否则它会尝试 OAuth 登录。

如果要让 AI 做更多事，在下方的 **API 令牌**列表中编辑该令牌：

1. 勾选 `write`。
2. 只勾选需要的权限，例如**签发 SSL 证书**和**续期 SSL 证书**。一项都不勾选时，令牌拥有 `write` 的全部权限。
3. 点击**保存**。如果客户端没有显示新的工具，请重启或重新连接。

自己创建的令牌需要勾选 `read`，并单独勾选**连接 AI 客户端（MCP）**。见 [API 令牌](API-Tokens-CN)。

## 工具

客户端只能看到权限允许的工具。

| 工具 | 权限 | 作用 |
|---|---|---|
| `whoami` | 无 | 显示当前连接的账户、角色和权限 |
| `list_ssl_certs` | `ssl:read` | 搜索证书，每页 20 条，最多 100 条 |
| `get_ssl_cert` | `ssl:read` | 查看一张证书的名称、有效期、吊销状态和 PEM |
| `list_expiring_certs` | `ssl:read` | 列出若干天内（默认 30 天）到期的证书，最早到期的在前 |
| `list_cas` | `ca:read` | 列出你可以使用的 CA |
| `get_ca` | `ca:read` | 查看一个 CA 及其证书 |
| `issue_ssl_cert` | `ssl:issue` | 签发证书；没有提供的主题字段从 CA 复制 |
| `renew_ssl_cert` | `ssl:renew` | 用原私钥续期，可同时吊销旧版本 |
| `update_ssl_comment` | `ssl:comment` | 修改证书备注 |
| `create_privkey_link` | `ssl:privkey` | 生成一次性私钥下载链接 |
| `inspect_cert` | `tools` | 解析证书、证书链、私钥或 PFX 文件，不返回私钥内容 |
| `convert_cert` | `tools` | 在 PEM 和 DER 之间转换证书，不接受私钥 |

对于 API 令牌，`tools` 属于 `write` 级别，所以只读令牌没有 `inspect_cert` 和 `convert_cert`；使用 OAuth 时，它们属于**只读**。

CertVault 会告诉客户端哪些工具只读、哪些会替换现有内容，方便客户端在修改前向你确认。是否真的询问，取决于客户端及其设置。

此外还有四个提示词模板，许多客户端会把它们显示为命令：

| 提示词 | 用途 |
|---|---|
| `expiry_review` | 检查即将到期的证书并制定续期计划 |
| `issue_wizard` | 逐步引导签发证书 |
| `deploy_cert` | 给出 nginx、Apache、Caddy、Kubernetes、IIS 等的部署步骤 |
| `diagnose_cert` | 查找 TLS 或证书错误的原因 |

## 下载私钥

AI 不会得到私钥，因为模型提供商也会看到对话内容。授予**导出 SSL 私钥**权限后，AI 会给你一个下载链接。

1. 打开链接，用连接该客户端的账户登录。
2. 核对证书是否正确。
3. 选择**格式**：**PEM 私钥 (.key)**，或设有密码的 **PFX (PKCS#12)**。
4. 点击**下载私钥**或**下载 PFX**。

![下载私钥页面，显示证书、链接有效期和格式](images/mcp-privkey.zh.png)

链接只能使用一次，默认 10 分钟内有效，用其他账户打开会显示链接无效。链接用过或过期后，可以让 AI 重新生成，或在 [SSL 证书](SSL-Certificates-CN)列表中导出。不要把私钥粘贴到对话中，也不要交给 `inspect_cert` 解析。

## 在服务器上启用 MCP

需要能够修改服务器的环境变量或 Helm 配置。这些开关只在启动时读取。

1. 在 `SERVER_BASE_URL` 中填写对外的访问地址。使用 OAuth 时，它必须是不带路径的 https 地址（仅 localhost 可用 http），否则服务器无法启动。
2. 设置 `MCP_ENABLED=true`。
3. 如需提供 OAuth 登录，设置 `OAUTH_SERVER_ENABLED=true`。
4. 确认反向代理会转发 `/mcp`，使用 OAuth 时还要转发 `/oauth` 和 `/.well-known`。见[反向代理](Reverse-Proxy-CN)。
5. 重启服务器。
6. 如果服务器不能访问外网，请关闭客户端元数据文档，见[应用授权](Applications-CN)。

| 环境变量 | Helm 配置 | 默认值 | 含义 |
|---|---|---|---|
| `MCP_ENABLED` | `mcp.enabled` | `false` | 开启 `/mcp` 端点 |
| `MCP_PROTOCOL` | `mcp.protocol` | `stateless` | `stateless` 对应 2025 年的 MCP 版本，`modern` 对应 2026-07-28 版本。所有客户端都支持时才选择 `modern` |
| `MCP_REQUEST_STATE_SECRET` | `mcp.requestStateSecret` | 空 | 仅用于 `modern`：至少 32 字节，各副本必须相同 |
| `OAUTH_SERVER_ENABLED` | `oauthServer.enabled` | `false` | 提供 OAuth 登录 |

下列限制可以由超级管理员在**系统设置 → AI 客户端与 OAuth**中修改，不需要重启：

| 设置 | 环境变量 | 默认值 |
|---|---|---|
| **每分钟请求上限** | `MCP_RATE_LIMIT_PER_MINUTE` | 60 |
| **每分钟签发上限** | `MCP_ISSUE_RATE_LIMIT_PER_MINUTE` | 10 |
| **私钥下载链接有效期** | `MCP_PRIVKEY_LINK_TTL` | 10 分钟（最长 1 天） |

前两项按令牌或已授权的应用计算，每个副本单独计数，`0` 表示不限制。超过请求上限时，客户端会收到 429 和需要等待的秒数。这些限制用来防止客户端失控，不能代替权限控制。

## 安全

- 只授予任务需要的权限。只有只读权限时，AI 无法更改任何内容。
- 证书详情、名称和备注会发送给 AI 客户端，通常还会到达模型提供商。请先确认这符合你所在组织的规定。
- 端点只接受为它签发的 OAuth 令牌，以及带有 `mcp` 权限的 API 令牌。浏览器的登录会话在这里无效，来自网页的请求也会被拒绝。
- AI 签发、续期、修改备注以及生成私钥下载链接，都会记入[审计日志](Audit-Log-CN)，来源为 **AI 客户端（MCP）**，并注明客户端名称。只读操作不会记录。
- 设备丢失时，在 **API 与集成**中撤销对应的应用或吊销令牌，连接会立即断开。

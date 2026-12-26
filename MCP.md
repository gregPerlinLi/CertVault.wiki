# AI clients (MCP)

[中文](MCP-CN)

Through the Model Context Protocol (MCP), AI clients such as OpenCode, Codex, Claude, Cursor and VS Code can look up, issue and renew your SSL certificates. Every user can connect a client to their own account, once an administrator has enabled MCP on the server.

You can then ask, for example:

- "Which of my certificates expire in the next 30 days?"
- "Issue a 90-day certificate for api.example.com from the Web Issuing CA."
- "Why does my browser reject this certificate?", with the certificate pasted in

The client works as you: it sees the certificates you see, and only does what you allowed. It cannot revoke or delete certificates or manage CAs, users and bindings. Private keys are never sent to it.

## Connect a client

1. Open **My account → API & integrations**. The first section is **Connect AI clients**.
2. Keep **Sign in with OAuth (recommended)**. If this choice is missing, the server offers only API tokens; see below.
3. Select your client.
4. Click **Copy** and add the configuration in the place named above it.
5. Sign in from the client as described below the configuration. Your browser opens the consent page.
6. Check the application and the permissions, then click **Allow**.

![The Connect AI clients section with the endpoint, the way to sign in and the configuration for OpenCode](images/mcp-panel.en.png)

If the section says **MCP is not enabled on this server**, ask an administrator to turn it on.

### Configuration with OAuth

The panel fills in the address of your server. With `https://certvault.example.com`:

| Client | Where | Then sign in |
|---|---|---|
| OpenCode | `opencode.json` in the project, or `~/.config/opencode/opencode.json` | `opencode mcp auth certvault`, or `/mcps` in OpenCode |
| Codex | `~/.codex/config.toml` | `codex mcp login certvault` |
| Claude Code | Command in a terminal | `/mcp` in Claude Code, select certvault |
| Claude Desktop | `claude_desktop_config.json`; needs Node.js | Restart Claude Desktop, the browser opens |
| Cursor | `~/.cursor/mcp.json`, or `.cursor/mcp.json` in the project | In the MCP settings of Cursor |
| VS Code | `.vscode/mcp.json`, or **MCP: Add Server** | Start the server and follow the prompt |

OpenCode:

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

Codex:

```toml
[mcp_servers.certvault]
url = "https://certvault.example.com/mcp"
```

Claude Code:

```bash
claude mcp add --transport http certvault https://certvault.example.com/mcp
```

Claude Desktop:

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

Cursor:

```json
{ "mcpServers": { "certvault": { "url": "https://certvault.example.com/mcp" } } }
```

VS Code:

```json
{ "servers": { "certvault": { "type": "http", "url": "https://certvault.example.com/mcp" } } }
```

### Choose the permissions

![The consent page of an AI client with the read permissions selected](images/app-consent.en.png)

Only the permissions under **Read** are selected at first. Select more if the AI should issue, renew or rename certificates, or give you links to download private keys. To change them later, sign in again from the client.

Applications choose their own name, so CertVault marks them as **Unverified application**. Agree only if you just started connecting. More about this page: [Applications](Applications).

## Connect with an API token

Use a token for automation, for clients that do not support OAuth, or when the server offers no OAuth sign-in.

| | OAuth | API token |
|---|---|---|
| Secret in the configuration | No | Yes, unless the client reads it from a variable |
| Permissions | Chosen on the consent page | Chosen when editing the token |
| Ends | After 30 days without use (default), or when revoked | On its expiration date, or when revoked |
| Needs a browser | Once | No |

1. In **Connect AI clients**, choose **API token**.
2. Click **Create MCP token**. It creates a token named `MCP · <date>`, valid for 90 days, that can only read. The value is shown once and filled into the configuration.
3. Select your client and copy the configuration.

![The Connect AI clients section with API token selected](images/mcp-panel-token.en.png)

The configuration is the same as above, plus the header `Authorization: Bearer cvt_...`. For OpenCode, keep the line `"oauth": false`; without it, OpenCode tries to sign in with OAuth.

To let the AI do more, edit the token in the list **API tokens** below:

1. Select the scope `write`.
2. Select only the permissions it needs, for example **Issue SSL certificates** and **Renew SSL certificates**. With none selected, the token may do everything in `write`.
3. Click **Save**. Restart or reconnect the client if it does not show the new tools.

A token you create yourself needs the scope `read` and the permission **Connect AI clients (MCP)**, which has to be selected explicitly. See [API tokens](API-Tokens).

## Tools

A client only sees the tools its permissions allow.

| Tool | Permission | What it does |
|---|---|---|
| `whoami` | none | Shows the account, role and permissions of the connection |
| `list_ssl_certs` | `ssl:read` | Searches certificates, 20 per page, at most 100 |
| `get_ssl_cert` | `ssl:read` | Shows one certificate with names, validity, revocation and PEM |
| `list_expiring_certs` | `ssl:read` | Lists certificates that expire within some days (30 by default), soonest first |
| `list_cas` | `ca:read` | Lists the CAs you can issue from |
| `get_ca` | `ca:read` | Shows one CA with its certificate |
| `issue_ssl_cert` | `ssl:issue` | Issues a certificate; subject fields not given are copied from the CA |
| `renew_ssl_cert` | `ssl:renew` | Renews a certificate with the same key; can revoke the old version |
| `update_ssl_comment` | `ssl:comment` | Changes the comment of a certificate |
| `create_privkey_link` | `ssl:privkey` | Creates a one-time link to download a private key |
| `inspect_cert` | `tools` | Explains a certificate, chain, private key or PFX file; key values are not returned |
| `convert_cert` | `tools` | Converts a certificate between PEM and DER; private keys are refused |

`tools` belongs to the scope `write` of API tokens. A read-only token therefore has no `inspect_cert` and `convert_cert`; with OAuth they are part of **Read**.

CertVault tells the client which tools only read and which replace something, so that it can ask you before a change. Whether it asks depends on the client and its settings.

There are also four prompts, which many clients offer as commands:

| Prompt | Use |
|---|---|
| `expiry_review` | Review expiring certificates and plan their renewal |
| `issue_wizard` | Issue a certificate step by step |
| `deploy_cert` | Instructions for nginx, Apache, Caddy, Kubernetes, IIS and others |
| `diagnose_cert` | Find the cause of a TLS or certificate error |

## Download a private key

The AI never receives a private key, because the provider of the model would see it too. With the permission **Export SSL private keys**, it gives you a link instead.

1. Open the link and sign in as the user who connected the client.
2. Check that it is the right certificate.
3. Choose the **Format**: **PEM private key (.key)**, or **PFX (PKCS#12)** with a password.
4. Click **Download key** or **Download PFX**.

![The Download private key page with the certificate, the time the link is valid and the format](images/mcp-privkey.en.png)

The link works once and for 10 minutes by default. For any other account it is invalid. When it is used up or expired, ask the AI for a new one, or export the key from the list of [SSL certificates](SSL-Certificates). Do not paste private keys into a conversation, including into `inspect_cert`.

## Enable MCP on the server

This needs access to the environment variables or Helm values of the server. The switches are read at startup.

1. Set the public address in `SERVER_BASE_URL`. For OAuth it must be an https address without a path (http only on localhost); otherwise the server does not start.
2. Set `MCP_ENABLED=true`.
3. Set `OAUTH_SERVER_ENABLED=true` to offer the sign-in with OAuth.
4. Make sure the reverse proxy forwards `/mcp`, and for OAuth also `/oauth` and `/.well-known`. See [Reverse proxy](Reverse-Proxy).
5. Restart the server.
6. If the server cannot reach the internet, turn off client metadata documents; see [Applications](Applications).

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `MCP_ENABLED` | `mcp.enabled` | `false` | Serve the endpoint `/mcp` |
| `MCP_PROTOCOL` | `mcp.protocol` | `stateless` | `stateless` for the MCP revisions of 2025, `modern` for the revision 2026-07-28. Choose `modern` only when all your clients support it |
| `MCP_REQUEST_STATE_SECRET` | `mcp.requestStateSecret` | empty | Only for `modern`: at least 32 bytes, the same on every replica |
| `OAUTH_SERVER_ENABLED` | `oauthServer.enabled` | `false` | Offer the sign-in with OAuth |

Superadmins can change the limits while the server runs, under **System settings → AI clients and OAuth**:

| Setting | Variable | Default |
|---|---|---|
| **Requests per minute** | `MCP_RATE_LIMIT_PER_MINUTE` | 60 |
| **Certificates per minute** | `MCP_ISSUE_RATE_LIMIT_PER_MINUTE` | 10 |
| **Private key link lifetime** | `MCP_PRIVKEY_LINK_TTL` | 10 minutes (at most 1 day) |

Limits count per token or authorized application, on each replica. `0` means no limit. When a client exceeds the first limit, it gets status 429 and the seconds to wait. The limits stop a client that runs out of control; they do not replace permissions.

## Security

- Give an AI only the permissions for the task. With read permissions it cannot change anything.
- Certificate details, names and comments are sent to the AI client, and from there usually to the provider of the model. Decide whether that is acceptable in your organization.
- The endpoint accepts only OAuth tokens issued for it and API tokens with the permission `mcp`. Your browser session does not work there, and requests from web pages are refused.
- Everything an AI issues, renews or renames, and every private key link, is in the [audit log](Audit-Log) with the client **AI client (MCP)** and its name. Read-only calls are not recorded there.
- If a device is lost, revoke its application or token under **API & integrations**. It is disconnected at once.

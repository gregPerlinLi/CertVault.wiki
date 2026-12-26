# Applications (OAuth)

[中文](Applications-CN)

CertVault can act as an OAuth 2.1 authorization server: an application such as an AI client opens your browser, you sign in and choose what it may do, and it gets access without seeing your password. Every user can authorize applications for their own account; superadmins see and revoke those of everyone and change the settings.

This is about applications that access CertVault. Signing in to CertVault with an account from elsewhere is described under [OIDC providers](OIDC-Providers).

## Answer a request

1. Start connecting in the application. Your browser opens the page **Authorize application**; sign in if necessary.
2. Check who is asking (see the table).
3. Under **Allow this application to**, select the permissions. Only those under **Read** are selected at first.
4. Click **Allow**, or **Deny** if you did not start this.
5. Return to the application.

![The consent page of an application called Example AI Client](images/app-consent.en.png)

| On the page | What it tells you |
|---|---|
| **Official CertVault app** | The CertVault CLI, which is built into the server |
| **Unverified application** | Every other application. It chose its name itself, so the name proves nothing |
| **Your account** | The account the application will act for |
| **From** | The website that publishes the details of the application. Shown only for applications identified by a web address |
| **Returns to** | Where the answer is sent. `127.0.0.1` or `localhost` is a program on your computer |
| **Requested** | When and from which IP address the request came |

A request is valid for 10 minutes and can be answered once. After that the page shows **Request no longer valid**; start again in the application.

The page offers only permissions your role can grant. The application never has more rights than your account has now.

## Connect a device

A program on a computer without a browser can show a code that you enter on another device. The server offers this only to the CertVault CLI.

> **Note:** CertVault CLI 2.0.0 does not support this sign-in yet; see [CLI](CLI).

1. Open `https://certvault.example.com/device`, or the link shown in the terminal, and sign in.
2. Enter the 8 letters of the **Device code** and click **Continue**.
3. Compare the time and IP address with your terminal, select the permissions and click **Allow**.
4. Return to the terminal.

![The Connect a device page with a code entered](images/app-device.en.png)

![The consent page for the CertVault CLI](images/app-device-consent.en.png)

Only enter a code from your own terminal. Someone who sends you a code wants access to your account. After 10 wrong codes you have to wait up to 10 minutes.

## Review and revoke applications

**My account → API & integrations → Authorized applications** lists your applications with their permissions, when and from where they were authorized, and when they were last used.

![Authorized applications: the CertVault CLI and an AI client](images/app-list.en.png)

1. Click **Revoke** in the row of the application.
2. Confirm. It is disconnected at once and has to be authorized again.

To change the permissions, sign in again from the application, then revoke the old entry if it is still listed.

Changing your password does not revoke applications. If your account may be compromised, revoke them yourself. Deleting a user revokes all of theirs.

Superadmins find the applications of all users under **Sessions & tokens → Authorized applications** and can search them by application or owner.

## Lifetimes

| What | Valid for | Can be changed |
|---|---|---|
| Request waiting for your answer, device code | 10 minutes | No |
| Authorization code | 2 minutes, once | No |
| Access token | 1 hour | **Application access token lifetime** |
| Refresh token | 30 days, counted again from every use | **Application authorization lifetime** |

Applications renew the access token themselves. An application you use at least once in 30 days stays connected.

Each refresh token works once. If a replaced one is used again more than 30 seconds later, someone may have copied it: CertVault revokes the whole authorization and records **OAuth credential used twice** in the [audit log](Audit-Log).

## Settings for administrators

Set `OAUTH_SERVER_ENABLED=true` (Helm: `oauthServer.enabled`) and restart to turn the authorization server on. It needs `SERVER_BASE_URL` with the public https address without a path. This address is part of every authorization: after changing it, all applications have to be authorized again. The reverse proxy has to forward `/oauth` and `/.well-known`; see [Reverse proxy](Reverse-Proxy).

Superadmins change the rest under **System settings → AI clients and OAuth**, without a restart:

| Setting | Variable | Default |
|---|---|---|
| **Application access token lifetime** | `OAUTH_ACCESS_TOKEN_TTL` | 1 hour |
| **Application authorization lifetime** | `OAUTH_REFRESH_TOKEN_TTL` | 30 days |
| **Let clients register themselves (DCR)** | `OAUTH_DCR_ENABLED` | On |
| **Read client metadata documents (CIMD)** | `OAUTH_CIMD_ENABLED` | On |
| **Allowed metadata hosts** | `OAUTH_CIMD_ALLOWED_HOSTS` | Empty: any public host |

### How applications identify themselves

- **CIMD** (Client ID Metadata Documents): the application names a web address, and the server reads its details there. The consent page shows the host under **From**.
- **DCR** (Dynamic Client Registration): the application registers with your server first. This works without internet access. Registrations nobody has authorized are deleted after 7 days. Each IP address can register 20 clients per hour on each replica.

Many clients support both and use CIMD when the server offers it.

### When to turn CIMD off

Turn off **Read client metadata documents (CIMD)** if the server cannot reach the websites of the clients directly, for example because it has no internet access or they are blocked in your region. The server ignores proxy variables such as `https_proxy` for this.

You recognize the problem when connecting stops at **This request cannot be handled**, and the server log contains `OAuth client metadata … not usable`. With CIMD off, clients use DCR, so leave that on. In the application, remove the server and add it again.

Applications that were authorized with CIMD can no longer renew their access once it is off, and have to be authorized again.

If only certain clients should connect, enter their hosts in **Allowed metadata hosts** and turn DCR off. With both off, only the CertVault CLI can be authorized.

## For developers of clients

CertVault follows OAuth 2.1. All clients are public: there is no client secret, and PKCE with `S256` is required.

| Endpoint | Purpose |
|---|---|
| `GET /.well-known/oauth-authorization-server` | Metadata of the server (RFC 8414) |
| `GET /.well-known/oauth-protected-resource/mcp` | Metadata of the MCP endpoint (RFC 9728) |
| `GET /.well-known/oauth-protected-resource/api` | Metadata of the REST API |
| `POST /oauth/register` | Dynamic client registration (RFC 7591) |
| `GET /oauth/authorize` | Authorization request |
| `POST /oauth/device_authorization` | Device code (RFC 8628) |
| `POST /oauth/token` | Exchange codes and refresh tokens |
| `POST /oauth/revoke` | Revoke an authorization with one of its tokens (RFC 7009) |

- Tokens are bound to one resource (RFC 8707). Clients that register themselves or use a metadata document get tokens for `https://certvault.example.com/mcp`. Only the client `certvault-cli` gets tokens for the REST API, `https://certvault.example.com/api`. For your own scripts, use an [API token](API-Tokens).
- Scopes have the names of the token permissions. For MCP these are `ssl:read`, `ca:read`, `tools`, `ssl:issue`, `ssl:renew`, `ssl:comment` and `ssl:privkey`. Without `scope`, all of them are requested. The user can grant fewer: read `scope` in the token response.
- Redirect addresses must be https, http on `127.0.0.1`, `[::1]` or `localhost` with any port, or use the scheme `cursor`, `vscode` or `vscode-insiders`.
- The authorization response contains `iss` (RFC 9207). Compare it with the issuer from the metadata.
- Refreshing replaces both tokens; the previous access token stops working at once. Store the new pair before you use it.
- An unauthenticated request to `/mcp` is answered with 401 and a `WWW-Authenticate` header that points to the metadata.

### Browser flow

```mermaid
sequenceDiagram
    participant C as Application
    participant B as Browser
    participant S as CertVault
    C->>S: POST /mcp without a token
    S-->>C: 401 with the address of the metadata
    C->>S: Read the metadata
    S-->>C: Endpoints and scopes
    opt The client uses DCR
        C->>S: POST /oauth/register
        S-->>C: client_id
    end
    C->>B: Open /oauth/authorize with the PKCE challenge
    B->>S: Authorization request
    opt The client uses CIMD
        S->>S: Fetch the document from the client's website
    end
    S-->>B: Sign-in and consent page
    B->>S: Allow, with the selected permissions
    S-->>B: Redirect with code, state and iss
    B->>C: Code
    C->>S: POST /oauth/token with the code and PKCE verifier
    S-->>C: Access token and refresh token
    C->>S: POST /mcp with the access token
```

### Device flow

```mermaid
sequenceDiagram
    participant C as CLI in the terminal
    participant S as CertVault
    participant U as User's browser
    C->>S: POST /oauth/device_authorization
    S-->>C: device_code, user_code, verification address
    C->>U: Show the code and the address
    loop Every 5 seconds
        C->>S: POST /oauth/token with device_code
        S-->>C: authorization_pending
    end
    U->>S: Open /device, sign in, enter the code
    S-->>U: Consent page
    U->>S: Allow, with the selected permissions
    C->>S: POST /oauth/token with device_code
    S-->>C: Access token and refresh token
```

A client that asks more often gets `slow_down`.

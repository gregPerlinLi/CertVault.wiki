# Configuration

[中文](Configuration-CN)

This page lists every setting of CertVault with its environment variable, Helm value and default. It is for operators; superadmins can change some of the settings in the browser.

## Where settings come from

1. A value saved under **System settings** wins. It applies at once, on other replicas within about 10 seconds.
2. Otherwise the environment variable counts. The Helm chart turns its values into these variables. They are read at startup, so restart after a change.
3. Otherwise the default applies.

If changing a variable has no effect, the setting was probably saved in the web UI. The page marks it with **Set here**; choose **Use the environment value** there to go back. See [System settings](System-Settings).

![System settings showing the sign-in and session group with the variable name below each setting](images/ops-settings.en.png)

In the tables, **UI** marks settings that can also be changed under **System settings**. Defaults are those of the `prod` profile. Where the chart uses another default, it is given after "chart:". Durations are written like `30s`, `15m`, `1h` or `7d`.

## Basics

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `springBoot.profile` | `dev` | Use `prod`. `dev` exposes all management endpoints and has a built-in, publicly known encryption key |
| `SERVER_BASE_URL` | `server.baseUrl` | empty; chart: `http://127.0.0.1:1888` | Address users open in the browser, without a path. Used for OIDC callbacks, passkeys, OAuth, private key links and the CA link in certificates |
| `SERVER_FORWARD_HEADERS_STRATEGY` | `server.forwardHeadersStrategy` | `native` | Trust in `X-Forwarded-*`: `native`, `framework` or `none`, see [Reverse proxy](Reverse-Proxy) |
| `SPRING_SERVER_PORT` | `service.ports.business` | `1888` | Port of the web UI and API |
| `SPRING_API_DOCS_ENABLED` | `apiDocs.enabled` | `true` | Serve the API documentation: `/swagger-ui/index.html` and the description at `/api/docs` |

## Database

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `DATABASE_TYPE` | `database.type` | `mysql`; chart: `postgresql` | `mysql` or `postgresql`, selects the migrations |
| `SPRING_DATASOURCE_DRIVER` | set by the chart | `com.mysql.cj.jdbc.Driver` | `org.postgresql.Driver` for PostgreSQL |
| `SPRING_DATASOURCE_URL` | set by the chart from `postgresql.*` or `mysql.*` | none, required | JDBC address |
| `SPRING_DATASOURCE_USERNAME` | `<db>.auth.username` or `<db>.external.username` | `cert_vault`; chart: `certvault` | Database user |
| `SPRING_DATASOURCE_PASSWORD` | `<db>.auth.password` or `<db>.external.password` | none, required | Database password |

`<db>` is `postgresql` or `mysql`.

## Keys

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `SPRING_RSA_PRIVATE_KEY` | `encrypt.rsa.key.privateKey` | none, required; chart: generated | Encrypts private keys and OIDC client secrets in the database. Never change it once data exists |
| `SPRING_RSA_PUBLIC_KEY` | `encrypt.rsa.key.publicKey` | derived | Not needed |
| `AUTH_JWT_PRIVATE_KEY` | `auth.jwt.privateKey` | temporary; chart: generated | Signs access tokens. Required with several replicas |
| `AUTH_JWT_PUBLIC_KEY` | `auth.jwt.publicKey` | derived | Not needed |

Private keys may be a PEM file (PKCS#1 or PKCS#8), the Base64 of a PEM file on one line, or Base64 DER. The old names `SPRING_PRIVATE_KEY` and `SPRING_PUBLIC_KEY` still work when the new ones are not set.

Without `AUTH_JWT_PRIVATE_KEY` a new key is generated at every start.

## First account

These only have an effect while no account with this user name exists.

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `SUPERADMIN_USERNAME` | `init.superadmin.username` | `superadmin` | User name |
| `SUPERADMIN_DISPLAY_NAME` | `init.superadmin.displayName` | `Default Superadmin` | Display name |
| `SUPERADMIN_EMAIL` | `init.superadmin.email` | `superadmin@certvault.example` | Email address |
| `SUPERADMIN_PASSWORD` | `init.superadmin.password` | random, written to the log; chart: `changeme` | Password |

## Sign-in and sessions

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `AUTH_ACCESS_TOKEN_TTL` | `auth.jwt.accessTokenTtl` | `15m` | UI | Lifetime of access tokens; the web UI renews them |
| `AUTH_REFRESH_TOKEN_TTL` | `auth.refreshToken.ttl` | `7d` | UI | How long a sign-in lasts without activity |
| `AUTH_SESSION_RETENTION_DAYS` | `auth.session.retentionDays` | `90` | UI | Days to keep records of ended sessions, `0` for ever |
| `AUTH_JWT_ISSUER` | `auth.jwt.issuer` | `certvault` | | Issuer named in access tokens |
| `AUTH_REFRESH_COOKIE_SECURE` | `auth.refreshToken.cookieSecure` | `true` | | Send the sign-in cookie over HTTPS only. `false` only for plain HTTP |
| `AUTH_REFRESH_COOKIE_NAME` | `auth.refreshToken.cookieName` | `CV_REFRESH` | | Name of the cookie |
| `AUTH_REFRESH_COOKIE_SAME_SITE` | `auth.refreshToken.cookieSameSite` | `Strict` | | `Strict`, `Lax` or `None` |
| `AUTH_CORS_ALLOWED_ORIGINS` | `auth.cors.allowedOrigins` | empty | | Other web origins that may call the API, separated by commas. Not needed for the web UI |

## Passkeys

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `AUTH_PASSKEY_ENABLED` | `auth.passkey.enabled` | `true` | UI | Allow passkeys. They need an https address with a host name |
| `AUTH_PASSKEY_RP_ID` | `auth.passkey.rpId` | host of `SERVER_BASE_URL` | UI | Domain passkeys belong to. Changing it makes all existing passkeys unusable |
| `AUTH_PASSKEY_RP_NAME` | `auth.passkey.rpName` | `CertVault` | UI | Name shown by the browser |
| `AUTH_PASSKEY_ORIGINS` | `auth.passkey.origins` | `SERVER_BASE_URL` | UI | Full addresses passkeys may be used on, separated by commas |

## Sign-in providers (OIDC / OAuth2)

Add providers under **System settings**, see [Sign-in providers](OIDC-Providers). With Helm they can also be set in `oidc.providers`.

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `ENABLE_OIDC` | `oidc.enabled` | `true`; chart: `false` | Use the providers of the environment. Providers added in the web UI are not affected |
| `AUTH_OAUTH_SUCCESS_REDIRECT` | `auth.oauthSuccessRedirect` | `/` | Where the browser goes after such a sign-in |

`OIDC_CLIENT_ID`, `OIDC_TOKEN_URI` and the other `OIDC_…` variables for a single provider only work with the `dev` profile.

## Certificates and revocation

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `PKI_BASE_URL` | `pki.baseUrl` | `SERVER_BASE_URL` | UI | Base of the link to the issuing CA (AIA) in certificates. Empty: no link |
| `PKI_CRL_BASE_URL` | `pki.crlBaseUrl` | empty | UI | Base of the revocation list address in certificates, e.g. `http://pki.example.com`. Empty: certificates name none |
| `PKI_CRL_VALIDITY` | `pki.crlValidity` | `7d` | UI | Validity of each revocation list |
| `PKI_POLICY_OIDS` | `pki.policyOids` | `2.23.140.1.2.2` | UI | Certificate policy OIDs in SSL certificates, separated by commas |
| `PKI_CPS_URL` | `pki.cpsUrl` | empty | UI | Address of a certification practice statement |
| `PKI_PROFILE_IDENTIFIER` | `pki.profileIdentifier` | reversed host of `SERVER_BASE_URL` | UI | Prefix of Apple configuration profiles, e.g. `com.example.certvault` |

These are written into certificates when they are issued. The addresses stay there until the certificate expires, so choose ones you can keep, and use plain http.

## Audit log

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `AUDIT_RETENTION_DAYS` | `audit.retentionDays` | `180` | UI | Days to keep entries, `0` for ever |
| `AUDIT_STDOUT` | `audit.stdout` | `true` | UI | Also write each entry to the log as JSON, see [Monitoring](Monitoring) |

## MCP (AI clients)

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `MCP_ENABLED` | `mcp.enabled` | `false` | | Serve `/mcp`, see [MCP](MCP) |
| `MCP_PROTOCOL` | `mcp.protocol` | `stateless` | | `stateless` (2025 revisions) or `modern` (2026-07-28 revision) |
| `MCP_RATE_LIMIT_PER_MINUTE` | `mcp.rateLimitPerMinute` | `60` | UI | Requests per token and minute on each replica, `0` for no limit |
| `MCP_ISSUE_RATE_LIMIT_PER_MINUTE` | `mcp.issueRateLimitPerMinute` | `10` | UI | Certificates issued or renewed per token and minute, `0` for no limit |
| `MCP_PRIVKEY_LINK_TTL` | `mcp.privkeyLinkTtl` | `10m` | UI | Lifetime of one-time private key links, at most `1d` |
| `MCP_REQUEST_STATE_SECRET` | `mcp.requestStateSecret` | empty | | Only for `modern` with several replicas: at least 32 bytes, the same everywhere |

## OAuth server (AI clients and CLI)

| Variable | Helm value | Default | UI | Meaning |
|---|---|---|---|---|
| `OAUTH_SERVER_ENABLED` | `oauthServer.enabled` | `false` | | Let applications sign in through the browser. Needs an https `SERVER_BASE_URL` without a path, otherwise the server does not start |
| `OAUTH_ACCESS_TOKEN_TTL` | `oauthServer.accessTokenTtl` | `1h` | UI | Lifetime of application access tokens |
| `OAUTH_REFRESH_TOKEN_TTL` | `oauthServer.refreshTokenTtl` | `30d` | UI | An application unused for this long has to be authorized again |
| `OAUTH_CIMD_ENABLED` | `oauthServer.cimd.enabled` | `true` | UI | Read client metadata from the client's website. Needs direct outbound access |
| `OAUTH_CIMD_ALLOWED_HOSTS` | `oauthServer.cimd.allowedHosts` (list) | empty | UI | Hosts that metadata may come from, `*.example.com` for subdomains. Empty: any public host |
| `OAUTH_DCR_ENABLED` | `oauthServer.dcr.enabled` | `true` | UI | Let clients register themselves |

## GeoIP

The place shown for sign-ins is looked up by IP address.

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `GEOIP_TYPE` | `geoip.type` | `ip-api.com` | `ip-api.com` sends the address to that service; `mmdb` uses a local file |
| `GEOIP_FILE_PATH` | `geoip.mmdb.mountPath` and `geoip.mmdb.subPath` | none that works in the image | Path of a GeoLite2 City database. Required with `mmdb` |

## Logging and management port

| Variable | Helm value | Default | Meaning |
|---|---|---|---|
| `SPRING_LOGGING_LEVEL_COM_GREGPERLINLI_CERTVAULT` | `springBoot.logging.level.com_gregperlinli_certvault` | `info`; chart: `debug` | Log level of CertVault. `debug` logs every database query with its values |
| `SPRING_LOGGING_LEVEL_ORG_SPRINGFRAMEWORK` | `springBoot.logging.level.org_springframework` | `warn` | Log level of the framework |
| `SPRING_MANAGEMENT_SERVER_PORT` | `service.ports.management` | `1999` | Port for health and metrics. Do not publish it |
| `SPRING_MANAGEMENT_ENDPOINTS_INCLUDE` | `management.endpointsInclude` | `health,info,prometheus` | Endpoints served there (`prod` profile only) |
| `SPRING_MANAGEMENT_HEALTH_SHOW_DETAILS` | `management.healthShowDetails` | `when-authorized` | `always` shows the state of the database, disk and revocation lists (`prod` profile only) |

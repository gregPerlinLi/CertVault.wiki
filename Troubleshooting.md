# Troubleshooting

[中文](Troubleshooting-CN)

This page lists common problems by symptom, with cause and fix. Problems in the web UI can be solved by users or admins; everything about configuration, logs and the database needs access to the server.

Look at the log first: `docker compose logs certvault`, `journalctl -u certvault` or `kubectl -n certvault logs deployment/certvault-cert-vault`. If the server does not start, the reason is in the last line that begins with `Caused by`.

## The server does not start

| Message in the log | Cause and fix |
|---|---|
| `Invalid encryption key configuration (encrypt.rsa.key.*)` | `SPRING_RSA_PRIVATE_KEY` is missing or not an RSA key, for example the placeholder `changeme`. See [Deployment with Docker](Deployment-Docker) |
| `password authentication failed for user` | Wrong database password. Changing it in the configuration does not change it in an existing database |
| `Validate failed: Migrations have failed validation` | See [Database migration errors](#database-migration-errors) |
| `The OAuth server needs an https SERVER_BASE_URL` or `… without a path` | Set `SERVER_BASE_URL` to the public https address without a path, or turn off `OAUTH_SERVER_ENABLED` |
| `Failed to load GeoIP database` | `GEOIP_TYPE` is `mmdb`, but there is no file at `GEOIP_FILE_PATH`. Mount one, or set the type to `ip-api.com` |
| `mcp.protocol must be stateless or modern` | Correct `MCP_PROTOCOL` |

## Database migration errors

**`Validate failed: Migrations have failed validation`** right after setting up or changing the configuration: `DATABASE_TYPE` does not match the database. It is `mysql` unless you set it. Set `DATABASE_TYPE`, `SPRING_DATASOURCE_DRIVER` and `SPRING_DATASOURCE_URL` to the same kind.

**The same message with `Migration checksum mismatch`** although the type is right: the database was updated by a build whose migration files differ from this one. Use the official image of the version that ran last. Do not edit the table `flyway_schema_history`.

**A migration fails halfway**, for example because the database user may not create tables or, on MySQL, stored procedures: grant the permission, restore the backup made before the upgrade, and start again. MySQL does not undo the finished part of a failed migration.

**`already exists, skipping`** as a warning on the first start with PostgreSQL is normal.

**`has a version … that is newer than the latest available migration`**: you started an older version on a newer database. See [Backup and upgrade](Backup-and-Upgrade).

## Signing in

### Login failed, username or password error

User name or password is wrong, or the account has been deleted. Accounts created by a sign-in provider have no password until one is set. A superadmin can set a new password under **Users** with **Reset password**.

### Signed out after reloading the page

The browser does not keep the sign-in cookie.

- The address starts with `http://`: the cookie is only sent over HTTPS. Set up a [reverse proxy](Reverse-Proxy) with HTTPS. For a test without HTTPS set `AUTH_REFRESH_COOKIE_SECURE=false`.
- The browser blocks or deletes cookies for this site: allow them.

### Signed out or errors after a restart, or at random

If the log says `JWT signing key is not configured (auth.jwt.private-key), a temporary key pair is generated`, every start uses a new key, and with several replicas each one has its own.

- One server: open pages get a new token by themselves. Sign-ins and passkey requests that were under way fail and have to be repeated.
- Several replicas: requests fail with `Invalid or expired access token.` whenever another replica answers.

Set `AUTH_JWT_PRIVATE_KEY` to a fixed key, the same on all replicas.

If the log says `Refresh token reuse detected, revoking session`, an old copy of the sign-in cookie was used, for example from a restored browser profile. The session is ended for safety; sign in again. If nobody can explain it, change the password.

Sessions also end after the time set in **Stay signed in for** (7 days by default) without activity.

### Passkeys are not available

If the sign-in page does not offer passkeys, search the log for `Passkeys are not available:`. The rest of the line gives the reason:

| Reason | Fix |
|---|---|
| `SERVER_BASE_URL is not set` | Set it to the public address |
| `browsers need https` | Use an https address. Plain http only works for `localhost` |
| `browsers need a host name, not an IP address` | Use a host name |
| `… is not within the domain …` | **Domain** has to be the host of the address or a parent domain of it |
| `auth.passkey.origins needs full addresses such as https://…` | Enter addresses with `https://` under **Allowed site addresses** |

If there is no such line, passkeys are switched off (**Enable passkeys**), or the browser does not support them.

If passkeys worked before and are now refused, the domain has changed. Existing passkeys cannot be moved; sign in with the password and add a new one.

### Problems with OIDC sign-in

The message appears on the sign-in page and in the log after `OIDC login rejected` or `OIDC login failed`.

| Message or symptom | Cause and fix |
|---|---|
| The provider complains about the redirect address | Register exactly the address shown in the provider's settings in CertVault: `https://<host>/api/v1/auth/oauth/callback/<identifier>`. If it shows a wrong host, correct `SERVER_BASE_URL` |
| `The email address of the external account is not verified.` | The provider must send `email_verified: true`. Verify the address there, or change the provider's configuration |
| `The external account does not provide an email address.` | Add the scope `email`, and make sure the account has an address. On GitHub the email address must be public |
| `authorization_request_not_found` | More than 10 minutes passed, cookies are blocked, the sign-in started at another address than `SERVER_BASE_URL`, or replicas have different JWT keys |
| `OIDC Disabled`, or no button | No provider is enabled. `ENABLE_OIDC=false` turns off those from the environment |
| **Not usable** in the settings, `The client secret cannot be read. Enter it again.` | The RSA key has changed. Enter the client secret again, and see [Private keys cannot be decrypted](#private-keys-cannot-be-decrypted) |
| `The server could not read the configuration of …` | The CertVault server cannot reach the provider. Check DNS and firewall, or enter the endpoints by hand |

More under [Sign-in providers](OIDC-Providers).

### Wrong client IP address

All sessions show the address of the proxy or load balancer, or an impossible one.

1. The proxy must send `X-Forwarded-For`.
2. `SERVER_FORWARD_HEADERS_STRATEGY=native` only believes proxies with a private address. If yours has a public one, use `framework` and block direct access to port 1888.
3. If users can fake the address, let the first proxy replace the header instead of appending to it. See [Reverse proxy](Reverse-Proxy).

## No superadmin can sign in any more

All of these steps need access to the server and its database. Make a backup first. The commands are for the PostgreSQL service from [Deployment with Docker](Deployment-Docker); on MySQL write `` `user` `` instead of `"user"`.

### After a system setting was changed

Settings saved in the web UI are rows in the table `system_setting`. Deleting a row brings back the value of the environment, without a restart, within about 10 seconds.

1. List what has been changed, with the person and time:

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "SELECT setting_key, setting_value, updated_by, updated_at FROM system_setting;"
```

2. Delete the setting that causes the problem, for example the passkey domain:

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "DELETE FROM system_setting WHERE setting_key = 'auth.passkey.rp-id';"
```

3. Wait for `System settings applied` in the log and sign in.

### After a sign-in provider was changed

Providers saved in the web UI are rows in the table `oidc_provider`.

1. List them:

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "SELECT provider_id, enabled, updated_by FROM oidc_provider;"
```

2. If the provider also exists in the environment or Helm values, delete its row. The configuration of the environment is used again within about 10 seconds:

```bash
docker compose exec db psql -U certvault -d certvault \
  -c "DELETE FROM oidc_provider WHERE provider_id = 'oidc';"
```

3. If it only exists in the web UI, do not delete it: its configuration would be lost. If it was only disabled, set `enabled` to `true` in its row. Otherwise get a superadmin password as described next and repair it in the web UI.

### The superadmin password is lost

If another superadmin can still sign in, they can use **Reset password** under **Users**.

Otherwise: changing `SUPERADMIN_PASSWORD` does **not** reset the password. At startup CertVault only checks whether an account named `SUPERADMIN_USERNAME` exists, and leaves it unchanged if so. Use this to create a second superadmin:

1. Set these variables to a user name that has never been used, and restart. In `compose.yaml` change `SUPERADMIN_USERNAME`, in `.env` the other two, then run `docker compose up -d`:

```bash
SUPERADMIN_USERNAME=recovery
SUPERADMIN_EMAIL=recovery@example.com
SUPERADMIN_PASSWORD=a-temporary-password
```

2. Wait for `Super admin account created successfully` in the log. `Super admin account already exists, skipping creation` means that the name is taken, also by a deleted account; choose another one.
3. Sign in as `recovery`, open **Users**, and use **Reset password** for the original superadmin. Tick **Also remove the user's passkeys** if a device was lost.
4. Set `SUPERADMIN_USERNAME` back to the original name and restart.
5. Sign in as the original superadmin and delete `recovery` under **Users**.

With Helm, use `init.superadmin.username`, `init.superadmin.email` and `init.superadmin.password` and run `helm upgrade`.

## Changing an environment variable has no effect

The setting was saved in the web UI, which takes precedence. Open **System settings**, find the entry marked **Set here** and choose **Use the environment value**. Some variables also do not exist for the profile in use, see [Configuration](Configuration).

## Private keys cannot be decrypted

Exporting a private key, issuing or renewing fails with `Uncaught Internal Server Error`, and the log says `input too large for RSA cipher.` or another cipher error. `Failed to sign the CRL of CA …` can appear as well.

The configured RSA key is not the one the private keys were encrypted with. Typical reasons: a new key was generated during a move, the database was restored without its key, the Helm Secret with the keys was deleted, or the server first ran without `SPRING_PROFILES_ACTIVE=prod`.

1. Stop issuing certificates, so that no data is encrypted with the wrong key.
2. Find the original key: backups, the old `.env`, or the Secret `<release>-cert-vault-keys`.
3. Set `SPRING_RSA_PRIVATE_KEY` to it and restart.

If the original key is gone, the stored private keys are lost. Certificates already installed keep working until they expire. You need new CAs, or can import a CA again if you exported its private key earlier.

## Certificates and CAs

### The browser does not trust the certificate

Browsers and operating systems do not know a private CA.

- Install the **root CA** on every device that opens the service, see [Export and install](Export-and-Install). Firefox may use its own certificate store.
- On iPhone and iPad, full trust also has to be turned on under **Settings > General > About > Certificate Trust Settings**.
- If the message is about the name, the certificate does not contain the host name you opened. Request one with this name under subject alternative names.
- Apple devices do not support Ed25519. Use RSA or EC for them.

### Works in some programs, fails in others: missing chain

The server only sends its own certificate, not the intermediate CA. Some browsers fetch the missing one themselves, most other programs do not and report, for example, `unable to get local issuer certificate`.

1. Check what the server sends: `openssl s_client -connect www.example.com:443 -servername www.example.com -showcerts`
2. Export the certificate again as **Full chain** and install that file.

[Certificate tools](Certificate-Tools) show **Incomplete chain** for such a file.

### Certificate expiry cannot exceed CA expiry

A certificate cannot outlive the CA that issues it. Choose a shorter validity or renew the CA first. For an intermediate CA the message is `Sub CA expiry cannot exceed parent CA expiry`.

### The CA has expired

All certificates below an expired CA are rejected, even if they are still valid themselves.

1. Renew the CA under **CA certificates**, starting with the root if that has expired too. The key stays the same, so certificates already issued remain usable.
2. Install a renewed root CA on all devices again.
3. After renewing an intermediate CA, export the affected certificates again as **Full chain** and install them on the servers.

If renewing is refused with `This CA was issued outside this platform and cannot be renewed here`, ask its issuer for a new certificate. See [CA certificates](CA-Certificates).

### A revoked certificate is still accepted

- Many programs, including most browsers, do not check revocation lists (CRLs) of private CAs. Servers such as nginx only do so with a configured CRL file, which has to be downloaded again regularly.
- The certificate names no list if `PKI_CRL_BASE_URL` was empty when it was issued. It gets one at the next renewal.
- Clients keep a downloaded list until its `Next Update`, by default up to 7 days.
- The address of the list has to work over plain http, without a redirect to https:

```bash
curl -s http://pki.example.com/pki/crl/<ca-uuid>.crl | openssl crl -inform DER -noout -lastupdate -nextupdate
```

See [Revocation](Revocation).

### The CRL is not updated, health is DOWN

CertVault signs a new list after every revocation and once less than half of the validity is left. If the list is old:

- The log says `Failed to refresh the CRL of CA` or `Failed to sign the CRL of CA`: usually the RSA key is wrong, see [Private keys cannot be decrypted](#private-keys-cannot-be-decrypted).
- The CA expired longer ago than the validity of its list. CertVault no longer renews such lists on its own, but still counts them, so `/actuator/health` reports `DOWN`. Downloading the list once at `/pki/crl/<ca-uuid>.crl` signs a new one and the health is `UP` again, until that list runs out as well.

## AI clients, OAuth and the CLI

| Symptom | Cause and fix |
|---|---|
| `The MCP endpoint is not enabled on this server.` (404) | Set `MCP_ENABLED=true` and restart |
| The client gets an HTML page or cannot find the sign-in | The proxy does not forward `/mcp`, `/oauth` or `/.well-known`, or the OAuth server is off (`OAUTH_SERVER_ENABLED`) |
| 401 `An API token with the mcp permission is required` or `Sign in with OAuth, or send an API token…` | The client sends no token. Sign in from the client, or enter a token |
| 403 `The API token does not have the mcp permission` | Edit the token and add the permission `mcp` |
| 403 `Requests from web pages are not accepted by the MCP endpoint.` | The client runs in a browser. Use a desktop or command line client |
| 429 `Too many MCP requests for this token` | Wait a minute, or raise **Requests per minute** |
| Every application has to be authorized again | `SERVER_BASE_URL` was changed. The authorizations belong to the address |

### This request cannot be handled

![Consent page with the message that the application is not recognised](images/ops-oauth-error.en.png)

Clients such as Claude Code identify themselves with a web address, from which CertVault reads their details (CIMD). If the server cannot reach this address, the page above appears, and the log says:

```text
OAuth client metadata https://… not usable: …: Name or service not known
```

The server connects directly. Variables such as `https_proxy` are ignored, and addresses in private networks are refused.

1. If the server may access the internet, allow connections to the host in the message, on port 443.
2. If not, turn off **Read client metadata documents (CIMD)** under **System settings**, and leave **Let clients register themselves (DCR)** on.
3. Remove the server in the client and add it again.

If the log has no such line, the client's registration was deleted, which happens after 7 days without an authorization. Step 3 is enough then. The host may also be missing under **Allowed metadata hosts**.

More under [MCP](MCP) and [Applications](Applications).

## The API documentation is not found

The addresses are `/swagger-ui/index.html` (also reached through `/devcenter-api`) and `/api/docs` for the machine-readable description. Other addresses, such as `/swagger-ui.html` from the output of the Helm chart, show the web UI. If these do not work either, check `SPRING_API_DOCS_ENABLED` and the paths in your proxy.

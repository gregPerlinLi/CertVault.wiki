# System Settings

[中文](System-Settings-CN)

On **Administration** → **System settings**, superadmins change how CertVault behaves without restarting it. The page also contains the sign-in providers, described in [OIDC-Providers](OIDC-Providers).

## How it works

- A value saved here takes precedence over the environment variable and the Helm value. Changing the variable has no effect until you go back to the environment value.
- Changes apply as soon as they are saved. Other replicas take them over within about 10 seconds.
- New lifetimes only apply to sessions, tokens and links issued afterwards. Settings for issuing certificates do not change existing certificates.
- Each change is recorded in the [Audit-Log](Audit-Log) with the old and new value.
- The page needs a signed-in superadmin. API tokens and applications cannot use it.

## Change a setting

![System settings with one unsaved change](images/settings-page.en.png)

1. The setting. **Not saved** marks a change that is not in effect yet, **Set here** a value saved on this page.
2. The environment variable behind it
3. Back to the value of the environment
4. Check and save all changes

To change settings:

1. Edit one or more values.
2. Click **Review and save**.
3. Compare the old and new values.
4. Confirm with your password and click **Save**, or click **Confirm with a passkey**.

![Dialog with the old and new value and the password field](images/settings-review.en.png)

All changes are saved together, or none of them if one is invalid. **Discard** drops the changes you have not saved.

## Go back to the environment value

![A setting saved on this page, with the link back to the environment value](images/settings-overridden.en.png)

1. Click **Use the environment value: …** below the field.
2. Click **Review and save** and confirm.

The value shown there is the one from the environment variable, or the built-in default when the variable is not set.

## All settings

The defaults apply when neither this page nor the environment sets a value. In environment variables, durations are written as `30s`, `15m`, `1h` or `7d`, and lists are separated by commas.

### Sign-in and sessions

| Setting | Environment variable, key | Default | Meaning |
|---|---|---|---|
| Access token lifetime | `AUTH_ACCESS_TOKEN_TTL`, `auth.jwt.access-token-ttl` | `15m` | Renewed automatically by the web UI; rarely needs changing. From 1m to 1d. |
| Stay signed in for | `AUTH_REFRESH_TOKEN_TTL`, `auth.refresh-token.ttl` | `7d` | Users sign in again after this long without activity. From 5m to 365d. |
| Days to keep sign-in history | `AUTH_SESSION_RETENTION_DAYS`, `auth.session.retention-days` | `90` | Counted from sign-in, 0 keeps it forever. After shortening it, older records are deleted within an hour and cannot be restored. From 0 to 36500. |

### Passkeys

| Setting | Environment variable, key | Default | Meaning |
|---|---|---|---|
| Enable passkeys | `AUTH_PASSKEY_ENABLED`, `auth.passkey.enabled` | On | Passkeys already added are kept while this is off, but cannot be used. |
| Domain | `AUTH_PASSKEY_RP_ID`, `auth.passkey.rp-id` | Empty | Only the domain, e.g. example.com; empty for that of the site address. Changing it makes all existing passkeys unusable. |
| Display name | `AUTH_PASSKEY_RP_NAME`, `auth.passkey.rp-name` | `CertVault` | Name of the site in the browser's prompt. |
| Allowed site addresses | `AUTH_PASSKEY_ORIGINS`, `auth.passkey.origins` | Empty | Full addresses such as https://cv.example.com, separated by commas; empty for the server address. |

### AI clients and OAuth

| Setting | Environment variable, key | Default | Meaning |
|---|---|---|---|
| Requests per minute | `MCP_RATE_LIMIT_PER_MINUTE`, `mcp.rate-limit-per-minute` | `60` | MCP requests per token on each replica, 0 for no limit. From 0 to 100000. |
| Certificates per minute | `MCP_ISSUE_RATE_LIMIT_PER_MINUTE`, `mcp.issue-rate-limit-per-minute` | `10` | Issued or renewed through MCP per token, 0 for no limit. From 0 to 100000. |
| Private key link lifetime | `MCP_PRIVKEY_LINK_TTL`, `mcp.privkey-link-ttl` | `10m` | One-time links handed out by AI clients. From 1m to 1d. |
| Application access token lifetime | `OAUTH_ACCESS_TOKEN_TTL`, `oauth-server.access-token-ttl` | `1h` | Renewed automatically by the application. From 1m to 1d. |
| Application authorization lifetime | `OAUTH_REFRESH_TOKEN_TTL`, `oauth-server.refresh-token-ttl` | `30d` | An application unused for this long has to be authorized again. From 1h to 365d. |
| Let clients register themselves (DCR) | `OAUTH_DCR_ENABLED`, `oauth-server.dcr.enabled` | On | Needed when the server has no outbound access. |
| Read client metadata documents (CIMD) | `OAUTH_CIMD_ENABLED`, `oauth-server.cimd.enabled` | On | The server must be able to reach the client's website directly; otherwise turn this off. |
| Allowed metadata hosts | `OAUTH_CIMD_ALLOWED_HOSTS`, `oauth-server.cimd.allowed-hosts` | Empty | Separated by commas, *.example.com for subdomains; empty for any public host. |

### Issuing certificates

| Setting | Environment variable, key | Default | Meaning |
|---|---|---|---|
| CA certificate address | `PKI_BASE_URL`, `pki.base-url` | Value of `SERVER_BASE_URL` | Written into certificates (AIA) so clients can complete the chain; empty to leave it out. |
| Revocation list address | `PKI_CRL_BASE_URL`, `pki.crl-base-url` | Empty | Written into certificates as the CRL distribution point. Use a lasting http address; empty to leave it out. |
| Revocation list validity | `PKI_CRL_VALIDITY`, `pki.crl-validity` | `7d` | Lists are signed again when less than half remains. From 2h to 365d. |
| Certificate policy OIDs | `PKI_POLICY_OIDS`, `pki.policy-oids` | `2.23.140.1.2.2` | Written into SSL certificates, separated by commas; empty to leave them out. |
| CPS address | `PKI_CPS_URL`, `pki.cps-url` | Empty | Web address of the certification practice statement, may be empty. |
| Apple profile identifier | `PKI_PROFILE_IDENTIFIER`, `pki.profile-identifier` | Empty | E.g. com.example.certvault; empty to derive it from the server address. After a change, devices treat new files as a different profile. |

### Audit log

| Setting | Environment variable, key | Default | Meaning |
|---|---|---|---|
| Days to keep the audit log | `AUDIT_RETENTION_DAYS`, `audit.retention-days` | `180` | 0 keeps it forever. After shortening it, older entries are deleted overnight and cannot be restored. From 0 to 36500. |
| Write to the console | `AUDIT_STDOUT`, `audit.stdout` | On | Also print every entry as JSON to standard output, for log collectors. |

Before you change these:

- **Domain** (passkeys): every passkey added so far stops working. Users need another way to sign in.
- **Days to keep sign-in history** and **Days to keep the audit log**: a shorter period deletes older records for good, within an hour and at 03:30 server time respectively.
- **Revocation list address**: it stays in each certificate until it expires. Use an address you can keep, with plain http. See [Revocation](Revocation).
- **Apple profile identifier**: devices treat profiles with a new identifier as different ones and do not replace the installed profile.

For the passkey settings, CertVault checks that the domain and the addresses fit together and refuses a combination that browsers would not accept.

## What stays in the environment

These are only read when the server starts:

- the database connection
- the encryption and signing keys
- the server address (`SERVER_BASE_URL`)
- CORS origins and the sign-in cookie
- whether MCP and the OAuth server run (`MCP_ENABLED`, `OAUTH_SERVER_ENABLED`)

See [Configuration](Configuration).

## If a setting locks you out

Each value saved on this page is one row in the database table `system_setting`. Without the row, the environment value applies again, within about 10 seconds and without a restart.

1. Back up the database.
2. List the saved values:

```sql
SELECT setting_key, setting_value, updated_by, updated_at FROM system_setting;
```

3. Delete the row of the setting that causes the problem, for example:

```sql
DELETE FROM system_setting WHERE setting_key = 'auth.passkey.rp-id';
```

The keys are listed in the table above. Changes made in the database do not appear in the audit log.

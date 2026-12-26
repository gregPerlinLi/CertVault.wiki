# Audit Log

[中文](Audit-Log-CN)

The audit log records who changed what, when and from where. Superadmins see and export all entries under **Administration** → **Audit log**. Everyone else sees the entries about themselves under [My-Account](My-Account).

![Audit log with filters above the entries](images/audit-list.en.png)

## What is recorded

- Sign-ins, failed sign-ins and sign-outs
- Changes to certificates, CAs, users, sessions, tokens, applications and system settings
- Exports of private keys and of the audit log itself

Failed attempts at these actions are recorded too, for example an export with a wrong password. Viewing pages and downloading certificates without a private key is not recorded. Passwords, private keys and client secrets are never written to the log. For system settings, the old and new values are.

Entries cannot be edited or deleted in the web UI or over the API. Old ones are removed after the retention period.

Exporting a private key, cross-signing a CA and exporting the audit log are refused when the entry cannot be stored.

## Find entries

1. Choose a time range. The default is **7 days**. **Custom range** covers whole days, including the last one.
2. Narrow the list with the filters.
3. Click an action, actor, target or IP address in the list to filter by it.
4. Click **Clear filters** to remove all filters except the time range.

| Filter | Finds |
|---|---|
| Category, action, risk, result | Entries with exactly this value |
| Client | Web, CLI, API token, AI client (MCP) or System |
| Actor username | The exact username of who did it |
| IP prefix | Addresses starting with the text, such as `192.0.2.` |
| Target name or ID | Part of the name, or the complete ID, of what was acted on |

For everything a person did, use **Actor username**. For what others did to an account, enter its username under **Target name or ID**.

## Read an entry

Click the info icon at the end of a row.

![Details of a failed sign-in with four attempts](images/audit-details.en.png)

| Field | Meaning |
|---|---|
| Reason, result code | Why the action failed |
| Actor | Who did it, with the role at that time. For failed sign-ins, the name that was entered |
| Client | How the request came in, and the name of the application where known |
| API token | The token that was used |
| Session | The session that was used |
| Target | The certificate, CA, user, session, token or application |
| Affected user | The owner of the target |
| Details | More about the action, such as the changed fields. `confirm` tells whether a password or a passkey was used, `method` how someone signed in |

Failed sign-ins for the same account from the same address within one minute are combined into one entry. `count` is the number of attempts, `last` the time of the last one.

## Export

1. Set the time range and filters. The export contains what they match, not only the current page.
2. Click **Export** and choose **Export CSV** or **Export JSON**.

![Export menu](images/audit-export.en.png)

An export has at most 100,000 entries, newest first. For more, export shorter periods. The export is recorded as an entry with high risk.

In CSV files, values that a spreadsheet could run as a formula start with an apostrophe.

## How long entries are kept

Entries are kept for 180 days by default. Older ones are deleted every night at 03:30, server time. They cannot be restored. Change the period with **Days to keep the audit log** in [System-Settings](System-Settings); 0 keeps them forever.

To keep entries longer elsewhere, export them regularly or collect the console output.

## Console output for log collectors

Every entry is also printed to standard output as one line of JSON, unless **Write to the console** is turned off in [System-Settings](System-Settings). The line starts with the usual log prefix; the JSON begins at the first brace. Select lines that contain `"type":"audit"`.

```json
{"type":"audit","time":"2026-12-26T16:43:59.234+08:00","uuid":"23f4a968-1435-4c80-b3fb-8d83e7b23e1e","category":"AUTH","action":"LOGIN_FAILED","risk":"SENSITIVE","success":false,"code":444,"message":"Username or password error","actor":"carol","client":"WEB","ip":"198.51.100.7","targetType":"USER","targetId":"carol","detail":{"method":"password","count":1}}
```

Fields without a value are left out. Combined failed sign-ins are printed only once, at the first attempt, so the count in the console stays 1.

## What users see about themselves

**My activity** on the **Security** page shows users their own actions, actions by others on their account and their certificates, and failed sign-ins to their account. Other people appear by role only, without name, address or client. For failed sign-ins, the IP address and client are shown.

## All actions

The names in the last column are used in exports, the console output and the API.

### Authentication

| Action | Risk | Name |
|---|---|---|
| Signed in | Normal | `LOGIN` |
| Sign-in failed | Sensitive | `LOGIN_FAILED` |
| Signed out | Normal | `LOGOUT` |
| Refresh token reused | Sensitive | `REFRESH_REUSE` |
| Refresh token rejected | Sensitive | `REFRESH_REJECTED` |

### SSL certificates

| Action | Risk | Name |
|---|---|---|
| Issued SSL certificate | Normal | `SSL_ISSUE` |
| Renewed SSL certificate | Normal | `SSL_RENEW` |
| Renamed SSL certificate | Normal | `SSL_COMMENT` |
| Deleted SSL certificate | Sensitive | `SSL_DELETE` |
| Revoked SSL certificate | Sensitive | `SSL_REVOKE` |
| Exported SSL private key | High | `SSL_PRIVKEY_EXPORT` |
| Created a private key download link | Sensitive | `SSL_PRIVKEY_LINK` |

### CA certificates

| Action | Risk | Name |
|---|---|---|
| Created CA | Normal | `CA_CREATE` |
| Renewed CA | Normal | `CA_RENEW` |
| Imported CA | High | `CA_IMPORT` |
| Renamed CA | Normal | `CA_COMMENT` |
| Changed CA availability | Sensitive | `CA_AVAILABILITY` |
| Deleted CA | Sensitive | `CA_DELETE` |
| Revoked CA | High | `CA_REVOKE` |
| Exported CA private key | High | `CA_PRIVKEY_EXPORT` |
| Bound CA to user | Normal | `CA_BIND` |
| Unbound CA from user | Sensitive | `CA_UNBIND` |
| Cross-signed a CA | High | `CA_CROSS_SIGN` |
| Requested cross-signing | Normal | `CA_CROSS_REQUEST` |
| Approved cross-signing | High | `CA_CROSS_APPROVE` |
| Rejected cross-signing | Normal | `CA_CROSS_REJECT` |
| Cancelled a cross-signing request | Normal | `CA_CROSS_CANCEL` |
| Revoked a cross certificate | High | `CA_CERT_REVOKE` |
| Changed publishing of a cross certificate | Sensitive | `CA_CERT_PUBLISH` |

### Users

| Action | Risk | Name |
|---|---|---|
| Created user | Normal | `USER_CREATE` |
| Updated user | Normal | `USER_UPDATE` |
| Reset user password | High | `USER_PASSWORD_RESET` |
| Changed user role | High | `USER_ROLE_CHANGE` |
| Deleted user | High | `USER_DELETE` |
| Updated profile | Normal | `PROFILE_UPDATE` |
| Changed password | Sensitive | `PASSWORD_CHANGE` |
| Added a passkey | Sensitive | `PASSKEY_ADD` |
| Renamed a passkey | Normal | `PASSKEY_RENAME` |
| Removed a passkey | Sensitive | `PASSKEY_REMOVE` |

### Sessions

| Action | Risk | Name |
|---|---|---|
| Ended session | Sensitive | `SESSION_REVOKE` |
| Signed out everywhere | Sensitive | `SESSION_REVOKE_ALL` |

### API tokens

| Action | Risk | Name |
|---|---|---|
| Created API token | Sensitive | `TOKEN_CREATE` |
| Updated API token | Sensitive | `TOKEN_UPDATE` |
| Rotated API token | Sensitive | `TOKEN_ROTATE` |
| Revoked API token | Sensitive | `TOKEN_REVOKE` |
| Authorized an application | Sensitive | `OAUTH_AUTHORIZE` |
| Denied an application | Normal | `OAUTH_DENY` |
| Revoked an application | Sensitive | `OAUTH_REVOKE` |
| OAuth credential used twice | High | `OAUTH_REUSE` |

### Audit

| Action | Risk | Name |
|---|---|---|
| Exported audit log | High | `AUDIT_EXPORT` |

### System settings

| Action | Risk | Name |
|---|---|---|
| Changed system settings | High | `SETTINGS_UPDATE` |
| Saved a sign-in provider | High | `OIDC_PROVIDER_SAVE` |
| Deleted or restored a sign-in provider | High | `OIDC_PROVIDER_DELETE` |

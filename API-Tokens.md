# API tokens

[中文](API-Tokens-CN)

An API token lets a script, a CI job or an AI client use CertVault as you, without your password. Every user can create tokens for their own account; superadmins can also see and revoke the tokens of everyone.

You find them under **My account → API & integrations**, in the section **API tokens**.

![The API tokens section with one active token and the buttons to edit, rotate and revoke it](images/token-list.en.png)

## Create a token

1. Open **API & integrations** and click **New token**.
2. Enter a **Name** that says where the token is used, for example `Renewal job`.
3. Select the **Scopes** the job needs.
4. To allow only some actions of a scope, click **All** next to it and select those permissions.
5. Choose the **Expiration**: 7, 30 or 90 days, 1 year, **No expiration**, or **Custom date and time…** (at most 3650 days ahead).
6. Click **Create token**.
7. Click **Copy** and store the value in your secret store. CertVault keeps only a hash of it and cannot show it again.

![The New API token dialog: the read scope with all permissions, the write scope narrowed down to renewing](images/token-create.en.png)

![The dialog that shows the new token value once](images/token-created.en.png)

Send the token with every request:

```http
Authorization: Bearer cvt_...
```

All token values start with `cvt_`. Examples are on the page [REST API](REST-API).

You can have up to 50 tokens that are not revoked. Expired tokens count until you revoke them.

## Scopes

| Scope | Allows |
|---|---|
| `read` | Read-only access (GET requests) |
| `write` | Create, modify and delete resources. Every request other than GET needs it, including the certificate tools and private key exports |
| `admin` | Use your admin privileges. Only administrators and superadmins can select it. Without it, the token acts as an ordinary user, whatever your role is |

Two rules are easy to miss:

- `admin` does not include `write`. A token that creates CAs or binds users needs both.
- The scopes `read` and `write` do not separate strictly as long as no permission is selected: a token with only `write` can also read. Select permissions when it matters.

A token never has more rights than you have now. If your role is lowered, your tokens lose the rights at once.

## Permissions

Permissions narrow a scope down:

- Nothing selected in a scope: the token may do everything in it, except the locked permissions.
- One or more selected: only those are allowed in this scope. Other selected scopes are not affected.
- Locked permissions are granted only when you select them. They add to the token and do not narrow the scope down.

| Permission | Name in the UI | Scope | Allows | Minimum role | Only when selected explicitly |
|---|---|---|---|---|---|
| `profile:read` | Profile | `read` | Read account information | User | No |
| `ssl:read` | View SSL certificates | `read` | List certificates, download certificates and chains | User | No |
| `ca:read` | View CA certificates | `read` | List bound CAs, download CA certificates | User | No |
| `audit:read` | My audit log | `read` | Read your own activity | User | No |
| `mcp` | Connect AI clients (MCP) | `read` | Let AI clients act for you through MCP; what they can do still depends on the other permissions, and private keys never pass through the AI | User | **Yes** |
| `ssl:issue` | Issue SSL certificates | `write` | Request new certificates from bound CAs | User | No |
| `ssl:renew` | Renew SSL certificates | `write` | Renew certificates, optionally revoking the old version | User | No |
| `ssl:comment` | Edit SSL comments | `write` | Change certificate comments | User | No |
| `ssl:revoke` | Revoke SSL certificates | `write` | Put certificates on the CRL | User | No |
| `ssl:delete` | Delete SSL certificates | `write` | Delete certificates, optionally revoking them | User | No |
| `ssl:privkey` | Export SSL private keys | `write` | Download private keys, PFX or Apple profiles with keys (account password still required) | User | **Yes** |
| `tools` | Certificate tools | `write` | Analyze, inspect and convert; nothing is stored | User | No |
| `ca:view` | View managed CAs | `admin` | List the CAs you manage and their certificate counts | Administrator | No |
| `ca:manage` | Manage CAs | `admin` | Create, import and renew CAs, edit comments, enable or disable | Administrator | No |
| `ca:revoke` | Revoke and delete CAs | `admin` | Revoke intermediate CAs, delete CAs | Administrator | No |
| `ca:privkey` | Export CA private keys | `admin` | Download CA private keys (account password still required) | Administrator | **Yes** |
| `ca:cross` | Cross-sign CAs | `admin` | Cross-sign CAs, answer requests, revoke cross certificates (account password still required) | Administrator | **Yes** |
| `binding` | CA binding | `admin` | List users, bind or unbind CAs | Administrator | No |
| `users:manage` | User management | `admin` | Create, modify and delete users and roles | Superadmin | No |
| `sessions:manage` | Session management | `admin` | View and end any user's sessions | Superadmin | No |
| `audit:all` | Site-wide audit log | `admin` | Read and export everyone's audit log | Superadmin | No |

"Minimum role" is the lowest role that can grant the permission. A permission in the `admin` scope that changes something also needs the `write` scope. If you select `write` only for that reason, select one harmless permission in it, such as **Certificate tools**; otherwise the token may also do everything in `write`.

> **Note:** Issuing returns the new private key in the response, once. A token with `ssl:issue` therefore sees the keys of the certificates it issues, even without `ssl:privkey`. Exporting a key later needs `ssl:privkey` and your account password.

## What a token can never do

These need you to be signed in, whatever the scopes are:

- Create, list, change, rotate or revoke API tokens
- Change your profile or password, and manage passkeys
- List or end your own sign-in sessions
- Open a one-time private key link
- Authorize applications, or list and revoke them
- Read or change the system settings and OIDC providers

The server answers with status 403.

## Change a token

Editing keeps the token value, so nothing that uses it has to be updated.

1. Click **Edit** (the pencil) in the row of the token.
2. Change the name, scopes, permissions or expiration. **Keep the current expiry** leaves the date as it is; any other choice counts from now.
3. Click **Save**. New permissions apply at once.

Expired tokens can be edited and work again with a new expiration. Revoked tokens cannot be changed.

## Rotate a token

Rotating replaces the value and keeps the name and permissions. **The old value stops working immediately**, so have access to the place where it is stored before you start.

1. Click **Rotate** in the row of the token.
2. Leave **Reset to the original lifetime**, or choose another expiration.
3. Click **Rotate**, then copy the new value.
4. Update the job that uses it.

![The Rotate API token dialog with the warning that the old value stops working](images/token-rotate.en.png)

If a job must not be interrupted, create a second token instead, switch the job over, and revoke the first.

## Revoke a token

Revoking cannot be undone. Anything that uses the token stops working immediately.

1. Click **Revoke** in the row of the token.
2. Confirm with **Revoke**.

Revoke a token when its job ends or its value may have leaked. Changing your password does not affect your tokens. Deleting a user revokes all of their tokens.

Superadmins find the tokens of all users under **Sessions & tokens**; see [Sessions and tokens](Sessions-and-Tokens).

## Tokens in CI

- One token per job, so you can revoke one without stopping the others, and tell them apart in the [audit log](Audit-Log).
- Select permissions. A job that only renews needs `ssl:read` and `ssl:renew`.
- Set an expiration and rotate before it is reached. CertVault shows the date in the list.
- Store the value as a protected, masked variable of the CI system. Do not write it into the repository, the command line or the log.
- Avoid `ssl:privkey` in CI: the export also needs your account password, which would then have to be stored there too. Renewing keeps the private key, so it only has to be exported once.
- Check **Last used** from time to time and revoke what is no longer used.

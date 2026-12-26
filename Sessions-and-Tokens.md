# Sessions and Tokens

[中文](Sessions-and-Tokens-CN)

**Sessions & tokens** under **Administration** shows who is signed in, all API tokens and all authorized applications, and lets you cut off access. The page is for superadmins. For your own sessions and tokens, see [My-Account](My-Account) and [API-Tokens](API-Tokens).

There are three independent kinds of access. Ending one does not affect the others:

| Kind | Used by | How to stop it |
|---|---|---|
| Session | A person in the browser | **End session** or **Sign out user** |
| API token | Scripts and the CLI | **Revoke** |
| Authorized application | AI clients and the CLI signed in through the browser | **Revoke** |

## Lock out a compromised account

1. On the [Users](Users) page, reset the password and select **Also remove the user's passkeys**.
2. On this page, find the user under **Sign-in records** and choose **Sign out user**.
3. Search for the username under **API tokens** and revoke the active tokens.
4. Do the same under **Authorized applications**.
5. If the account uses an external provider, block it there too. Otherwise the person can sign in again.
6. Check what was done in the [Audit-Log](Audit-Log).

## Sessions

![Online sessions of all users with buttons to end them](images/sessions-records.en.png)

Search by username, display name, IP address or region, and choose **All**, **Online** or **Offline**. Click a column header to sort.

The icons at the end of an online session:

- **End session** (cross) ends only this session. It is not offered for the one you are using.
- **Sign out user** (arrow) ends all sessions of the user. It is not offered for your own account.

Both ask for confirmation.

![Confirmation for ending one session](images/sessions-end.en.png)

The user has to sign in again. With several replicas, the others notice within 5 seconds.

### How long records are kept

Sessions without activity for 7 days go offline by themselves. Records of ended sessions are deleted 90 days after the sign-in; a job checks every hour. Active sessions are never deleted. Change both periods with **Stay signed in for** and **Days to keep sign-in history** in [System-Settings](System-Settings).

## API tokens

![API tokens of all users](images/sessions-tokens.en.png)

The list shows the first characters of each token, never the whole value. Search by name, prefix or owner, and filter by status. A number after a scope, such as "write · 2", means the token is limited to that many permissions of the scope.

1. Click the bin icon of a token.
2. Confirm with **Revoke**.

The next request with the token is refused. Revoking cannot be undone; the owner has to create a new token. Revoked tokens stay in the list.

## Authorized applications

![Applications authorized by users](images/sessions-apps.en.png)

These are AI clients and CLI installations that a user allowed to act for them. "Unverified application" means that the name was chosen by the application itself and CertVault cannot check it.

1. Click the icon at the end of the row.
2. Confirm with **Revoke**.

The application loses access at once. The user can authorize it again. An application that was not used for 30 days has to be authorized again anyway. See [Applications](Applications).

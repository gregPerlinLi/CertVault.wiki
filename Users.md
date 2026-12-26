# Users

[中文](Users-CN)

The **Users** page under **Administration** lists all accounts. Admins can look up users here. Everything that changes an account is for superadmins only.

| | Admin | Superadmin |
|---|---|---|
| See, search and sort the list | yes | yes |
| Create and import users | no | yes |
| Edit names and email addresses | no | yes |
| Change roles, delete users | no | yes |
| Reset passwords, remove passkeys | no | yes |
| See and end sessions of users | no | yes |

Admins decide which users may use their CAs on a separate page, see [CA-Binding](CA-Binding).

![Users page with numbered markers](images/users-list.en.png)

1. Create one user
2. Import users from a CSV file
3. Change the role of the selected users; **Delete** is next to it
4. Search by username, display name or email. You can also filter by role
5. Click a name or an email address to edit it
6. Sessions and password reset of this user

## Roles

| Role | What it can do |
|---|---|
| User | Request and manage own SSL certificates from the CAs bound to them |
| Admin | Also create and manage own CAs and decide who may use them |
| Superadmin | Everything, including all CAs and certificates, users, the audit log and system settings |

## Create a user

1. Click **New user**.
2. Enter the username, display name, email and an initial password. The username can have up to 50 characters, cannot be changed later and cannot contain spaces.
3. Choose the role.
4. Click **Create user**.
5. Give the user the password over a secure channel, and ask them to change it.

![Dialog for creating a user](images/users-create.en.png)

Give every account its own email address. CertVault does not refuse duplicates, but email is used for signing in and for matching external sign-ins.

## Import users from a CSV file

The file has no header row and exactly five columns, separated by commas, in this order:

| Column | Content |
|---|---|
| 1 | Username, up to 14 characters, not used by an existing account |
| 2 | Display name |
| 3 | Email |
| 4 | Password |
| 5 | `user`, `admin` or `superadmin`; upper or lower case does not matter |

```csv
oscar,Oscar Tan,oscar@example.com,Ch4nge-me!,user
paula,Paula Qiu,paula@example.com,Ch4nge-me!,user
"quinn",Quinn Fang,quinn@example.com,"a,b-Ch4nge",admin
```

1. Save the file as UTF-8. Put values that contain a comma in double quotes, and do not add spaces after the commas.
2. Click **Import CSV**, then **Add CSV file**. You can add several files.
3. Check the preview. Remove rows with the cross at the end.
4. Click **Create … users**.

![Import dialog with three users in the preview](images/users-import.en.png)

- A row with another number of columns stops the whole file from being read.
- Rows with an unknown role are left out without a message. Compare the number in the preview with your file.
- If a username or an email address occurs twice, only the first row is kept.
- The server creates all users or none. It refuses the import if a username already exists or is too long, and names the existing users.

Delete the file afterwards: it contains passwords.

## Edit a name or email

1. Click the display name or email in the list.
2. Change it and press Enter.

On a narrow screen these columns are hidden; use a wider window.

## Change roles

Changing a role signs the user out everywhere. Their API tokens stay, but are limited by the new role.

1. Select one or more users.
2. Click **Change role**.
3. Choose **User** or **Admin** and click **Update**.

![Dialog for choosing the new role](images/users-role.en.png)

You cannot change your own role. This dialog neither grants the superadmin role nor takes it away. To get another superadmin, create the account with that role.

## Reset a password and remove passkeys

1. Click the key icon in the row of the user.
2. Enter a new password.
3. If a device was lost or the account may be compromised, select **Also remove the user's passkeys**.
4. Click **Update**.

![Dialog for resetting a password, with the option to remove passkeys](images/users-reset.en.png)

A reset does not end sessions and does not revoke API tokens. If the account may be compromised, also sign the user out as described next, and revoke tokens and applications in [Sessions-and-Tokens](Sessions-and-Tokens).

## Sessions of a user

Click the screen icon in the row of the user. The dialog shows the five most recent online sessions and the last 20 offline ones.

- **Sign out selected** ends the sessions you ticked.
- **Sign out all** ends all of them, including those not listed.

![Online and offline sessions of a user](images/users-sessions.en.png)

## Delete users

> **Note:** Deleting cannot be undone on this page. Certificates of a deleted user are **not** revoked and stay valid until they expire. Revoke those that must no longer be trusted first, see [Revocation](Revocation).

1. Select one or more users.
2. Click **Delete** and confirm. You cannot delete yourself.

![Confirmation for deleting a user](images/users-delete.en.png)

| | What happens |
|---|---|
| Sessions | Ended |
| API tokens | Revoked |
| Authorized applications | Revoked |
| Passkeys | Removed |
| SSL certificates | Stay in CertVault with their private keys. Superadmins see them, and so do admins for the CAs bound to them |
| CAs | Stay, keep their state, and still show the deleted user as owner. Superadmins can manage them |
| Audit log | Kept |

If the person can sign in through an external provider, deleting the account does not keep them out: the next such sign-in creates a new, empty account with the role User. Block them at the provider as well.

### Use a deleted username again

**New user** refuses a username that was deleted, with the message "Duplicate entry". Importing it from a CSV file works, but restores the old account with the new name, email, password and role. The new user then owns the certificates and CAs of the previous one. Only do this for the same person; otherwise choose another username.

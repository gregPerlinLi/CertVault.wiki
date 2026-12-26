# My Account

[中文](My-Account-CN)

Here you change your name, email address and password, check where you are signed in, and see what happened to your account. Every user has these pages.

Open them under **My account** in the sidebar, or from the menu behind your name at the top right. The menu also has **Sign out**.

| Page | What it is for |
|---|---|
| **Profile** | Name, email, password and passkeys |
| **Security** | Active sessions, sign-in history and activity |
| **API & integrations** | See [API-Tokens](API-Tokens), [Applications](Applications) and [MCP](MCP) |

![Profile page with identity, password and passkeys](images/account-profile.en.png)

## Change your name or email

1. Open **Profile**.
2. Click the edit icon next to **Display name** or **Email**.
3. Enter the new value and click **Save**.

The username cannot be changed. CertVault does not send a confirmation to a new email address, so check it for typing errors. Use an address that no other account has: you can sign in with it, and an external sign-in is matched to an account by it.

## Change your password

1. On the **Profile** page, enter the **New password**.
2. Enter your **Current password** and click **Change password**. If you have a passkey, you can click **Confirm with a passkey** instead.

![Password form with the new and current password and a passkey button](images/account-password.en.png)

Other devices stay signed in after a password change. If someone else may know your password, sign them out as described below.

If your account was created by an external sign-in, it has no password. Enter a new one and click **Set password**. If the account has a passkey, confirm with it.

![Form for setting the first password](images/account-first-password.en.png)

For passkeys, see [Sign-In-and-Passkeys](Sign-In-and-Passkeys).

## Check your active sessions

A session is one sign-in on one device or browser. The **Security** page lists the five most recent active ones under **Active sessions**. **This device** marks the one you are using.

![Active sessions with sign-in time, IP address, platform and browser](images/account-sessions.en.png)

The place below the IP address is an estimate from a location service. It is "Unknown" for private addresses, or when the service cannot be reached.

### Sign out other devices

1. Select the sessions you do not need or recognise. The checkbox in the table header selects all listed ones except this device.
2. Click **Sign out selected** and confirm.

If you had more than five active sessions, the next ones appear afterwards. Repeat the steps for them.

### Sign out everywhere

**Sign out all** ends every session, including the ones not listed and the one you are using. You then have to sign in again.

If you do not recognise a session, also change your password, check your passkeys, and look through your [API-Tokens](API-Tokens) and [Applications](Applications). Those are separate from sessions and keep working after you sign out.

## Sign-in history

**Sign-in history** shows your last 20 ended sessions. By default, records are deleted 90 days after the sign-in; superadmins can change this.

![Sign-in history with ended sessions](images/account-history.en.png)

## My activity

**My activity** is your part of the audit log. It contains:

- what you did yourself
- what others did to your account and your certificates, for example a superadmin exporting your private key
- failed sign-ins to your account

![My activity, with an entry by a superadmin](images/account-activity.en.png)

Other people are shown by role only, such as "A Superadmin", and without their IP address. For failed sign-ins the IP address is shown. Several failures from the same address within a minute are combined into one entry with the number of attempts.

Choose a time range at the top, or filter by category, action, risk, result, or target name or ID. The info icon at the end of a row opens the details. The actions are explained in [Audit-Log](Audit-Log).

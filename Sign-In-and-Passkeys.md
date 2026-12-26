# Sign-In and Passkeys

[中文](Sign-In-and-Passkeys-CN)

This page covers the ways to sign in to CertVault, how to add and remove passkeys, and what to do when you lose a device. It applies to every user; the parts about server requirements are for whoever runs the server.

![Sign-in page with a password form, a passkey button and a button for an external provider](images/signin-page.en.png)

1. Username or email, with the password
2. A passkey you added earlier
3. An external provider set up by a superadmin; there can be several, or none

## Sign in with a password

1. Enter your username or email address and your password.
2. Click **Sign in**.

If two accounts have the same email address, sign in with the username: the address does not say which account you mean.

## Sign in with a passkey

A passkey is a key pair kept by your device or password manager. You unlock it with a fingerprint, your face, a device PIN or a security key, and the server only stores the public half. Add one first, as described below.

**With the button:**

1. Click **Sign in with a passkey**.
2. The browser lists the passkeys it has for this site. Choose your account and unlock it. You do not need to enter a username.

**From the username field:** click into **Username or email**. Browsers that support it list your passkeys among the autofill suggestions. Choose one and unlock it.

The dialogs come from the browser or operating system, so they look different on each device. The button is only shown when the server offers passkeys and your browser supports them.

## Sign in with an external provider

1. Click **Continue with …**.
2. Sign in at the provider. It sends you back to CertVault.

The first time, CertVault decides which account you get:

```mermaid
flowchart TD
  A["Signed in at the provider"] --> B{"Identity already linked to an account?"}
  B -- "yes" --> C["Sign in to that account"]
  B -- "no" --> D{"Email address present and verified?"}
  D -- "no" --> E["Sign-in refused"]
  D -- "yes" --> F{"Account with this address?"}
  F -- "yes" --> G["Link the identity to it"]
  F -- "no" --> H["Create an account with the role User"]
  G --> C
  H --> C
```

- After the first sign-in, the link uses the provider's own identifier for you. A new email address at the provider or in CertVault does not break it.
- "Verified" is what an OpenID Connect provider reports in the `email_verified` claim. Plain OAuth2 providers such as GitHub have no such claim, and CertVault accepts their address as verified.
- A new account takes the username from the provider. If the name is taken, a number is added, such as `olivia_1`. It has no password yet.

![Message "The email address of the external account is not verified" on the sign-in page](images/oidc-unverified.en.png)

To set up providers, see [OIDC-Providers](OIDC-Providers).

## Add a passkey

1. Open **Profile** under **My account** and find **Passkeys**.
2. Click **Add a passkey**.
3. Enter a **Name** if you like. Without one, CertVault uses the name of the password manager when it recognises it, otherwise "Passkey".
4. Confirm your identity: enter your account password and click **Continue**, or click **Confirm with a passkey** if you already have one.
5. Follow the browser's dialog to create the passkey.

![Dialog for adding a passkey, with a name and the account password](images/signin-passkey-add.en.png)

An account can have up to 20 passkeys. A device or password manager that already holds one for your account does not create a second one.

![List with one passkey, its name, when it was added and last used](images/signin-passkey-list.en.png)

**Synced** means the password manager copies the passkey to your other devices. **This device only** means it is lost with the device, so add a second passkey elsewhere or keep a password.

## Rename or remove a passkey

- To rename, click the pencil icon, enter a new name and click **Save**.
- To remove, click the bin icon and confirm with **Remove**. You can no longer sign in or confirm actions with this passkey. This cannot be undone, but you can add a new one.

If the browser or password manager keeps offering a passkey you removed, delete it there too. It no longer works in CertVault.

## Where a passkey replaces the password

These actions ask you to confirm who you are. Use the account password, or **Confirm with a passkey**:

| Action | Who |
|---|---|
| Export the private key of an SSL certificate, in any format that contains the key | Everyone with access to the certificate |
| Export the private key of a CA | Admins and superadmins |
| Cross-sign a CA, or sign an approved cross-signing request | Admins and superadmins |
| Change your password | Everyone |
| Add another passkey | Everyone |
| Save system settings | Superadmins |
| Add, change, delete or restore a sign-in provider | Superadmins |

Each confirmation is valid for one action, within 5 minutes, in the current session. API tokens and applications cannot use passkeys.

## Accounts without a password

Accounts created by an external sign-in start without a password.

- **Add a passkey:** possible without further confirmation within 10 minutes of signing in. After that, sign in again first.
- **Set a password:** on the **Profile** page, enter it and click **Set password**. If the account has a passkey, confirm with it.
- With neither of the two, you can sign in through the provider, but not carry out the actions in the table above that need confirmation.

## Server requirements for passkeys

- The site must be opened over **https** with a **host name**. Browsers do not allow passkeys on IP addresses or plain http; `http://localhost` works for development.
- `SERVER_BASE_URL` must be that address, or the allowed addresses must be set in [System-Settings](System-Settings).
- Passkeys belong to a domain. If the domain changes, every existing passkey stops working and users have to add new ones. Make sure they can still sign in another way before you move.

If the requirements are not met, passkeys are turned off and the server log says why. The **Profile** page then shows "Passkeys are not enabled on this server."

## If you lose a device

1. Sign in another way: with your password, an external provider or another passkey.
2. Remove the passkey of the lost device on the **Profile** page.
3. On the **Security** page, sign out the sessions of that device. See [My-Account](My-Account).

If you have no other way in, ask a superadmin to reset your password and select **Also remove the user's passkeys**. They should also end your sessions, because a password reset does not do that. See [Users](Users).

> **Note:** Changing `SUPERADMIN_PASSWORD` does not reset an existing superadmin account; it is only used when the account is first created. Give a second person the superadmin role, so that one of them can help the other.

## How long a session lasts

You stay signed in as long as you use CertVault at least once every 7 days. Each use starts the period again. Superadmins can change it with **Stay signed in for** in [System-Settings](System-Settings).

A session ends earlier when:

- you sign out, or you or a superadmin end the session
- your role is changed or your account is deleted
- the sign-in cookie is presented a second time after it was replaced, which can mean it was copied. The session is ended and the event appears in the [Audit-Log](Audit-Log)

Changing or resetting a password does **not** end existing sessions.

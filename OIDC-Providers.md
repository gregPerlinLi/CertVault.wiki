# OIDC Providers

[中文](OIDC-Providers-CN)

Users can sign in to CertVault with an account they already have elsewhere, such as Keycloak, Authentik or GitHub. This page shows superadmins how to connect such a provider. How it looks for users, and how an external identity is matched to an account, is described in [Sign-In-and-Passkeys](Sign-In-and-Passkeys).

> **Note:** Only add providers you trust. Whoever controls a provider can sign in as any CertVault user whose verified email address it reports, including superadmins. New people who can sign in at the provider get an account with the role User.

## Before you start

- `SERVER_BASE_URL` must be the public https address of CertVault. The redirect address is built from it.
- The CertVault server must be able to reach the provider, not only your browser.
- The provider must send an email address. With OpenID Connect it must also be marked as verified.

OpenID Connect (OIDC) is a sign-in protocol on top of OAuth2. Providers that support it publish their addresses, which CertVault can read for you.

## Add a provider

1. Open **System settings** and find **Sign-in providers (OIDC / OAuth2)**.
2. Click **Add provider**.
3. Enter a **Display name** and an **Identifier**. The identifier is part of the redirect address and cannot be changed later.
4. Copy the redirect address and register it at the provider, together with a new client for CertVault.
5. Enter the **Client ID** and **Client secret** you got from the provider.
6. Enter the **Issuer** and click **Read endpoints**. Check the addresses that were filled in.
7. Confirm with your password and click **Save**, or click **Confirm with a passkey**.
8. Open the sign-in page in a private window and try the new button. Stay signed in in the first window until it works.

The button appears at once, on other replicas within about 10 seconds.

![First part of the form: name, identifier, redirect address and client](images/oidc-form-client.en.png)

## All fields

| Field | Required | Meaning |
|---|---|---|
| Display name | yes | Shown on the button as "Continue with …" |
| Identifier | yes | Lower case letters, digits, `-` and `_`, up to 50 characters, starting with a letter or digit |
| Logo | no | An https address, or an uploaded image of up to 40 KB (PNG, JPEG, SVG or WebP) |
| Redirect address | shown only | `SERVER_BASE_URL` followed by `/api/v1/auth/oauth/callback/` and the identifier |
| Client ID | yes | Name of CertVault at the provider |
| Client secret | no | Password of CertVault at the provider; leave empty only if the provider issued none |
| Scopes | yes | What CertVault asks for, separated by commas. With `openid` it uses OIDC, otherwise plain OAuth2. Default: `openid,email,profile` |
| Client authentication | yes | How the secret is sent: HTTP Basic (default) or POST. **Read endpoints** chooses it |
| Issuer | no | Address of the provider, needed for **Read endpoints** |
| Authorization endpoint | yes | Where the browser is sent to sign in |
| Token endpoint | yes | Where the server exchanges the result for tokens |
| User info endpoint | without `openid` | Where the server reads the user's data |
| Key set address (JWKS) | with `openid` | Public keys for checking the provider's tokens |
| User identifier field | no | Usually empty: `sub` with OIDC, `id` with OAuth2 |
| Enabled | | While off, the sign-in page does not offer the provider |

**Read endpoints** loads `/.well-known/openid-configuration` below the issuer. It fails if the server cannot reach the address, or if the document names another issuer. Copy the issuer exactly as the provider shows it.

## Example: Keycloak

This example was made with Keycloak 26.0, a realm called `example` and CertVault at `https://certvault.example.com`. The pictures show a test Keycloak on `http://localhost:18083`. In production, both must use https.

### Create the client in Keycloak

1. In the admin console, choose the realm and open **Clients**.
2. Click **Create client**. Leave **Client type** at OpenID Connect, enter `certvault` as **Client ID**, and click **Next**.
3. Turn on **Client authentication** and keep **Standard flow** selected. Click **Next**.
4. Enter the redirect address under **Valid redirect URIs**: `https://certvault.example.com/api/v1/auth/oauth/callback/keycloak`.
5. Click **Save**.
6. Open the **Credentials** tab and copy the **Client Secret**.

![Login settings of the new Keycloak client with the redirect address](images/oidc-kc-client.en.png)

### Add it to CertVault

1. Click **Add provider** and enter:

| Field | Value |
|---|---|
| Display name | `Keycloak` |
| Identifier | `keycloak` |
| Client ID | `certvault` |
| Client secret | the copied value |
| Issuer | `https://keycloak.example.com/realms/example` |

2. Click **Read endpoints**. The four addresses are filled in.
3. Confirm and click **Save**.

![Second part of the form with the addresses read from Keycloak](images/oidc-form-endpoints.en.png)

### Try it

Click **Continue with Keycloak** on the CertVault sign-in page and sign in.

![Sign-in page of Keycloak](images/oidc-kc-login.en.png)

The test had these results:

| Keycloak user | CertVault before | Result |
|---|---|---|
| `emma.lin`, verified `emma@example.com` | Account `emma` with this address | Signed in as `emma`, identity linked |
| `olivia`, verified `olivia@example.com` | No account | New account `olivia` with the role User |
| `peter`, address not verified | No account | Refused: "The email address of the external account is not verified." |

For the last case, turn on **Email verified** for the user in Keycloak, or have users confirm their address there.

## Plain OAuth2, such as GitHub

Some providers do not support OIDC. Leave `openid` out of the scopes and enter the addresses by hand. For GitHub, create an OAuth app there with the redirect address as its callback URL, then use:

| Field | Value |
|---|---|
| Scopes | `read:user,user:email` |
| Issuer | empty |
| Authorization endpoint | `https://github.com/login/oauth/authorize` |
| Token endpoint | `https://github.com/login/oauth/access_token` |
| User info endpoint | `https://api.github.com/user` |
| Key set address (JWKS) | empty |
| User identifier field | empty |

CertVault reads `id`, `login`, `name` and `email` from the user info endpoint. If the answer has no email address, the first sign-in is refused with "The external account does not provide an email address." On GitHub, the user then has to choose a public email address in the profile.

OAuth2 does not tell whether an address is verified, and CertVault accepts it as it is. Only use providers that verify addresses themselves. With a public provider such as GitHub, anyone who has an account there can sign in and gets the role User.

## Providers from the environment

![List with a provider from the environment and one added in the web UI](images/oidc-list.en.png)

Providers configured in the application configuration or Helm values are marked **environment**. See [Configuration](Configuration) for how to define them.

- **Change one:** click the pencil icon, edit and save. Your version now replaces the one from the environment and is marked **Replaces environment**. Later changes in the environment have no effect.
- **Go back:** click the arrow icon **Go back to the environment**, confirm your identity and click **Go back**. Links to accounts are kept.
- **Turn one off:** edit it, switch off **Enabled** and save. It cannot be deleted here.

`ENABLE_OIDC=false` only turns off the providers of the environment. Those added or replaced on this page keep working.

## Client secrets

- Secrets are stored encrypted with the server's RSA key and are never shown again. Leave the field empty when editing to keep the current one.
- If you move the token endpoint to another server, enter the secret again. This prevents it from being sent to a server it was not meant for.
- If the RSA key of the server was replaced, the provider is marked **Not usable**. Enter the secret again.

## Turn off or delete a provider

To stop sign-ins for a while, edit the provider and switch off **Enabled**. The links to accounts are kept.

Deleting removes the provider and all its links to accounts. The accounts stay, but people without a password or passkey can no longer sign in until a superadmin resets their password. Users who are signed in stay signed in.

1. Check the number of linked accounts in the list.
2. Click the bin icon.
3. Confirm with your password and click **Delete**, or click **Confirm with a passkey**.

![Dialog for deleting a provider with the number of linked accounts](images/oidc-delete.en.png)

If you add the provider again later, accounts are matched by verified email address, as at the first sign-in.

## Problems

| What you see | What to check |
|---|---|
| "Could not read the endpoints" | Can the server reach the issuer? Is the address complete, and is its certificate trusted by the server? |
| The provider reports an invalid redirect address | The address registered there must match the one in the form exactly, including https |
| "The email address of the external account is not verified." | Verify the address at the provider |
| "The external account does not provide an email address." | Add the `email` scope, and check that the user has an address |
| The button is missing | Is the provider enabled? Is it marked **Not usable**? |
| No one can sign in as a superadmin any more | See [Troubleshooting](Troubleshooting) |

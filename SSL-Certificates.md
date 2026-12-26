# SSL certificates

[中文](SSL-Certificates-CN)

This page covers requesting, finding, inspecting, renewing and deleting SSL certificates. Every user can do this for their own certificates; admins also for all certificates issued by CAs they are bound to, superadmins for all.

## The list

Open **SSL certificates** in the sidebar.

![SSL certificate list with numbered controls](images/ssl-list.en.png)

1. Search
2. **Request certificate**
3. Filters for status and algorithm
4. **Details**
5. **Export**, see [Export and install](Export-and-Install)
6. **Renew**
7. **Revoke**, see [Revocation](Revocation)
8. **Delete**

The small line below each name shows the algorithm, the key size and the start of the UUID. Admins and superadmins also see an **Owner** column. On phones, status and expiry are shown below the name; tap the name for the details.

### Search, filter and sort

- The search covers the comment, the UUID, the UUID of the issuing CA, and the owner's username or display name. It does not cover the common name or alternative names, so a good comment helps.
- **Status** filters by the validity dates only. A revoked certificate still appears under **Valid** until it expires.
- Select a column heading to sort. **Clear filters** resets the filters.

### Statuses

| Status | Meaning |
| --- | --- |
| Valid | 30 days or more left |
| Expiring | Less than 30 days left |
| Expired | The end date has passed |
| Not yet valid | The start date is in the future |
| Revoked | On the CRL. The row is dimmed; rest the mouse on the status for reason and date |

## Request a certificate

You need at least one CA you are bound to. If the CA list in the dialog is empty, ask the owner of the CA for a [binding](CA-Binding).

1. Select **Request certificate**.
2. Choose the **Issuing CA**.
3. Choose the **Key size**. The algorithm is given by the CA.
4. Fill in the subject.
5. Set **Valid for**.
6. Select **Add name** for each name or IP address the service is reached by.
7. Enter a **Comment** and select **Request**.

![Request dialog with a DNS name and an IP address](images/ssl-request.en.png)

> **Note:** The common name is not copied to the alternative names. Browsers check only the alternative names, so enter the host name there too.

### Fields

| Field | Rules |
| --- | --- |
| Issuing CA | Required. Lists the enabled CAs you are bound to |
| Algorithm | Same as the CA, cannot be chosen |
| Key size | See the next table |
| Country | Required, two capital letters such as `CN` |
| Province / state, City, Organization, Organizational unit | Required. A comma makes the request fail, so write `Example Inc.` instead of `Example, Inc.` |
| Common name | Required, usually the main host name |
| Valid for | 1 to 365 days, and not beyond the end of the CA |
| Subject alternative names | Optional in the form, but needed for websites |
| Comment | Required. The name shown in lists; it is not part of the certificate |

The email address of your account is added to the subject of the certificate.

### Algorithms and key sizes

| Algorithm of the CA | Key sizes | Default |
| --- | --- | --- |
| RSA | 2048, 3072, 4096, 5120 | 2048 |
| EC | 256, 384, 521 (curves P-256, P-384, P-521) | 256 |
| Ed25519 | 256 | 256 |

Apple devices do not support Ed25519 certificates.

When you request over the [REST API](REST-API), the algorithm of the CA also applies, whatever the request says. With an EC CA, key sizes below 320 become 256, up to 452 become 384, and larger ones become 521. For example, a request for RSA 2048 from an EC CA results in an EC 521 key. The 365-day limit is a rule of the web interface; the API only refuses an end date after that of the CA.

### Types of alternative names

| Type | Example | Notes |
| --- | --- | --- |
| DNS name | `app.example.com`, `*.example.com` | `*` stands for one label, at the start only |
| IP address | `10.0.0.1`, `2001:db8:0:0:0:0:0:1` | Write IPv6 addresses with all eight groups, without `::` |
| URI | `https://example.com` | `http://` or `https://` only |
| Email | `admin@example.com` | |
| Directory name | `CN=Example,O=Example Org,C=CN` | |
| EDI party name | `nameAssigner=Example,partyName=Example` | Avoid, see below |

> **Note:** Do not use **EDI party name** in version 3.11.1. OpenSSL cannot read the names of such a certificate, and therefore rejects its DNS names too.

### What the certificate may be used for

Every SSL certificate allows both server and client authentication (extended key usage), so it also works as a client certificate. It cannot sign other certificates.

## Details

Select the name or **Details**. The bar at the top shows how much of the lifetime has passed. **Overview** lists owner, issuing CA, UUID, key and dates.

![Overview tab of the details dialog](images/ssl-details.en.png)

**X.509 details** shows the content of the certificate and its chain.

![X.509 details with the chain up to the root](images/ssl-chain.en.png)

- The first line says whether every signature up to the root is correct. The possible results are explained in [Certificate tools](Certificate-Tools).
- Select a star or an entry in **Certificate hierarchy** to see the fields of that certificate below.
- If a CA in the chain is [cross-signed](Cross-Signing), **Available chains** lets you choose the root.
- **Show OIDs** adds the technical identifiers of the fields.

## Change the comment

1. Move the mouse over the row and select the pencil next to the name.
2. Enter the new comment and select **Save**.

The certificate itself does not change.

![Dialog for editing the comment](images/ssl-comment.en.png)

## Renew

Renewing issues a new certificate in place of the old one, valid from now on.

| Stays the same | Changes |
| --- | --- |
| Private key, subject, alternative names, allowed uses | Serial number |
| UUID, owner, comment, issuing CA | Start and end date |
| | Links to the CA certificate and CRL, and certificate policies, which follow the current system settings |

1. Select **Renew**.
2. Set **New validity**, 1 to 365 days from today. Remaining days of the old certificate are not added.
3. Select **Renew and revoke the old certificate** only if the old version must stop working. Services still using it then fail right away, and this cannot be undone.
4. Select **Renew**.
5. Export the certificate again and replace it on the server. CertVault does not install it for you. The private key on the server can stay.

![Renewal dialog with old and new end date](images/ssl-renew.en.png)

Renewing requires that the CA is enabled and that you are still bound to it. CertVault keeps only the newest version for export.

> **Note:** Never renew to replace a leaked key, because the key stays the same. This applies to revoked certificates too: they can be renewed and then show as **Valid** again, with the old key. Revoke the certificate and request a new one instead.

## Delete

Deleting removes the certificate and its private key from CertVault. You cannot restore them, export the key or revoke the certificate afterwards. Copies on servers keep working unless you also revoke.

1. Select **Delete**.
2. Keep **Also revoke** selected unless the certificate must stay usable. The option appears for certificates that are neither expired nor revoked.
3. Select **Delete**.

![Delete dialog with the option to revoke as well](images/ssl-delete.en.png)

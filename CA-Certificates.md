# CA certificates

[中文](CA-Certificates-CN)

This page explains how to create, import, renew, export and delete certificate authorities (CAs). Admins manage the CAs they own, superadmins manage all of them. Users only see the CAs they are bound to and can export their certificates, but not their private keys.

A CA is a certificate with a private key that signs other certificates. A **root CA** signs itself, and devices have to trust it explicitly. An **intermediate CA** is signed by another CA, its parent, and is trusted through it.

## Recommended layout

Use one root that only signs CAs, and one intermediate CA for each purpose or group of users. Issue SSL certificates from the intermediate CAs only.

```mermaid
flowchart TD
    R["Root CA: EC P-384, 10 years, installed on devices"]
    W["Web Issuing CA: 5 years, no sub-CAs"]
    D["Device CA: 5 years, no sub-CAs"]
    S1["SSL certificates of servers"]
    S2["SSL certificates of devices"]
    R --> W
    R --> D
    W --> S1
    D --> S2
```

These rules of the product are the reason:

- A root cannot be revoked, an intermediate CA can. If the key of an issuing CA leaks, you revoke that CA and keep the root on all devices. See [Revocation](Revocation).
- Access is given per CA. With separate intermediate CAs you decide for each one who may use it. See [CA binding](CA-Binding).
- No certificate may outlive the CA that signs it. A root with 10 years leaves room to renew intermediate CAs with 5 years.
- A new intermediate CA always uses the algorithm of its parent, so the choice you make for the root applies to everything below it. Choose EC or RSA if iPhones, iPads or Macs have to trust it: Apple devices do not support Ed25519.
- There can be at most two levels of intermediate CAs below a root created here. One is enough in most cases.

CertVault does not stop anyone from issuing SSL certificates directly from the root. Only its owner is bound to it after creation, so leave it that way.

## The list

Open **Certificates → CA certificates**.

![CA certificates page with the search field, the import and request buttons, the filters and the actions of a row](images/ca-list.en.png)

1. Search by comment, owner or UUID.
2. Import an existing CA.
3. Create a CA.
4. Filter by status, algorithm, type (root or intermediate) and availability.
5. Actions of a CA: **Details**, **Export**, **Renew**, **Disable** or **Enable**, **Revoke** (intermediate CAs only) and **Delete**.

Click a column header to sort. The **Status** column can show several labels:

| Label | Meaning |
|---|---|
| Root | Self-signed CA |
| External issuer | Imported CA whose issuer is not linked to it on this platform |
| No sub-CA | Can sign SSL certificates, but no further CAs |
| Disabled | Does not issue certificates until it is enabled again |
| Valid, Expiring, Expired, Not yet valid | State of the validity period. **Expiring** means less than 30 days are left |
| Revoked | The current certificate is on the revocation list of the parent CA |

## Create a root CA

1. Choose **Request certificate**.
2. Leave **Issuing CA** empty.
3. Choose **Algorithm** and **Key size**.
4. Fill in the subject. It is visible in every certificate the CA signs and cannot be changed later.
5. Set **Valid for**. The field starts at 30 days, which is too short for a CA; 3650 days is a common choice for a root.
6. Enter a **Comment**. This is the name of the CA in CertVault.
7. Choose **Request**.

![Request CA certificate dialog filled in for a root CA with EC 384 and 3650 days](images/ca-create-root.en.png)

Afterwards install the root certificate on the devices that should trust it, see [Export and install](Export-and-Install).

## Create an intermediate CA

1. Choose **Request certificate**.
2. Choose the parent under **Issuing CA**. The list contains the CAs you are bound to. Those marked **Cannot issue sub-CAs** cannot be chosen.
3. Leave **Allow sub-CAs** off, unless this CA has to sign further CAs.
4. Choose the **Key size**. The algorithm is that of the parent.
5. Fill in the remaining fields as for a root. **Valid for** must end before the parent does, otherwise the request fails with `Sub CA expiry cannot exceed parent CA expiry`.
6. Choose **Request**.

![List of parent CAs; only the root can be chosen, the others cannot issue sub-CAs](images/ca-select-parent.en.png)

![Request CA certificate dialog for an intermediate CA below Example Root CA](images/ca-create-intermediate.en.png)

You own the CAs you create and are bound to them. Nobody else can issue from a new CA until you [bind users](CA-Binding). Superadmins may use it anyway, but have to be bound to see it in the list of issuing CAs.

## Fields

| Field | Rules |
|---|---|
| Issuing CA | Empty for a root. Otherwise an enabled CA that allows sub-CAs |
| Allow sub-CAs | Always on for a root. For an intermediate CA it is off by default. A CA below an intermediate CA cannot allow further sub-CAs |
| Algorithm | RSA, EC or Ed25519. Fixed to that of the parent for an intermediate CA |
| Key size | RSA: 2048, 3072, 4096 or 5120. EC: 384 (P-384) or 521 (P-521). Ed25519: 256 |
| Country | Two capital letters, for example `CN` |
| Province / state, City, Organization, Organizational unit, Common name | Required. Do not use commas: `Example, Inc.` is refused with `badly formatted directory string` |
| Valid for | 1 to 7300 days, counted from now, and never longer than the parent |
| Subject alternative names | Leave empty. They are not written into CA certificates |
| Comment | Required, can be changed later |

The server refuses new EC keys below P-384 for CAs. Smaller ones such as P-256 are only available for SSL certificates. The e-mail address of your account is added to the subject automatically.

## Import an existing CA

You need the certificate and its private key, each in its own file.

1. Choose **Import CA**.
2. Choose the **Certificate file** and the **Private key file**.
3. Enter a **Comment** and choose **Import**.

![Import CA dialog with a certificate and a private key file chosen](images/ca-import.en.png)

| Requirement | Details |
|---|---|
| Format | PEM text, file name ending in `.pem`, `.crt` or `.key` |
| Certificate | Must be marked as a CA (basic constraints `CA:TRUE`). If the file contains several certificates, only the first one is used |
| Private key | Must belong to the certificate and must not be encrypted. PKCS#8 (`BEGIN PRIVATE KEY`), PKCS#1 (`BEGIN RSA PRIVATE KEY`) and SEC1 (`BEGIN EC PRIVATE KEY`) work |
| Algorithm | RSA, EC or Ed25519. The P-384 minimum is for new keys, so an existing P-256 CA can be imported |

Convert other formats first:

```shell
# DER certificate to PEM
openssl x509 -inform DER -in ca.der -out ca.crt

# PFX (PKCS#12) to certificate and key
openssl pkcs12 -in ca.pfx -clcerts -nokeys -out ca.crt
openssl pkcs12 -in ca.pfx -nocerts -nodes -out ca.key

# Remove the password of a key
openssl pkey -in encrypted.key -out ca.key
```

The key is then readable by anyone who has the file. Delete the files after the import.

### CAs issued elsewhere

An imported CA that is not self-signed is labelled **External issuer**. This also applies when its issuer is on this platform, because an import does not link the two. Such a CA can issue certificates, but there are limits:

- It cannot be renewed here. Renewal needs the private key of the issuer; signing with the CA's own key would produce a certificate that nobody can verify.
- It cannot be revoked here. Its issuer has to do that.
- Exported chains end at this CA. Add the certificates above it yourself.

When it is about to expire, ask its issuer for a new certificate and import that. The import creates a second entry. SSL certificates issued before stay with the old entry.

## Details and chain

Click the comment of a CA, or **Details**.

![Overview tab with owner, parent CA, UUID, algorithm, key size and validity of a CA](images/ca-details.en.png)

- **Overview** shows owner, parent, UUID and validity. **Download CRL** gets the current revocation list of this CA.
- **X.509 details** shows the certificate with all extensions and the chain up to the root. CertVault checks every signature in the chain.
- **Certificates** is available to the owner and superadmins. It lists the current certificate, earlier versions from before a renewal and [cross certificates](Cross-Signing).

![X.509 details tab: complete chain from the root to the intermediate CA](images/ca-chain.en.png)

![Certificates tab with the certificate issued by the parent and the .p7c download](images/ca-certificates.en.png)

**Download .p7c** contains the certificate issued by the parent and published cross certificates.

To change the comment, hover over the row and choose the pencil next to it. The comment is not part of the certificate.

## Disable and enable

**Disable** stops a CA from issuing without affecting existing certificates. Use it when a CA should no longer be used, but its certificates should stay valid.

While a CA is disabled:

- nobody can request or renew SSL certificates or create CAs with it, not even the owner
- bound users no longer see it; their bindings are kept
- certificates it issued stay valid and its revocation list is still published

Choose **Enable** to undo it.

## Renew

Renewal signs a new certificate with a new validity for the same name and the same key.

1. Choose **Renew**.
2. Enter the **New validity** in days. It is counted from today, not from the old end date. The dialog shows both dates.
3. Choose **Renew**.

![Renew CA certificate dialog showing the old and the new end date](images/ca-renew.en.png)

An intermediate CA cannot be valid for longer than its parent. If the parent ends too early, renew the parent first.

Certificates issued before the renewal stay valid, because the key does not change: they verify with the old and the new CA certificate. The new certificate does not reach servers and devices by itself:

- After renewing an **intermediate CA**, export the chain again for your servers and replace it before the old CA certificate expires.
- After renewing a **root**, install the new root certificate on all devices before the old one expires.

The old certificate stays valid until its end date and is listed under **Certificates** as **Earlier version**. If the key may have leaked, renewal does not help: create a new CA instead.

## Export

Choose **Export**. The upper part is available to everyone who can see the CA.

![Export CA certificate dialog with certificate formats, the Apple profile and the private key section](images/ca-export.en.png)

| Option | Content |
|---|---|
| Certificate | Only this CA, PEM |
| Full chain | This CA and the CAs above it, without the root. For a root itself the file is empty, use **Certificate** |
| Full chain + root | The same with the root |
| DER | Only this CA, binary |
| Apple devices | A `.mobileconfig` profile that installs the CA and those above it |

### Private key

The owner and superadmins can export the private key. Whoever has it can issue certificates that all your devices trust, and CertVault cannot see or list those. Export it only for a backup or a move to another system, and store it encrypted.

1. Choose **PEM** or **PFX (PKCS#12)**. PFX contains the certificate as well and can have a password. PEM is not encrypted.
2. Enter your account password, or confirm with a passkey.
3. Choose **Export private key** or **Export PFX**.

The export is recorded in the [audit log](Audit-Log).

## Delete

Deleting removes a CA from CertVault, and you cannot bring it back. It does **not** make its certificates invalid: devices keep accepting them until they expire. If they should no longer be trusted, [revoke](Revocation) the CA first, because a deleted CA can no longer be revoked.

After the deletion:

- SSL certificates of this CA remain in the list, but cannot be renewed
- intermediate CAs below it remain and can issue, but cannot be renewed
- exported chains no longer contain the CA
- its certificate can no longer be downloaded at `/pki/ca/{uuid}.crt`, the address written into certificates it issued
- its revocation list is still published, and its SSL certificates can still be revoked

If you only want to stop new certificates, disable the CA instead.

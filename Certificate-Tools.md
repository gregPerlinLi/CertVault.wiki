# Certificate tools

[中文](Certificate-Tools-CN)

The certificate tools show what is inside a certificate, chain, private key or PFX file, and convert between formats. Every signed-in user can use them, also for files that do not come from CertVault.

Open **Certificate tools** in the sidebar.

![Certificate tools with Inspect on the left and Convert on the right](images/tools-page.en.png)

> **Note:** The content is sent to your CertVault server for processing. It is not stored there, but do not use a server you do not trust with a private key.

## Inspect a file

1. Paste PEM text into the field, or select **Choose file**. A chosen file is inspected right away.
2. Select **Inspect** for pasted text.

The type is detected automatically; you do not have to choose it.

| Input | Accepted as |
| --- | --- |
| Certificate | PEM or DER |
| Certificate chain | PEM with several certificates, 20 at most, in any order |
| Private key | PEM or DER in PKCS#8, PKCS#1 (RSA) or SEC1 (EC) format, not encrypted |
| PFX / PKCS#12 | File only, with or without a password |

If a PEM text contains certificates and a private key, only the certificates are shown. Decrypt an encrypted key first:

```bash
openssl pkey -in encrypted.key -out plain.key
```

### Certificate

For a single certificate you see whom it was issued to and by, validity, fingerprints, public key and extensions, such as the alternative names. **Show OIDs** adds the technical identifiers. The chain is not checked for a single certificate; paste at least the issuing CA as well.

### Certificate chain

![Result for a chain, completed with the root from CertVault](images/tools-chain.en.png)

The certificates are put in order by checking their signatures. If the top one is not a root, the missing CAs are looked up: first among the CAs of this platform, then in the trust store of the server.

| Result | Meaning | What to do |
| --- | --- | --- |
| Trusted chain | All signatures are correct and the root is in the server's system trust store | Nothing |
| Complete chain … up to a root CA on this platform | All signatures are correct and the root is a CertVault CA | Clients need this root installed |
| Complete chain … up to a self-signed root | All signatures are correct, but the root is known neither to this platform nor to the server | Make sure you know where the root comes from |
| Incomplete chain | The issuer of the top certificate was not found | Add the missing intermediate CA |
| Broken chain | A certificate names an issuer in the chain, but that issuer did not sign it, or a root's own signature is wrong | Check whether an old or wrong CA certificate was used |

The result covers signatures only. Watch the labels in the hierarchy for validity, because a complete chain can contain an expired certificate. Revocation is not checked.

| Label or line | Meaning |
| --- | --- |
| CertVault CA | The certificate you supplied belongs to a CA on this platform |
| From CertVault, From system trust store | This CA was missing in your input and has been added for the check |
| System trusted | The CA is in the server's trust store |
| Expired, Not yet valid | Outside its validity period |
| Signature invalid | Not signed by the CA shown above it |
| Issuer not provided | The issuer was not found |
| Not in the chain | Listed separately, because it has no connection to the chain |

> **Note:** A complete result does not mean that a server is set up correctly. If the line below the result says that certificates were completed, your file does not contain them. A missing root is fine; a missing intermediate CA has to be added to the server's file.

When a CA is [cross-signed](Cross-Signing), **Available chains** shows one chain per root.

### Private key

![Result for a private key with integrity check and fingerprints](images/tools-key.en.png)

- **Integrity check** compares the values in the key with each other. **Failed** means the file is damaged or was changed; do not use it. **Not needed** means there is nothing to compare with.
- **Key identifier** normally equals the **Subject key identifier** of the certificate that belongs to the key. This is a quick way to find a matching pair.
- The secret values are hidden until you select **Show**. The copy buttons work even while they are hidden.

### PFX file

1. Select **Choose file** and choose the `.pfx` or `.p12` file.
2. If it is protected, enter its password and select **Inspect**.

![Password prompt for a protected PFX file](images/tools-pfx-password.en.png)

The result shows the number of certificates and keys, how the file is protected, and which certificate each key belongs to. A warning appears for outdated protection, as produced by **Compatibility mode**, and for files with no protection.

![Contents of a PFX file with a warning about outdated protection](images/tools-pfx.en.png)

The number of certificates includes CAs that were added for the check. The label **From CertVault** or **From system trust store** marks those that are not in the file.

## Convert

![Form for converting PEM to PFX](images/tools-convert.en.png)

1. Choose the conversion.
2. Choose the certificate file and, if needed, the private key.
3. For PFX, set a password. Without one, the private key in the file is not encrypted.
4. Select **Convert and download**.

| Conversion | Result |
| --- | --- |
| PEM → PFX | `name.pfx` with certificate and key. **Compatibility mode** is explained in [Export and install](Export-and-Install) |
| PEM → DER | `name.der`, and `name.key.der` for the key |
| DER → PEM | `name.pem`, and `name.key` for the key |

Only the first certificate of a file is converted. To put a whole chain into a PFX, use OpenSSL:

```bash
openssl pkcs12 -export -in fullchain.pem -inkey server.key -out server.pfx
```

There is no conversion from PFX to PEM here. Also with OpenSSL:

```bash
openssl pkcs12 -in server.pfx -nokeys -out certificate.pem
openssl pkcs12 -in server.pfx -nocerts -noenc -out server.key
```

The second command writes the key without encryption. For files with old RC2 or 3DES protection, add `-legacy` if OpenSSL 3 reports an unsupported algorithm.

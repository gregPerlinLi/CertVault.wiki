# Concepts

[中文](Concepts-CN)

This page explains the terms used throughout CertVault and what each role may do. It is for everyone; no particular role is needed.

## Certificates and trust

A **certificate** is a signed statement that a public key belongs to a name, such as `www.example.com`. A **certificate authority (CA)** is the party that signs it. Software accepts a certificate when it can follow the signatures up to a CA it already trusts.

| Term | Meaning in CertVault |
| --- | --- |
| Root CA | A CA that signed its own certificate. Devices have to be told to trust it, by installing its certificate |
| Intermediate CA | A CA whose certificate was signed by another CA. Devices that trust the root trust it as well |
| Issuing CA | The CA that signs a given certificate. Usually an intermediate CA, so that the root is used rarely |
| SSL certificate | A certificate for a server, service or client. It cannot sign other certificates |
| Private key | The secret counterpart of the public key in a certificate. Whoever has it can act as the certificate's owner |
| Certificate chain | The certificate followed by the CAs above it. Servers send it so that clients can find the way to the root |
| CRL | Certificate revocation list: a list, signed by a CA, of certificates it no longer vouches for |

```mermaid
flowchart TD
  R["Root CA: Example Root CA"]
  I["Issuing CA (intermediate): Web Issuing CA"]
  C["SSL certificate: www.example.com"]
  D["Device or browser"]
  R -->|"signs"| I
  I -->|"signs"| C
  D -.->|"has the root installed, so it trusts everything below"| R
```

Only the root has to be installed on devices. The server sends its own certificate and the intermediate CA; see [Export and install](Export-and-Install).

Certificates from CertVault are private. Devices outside your organization do not trust them unless they install your root.

## Private keys

CertVault generates the private key when a certificate is issued and stores it encrypted. Exporting a key always requires your account password or a passkey, and every export is recorded in the audit log. Renewing a certificate keeps its key.

## Owner and binding

The person who creates or imports a CA is its **owner**. A **binding** connects a user to a CA and allows that user to request SSL certificates from it. The owner decides who is bound; superadmins can do so for every CA. The owner is bound automatically when the CA is created.

```mermaid
flowchart LR
  O["Owner of the CA (admin)"]
  CA["CA"]
  B["Binding"]
  U["User"]
  S["SSL certificate"]
  O -->|"creates, renews, disables"| CA
  O -->|"creates or removes"| B
  B -->|"belongs to"| CA
  B -->|"names"| U
  U -->|"requests from the CA"| S
  U -->|"owns, exports, renews, revokes"| S
```

Removing a binding does not affect certificates already issued. Their owners can still export, revoke and delete them, but can no longer renew them.

> **Note:** An admin who is bound to a CA can see and manage all SSL certificates issued by that CA, including exporting their private keys. Bind other admins only to CAs where this is intended.

See [CA binding](CA-Binding) for the steps.

## Roles

Every account has one of three roles.

| Action | User | Admin | Superadmin |
| --- | --- | --- | --- |
| See CAs and download their certificates | Bound CAs that are enabled | Own CAs, and bound CAs that are enabled | All |
| Request SSL certificates | From bound CAs | From own and bound CAs | From any enabled CA (1) |
| See SSL certificates, edit the comment, export including the private key, renew, revoke, delete | Own | Own, and all issued by CAs bound to them | All |
| Create a root CA, import a CA | No | Yes | Yes |
| Create an intermediate CA | No | Below own and bound CAs that allow sub-CAs | Below any CA that allows sub-CAs (1) |
| Renew, comment, enable, disable or delete a CA, export its private key | No | Own CAs | All |
| Revoke an intermediate CA | No | Own CAs, and CAs directly below an own CA | All |
| Bind and unbind users | No | For own CAs | For all CAs |
| Cross-sign CAs | No | Own CAs; with approval when the other CA belongs to someone else | All |
| See the list of users | No | Yes, read only | Yes |
| Create, change and delete users, assign roles | No | No | Yes |
| See everyone's sessions, API tokens and applications | No | No | Yes |
| Full audit log, system settings, sign-in providers | No | No | Yes |
| Certificate tools, own profile, own sessions, tokens and activity | Yes | Yes | Yes |

(1) The request dialogs only list CAs you are bound to. To use another CA in the web interface, a superadmin first binds themselves to it.

An API token or authorized application can never do more than the account it belongs to; see [API tokens](API-Tokens).

## Statuses

| Status | Applies to | Meaning |
| --- | --- | --- |
| Valid | CA, SSL | In its validity period, with 30 days or more left |
| Expiring | CA, SSL | Less than 30 days left. The certificate still works |
| Expired | CA, SSL | The end date has passed; clients reject it |
| Not yet valid | CA, SSL | The start date is in the future |
| Revoked | CA, SSL | On the CRL of the issuing CA. Clients that check revocation reject it. Cannot be undone |
| Disabled | CA | Issues and renews no SSL certificates until it is enabled again. Existing certificates keep working |
| Root | CA | Self-signed |
| External issuer | CA | Imported, and signed by a CA outside this platform. It cannot be renewed here |
| No sub-CA | CA | May sign SSL certificates but no further CAs |

Revoking is described in [Revocation](Revocation), connecting two separate roots in [Cross-signing](Cross-Signing).

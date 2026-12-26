# Revocation

[中文](Revocation-CN)

Revoking declares a certificate invalid before it expires. This page explains how to revoke SSL and CA certificates, how the revocation is published, and how servers have to be configured to notice it.

Users can revoke their own SSL certificates. Admins can also revoke SSL certificates of CAs they are bound to, and the intermediate CAs they own. Superadmins can revoke all of them.

## How it works

Each CA publishes a certificate revocation list (CRL): a file signed by the CA with the serial numbers it no longer vouches for. CertVault signs a new list right after each revocation. It has no effect on programs that do not read the list, see "Who checks the list" below.

```mermaid
flowchart LR
    U["You revoke a certificate"] --> V["CertVault records the serial number and reason"]
    V --> C["The issuing CA signs a new CRL"]
    C --> P["/pki/crl/{uuid}.crl and .pem"]
    T["Hourly check: less than half of the validity left"] --> C
    P --> A["Client follows the address in the certificate"]
    P --> F["Server reads a downloaded CRL file"]
    A --> X["Certificate is rejected"]
    F --> X
```

## Before you revoke

Revocation cannot be undone. There is no temporary hold. If you revoke by mistake, you have to issue a new certificate.

Install the replacement before you revoke a certificate that is still in use, unless its key has leaked.

## Revoke an SSL certificate

1. Open **Certificates → SSL certificates**.
2. Choose **Revoke** in the row of the certificate. Expired and already revoked certificates do not have this button.
3. Choose the **Reason**.
4. If the certificate was renewed, decide about **Also revoke earlier versions**, see below.
5. For **Key compromise**, enter the name of the certificate to confirm. You can also enter the **Compromise time**.
6. Choose **Revoke**.

![Revoke SSL certificate dialog with the reason Superseded chosen](images/revoke-ssl.en.png)

![With Key compromise, the dialog asks for the compromise time and the name](images/revoke-ssl-compromise.en.png)

The certificate stays in the list with the status **Revoked**. Point at the status to see reason and date.

![SSL certificate list in which old.example.com is revoked](images/revoke-list.en.png)

You can also revoke in two other places:

- When **deleting** a certificate that is still valid, **Also revoke** is ticked. The reason is cessation of operation. Deleting without it leaves the certificate valid.
- When **renewing**, you can tick **Renew and revoke the old certificate**. Only the old version is revoked, with the reason superseded. Services that still use it fail as soon as clients see the new list.

### Reasons

| Reason | When to use it | SSL | CA |
|---|---|---|---|
| Unspecified | When no other reason applies | Yes | Yes |
| Key compromise | The private key is or may be known to others | Yes | Yes |
| CA compromise | The key of a CA is or may be known to others | No | Yes |
| Affiliation changed | The name or organization in the certificate is no longer right | Yes | Yes |
| Superseded | A replacement is in use | Yes | Yes |
| Cessation of operation | The service or domain no longer exists | Yes | Yes |
| Privilege withdrawn | You withdraw the authorization | Admins only | Yes |

### Current version or all versions

A renewal creates a new certificate with the same private key. The earlier version stays valid until its own end date.

- By default, only the current version is revoked.
- **Also revoke earlier versions** revokes all of them. Decide now: the button is gone once the current version is revoked.
- For **Key compromise** all versions are always revoked, because they share the key.

> **Note:** After a key compromise, do not use **Renew**. It keeps the leaked key and shows the certificate as valid again. Request a new certificate, which gets a new key.

## Revoke an intermediate CA

All certificates below the CA fail on clients that check the whole chain, so prepare a replacement first.

1. Open **Certificates → CA certificates**.
2. Choose **Revoke** in the row of the CA.
3. Choose the **Reason**.
4. Enter the comment of the CA under **Confirm name**.
5. Choose **Revoke**.

![Revoke intermediate CA dialog with the name entered to confirm](images/revoke-ca.en.png)

What happens:

- All versions of the CA, including its [cross certificates](Cross-Signing), are put on the CRL of the CA that signed them.
- The CA is disabled.
- The SSL certificates it issued are not revoked one by one and still show as **Valid** in the list. Clients reject them because the CA above them is revoked.

CertVault does not prevent you from enabling or renewing a revoked CA afterwards. Do neither: certificates issued from an enabled revoked CA are rejected by clients that check, and a renewed version is not on the CRL although it uses the same key. Create a new CA.

If an admin created a CA below yours, you may revoke it as the owner of the parent. It is not in your list, so use the [REST API](REST-API) or ask a superadmin.

### What cannot be revoked

- **Root CAs.** A root would have to sign its own revocation. Remove it from the trust stores of your devices instead. Its cross certificates can be revoked one by one, see [Cross-signing](Cross-Signing).
- **Imported CAs with an external issuer.** Only the issuer can put them on its list.

## Where the list is published

| Address | Format | Use |
|---|---|---|
| `/pki/crl/{uuid}.crl` | DER | The address written into certificates |
| `/pki/crl/{uuid}.pem` | PEM | nginx, Envoy, curl, OpenSSL |

`{uuid}` is the UUID of the CA that signed the certificate, not of the certificate. You find it in the details of the CA, where **Download CRL** gets the same file. No sign-in is needed.

- The list is valid for 7 days by default. An hourly job signs a new one when less than half of that is left, even if nothing was revoked.
- Responses may be cached for up to one hour. Clients may keep a list until it expires, so a revocation can take that long to be noticed.
- Entries of expired certificates are removed after they have been listed for one more validity period.
- Disabled and deleted CAs keep publishing their list.

Look at a list:

```shell
curl -o crl.pem https://certvault.example.com/pki/crl/<ca-uuid>.pem
openssl crl -in crl.pem -noout -text
```

## Address in the certificates

Clients find the list through the **CRL distribution point**, an address inside the certificate. CertVault writes it into SSL certificates, intermediate CAs and cross certificates if an address is configured. Roots do not have one.

A superadmin sets it under **Administration → System settings**, section **Issuing certificates**:

![Settings for the CA certificate address, revocation list address and revocation list validity](images/revoke-settings.en.png)

| Setting | Environment variable | Meaning |
|---|---|---|
| Revocation list address | `PKI_CRL_BASE_URL` | Base address such as `http://pki.example.com`. CertVault adds `/pki/crl/{uuid}.crl`. Empty: certificates contain no address, but the lists are still published |
| Revocation list validity | `PKI_CRL_VALIDITY` | 2 hours to 365 days, default 7 days |

Choose the address carefully:

- It stays in every certificate until that expires. Use a host name you can keep, and do not rename it.
- Use plain `http` and do not redirect it to `https`. Clients fetch the list while they are still checking a certificate, and the list is signed anyway. See [Reverse proxy](Reverse-Proxy).
- It must be reachable from the clients. Some refuse the connection if they cannot get the list.

A change only affects certificates issued from then on. Existing ones get the address when they are renewed. You can check a certificate with:

```shell
openssl x509 -in server.pem -noout -ext crlDistributionPoints
```

## Who checks the list

Do not rely on browsers to notice a revocation. According to the vendor documentation, collected in December 2026:

| Program | Behaviour with a private CA |
|---|---|
| Chrome | Does not check online by default. The enterprise policy `RequireOnlineRevocationChecksForLocalAnchors` turns it on; then a certificate whose status cannot be fetched is rejected |
| Firefox | Does not download CRLs. Its built-in revocation data only covers publicly logged certificates |
| Windows (CryptoAPI) | Can fetch the list from the address in the certificate. Whether it does depends on the program |
| OpenSSL, nginx, Envoy, curl | Check only if you give them a CRL file |
| Java | Off by default, can be turned on |
| Go | The standard library does not check revocation |

So when you revoke a server certificate, also remove it from the server. CRLs are most useful where you control the checking side, such as servers that verify client certificates.

## Check with OpenSSL

You need the list of **every** CA in the chain: that of the issuing CA for the SSL certificate, and that of the root for the intermediate CA.

```shell
curl -f -o issuing.crl.pem https://certvault.example.com/pki/crl/<issuing-ca-uuid>.pem
curl -f -o root.crl.pem https://certvault.example.com/pki/crl/<root-ca-uuid>.pem
cat issuing.crl.pem root.crl.pem > crl.pem

openssl verify -crl_check_all -CAfile root.pem -untrusted issuing.pem -CRLfile crl.pem server.pem
```

| Output | Meaning |
|---|---|
| `server.pem: OK` | Not revoked |
| `error 23 at 0 depth lookup: certificate revoked` | The certificate is revoked. With `1 depth` it is the CA above it |
| `error 3 ...: unable to get certificate CRL` | The list of one CA is missing |
| `error 12 ...: CRL has expired` | Download the list again |

`-crl_check` instead of `-crl_check_all` only checks the SSL certificate itself, and misses a revoked CA.

## Check client certificates in nginx

`ssl_crl` makes nginx reject revoked **client** certificates (mutual TLS). It does not concern the server's own certificate.

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;
    ssl_certificate     /etc/nginx/tls/server-chain.pem;
    ssl_certificate_key /etc/nginx/tls/server.key;

    ssl_client_certificate /etc/nginx/tls/ca-chain.pem;  # issuing CA and root
    ssl_verify_client on;
    ssl_crl /etc/nginx/tls/crl.pem;                      # CRLs of the issuing CA and the root
}
```

A revoked client gets `400 The SSL certificate error`. If the CRL of one CA is missing from the file, or a list has expired, **all** clients are rejected.

nginx reads the file only when it starts or reloads, so refresh it regularly, for example every hour with cron:

```shell
#!/bin/sh
set -e
base=https://certvault.example.com/pki/crl
tmp=$(mktemp)
for ca in <issuing-ca-uuid> <root-ca-uuid>; do
  curl -fsS "$base/$ca.pem" >> "$tmp"
done
install -m 644 "$tmp" /etc/nginx/tls/crl.pem
rm "$tmp"
nginx -t && nginx -s reload
```

If a download fails, the script stops and the previous file remains in use.

## Monitoring

The health check `/actuator/health/crl` on the management port reports `DOWN` if a list expires within 24 hours. See [Monitoring](Monitoring).

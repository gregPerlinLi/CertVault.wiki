# REST API

[中文](REST-API-CN)

Everything the web UI does goes through the REST API, so scripts can do it too. This page explains the conventions and shows the common certificate tasks with `curl`. Every user can use the API, with the rights of their role.

## Base URL and authentication

All paths start with `/api/v1` on the address of your server, for example `https://certvault.example.com/api/v1`. The next part shows who may call them:

| Path | For |
|---|---|
| `/api/v1/user/…` | Every user |
| `/api/v1/admin/…` | Administrators and superadmins |
| `/api/v1/superadmin/…` | Superadmins |

Create an [API token](API-Tokens) and send it as a bearer token. The examples expect it in environment variables, and use `jq` to read the answers:

```bash
export CERTVAULT_URL=https://certvault.example.com
export CERTVAULT_TOKEN=cvt_...
```

If the server uses a certificate from your own CA, add `--cacert root-ca.pem` to the `curl` commands.

## Response format

Every answer of the API is a JSON object with the same four fields:

```json
{
  "code": 200,
  "data": { },
  "msg": "Success",
  "timestamp": "2026-12-26T16:42:38.188+08:00"
}
```

**Check `code`, not only the HTTP status.** Only authentication and token errors use a matching HTTP status (401, 403). Most other errors arrive with HTTP status 200 and the real result in `code`, so `curl --fail` does not notice them. Do not rely on the response header `Status-Code` either: it can differ from `code`.

| `code` | Meaning |
|---|---|
| 200 | Success |
| 204 | Success, but nothing found; in lists `data.list` is `null` |
| 401 | No token, or it is invalid, expired or revoked |
| 403 | Not allowed: scope or permission missing, not your certificate or CA, or wrong account password |
| 404 | The certificate, CA or path does not exist |
| 405 | The path does not support this method |
| 422 | A value is missing or not valid |
| 444 | The action failed |
| 500 | Error in the server; see its log |
| 501 | The certificate could not be generated, for example because it would outlive its CA |

`msg` explains errors in English. Certificates and private keys in `data` are PEM text encoded in Base64 once more; decode them with `base64 -d`.

## Lists and pagination

Lists take these query parameters:

| Parameter | Default | Meaning |
|---|---|---|
| `page` | 1 | Page, starting at 1 |
| `limit` | 10 | Entries per page |
| `keyword` | | Search, for example in the UUID and comment |
| `orderBy` | | Field to sort by; for SSL certificates `uuid`, `comment`, `owner`, `notAfter`, `createdAt` |
| `isAsc` | `true` | Ascending order |

Certificates and CAs can also be filtered with `status` (`pending`, `active`, `expiring`, `expired`) and `algorithm` (`RSA`, `EC`, `Ed25519`). The answer contains the number of all matches in `data.total` and the page in `data.list`.

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl?page=1&limit=20&orderBy=notAfter" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" | jq '.data'
```

## API documentation

- **In your server:** click **API docs** at the bottom of the sidebar, or open `/swagger-ui/index.html`. It lists every endpoint of the installed version. Click **Authorize** and enter a token to try requests; they run against your real data. The OpenAPI document is at `/api/docs`. Administrators can turn it off with `SPRING_API_DOCS_ENABLED=false`.
- **On the web:** [CertVault API documentation](https://gregperlinli.github.io/certvault-api-doc/), for the version shown at its top.

![Swagger UI of a CertVault server](images/api-swagger.en.png)

## List the CAs you can issue from

Permission: `ca:read`

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ca?status=active" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" |
  jq -r '.data.list[] | [.uuid, .comment, .algorithm, .notAfter] | @tsv'
```

```text
4c32eeeb-fed0-453d-a489-bc3e44cd308c  Web Issuing CA  EC  2031-12-25T16:37:10.098+08:00
719714b0-6e1c-4184-a2b5-d85c52789963  Device CA       EC  2031-12-25T16:37:10.125+08:00
```

If the list is empty, an administrator has to bind a CA to your account; see [CA binding](CA-Binding).

## Issue a certificate

Permission: `ssl:issue`

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  -H "Content-Type: application/json" \
  -o issued.json -d '{
    "caUuid": "4c32eeeb-fed0-453d-a489-bc3e44cd308c",
    "commonName": "shop.example.com",
    "subjectAltNames": [
      { "type": "DNS_NAME", "value": "shop.example.com" },
      { "type": "DNS_NAME", "value": "www.shop.example.com" },
      { "type": "IP_ADDRESS", "value": "10.0.0.20" }
    ],
    "keySize": 256,
    "country": "CN",
    "province": "Guangdong",
    "city": "Guangzhou",
    "organization": "Example Inc.",
    "organizationalUnit": "IT",
    "expiry": 90,
    "comment": "shop.example.com"
  }'
```

The answer, shortened:

```json
{
  "code": 200,
  "data": {
    "uuid": "5e34e425-f389-44dd-b606-5c71fd96f503",
    "algorithm": "EC",
    "keySize": 256,
    "caUuid": "4c32eeeb-fed0-453d-a489-bc3e44cd308c",
    "cert": "LS0tLS1CRUdJTiBDRVJU...",
    "privkey": "LS0tLS1CRUdJTiBQUklW...",
    "notBefore": "2026-12-26T16:42:38.215+08:00",
    "notAfter": "2027-03-26T16:42:38.215+08:00",
    "comment": "shop.example.com"
  },
  "msg": "Success"
}
```

- The subject alternative names (SANs) are the names clients check. The common name is not added to them automatically, so list it too. The types are `DNS_NAME`, `IP_ADDRESS`, `URI` and `EMAIL`.
- `expiry` is the validity in days and must not go beyond the CA.
- The key algorithm follows the CA; a value sent as `algorithm` has no effect. `keySize` must be given: 2048, 3072 or 4096 for an RSA CA; 256, 384 or 521 for an EC CA.
- All subject fields in the example must be sent, with `country` as two letters.

The answer contains the private key. Save it and remove the JSON file:

```bash
(umask 077; jq -r .data.privkey issued.json | base64 -d > key.pem)
CERT=$(jq -r .data.uuid issued.json)
rm issued.json
```

## Download the certificate and its chain

Permission: `ssl:read`

```bash
# Only the certificate
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/cer" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" | jq -r .data | base64 -d > cert.pem

# With the intermediate CAs, without the root: what web servers need
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/cer?isChain=true&needRootCa=false" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" | jq -r .data | base64 -d > fullchain.pem

openssl x509 -in cert.pem -noout -dates -ext subjectAltName
```

```text
notBefore=Dec 26 08:42:38 2026 GMT
notAfter=Mar 26 08:42:38 2027 GMT
X509v3 Subject Alternative Name:
    DNS:shop.example.com, DNS:www.shop.example.com, IP Address:10.0.0.20
```

Leave out `needRootCa=false` to include the root. If a CA in the chain is cross-signed, there can be several chains: `/cert/ssl/$CERT/chains` lists them, and `anchor=<UUID>` selects one. See [Cross-signing](Cross-Signing).

## Export the private key

Permission: `ssl:privkey`, plus the password of the token's owner

```bash
read -rsp "CertVault password: " PW; echo
(umask 077; jq -n --arg password "$PW" '{$password}' |
  curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/privkey" \
    -H "Authorization: Bearer $CERTVAULT_TOKEN" \
    -H "Content-Type: application/json" -d @- |
  jq -r .data | base64 -d > key.pem)
```

With a wrong password the answer is `{"code":403,"data":null,"msg":"Password validation failed."}`. Every export is in the [audit log](Audit-Log).

## Renew a certificate

Permission: `ssl:renew`

```bash
curl -sS -X PUT "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "expiry": 120, "revokeOld": false }' | jq '{code, msg, notAfter: .data.notAfter}'
```

```json
{
  "code": 200,
  "msg": "Success",
  "notAfter": "2027-04-25T16:42:38.474+08:00"
}
```

The new validity counts from now. The UUID, names and private key stay the same, so only the certificate has to be replaced on the server. The previous version remains valid until it expires; `"revokeOld": true` revokes it, which breaks servers that still use it.

## Revoke a certificate

Permission: `ssl:revoke`

Revoking puts the certificate on the revocation list (CRL) of its CA and cannot be undone. Replace it on your servers first.

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/revoke" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  -H "Content-Type: application/json" -d '{ "reason": 4 }'
```

```json
{"code":200,"data":["ab6a3467245d14ac6f3bcba46e8c5afd"],"msg":"Revoked"}
```

`data` contains the revoked serial numbers. The reasons:

| `reason` | Meaning |
|---|---|
| 0 | Not specified |
| 1 | Private key compromised; also revokes all earlier versions, which share the key |
| 3 | Affiliation changed |
| 4 | Superseded |
| 5 | No longer in operation |
| 9 | Privilege withdrawn (administrators only) |

More about the effects: [Revocation](Revocation).

## Renew in a CI job

This script renews a certificate when fewer than a given number of days remain, and writes the new chain to `fullchain.pem`. It needs a token with only `ssl:read` and `ssl:renew`, and `bash`, `curl`, `jq`, `openssl` and GNU `date`.

```bash
#!/usr/bin/env bash
# Usage: renew.sh <certificate UUID> <minimum days left> <new validity in days>
set -euo pipefail
: "${CERTVAULT_URL:?}" "${CERTVAULT_TOKEN:?}"
uuid=$1 min_days=$2 validity=$3

api() { # method path [JSON body]; prints .data, fails unless .code is 200
  local res
  res=$(curl -sS -X "$1" "$CERTVAULT_URL/api/v1$2" \
    -H "Authorization: Bearer $CERTVAULT_TOKEN" \
    -H "Content-Type: application/json" ${3:+-d "$3"})
  if [ "$(jq -r .code <<<"$res")" != 200 ]; then
    echo "CertVault: $(jq -r .msg <<<"$res")" >&2
    return 1
  fi
  jq -r .data <<<"$res"
}

not_after=$(api GET "/user/cert/ssl?keyword=$uuid" | jq -r '.list[0].notAfter')
days=$(( ($(date -d "$not_after" +%s) - $(date +%s)) / 86400 ))
echo "$uuid: $days days left"
[ "$days" -ge "$min_days" ] && exit 0

api PUT "/user/cert/ssl/$uuid" "{\"expiry\": $validity}" >/dev/null
api GET "/user/cert/ssl/$uuid/cer?isChain=true&needRootCa=false" | base64 -d > fullchain.pem
echo "Renewed, new chain in fullchain.pem"
openssl x509 -in fullchain.pem -noout -enddate
```

Run it daily as a scheduled job, with `CERTVAULT_URL` and `CERTVAULT_TOKEN` as protected variables:

```bash
./renew.sh 76c6b467-09bc-41d5-b085-0714acf82175 30 90
```

The first run renews, the next one has nothing to do:

```text
76c6b467-09bc-41d5-b085-0714acf82175: 11 days left
Renewed, new chain in fullchain.pem
notAfter=Mar 26 08:45:52 2027 GMT
```

```text
76c6b467-09bc-41d5-b085-0714acf82175: 90 days left
```

When `fullchain.pem` exists after the run, copy it to your server and reload the service. The private key there stays in use. On errors the script prints the message of the server and ends with exit code 1, so the job fails visibly.

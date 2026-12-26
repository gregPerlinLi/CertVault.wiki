# REST API

[English](REST-API)

网页上的所有操作都通过 REST API 完成，脚本也可以直接调用。本页说明接口约定，并用 `curl` 演示常见的证书操作。每个用户都能使用 API，权限与自己的角色一致。

## 地址与认证

所有路径都以服务器地址加 `/api/v1` 开头，例如 `https://certvault.example.com/api/v1`。下一段路径表示谁可以调用：

| 路径 | 适用对象 |
|---|---|
| `/api/v1/user/…` | 所有用户 |
| `/api/v1/admin/…` | 管理员和超级管理员 |
| `/api/v1/superadmin/…` | 超级管理员 |

先创建一个 [API 令牌](API-Tokens-CN)，请求时放在 Bearer 请求头中。下面的示例从环境变量读取令牌，并用 `jq` 解析结果：

```bash
export CERTVAULT_URL=https://certvault.example.com
export CERTVAULT_TOKEN=cvt_...
```

如果服务器使用的是自己的 CA 签发的证书，给 `curl` 加上 `--cacert root-ca.pem`。

## 响应格式

API 的响应都是 JSON 对象，包含相同的四个字段：

```json
{
  "code": 200,
  "data": { },
  "msg": "Success",
  "timestamp": "2026-12-26T16:42:38.188+08:00"
}
```

**请检查 `code`，不要只看 HTTP 状态码。** 只有认证和令牌权限错误会返回对应的 HTTP 状态码（401、403）。其他错误大多返回 HTTP 200，真正的结果在 `code` 中，所以 `curl --fail` 发现不了它们。也不要依赖 `Status-Code` 响应头，它可能与 `code` 不一致。

| `code` | 含义 |
|---|---|
| 200 | 成功 |
| 204 | 成功，但没有数据；列表接口的 `data.list` 为 `null` |
| 401 | 没有提供令牌，或令牌无效、已过期、已吊销 |
| 403 | 不允许：缺少权限、证书或 CA 不属于你，或账户密码错误 |
| 404 | 证书、CA 或路径不存在 |
| 405 | 该路径不支持此请求方法 |
| 422 | 缺少参数或参数不合法 |
| 444 | 操作失败 |
| 500 | 服务器内部错误，请查看服务器日志 |
| 501 | 无法生成证书，例如有效期超过了 CA |

`msg` 是英文的错误说明。`data` 中的证书和私钥是再经过一次 Base64 编码的 PEM 文本，用 `base64 -d` 解码。

## 列表与分页

列表接口支持以下查询参数：

| 参数 | 默认值 | 含义 |
|---|---|---|
| `page` | 1 | 页码，从 1 开始 |
| `limit` | 10 | 每页条数 |
| `keyword` | | 搜索关键字，例如 UUID 或备注 |
| `orderBy` | | 排序字段；SSL 证书支持 `uuid`、`comment`、`owner`、`notAfter`、`createdAt` |
| `isAsc` | `true` | 是否升序 |

证书和 CA 还可以用 `status`（`pending`、`active`、`expiring`、`expired`）和 `algorithm`（`RSA`、`EC`、`Ed25519`）筛选。响应中的 `data.total` 是匹配总数，`data.list` 是当前页。

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl?page=1&limit=20&orderBy=notAfter" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" | jq '.data'
```

## API 文档

- **服务器自带：**点击侧边栏底部的 **API 文档**，或打开 `/swagger-ui/index.html`。其中列出当前版本的全部接口。点击 **Authorize** 填入令牌后可以直接试用，请求会作用于真实数据。OpenAPI 文档位于 `/api/docs`。管理员可以用 `SPRING_API_DOCS_ENABLED=false` 关闭它。
- **在线版本：**[CertVault API 文档](https://gregperlinli.github.io/certvault-api-doc/)（英文），对应的版本号见页面顶部。

![CertVault 服务器自带的 Swagger UI](images/api-swagger.zh.png)

## 列出可用的 CA

所需权限：`ca:read`

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ca?status=active" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" |
  jq -r '.data.list[] | [.uuid, .comment, .algorithm, .notAfter] | @tsv'
```

```text
4c32eeeb-fed0-453d-a489-bc3e44cd308c  Web Issuing CA  EC  2031-12-25T16:37:10.098+08:00
719714b0-6e1c-4184-a2b5-d85c52789963  Device CA       EC  2031-12-25T16:37:10.125+08:00
```

如果列表为空，需要管理员先为你绑定 CA，见 [CA 绑定](CA-Binding-CN)。

## 签发证书

所需权限：`ssl:issue`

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

响应（有删减）：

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

- 主题备用名称（SAN）是客户端实际核对的名称。通用名称不会自动加入 SAN，需要一并列出。类型有 `DNS_NAME`、`IP_ADDRESS`、`URI` 和 `EMAIL`。
- `expiry` 是有效天数，不能超过 CA 的有效期。
- 密钥算法与 CA 相同，传入的 `algorithm` 不起作用。`keySize` 必须填写：RSA CA 用 2048、3072 或 4096，EC CA 用 256、384 或 521。
- 示例中的主题字段都必须提供，其中 `country` 是两位字母代码。

响应中包含私钥。把它保存下来，再删除 JSON 文件：

```bash
(umask 077; jq -r .data.privkey issued.json | base64 -d > key.pem)
CERT=$(jq -r .data.uuid issued.json)
rm issued.json
```

## 下载证书和证书链

所需权限：`ssl:read`

```bash
# 只下载证书
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/cer" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" | jq -r .data | base64 -d > cert.pem

# 包含中间 CA，不含根 CA：Web 服务器需要的就是这种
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

去掉 `needRootCa=false` 就会包含根 CA。如果链中有 CA 做过交叉签发，可能存在多条证书链：`/cert/ssl/$CERT/chains` 会列出它们，用 `anchor=<UUID>` 选择其中一条。见[交叉签发](Cross-Signing-CN)。

## 导出私钥

所需权限：`ssl:privkey`，并且要提供令牌所有者的账户密码

```bash
read -rsp "CertVault 密码：" PW; echo
(umask 077; jq -n --arg password "$PW" '{$password}' |
  curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/privkey" \
    -H "Authorization: Bearer $CERTVAULT_TOKEN" \
    -H "Content-Type: application/json" -d @- |
  jq -r .data | base64 -d > key.pem)
```

密码错误时返回 `{"code":403,"data":null,"msg":"Password validation failed."}`。每次导出都会记入[审计日志](Audit-Log-CN)。

## 续期证书

所需权限：`ssl:renew`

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

新的有效期从现在起计算。UUID、名称和私钥都不变，服务器上只需替换证书。旧版本在到期前仍然有效；设置 `"revokeOld": true` 会吊销旧版本，仍在使用它的服务器会出现证书错误。

## 吊销证书

所需权限：`ssl:revoke`

吊销会把证书列入所属 CA 的吊销列表（CRL），无法撤回。请先在服务器上换好新证书。

```bash
curl -sS "$CERTVAULT_URL/api/v1/user/cert/ssl/$CERT/revoke" \
  -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  -H "Content-Type: application/json" -d '{ "reason": 4 }'
```

```json
{"code":200,"data":["ab6a3467245d14ac6f3bcba46e8c5afd"],"msg":"Revoked"}
```

`data` 是被吊销的序列号。吊销原因：

| `reason` | 含义 |
|---|---|
| 0 | 未指定 |
| 1 | 私钥泄露；使用同一私钥的所有旧版本也会一并吊销 |
| 3 | 所属关系变更 |
| 4 | 已被取代 |
| 5 | 停止使用 |
| 9 | 权限被撤回（仅限管理员） |

吊销的影响见[证书吊销](Revocation-CN)。

## 在 CI 中自动续期

下面的脚本在证书剩余天数低于指定值时续期，并把新的证书链写入 `fullchain.pem`。令牌只需要 `ssl:read` 和 `ssl:renew`，运行环境需要 `bash`、`curl`、`jq`、`openssl` 和 GNU `date`。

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

把它设为每天运行的定时任务，`CERTVAULT_URL` 和 `CERTVAULT_TOKEN` 设为受保护的变量：

```bash
./renew.sh 76c6b467-09bc-41d5-b085-0714acf82175 30 90
```

第一次运行时完成续期，再次运行时无需处理：

```text
76c6b467-09bc-41d5-b085-0714acf82175: 11 days left
Renewed, new chain in fullchain.pem
notAfter=Mar 26 08:45:52 2027 GMT
```

```text
76c6b467-09bc-41d5-b085-0714acf82175: 90 days left
```

运行后如果生成了 `fullchain.pem`，把它复制到服务器并重新加载服务，服务器上的私钥继续使用。出错时，脚本会输出服务器返回的说明并以退出码 1 结束，任务会显示为失败。

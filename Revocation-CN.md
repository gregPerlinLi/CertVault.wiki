# 证书吊销

[English](Revocation)

吊销是在证书到期前宣布它无效。本页说明如何吊销 SSL 证书和 CA 证书，吊销信息如何发布，以及服务器要怎样配置才会检查。

用户可以吊销自己的 SSL 证书。管理员还可以吊销绑定给自己的 CA 所签发的 SSL 证书，以及自己拥有的中间 CA。超级管理员可以吊销以上所有证书。

## 工作方式

每个 CA 都会发布一份证书吊销列表（CRL），列出它不再认可的证书序列号，并由 CA 签名。每次吊销后，CertVault 会立即签发新的列表。不读取这份列表的程序不受影响，见下文“哪些程序会检查”。

```mermaid
flowchart LR
    U["吊销证书"] --> V["CertVault 记录序列号和原因"]
    V --> C["签发 CA 签发新的 CRL"]
    C --> P["/pki/crl/{uuid}.crl 和 .pem"]
    T["每小时检查：有效期剩余不到一半"] --> C
    P --> A["客户端按证书里的地址获取"]
    P --> F["服务器读取下载好的 CRL 文件"]
    A --> X["拒绝该证书"]
    F --> X
```

## 吊销之前

吊销无法撤销，也没有临时冻结。误操作后只能重新签发证书。

证书仍在使用时，先换上新证书再吊销。私钥已经泄露的情况除外。

## 吊销 SSL 证书

1. 打开 **证书 → SSL 证书**。
2. 点击证书所在行的**吊销**。已过期和已吊销的证书没有这个按钮。
3. 选择**吊销原因**。
4. 如果证书续期过，决定是否勾选**同时吊销历史版本**，见下文。
5. 选择**私钥泄露**时，需要输入证书名称确认，还可以填写**泄露时间**。
6. 点击**吊销**。

![“吊销 SSL 证书”窗口，原因选择“已被取代”](images/revoke-ssl.zh.png)

![选择“私钥泄露”后，需要填写泄露时间和确认名称](images/revoke-ssl-compromise.zh.png)

证书会留在列表中，状态为**已吊销**。把鼠标移到状态上可以看到原因和日期。

![SSL 证书列表，old.example.com 已吊销](images/revoke-list.zh.png)

另外两个地方也可以吊销：

- **删除**未过期的证书时，**同时吊销**默认勾选，原因为“停止运营”。不勾选的话，证书删除后仍然有效。
- **续期**时可以勾选**续期并吊销旧证书**。只吊销旧版本，原因为“已被取代”。客户端取得新列表后，仍在使用旧证书的服务就会失效。

### 吊销原因

| 原因 | 适用情况 | SSL | CA |
|---|---|---|---|
| 未指定 | 其他原因都不适用 | 可选 | 可选 |
| 私钥泄露 | 私钥已经或可能被他人取得 | 可选 | 可选 |
| CA 私钥泄露 | CA 的私钥已经或可能被他人取得 | 不可选 | 可选 |
| 隶属关系变更 | 证书里的名称或组织信息不再正确 | 可选 | 可选 |
| 已被取代 | 已换用新证书 | 可选 | 可选 |
| 停止运营 | 服务或域名已停用 | 可选 | 可选 |
| 撤销授权 | 你收回了授权 | 仅管理员 | 可选 |

### 当前版本与所有版本

续期会用同一私钥生成一张新证书，旧版本在自己的到期日之前仍然有效。

- 默认只吊销当前版本。
- 勾选**同时吊销历史版本**会吊销所有版本。请在这时决定，因为当前版本吊销后就没有吊销按钮了。
- 选择**私钥泄露**时一定会吊销所有版本，因为它们共用私钥。

> **注意：** 私钥泄露后不要使用**续期**。续期会沿用已泄露的私钥，并让证书重新显示为有效。请申请新证书，新证书会使用新的私钥。

## 吊销中间 CA

吊销后，在检查整条链的客户端上，这个 CA 下的所有证书都会失效，请先准备好替代的证书。

1. 打开 **证书 → CA 证书**。
2. 点击 CA 所在行的**吊销**。
3. 选择**吊销原因**。
4. 在**确认名称**中输入 CA 的备注。
5. 点击**吊销**。

![“吊销中间 CA”窗口，已输入名称确认](images/revoke-ca.zh.png)

结果：

- CA 的所有版本，包括它的[交叉证书](Cross-Signing-CN)，都会列入签发者的 CRL。
- CA 被停用。
- 它签发的 SSL 证书不会逐一吊销，在列表中仍显示**有效**。客户端拒绝它们，是因为上级 CA 已被吊销。

CertVault 不会阻止你重新启用或续期已吊销的 CA，但两者都不要做：重新启用后签发的证书会被检查吊销状态的客户端拒绝；续期得到的新版本使用同一私钥，却不在 CRL 上。请创建新的 CA。

如果其他管理员在你的 CA 下创建了 CA，你作为上级的所有者有权吊销它。它不在你的列表中，需要使用 [REST API](REST-API-CN)，或请超级管理员操作。

### 不能吊销的 CA

- **根 CA。** 吊销它需要它自己签名，没有意义。请从设备的信任列表中移除它。它的交叉证书可以逐张吊销，见[交叉签发](Cross-Signing-CN)。
- **外部签发的导入 CA。** 只有原签发者能把它列入吊销列表。

## 列表的发布地址

| 地址 | 格式 | 用途 |
|---|---|---|
| `/pki/crl/{uuid}.crl` | DER | 写入证书的地址 |
| `/pki/crl/{uuid}.pem` | PEM | nginx、Envoy、curl、OpenSSL |

`{uuid}` 是签发证书的 CA 的 UUID，不是证书的 UUID。你可以在 CA 的详情里找到它，那里的**下载 CRL** 得到的是同一份文件。下载不需要登录。

- 列表默认有效 7 天。每小时会检查一次，剩余不到一半时重新签发，即使没有新的吊销。
- 响应最多可以缓存一小时。客户端可能把列表用到过期为止，所以最长要过这么久才会发现吊销。
- 证书过期后，它的条目会再保留一个列表有效期，然后移除。
- 停用和删除的 CA 仍会发布列表。

查看列表内容：

```shell
curl -o crl.pem https://certvault.example.com/pki/crl/<ca-uuid>.pem
openssl crl -in crl.pem -noout -text
```

## 写入证书的地址

客户端通过证书里的 **CRL 分发点**找到列表。配置了地址后，CertVault 会把它写入 SSL 证书、中间 CA 证书和交叉证书。根证书没有这一项。

由超级管理员在 **管理 → 系统设置** 的**证书签发**部分设置：

![系统设置中的 CA 证书下载地址、吊销列表地址和吊销列表有效期](images/revoke-settings.zh.png)

| 设置 | 环境变量 | 说明 |
|---|---|---|
| 吊销列表地址 | `PKI_CRL_BASE_URL` | 地址的前半部分，例如 `http://pki.example.com`，CertVault 会加上 `/pki/crl/{uuid}.crl`。留空时不写入证书，但列表仍会发布 |
| 吊销列表有效期 | `PKI_CRL_VALIDITY` | 2 小时到 365 天，默认 7 天 |

选择地址时注意：

- 地址会留在每张证书里，直到证书过期。使用能长期保留的域名，以后不要改名。
- 使用 `http`，不要重定向到 `https`。客户端是在检查证书的过程中获取列表的，而列表本身带有签名。见[反向代理](Reverse-Proxy-CN)。
- 客户端必须能访问这个地址。有些客户端取不到列表就会拒绝连接。

修改只影响之后签发的证书，已有的证书在续期时写入新地址。用下面的命令检查证书：

```shell
openssl x509 -in server.pem -noout -ext crlDistributionPoints
```

## 哪些程序会检查

不要指望浏览器发现吊销。以下是 2026 年 12 月从各厂商文档整理的情况：

| 程序 | 对私有 CA 的行为 |
|---|---|
| Chrome | 默认不在线检查。企业策略 `RequireOnlineRevocationChecksForLocalAnchors` 可以开启，开启后取不到状态的证书也会被拒绝 |
| Firefox | 不下载 CRL。内置的吊销数据只包含公开日志中的证书 |
| Windows（CryptoAPI） | 可以按证书里的地址获取列表，是否检查取决于具体程序 |
| OpenSSL、nginx、Envoy、curl | 只有提供了 CRL 文件才检查 |
| Java | 默认关闭，可以开启 |
| Go | 标准库不检查吊销状态 |

因此，吊销服务器证书后，还要从服务器上移除它。CRL 最适合检查方由你控制的场合，例如验证客户端证书的服务器。

## 用 OpenSSL 检查

需要链上**每个** CA 的列表：用签发 CA 的列表检查 SSL 证书，用根 CA 的列表检查中间 CA。

```shell
curl -f -o issuing.crl.pem https://certvault.example.com/pki/crl/<issuing-ca-uuid>.pem
curl -f -o root.crl.pem https://certvault.example.com/pki/crl/<root-ca-uuid>.pem
cat issuing.crl.pem root.crl.pem > crl.pem

openssl verify -crl_check_all -CAfile root.pem -untrusted issuing.pem -CRLfile crl.pem server.pem
```

| 输出 | 含义 |
|---|---|
| `server.pem: OK` | 没有吊销 |
| `error 23 at 0 depth lookup: certificate revoked` | 证书已吊销。如果是 `1 depth`，则是上一级 CA 已吊销 |
| `error 3 ...: unable to get certificate CRL` | 缺少某个 CA 的列表 |
| `error 12 ...: CRL has expired` | 需要重新下载列表 |

把 `-crl_check_all` 换成 `-crl_check` 时，只检查 SSL 证书本身，发现不了已吊销的 CA。

## 在 nginx 中检查客户端证书

`ssl_crl` 让 nginx 拒绝已吊销的**客户端**证书（双向 TLS），与服务器自己的证书无关。

```nginx
server {
    listen 443 ssl;
    server_name app.example.com;
    ssl_certificate     /etc/nginx/tls/server-chain.pem;
    ssl_certificate_key /etc/nginx/tls/server.key;

    ssl_client_certificate /etc/nginx/tls/ca-chain.pem;  # 签发 CA 和根 CA
    ssl_verify_client on;
    ssl_crl /etc/nginx/tls/crl.pem;                      # 签发 CA 和根 CA 的 CRL
}
```

证书已吊销的客户端会收到 `400 The SSL certificate error`。如果文件里缺少某个 CA 的 CRL，或者列表已过期，**所有**客户端都会被拒绝。

nginx 只在启动和重新加载时读取这个文件，所以要定期更新，例如用 cron 每小时执行一次：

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

下载失败时脚本会中止，继续使用原来的文件。

## 监控

管理端口上的健康检查 `/actuator/health/crl` 会在某份列表 24 小时内过期时报告 `DOWN`。见[监控](Monitoring-CN)。

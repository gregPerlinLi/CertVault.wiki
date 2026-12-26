# 在 Kubernetes 上部署

[English](Deployment-Kubernetes)

本页说明如何用 Helm Chart 安装 CertVault、连接数据库、通过 Ingress 对外提供服务，以及升级和卸载。面向集群运维人员，需要 Kubernetes 1.20 或更高版本和 Helm 3。

```mermaid
flowchart LR
  user["浏览器、CLI、AI 客户端"] --> ing["Ingress（可选）"]
  ing -->|"1888"| svc["Service"]
  prom["Prometheus"] -->|"1999"| svc
  svc --> pods["Deployment：CertVault Pod"]
  cfg["Secret：密码与 OIDC"] --> pods
  keys["Secret：自动生成的密钥"] --> pods
  pods --> db["PostgreSQL 或 MySQL：StatefulSet 或外部数据库"]
  sm["ServiceMonitor"] -.-> prom
```

## 安装

1. 添加仓库：

```bash
helm repo add certvault https://gregperlinli.github.io/certvault-charts/
helm repo update
```

2. 创建 `values.yaml`：

```yaml
springBoot:
  profile: prod
  logging:
    level:
      com_gregperlinli_certvault: info

server:
  baseUrl: "https://certvault.example.com"

init:
  superadmin:
    username: superadmin
    email: admin@example.com
    password: "choose-a-password"

global:
  defaultStorageClass: "standard"

database:
  type: postgresql
postgresql:
  internal: true
  auth:
    postgresPassword: "choose-another-password"
    password: "choose-a-third-password"

serviceMonitor:
  enabled: false
```

3. 安装：

```bash
helm upgrade --install certvault certvault/cert-vault --version 3.11.1 \
  --namespace certvault --create-namespace --values values.yaml
```

4. 等待 Pod 运行；如果没有正常运行，查看日志：

```bash
kubectl -n certvault get pods
kubectl -n certvault logs deployment/certvault-cert-vault -f
```

5. 没有 Ingress 时，可以用端口转发打开。只有在真正的 HTTPS 地址上，刷新页面后才能保持登录，所以这种方式只适合先看一眼：

```bash
kubectl -n certvault port-forward service/certvault-cert-vault 8080:1888
```

6. 创建第一个 CA 之前，先按下一节备份自动生成的密钥。

本页的名称以名为 `certvault` 的 release 为例，此时对象名为 `certvault-cert-vault`。如果 release 名称本身包含 `cert-vault`，则直接使用该名称。

以下默认值不适合生产环境，请自行设置：

| 值 | 默认 | 为什么要改 |
|---|---|---|
| `springBoot.profile` | `dev` | `dev` 会在集群内开放全部管理端点，`management.endpointsInclude` 不起作用 |
| `init.superadmin.password` | `changeme` | 第一个账户的密码。安装后 Helm 还会把它显示出来 |
| `postgresql.auth.*` | 占位内容 | 密码是公开的 |
| `server.baseUrl` | `http://127.0.0.1:1888` | 会写入证书，通行密钥、OIDC 和 OAuth 也依赖它 |
| `serviceMonitor.enabled` | `true` | 需要 Prometheus Operator。集群中没有相应的资源类型时，安装会失败 |
| `global.defaultStorageClass` | `standard` | 使用内置数据库时，集群中必须有这个存储类 |

## Chart 生成的密钥

`encrypt.rsa.key.privateKey` 和 `auth.jwt.privateKey` 留空时，Chart 会生成两把密钥，保存在名为 `certvault-cert-vault-keys` 的 Secret 中。升级时沿用，`helm uninstall` 也不会删除它。

第一把密钥用来加密数据库中所有 CA 和证书的私钥，丢失后无法解密。请在集群之外保存一份：

```bash
kubectl -n certvault get secret certvault-cert-vault-keys \
  -o jsonpath='{.data.SPRING_RSA_PRIVATE_KEY}' | base64 -d > rsa.key
kubectl -n certvault get secret certvault-cert-vault-keys \
  -o jsonpath='{.data.AUTH_JWT_PRIVATE_KEY}' | base64 -d > jwt.key
```

> **注意：** Chart 通过查询集群找到已有的密钥。只渲染 Chart 的工具（`helm template`，以及基于它的 GitOps 工具）无法查询，每次都会生成新密钥。使用这类工具时，请自行生成密钥并填写这两个值。

使用自己的密钥时，把 PEM 文件的 Base64 填入 values：

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa.key
base64 -w0 rsa.key   # encrypt.rsa.key.privateKey
```

`auth.jwt.privateKey` 要使用另一把密钥。公钥可以留空。

## 数据库

内置数据库是 Bitnami 子 Chart，包含一个 PostgreSQL 或 MySQL Pod 和一个存储卷。使用 MySQL 时，设置 `database.type: mysql`、`mysql.internal: true` 和 `postgresql.internal: false`，并在 `mysql.auth` 下设置密码。

使用外部数据库：

```yaml
database:
  type: postgresql
postgresql:
  internal: false
  external:
    host: db.example.com
    port: 5432
    database: certvault
    username: certvault
    password: "database-password"
```

MySQL 使用 `mysql.external` 下的相同字段，并设置 `database.type: mysql` 和 `postgresql.internal: false`。

- 数据库用户需要建表和改表的权限，CertVault 首次启动时会创建表结构。
- Chart 连接数据库时始终不使用 TLS（`sslmode=disable`、`useSSL=false`），请让流量留在可信网络内。
- Pod 会在初始化容器中等待数据库就绪。
- 修改 values 中的密码不会改变已有数据库的密码，要先在数据库中修改。

## Ingress

下面的例子用一个域名通过 TLS 提供网页，用另一个域名通过普通 HTTP 提供 CA 证书和吊销列表。客户端在信任你的证书之前就要下载它们，因此使用 HTTP。

```yaml
server:
  baseUrl: "https://certvault.example.com"
pki:
  baseUrl: "http://pki.example.com"
  crlBaseUrl: "http://pki.example.com"
ingress:
  enabled: true
  ingressClassName: nginx
  hosts:
    - host: certvault.example.com
      paths:
        - path: /
          pathType: Prefix
    - host: pki.example.com
      paths:
        - path: /pki/
          pathType: Prefix
  tls:
    - secretName: certvault-tls
      hosts:
        - certvault.example.com
```

名为 `certvault-tls` 的 Secret 需要事先存在，或由 cert-manager 等工具创建；注解写在 `ingress.annotations` 下。保持 `server.forwardHeadersStrategy: native`。详见[反向代理](Reverse-Proxy-CN)。

## 多副本

设置 `replicaCount` 即可运行多个 Pod，不需要安装其他组件：会话保存在数据库中，定时任务和数据库迁移也通过数据库加锁。所有 Pod 必须使用同一把 JWT 密钥，使用自动生成的 Secret 时已经满足。MCP 的限流按 Pod 分别计数。

Chart 没有定义存活和就绪探针，因此 CertVault 还没启动完，Kubernetes 就会把流量发给新 Pod。升级时可能有短暂中断。

## 其他值

| 值 | 默认 | 含义 |
|---|---|---|
| `image.registry`、`image.repository`、`image.tag` | `ghcr.io`、`gregperlinli/certvault`、Chart 版本 | 使用的镜像 |
| `springBoot.javaOpts` | 512 MB 堆内存，ZGC | JVM 参数 |
| `resources` | 500m / 512Mi，上限 1000m / 1024Mi | CPU 与内存 |
| `nodeSelector`、`nodeAffinity`、`podAffinity` | 空 | 调度 |
| `geoip.type` | `ip-api.com` | 设为 `mmdb` 时使用数据库文件，来自节点（`geoip.mmdb.mountType: hostPath`）或 Chart 目录（`configMap`） |
| `oidc.enabled`、`oidc.providers` | 关闭 | 第三方登录，也可以在网页中添加，见[第三方登录](OIDC-Providers-CN) |

其余设置对应的值见[配置参考](Configuration-CN)；`helm show values certvault/cert-vault` 可以输出完整文件。

## 升级

1. 阅读[备份与升级](Backup-and-Upgrade-CN)，备份数据库和密钥 Secret。
2. 用新版本号和同一个 values 文件执行：

```bash
helm repo update
helm upgrade certvault certvault/cert-vault --version 3.11.1 \
  --namespace certvault --values values.yaml
```

values 或密码变化时 Pod 会重启。数据库结构由第一个启动的新 Pod 更新。

## 卸载

```bash
helm uninstall certvault --namespace certvault
```

以下内容会留在集群中：

- 名为 `certvault-cert-vault-keys` 的 Secret
- 内置数据库的存储卷声明 `data-certvault-postgresql-0`

以相同的 release 名称和命名空间重新安装时会继续使用它们。只有确定不再需要 CertVault 中的任何私钥时，才删除它们或整个命名空间，删除后无法恢复。

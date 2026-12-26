# 备份与升级

[English](Backup-and-Upgrade)

本页说明需要备份什么、如何恢复，以及安装新版本之前要了解的事项。面向可以访问服务器或集群的运维人员。

## 需要备份的内容

| 内容 | 包含 | 丢失的后果 |
|---|---|---|
| 数据库 | CA、证书、加密后的私钥、用户、令牌、审计日志、吊销记录，以及在**系统设置**中修改的所有内容 | 全部丢失 |
| RSA 加密密钥（`SPRING_RSA_PRIVATE_KEY`） | 解密私钥所需的密钥 | 见下文 |
| JWT 签名密钥（`AUTH_JWT_PRIVATE_KEY`） | 为访问令牌签名 | 影响不大：可以换新的，登录会自动续期，通行密钥仍可使用 |
| 配置 | `compose.yaml` 与 `.env`、环境变量文件，或 Helm 的 `values.yaml` | 需要重新编写 |

**没有 RSA 密钥**时，证书、用户和日志仍可查看，但保存的私钥全部丢失：CA 不能再签发和续期，无法签署新的吊销列表，私钥无法导出，第三方登录的客户端密钥也要重新填写。没有任何恢复办法。

同时拿到数据库备份和 RSA 密钥，就能得到所有私钥。请把两者放在不同的地方，并限制访问。

## 备份数据库

以下命令对应[使用 Docker 部署](Deployment-Docker-CN)中的 Compose 文件，可以在 CertVault 运行时执行。

PostgreSQL：

```bash
docker compose exec -T db pg_dump -U certvault -d certvault -Fc > certvault.dump
```

MySQL：

```bash
docker compose exec -T db sh -c \
  'mysqldump -u certvault -p"$MYSQL_PASSWORD" --single-transaction --no-tablespaces certvault' > certvault.sql
```

Kubernetes 内置 PostgreSQL，release 名为 `certvault`：

```bash
kubectl -n certvault exec certvault-postgresql-0 -c postgresql -- sh -c \
  'PGPASSWORD=$(cat $POSTGRES_PASSWORD_FILE) pg_dump -h 127.0.0.1 -U certvault -d certvault -Fc' > certvault.dump
kubectl -n certvault get secret certvault-cert-vault-keys -o yaml > certvault-keys.yaml
```

使用外部数据库时，直接对该服务器执行 `pg_dump` 或 `mysqldump`。

## 恢复

恢复会替换当前数据：备份之后签发和修改的内容都会消失，包括吊销记录。之后签发的证书仍然有效，但 CertVault 不再知道它们，所以请先为当前状态再做一份备份。

PostgreSQL：

1. 停止 CertVault：`docker compose stop certvault`
2. 换成空数据库并导入备份：

```bash
docker compose exec -T db dropdb -U certvault --maintenance-db=postgres certvault
docker compose exec -T db createdb -U certvault --maintenance-db=postgres certvault
docker compose exec -T db pg_restore -U certvault -d certvault < certvault.dump
```

3. 确认配置中的 RSA 密钥就是制作备份时使用的那一把。
4. 启动 CertVault：`docker compose start certvault`

MySQL：停止 CertVault 后导入，备份中包含的表会被替换。

```bash
docker compose exec -T db sh -c 'mysql -u certvault -p"$MYSQL_PASSWORD" certvault' < certvault.sql
```

恢复后导出一张证书的私钥来检查，能导出就说明数据库与密钥匹配。请事先在另一台机器上演练一次恢复。

## 升级

1. 查看下表中你跨过的版本。
2. 备份数据库，并确认手上有 RSA 密钥。
3. 修改版本：`compose.yaml` 中的镜像标签、Helm 的 `--version`，或替换 JAR 文件。
4. 启动新版本，例如 `docker compose up -d`。Helm 见[在 Kubernetes 上部署](Deployment-Kubernetes-CN)。
5. 等日志出现 `Started CertVaultApplication`，然后登录检查。

请使用固定版本号而不是 `latest`，以免重启时意外升级。

数据库结构在启动时由 Flyway 自动更新，执行过的步骤记录在 `flyway_schema_history` 表中。多副本时由其中一个执行，其他副本等待。3.2.x 及更早版本的数据库没有这张表，会被自动接管，不需要手工操作。

## 行为有变化的版本

| 版本 | 需要了解 |
|---|---|
| 3.0.0 | 所有人需要重新登录；脚本要改用 API 令牌，不能再用会话 Cookie；`prod` 配置下必须设置 RSA 密钥。用旧版本内置密钥保存的私钥，会在首次启动时改用你的密钥重新加密 |
| 3.0.13 | 不再使用 Redis；Helm Chart 会生成缺少的密钥 |
| 3.0.24 | 新增审计日志，超过 180 天的记录会被删除（`AUDIT_RETENTION_DAYS`）；新建 CA 不能再使用 EC P-256 |
| 3.1.1 | PFX 文件改用现代加密算法，旧软件可能需要 3.1.2 新增的兼容模式 |
| 3.2.0 | 新证书会写入签发 CA 的下载地址，取自 `SERVER_BASE_URL`，设置了 `PKI_BASE_URL` 时以它为准 |
| 3.3.0 | 改用 Flyway 更新数据库结构 |
| 3.4.0 | 新增吊销。设置 `PKI_CRL_BASE_URL` 后，新证书会写入吊销列表地址；已有证书在下次续期时写入 |
| 3.5.0 | API 令牌导出私钥需要单独的权限，已有令牌不能再导出 |
| 3.7.3 | 只有 CA 所有者和超级管理员可以修改绑定；平台外签发的 CA 不能再在这里续期 |
| 3.8.9 | 超过 90 天的已结束会话记录会被删除（`AUTH_SESSION_RETENTION_DAYS`） |
| 3.9.0 | 新增通行密钥，地址为 https 时默认启用 |
| 3.10.0 | **系统设置**优先于环境变量和 Helm 值 |
| 3.11.0 | 可以在网页中管理第三方登录 |

如果要保留更早的审计记录或会话记录，请在首次启动新版本之前把保留天数设为 `0`。

## 退回旧版本

数据库结构的更新没有撤销步骤。

- 旧版本可以在较新的表结构上启动，Flyway 只会在日志中提示 `has a version … that is newer than the latest available migration`，但不保证所有功能正常。
- 稳妥的做法是恢复升级前的备份，并换回旧版本。升级之后的修改会丢失。
- 退回 3.0.0 之前的版本必须使用这样的备份，因为私钥已经重新加密。

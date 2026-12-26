# 使用 Docker 部署

[English](Deployment-Docker)

本页说明如何用 Docker Compose、单个容器，或 systemd 下的 JAR 运行 CertVault。面向负责运维的人，需要服务器的命令行权限。

CertVault 是一个 Java 应用，网页界面包含在内。它需要一个 PostgreSQL 或 MySQL 数据库，以及两把 RSA 密钥。端口 1888 提供网页和 API，端口 1999 提供健康检查和监控指标。

> **注意：** 仓库 `docker-compose/` 目录中的文件不能直接用于 3.11.1：其中的数据库镜像已经下架，`.env` 里的若干变量（运行环境、服务器地址、OIDC、GeoIP）也没有传给容器。请使用本页的文件。

## 生成密钥

CertVault 使用两把不同的密钥：

| 密钥 | 用途 | 丢失的后果 |
|---|---|---|
| RSA 加密密钥 | 加密数据库中 CA 和证书的私钥 | 已保存的私钥再也无法读取，没有任何恢复办法 |
| JWT 签名密钥 | 为网页的登录令牌签名 | 换一把新的即可，已打开的页面会自动续期 |

在只有你能读取的目录中生成：

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa.key
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out jwt.key
```

签发第一张证书之前，把 `rsa.key` 另存一份，不要与服务器或数据库备份放在一起。公钥会从私钥推导，不需要配置。

## Docker Compose 与 PostgreSQL

1. 在密钥所在目录中保存以下内容为 `compose.yaml`：

```yaml
services:
  certvault:
    image: ghcr.io/gregperlinli/certvault:3.11.1
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "${HTTP_BIND:-127.0.0.1:1888}:1888"
      - "${MANAGEMENT_BIND:-127.0.0.1:1999}:1999"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SERVER_BASE_URL: ${SERVER_BASE_URL}
      AUTH_REFRESH_COOKIE_SECURE: ${AUTH_REFRESH_COOKIE_SECURE:-true}
      DATABASE_TYPE: postgresql
      SPRING_DATASOURCE_DRIVER: org.postgresql.Driver
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/certvault
      SPRING_DATASOURCE_USERNAME: certvault
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      SPRING_RSA_PRIVATE_KEY: ${RSA_PRIVATE_KEY}
      AUTH_JWT_PRIVATE_KEY: ${JWT_PRIVATE_KEY}
      SUPERADMIN_USERNAME: superadmin
      SUPERADMIN_EMAIL: ${SUPERADMIN_EMAIL}
      SUPERADMIN_PASSWORD: ${SUPERADMIN_PASSWORD}
      ENABLE_OIDC: "false"
  db:
    image: postgres:17-alpine
    restart: always
    environment:
      POSTGRES_DB: certvault
      POSTGRES_USER: certvault
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "certvault", "-d", "certvault"]
      interval: 5s
      timeout: 3s
      retries: 20
volumes:
  db-data:
```

2. 在同一目录中创建 `.env`。下面的命令把密钥写成一行 Base64，并生成密码：

```bash
cat > .env <<EOF
SERVER_BASE_URL=https://certvault.example.com
DB_PASSWORD=$(openssl rand -hex 24)
SUPERADMIN_EMAIL=admin@example.com
SUPERADMIN_PASSWORD=$(openssl rand -hex 12)
RSA_PRIVATE_KEY=$(base64 -w0 rsa.key)
JWT_PRIVATE_KEY=$(base64 -w0 jwt.key)
EOF
```

3. 把 `SERVER_BASE_URL` 改为用户在浏览器中打开的地址。如果只是在自己的电脑上试用、没有 HTTPS，填 `http://localhost:1888`，并加上一行 `AUTH_REFRESH_COOKIE_SECURE=false`。
4. 启动：

```bash
docker compose up -d
docker compose logs -f certvault
```

5. 等日志出现 `Started CertVaultApplication`，再打开上面的地址。端口只绑定在 `127.0.0.1`，其他电脑需要通过[反向代理](Reverse-Proxy-CN)访问。

首次启动时，数据库迁移会输出许多 `already exists, skipping` 警告，可以忽略。

## 超级管理员账户

首次启动会创建 `SUPERADMIN_USERNAME` 指定的账户。用它和 `.env` 中的密码登录，然后修改密码（见[我的账户](My-Account-CN)）。

- 如果 `SUPERADMIN_PASSWORD` 为空，会生成随机密码并在日志中输出一次：`No superadmin password configured (SUPERADMIN_PASSWORD), generated a random one for [superadmin]: …`
- 这些变量只在该用户名还不存在时有用。之后再改 `SUPERADMIN_PASSWORD` 不会改变密码。忘记密码见[故障排查](Troubleshooting-CN)。
- 以后不要修改 `SUPERADMIN_USERNAME`，否则下次启动会多创建一个超级管理员。

## 改用 MySQL

替换 `certvault` 的数据库变量和 `db` 服务：

```yaml
services:
  certvault:
    environment:
      DATABASE_TYPE: mysql
      SPRING_DATASOURCE_DRIVER: com.mysql.cj.jdbc.Driver
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/certvault?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
  db:
    image: mysql:8.4
    environment:
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
      MYSQL_DATABASE: certvault
      MYSQL_USER: certvault
      MYSQL_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysql -h 127.0.0.1 -u certvault -p$$MYSQL_PASSWORD certvault -e 'select 1'"]
      interval: 5s
      timeout: 3s
      retries: 40
```

## 使用外部数据库

1. 创建一个空数据库，以及可以在其中建表、改表的用户。使用 MySQL 时，该用户还要能创建存储过程（有一个迁移会临时用到）。
2. 从 `compose.yaml` 中删除 `db` 服务、`depends_on` 和 `volumes` 部分。
3. 把 `SPRING_DATASOURCE_URL`、`SPRING_DATASOURCE_USERNAME` 和 `SPRING_DATASOURCE_PASSWORD` 改为你的数据库。

`DATABASE_TYPE`、`SPRING_DATASOURCE_DRIVER` 和连接地址必须对应同一种数据库，默认值都是 MySQL 的。

## 直接运行镜像

数据库已经在运行、密钥在当前目录时：

```bash
docker run -d --name certvault --restart always \
  -p 127.0.0.1:1888:1888 -p 127.0.0.1:1999:1999 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SERVER_BASE_URL=https://certvault.example.com \
  -e DATABASE_TYPE=postgresql \
  -e SPRING_DATASOURCE_DRIVER=org.postgresql.Driver \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://db.example.com:5432/certvault \
  -e SPRING_DATASOURCE_USERNAME=certvault \
  -e SPRING_DATASOURCE_PASSWORD='your-database-password' \
  -e SPRING_RSA_PRIVATE_KEY="$(cat rsa.key)" \
  -e AUTH_JWT_PRIVATE_KEY="$(cat jwt.key)" \
  -e SUPERADMIN_EMAIL=admin@example.com \
  -e ENABLE_OIDC=false \
  ghcr.io/gregperlinli/certvault:3.11.1
```

务必设置 `SPRING_PROFILES_ACTIVE=prod`。不设置时会以 `dev` 配置启动：端口 1999 开放全部管理端点，日志非常详细，没有配置加密密钥时还会使用源代码中公开的那一把。

## 用 systemd 运行 JAR

需要 Java 25。

1. 获取 `certvault.jar`：从 [GitHub Releases](https://github.com/gregPerlinLi/CertVault/releases) 下载，或在源代码目录中执行 `make` 构建。GitHub 上的版本可能比镜像旧，请核对版本号。
2. 创建用户并放置文件：

```bash
sudo useradd --system --home-dir /opt/certvault --shell /usr/sbin/nologin certvault
sudo install -d -o certvault /opt/certvault
sudo install -m 644 certvault.jar /opt/certvault/
sudo install -d -m 700 /etc/certvault
```

3. 创建 `/etc/certvault/certvault.env`，权限设为 600。密钥写成一行，即 `base64 -w0 rsa.key` 和 `base64 -w0 jwt.key` 的输出：

```ini
SPRING_PROFILES_ACTIVE=prod
SERVER_BASE_URL=https://certvault.example.com
DATABASE_TYPE=postgresql
SPRING_DATASOURCE_DRIVER=org.postgresql.Driver
SPRING_DATASOURCE_URL=jdbc:postgresql://127.0.0.1:5432/certvault
SPRING_DATASOURCE_USERNAME=certvault
SPRING_DATASOURCE_PASSWORD=your-database-password
SPRING_RSA_PRIVATE_KEY=LS0tLS1CRUdJTi...
AUTH_JWT_PRIVATE_KEY=LS0tLS1CRUdJTi...
SUPERADMIN_EMAIL=admin@example.com
ENABLE_OIDC=false
```

4. 创建 `/etc/systemd/system/certvault.service`：

```ini
[Unit]
Description=CertVault
After=network-online.target
Wants=network-online.target

[Service]
User=certvault
WorkingDirectory=/opt/certvault
EnvironmentFile=/etc/certvault/certvault.env
ExecStart=/usr/bin/java -Xmx512m -jar /opt/certvault/certvault.jar
SuccessExitStatus=143
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

5. 启动并查看日志：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now certvault
journalctl -u certvault -f
```

JAR 会监听所有网卡，请用防火墙阻止外部访问端口 1999。

`-Xmx512m` 这类 JVM 参数必须写在 `-jar` 之前。仓库自带的 `certvault.service` 把它们写在后面，不会生效。

## 可选设置

| 用途 | 设置 |
|---|---|
| 限制容器中 JVM 的内存 | `JAVA_TOOL_OPTIONS=-Xmx512m` |
| 容器时区（默认 `Asia/Shanghai`） | `TZ`，例如 `TZ=UTC`。请在首次启动前决定：数据库中的时间不带时区 |
| 不访问 ip-api.com，离线查询登录地点 | 挂载 GeoLite2 City 数据库，设置 `GEOIP_TYPE=mmdb`，并把 `GEOIP_FILE_PATH` 设为容器内的路径 |

使用 `GEOIP_TYPE=mmdb` 但文件不存在时，服务无法启动。其他变量见[配置参考](Configuration-CN)。

## 检查与停止

```bash
curl http://127.0.0.1:1999/actuator/health   # {"groups":["liveness","readiness"],"status":"UP"}
docker compose ps
docker compose down
```

`docker compose down` 会保留数据库；`docker compose down -v` 会删除数据库，其中的证书和私钥也一并删除。

接下来请配置[反向代理](Reverse-Proxy-CN)和[备份](Backup-and-Upgrade-CN)。

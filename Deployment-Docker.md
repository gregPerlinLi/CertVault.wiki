# Deployment with Docker

[中文](Deployment-Docker-CN)

This page shows how to run CertVault with Docker Compose, as a single container, or as a JAR under systemd. It is for the person who operates the server; you need shell access to it.

CertVault is one Java application that contains the web UI. It needs a PostgreSQL or MySQL database and two RSA keys. It listens on port 1888 (web UI and API) and 1999 (health and metrics).

> **Note:** The files in the `docker-compose/` directory of the repository do not work unchanged with 3.11.1: the database images they name are no longer available, and several variables in `.env` (profile, server address, OIDC, GeoIP) never reach the container. Use the files on this page instead.

## Generate the keys

CertVault uses two different keys:

| Key | Used for | If it is lost |
|---|---|---|
| RSA encryption key | Encrypts the private keys of CAs and certificates in the database | Stored private keys cannot be read any more. There is no way to recover them |
| JWT signing key | Signs the sign-in tokens of the web UI | Replace it with a new one; open pages renew their sign-in |

Create both in a directory only you can read:

```bash
umask 077
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out rsa.key
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out jwt.key
```

Store a copy of `rsa.key` somewhere other than the server and its database backup before you issue the first certificate. The public keys are derived from the private ones, so you do not have to configure them.

## Docker Compose with PostgreSQL

1. Save this as `compose.yaml` next to the two keys:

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

2. Create `.env` in the same directory. This writes the keys as one line of Base64 and generates the passwords:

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

3. Set `SERVER_BASE_URL` to the address users open in the browser. For a trial on your own computer without HTTPS, use `http://localhost:1888` and add the line `AUTH_REFRESH_COOKIE_SECURE=false`.
4. Start it:

```bash
docker compose up -d
docker compose logs -f certvault
```

5. Wait for `Started CertVaultApplication`, then open the address. Ports are only bound to `127.0.0.1`, so other computers reach CertVault through a [reverse proxy](Reverse-Proxy).

On the first start the log contains many `already exists, skipping` warnings from the database migration. They are harmless.

## The superadmin account

The first start creates the account named in `SUPERADMIN_USERNAME`. Sign in with it and the password from `.env`, then change the password (see [My account](My-Account)).

- If `SUPERADMIN_PASSWORD` is empty, a random password is generated and written to the log once: `No superadmin password configured (SUPERADMIN_PASSWORD), generated a random one for [superadmin]: …`
- The variables only matter while no account with that name exists. Changing `SUPERADMIN_PASSWORD` later does not change the password. See [Troubleshooting](Troubleshooting) if you forgot it.
- Do not change `SUPERADMIN_USERNAME` afterwards: the next start would create a second superadmin.

## MySQL instead of PostgreSQL

Replace the database variables of `certvault` and the `db` service:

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

## External database

1. Create an empty database and a user that may create and alter tables in it. On MySQL the user must also be able to create a stored procedure (one migration uses a temporary one).
2. Remove the `db` service, the `depends_on` block and the `volumes` section from `compose.yaml`.
3. Set `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD` to your server.

`DATABASE_TYPE`, `SPRING_DATASOURCE_DRIVER` and the URL must all name the same kind of database. The defaults are for MySQL.

## Run the image directly

With the database already running and the keys in the current directory:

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

Always set `SPRING_PROFILES_ACTIVE=prod`. Without it the application starts with the `dev` profile, which exposes every management endpoint on port 1999, logs in detail, and falls back to an encryption key that is published in the source code.

## Run the JAR with systemd

You need Java 25.

1. Get `certvault.jar`, either from the [releases on GitHub](https://github.com/gregPerlinLi/CertVault/releases) or by building it from the source with `make`. The GitHub releases can be older than the image, so check the version.
2. Create a user and put the file in place:

```bash
sudo useradd --system --home-dir /opt/certvault --shell /usr/sbin/nologin certvault
sudo install -d -o certvault /opt/certvault
sudo install -m 644 certvault.jar /opt/certvault/
sudo install -d -m 700 /etc/certvault
```

3. Create `/etc/certvault/certvault.env` with mode 600. Write the keys as one line, the output of `base64 -w0 rsa.key` and `base64 -w0 jwt.key`:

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

4. Create `/etc/systemd/system/certvault.service`:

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

5. Start it and follow the log:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now certvault
journalctl -u certvault -f
```

The JAR listens on all interfaces. Block port 1999 from outside with your firewall.

JVM options such as `-Xmx512m` have to come before `-jar`. In the `certvault.service` of the repository they come after it and have no effect.

## Optional settings

| Purpose | Setting |
|---|---|
| Memory limit of the JVM in the container | `JAVA_TOOL_OPTIONS=-Xmx512m` |
| Time zone of the container (default `Asia/Shanghai`) | `TZ`, e.g. `TZ=UTC`. Decide before the first start: times are stored without a time zone |
| Location of sign-ins without asking ip-api.com | Mount a GeoLite2 City database and set `GEOIP_TYPE=mmdb` and `GEOIP_FILE_PATH` to its path in the container |

The server does not start with `GEOIP_TYPE=mmdb` if the file is missing. All other variables are listed under [Configuration](Configuration).

## Check and stop

```bash
curl http://127.0.0.1:1999/actuator/health   # {"groups":["liveness","readiness"],"status":"UP"}
docker compose ps
docker compose down
```

`docker compose down` keeps the database. `docker compose down -v` deletes it with all certificates and keys.

Continue with the [reverse proxy](Reverse-Proxy) and set up [backups](Backup-and-Upgrade).

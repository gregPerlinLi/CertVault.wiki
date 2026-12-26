# Backup and upgrade

[中文](Backup-and-Upgrade-CN)

This page explains what to back up, how to restore it, and what to know before installing a new version. It is for operators with access to the server or cluster.

## What to back up

| What | Contains | Without it |
|---|---|---|
| Database | CAs, certificates, encrypted private keys, users, tokens, audit log, revocations, and everything changed under **System settings** | Everything is lost |
| RSA encryption key (`SPRING_RSA_PRIVATE_KEY`) | The key that decrypts the private keys | See below |
| JWT signing key (`AUTH_JWT_PRIVATE_KEY`) | Signs access tokens | Not critical: a new one can be used, and sign-ins are renewed. Passkeys keep working |
| Configuration | `compose.yaml` and `.env`, the environment file, or the Helm `values.yaml` | Has to be written again |

**Without the RSA key** the certificates, users and logs are still readable. All stored private keys are lost: CAs can no longer issue or renew, new revocation lists cannot be signed, private keys cannot be exported, and the client secrets of sign-in providers have to be entered again. There is no recovery.

A copy of the database together with the RSA key gives access to every private key. Keep the two in different places and restrict access to both.

## Back up the database

The commands fit the Compose files from [Deployment with Docker](Deployment-Docker). They work while CertVault is running.

PostgreSQL:

```bash
docker compose exec -T db pg_dump -U certvault -d certvault -Fc > certvault.dump
```

MySQL:

```bash
docker compose exec -T db sh -c \
  'mysqldump -u certvault -p"$MYSQL_PASSWORD" --single-transaction --no-tablespaces certvault' > certvault.sql
```

Kubernetes with the internal PostgreSQL, release `certvault`:

```bash
kubectl -n certvault exec certvault-postgresql-0 -c postgresql -- sh -c \
  'PGPASSWORD=$(cat $POSTGRES_PASSWORD_FILE) pg_dump -h 127.0.0.1 -U certvault -d certvault -Fc' > certvault.dump
kubectl -n certvault get secret certvault-cert-vault-keys -o yaml > certvault-keys.yaml
```

For an external database, run `pg_dump` or `mysqldump` against that server.

## Restore

Restoring replaces the current data: everything issued or changed after the backup is gone, including revocations. Certificates issued since then stay valid but are unknown to CertVault, so make a second backup of the current state first.

PostgreSQL:

1. Stop CertVault: `docker compose stop certvault`
2. Replace the database with an empty one and load the backup:

```bash
docker compose exec -T db dropdb -U certvault --maintenance-db=postgres certvault
docker compose exec -T db createdb -U certvault --maintenance-db=postgres certvault
docker compose exec -T db pg_restore -U certvault -d certvault < certvault.dump
```

3. Make sure the RSA key in the configuration is the one that was in use when the backup was made.
4. Start CertVault: `docker compose start certvault`

MySQL: stop CertVault, then load the dump. It replaces the tables it contains.

```bash
docker compose exec -T db sh -c 'mysql -u certvault -p"$MYSQL_PASSWORD" certvault' < certvault.sql
```

To check the result, export the private key of one certificate. If that works, the database and the key belong together. Try a restore on a separate machine before you need it.

## Upgrade

1. Read the table below for the versions you skip.
2. Back up the database, and check that you have the RSA key.
3. Change the version: the image tag in `compose.yaml`, `--version` for Helm, or the JAR file.
4. Start the new version, e.g. `docker compose up -d`. For Helm see [Deployment on Kubernetes](Deployment-Kubernetes).
5. Look for `Started CertVaultApplication` in the log, then sign in.

Use a fixed version instead of `latest`, so that a restart never upgrades by accident.

The database schema is updated automatically at startup, by a tool called Flyway. Applied steps are recorded in the table `flyway_schema_history`. With several replicas one of them does the work while the others wait. Databases from 3.2.x and older, which have no such table, are taken over without manual steps.

## Versions that change behaviour

| Version | What to know |
|---|---|
| 3.0.0 | Everyone has to sign in again. Scripts need an API token instead of a session cookie. With the `prod` profile an RSA key is required. Private keys stored with the key built into older versions are encrypted again with yours at the first start |
| 3.0.13 | Redis is no longer used. The Helm chart generates missing keys |
| 3.0.24 | Audit log; entries older than 180 days are deleted (`AUDIT_RETENTION_DAYS`). New CAs can no longer use EC P-256 |
| 3.1.1 | PFX files are encrypted with current algorithms. Old software may need the compatibility mode added in 3.1.2 |
| 3.2.0 | New certificates contain a link to the issuing CA built from `SERVER_BASE_URL`, or `PKI_BASE_URL` if set |
| 3.3.0 | Schema updates through Flyway |
| 3.4.0 | Revocation. Set `PKI_CRL_BASE_URL` to have the list address in new certificates; existing ones get it at their next renewal |
| 3.5.0 | API tokens need a separate permission to export private keys. Existing tokens can no longer do so |
| 3.7.3 | Only the owner of a CA and superadmins can change its bindings. CAs issued outside the platform can no longer be renewed here |
| 3.8.9 | Records of ended sessions older than 90 days are deleted (`AUTH_SESSION_RETENTION_DAYS`) |
| 3.9.0 | Passkeys, on by default when the address is https |
| 3.10.0 | **System settings** take precedence over environment variables and Helm values |
| 3.11.0 | Sign-in providers can be managed in the web UI |

If you want to keep older audit entries or session records, set the retention to `0` before the first start of the new version.

## Going back to an older version

There are no steps that undo a schema update.

- An older version does start on a newer schema: Flyway only logs that the schema `has a version … that is newer than the latest available migration`. Whether everything works then is not guaranteed.
- The safe way back is to restore the backup made before the upgrade, together with the old version. Changes made since then are lost.
- Going back to a version before 3.0.0 only works with such a backup, because the private keys have been encrypted again.

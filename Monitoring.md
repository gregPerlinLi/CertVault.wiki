# Monitoring

[中文](Monitoring-CN)

This page shows how to watch CertVault with health checks, Prometheus, logs and the audit log, and how to be warned about expiring certificates. It is for operators.

## Management port

Health and metrics are served on port 1999, separate from the web UI, and without sign-in. Do not publish this port; let only your monitoring reach it.

| Address | Content |
|---|---|
| `/actuator/health` | `UP` with status 200, or `DOWN` with status 503 |
| `/actuator/health/liveness`, `/actuator/health/readiness` | Whether the application runs and accepts requests, without checking the database |
| `/actuator/health/crl`, `/actuator/health/db` | Single checks, only when details are visible |
| `/actuator/prometheus` | Metrics |

The overall health is `DOWN` when the database cannot be reached, less than 10 MB disk space is left, or a revocation list (CRL) expires within 24 hours.

To see which check failed, set `SPRING_MANAGEMENT_HEALTH_SHOW_DETAILS=always` (Helm: `management.healthShowDetails`). With the default, the details stay hidden and the addresses of single checks answer 404.

```bash
curl -s http://127.0.0.1:1999/actuator/health/crl
```

```json
{"details":{"earliestNextUpdate":"2027-01-02T16:37:20"},"status":"UP"}
```

For restart decisions use the liveness address. An expiring CRL makes the overall health `DOWN`, and a restart does not necessarily fix that.

## Prometheus

The scrape configuration, with the address your Prometheus uses for the management port:

```yaml
rule_files:
  - rules.yml

scrape_configs:
  - job_name: certvault
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["certvault.internal.example.com:1999"]
```

On Kubernetes with the Prometheus Operator, set `serviceMonitor.enabled: true` instead. The job is then named after the service, e.g. `certvault-cert-vault`, so adapt the rules below.

Useful metrics:

| Metric | Meaning |
|---|---|
| `http_server_requests_seconds_count`, `_sum`, `_max` | Requests by `uri`, `method`, `status` and `outcome` |
| `logback_events_total` | Log messages by `level` |
| `jvm_memory_used_bytes`, `jvm_memory_max_bytes` | Memory by `area` (`heap`, `nonheap`) |
| `jvm_gc_pause_seconds_count`, `_sum` | Garbage collection |
| `process_cpu_usage`, `process_uptime_seconds` | CPU load and time since the start |
| `disk_free_bytes`, `disk_total_bytes` | Disk of the working directory |
| `tasks_scheduled_execution_seconds_count` | Runs of scheduled jobs |
| `certvault_mcp_calls_total` | Calls by AI clients, by `tool` and `outcome`. Appears after the first call |

Many errors of the API, such as a failed sign-in, are answered with HTTP status 200 and an error code in the JSON body. They do not show up as errors in `http_server_requests_seconds_count`. This also applies to unexpected server errors, so alert on error messages in the log as well.

There are no metrics for certificates, CAs, revocation lists or the database connection.

### Alert rules

```yaml
groups:
  - name: certvault
    rules:
      - alert: CertVaultDown
        expr: up{job="certvault"} == 0
        for: 2m
        labels: {severity: critical}
        annotations:
          summary: "CertVault on {{ $labels.instance }} does not answer"
      - alert: CertVaultServerErrors
        expr: sum by (instance) (rate(http_server_requests_seconds_count{job="certvault", status=~"5.."}[5m])) > 0
        for: 5m
        labels: {severity: warning}
        annotations:
          summary: "CertVault on {{ $labels.instance }} answers with HTTP 5xx"
      - alert: CertVaultErrorLogs
        expr: sum by (instance) (increase(logback_events_total{job="certvault", level="error"}[15m])) > 0
        labels: {severity: warning}
        annotations:
          summary: "CertVault on {{ $labels.instance }} logged errors"
      - alert: CertVaultHeapNearlyFull
        expr: sum by (instance) (jvm_memory_used_bytes{job="certvault", area="heap"}) / sum by (instance) (jvm_memory_max_bytes{job="certvault", area="heap"} > 0) > 0.9
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "CertVault on {{ $labels.instance }} uses more than 90% of its heap"
      - alert: CertVaultDiskNearlyFull
        expr: disk_free_bytes{job="certvault"} / disk_total_bytes{job="certvault"} < 0.1
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "Less than 10% disk space left on {{ $labels.instance }}"
```

Health is not a metric. Check `/actuator/health` with your uptime monitor, and alert on any status other than 200. This is what warns you about a CRL that is not renewed.

## Expiring certificates

The dashboard shows them, see [Dashboard](Dashboard). For automatic warnings, ask the API with a token:

1. Create an API token with the `read` scope, narrowed down to the permission `ssl:read`. See [API tokens](API-Tokens). The token of a superadmin sees all certificates, that of an admin the own ones and those of bound CAs, that of a user only the own ones.
2. Save this script; it needs `curl` and `jq`:

```bash
#!/bin/sh
# Prints certificates that expire within 30 days; exits with 1 if there are any
curl -fsS -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  "$CERTVAULT_URL/api/v1/user/cert/ssl?status=expiring&orderBy=notAfter&limit=100" |
  jq -r '(.data.list // [])[] | select(.revokedAt == null) | "\(.notAfter)\t\(.owner)\t\(.comment)"' |
  { ! grep . ; }
```

3. Run it daily with `CERTVAULT_URL` and `CERTVAULT_TOKEN` set, from cron or your monitoring, and send its output:

```text
2027-01-03T16:37:20.884+08:00	superadmin	test.lab.example.com
2027-01-07T16:37:20.797+08:00	carol	git.example.com
```

If the server cannot be reached, the script prints an error of `curl`, but its exit code is 0. Watch the availability separately. The 30 days are fixed, and `status=expired` lists certificates that have already expired. The first 100 are shown.

A certificate that was renewed in CertVault but not installed is not found this way. Check the certificate the service really uses as well, for example:

```bash
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null |
  openssl x509 -noout -checkend 1209600 || echo "expires within 14 days"
```

## Logs

CertVault writes its log to standard output: `docker compose logs certvault`, `journalctl -u certvault` or `kubectl logs`. The level is set with `SPRING_LOGGING_LEVEL_COM_GREGPERLINLI_CERTVAULT`. Avoid `debug` in production: it writes every database query with its values.

| Message contains | Meaning |
|---|---|
| `Uncaught Internal Server Error` | Unexpected error, details follow |
| `Failed to sign the CRL of CA`, `Failed to refresh the CRL of CA` | A revocation list could not be renewed |
| `Failed to write audit entry` | An audit entry was not stored |
| `Refresh token reuse detected, revoking session` | An old sign-in cookie was used again, the session was ended |
| `JWT signing key is not configured` | A temporary key is used, see [Troubleshooting](Troubleshooting) |
| `Passkeys are not available` | With the reason |

## Audit log as JSON

Every audit entry is also written to the log as one JSON object, unless `AUDIT_STDOUT` is `false`. The line starts with the usual log prefix and the logger name `AUDIT`:

```text
2026-12-26T16:37:16.549+08:00  INFO 1 --- [CertVault] [   audit-writer] AUDIT : {"type":"audit","time":"2026-12-26T16:37:16.543+08:00","uuid":"63b00b37-…","category":"AUTH","action":"LOGIN","risk":"NORMAL","success":true,"code":200,"actor":"superadmin","actorRole":3,"session":"a736d0ad-…","client":"WEB","ip":"127.0.0.1","targetType":"SESSION","targetId":"a736d0ad-…","targetName":"Firefox","detail":{"method":"password"}}
```

A log collector has to cut off everything before the first `{` of these lines. Fields without a value are left out.

| Field | Values |
|---|---|
| `risk` | `NORMAL`, `SENSITIVE`, `HIGH` |
| `actorRole` | 1 user, 2 admin, 3 superadmin |
| `client` | `WEB`, `API`, `CLI`, `MCP`, `SYSTEM` |

High-risk and failed actions of the last day:

```bash
docker compose logs --since 24h --no-log-prefix certvault |
  sed -n 's/^.* AUDIT .* : {/{/p' |
  jq -r 'select(.risk == "HIGH" or .success == false) | [.time, .action, .actor, .ip] | @tsv'
```

Private key exports appear as `SSL_PRIVKEY_EXPORT` and `CA_PRIVKEY_EXPORT`, failed sign-ins as `LOGIN_FAILED`. Repeated failures for the same account and address within a minute are written once. All actions are described under [Audit log](Audit-Log).

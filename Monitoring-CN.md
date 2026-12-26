# 监控

[English](Monitoring)

本页说明如何通过健康检查、Prometheus、日志和审计日志监控 CertVault，以及如何在证书即将到期时收到提醒。面向运维人员。

## 管理端口

健康检查和指标在端口 1999 上提供，与网页分开，不需要登录。不要对外开放这个端口，只允许监控系统访问。

| 地址 | 内容 |
|---|---|
| `/actuator/health` | 状态码 200 与 `UP`，或 503 与 `DOWN` |
| `/actuator/health/liveness`、`/actuator/health/readiness` | 应用是否在运行、能否接受请求，不检查数据库 |
| `/actuator/health/crl`、`/actuator/health/db` | 单项检查，仅在允许显示详情时可用 |
| `/actuator/prometheus` | 指标 |

以下情况总体状态为 `DOWN`：无法连接数据库、磁盘剩余不足 10 MB，或有吊销列表（CRL）将在 24 小时内过期。

要知道是哪一项失败，设置 `SPRING_MANAGEMENT_HEALTH_SHOW_DETAILS=always`（Helm：`management.healthShowDetails`）。默认不显示详情，单项检查的地址会返回 404。

```bash
curl -s http://127.0.0.1:1999/actuator/health/crl
```

```json
{"details":{"earliestNextUpdate":"2027-01-02T16:37:20"},"status":"UP"}
```

判断是否需要重启时，请使用 liveness 地址。CRL 即将过期也会让总体状态变为 `DOWN`，而重启不一定能解决。

## Prometheus

抓取配置如下，地址改为 Prometheus 访问管理端口所用的地址：

```yaml
rule_files:
  - rules.yml

scrape_configs:
  - job_name: certvault
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["certvault.internal.example.com:1999"]
```

在使用 Prometheus Operator 的 Kubernetes 中，改为设置 `serviceMonitor.enabled: true`。此时 job 以 Service 命名，例如 `certvault-cert-vault`，下面的规则也要相应修改。

常用指标：

| 指标 | 含义 |
|---|---|
| `http_server_requests_seconds_count`、`_sum`、`_max` | 请求，按 `uri`、`method`、`status`、`outcome` 区分 |
| `logback_events_total` | 日志条数，按 `level` 区分 |
| `jvm_memory_used_bytes`、`jvm_memory_max_bytes` | 内存，按 `area`（`heap`、`nonheap`）区分 |
| `jvm_gc_pause_seconds_count`、`_sum` | 垃圾回收 |
| `process_cpu_usage`、`process_uptime_seconds` | CPU 使用率和运行时间 |
| `disk_free_bytes`、`disk_total_bytes` | 工作目录所在磁盘 |
| `tasks_scheduled_execution_seconds_count` | 定时任务执行次数 |
| `certvault_mcp_calls_total` | AI 客户端的调用，按 `tool`、`outcome` 区分，第一次调用后才出现 |

API 的许多错误（例如登录失败）以 HTTP 状态码 200 返回，错误码在 JSON 内容中，因此在 `http_server_requests_seconds_count` 中看不出是错误。意外的服务器错误也是如此，所以还要对错误日志告警。

没有关于证书、CA、吊销列表或数据库连接的指标。

### 告警规则

```yaml
groups:
  - name: certvault
    rules:
      - alert: CertVaultDown
        expr: up{job="certvault"} == 0
        for: 2m
        labels: {severity: critical}
        annotations:
          summary: "{{ $labels.instance }} 上的 CertVault 没有响应"
      - alert: CertVaultServerErrors
        expr: sum by (instance) (rate(http_server_requests_seconds_count{job="certvault", status=~"5.."}[5m])) > 0
        for: 5m
        labels: {severity: warning}
        annotations:
          summary: "{{ $labels.instance }} 上的 CertVault 返回 HTTP 5xx"
      - alert: CertVaultErrorLogs
        expr: sum by (instance) (increase(logback_events_total{job="certvault", level="error"}[15m])) > 0
        labels: {severity: warning}
        annotations:
          summary: "{{ $labels.instance }} 上的 CertVault 出现错误日志"
      - alert: CertVaultHeapNearlyFull
        expr: sum by (instance) (jvm_memory_used_bytes{job="certvault", area="heap"}) / sum by (instance) (jvm_memory_max_bytes{job="certvault", area="heap"} > 0) > 0.9
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "{{ $labels.instance }} 上的 CertVault 堆内存使用超过 90%"
      - alert: CertVaultDiskNearlyFull
        expr: disk_free_bytes{job="certvault"} / disk_total_bytes{job="certvault"} < 0.1
        for: 10m
        labels: {severity: warning}
        annotations:
          summary: "{{ $labels.instance }} 的磁盘剩余不足 10%"
```

健康状态不是指标。请用可用性监控检查 `/actuator/health`，状态码不是 200 就告警。CRL 没有按时更新时，靠的就是这项检查。

## 即将到期的证书

仪表盘会显示它们，见[仪表盘](Dashboard-CN)。要自动提醒，可以用令牌查询 API：

1. 创建 `read` 范围的 API 令牌，并只勾选 `ssl:read` 权限，见 [API 令牌](API-Tokens-CN)。超级管理员的令牌可以看到所有证书，管理员的令牌可以看到自己的证书和已绑定 CA 签发的证书，普通用户的令牌只能看到自己的证书。
2. 保存以下脚本，需要 `curl` 和 `jq`：

```bash
#!/bin/sh
# 输出 30 天内到期的证书；如果有，退出码为 1
curl -fsS -H "Authorization: Bearer $CERTVAULT_TOKEN" \
  "$CERTVAULT_URL/api/v1/user/cert/ssl?status=expiring&orderBy=notAfter&limit=100" |
  jq -r '(.data.list // [])[] | select(.revokedAt == null) | "\(.notAfter)\t\(.owner)\t\(.comment)"' |
  { ! grep . ; }
```

3. 设置 `CERTVAULT_URL` 和 `CERTVAULT_TOKEN`，每天通过 cron 或监控系统运行，并发送它的输出：

```text
2027-01-03T16:37:20.884+08:00	superadmin	test.lab.example.com
2027-01-07T16:37:20.797+08:00	carol	git.example.com
```

无法连接服务器时，脚本会输出 `curl` 的错误，但退出码是 0，所以可用性要另外监控。30 天是固定的；`status=expired` 可以列出已经过期的证书。最多显示 100 条。

这种方法发现不了“已在 CertVault 中续期、但没有安装”的证书。请同时检查服务实际使用的证书，例如：

```bash
echo | openssl s_client -connect www.example.com:443 -servername www.example.com 2>/dev/null |
  openssl x509 -noout -checkend 1209600 || echo "14 天内到期"
```

## 日志

CertVault 把日志写到标准输出，可以用 `docker compose logs certvault`、`journalctl -u certvault` 或 `kubectl logs` 查看。级别由 `SPRING_LOGGING_LEVEL_COM_GREGPERLINLI_CERTVAULT` 设置。生产环境不要使用 `debug`，它会记录每条数据库查询及其参数。

| 日志包含 | 含义 |
|---|---|
| `Uncaught Internal Server Error` | 意外错误，后面有详细信息 |
| `Failed to sign the CRL of CA`、`Failed to refresh the CRL of CA` | 吊销列表没能更新 |
| `Failed to write audit entry` | 有一条审计记录没有保存 |
| `Refresh token reuse detected, revoking session` | 旧的登录 Cookie 被再次使用，会话已结束 |
| `JWT signing key is not configured` | 正在使用临时密钥，见[故障排查](Troubleshooting-CN) |
| `Passkeys are not available` | 通行密钥不可用，后面是原因 |

## JSON 格式的审计日志

除非 `AUDIT_STDOUT` 为 `false`，每条审计记录都会以一个 JSON 对象写入日志。行首是普通的日志前缀，记录器名称为 `AUDIT`：

```text
2026-12-26T16:37:16.549+08:00  INFO 1 --- [CertVault] [   audit-writer] AUDIT : {"type":"audit","time":"2026-12-26T16:37:16.543+08:00","uuid":"63b00b37-…","category":"AUTH","action":"LOGIN","risk":"NORMAL","success":true,"code":200,"actor":"superadmin","actorRole":3,"session":"a736d0ad-…","client":"WEB","ip":"127.0.0.1","targetType":"SESSION","targetId":"a736d0ad-…","targetName":"Firefox","detail":{"method":"password"}}
```

日志采集时需要去掉这些行中第一个 `{` 之前的内容。没有值的字段会省略。

| 字段 | 取值 |
|---|---|
| `risk` | `NORMAL`、`SENSITIVE`、`HIGH` |
| `actorRole` | 1 用户，2 管理员，3 超级管理员 |
| `client` | `WEB`、`API`、`CLI`、`MCP`、`SYSTEM` |

查看最近一天的高风险操作和失败操作：

```bash
docker compose logs --since 24h --no-log-prefix certvault |
  sed -n 's/^.* AUDIT .* : {/{/p' |
  jq -r 'select(.risk == "HIGH" or .success == false) | [.time, .action, .actor, .ip] | @tsv'
```

导出私钥记为 `SSL_PRIVKEY_EXPORT` 和 `CA_PRIVKEY_EXPORT`，登录失败记为 `LOGIN_FAILED`。同一账户、同一地址在一分钟内的多次失败只输出一次。全部操作见[审计日志](Audit-Log-CN)。

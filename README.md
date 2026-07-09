# Grafana Dashboards

A collection of custom Grafana dashboards for monitoring infrastructure and services.

## Dashboards

| File | Description |
|------|-------------|
| `dashboards/unbound.json` | Unbound DNS resolver monitoring (Prometheus + VictoriaLogs) |
| `dashboards/nginx.json` | Nginx reverse proxy monitoring (VictoriaLogs + Prometheus) |

## Usage

1. In Grafana, go to **Dashboards → Import**
2. Upload or paste the JSON file
3. Select your data sources when prompted

## Data Sources

- **Prometheus** — metrics collection
- **VictoriaLogs** — log queries (via `victoriametrics-logs-datasource` plugin)

## Exporters

| Exporter | Repository | Description |
|----------|-----------|-------------|
| nginx-prometheus-exporter | [nginx/nginx-prometheus-exporter](https://github.com/nginx/nginx-prometheus-exporter) | Nginx stub_status metrics |
| unbound-exporter | [letsencrypt/unbound_exporter](https://github.com/letsencrypt/unbound_exporter) | Unbound DNS resolver metrics |
| mihomo-exporter | [ybbapp/mihomo-exporter](https://github.com/ybbapp/mihomo-exporter) | Mihomo (Clash Meta) proxy metrics (custom) |

## Nginx Log Format

Dashboard 依赖以下 nginx 日志格式，HTTP 和 Stream 模块使用统一的字段命名。

### HTTP 模块 — `main`

```nginx
log_format main escape=json '{'
    '"time":"$time_iso8601",'
    '"remote_addr":"$remote_addr",'
    '"remote_user":"$remote_user",'
    '"host":"$host",'
    '"server_name":"$server_name",'
    '"request":"$request",'
    '"status":$status,'
    '"bytes_sent":$bytes_sent,'
    '"bytes_received":$request_length,'
    '"duration":$request_time,'
    '"http_referer":"$http_referer",'
    '"http_user_agent":"$http_user_agent",'
    '"scheme":"$scheme",'
    '"upstream_addr":"$upstream_addr",'
    '"upstream_status":"$upstream_status",'
    '"upstream_response_time":"$upstream_response_time",'
    '"upstream_connect_time":"$upstream_connect_time"'
'}';
```

### Stream 模块 — `proxy_json`

```nginx
log_format proxy_json escape=json '{'
    '"time":"$time_iso8601",'
    '"remote_addr":"$remote_addr",'
    '"remote_port":$remote_port,'
    '"host":"$ssl_preread_server_name",'
    '"protocol":"$protocol",'
    '"status":$status,'
    '"bytes_sent":$bytes_sent,'
    '"bytes_received":$bytes_received,'
    '"duration":$session_time,'
    '"upstream_addr":"$upstream_addr",'
    '"upstream_bytes_sent":$upstream_bytes_sent,'
    '"upstream_bytes_received":$upstream_bytes_received,'
    '"upstream_connect_time":"$upstream_connect_time",'
    '"connection":$connection'
'}';
```

### 统一字段说明

| 字段 | HTTP 变量 | Stream 变量 | 含义 |
|------|-----------|-------------|------|
| `time` | `$time_iso8601` | `$time_iso8601` | ISO 8601 时间戳 |
| `remote_addr` | `$remote_addr` | `$remote_addr` | 客户端 IP |
| `host` | `$host` | `$ssl_preread_server_name` | 目标主机名 (Host/SNI) |
| `status` | `$status` | `$status` | 状态码 |
| `bytes_sent` | `$bytes_sent` | `$bytes_sent` | 下行字节 |
| `bytes_received` | `$request_length` | `$bytes_received` | 上行字节 |
| `duration` | `$request_time` | `$session_time` | 耗时 (秒) |
| `upstream_addr` | `$upstream_addr` | `$upstream_addr` | 上游服务器地址 |
| `upstream_connect_time` | `$upstream_connect_time` | `$upstream_connect_time` | 上游连接建立耗时 |

### VictoriaLogs 标签

Dashboard 通过 `compose_service` 标签区分日志来源，支持多实例切换：

| 模板变量 | 用途 | 默认值 | 示例值 |
|----------|------|--------|--------|
| `$ngx_service` | HTTP 日志来源 | `ngx` | `ngx`, `npc` |
| `$ngx_stream_service` | Stream 日志来源 | `ngx-stream` | `ngx-stream`, `npc-stream` |
| `$instance` | Prometheus exporter 实例 | 全部 | `nginx-exporter:9113` |

通过 dashboard 顶部下拉框切换不同 nginx 实例，所有面板自动过滤。

新增实例时只需编辑模板变量的 Custom options 列表（逗号分隔）。

### Prometheus Exporter

Dashboard 同时支持 [nginx-prometheus-exporter](https://github.com/nginx/nginx-prometheus-exporter) (stub_status 模式) 的指标，需要配置 Prometheus 数据源。

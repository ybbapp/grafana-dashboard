# Grafana Dashboards

A collection of custom Grafana dashboards for monitoring infrastructure and services.

## Dashboards

| File | Description |
|------|-------------|
| `unbound.json` | Unbound DNS resolver monitoring (Prometheus + VictoriaLogs) |

## Usage

1. In Grafana, go to **Dashboards → Import**
2. Upload or paste the JSON file
3. Select your data sources when prompted

## Data Sources

- **Prometheus** — metrics collection
- **VictoriaLogs** — log queries (via `victoriametrics-logs-datasource` plugin)

* /prometheus.yml

	- Supported for Prometheus API
	- This endpoint generates the full content of the Prometheus configuration file (`prometheus.yml`) in YAML format. This includes `global`, `storage`, `alerting`, `rule_files`, and scrape job definitions for supported [IBM Storage Scale PrometheusExporter endpoints](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/source/prometheus_endpoints.json), based on available cluster configuration data.
	- **NOTE:** You must have installed the PyYAML Python package on the host running the IBM Storage Scale bridge for Grafana before starting it.
	- Further information can be found in the articles [Prometheus configuration structure](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Prometheus-configuration-structure) and [Generate prometheus.yml for a single system](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-config.yml-flile-content-using-grafana-bridge).

### Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `job_suffix` | String (`^[A-Za-z0-9_.:-]{1,64}$`) | *(empty)* | Appends a literal suffix to every bridge-generated `job_name`. |
| `internal_metrics` | Boolean (`true` \| `false`) | `false` | When `true`, adds scrape jobs for `/http_metrics` and `/internal_stats` (scraped every 60 s). The `/http_metrics` job uses `window=60`. |
| `target` | Host or Host:Port | *(auto-detected)* | Overrides the scrape target host or `host:port` in `static_configs`. |

## Prometheus API
 
Example output:
```console
# curl -v "http://9.1XX.XXX.254:9250/prometheus.yml?target=9.1XX.XXX.254" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
*   Trying 9.1XX.XXX.254:9250...
* Connected to 9.1XX.XXX.254 (9.1XX.XXX.254) port 9250 (#0)
* Server auth using Basic with user 'scale_admin'
> GET /prometheus.yml?target=9.1XX.XXX.254 HTTP/1.1
> Host: 9.1XX.XXX.254:9250
> Authorization: Basic c2NhbGVfYWRtaW46VFhsV1pYSjVVM1J5YjI1blVHRnpjM2N3Y21RaENnPT0=
> User-Agent: curl/7.76.1
> Accept: */*
>
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< Content-Type: text/plain;charset=utf-8
< Server: CherryPy/18.9.0
< Date: Fri, 31 May 2024 10:55:13 GMT
< Allow: GET, HEAD, OPTIONS, TOPO
< Content-Length: 5317
<
global:
  evaluation_interval: 15s
  query_log_file: /var/log/prometheus/query.log
  scrape_interval: 15s
storage:
  tsdb:
    out_of_order_time_window: 2d
alerting:
  alertmanagers:
  - static_configs:
    - targets: null
rule_files: null
scrape_configs:
- job_name: prometheus
  static_configs:
  - targets:
    - localhost:9090
- basic_auth:
    password: TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
    username: scale_admin
  honor_timestamps: true
  job_name: GPFSFilesystem
  metrics_path: /metrics_gpfs_filesystem
  scheme: http
  scrape_interval: 10s
  static_configs:
  - targets:
    - 9.1XX.XXX.254:9250
- basic_auth:
    password: TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
    username: scale_admin
  honor_timestamps: true
  job_name: GPFSNSDDisk
  metrics_path: /metrics_gpfs_nsddisk
  scheme: http
  scrape_interval: 10s
  static_configs:
  - targets:
    - 9.1XX.XXX.254:9250
- basic_auth:
    password: TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
    username: scale_admin
  honor_timestamps: true
  job_name: GPFSVFSX
  metrics_path: /metrics_gpfs_vfsx
  scheme: http
  scrape_interval: 10s
  static_configs:
  - targets:
    - 9.1XX.XXX.254:9250
...

```

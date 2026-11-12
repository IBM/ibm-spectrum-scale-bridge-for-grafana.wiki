When monitoring **multiple IBM Storage Scale clusters** (e.g., storage cluster + client/compute clusters, or multi-site deployments), or when integrating IBM Storage Scale metrics into an **existing enterprise Prometheus server**, you should not overwrite the central `prometheus.yml` configuration file.

Instead, use the Grafana Bridge **`GET /scrape_configs.yml`** endpoint combined with the Prometheus **`scrape_config_files`** feature (available in Prometheus 2.43 and later).

---

## Why Use `/scrape_configs.yml` Instead of `/prometheus.yml`?

| Feature | `GET /prometheus.yml` | `GET /scrape_configs.yml` |
|---|---|---|
| **Intended Use** | Single cluster with dedicated Prometheus instance | Multiple clusters or existing Prometheus infrastructure |
| **Output Content** | Complete standalone `prometheus.yml` (`global`, `storage`, `alerting`, `rule_files`, `scrape_configs`) | Modular YAML containing **only** `scrape_configs` |
| **Job Name Clashes** | Can collide if multiple bridges use default job names | Solved using `?job_suffix=<suffix>` per cluster |
| **Prometheus Integration** | Replaces the whole configuration file | Placed into `/etc/prometheus/scrape_configs/*.yml` and loaded via `scrape_config_files` |

---

## The `/scrape_configs.yml` Endpoint

The `/scrape_configs.yml` endpoint generates a YAML snippet containing only the `scrape_configs` list corresponding to active Storage Scale sensors and optional bridge telemetry.

### Query Parameters

| Parameter | Type / Pattern | Default | Description |
|---|---|---|---|
| `job_suffix` | String (`^[A-Za-z0-9_.:-]{1,64}$`) | *(empty)* | Appends a unique suffix to every generated job name (e.g., `GPFSFilesystem_clusterA`, `GPFSNSDDisk_clusterA`). **Essential when monitoring multiple clusters to avoid job name collisions.** When the bridge runs HTTPS, this also scopes the `cert_file`/`key_file` paths into a per-suffix subdirectory — see [TLS certificates](#tls-certificates-in-a-multi-cluster-setup) below. |
| `internal_metrics` | Boolean (`true` \| `false`) | `false` | When `true`, adds scrape jobs for the bridge's internal telemetry: `GrafanaBridgeHttpMetrics<suffix>` (`/http_metrics`) and `GrafanaBridgeInternalStats<suffix>` (`/internal_stats`), scraped every 60 s. The `/http_metrics` job passes `params: window: ['60']`, so each scrape returns only the samples of the last 60 s. |
| `target` | Host or Host:Port | *(auto-detected)* | Overrides the scrape target address in `static_configs`. **Required when running the bridge inside a container (Podman/Docker)** to replace the internal container IP with the reachable host IP/FQDN. |
| `path` | Absolute filesystem path | *(empty)* | Writes the generated scrape config YAML directly to a file or directory on the **bridge host** filesystem. When the bridge runs HTTPS, the TLS cert and key are also copied to the same directory (or a per-suffix subdirectory when `job_suffix` is set). Use for [co-located deployments](#co-located-prometheus-bridge-and-prometheus-on-the-same-host); for a remote Prometheus host use [`/tls_certs`](#distributing-tls-certs-to-a-remote-prometheus-host). |

---

## Step-by-Step Multi-System Configuration

### Step 1: Configure Central `prometheus.yml`

On your Prometheus server, edit `/etc/prometheus/prometheus.yml` to include `scrape_config_files` and `out_of_order_time_window`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

storage:
  tsdb:
    out_of_order_time_window: 2d   # Required for historical/internal metrics

scrape_configs:
  # Central Prometheus self-monitoring
  - job_name: prometheus
    static_configs:
      - targets:
          - localhost:9090

# Include modular scrape configuration files for all Storage Scale clusters
scrape_config_files:
  - /etc/prometheus/scrape_configs/*.yml
```

Create the directory for external scrape configurations:

```bash
mkdir -p /etc/prometheus/scrape_configs
```

---

### Step 2: Fetch Scrape Configurations from Each Cluster

For each IBM Storage Scale cluster, fetch its scrape configuration using `curl` with a unique `job_suffix`.

#### HTTP bridges

```bash
# Cluster A (Storage Cluster)
curl -sf "http://10.0.100.11:9250/scrape_configs.yml?job_suffix=_clusterA&internal_metrics=true" \
     -u scale_admin:PasswordA! \
     -o /etc/prometheus/scrape_configs/scale_clusterA.yml.tmp \
  && mv /etc/prometheus/scrape_configs/scale_clusterA.yml.tmp \
        /etc/prometheus/scrape_configs/scale_clusterA.yml

# Cluster B (Client Cluster)
curl -sf "http://10.0.200.22:9250/scrape_configs.yml?job_suffix=_clusterB&internal_metrics=true" \
     -u scale_admin:PasswordB! \
     -o /etc/prometheus/scrape_configs/scale_clusterB.yml.tmp \
  && mv /etc/prometheus/scrape_configs/scale_clusterB.yml.tmp \
        /etc/prometheus/scrape_configs/scale_clusterB.yml
```

#### HTTPS bridges

When the bridge uses HTTPS, you must also distribute its TLS cert and key to the Prometheus host **before** fetching the scrape config. See [Distributing TLS certs to a remote Prometheus host](#distributing-tls-certs-to-a-remote-prometheus-host).

> **Containerized Bridges (Podman / Docker):**
> If a bridge runs inside a container with published ports, add `&target=<container-host-ip>` to the curl request so Prometheus scrapes the reachable container host IP rather than the internal container virtual IP:
> ```bash
> curl -sf "http://10.0.100.11:9250/scrape_configs.yml?target=10.0.100.11&job_suffix=_clusterA&internal_metrics=true" \
>      -u scale_admin:PasswordA! \
>      -o /etc/prometheus/scrape_configs/scale_clusterA.yml.tmp \
>   && mv /etc/prometheus/scrape_configs/scale_clusterA.yml.tmp \
>         /etc/prometheus/scrape_configs/scale_clusterA.yml
> ```

> **Tip – Atomic File Replacement:**
> Notice the use of `.tmp` and `mv`. The atomic `mv` operation prevents Prometheus from reading a partially downloaded or incomplete configuration file during a scrape reload.

---

### Step 3: Validate and Reload Prometheus

Validate the combined configuration with `promtool` and reload Prometheus without restarting:

```bash
promtool check config /etc/prometheus/prometheus.yml \
  && curl -sf -XPOST http://localhost:9090/-/reload
```

---

## TLS Certificates in a Multi-Cluster Setup

When a bridge runs over HTTPS, the generated scrape config contains a `tls_config` block that tells Prometheus which cert and key to use when connecting to that bridge:

```yaml
tls_config:
  cert_file: /etc/bridge_ssl/certs/clusterB/cert.pem
  key_file:  /etc/bridge_ssl/certs/clusterB/privkey.pem
  insecure_skip_verify: true
```

Because each bridge has its own certificate, the file paths **must differ per cluster** — otherwise copying one cluster's cert would overwrite another's. The bridge handles this automatically: when `job_suffix` is set, the generated paths are placed in a per-suffix subdirectory (the leading `_` or `.` of the suffix is stripped to form the directory name):

| `job_suffix` | Generated `cert_file` path |
|---|---|
| *(none)* | `/etc/bridge_ssl/certs/cert.pem` |
| `_clusterA` | `/etc/bridge_ssl/certs/clusterA/cert.pem` |
| `_clusterB` | `/etc/bridge_ssl/certs/clusterB/cert.pem` |

Those files must exist on the **Prometheus host** before Prometheus can load the scrape config.

---

## Distributing TLS Certs to a Remote Prometheus Host

The **`GET /tls_certs`** endpoint serves the bridge's cert and key as a `.tar.gz` archive whose layout matches exactly the paths generated in the scrape config.

| `job_suffix` | Archive contents |
|---|---|
| *(none)* | `cert.pem`, `privkey.pem` |
| `_clusterB` | `clusterB/cert.pem`, `clusterB/privkey.pem` |

Extract into `/etc/bridge_ssl/certs/` on the Prometheus host and the files land at the paths the scrape config already references.

> **Note:** The target directory must exist before extraction. `tar` creates subdirectories inside it but will not create the root itself.

### Complete HTTPS workflow on the Prometheus host

**Once (or when a bridge certificate rotates):**

```bash
# Create the cert store root if it does not yet exist
mkdir -p /etc/bridge_ssl/certs/

# Download and extract the cert archive for Cluster B
curl -sf "https://10.0.200.11:9250/tls_certs?job_suffix=_clusterB" \
  -k -u scale_admin:PasswordB! \
  | tar -xz -C /etc/bridge_ssl/certs/

# Verify
ls -l /etc/bridge_ssl/certs/clusterB/
# → cert.pem  privkey.pem
```

**On every config refresh (cron / systemd timer):**

```bash
curl -sf "https://10.0.200.11:9250/scrape_configs.yml?job_suffix=_clusterB&internal_metrics=true" \
  -k -u scale_admin:PasswordB! \
  -o /etc/prometheus/scrape_configs/scale_clusterB.yml.tmp \
  && mv /etc/prometheus/scrape_configs/scale_clusterB.yml.tmp \
        /etc/prometheus/scrape_configs/scale_clusterB.yml \
  && promtool check config /etc/prometheus/prometheus.yml \
  && curl -sf -XPOST http://localhost:9090/-/reload
```

---

## Co-located Prometheus (Bridge and Prometheus on the Same Host)

When Prometheus runs on the **same machine as the bridge**, the `path` parameter is a simpler alternative: a single request writes the scrape config **and** copies the certs to the local filesystem — no separate `/tls_certs` step needed.

```bash
curl -sf "https://localhost:9250/scrape_configs.yml?job_suffix=_clusterB&path=/etc/prometheus/scrape_configs" \
  -k -u scale_admin:PasswordB! \
  && promtool check config /etc/prometheus/prometheus.yml \
  && curl -sf -XPOST http://localhost:9090/-/reload
```

This writes three files on the bridge/Prometheus host:
- `/etc/prometheus/scrape_configs/scrape_configs.yml`
- `/etc/prometheus/scrape_configs/clusterB/cert.pem`
- `/etc/prometheus/scrape_configs/clusterB/privkey.pem`

---

## Example Generated Scrape File (HTTPS, `scale_clusterB.yml`)

```yaml
# Generated by IBM Storage Scale bridge for Grafana.
# Do not edit, changes will be lost on the next update.
# Reference this file in prometheus.yml under scrape_config_files.
scrape_configs:
- basic_auth:
    password: PasswordB!
    username: scale_admin
  honor_timestamps: true
  job_name: GPFSFilesystem_clusterB
  metrics_path: /metrics_gpfs_filesystem
  scheme: https
  scrape_interval: 10s
  static_configs:
  - targets:
    - 10.0.200.11:9250
  tls_config:
    cert_file: /etc/bridge_ssl/certs/clusterB/cert.pem
    insecure_skip_verify: true
    key_file: /etc/bridge_ssl/certs/clusterB/privkey.pem

- basic_auth:
    password: PasswordB!
    username: scale_admin
  honor_timestamps: true
  job_name: GPFSNode_clusterB
  metrics_path: /metrics_gpfs_node
  scheme: https
  scrape_interval: 10s
  static_configs:
  - targets:
    - 10.0.200.11:9250
  tls_config:
    cert_file: /etc/bridge_ssl/certs/clusterB/cert.pem
    insecure_skip_verify: true
    key_file: /etc/bridge_ssl/certs/clusterB/privkey.pem
```

---

## Automating Updates (Cron / Systemd Timer)

When cluster sensors change (e.g. new sensors activated or sensor periods altered), the scrape configurations can be refreshed automatically via a cron job or systemd timer.

### Example Cron Job (`/etc/cron.d/update_scale_scrape_configs`):

```bash
# Refresh scrape configurations daily at 02:00
0 2 * * * root /usr/local/bin/refresh_scale_scrape_configs.sh >/var/log/refresh_scale_scrape.log 2>&1
```

### Script (`/usr/local/bin/refresh_scale_scrape_configs.sh`):

```bash
#!/bin/bash
set -euo pipefail

CONFIG_DIR="/etc/prometheus/scrape_configs"
mkdir -p "$CONFIG_DIR"

# Cluster A (HTTP bridge)
curl -sf "http://10.0.100.11:9250/scrape_configs.yml?job_suffix=_clusterA&internal_metrics=true" \
     -u scale_admin:PasswordA! \
     -o "$CONFIG_DIR/scale_clusterA.yml.tmp"
mv "$CONFIG_DIR/scale_clusterA.yml.tmp" "$CONFIG_DIR/scale_clusterA.yml"

# Cluster B (HTTPS bridge — certs already installed via /tls_certs)
curl -sf "https://10.0.200.11:9250/scrape_configs.yml?job_suffix=_clusterB&internal_metrics=true" \
     -k -u scale_admin:PasswordB! \
     -o "$CONFIG_DIR/scale_clusterB.yml.tmp"
mv "$CONFIG_DIR/scale_clusterB.yml.tmp" "$CONFIG_DIR/scale_clusterB.yml"

# Validate and reload
promtool check config /etc/prometheus/prometheus.yml
curl -sf -XPOST http://localhost:9090/-/reload
echo "Scrape configurations updated successfully at $(date)"
```

---

## Related Documentation

- [Prometheus configuration structure](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Prometheus-configuration-structure)
- [Generate prometheus.yml for a single system](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-config.yml-flile-content-using-grafana-bridge)
- [HTTP REST API endpoint: /scrape_configs.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-scrape_configs.yml)
- [HTTP REST API endpoint: /tls_certs](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-tls_certs)
- [HTTP REST API endpoint: /prometheus.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-prometheus.yml)

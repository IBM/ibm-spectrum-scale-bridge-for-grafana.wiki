This guide describes the **provider-side** model, where Prometheus and Grafana run on the storage cluster side. Full accessibility of the performance data on both the storage cluster and the client clusters is a prerequisite for this monitoring scenario. If a tenant wants to run their own stack and see only the tenant-related ESS metrics, see [Monitor the tenant view of an ESS from a client cluster](Monitor-the-tenant-view-of-an-ESS-from-a-client-cluster). For a comparison of both models, see [Exposing IBM Storage Scale metrics to Prometheus and Grafana: multiple clusters and multitenancy](Exposing-IBM-Storage-Scale-metrics-to-Prometheus-and-Grafana-multiple-clusters-and-multitenancy).

---

## Step 1 - Set Up Grafana Bridge on Both Clusters

Grafana Bridge must be installed, configured, and running on **both** the storage cluster and the client cluster. **Install the bridge only on a pmcollector node** of each cluster - the bridge reads performance data collected by the pmcollector daemon.

Please follow the instructions in the [Setup the grafana bridge on a classic IBM Storage Scale cluster](Setup-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-classic-IBM-Spectrum-Scale-devices) document.

Key configuration files on every node where the bridge is installed:

| File | Purpose |
|------|---------|
| `/etc/grafanabridge/config.ini` | Bridge configuration (ports, authentication, logs, ...) |
| `/etc/systemd/system/grafana-bridge.service` | systemd unit that manages the bridge process |

---

## Step 2 - Setup Grafana

Refer to the official [Grafana installation guide](https://grafana.com/docs/grafana/latest/setup-grafana/installation/)

Verify Grafana is running:

```bash
curl http://127.0.0.1:3000/api/health
```

---

## Step 3 - Setup Prometheus

Refer to the official [Prometheus installation guide](https://prometheus.io/docs/prometheus/latest/installation/)

### Common YAML parsing error

If `promtool` reports:

```
FAILED: parsing YAML file /tmp/prometheus.yml: yaml: unmarshal errors:
  line 281: cannot unmarshal !!seq into config.plain
```

The `storage.tsdb` block uses list syntax instead of map syntax. Fix it:

```yaml
# Wrong - list syntax
storage:
  tsdb:
    - out_of_order_time_window: 2d

# Correct - map syntax
storage:
  tsdb:
    out_of_order_time_window: 2d
```

Validate after editing:

```bash
promtool check config /etc/prometheus/prometheus.yml
# SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax
```

---

## Step 4 - Open Firewall Ports

Open firewall port **3000** (Grafana) & **9090** (Prometheus) on storage cluster unidirectional.
Firewall port **9250** on both storage & all client clusters.

---

## Step 5 - Configure Prometheus to Scrape Both Clusters

Prometheus natively supports loading scrape configs from separate files via [`scrape_config_files`](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#scrape_config_files)

### 5.1 Fetch each cluster's scrape config

The bridge returns a modular Prometheus scrape configuration. To fetch, configure, and automatically merge scrape configs for multiple clusters, follow the step-by-step instructions in [Generate Prometheus scrape configs for multiple systems](Generate-Prometheus-scrape-configs-for-multiple-systems).

### 5.2 Validate and reload

```bash
promtool check config /etc/prometheus/prometheus.yml && systemctl restart prometheus
```

---

## Step 6 - Verify Endpoints and Metrics Collection

### Bridge endpoints

Check the following endpoints on both clusters:

```bash
# Storage bridge
curl -k https://<storage_cluster_ip>:9250/exporter_metrics_endpoints
curl -s -k https://<storage_cluster_ip>:9250/metadata/sensorsconfig

# Client bridge
curl -k https://<client_cluster_ip>:9250/exporter_metrics_endpoints
curl -s -k https://<client_cluster_ip>:9250/metadata/sensorsconfig
```

> **Note:** Open the Grafana UI at `http://<storage_cluster_ip>:3000`, add your Prometheus datasource pointing to `http://<prometheus_host_ip>:9090` and start building dashboards to see all the storage and client metrics in a same dashboard. 
This guide walks through end-to-end setup of the IBM Storage Scale Bridge for Grafana with Prometheus in a multi-tenant environment - where a **storage cluster** and one or more **client clusters** expose metrics independently and Prometheus on the storage node scrapes and merges both.

---

## Overview

```
 Client Cluster                      Storage Cluster
 ┌─────────────────────────┐        ┌────────────────────────────────┐
 │  gpfs.grafana-bridge    │        │  gpfs.grafana-bridge           │
 │  port: 9251             │◄──────►│  port: 9250                    │
 └────────────┬────────────┘        │                                │
              │ /prometheus.yml     │  Prometheus (port 9090)        │
              │                     │  Grafana    (port 3000)        │
              └────────────────────►│                                │
                                    └────────────────────────────────┘
```

A single Prometheus instance on the storage cluster scrapes both the storage bridge and the client bridge. Grafana reads from that single Prometheus datasource and uses the `clusterName` label to distinguish metric origins.

---

## Step 1 - Set Up Grafana Bridge on Both Clusters

Grafana Bridge must be installed, configured, and running on **both** the storage cluster and the client cluster.

For RPM installation - `yum install gpfs.grafana-bridge`
For Ansible toolkit installation - [Install Grafana Bridge with installation toolkit](https://www.ibm.com/docs/en/storage-scale/6.0.1?topic=examples-installing-storage-scale-bridge-grafana-installation-toolkit)
For manual installation - [Setup the grafana bridge on a classic IBM Storage Scale cluster](Setup-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-classic-IBM-Spectrum-Scale-devices)

- We can use a **different Prometheus port** on each cluster to avoid conflicts (e.g. `9250` on storage, `9251` on client)

---

## Step 2 - Install Grafana on the Storage Cluster

Download [`grafana.sh`](scripts/grafana.sh) from this wiki repository and run it:

```bash
curl -O https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/wiki/scripts/grafana.sh
chmod +x grafana.sh
./grafana.sh
```

The script prompts for a Grafana version (default `12.0.0`) and port (default `3000`), detects the OS (RHEL/CentOS/Fedora, Ubuntu/Debian, SLES), installs the package, updates `grafana.ini`, opens the firewall port, and enables the systemd service.

Verify Grafana is running:

```bash
curl http://127.0.0.1:3000/api/health
```

---

## Step 3 - Install Prometheus on the Storage Cluster

Download [`prometheus.sh`](scripts/prometheus.sh) from this wiki repository and run it:

```bash
curl -O https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/wiki/scripts/prometheus.sh
chmod +x prometheus.sh
./prometheus.sh
```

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

## Step 4 - Open Firewall on the Storage Cluster

Open firewall port 3000 (Grafana) & 9090 (Prometheus) on storage cluster

```bash
systemctl unmask firewalld
systemctl start  firewalld
systemctl enable firewalld

firewall-cmd --add-port=3000/tcp --permanent   # Grafana
firewall-cmd --add-port=9090/tcp --permanent   # Prometheus
firewall-cmd --reload

firewall-cmd --list-all
```

---

## Step 5 - Fetch and Merge Prometheus Configurations

Each bridge instance exposes a ready-made Prometheus scrape configuration at `/prometheus.yml`. Fetch both, then merge them into a single `prometheus.yml` using the script below.

### 5.1 Fetch each cluster's scrape config

```bash
# Storage cluster bridge
curl -k https://<storage_cluster_ip>:9250/prometheus.yml -o /tmp/prom_storage.yml

# Client cluster bridge
curl -k https://<client_cluster_ip>:9251/prometheus.yml -o /tmp/prom_client.yml
```

### 5.2 Run the merge script

Download [`merge_prometheus_configs.py`](scripts/merge_prometheus_configs.py) from this wiki repository:

```bash
curl -O https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/wiki/scripts/merge_prometheus_configs.py
chmod +x merge_prometheus_configs.py
```

Run it (all flags are optional - defaults match the standard layout):

```bash
python3 merge_prometheus_configs.py \
  --storage-yml          /tmp/prom_storage.yml \
  --client-yml           /tmp/prom_client.yml \
  --output               /etc/prometheus/prometheus.yml \
  --storage-cluster-name storage-cluster \
  --client-cluster-name  client-cluster
```

Validate and reload:

```bash
promtool check config /etc/prometheus/prometheus.yml && systemctl restart prometheus
```

---

## Step 6 - Verify Endpoints and Metrics Collection

### Bridge endpoints

```bash
# Storage bridge
curl -k https://<storage_cluster_ip>:9250/endpoints
curl -k https://<storage_cluster_ip>:9250/metadata/time

# Client bridge
curl -k https://<client_cluster_ip>:9251/endpoints
curl -s -k https://<client_cluster_ip>:9251/metadata/sensormetrics | python3 -m json.tool
```

> **Note:** Open the Grafana UI at `http://<storage_cluster_ip>:3000`, add your Prometheus datasource pointing to `http://<storage_cluster_ip>:9090` and start building dashboards to see all the storage and client metrics in a same dashboard. Use the `clusterName` label in PromQL to filter by cluster:
> ```promql
> gpfs_health_status{clusterName="storage-cluster"}
> gpfs_health_status{clusterName="client-cluster"}
> ```

---

## See Also

- [Setup the IBM Spectrum Scale Performance Monitoring Bridge for classic devices](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-classic-IBM-Spectrum-Scale-devices)
- [Setup Prometheus](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Prometheus)
- [Setup Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Grafana)
- [Configuring a performance monitoring API key](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configuring-a-performance-monitoring-API-key-for-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge)
- [How to setup HTTPS(SSL) connection](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-HTTPS%28SSL%29-connection-for-the-IBM-Spectrum-Scale-bridge-for-Grafana)
- [Generate Prometheus config.yml using grafana-bridge](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-config.yml-flile-content-using-grafana-bridge)
- [Monitor multiple clusters](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-Grafana-instance-to-monitor-multiple-IBM-Storage-Scale-clusters-running-in-a-cloud-or-mixed-environment)

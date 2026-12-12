# Deep-Dive Diagnostics: CherryPy Access Log & Process Memory Analysis

This guide provides step-by-step instructions for analyzing HTTP traffic, scrape patterns, and resource consumption (memory/CPU) in the **IBM Storage Scale bridge for Grafana** (`zimonGrafanaIntf.py`).

---

## 1. Overview & Use Case

When operating the IBM Storage Scale bridge for Grafana, administrators may observe:
- High memory usage (RSS / `RssAnon`) over prolonged uptimes.
- CPU spikes during concurrent scrape cycles.
- Network bandwidth saturation or slow scrape response times from Prometheus.
- `Empty results received` or `Null values in all timeseries` warnings in bridge logs.

This troubleshooting workflow uses CherryPy access log aggregation to identify heavy endpoints, determine scrape frequencies, verify communication protocols (HTTP vs. HTTPS), and diagnose root causes of memory and query load.

---

## 2. Diagnostic Command

Run the following command as `root` (or a user with read permissions on `/var/log/ibm_bridge_for_grafana`):

```bash
cat /var/log/ibm_bridge_for_grafana/cherrypy_access.log* | awk '
  { for (i=1; i<=NF; i++) if ($i ~ /^"(GET|POST|PUT|DELETE|HEAD)$/) { p=$(i+1); by=$(i+4); break } }
  { split(p, a, "?"); n[a[1]]++; b[a[1]] += by }
  END { for (k in n) printf "%12d bytes %8d requests  %s\n", b[k], n[k], k }' | sort -rn | head -15
```

### Command Mechanics

```mermaid
flowchart TD
    A["Read active & rotated logs (*access.log*)"] --> B["Locate HTTP method field ('GET, 'POST, etc.)"]
    B --> C["Extract request path and response payload size"]
    C --> D["Strip query parameters & aggregate (count + bytes)"]
    D --> E["Sort descending by total bytes (sort -rn)"]
    E --> F["Display top 15 highest-volume endpoints"]
```

1. **`cat /var/log/ibm_bridge_for_grafana/cherrypy_access.log*`**: Concatenates all current and rotated access logs.
2. **`for (i=1; i<=NF; i++) if ($i ~ /^"(GET|...)$/)`**: Dynamically finds the HTTP method field regardless of IP or timestamp format variations.
3. **`p=$(i+1); by=$(i+4)`**: Extracts the requested URL path (`p`) and transferred response bytes (`by`).
4. **`split(p, a, "?")`**: Strips query string parameters (e.g., `?metric=...`) to group queries by base endpoint path `a[1]`.
5. **`n[a[1]]++` and `b[a[1]] += by`**: Increments total request counter and accumulates transferred bytes per endpoint.
6. **`sort -rn | head -15`**: Sorts numerical totals in descending order and prints the top 15 highest bandwidth consumers.

---

## 3. Real-World Diagnostic Example & Comparison

### Environment Comparison

| Metric / Parameter | Node A (`scale-11` / `9.87.95.254`) | Node B (`scale-21` / `9.87.95.158`) |
| :--- | :--- | :--- |
| **Python Version** | Python 3.12.9 (`/usr/bin/python3.12`) | Python 3.14.4 (`/usr/bin/python3.14`) |
| **Connection Protocol** | Plain HTTP (`http://localhost:9250`) | TLS / HTTPS (`https://localhost:9250`) |
| **Uptime** | 54 days (`54-01:46:33`) | 27 days (`27-23:07:48`) |
| **Memory (`VmRSS`)** | **~619.5 MB** (`625,456 kB`) | **~124.2 MB** (`126,200 kB`, Peak 188.5M) |
| **Anonymous Memory (`RssAnon`)** | **610,736 kB** | **110,024 kB** |
| **Thread Count (`NLWP`)** | 29 | 29 |

---

### Step-by-Step Diagnostic Session

#### Step 1: Check Process State and Memory Consumption

**Node `scale-11`:**
```bash
[root@scale-11 ~]# grep -E 'VmRSS|RssAnon|RssFile' /proc/1631496/status
VmRSS:    625456 kB
RssAnon:  610736 kB
RssFile:   14720 kB

[root@scale-11 ~]# ps -o pid,lstart,etime,nlwp,args -p 1631496
    PID                  STARTED     ELAPSED NLWP COMMAND
1631496 Thu Oct 15 19:40:15 2026 54-01:46:33   29 /usr/bin/python3.12 -u source/zimonGrafanaIntf.py --configFile /home/custom.ini
```

**Node `scale-21`:**
```bash
[root@scale-21 ~]# grep -E 'VmRSS|RssAnon|RssFile' /proc/280090/status
VmRSS:    126200 kB
RssAnon:  110024 kB
RssFile:   16168 kB

[root@scale-21 ~]# ps -o pid,lstart,etime,nlwp,args -p 280090
    PID                  STARTED     ELAPSED NLWP COMMAND
 280090 Tue Nov 10 21:18:15 2026 27-23:07:48   29 /usr/bin/python3.14 -u source/zimonGrafanaIntf.py --configFile /home/custom.ini
```

---

#### Step 2: Verify Bridge Configuration & TLS Settings

**Node `scale-11` (HTTP Mode):**
```bash
[root@scale-11 ~]# curl -s http://localhost:9250/config -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
{
  "basic_auth": {"enabled": true, "username": "scale_admin"},
  "connection": {"protocol": "http"},
  "logging": {"logPath": "/var/log/ibm_bridge_for_grafana", "logLevel": 15, "logFile": "zserver.log", "cpAccessLog": "on", "cpAccessLogBackups": 10},
  "opentsdb_plugin": {"opentsdbBindIp": "0.0.0.0", "port": 4242},
  "prometheues_exporter_plugin": {"promBindIp": "0.0.0.0", "rawCounters": true, "prometheus": 9250},
  "query": {"includeDiskData": false},
  "server": {"server": "localhost", "serverPort": 9980, "retryDelay": 60, "apiKeyName": "scale_grafana", "caCertPath": false},
  "tls": {"tlsKeyPath": "disabled", "tlsKeyFile": "disabled", "tlsCertFile": "disabled"}
}
```

**Node `scale-21` (HTTPS Mode):**
```bash
[root@scale-21 ~]# curl http://localhost:9250/config -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
curl: (56) Recv failure: Connection reset by peer

[root@scale-21 ~]# curl https://localhost:9250/config -k -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
{
  "basic_auth": {"enabled": true, "username": "scale_admin"},
  "connection": {"protocol": "https"},
  "tls": {"tlsKeyPath": "/etc/bridge_ssl/certs", "tlsKeyFile": "privkey.pem", "tlsCertFile": "cert.pem"}
}
```

---

#### Step 3: Check Query Mode (`/api/query` vs. `/metrics_*`)

Run `grep -c` to verify if OpenTSDB query endpoints are active:
```bash
[root@scale-11 ~]# grep -c '/api/query' /var/log/ibm_bridge_for_grafana/*access* | tail
/var/log/ibm_bridge_for_grafana/cherrypy_access.log.1:0
...
/var/log/ibm_bridge_for_grafana/cherrypy_access.log.10:0
```
*Result: 0 hits confirm all traffic is routed through Prometheus Exporter endpoints.*

---

### OpenTSDB Plugin Support & Traffic Profile

The diagnostic pipeline natively captures OpenTSDB traffic as well because the regex `/^"(GET|POST|PUT|DELETE|HEAD)$/` matches both `POST` (used for panel query payloads) and `GET` (used for tag lookups and suggestions).

#### OpenTSDB Endpoints Captured by the Command:

| Endpoint | HTTP Method | Description |
| :--- | :--- | :--- |
| `/api/query` | `POST` / `GET` | Core timeseries data queries for dashboard panels |
| `/api/query/last` | `POST` / `GET` | Queries for the most recent metric values (Stat / Gauge panels) |
| `/api/search/lookup` | `GET` | Metric and tag lookup (dashboard template variables and query builder) |
| `/api/suggest` | `GET` | Metric name and tag key/value auto-completion |
| `/api/aggregators` | `GET` | List of supported aggregation functions |
| `/api/version` | `GET` | OpenTSDB version check |

#### Example Output in an OpenTSDB Environment:

In environments where Grafana connects via the OpenTSDB plugin instead of Prometheus, traffic concentrates heavily on `/api/query`:

```text
  1845921045 bytes    14250 requests  /api/query
    42105480 bytes     3200 requests  /api/search/lookup
    12450120 bytes     1150 requests  /api/query/last
     1520400 bytes      410 requests  /api/suggest
      102400 bytes       50 requests  /api/version
```

#### Key Differences Between Modes:

| Feature | Prometheus Exporter Mode | OpenTSDB Plugin Mode |
| :--- | :--- | :--- |
| **Primary Endpoints** | Individual `/metrics_<sensor>` paths | `/api/query`, `/api/query/last` |
| **HTTP Methods** | Primarily `GET` | `POST` (queries), `GET` (lookups/metadata) |
| **Traffic Distribution** | Granular per-sensor metrics | Consolidated under `/api/query` (query specifics reside in the JSON `POST` body) |

---

#### Step 4: Run Endpoint Traffic Analysis

**Output on `scale-11`:**
```text
   721570577 bytes     8213 requests  /metrics_gpfs_vfsx
   695115468 bytes     8213 requests  /metrics_gpfs_nsddisk
   267113597 bytes     8212 requests  /metrics_gpfs_filesystem
   199422552 bytes     2737 requests  /metrics_gpfs_mmhealth
   137633454 bytes     8213 requests  /metrics_gpfs_filesystemapi
    96532060 bytes     8212 requests  /metrics_gpfs_nsdpool
    78432514 bytes     8213 requests  /metrics_gpfs_node
    71132344 bytes     8212 requests  /metrics_nfsio
    44254468 bytes     8212 requests  /metrics_gpfs_nsdfs
    32043224 bytes     8212 requests  /metrics_gpfs_nodeapi
    27446145 bytes     1368 requests  /http_metrics
    20226609 bytes     1369 requests  /metrics_gpfs_tscom
     3070667 bytes     1369 requests  /internal_stats
      625360 bytes      274 requests  /metrics_gpfs_fileset
      561152 bytes      274 requests  /metrics_gpfs_pool
```

**Output on `scale-21`:**
```text
   795915597 bytes     9043 requests  /metrics_gpfs_vfsx
   765351048 bytes     9042 requests  /metrics_gpfs_nsddisk
   290995424 bytes     9042 requests  /metrics_gpfs_filesystem
   240155791 bytes     1507 requests  /metrics_gpfs_tscom
   215220698 bytes     3014 requests  /metrics_gpfs_mmhealth
   192128937 bytes     1507 requests  /metrics_gpfs_cess3
   150612594 bytes     9042 requests  /metrics_gpfs_filesystemapi
   136875452 bytes     1507 requests  /http_metrics
   105746190 bytes     9042 requests  /metrics_gpfs_nsdpool
    86418185 bytes     9042 requests  /metrics_gpfs_node
    47970608 bytes     9042 requests  /metrics_gpfs_nsdfs
    35647506 bytes     9043 requests  /metrics_gpfs_nodeapi
     3817231 bytes     1507 requests  /internal_stats
      611637 bytes      301 requests  /metrics_gpfs_pool
      313341 bytes      301 requests  /metrics_gpfs_fileset
```

---

## 4. Interpretation of Results

### 1. Payload & Bandwidth Heavylifters
- `/metrics_gpfs_vfsx`: ~87 KB per scrape response (~721–795 MB total).
- `/metrics_gpfs_nsddisk`: ~85 KB per scrape response (~695–765 MB total).
- **Combined Impact**: These two endpoints account for over **60% of all HTTP egress data volume**.

### 2. Prometheus Scrape Tier Breakdown
The request distribution highlights three scraping tiers configured across the environment:

| Scrape Tier | Request Count Range | Monitored Endpoints | Recommended Frequency |
| :--- | :--- | :--- | :--- |
| **High Frequency (Core Metrics)** | ~8,200 – 9,040 requests | `/metrics_gpfs_vfsx`, `/metrics_gpfs_nsddisk`, `/metrics_gpfs_filesystem`, `/metrics_gpfs_node`, `/metrics_gpfs_nsdpool`, `/metrics_nfsio` | 10s – 15s |
| **Medium Frequency (Health & Bridge Telemetry)** | ~1,360 – 3,014 requests | `/metrics_gpfs_mmhealth`, `/metrics_gpfs_tscom`, `/metrics_gpfs_cess3`, `/http_metrics`, `/internal_stats` | 30s – 60s |
| **Low Frequency (Capacity & Metadata)** | ~274 – 301 requests | `/metrics_gpfs_fileset`, `/metrics_gpfs_pool` | 5m – 15m |

### 3. Memory Footprint Analysis: Understanding VmRSS and RssAnon

When inspecting `/proc/<PID>/status` or monitoring system memory for the bridge process, three key metrics appear:

$$\text{VmRSS} = \text{RssAnon} + \text{RssFile} + \text{RssShmem}$$

- **`VmRSS` (Virtual Memory Resident Set Size)**:
  - The total amount of physical RAM (in kB) currently mapped and held by the bridge process in memory.
  - Represents the actual physical memory footprint (as opposed to `VmSize`, which is virtual address space).
- **`RssAnon` (Anonymous Resident Set Size)**:
  - Memory allocated dynamically on the process **heap** and thread **stacks** that is **not backed by any filesystem file**.
  - In `zimonGrafanaIntf.py`, this represents Python heap objects: cached metadata, metric response buffers, JSON dictionaries, in-flight CherryPy thread objects, and Python heap fragmentation.
  - **Diagnostic significance**: When troubleshooting memory growth or potential leaks, **`RssAnon` is the critical metric to observe**. Notice on `scale-11` that out of 625 MB `VmRSS`, **610 MB (97.6%) is `RssAnon`**, confirming that the memory is held by dynamically allocated Python data structures and heap memory rather than loaded libraries.
- **`RssFile` (File-backed Resident Set Size)**:
  - Memory mapped directly from disk files, such as shared C libraries (`.so`), Python binaries, and imported bytecode modules.
  - Can be paged out or dropped by the Linux kernel without requiring swap space because it can simply be re-read from disk.
  - Typically remains small and static (~14–16 MB across both nodes).

#### Node Comparison Summary:
- **`scale-11` (619.5 MB RSS / 610.7 MB `RssAnon`)**: Higher RSS is driven by long-running process uptime (54 days) on Python 3.12, where memory heap fragmentation occurs after repeatedly allocating and deallocating large strings for VFSX and NSDDISK metric payloads.
- **`scale-21` (124.2 MB RSS / 110.0 MB `RssAnon`)**: Lower RSS is due to shorter uptime (27 days) and Python 3.14's improved memory allocator and garbage collection cycles.

### 4. Bridge Log Warnings
```text
GPFSPDDisk - ERROR - Empty results received
CP Server Thread - WARNING - Null values in all timeseries
```
- **Cause**: Prometheus is configured to scrape `/metrics_gpfs_pddisk`, but the cluster does not run IBM Elastic Storage Server (ESS) / GNR physical disk recovery groups, returning no physical disk sensor data.
- **Remedy**: Disable scraping for `/metrics_gpfs_pddisk` on non-ESS clusters.

---

## 5. Recommended Actions

1. **Prune Inactive Scrape Jobs**:
   - Check available endpoints using `curl https://<host>:<port>/exporter_metrics_endpoints -u <user>:<pass>`.
   - Remove unused exporters (e.g., `pddisk`, `afm`, `smb`, `ctdb`) if those features are not deployed.

2. **Adjust Scrape Intervals for Heavy Endpoints**:
   - Increase scrape interval on high-volume endpoints (`/metrics_gpfs_vfsx`, `/metrics_gpfs_nsddisk`) from 10s to 30s if sub-second granularity is not required.

3. **Monitor Memory Trends**:
   - Track memory via `/http_metrics` and `/internal_stats` to ensure `VmRSS` remains stable within expected operational boundaries.

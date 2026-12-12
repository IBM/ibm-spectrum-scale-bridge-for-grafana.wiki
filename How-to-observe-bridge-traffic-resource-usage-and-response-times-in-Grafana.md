# How to observe bridge traffic, resource usage, and response times in Grafana

When one or more grafana-bridge processes are running and exposing their internal metrics to Prometheus, the **[Grafana Bridge – Traffic, Resources & Response Times](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/examples/grafana_dashboards/internal_performance_observability/Grafana%20Bridge%20-%20Traffic%20Resources%20%26%20Response%20Times.json)** dashboard gives you a single place to answer questions such as:

- Is every bridge instance alive and at the expected version?
- Is memory or thread count growing over time?
- Which Grafana dashboards or OpenTSDB queries generate the heaviest perfmon load?
- How much outbound bandwidth is each bridge producing right now?

This article walks through the dashboard's tabs and panels, explains when to reach for it versus the companion comparison dashboards in the same [`internal_performance_observability`](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards/internal_performance_observability) collection, and shows how to import it.

---

## Prerequisites

The dashboard draws from two bridge endpoints that must both be enabled before any data appears:

| Setting | Endpoint | What it provides |
| :--- | :--- | :--- |
| `internal_metrics = true` | `/internal_stats` (metric prefix `grafana_bridge_internal_`) | Process health: memory, threads, request counters, bundle registry sizes |
| `http_metrics_enabled = true` | `/http_metrics` (`perfmon_response_amount`, `perfmon_response_duration`, `PrometheusExporter_metrics`) | Per-request response sizes and latencies from the perfmon backend |

A dedicated Prometheus scrape job — conventionally named `GrafanaBridgeInternalStats` — must target the `/internal_stats` endpoint on every bridge instance you want to monitor. See [How to monitor performance of the IBM Storage Scale bridge for Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-monitor-performance-of-the-IBM-Storage-Scale-bridge-for-Grafana) for the full setup instructions.

---

## What makes this dashboard different from the other two in the group

The `internal_performance_observability` folder contains three dashboards that together cover the internal health of the bridge process. The table below maps each dashboard to its specific job:

| Dashboard | Data source | Primary question answered |
| :--- | :--- | :--- |
| **Grafana Bridge – Traffic, Resources & Response Times** | `/internal_stats` + `/http_metrics` | What is the bridge doing *right now* and over time? How much memory, traffic, and response time is it consuming across all instances? |
| **Prometheus scrape jobs execution comparison over time** | `/http_metrics` (`PrometheusExporter_metrics`) | How does each collector's execution time and payload size compare to the same time window in the past (e.g. one day ago)? |
| **Single Prometheus scrape job execution comparison over time** | `/http_metrics` (`PrometheusExporter_metrics`) | For one specific scrape job and sensor, how have execution time and payload size drifted relative to a chosen time offset? |

**Key distinction:** The two comparison dashboards focus exclusively on the `PrometheusExporter_metrics` / `perfmon_response_duration` / `perfmon_response_amount` metrics exposed by `/http_metrics`, and they are designed for point-in-time, before/after comparisons.  
*This* dashboard is a live, longitudinal view across all bridge instances, covering the bridge process itself (memory, threads, restarts), aggregate HTTP traffic (request rate, response bytes), *and* per-collector response sizes and times from `/http_metrics` — all in a single place with an overview/details toggle and cross-hair cursor sync.

---

## Dashboard layout

The dashboard uses a **tabbed layout** with five tabs and a **View** variable (`overview` / `details`) that shows or hides the deeper-drill panels within each tab.

### Tab 1 — Prometheus scrape jobs overview

A quick sanity-check of the Prometheus side: how many targets are being scraped, how many are healthy, and which are the slowest or heaviest.

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Instances scraped | `count(up)` | Total number of Prometheus scrape targets (excluding `localhost`). |
| Scrape jobs up | `count(count by(job)(up == 1))` | Number of jobs with at least one live target. |
| Scrape jobs down | `count(count by(job)(up == 0))` | Number of jobs with at least one failed target — shown in red. |
| Top 5 slowest scrape jobs | `topk(5, scrape_duration_seconds)` | Horizontal bar gauge of the five slowest targets in the last scrape. |
| Top 5 jobs by samples scraped | `topk(5, scrape_samples_scraped)` | Horizontal bar gauge of the five targets that returned the most samples. |

This tab requires no bridge-specific endpoints; it works with standard Prometheus self-metrics.

---

### Tab 2 — Bridge traffic

A combined view of all monitored bridge instances.

**Overview row (always visible):**

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Bridge instances | Table | One row per remote instance (localhost excluded), showing: version, threads, requests/s, registered bundle IDs, active bundle IDs, used memory (RSS), and response bytes/s. |
| Request rate | `rate(grafana_bridge_internal_total_requests[5m])` | Current aggregate request rate (req/s). |
| Bundle IDs (registered / active) | `grafana_bridge_internal_bundle_ids_count_total` / `…active_count_total` | Registered = distinct queries seen since bridge start. Active = queries requested in the last 5 minutes. |
| Process RSS (max / avg) | `grafana_bridge_internal_process_memory_rss_mb` | Current maximum and average RSS across all selected instances. |
| Threads (max / avg) | `grafana_bridge_internal_process_cpu_threads` | Current maximum and average thread count. |

**Details row (visible when `View = details`):**

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Requests per second | `rate(grafana_bridge_internal_total_requests[5m])` | Per-instance/pid time-series of the request rate. |
| Response bytes per second | `rate(grafana_bridge_internal_total_response_bytes[5m])` | Per-instance/pid time-series of outbound bandwidth. |
| Request metrics held in memory | `grafana_bridge_internal_metrics_in_memory_count` / `…size` | Number of HTTP request records in the collector buffer (bounded by `max_history`, default 1000) and their total size in bytes. |

---

### Tab 3 — Process resources

Memory and thread health of the bridge process across all instances.

**Overview row (always visible):**

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Memory (MB) | `grafana_bridge_internal_process_memory_rss_mb` + `…rss_peak_mb` | RSS time-series (solid) with the all-time peak since process start (dashed orange). A step in the peak line marks a memory spike even if RSS has since dropped. |
| RSS % of host memory | `grafana_bridge_internal_process_memory_rss_percent` | Gauge showing current RSS as a share of total host RAM (green < 25 %, yellow < 50 %, red ≥ 50 %). |

**Details row (visible when `View = details`):**

| Panel | Metric | Description |
| :--- | :--- | :--- |
| RSS growth (MB/day) | `deriv(process_memory_rss_mb[1d]) * 86400` | Linear trend of RSS over the last 24 h in MB/day. Near zero means stable; a persistent positive value on a long-running process indicates heap accumulation. |
| Thread growth per job (threads/h) | `deriv(process_cpu_threads[1h]) * 3600` | Rate of thread-count change per hour. A hidden series in the legend table shows the actual thread count (Last / Max). |
| Process (pid) timeline per job | `grafana_bridge_internal_process_cpu_threads` | State-timeline visualisation: one coloured lane per job/pid. Each lane starts when the process starts and ends when it restarts, making restarts immediately visible. |

---

### Tab 4 — Response bytes & times

Per-collector and per-bundle-ID breakdown of perfmon backend response sizes and latencies, sourced from `/http_metrics`.

> `/http_metrics` stores only the last scrape window (default 300 s), so the values in this tab are per-request snapshots, not rates.

**Overview row (always visible):**

| Panel | Columns | Description |
| :--- | :--- | :--- |
| Response size and time per bundle ID / collector | Avg size, Max size, Avg time, Max time, Samples | Sortable table: one row per job + bundle ID + collector name, aggregated over the dashboard time range. Identifies which sensors or metric groups produce the largest or slowest perfmon queries. |

**Details row (visible when `View = details`):**

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Response size per request: Prometheus vs OpenTSDB | `perfmon_response_amount` joined to registry metrics | Average perfmon response size in bytes, split between the Prometheus exporter path and the OpenTSDB API path. |
| Perfmon response time: Prometheus vs OpenTSDB | `perfmon_response_duration` joined to registry metrics | Average time the bridge waited for the perfmon REST backend (time to first byte), split by protocol path. |
| Bridge request time: Prometheus vs OpenTSDB | `PrometheusExporter_metrics` / `OpenTsdbApi_query` | Average total handling time inside the bridge (includes perfmon wait + serialisation). |
| Recorded requests: Prometheus vs OpenTSDB | `count(perfmon_response_amount ∩ registry)` | Number of active request records per registry path, confirming whether traffic is actually flowing through each path. |
| Response size per bundle ID (top 10) | `topk(10, avg by(bundle_id)(perfmon_response_amount))` | Rolling top-10 bundle IDs by average response size. |
| Perfmon response time per bundle ID (top 10) | `topk(10, avg by(bundle_id)(perfmon_response_duration))` | Rolling top-10 bundle IDs by average backend latency. |

---

### Tab 5 — Bundle registries

Memory consumption and lifecycle of the query registries that the bridge maintains internally.

| Panel | Metric | Description |
| :--- | :--- | :--- |
| Bundle IDs by registry | `grafana_bridge_internal_opentsdb_bundle_ids_count` + `…prometheus_bundle_ids_count` | Stacked time-series of distinct queries registered since bridge start, split by registry. |
| Active bundle IDs by registry | `…opentsdb_bundle_ids_active_count` + `…prometheus_bundle_ids_active_count` | Stacked time-series of queries active in the last 5 minutes. Drops to 0 when no dashboards are actively querying the bridge. |
| Bundle registry memory | `…opentsdb_bundle_registry_memory_size` + `…prometheus_bundle_registry_memory_size` | Memory (bytes) held by each registry. Stacked area chart; a continuously growing stacked area may indicate that old dashboards are accumulating queries without ever being removed. |

> **Tab visibility:** The Bundle registries tab and the Details rows in the other tabs are only shown when the `View` variable is set to `details`. Switch to `overview` for a minimal, low-noise view.

---

## Dashboard variables

| Variable | Type | Purpose |
| :--- | :--- | :--- |
| `Datasource` | Datasource picker | Selects the Prometheus datasource. |
| `View` | Custom (`overview` / `details`) | Toggles the Details rows and the Bundle registries tab on and off. |
| `Job` | Query – `label_values(grafana_bridge_internal_total_requests, job)` | Filters `/internal_stats`-sourced panels by Prometheus scrape job. Multi-value with "All". |
| `PID` | Query – filtered by `$job` | Filters by bridge process ID; useful when a bridge has been restarted and both old and new process data exist. Multi-value with "All". |
| `HTTP metrics job` | Query – `label_values(perfmon_response_amount, job)` | Selects the scrape job that collects `/http_metrics`. |
| `Bundle ID` | Query – filtered by `$http_job` | Narrows the response-bytes/times panels to a specific Grafana dashboard or OpenTSDB query bundle. Multi-value with "All". |

---

## When to use this dashboard

Use **Grafana Bridge – Traffic, Resources & Response Times** when you want a **continuous, multi-instance operational view** of the bridge. Typical situations:

1. **Routine health monitoring after deployment or upgrade** — The *Bridge traffic* tab's instance table gives an immediate per-instance snapshot of version, memory, and load. Compare RSS or request rate against a previous time window using the time picker.

2. **Investigating memory growth over long uptimes** — Open the *Process resources* tab, switch to `View = details`, and examine the *RSS growth (MB/day)* and *Process (pid) timeline* panels. A consistently positive RSS growth rate across multiple days indicates heap accumulation and may warrant a bridge restart or configuration review.

3. **Identifying high-load sensors or bundle IDs** — On the *Response bytes & times* tab, the *Response size and time per bundle ID / collector* table (sorted descending by average size) immediately shows which sensors or Grafana dashboards generate the heaviest perfmon queries. Combine with the `Bundle ID` variable to filter to a single dashboard's queries.

4. **Verifying Prometheus and OpenTSDB traffic coexistence** — The *Details* panels in the *Response bytes & times* tab split every metric by registry path. If only one of the two paths shows data, it confirms that the other protocol is not in use and those scrape jobs can safely be disabled.

5. **Troubleshooting slow scrape targets from the Prometheus side** — The *Prometheus scrape jobs overview* tab surfaces the five slowest and five heaviest targets directly from Prometheus self-metrics, without needing to log into the bridge host.

6. **Tracking restarts and process continuity** — The state-timeline in the *Process resources / Details* row shows one lane per bridge pid. A gap or a new lane at a later time marks a restart, helping correlate RSS resets or traffic drops with deployment events.

---

## Relationship to the companion comparison dashboards

After this dashboard highlights a problem (e.g. a sensor whose response time increased last week), use one of the comparison dashboards to quantify the regression:

- **Prometheus scrape jobs execution comparison over time** — shows *all* collectors side-by-side with their current vs. `$time_shift`-ago values and a colour-coded percentage delta. It includes a link from each row to the single-job drilldown dashboard.
- **Single Prometheus scrape job execution comparison over time** — time-series drilldown for one selected collector, overlaying the actual trend and its time-shifted counterpart on the same graph.

The three dashboards are designed to be used together: start with *Traffic, Resources & Response Times* for the overview, pivot to *Prometheus scrape jobs execution comparison* for the before/after table, and drill into the *Single scrape job* view for the full time-series.

---

## Related articles

- [How to monitor performance of the IBM Storage Scale bridge for Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-monitor-performance-of-the-IBM-Storage-Scale-bridge-for-Grafana) — Explains `/http_metrics` and `/internal_stats`, how to enable them, and the full set of available metrics.
- [HTTP REST Api endpoint – /http_metrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-http_metrics)
- [HTTP REST Api endpoint – /internal_stats](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-internal_stats)
- [Accelerate the PrometheusExporter data retrieval time](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Accelerate-the-PrometheusExporter-data-retrieval-time)
- [Optimize the performance of PrometheusExporter by using scrape_job params settings](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Optimize-the-performance-of-PrometheusExporter-by-using-scrape_job-params-settings)

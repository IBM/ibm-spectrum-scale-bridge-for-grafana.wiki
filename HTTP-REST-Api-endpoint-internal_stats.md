
* /internal_stats

	- Supported for both: OpenTSDB API and Prometheus API
	- Returns statistics about the bridge itself, including request handling, caches and bundle registries, and process and container resource usage:
		- Total number of requests processed (`total_requests`)
		- Total number of bytes returned by the bridge to Prometheus and Grafana (`total_response_bytes`)
		- Number of metrics currently in memory cache (`metrics_in_memory_count`)
		- Memory size used by metrics cache (`metrics_in_memory_size`)
		- Number of bundle IDs registered (for OpenTSDB and Prometheus) (`opentsdb_bundle_ids_count`, `prometheus_bundle_ids_count`, `bundle_ids_count_total`)
		- Number of active bundle IDs, i.e. bundle IDs requested within the last `active_window` seconds (for OpenTSDB and Prometheus) (`opentsdb_bundle_ids_active_count`, `prometheus_bundle_ids_active_count`, `bundle_ids_active_count_total`)
		- Memory size used by bundle registries (`opentsdb_bundle_registry_memory_size`, `prometheus_bundle_registry_memory_size`, `bundle_registry_memory_size_total`)
		- Resident memory of the bridge process in MB (`process_memory_rss_mb`)
		- Peak resident memory of the bridge process since it was started in MB (`process_memory_rss_peak_mb`)
		- Resident memory as a percentage of the host memory (`process_memory_rss_percent`)
		- Total host memory in MB (`process_memory_system_total_mb`)
		- Container memory limit and usage in MB (`process_memory_limit_mb`, `process_memory_used_mb`)
		- Number of threads (`process_cpu_threads`)
		- Version of the bridge (`grafana_bridge_internal_build_info`, the version is the label `version`)

	- **Prerequisites**: To enable this endpoint, set `http_metrics_enabled = True` in the configuration file.

	- Optional query parameters:

		| Parameter | Values | Default | Description |
		|---|---|---|---|
		| `format` | `prometheus`, `json`, `opentsdb`, `csv` | `prometheus` | Output format. |
		| `active_window` | Integer number of seconds (> 0) | `300` | A bundle ID counts as active if it was requested within the last `active_window` seconds. An invalid value returns HTTP 400. |
		| `memory_diag` | `gc`, `tracemalloc_start`, `tracemalloc_top`, `tracemalloc_stop` | not set | On-demand memory diagnostics, returns JSON. See [Memory diagnostics](#memory-diagnostics-memory_diag). Available since version 9.1.3. |
		| `limit` | Integer 1 - 1000 | `25` | Only with `memory_diag`: number of entries returned per list. |
		| `nframes` | Integer 1 - 25 | `1` | Only with `memory_diag=tracemalloc_start`: number of stack frames stored per allocation. |

	- **Registered vs. active bundle IDs**:
		- `*_bundle_ids_count` is the number of distinct query bundles the bridge has seen since it was started. Entries are only removed when the registry exceeds 100 entries (oldest first) or when the bridge is restarted, so this value does not drop when dashboards are closed.
		- `*_bundle_ids_active_count` is the number of those bundles that were requested within the last `active_window` seconds. It shows whether queries are currently being sent to the bridge, for example by open dashboards.
	- **Counters**: `total_requests` and `total_response_bytes` only increase while the bridge is running and are exposed with `# TYPE ... counter` in the Prometheus output. All other `/internal_stats` metrics are gauges. Both counters are reset to 0 when the bridge is restarted or when the statistics are reset with `DELETE`. Use `rate()` in Grafana, for example `rate(grafana_bridge_internal_total_response_bytes[5m])` for the response data rate in bytes per second.
	- **`total_response_bytes`**:
		- Cumulative size in bytes of the responses the bridge has returned to Prometheus (metrics endpoints) and Grafana (OpenTSDB `/api/query`) since it was started.
		- Only responses of the Prometheus metrics endpoints and of `/api/query` are counted. Responses of other endpoints (for example `/api/suggest` or `/labels`) are not included.
		- The OpenTSDB size is calculated from the JSON-serialized response and can differ slightly from the number of bytes sent over the wire.


## Memory diagnostics (`memory_diag`)

	Available since: Version 9.1.3

	With the query parameter `memory_diag` the endpoint returns a JSON report that helps to find out which objects keep the memory of the bridge process. The report is returned in JSON for all values of `format`, which is ignored in this case. An unknown action or an invalid `limit` / `nframes` returns HTTP 400.

	- The diagnostics run **only on request**. They are **not** part of the Prometheus, OpenTSDB, JSON or CSV statistics output and are not collected when Prometheus scrapes `/internal_stats`. There is no overhead as long as the parameter is not used.
	- Python keeps the memory it has requested from the operating system for reuse, so the RSS of a process often does not go down after a peak. Compare `rss_mb` with `rss_peak_mb` and use the diagnostics to see whether Python objects still use the memory.

	| Action | Description |
	|---|---|
	| `gc` | Snapshot of the objects tracked by the Python garbage collector: number of tracked objects, top object types by count and by size, and the largest containers (list, dict, set, deque, tuple) with the first items. Only container objects are tracked, so large `str` / `bytes` objects (for example response bodies) are not listed. The call can take a while on a big heap. |
	| `tracemalloc_start` | Starts tracing memory allocations. Only allocations made afterwards are traced. **Adds CPU and memory overhead** until `tracemalloc_stop` is called. Use `nframes` to store more stack frames per allocation. |
	| `tracemalloc_top` | Returns the top allocation sites (file and line) since `tracemalloc_start`, with `size_bytes` and the number of allocations, plus the currently traced and the peak traced memory. Returns a hint if tracing is not started. |
	| `tracemalloc_stop` | Stops tracing and frees the trace data. |

	Example:
	```console
	# curl "http://10.88.3.241:9250/internal_stats?memory_diag=tracemalloc_start" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
	{"tracing": true, "already_running": false, "nframes": 1, "note": "Only allocations made after this point are traced. ..."}

	# (let the bridge run for some time)

	# curl "http://10.88.3.241:9250/internal_stats?memory_diag=tracemalloc_top&limit=3" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	{
	  "tracing": true,
	  "traced_current_bytes": 3512004,
	  "traced_peak_bytes": 9120331,
	  "top_allocations": [
	    { "file": "/opt/IBM/bridge/source/queryHandler/PerfmonRESTclient.py", "line": 211, "size_bytes": 1048576, "count": 12 },
	    ...
	  ]
	}

	# curl "http://10.88.3.241:9250/internal_stats?memory_diag=tracemalloc_stop" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
	{"tracing": false, "was_tracing": true}
	```
	The file paths and numbers above are examples only.


## OpenTSDB API

	Example output (JSON format):
	```console
	# curl "http://10.88.3.241:4242/internal_stats?format=json" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	{
	  "version": "9.1.3",
	  "total_requests": 11280,
	  "total_response_bytes": 48213560,
	  "metrics_in_memory_count": 1000,
	  "metrics_in_memory_size": 56680,
	  "opentsdb_bundle_ids_count": 1,
	  "prometheus_bundle_ids_count": 5,
	  "bundle_ids_count_total": 6,
	  "opentsdb_bundle_ids_active_count": 1,
	  "prometheus_bundle_ids_active_count": 3,
	  "bundle_ids_active_count_total": 4,
	  "opentsdb_bundle_registry_memory_size": 585,
	  "prometheus_bundle_registry_memory_size": 1677,
	  "bundle_registry_memory_size_total": 2262,
	  "process": {
	    "pid": 1,
	    "memory": {
	      "rss_mb": 74.3,
	      "rss_peak_mb": 96.1,
	      "system_total_mb": 15884.0,
	      "rss_percent": 0.47,
	      "limit_mb": 512.0,
	      "used_mb": 118.6
	    },
	    "cpu": {
	      "threads": 12,
	      "quota_cores": 2.0,
	      "raw": "200000 100000"
	    }
	  }
	}
	```

	Example output (OpenTSDB format):
	```console
	# curl "http://10.88.3.241:4242/internal_stats?format=opentsdb" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	[
	  {
	    "metric": "grafana_bridge_internal_total_requests",
	    "tags": {
	      "pid": "1"
	    },
	    "aggregatedTags": [],
	    "dps": {
	      "1776412800000": 11280
	    }
	  },
	  ...
	  {
	    "metric": "grafana_bridge_internal_process_memory_rss_mb",
	    "tags": {
	      "pid": "1"
	    },
	    "aggregatedTags": [],
	    "dps": {
	      "1776412800000": 74.3
	    }
	  },
	  ...,
	  {
	    "metric": "grafana_bridge_internal_build_info",
	    "tags": {
	      "pid": "1",
	      "version": "9.1.3"
	    },
	    "aggregatedTags": [],
	    "dps": {
	      "1776412800000": 1
	    }
	  }
	]
	```

	Example output (CSV format):
	```console
	# curl "http://10.88.3.241:4242/internal_stats?format=csv" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
	timestamp,pid,metric,value
	2026-04-17 10:00:00,1,total_requests,11280
	2026-04-17 10:00:00,1,total_response_bytes,48213560
	2026-04-17 10:00:00,1,metrics_in_memory_count,1000
	...
	2026-04-17 10:00:00,1,process_memory_rss_mb,74.3
	2026-04-17 10:00:00,1,process_cpu_threads,12
	```

## Prometheus API
	
	Example output (Prometheus format, default):
	```console
	# curl http://10.88.3.241:9250/internal_stats -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
	# TYPE grafana_bridge_internal_total_requests counter
	grafana_bridge_internal_total_requests{pid="1"} 11432 1776412800000
	# TYPE grafana_bridge_internal_total_response_bytes counter
	grafana_bridge_internal_total_response_bytes{pid="1"} 49871204 1776412800000
	# TYPE grafana_bridge_internal_metrics_in_memory_count gauge
	grafana_bridge_internal_metrics_in_memory_count{pid="1"} 1000 1776412800000
	# TYPE grafana_bridge_internal_metrics_in_memory_size gauge
	grafana_bridge_internal_metrics_in_memory_size{pid="1"} 57208 1776412800000
	...
	# TYPE grafana_bridge_internal_process_memory_rss_mb gauge
	grafana_bridge_internal_process_memory_rss_mb{pid="1"} 74.3 1776412800000
	# TYPE grafana_bridge_internal_process_memory_rss_peak_mb gauge
	grafana_bridge_internal_process_memory_rss_peak_mb{pid="1"} 96.1 1776412800000
	# TYPE grafana_bridge_internal_process_memory_system_total_mb gauge
	grafana_bridge_internal_process_memory_system_total_mb{pid="1"} 15884.0 1776412800000
	# TYPE grafana_bridge_internal_process_memory_rss_percent gauge
	grafana_bridge_internal_process_memory_rss_percent{pid="1"} 0.47 1776412800000
	# TYPE grafana_bridge_internal_process_cpu_threads gauge
	grafana_bridge_internal_process_cpu_threads{pid="1"} 12 1776412800000
	# TYPE grafana_bridge_internal_build_info gauge
	grafana_bridge_internal_build_info{pid="1",version="9.1.3"} 1 1776412800000
	```

	Example output (JSON format):
	```console
	# curl "http://10.88.3.241:9250/internal_stats?format=json" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	{
	  "version": "9.1.3",
	  "total_requests": 11432,
	  "total_response_bytes": 49871204,
	  "metrics_in_memory_count": 1000,
	  "metrics_in_memory_size": 57208,
	  "opentsdb_bundle_ids_count": 1,
	  "prometheus_bundle_ids_count": 5,
	  "bundle_ids_count_total": 6,
	  "opentsdb_bundle_ids_active_count": 1,
	  "prometheus_bundle_ids_active_count": 3,
	  "bundle_ids_active_count_total": 4,
	  "opentsdb_bundle_registry_memory_size": 585,
	  "prometheus_bundle_registry_memory_size": 1677,
	  "bundle_registry_memory_size_total": 2262,
	  "process": {
	    "pid": 1,
	    "memory": {
	      "rss_mb": 74.3,
	      "rss_peak_mb": 96.1,
	      "system_total_mb": 15884.0,
	      "rss_percent": 0.47,
	      "limit_mb": 512.0,
	      "used_mb": 118.6
	    },
	    "cpu": {
	      "threads": 12,
	      "quota_cores": 2.0,
	      "raw": "200000 100000"
	    }
	  }
	}
	```

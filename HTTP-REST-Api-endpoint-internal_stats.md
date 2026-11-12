
* /internal_stats

	- Supported for both: OpenTSDB API and Prometheus API
	- Returns summary statistics about the metrics collection system itself, including:
		- Total number of requests processed
		- Total number of bytes returned by the bridge to Prometheus and Grafana (`total_response_bytes`)
		- Number of metrics currently in memory cache
		- Memory size used by metrics cache
		- Number of bundle IDs registered (for OpenTSDB and Prometheus)
		- Number of active bundle IDs, i.e. bundle IDs requested within the last `active_window` seconds (for OpenTSDB and Prometheus)
		- Memory size used by bundle registries
		- Process and container resource usage of the bridge (`process` section, same content as [/health?details=true](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-health))

	- **Prerequisites**: To enable this endpoint, set `http_metrics_enabled = True` in the configuration file.

	- Optional query parameters:

		| Parameter | Values | Default | Description |
		|---|---|---|---|
		| `format` | `prometheus`, `json`, `opentsdb`, `csv` | `prometheus` | Output format. |
		| `active_window` | Integer number of seconds (> 0) | `300` | A bundle ID counts as active if it was requested within the last `active_window` seconds. An invalid value returns HTTP 400. |

	- **Registered vs. active bundle IDs**:
		- `*_bundle_ids_count` is the number of distinct query bundles the bridge has seen since it was started. Entries are only removed when the registry exceeds 100 entries (oldest first) or when the bridge is restarted, so this value does not drop when dashboards are closed.
		- `*_bundle_ids_active_count` is the number of those bundles that were requested within the last `active_window` seconds. It shows whether queries are currently being sent to the bridge, for example by open dashboards.
	- **Counters**: `total_requests` and `total_response_bytes` only increase while the bridge is running and are exposed with `# TYPE ... counter` in the Prometheus output. All other `/internal_stats` metrics are gauges. Both counters are reset to 0 when the bridge is restarted or when the statistics are reset with `DELETE`. Use `rate()` in Grafana, for example `rate(grafana_bridge_internal_total_response_bytes[5m])` for the response data rate in bytes per second.
	- **`total_response_bytes`**:
		- Cumulative size in bytes of the responses the bridge has returned to Prometheus (metrics endpoints) and Grafana (OpenTSDB `/api/query`) since it was started.
		- Only responses of the Prometheus metrics endpoints and of `/api/query` are counted. Responses of other endpoints (for example `/api/suggest` or `/labels`) are not included.
		- The OpenTSDB size is calculated from the JSON-serialized response and can differ slightly from the number of bytes sent over the wire.




## OpenTSDB API

	Example output (JSON format):
	```console
	# curl "http://10.88.3.241:4242/internal_stats?format=json" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	{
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
	  ...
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
	# TYPE grafana_bridge_internal_process_cpu_threads gauge
	grafana_bridge_internal_process_cpu_threads{pid="1"} 12 1776412800000
	```

	Example output (JSON format):
	```console
	# curl "http://10.88.3.241:9250/internal_stats?format=json" -u scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg== | jq .
	{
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

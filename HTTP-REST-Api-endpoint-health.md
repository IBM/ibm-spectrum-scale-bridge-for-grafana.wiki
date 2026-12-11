* /health

	- Available since: Version 9.1.2
	- Liveness probe endpoint. Confirms the bridge process is running and able to serve requests.
	- Intended for use by container orchestration platforms (Kubernetes, OpenShift) as a `livenessProbe` or `readinessProbe`, and can also be polled by monitoring tools or load balancers.
	- Does not perform any backend connectivity check (e.g. does not verify that the IBM Storage Scale performance monitoring collector is reachable).
	- **No authentication is required**, even when basic authentication is globally enabled for the bridge.
	- When the bridge is configured to use HTTPS, the `/health` endpoint is also served over HTTPS on the same port. Use `scheme: HTTPS` in the Kubernetes probe definition and disable certificate verification if using a self-signed certificate.
	- Optional query parameter `details` (default: `false`). With `details=true` the response additionally contains the bridge `version` and process-level and container-level resource usage of the bridge (see [Detailed output](#detailed-output-detailstrue)). Any other value returns the short `{"status": "ok"}` response.


## Example output:

```console
# curl http://10.88.0.178:4242/health
{"status": "ok"}
```

When HTTPS is enabled:

```console
# curl -k https://10.88.0.178:8443/health
{"status": "ok"}
```

## Detailed output (`details=true`):

The response contains `status` plus the following fields. The `version` field is available since version 9.1.3, `memory.rss_peak_mb`, `memory.system_total_mb` and `memory.rss_percent` are available since version 9.1.3 as well. Fields that cannot be determined on the current system are omitted.

| Field | Description |
|---|---|
| `version` | Version of the IBM Storage Scale bridge for Grafana, for example `9.1.3` |
| `pid` | Process ID of the bridge |
| `memory.rss_mb` | Resident set size of the bridge process in MB (from `/proc/<pid>/status`) |
| `memory.rss_peak_mb` | Peak resident set size of the bridge process in MB since the process was started (`VmHWM` from `/proc/<pid>/status`). Does not go down when memory is released, so it shows the highest memory use ever reached |
| `memory.system_total_mb` | Total memory of the host (or VM) in MB (`MemTotal` from `/proc/meminfo`) |
| `memory.rss_percent` | `memory.rss_mb` as a percentage of `memory.system_total_mb` |
| `memory.limit_mb` | Container memory limit in MB (cgroups v2 `memory.max`); omitted if there is no limit or not running in a container |
| `memory.used_mb` | Current container memory usage in MB (cgroups v2 `memory.current`) |
| `cpu.threads` | Number of threads of the bridge process (from `/proc/<pid>/status`) |
| `cpu.quota_cores` | Container CPU quota in cores (cgroups v2 `cpu.max`, quota/period); omitted if there is no limit |
| `cpu.raw` | Raw content of cgroups v2 `cpu.max` (e.g. `max 100000` or `200000 100000`) |
| `psutil.cpu_percent` | CPU utilization of the process, sampled over 0.1 s (only if the `psutil` Python package is installed) |
| `psutil.memory_percent` | Share of system memory used by the process in percent (only if `psutil` is installed) |
| `psutil.open_fds` | Number of open file descriptors (only if `psutil` is installed; not available on Windows) |

> **Note:** Process and container values are read from `/proc` and `/sys/fs/cgroup` and are therefore available on Linux only. The `psutil` block is optional.
> Since collecting `psutil.cpu_percent` takes about 0.1 s, use the plain `/health` request for liveness/readiness probes and `details=true` for troubleshooting.

Example output:

```console
# curl "http://10.88.0.178:4242/health?details=true" | jq .
{
  "status": "ok",
  "version": "9.1.3",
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
  },
  "psutil": {
    "cpu_percent": 0.5,
    "memory_percent": 0.46,
    "open_fds": 23
  }
}
```

## Kubernetes / OpenShift probe definition example:

When the bridge is running with HTTP (default):

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 4242
  initialDelaySeconds: 10
  periodSeconds: 30
  failureThreshold: 3
```

When the bridge is running with HTTPS:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8443
    scheme: HTTPS
  initialDelaySeconds: 10
  periodSeconds: 30
  failureThreshold: 3
```

> **Note:** If the bridge uses a self-signed certificate, the kubelet performing the probe does not verify the certificate by default � the probe will succeed regardless of the certificate's trust chain.

# Deep-Dive Diagnostics: Tracing Python Heap Allocations and Memory Leaks via memory_diag

This guide shows how to find out **what holds the memory** of a long-running **IBM Storage Scale bridge for Grafana** process, using the on-demand `memory_diag` parameter of the `/internal_stats` endpoint.

It is the follow-up to [Deep-Dive Diagnostics: CherryPy Access Log & Process Memory Analysis](Deep-Dive-Diagnostics-CherryPy-Access-Log-&-Process-Memory-Analysis): that guide tells you *whether* a bridge uses a lot of memory and which endpoints are heavy; this guide tells you *whether live Python objects are the reason*.

Reference page for the parameter itself: [HTTP-REST-Api-endpoint-internal_stats](HTTP-REST-Api-endpoint-internal_stats), section "Memory diagnostics (`memory_diag`)".

Key facts:

- `memory_diag=<action>` on `/internal_stats` returns **JSON for every `format`** (the `format` parameter is ignored).
- It is **not** part of the Prometheus, OpenTSDB, JSON or CSV statistics output and is never collected by a Prometheus scrape.
- There is **no overhead until `tracemalloc_start` is called**. `gc` costs something only while it runs.
- Actions: `gc`, `tracemalloc_start`, `tracemalloc_top`, `tracemalloc_stop`.
- Parameters: `limit` (1-1000, default 25), `nframes` (1-25, default 1, only used by `tracemalloc_start`).

---

## 1. When to Use It (and When Not)

Start from the always-on process metrics. They need no tracing and cost nothing extra:

| Metric (Prometheus name) | Meaning |
| :--- | :--- |
| `grafana_bridge_internal_process_memory_rss_mb` | Current resident set size (`VmRSS`) |
| `grafana_bridge_internal_process_memory_rss_peak_mb` | Highest RSS since process start (`VmHWM`); never goes down |
| `grafana_bridge_internal_process_memory_rss_percent` | RSS as percent of host memory |
| `grafana_bridge_internal_process_memory_system_total_mb` | Host memory |

The dashboard `examples/grafana_dashboards/internal_performance_observability/Grafana Bridge - Traffic Resources & Response Times.json` shows them in the **Process resources** tab (RSS, peak RSS, RSS % of host memory, and "RSS growth (MB/day)").

| What you see | What it suggests | Use `memory_diag`? |
| :--- | :--- | :--- |
| `rss_mb` high but flat for days | Heap reached a plateau, or a past peak was never returned to the OS | Not first. Compare with a freshly restarted bridge (about 110 MB on the hosts in section 6) and check `rss_peak_mb` |
| `rss_mb` close to `rss_peak_mb` and flat | A one-time peak may have set the level | Only if you want to prove the objects are gone: `tracemalloc_top`, see section 5 |
| `rss_mb` grows steadily (positive "RSS growth (MB/day)") | Something accumulates | Yes: `tracemalloc_start`, hourly `tracemalloc_top`, occasional `gc` |
| `rss_mb` jumps in steps | Large responses or bursts of concurrent requests | Yes, and correlate the jump times with the access log (see the sibling guide) |
| `rss_mb` low and stable | Nothing to find | No |

---

## 2. Prerequisites

- **Bridge version: 9.1.3 and later.** Check your version with `/internal_stats?format=json` (field `version`).
- **`http_metrics_enabled = True`.** The `/internal_stats` endpoint is only mounted when this is true. It is a Python constant in `source/analytics.py` (default `True`), not a `config.ini` option. If it is `False`, the endpoint does not exist and `memory_diag` cannot be used.
- **Basic authentication.** If the bridge runs with basic authentication enabled (`"basic_auth": {"enabled": true, ...}` in the `/config` output), every call needs credentials. If it is disabled, drop `--netrc-file ...` from the commands.
- **HTTP or HTTPS.** The commands below use `http://localhost:9250`. If the bridge runs with `protocol = https`, use `https://localhost:9250`; with a self-signed certificate add `-k` (or `--cacert <file>`). A plain `http://` request to an HTTPS bridge is reset (`curl: (56) Recv failure: Connection reset by peer`, as shown in the sibling guide).
- **Credentials in a `.netrc` file**, not on the command line (the command line is visible in `ps` and shell history, and the cron file is world-readable by default):

```bash
cat > /root/.bridge.netrc <<'EOF'
machine localhost
login <bridge-username>
password <bridge-password>
EOF
chmod 600 /root/.bridge.netrc
```

- **Python 3 on the host** to run the comparison script in section 5 (standard library only). The script can also run on a workstation after copying the snapshot files.

---

## 3. The Four Actions

`memory_diag=<action>` accepts the following actions:

| Action | Description |
|---|---|
| `gc` | Snapshot of the objects tracked by the Python garbage collector: number of tracked objects, top object types by count and by size, and the largest containers (list, dict, set, deque, tuple) with the first items. Only container objects are tracked, so large `str` / `bytes` objects (for example response bodies) are not listed. The call can take a while on a big heap. |
| `tracemalloc_start` | Starts tracing memory allocations. Only allocations made afterwards are traced. **Adds CPU and memory overhead** until `tracemalloc_stop` is called. Use `nframes` to store more stack frames per allocation. |
| `tracemalloc_top` | Returns the top allocation sites (file and line) since `tracemalloc_start`, with `size_bytes` and the number of allocations, plus the currently traced and the peak traced memory. Returns a hint if tracing is not started. |
| `tracemalloc_stop` | Stops tracing and frees the trace data. |

Optional parameters:

| Parameter | Values | Default | Description |
|---|---|---|---|
| `limit` | Integer 1 - 1000 | `25` | Number of entries returned per list (`gc` and `tracemalloc_top`). |
| `nframes` | Integer 1 - 25 | `1` | Only with `tracemalloc_start`: number of stack frames stored per allocation. |

### `tracemalloc_start`

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_start&nframes=3'
```

```json
{"tracing": true, "already_running": false, "nframes": 3, "note": "Only allocations made after this point are traced. Tracing adds CPU and memory overhead; call tracemalloc_stop when finished."}
```

If tracing is already running the call changes nothing and returns `{"tracing": true, "already_running": true, "nframes": <current value>}`. A different `nframes` is **ignored** in that case; stop and start again to change it.

### `tracemalloc_top`

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_top&limit=30'
```

```text
{"tracing": true,
 "traced_current_bytes": 3421265,
 "traced_peak_bytes": 5331258,
 "top_allocations": [
   {"file": "/usr/lib64/python3.12/json/decoder.py", "line": 354, "size_bytes": 931344, "count": 11824},
   {"file": "/opt/IBM/bridge/source/collector.py", "line": 384, "size_bytes": 408360, "count": 3154},
   ... ]}
```

| Field | Meaning |
| :--- | :--- |
| `traced_current_bytes` | Memory currently held by traced Python allocations |
| `traced_peak_bytes` | Highest `traced_current_bytes` since `tracemalloc_start` |
| `top_allocations[].file` / `line` | Allocation site (file and line) |
| `top_allocations[].size_bytes` | Bytes currently allocated from this site |
| `top_allocations[].count` | Number of live allocations from this site |

The list is sorted by `size_bytes`, limited to `limit` entries. Allocations made by the `tracemalloc` module itself and by the import system are filtered out.

### `gc`

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=gc&limit=25'
```

Top-level fields: `tracked_objects`, `allocated_blocks`, `gc_counts`, `gc_stats`, `top_types_by_count`, `top_types_by_size`, `largest_containers`, `duration_seconds`, `note`.

Limitations:

- `gc` sees **container objects only** (list, dict, set, frozenset, deque, tuple). Large `str` / `bytes` objects such as response bodies are **not** listed. Use `tracemalloc` for those.
- Sizes are **shallow** (`sys.getsizeof`); they do not include the objects a container refers to.
- It walks every tracked object, so it can be **slow on a big heap**. `duration_seconds` tells you how long it took.

### `tracemalloc_stop`

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_stop'
```

```json
{"tracing": false, "was_tracing": true}
```

It frees the trace data. If tracing was not running it returns `"was_tracing": false`.

---

## 4. How to Run It Over a Long Time

A single snapshot is rarely useful. Leaks and one-time spikes show up as a **difference between snapshots** taken hours apart.

### Step 1: Start tracing once, right after a restart

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_start&nframes=3'
```

### Step 2: Take snapshots at a slow interval

A cron job that writes timestamped files:

```bash
# /etc/cron.d/bridge-memdiag
0 * * * * root curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_top&limit=30' -o /var/log/ibm_bridge_for_grafana/memdiag_tm_$(date +\%Y\%m\%d_\%H).json
5 */6 * * * root curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=gc&limit=25' -o /var/log/ibm_bridge_for_grafana/memdiag_gc_$(date +\%Y\%m\%d_\%H).json
```

- Hourly `tracemalloc_top` and six-hourly `gc` are conservative intervals.
- The files are **not rotated**. Delete them when you are done.

### Step 3: Compare the files after a day or two

An allocation site whose `size_bytes` keeps growing between snapshots is the one holding the memory. Section 5 has a script that does the comparison.

### Step 4: Stop tracing when you are done

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?memory_diag=tracemalloc_stop'
```

Then remove the cron file and the snapshots:

```bash
rm /etc/cron.d/bridge-memdiag
rm -f /var/log/ibm_bridge_for_grafana/memdiag_*.json
```

---

## 5. Reading the Output and Comparing Snapshots

### Read two numbers first

In every `tracemalloc_top` response, compare `traced_current_bytes` with the process RSS (`rss_mb`, `rss_peak_mb`):

| `traced_current_bytes` | RSS | Meaning |
| :--- | :--- | :--- |
| Small (MB) | Large (hundreds of MB) | The memory is **not held by live Python objects**. It is held by the allocator or the OS (freed but not returned, fragmentation) or by native code. Snapshots of allocation sites will not explain it |
| Grows in step with RSS | Grows | Live objects accumulate. Look at the sites whose `size_bytes` grows |
| `traced_peak_bytes` far above `traced_current_bytes` | RSS at or near `rss_peak_mb` | A temporary peak happened and was released. RSS may stay high afterwards |

Get the RSS numbers without Prometheus, either from the bridge:

```bash
curl -s --netrc-file /root/.bridge.netrc 'http://localhost:9250/internal_stats?format=json' | jq .process.memory
```

or from the kernel (`<PID>` as in the sibling guide):

```bash
grep -E 'VmRSS|VmHWM|RssAnon' /proc/<PID>/status
```

### Compare two snapshots

The [`tools/compare_two_memory_diag.py`](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/tools/compare_two_memory_diag.py) utility compares two `tracemalloc_top` files. It needs only the Python standard library and runs on Linux and Windows.

```bash
# Download the script directly if needed:
curl -sSL -O https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/tools/compare_two_memory_diag.py

python3 compare_two_memory_diag.py OLD.json NEW.json [rows]
```

`rows` is the number of sites to print (default 10). Sites are sorted by growth in `size_bytes`.

```bash
cd /var/log/ibm_bridge_for_grafana
python3 compare_two_memory_diag.py memdiag_tm_20261208_23.json memdiag_tm_20261209_19.json 10
```

---

## 6. Worked Example: scale-11 vs. scale-21

Two bridges with the same traffic, configuration, sensors and per-request sizes behaved very differently:

| | scale-11 | scale-21 |
| :--- | :--- | :--- |
| Bridge version | 9.1.2 | 9.1.3-dev |
| Python | 3.12 | 3.14 |
| Uptime | 54 days | about 28 days |
| `RssAnon` | 610 MB | 110 MB |

A freshly restarted scale-11 bridge starts at about 110 MB. So scale-11 gained about 500 MB over its uptime.

Tracing was started on both hosts and two `tracemalloc_top` snapshots were taken about 20 hours apart:

| Host | Snapshot | `traced_current_bytes` | `traced_peak_bytes` |
| :--- | :--- | ---: | ---: |
| scale-11 | day 1, 23:17 | 3,421,265 | 5,331,258 |
| scale-11 | day 2, 19:16 | 1,038,951 | 7,640,016 |
| scale-21 | day 1, 23:19 | 1,062,812 | 4,357,386 |
| scale-21 | day 2, 19:17 | 1,545,152 | 147,047,190 |

Output of the comparison script on these files (first rows, as printed):

```text
$ python3 compare_two_memory_diag.py tm_scale-11_20261208_2317.json tm_scale-11_20261209_1916.json 3
traced_current_bytes        3421265 ->      1038951  (-2382314)
traced_peak_bytes           5331258 ->      7640016  (+2308758)

 delta_bytes    new_bytes  new_count  site (a site missing from one list counts as 0)
      +11792       107384        896  /usr/lpp/mmfs/lib/python_external_libs.zip/cherrypy/_cprequest.py:66
       +9882         9882         24  /usr/lib64/python3.12/logging/__init__.py:1263
       +7320        24072       1003  /opt/IBM/bridge/source/stats.py:117

$ python3 compare_two_memory_diag.py tm_scale-21_20261208_2319.json tm_scale-21_20261209_1917.json 3
traced_current_bytes        1062812 ->      1545152  (+482340)
traced_peak_bytes           4357386 ->    147047190  (+142689804)

 delta_bytes    new_bytes  new_count  site (a site missing from one list counts as 0)
     +132134       264187         25  /usr/lib64/python3.14/logging/__init__.py:1248
     +107913       111241       1736  /opt/IBM/bridge/source/queryHandler/QueryHandler.py:70
      +19440        95752        798  /usr/lpp/mmfs/lib/python_external_libs.zip/cherrypy/_cprequest.py:66
```

What the numbers say:

- **scale-11:** traced memory went **down** from 3.4 MB to 1.0 MB. Live Python objects were **not growing**, and at 1 to 3 MB they cannot account for 610 MB of `RssAnon`.
- **scale-21:** traced memory stayed around 1 to 1.5 MB, but `traced_peak_bytes` shows a **one-off peak of 147 MB** that was released again.
- In both cases a high or changing RSS is not explained by the allocation sites. The biggest growing site on scale-21 gained only 132 KB.

---

## 7. Overhead and Safety

| Topic | Details |
| :--- | :--- |
| Default state | Nothing runs and nothing is traced until you call `memory_diag` |
| `tracemalloc` cost | It records every Python allocation made after `tracemalloc_start`, adding CPU and memory overhead until `tracemalloc_stop` or restart |
| `tracemalloc_top` | Takes a full snapshot of the trace data on each call; hourly is a conservative interval |
| `nframes` | Number of stack frames stored per allocation (default 1) |
| `limit` | Trims the lists in the response (default 25, max 1000) |
| `gc` | Builds a list of all tracked objects and walks it; run it rarely (six-hourly) |
| Files | `memdiag_*.json` files in `logPath` are **not rotated**. Delete them when done |
| Credentials | `.netrc` with `chmod 600`; never in the cron file or on the command line |
| Do not leave tracing on | Stop it with `tracemalloc_stop` when finished |

---

## 8. Troubleshooting

| Symptom | Likely cause |
| :--- | :--- |
| `400 Bad Request` | Invalid `limit`, `nframes`, or unsupported `memory_diag` action |
| `404 Not Found` on `/internal_stats` | `http_metrics_enabled` is `False` in `source/analytics.py` |
| `401 Unauthorized` | Basic authentication is on and `.netrc` is missing or invalid |
| `curl: (56) Recv failure: Connection reset by peer` | The bridge uses HTTPS, but the request used `http://` |
| `tracemalloc_top` says `{"tracing": false, ...}` | Tracing is not running or reset after bridge restart |
| Tracing resets after restart | Tracing state lives in bridge process memory only; restart tracing after unit restarts |

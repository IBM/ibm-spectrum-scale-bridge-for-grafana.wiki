* /health

	- Available since: Version 9.1.2
	- Liveness probe endpoint. Confirms the bridge process is running and able to serve requests.
	- Intended for use by container orchestration platforms (Kubernetes, OpenShift) as a `livenessProbe` or `readinessProbe`, and can also be polled by monitoring tools or load balancers.
	- Does not perform any backend connectivity check (e.g. does not verify that the IBM Storage Scale performance monitoring collector is reachable).
	- **No authentication is required**, even when basic authentication is globally enabled for the bridge.
	- When the bridge is configured to use HTTPS, the `/health` endpoint is also served over HTTPS on the same port. Use `scheme: HTTPS` in the Kubernetes probe definition and disable certificate verification if using a self-signed certificate.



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

> **Note:** If the bridge uses a self-signed certificate, the kubelet performing the probe does not verify the certificate by default — the probe will succeed regardless of the certificate's trust chain.

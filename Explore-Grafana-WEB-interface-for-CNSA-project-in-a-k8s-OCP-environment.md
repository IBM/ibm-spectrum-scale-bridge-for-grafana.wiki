```
# oc get route -n grafana-for-cnsa
NAME            HOST/PORT                                                PATH   SERVICES          PORT   TERMINATION   WILDCARD
grafana-route   grafana-route-grafana-for-cnsa.apps.hw.cp.fyre.ibm.com          grafana-service   3000   edge          None
```
```
# BRIDGEPOD=`oc get po -n ibm-spectrum-scale |grep grafana-bridge -m 1| awk '{print $1;}'`
# echo $BRIDGEPOD
ibm-spectrum-scale-grafana-bridge-f6c96cf76-qfsc2

# oc exec $BRIDGEPOD -c grafanabridge -n ibm-spectrum-scale -- cat /etc/bridge_ssl/certs/tls.crt
# oc exec $BRIDGEPOD -c grafanabridge -n ibm-spectrum-scale -- cat /etc/bridge_ssl/certs/tls.key
```
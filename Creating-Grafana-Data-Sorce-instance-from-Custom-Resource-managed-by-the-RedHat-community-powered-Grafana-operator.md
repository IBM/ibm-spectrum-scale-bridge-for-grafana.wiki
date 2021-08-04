The grafana-serviceaccount serviceAccount, created during Grafana instance deployment, was created alongside the Grafana instance. You need grant the grafana-serviceaccount access rights to the ibm-spectrum-scale-operator clusterRole.

```
oc adm policy add-cluster-role-to-user ibm-spectrum-scale-operator -z grafana-serviceaccount
```
```
# oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_datasource_deployment/grafana-bridge-datasource.yaml
```
```
oc describe GrafanaDataSource bridge-grafanadatasource

```

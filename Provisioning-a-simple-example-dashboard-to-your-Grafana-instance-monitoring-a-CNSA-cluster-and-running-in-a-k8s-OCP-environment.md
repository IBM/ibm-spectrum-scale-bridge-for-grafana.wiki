Any dashboard from the [example dashboards collection](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards) can easily be imported in a Grafana instance running in k8s/OCP environment. 

Make sure you have installed a Grafana instance from the Custom Resource type [Grafana](https://github.com/grafana-operator/grafana-operator#grafana) available by the RedHat community powered Grafana operator in your k8s/OCP environment. Otherwise follow this [instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator) before you proceed with the next step.

To import simple dashboard from the [example dashboards](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards) collection, issue:

Commands:
```console
NAMESPACE=grafana-for-cnsa
```
```console
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/openshift_deployment_scripts/examples_for_grafana-operator_v5/provision_dashboard/cnsa-cluster-simple-dashboard-v5.yaml
```
Verify the cnsa-cluster-simple-dashboard instance from the type GrafanaDashboards has been deployed:

Example output:
```console
[root@api.helene.cp.fyre.ibm.com ~]# oc get GrafanaDashboard
NAME                            NO MATCHING INSTANCES   LAST RESYNC   AGE
cnsa-cluster-simple-dashboard                           26s           26s
	
[root@api.helene.cp.fyre.ibm.com ~]# oc get GrafanaDashboard cnsa-cluster-simple-dashboard -o json | jq '.status'
{
  "contentCache": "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",
  "contentTimestamp": "2023-09-30T08:10:43Z",
  "contentUrl": "https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/grafana_dashboards/simple.json",
  "hash": "f87e6517b93925759a62e23e574ba4b2e317852f596501df5f633161f293df9b",
  "lastResync": "2023-09-30T08:10:43Z",
  "uid": "Kobhx3d7k"
}
```
	
In the Grafana web interface sidebar the dashboard will be listed in the **my-dashbords** folder.


Any dashboard from the [example dashboards collection](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards) can easily be imported in a Grafana instance running in k8s/OCP environment. 

Make sure you have installed a Grafana instance from the Custom Resource type [Grafana](https://github.com/grafana-operator/grafana-operator#grafana) available by the RedHat community powered Grafana operator in your k8s/OCP environment. Otherwise follow this [instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator) before you proceed with the next step.

To import simple dashboard from the [example dashboards](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards) collection, issue:

```
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/openshift_deployment_scripts/provision_dashboard/cnsa-cluster-simple-dashboard.yaml -n grafana-for-cnsa

```
In the Grafana web interface sidebar, hover the cursor over Dashboards (squares) icon, and then click Manage. The dashboard appears in a Services folder.
The dashboard appears in the **examples** folder.

[[/images/Openshift/grafana_manage_dashboards.PNG]]

You can visualize and monitor Prometheus metrics with the Grafana dashboard within an Openshift cluster when monitoring your own services, such as IBM Storage Scale container native (gpfs) performance metrics, with user-defined projects. Follow [this link](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/monitoring/about-openshift-container-platform-monitoring) to learn more about OpenShift Container Platform monitoring.

Make sure you have configured Openshift Monitoring stack for monitoring IBM Storage Scale container native project. Otherwise follow [this instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Openshift-Monitoring-Stack-for-monitoring-IBM-Storage-Scale-container-native-project) before you proceed with the next step.


Follow [these instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator) to deploy a Grafana instance using the RedHat Community-powered Grafana Operator.


To allow Grafana to access monitoring data in the OpenShift cluster, create a cluster role binding to the grafana-serviceaccount

```console
oc adm policy add-cluster-role-to-user cluster-monitoring-view -z grafana-for-cnsa-sa
```

Next, create a secret for the grafana-serviceaccount token. (Thanos-querier, which runs in the openshift-monitoring namespace, requires a bearer token for service authentication).

```console
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/refs/heads/master/examples/openshift_deployment_scripts/cnsa_workload_monitoring/grafana-sa-token-secret.yml
```

Create the Prometheus GrafanaDatasource

```console
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/refs/heads/master/examples/openshift_deployment_scripts/cnsa_workload_monitoring/grafana-prometheus-datasource.yml

```

Verify the prometheus-grafanadatasource instance from the type GrafanaDatasource has been deployed and discovered by Grafana server

```console
oc get GrafanaDataSource prometheus-grafanadatasource -n grafana-for-cnsa -o json | jq '.status'

```

Create the GrafanaDashboard resources

```console
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/refs/heads/master/examples/openshift_deployment_scripts/cnsa_workload_monitoring/cnsa-openshift-cluster-dashboards.yaml
```

Navigate to the Grafana web interface by retrieving the route with 'oc get routes -n grafana-for-cnsa' and log in.  In the sidebar of the Grafana dashboard, move the cursor over the Dashboards icon (squares) and click on Manage. The deployed dashboards should be listed as members of the **my-folder** folder.

[[/images/Openshift/openshift_and_cnasa_dashboards_list.png]]

Click on the "Openshift cluster and IBM Storage Scale cloud native project overview" dashboard name to start cluster monitoring with a high-level health view.

[[/images/Openshift/openshift_and_cnasa_overview_dashboard.png]]
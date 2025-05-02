The OpenShift Container Platform provides the option to enable monitoring for user-defined projects in addition to the default platform monitoring. Follow [this link](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/monitoring/about-openshift-container-platform-monitoring) to learn more about OpenShift Container Platform monitoring.

Run the following command to enable monitoring for user defined projects in an Openshift cluster:

```
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/refs/heads/master/examples/openshift_deployment_scripts/cnsa_workload_monitoring/cluster_monitoring_config.yml

```

As of CNSA 5.2.3, the IBM Storage Scale performance monitoring bridge for Grafana can be configured to run as a Prometheus exporter. This option allows the performance metrics collected within the IBM Storage Scale container native clusters to be exposed to the [Openshift Monitoring Stack](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/monitoring/about-openshift-container-platform-monitoring).

In addition to configuring the Grafana bridge resource as a Prometheus exporter in the IBM Storage Scale container native cluster, an Openshift ServiceMonitor resource must be created in the ibm-spectrum-scale project. This service will establish communication between the Prometheus instance  and the Grafana Bridge service. It also describes how the data should be scraped.

[[/gifs/openshift_expose_gpfs_metrics.gif]]

To deploy a ServiceMonitor instance in the ibm-spectrum-scale namespace run the following command:

```
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/refs/heads/master/examples/openshift_deployment_scripts/cnsa_workload_monitoring/grafana_bridge_service_monitor.yaml

```

**NOTE:** You probably need to label the openshift-user-workload-monitoring namespace with scale.spectrum.ibm.com/networkpolicy=allow to allow ingress and egress communication from this namespace to the ibm-spectrum-scale namespace within your Red Hat OpenShift cluster.

```
oc label namespace openshift-user-workload-monitoring scale.spectrum.ibm.com/networkpolicy=allow
```

After creating the service monitor, to verify that the GPFS metric endpoints have been successfully detected, navigate to the Observe tab in the OpenShift console. From the Targets menu, filter the targets by user. You should see several endpoints from the "prometheus-grafanabridge-monitor" ServiceMonitor.

Now, you can use the OpenShift Container Platform metrics query browser to run Prometheus Query Language (PromQL) queries to examine exposed GPFS metrics visualised on a graph.

[[/gifs/ocp_dashboard_gpfs_fs_bytes_written.gif]]

Alternatively, you can visualize and monitor the exposed CNSA performance metrics along with Openshift metrics in a Grafana dashboard. Grafana can be set up inside or outside of the Openshift cluster.

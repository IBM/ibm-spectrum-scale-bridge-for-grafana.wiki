# User Guide
### [SUPPORT_MATRIX](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/docs/SUPPORT_MATRIX.md)
### Planning your Monitoring Setup
* [Various environments and setup options](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Various-environments-and-setup-options)
* #### Monitoring multiple clusters and multitenancy
  * [Exposing IBM Storage Scale metrics to Prometheus and Grafana: multiple clusters and multitenancy](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Exposing-IBM-Storage-Scale-metrics-to-Prometheus-and-Grafana-multiple-clusters-and-multitenancy)
  * [Generate scrape configurations for multiple systems](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-scrape-configs-for-multiple-systems)
  * [Monitor multi-tenant environments from the provider side](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitor-multi-tenant-environments-from-the-provider-side)
  * [Monitor the tenant view of an ESS from a client cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitor-the-tenant-view-of-an-ESS-from-a-client-cluster)
### Installation
* #### Setup the IBM Storage Scale Performance Monitoring Bridge for Grafana (grafana bridge)
  * [Setup the grafana bridge on a classic IBM Storage Scale cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-classic-IBM-Spectrum-Scale-devices)
  * [Running the grafana bridge in a docker container](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Running-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-in-a-docker-container)
  * [Enabling and using the grafana bridge for performance monitoring of a CNSA cluster in a k8s OCP environment](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Grafana-for-monitoring-a-CNSA-cluster--in-a-k8s-OCP-environment)
* #### Setup Grafana
  * [Setup classic Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Grafana)
  * [Make usage of Grafana Provisioning feature](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Make-usage-of-Grafana-Provisioning-feature)
  * ##### Setup Grafana in a k8s/OCP environment
    * [Installing RedHat community-powered Grafana operator from OperatorHub](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Installing--RedHat-community-powered-Grafana-operator-from-OperatorHub)
    * [Creating Grafana instance using the RedHat community-powered Grafana-operator](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator)
    * [Creating Grafana Datasorce instance from Custom Resource managed by the RedHat community powered Grafana operator](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-Datasorce-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator)
    * [Importing the predefined dashboard from the example dashboards collection](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Provisioning-a-simple-example-dashboard-to-your-Grafana-instance-monitoring-a-CNSA-cluster-and-running-in-a-k8s-OCP-environment)
    * [Exploring Grafana WEB interface for CNSA project in a k8s OCP environment](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Exploring-Grafana-WEB-interface-for-CNSA-project-in-a-k8s-OCP-environment)
    * [How to setup Grafana instance to monitor multiple IBM Storage Scale clusters running in a cloud or mixed environment](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-Grafana-instance-to-monitor-multiple-IBM-Storage-Scale-clusters-running-in-a-cloud-or-mixed-environment)
* #### Setup Prometheus
  * [Setup Prometheus server](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Prometheus)
  * [Prometheus configuration structure](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Prometheus-configuration-structure)
  * [Generate prometheus.yml for a single system](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-config.yml-flile-content-using-grafana-bridge)
  * [Generate scrape configurations for multiple systems](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-Prometheus-scrape-configs-for-multiple-systems)
* #### Setup Openshift Monitoring stack
  * [Setup Openshift Monitoring Stack for monitoring IBM Storage Scale container native project](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Openshift-Monitoring-Stack-for-monitoring-IBM-Storage-Scale-container-native-project)
  * [Accessing IBM Storage Scale container native (gpfs) metrics from outside the Openshift cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Accessing-the-IBM-Storage-Scale-container-native-metrics-from-outside-the-Openshift-cluster)
  * [Setup Grafana on Openshift Cluster and integrate it with openshift-monitoring-stack ](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-Grafana-on-Openshift-cluster-and-integrate-it-with-the-Openshift-monitoring-stack-configured-for-IBM-Storage-Scale-container-native-project-workload-monitoring)
* #### Exposing gpfs metrics to other application
  * [Exposing IBM Storage Scale (GPFS) Metrics to IBM Cloud Monitoring Using Sysdig Agent](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Exposing-IBM-Storage-Scale-(GPFS)-Metrics-to-IBM-Cloud-Monitoring-Using-Sysdig-Agent)

### Configuration
* [API key authentication](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configuring-a-performance-monitoring-API-key-for-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge)
* [Configurable bridge settings](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configurable-bridge-settings)
* [CherryPy builtin HTTP server settings](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/CherryPy-builtin-HTTP-settings)
* [How to setup HTTPS(SSL) connection](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-HTTPS%28SSL%29-connection-for-the-IBM-Spectrum-Scale-bridge-for-Grafana#generate-ssl-certificates)
* [How to change config at runtime](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-change-config-at-runtime)
* [Start and stop grafana-bridge with systemd](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Start-stop-and-restart-the-IBM-Storage-Scale-Bridge-for-Grafana-using-systemd)
* [Configure PrometheusExporter for scraping linux sensor metrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configuring-PrometheusExporter-for-scraping-Linux-sensors-metrics)

### Maintenance
* [Refresh IBM Storage Scale cluster configuration data cached by grafana bridge](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Refresh-the-IBM-Spectrum-Scale-meta-data-used-by-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-Grafana)
* [Accelerate the PrometheusExporter data retrieval time](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Accelerate-the-PrometheusExporter-data-retrieval-time)
* [Optimize the performance of PrometheusExporter by using scrape_job params settings](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Optimize-the-performance-of-PrometheusExporter-by-using-scrape_job-params-settings)

### Troubleshooting
* [Grafana Dashboard Panel shows no metric values for a particular entity](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Grafana-Dashboard-Panel-shows-no-metric-values-for-a-particular-entity)
* [Missing Grafana-Operator on an OpenShift cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Missing-Grafana-Operator-on-OpenShift-cluster)
* [Missing CherryPy packages](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-CherryPy)
* [What to do if your system is on Python < 3.8](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/What-to-do-if-your-system-is-on-a-Python-version-lower-than-3.8)
* [Grafana-bridge fails to start with Python3.8](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Grafana-bridge-fails-to-start-with-Python3.8)
* [Grafana-bridge container time is different from a host time](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Grafana-bridge-container-time-different-from-host-time)
* [Grafana-bridge container does not return metrics for sensors restricted to a subset of nodes](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Grafana-bridge-container-does-not-return-metrics-for-sensors-restricted-to-a-subset-of-nodes)
* [Verify that the grafana-bridge returns data as expected](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Verify-that-the-grafana-bridge-returns-data-as-expected)
* [Grafana-bridge HTTP REST Api interface](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Available-HTTP-REST-Api-endpoints)
  * [/metadata/sensorsconfig](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-Sensorsconfig)
  * [/metadata/sensormetrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-Sensormetrics)
  * [/metadata/time](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-metadata-last-update-time)
  * [/metadata/update](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-initiate-metadata-update)
  * [/api/search/lookup](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-search-lookup)
  * [/api/query/last](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-query-last)
  * [/expoter_metrics_endpoints](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-exporter_metrics_endpoints)
  * [/labels](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-labels)
  * [/filters](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-filters)
  * [/prometheus.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-prometheus.yml)
  * [/scrape_configs.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-scrape_configs.yml)
  * [/tls_certs](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-tls_certs)
  * [/http_metrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-http_metrics)
  * [/internal_stats](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-internal_stats)
  * [/health](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-health)
  * [/config](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config)
* [How to monitor performance of the IBM Storage Scale bridge for Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-monitor-performance-of-the-IBM-Storage-Scale-bridge-for-Grafana)
  * [How to observe bridge traffic, resource usage, and response times in Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-observe-bridge-traffic-resource-usage-and-response-times-in-Grafana)

### Deep-Dive Diagnostics
* [Deep-Dive Diagnostics: CherryPy Access Log & Process Memory Analysis](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Deep-Dive-Diagnostics-CherryPy-Access-Log-&-Process-Memory-Analysis)
* [Deep-Dive Diagnostics: Tracing Python Heap Allocations and Memory Leaks via memory_diag](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Deep-Dive-Diagnostics-Tracing-Python-Heap-Allocations-and-Memory-Leaks-via-memory_diag)

### Use cases
* [Monitoring AFM](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitoring-AFM)
* [Monitoring physical disk latency](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitoring-physical-disks-write-latency)
* [Monitoring ESS Hardware metrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitoring-ESS-Hardware-metrics)
* [Monitoring HEALTH of a cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Monitoring-the-HEALTH-of-an-IBM-Storage-Scale-System-with-Grafana-dashboard)
* [High level HEALTH view of all managed gpfs devices](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Observe-high-level-health-status-of-all-your-gpfs-devices)

### Designing dashboards
* [Transform graph to table](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Table-panel-visualization)
* [Useful metric operations](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Useful-metric-opertions)

# Developer Guide
* [Run tests](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Test-IBM-Spectrum-Scale-bridge-for-Grafana)
* [Recompile requirements.txt file](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Recompile-requirements-file-used-by-Python-in-a-container-environment)
* [Releasing a New Version](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Releasing-a-New-Version)
* [Understanding build arguments of the grafana-bridge Dockerfile](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Understanding-Build-Arguments-of-the-IBM-Storage-Scale-bridge-for-Grafana-Dockerfile)
* [Generate CherryPy internal performance report](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Generate-CherryPy-thread-statistics-report)
* [Run source code deterministic profiling tests](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Run-source-code-deterministic-profiling-tests)
* [Grafana setup and configuration steps](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Grafana-setup-and-configuration-steps)
* [Prometheus setup and configuration steps](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Prometheus-setup-and-configuration-steps)

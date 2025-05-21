If you have multiple IBM Storage Scale systems, including IBM Storage Scale Servers and IBM Storage Scale container native solutions, you can use the [GPFS Clusters overview](https://github.com/Helene/ibm-spectrum-scale-bridge-for-grafana/blob/master/examples/grafana_dashboards/GPFS%20Clusters%20overview-1747665435687.json) example dashboard to quickly check the high level health status of all your systems.
All these devices must have the IBM Storage Scale bridge for Grafana installed and registered as a Datasource by Grafana.

From the 'GPFS Clusters Overview' dashboard, you can drill down to the 'GPFS Cluster Overview' dashboard for an individual device to observe the health status of each cluster node. To do this, the [gpfs cluster health overview](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/grafana_dashboards/gpfs_cluster_health_overview) dashboards for the relevant Datasource type (OpenTSDB or Prometheus) must already have been imported into Grafana. For more details, read the instructions in the article “Monitoring the health of an IBM Storage Scale System with Grafana dashboard”.


[[/gifs/gpfs_clusters_high_level_health_status_overview.gif]]

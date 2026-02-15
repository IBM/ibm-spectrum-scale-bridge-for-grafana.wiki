
grafana-bridge provides a REST API that exposes supplementary endpoints designed to support in-depth analysis and operational management of its available features. To view all availble endpoints for registered and running Api's in the real time, access: ´http(s)://<graana-bridge ip>:<api port>/endpoints´. 
 
All endpoints:
 
 **MetadataHandler** - _these endpoints are available for both the OpenTSDB Api and the PrometheusExporter Api. They provide system‑configuration data used to build performance metadata, and they also enable actions on that metadata, such as triggering a metadata refresh_.  
 * [/metadata/update](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-initiate-metadata-update)  
 * [/metadata/time](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-metadata-last-update-time)  
 * [/metadata/sensorsconfig](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-Sensorsconfig)  
 * [/metadata/sensormetrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-Sensormetrics)  


**OpenTsdbApi** -
 * /api/query
 * [/api/query/last](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-query-last)
 * /api/suggest
 * [/api/search/lookup](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-search-lookup)
 * /api/aggregators
 * /api/config/filters

**PrometheusExporter**
        /exporter_metrics_endpoints
        /labels
        /filters
        /metrics_gpfs_disk
        /metrics_gpfs_filesystem
        /metrics_gpfs_nsddisk
        /metrics_gpfs_nsdpool
        /metrics_gpfs_nsdfs
        /metrics_gpfs_poolio
        /metrics_gpfs_vfsx
        /metrics_gpfsioc
        /metrics_gpfs_vio64
        /metrics_gpfs_pddisk
        /metrics_gpfs_vflush
        /metrics_gpfs_node
        /metrics_gpfs_nodeapi
        /metrics_gpfs_filesystemapi
        /metrics_gpfs_lroc
        /metrics_gpfs_chms
        /metrics_gpfs_afm
        /metrics_gpfs_afmfs
        /metrics_gpfs_afmfset
        /metrics_gpfs_filesetquota
        /metrics_gpfs_fileset
        /metrics_gpfs_pool
        /metrics_gpfs_diskcap
        /metrics_gpfs_poolcap
        /metrics_gpfs_inodecap
        /metrics_gpfs_event_producer
        /metrics_gpfs_events
        /metrics_gpfs_mmhealth
        /metrics_gpfs_mutex
        /metrics_gpfs_condvar
        /metrics_gpfs_qos
        /metrics_gpfs_fcm
        /metrics_gpfs_fcmda
        /metrics_gpfs_tscom
        /metrics_gpfs_hardware
        /metrics_gpfs_expel
        /metrics_gpfs_expelnode
        /metrics_nfsio
        /metrics_smb_stats
        /metrics_smb_globalstats
        /metrics_ctdb_stats
        /metrics_ctdb_dbstats

PrometheusConfigGenerator
        /prometheus.yml

Profiler
        /profiling

RestHelpGenerator
        /endpoints
 
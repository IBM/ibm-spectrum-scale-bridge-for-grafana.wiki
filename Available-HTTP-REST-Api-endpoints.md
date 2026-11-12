
grafana-bridge provides a REST API that exposes supplementary endpoints designed to support in-depth analysis and operational management of its available features. To view all availble endpoints for registered and running Api's in the real time, access:  
```
http(s)://<graana-bridge ip>:<api port>/endpoints´
```
 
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

**PrometheusExporter** -
 * [/exporter_metrics_endpoints](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-endpoints)  
 * [/labels](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-labels)  
 * [/filters](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-filters)  

**PrometheusConfigGenerator** -
 * [/prometheus.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-prometheus.yml)
 * [/scrape_configs.yml](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-scrape_configs.yml)
 * [/tls_certs](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-tls_certs)

**Profiler** -
 * /profiling

**RestHelpGenerator** -
 * /endpoints

**HealthCheck** -
 * [/health](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-health)
 
**HTTPMetricsAPI** -
 * [/http_metrics](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-http_metrics)
 * [/internal_stats](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-internal_stats)
 * /bundle_ids

**ConfigApi** - _these endpoints are available for both the OpenTSDB Api and the PrometheusExporter Api. They allow to read and update the bridge configuration at runtime. For a detailed guide see [How to change config at runtime](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-change-config-at-runtime)_.  
 * [/config](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config)
 * [/config/sections](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config#configsections)
 * [/config/section/&lt;section&gt;](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config#configsectionsection)
 * [/config/init](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config#configinit)
 * [/config/validate](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/HTTP-REST-Api-endpoint-config#configvalidate)

 
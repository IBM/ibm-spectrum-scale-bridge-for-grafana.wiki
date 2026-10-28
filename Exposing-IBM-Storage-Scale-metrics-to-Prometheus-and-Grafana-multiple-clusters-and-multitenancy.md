# Exposing IBM Storage Scale metrics to Prometheus and Grafana: multiple clusters and multitenancy

This article explains the concepts behind monitoring several IBM Storage Scale clusters with one Prometheus server and one Grafana instance, and how to give a tenant of an IBM Storage Scale System (ESS) a view of their own metrics. Step-by-step instructions are in separate articles, linked in each section.

## Common building blocks

| Component | Role |
|---|---|
| `pmsensors` and `pmcollector` | Collect the performance data inside a Storage Scale cluster. The bridge queries the collector on REST port 9980. |
| grafana bridge | Translates the collected data for Prometheus (port 9250) and for the Grafana OpenTSDB data source (port 4242). One bridge talks to one `pmcollector`. |
| Prometheus | Scrapes the bridges. |
| Grafana | Queries Prometheus and shows the Storage Scale dashboards. |

Two principles apply to every setup in this article:

- **One bridge per `pmcollector`.** To monitor N clusters, run N bridges, each with the credentials of its own cluster.
- **Unique job names.** Prometheus identifies a data source by its job name. Every bridge generates the same default job names, so a suffix per bridge keeps them apart. The bridge endpoint `/scrape_configs.yml` generates the scrape jobs for you, with a `job_suffix` parameter for this purpose. It requires Prometheus 2.43 or later, which supports `scrape_config_files`.

---

## Concept 1: Several Storage Scale clusters, one Prometheus

[[/images/scale_prometheus_grafana_overview.png]]

An admin wants one monitoring stack for several clusters, for example a storage cluster, compute clusters, or clusters at several sites.

**Prerequisite:** The admin has full administrative access to all of these clusters. This is needed to install and configure a bridge on each cluster's `pmcollector` node and to use the cluster's own API key or credentials. If the admin cannot get such access to a cluster, for example because it belongs to another party, see [Concept 2](#concept-2-multitenancy-with-a-storage-cluster-ess-and-client-clusters).

- Each cluster has its own bridge, connected to that cluster's `pmcollector`.
- One central Prometheus server scrapes all bridges. Each bridge's scrape jobs are stored in a separate file and included through `scrape_config_files`, so the central `prometheus.yml` is never overwritten. This also fits an existing enterprise Prometheus server.
- Grafana uses the central Prometheus as its data source. The job name (suffix) tells the clusters apart in dashboards.

Step-by-step: [Generate scrape configurations for multiple systems](Generate-Prometheus-scrape-configs-for-multiple-systems).

---

## Concept 2: Multitenancy with a storage cluster (ESS) and client clusters

[[/images/scale_multitenancy_prometheus_grafana.drawio.png]]

In a multitenant setup, a tenant's client cluster consumes storage from an IBM Storage Scale System (ESS), the server cluster run by the provider. For the multitenancy concept, see the [IBM multitenancy document](https://www.ibm.com/downloads/documents/us-en/153d3d6654502328).

The metrics of the ESS can contain data of several tenants. Access to them is controlled with **API keys** on the ESS `pmcollector`: a tenant's key restricts a bridge to the metrics related to that tenant. Other tenants use their own keys and see only their own metrics.

There are two ways to organize the monitoring stack:

| | Provider-side monitoring | Tenant-side monitoring |
|---|---|---|
| Prometheus and Grafana run on | the storage cluster side | the tenant's client cluster side |
| Bridges | one per cluster, installed on each cluster's `pmcollector` node | one on the client cluster, plus a second one that queries the ESS `pmcollector` with the tenant API key |
| Result | one stack shows storage and client clusters | the tenant sees the client cluster and their own part of the ESS in their own Grafana |
| Step-by-step | [Monitor Multi-Tenant environments with one Prometheus & Grafana stack](Monitor-Multi-Tenant-environments-with-one-Prometheus-and-Grafana-stack) | [Monitor the tenant view of an ESS from a client cluster](Monitor-the-tenant-view-of-an-ESS-from-a-client-cluster) |

Choose provider-side monitoring when one party operates the whole stack. Choose tenant-side monitoring when the tenant needs to operate their own stack and should only see the tenant-related ESS metrics.

---

## Related articles

- [Planning Monitoring setup](Planning-Monitoring-setup)
- [Prometheus configuration structure](Prometheus-configuration-structure)
- [Setup the grafana bridge on a classic IBM Storage Scale cluster](Setup-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge-for-classic-IBM-Spectrum-Scale-devices)
- [Configuring a performance monitoring API key](Configuring-a-performance-monitoring-API-key-for-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge)
- [How to change grafana bridge config parameters at runtime](How-to-change-config-at-runtime)

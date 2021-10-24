Grafana supports configuration as code through provisioning. Configuration as code is the practice of storing the configuration of your system as a set of configuration files, which can be reused across environments.

At startup, Grafana loads the configuration files from the provisioning directory and provisions the resources listed in the manifests.
The provisioning directory assumes the following structure:
```
provisioning/
  datasources/
    <yaml files>
  dashboards/
    <yaml files>
  notifiers/
    <yaml files>
```
For more info about Grafana provisioning feature please check the [Provision dashboards and data sources tutorial](https://grafana.com/tutorials/provision-dashboards-and-data-sources/)

# Grafana Provisioning example
```
install grafana-8.2.1-1.x86_64.rpm
wget https://dl.grafana.com/oss/release/grafana-8.2.1-1.x86_64.rpm
```

## Import the whole "Example Dashbords bundle" collection via Grafana provisioning feature
It’s possible to manage data sources in Grafana by adding one or more YAML config files in the provisioning/datasources directory.
These configuration files can be reused across environments to avoid duplicated resources.
## Import the whole "Example Dashbords bundle" collection via Grafana provisioning feature

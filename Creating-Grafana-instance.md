make sure you have created the new project "grafana-for-cnsa" and installed the Grafana Operator as described [here](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Installing--RedHat-community-powered-Grafana-operator-from-OperatorHub)

```
# oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/grafana-instance-for-cnsa.yaml

```

For more options https://github.com/grafana-operator/grafana-operator/blob/master/documentation/deploy_grafana.md#deploying-grafana
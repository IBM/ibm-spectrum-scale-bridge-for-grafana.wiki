Make sure you have installed the Grafana operator in your environment. Otherwise follow the [instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Installing--RedHat-community-powered-Grafana-operator-from-OperatorHub) before you proceed with the next step.

Create the **"grafana-for-cnsa"** instance from the Custom Resource type [Grafana](https://github.com/grafana-operator/grafana-operator#grafana)
```
# oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/grafana-instance-for-cnsa.yaml

```

For more options https://github.com/grafana-operator/grafana-operator/blob/master/documentation/deploy_grafana.md#deploying-grafana
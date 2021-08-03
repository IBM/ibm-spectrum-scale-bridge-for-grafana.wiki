```
oc new-project grafana-for-cnsa

oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/operator-group.yaml
oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/grafana-operator-subscription.yaml

```
```
# oc get subs -n grafana-for-cnsa
NAME                            PACKAGE            SOURCE                CHANNEL
grafana-operator-subscription   grafana-operator   community-operators   alpha
```
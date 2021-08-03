```
# oc new-project grafana-for-cnsa

# oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/operator-group.yaml
# oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/example_deployment_scripts/grafana_deployment/grafana-operator-subscription.yaml

```
```
# oc get subs -n grafana-for-cnsa
NAME                            PACKAGE            SOURCE                CHANNEL
grafana-operator-subscription   grafana-operator   community-operators   alpha
```
Alternatively you can [install the Grafana operator using the OpenShift Container Platform web console](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Deploying-Grafana-Operator-from-OperatorHub-using-the-OpenShift-web-console).

For more information check the OpenShift documentation about [Adding Operators to a cluster](https://docs.openshift.com/container-platform/4.7/operators/admin/olm-adding-operators-to-cluster.html)
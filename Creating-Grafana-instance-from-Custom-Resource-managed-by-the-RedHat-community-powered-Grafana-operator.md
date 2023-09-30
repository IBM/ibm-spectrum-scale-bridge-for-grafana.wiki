Make sure you have installed the RedHat community powered Grafana operator in your environment. Otherwise follow this [instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Installing--RedHat-community-powered-Grafana-operator-from-OperatorHub) before you proceed with the next step.

Create the **"grafana-for-cnsa"** instance from the Custom Resource type [Grafana](https://github.com/grafana-operator/grafana-operator/blob/master/bundle/manifests/grafana.integreatly.org_grafanas.yaml) available by the RedHat community powered Grafana operator supported Custom Resources:

	Commands:
	```console
	NAMESPACE=grafana-for-cnsa
	```
	```console
	oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/openshift_deployment_scripts/examples_for_grafana-operator_v5/grafana_deployment/grafana-instance-for-cnsa-v5.yaml --namespace=$NAMESPACE
	```
	Example output:
	```console
	[root@api.helene.cp.fyre.ibm.com ~]# oc get Grafana
	NAME               STAGE      STAGE STATUS   AGE
	grafana-for-cnsa   complete   success        21s
	```
	


For more info about the configuration properties accepted by the Grafana Custom Resource please read the article [deploying-grafana](https://grafana-operator.github.io/grafana-operator/docs/grafana/) from the community documentation.
If you are running a Kubernetes cluster without OpenShift platform, please continue with the [Deploying Grafana Operator from OperatorHub on k8s cluster](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Deploying-Grafana-Operator-from-OperatorHub-on-k8s-cluster) instructions

1. Check the Grafana operator available on the OpenShift cluster
	
	Command:
	```console
	oc get packagemanifests -n openshift-marketplace |grep grafana
	```
	Example output:
	```console
	[root@api.helene.cp.fyre.ibm.com ~]# oc get packagemanifests -n openshift-marketplace |grep grafana
	grafana-operator                                     Community Operators   34d
	```
	
	**Note**: if the grafana-operator resource is not listed, follow [this troubleshooting guide](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Missing-Grafana-Operator-on-OpenShift-cluster) to find the possible issue.

2. Create the OperatorGroup and the Subscription object in the namespace you are going to deploy a Grafana instance for a CNSA cluster

	Commands:
	```console
	NAMESPACE=grafana-for-cnsa
	```
	```console
	echo $NAMESPACE
	```
	```console
	oc new-project $NAMESPACE
	```
	```console
	oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/openshift_deployment_scripts/examples_for_grafana-operator_v5/grafana_deployment/operator-group-v5.yaml --namespace=$NAMESPACE
	```
	```console
	oc apply -f https://raw.githubusercontent.com/IBM/ibm-spectrum-scale-bridge-for-grafana/master/examples/openshift_deployment_scripts/examples_for_grafana-operator_v5/grafana_deployment/subscription-grafana-operator-v5.yaml --namespace=$NAMESPACE
	```

3. Check the Grafana operator have been added to the Operator Subscriptions

	Command:
	```console
	oc get subs -n $NAMESPACE
	```
	Example output:
	```console
	[root@api.helene.cp.fyre.ibm.com ~]# oc get subs -n $NAMESPACE
	NAME                            PACKAGE            SOURCE                CHANNEL
	grafana-operator-subscription   grafana-operator   community-operators   v5
	```

Alternatively you can [install the Grafana operator using the OpenShift Container Platform web console](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Deploying-Grafana-Operator-from-OperatorHub-using-the-OpenShift-web-console).

For more information check the OpenShift documentation about [Adding Operators to a cluster](https://docs.openshift.com/container-platform/4.13/operators/admin/olm-adding-operators-to-cluster.html)
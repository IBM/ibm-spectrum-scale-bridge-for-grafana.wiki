Starting with CNSA 5.1.1.3 the IBM Spectrum Scale performance monitoring bridge for Grafana could be deployed as a Custom Resource within the IBM Spectrum Scale Container Native Storage Access (CNSA) cluster via the IBM Spectrum Scale Operator. Please check [Configuring the IBM Spectrum Scale container native cluster custom resources](https://www.ibm.com/docs/en/scalecontainernative?topic=resources-cluster) documentation, for the detailed instructions how to enable the deployment of the grafanaBridge Custom Resource.

You still need to deploy a Grafana instance and add the IBM Spectrum Scale performance monitoring bridge for Grafana to the Grafana Datasource manually.
To solve this problem, you can use the [RedHat community-powered Grafana operator](https://operatorhub.io/operator/grafana-operator) provided by Openshift OperatorHub. The work to be done can be broken down into the following steps:

* [Installing Grafana Operator from OperatorHub](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Installing--RedHat-community-powered-Grafana-operator-from-OperatorHub)
* [Creating Grafana instance](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator)
* [Creating Grafana Data Source](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Creating-Grafana-Datasorce-instance-from-Custom-Resource-managed-by-the-RedHat-community-powered-Grafana-operator)
* [Provisioning simple Grafana Dashboard](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Provisioning-a-simple-example-dashboard-to-your-Grafana-instance-monitoring-a-CNSA-cluster-and-running-in-a-k8s-OCP-environment)  


**NOTE:** All deployment scripts are stored in the sub-folder [examples/openshift_deployment_scripts](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/openshift_deployment_scripts), and could be invoked directly during performing the steps above. 
	
**_All examples used here are based on Grafana-Operator version 5 requirements._**. For version 4 please use the scripts from [examples/openshift_deployment_scripts/examples_for_grafana-operator_v4](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/tree/master/examples/openshift_deployment_scripts/examples_for_grafana-operator_v4).

You might be interested in reading the following articles:
* [Exploring Grafana WEB interface for a CNSA project in a k8s OCP environment](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Exploring-Grafana-WEB-interface-for-CNSA-project-in-a-k8s-OCP-environment)


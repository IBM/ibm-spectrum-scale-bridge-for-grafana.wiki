The Grafana application host URL is stored in the grafana-route instance.

	Example output:
	```console
	oc get route -n $NAMESPACE
	NAME            HOST/PORT                                                PATH   SERVICES          PORT   TERMINATION   WILDCARD
	grafana-route   grafana-route-grafana-for-cnsa.apps.hw.cp.fyre.ibm.com          grafana-service   3000   edge          None
	```
In a browser put the 'HOST/PORT' URL to open a Grafana user interface. Click on ‘Sign In’ from the bottom left menu of Grafana, and log in using the default username and password configured earlier(root/secret). 

[[/images/Openshift/grafana_ui_login_view.png]]

Click on Configuration > Data Sources in the side menu and you’ll be taken to the data sources page where you can review and test grafana-bridge datasource settings.


[[/images/Openshift/grafana_ui_datasource_view.png]]

[[/images/Openshift/grafana_ui_datasource_settings.PNG]]


In the OpenTSDB settings make sure the version "2.3" is selected. Finally click on 'Save & Test' button.

[[/images/Openshift/grafana_ui_datasource_editor.png]]

Now you can [import](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Provision-a-simple-example-dashboard-to-your-Grafana-instance-monitoring-a-CNSA-cluster-and-running-in-a-k8s-OCP-environment) some predefined Grafana dashboards or create your own.

In the Grafana web interface sidebar, hover the cursor over Dashboards (squares) icon, and then click Manage. The simple dashboard is listed as member of the **my-folder** folder.

[[/images/Openshift/dashboards_manager_view.PNG]]

Click on the dashboard name (simple) to open this dashboard.

[[/images/Openshift/simple_dashboard_ocp.PNG]]

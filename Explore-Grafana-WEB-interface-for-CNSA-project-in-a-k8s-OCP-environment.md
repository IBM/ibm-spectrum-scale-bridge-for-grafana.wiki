```
oc get route -n $NAMESPACE
NAME            HOST/PORT                                                PATH   SERVICES          PORT   TERMINATION   WILDCARD
grafana-route   grafana-route-grafana-for-cnsa.apps.hw.cp.fyre.ibm.com          grafana-service   3000   edge          None
```
In a browser put the 'Requested Host' URL to open a Grafana user interface. Click on ‘Sign In’ from the bottom left menu of Grafana, and log in using the default username and password configured earlier(root/secret). 

[[/images/Openshift/grafana_ui_login_view.png]]

Click on Configuration > Data Sources in the side menu and you’ll be taken to the data sources page where you can review and test grafana-bridge datasource settings.


[[/images/Openshift/grafana_ui_datasource_view.png]]

[[/images/Openshift/grafana_ui_datasource_tls_settings.view.PNG]]

[[/images/Openshift/grafana_ui_datasource_tls_settings_edit.png]]

```
BRIDGEPOD=`oc get po -n ibm-spectrum-scale |grep grafana-bridge -m 1| awk '{print $1;}'`
```
```
echo $BRIDGEPOD
ibm-spectrum-scale-grafana-bridge-f6c96cf76-qfsc2
```
```
oc exec $BRIDGEPOD -c grafanabridge -n ibm-spectrum-scale -- cat /etc/bridge_ssl/certs/tls.crt`
```
```
oc exec $BRIDGEPOD -c grafanabridge -n ibm-spectrum-scale -- cat /etc/bridge_ssl/certs/tls.key
```

In the OpenTSDB settings make sure the version "2.3" is selected. Finally click on 'Save & Test' button.

[[/images/Openshift/grafana_ui_datasource_editor.png]]

Now you can [import](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Provision-a-simple-example-dashboard-to-your-Grafana-instance-monitoring-a-CNSA-cluster-and-running-in-a-k8s-OCP-environment) some predefined Grafana dashboards or create your own.
1. Create a new project, for example: my-grafana

```console
[root@mycluster-inf ~]# oc new-project my-grafana
Now using project "my-grafana" on server "https://api.mycluster.os.fyre.ibm.com:6443".

```

2. Navigate to OperatorHub and select the community-powered Grafana Operator. Press Continue to accept the disclaimer, press Install, and press Subscribe to accept the default configuration values and deploy to the my-grafana namespace.

[[/images/Openshift/operator_hub.png]]

Within some time, the Grafana operator will be made available in the my-grafana namespace.

[[/images/Openshift/grafana-operator-installed.png]]

You can also verify the grafana operator successfully installed in the 'my-grafana' namespace using command line

```console
[root@mycluster-inf ~]# oc get po -n my-grafana
NAME                                READY   STATUS    RESTARTS   AGE
grafana-operator-857c86c65d-62t7m   1/1     Running   0          78s

```

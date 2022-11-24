1. Install Operator Lifecycle Manager (OLM), a tool to help manage the Operators running on your cluster.
```
$ curl -sL https://github.com/operator-framework/operator-lifecycle-manager/releases/download/v0.22.0/install.sh | bash -s v0.22.0
```

2. Install the operator by running the following command:
```
$ kubectl create -f https://operatorhub.io/install/grafana-operator.yaml
```
This Operator will be installed in the **"my-grafana-operator"** namespace and will be usable from **this namespace only**.

3. After install, watch your operator come up using next command.
```
$ kubectl get csv -n my-grafana-operator
```


Related reference material:
* [Grafana Operator documentation on OpertorHub](https://operatorhub.io/operator/grafana-operator)
* [Grafana Operator Repository on GitHub](https://github.com/grafana-operator/grafana-operator)
* [How do I install an Operator from OperatorHub.io?](https://operatorhub.io/how-to-install-an-operator#How-do-I-install-an-Operator-from-OperatorHub.io?)
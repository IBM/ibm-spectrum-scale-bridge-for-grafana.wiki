IMPORTANT The IBM Storage Scale system must run 5.1.1 or above.


### On a host running docker/podman perform the following steps:


1. Clone this repository using git in your favourite directory

```shell
# git clone https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana.git grafana_bridge
```


2. Create the bridge container image

```shell
# cd grafana_bridge

# podman build --format=docker -t bridge_image:latest .
```
**Note:** If you are using docker instead of podman to build images, you can skip the --format=docker parameter.


3. Create a share of the ZIMonSensors.cfg file from the pmcollector node

The ZIMonSensors.cfg file located in the /opt/IBM/zimon folder on the pmcollector node must be mounted in the bridge container at startup. Make sure that /opt/IBM/zimon/ZIMonSensors.cfg is shared with the host on which you want to run the bridge container. 


4. Start the bridge in a container, for example, listening on the OpenTSDB HTTP port

```shell
# podman run -dt -p 4242:4242 -e "SERVER=9.XXX.XXX.XXX" -e "PORT=4242" -e "BASICAUTHPASSW=XXXXXXXXXXXXXXXXXXXXXXX" -e "APIKEYVALUE=XXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" --mount type=bind,src=/opt/IBM/zimon/ZIMonSensors.cfg,target=/opt/IBM/zimon/ZIMonSensors.cfg,ro=true --pod new:my-pod --name grafana_bridge bridge_image:latest
         
# podman logs grafana_bridge
2024-04-15 13:08 - MainThread                               - INFO     -  *** IBM Storage Scale bridge for Grafana - Version: 8.0.0 ***
2024-04-15 13:08 - MainThread                               - INFO     - Successfully retrieved MetaData
2024-04-15 13:08 - MainThread                               - INFO     - Received sensors:CPU, DiskFree, GPFSBufMgr, GPFSFilesystem, GPFSFilesystemAPI, GPFSNSDDisk, GPFSNSDFS, GPFSNSDPool, GPFSNode, GPFSNodeAPI, GPFSRPCS, GPFSVFSX, GPFSWaiters, IPFIX, Load, Memory, Netstat, Network, TopProc, CTDBDBStats, CTDBStats, SMBGlobalStats, SMBStats, GPFSDiskCap, GPFSFileset, GPFSInodeCap, GPFSPool, GPFSPoolCap
2024-04-15 13:08 - MainThread                               - INFO     - Initial cherryPy server engine start have been invoked. Python version: 3.9.18 (main, Jan  4 2024, 00:00:00)
[GCC 11.4.1 20230605 (Red Hat 11.4.1-2)], cherryPy version: 18.9.0.
2024-04-15 13:08 - MainThread                               - INFO     - Registered applications:
 OpenTSDB Api listening on Grafana queries
2024-04-15 13:08 - MainThread                               - INFO     - server started

```

Now you can add the host running the bridge container to the Grafana monitoring Datasource list.



### Using HTTPS(SSL) connection for the IBM Storage Scale Performance Monitoring Bridge running in a container

1. Follow the instructions [Generate SSL certificates](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-HTTPS%28SSL%29-connection-for-the-IBM-Spectrum-Scale-bridge-for-Grafana#generate-ssl-certificates) to generate a private ssl key and a ssl certificate

2. Start the bridge running in a container:

```shell
# podman run -dt -p 4242:4242,8443:8443 -e "SERVER=9.XXX.XXX.XXX" -e "APIKEYVALUE=XXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" -e "PORT=8443" -e "PROTOCOL=https" -e "TLSKEYPATH=/etc/bridge_ssl/certs" -e "TLSKEYFILE=privkey.pem" -e "TLSCERTFILE=cert.pem" -v /tmp:/var/log/ibm_bridge_for_grafana -v /etc/bridge_ssl/certs:/etc/bridge_ssl/certs --mount type=bind,src=/opt/IBM/zimon/ZIMonSensors.cfg,target=/opt/IBM/zimon/ZIMonSensors.cfg,ro=true --pod new:my-bridge-ssl-test-pod --name bridge-ssl-test bridge_image:latest

# podman logs bridge-ssl-test
2021-04-25 16:05 - INFO     -  *** IBM Spectrum Scale bridge for Grafana - Version: 7.0 ***
2021-04-25 16:05 - INFO     - Successfully retrieved MetaData
2021-04-25 16:05 - INFO     - Received sensors:CPU, DiskFree, GPFSFilesystem, GPFSFilesystemAPI, GPFSNSDDisk, GPFSNSDFS, GPFSNSDPool, GPFSNode, GPFSNodeAPI, GPFSRPCS, GPFSVFSX, GPFSWaiters, Load, Memory, Netstat, Network, TopProc, CTDBDBStats, CTDBStats, SMBGlobalStats, SMBStats, GPFSDiskCap, GPFSFileset, GPFSInodeCap, GPFSPool, GPFSPoolCap
2021-04-25 16:05 - INFO     - Initial cherryPy server engine start have been invoked. Python version: 3.6.8 (default, Aug 18 2020, 08:33:21)
[GCC 8.3.1 20191121 (Red Hat 8.3.1-5)], cherryPy version: 18.6.0.
2021-04-25 16:05 - INFO     - server started
```



### Run the IBM Storage Scale Performance Monitoring Bridge as Prometheus exporter  in a container

1. Follow the instructions [Generate SSL certificates](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-HTTPS%28SSL%29-connection-for-the-IBM-Spectrum-Scale-bridge-for-Grafana#generate-ssl-certificates) to generate a private ssl key and a ssl certificate

2. Start the bridge running in a container:

```shell
# podman run -dt -p 9250:9250 -e "SERVER=9.XXX.XXX.XXX" -e "APIKEYVALUE=XXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX" -e "PROMETHEUS=9250" -e "TLSKEYPATH=/etc/bridge_ssl/certs" -e "TLSKEYFILE=privkey.pem" -e "TLSCERTFILE=cert.pem" -v /tmp:/var/log/ibm_bridge_for_grafana -v /etc/bridge_ssl/certs:/etc/bridge_ssl/certs --mount type=bind,src=/home/zimon/ZIMonSensors.cfg,target=/opt/IBM/zimon/ZIMonSensors.cfg,ro=true --pod new:my-bridge --name prometheus-exporter bridge_image:latest

# podman logs prometheus-exporter
2024-03-12 20:47 - MainThread                               - INFO     -  *** IBM Storage Scale bridge for Grafana - Version: 8.0.0 ***
2024-03-12 20:47 - MainThread                               - INFO     - Successfully retrieved MetaData
2024-03-12 20:47 - MainThread                               - INFO     - Received sensors:CPU, DiskFree, GPFSBufMgr, GPFSFilesystem, GPFSFilesystemAPI, GPFSNSDDisk, GPFSNSDFS, GPFSNSDPool, GPFSNode, GPFSNodeAPI, GPFSRPCS, GPFSVFSX, GPFSWaiters, IPFIX, Load, Memory, Netstat, Network, TopProc, CTDBDBStats, CTDBStats, NFSIO, SMBGlobalStats, SMBStats, GPFSDiskCap, GPFSFileset, GPFSFilesetQuota, GPFSInodeCap, GPFSPool, GPFSPoolCap
2024-03-12 20:47 - MainThread                               - INFO     - Initial cherryPy server engine start have been invoked. Python version: 3.9.18 (main, Jan  4 2024, 00:00:00)
[GCC 11.4.1 20230605 (Red Hat 11.4.1-2)], cherryPy version: 18.9.0.
2024-03-12 20:47 - MainThread                               - INFO     - Registered applications:
 Prometheus Exporter Api listening on Prometheus requests
2024-03-12 20:47 - MainThread                               - INFO     - server started
```



### Using a custom config.ini file at container runtime

You could skip passing configuration parameters as environment variables when the container starts. Instead, make a copy of the config.ini file, adjust it with your own settings, and mount that customized file into the container when you run it.

```shell

// create scale_grafana api key on scale cluster

# mmperfmon config add --apikey scale_grafana



// perform image building steps

# git clone https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana.git bridge_latest

# cd bridge_latest

# podman build --format=docker -t bridge_image:latest .



// make sure ZIMonSensors.cfg from pmcollector could be read from share folder /home/zimon/

// generate ssl key and certificate

# openssl genrsa -out privkey.pem 2048

# openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/bridge_ssl/certs/privkey.pem -out /etc/bridge_ssl/certs/cert.pem
 
 
  
// create custom config.ini from template and specify at least mandatory parameters

# cp source/config.ini /home/config/config_custom.ini

# vi /home/config/config_custom.ini


[opentsdb_plugin]
# Port number the bridge listening on for Grafana data requests over
# OpentTSDB plugin
#
# 4242 - for HTTP connections
# 8443 - for HTTPS connections
# (Default: 4242)
port = 8443

[prometheues_exporter_plugin]
# Port number the bridge listening on for Prometheus server requests;
prometheus = 9250

[connection]
# Protocol (http, https)
protocol = https

[tls]
# Directory path of tls key and cert file location
tlsKeyPath = /etc/bridge_ssl/certs

# Name of tls private key file
tlsKeyFile = privkey.pem

# Name of tls certificate file
tlsCertFile = cert.pem


[server]
# The host name or ip address of the pmcollector node
server = <pmcollector node ip>

# The https port to use
serverPort = 9980

# The name of REST HTTPS API key name
apiKeyName = scale_grafana

# The REST HTTPS API key value, f.e:
apiKeyValue = <scale_grafana api key value>



// start container

# podman run -dt -p 8443:8443,9250:9250 -v /etc/bridge_ssl/certs:/etc/bridge_ssl/certs --mount type=bind,src=/home/zimon/ZIMonSensors.cfg,target=/opt/IBM/zimon/ZIMonSensors.cfg,ro=true --mount  type=bind,src=/home/config/config_custom.ini,target=/opt/IBM/bridge/config.ini,ro=true --tz CET --pod new:my-bridge-pod --name bridge-test bridge_image:latest

```


### Generating Prometheus Configuration for the Bridge Running in a Container

When running the bridge inside a container with port publishing (e.g. `-p 9250:9250`), querying the `/prometheus.yml` or `/scrape_configs.yml` endpoint without parameters causes the bridge to detect its internal container IP address (such as `10.88.1.14` in Podman bridge networking):

```shell
# podman container inspect -f '{{.NetworkSettings.IPAddress}}' bridge-ssl-auth-test
10.88.1.14
```

Because an external Prometheus server cannot route directly to the container's private virtual IP and must instead scrape the container **host's IP or FQDN** (where port 9250 is published), pass the `target` query parameter to override the scrape target address in the generated YAML.

#### 1. Start the container with published ports and configuration:

```shell
# podman run -dt -p 4242:4242,9250:9250 \
  --mount type=bind,src=/home/zimon/ZIMonSensors.cfg,target=/opt/IBM/zimon/ZIMonSensors.cfg,ro=true \
  --mount type=bind,src=/home/config/config_v9.0.2.ini,target=/opt/IBM/bridge/config.ini,ro=true \
  -v /tmp:/var/log/ibm_bridge_for_grafana \
  --tz CET \
  --pod new:my-bridge-ssl-auth-test-pod \
  --name bridge-ssl-auth-test \
  scale_bridge:test_9.1.3
```

#### 2. Fetch the Prometheus configuration with target override:

* **Default (Container-internal IP):**
  Querying without `target` defaults to the container's internal IP (`10.88.1.14:9250`):
  ```shell
  # curl http://localhost:9250/prometheus.yml -u scale_admin:MyStrongPassword!
  ```

* **Correct (Host IP override):**
  Pass `?target=<host-ip>` to generate targets reachable by Prometheus:
  ```shell
  # curl "http://<host-ip>:9250/prometheus.yml?target=<host-ip>" -u scale_admin:MyStrongPassword!
  ```

  Example output snippet:
  ```yaml
  scrape_configs:
    - basic_auth:
        password: MyStrongPassword!
        username: scale_admin
      honor_timestamps: true
      job_name: GPFSFilesystem
      metrics_path: /metrics_gpfs_filesystem
      scheme: http
      scrape_interval: 10s
      static_configs:
        - targets:
            - <host-ip>:9250
  ```

* **Modular scrape configuration files (`/scrape_configs.yml`):**
  ```shell
  # curl -sf "http://<host-ip>:9250/scrape_configs.yml?target=<host-ip>&job_suffix=_clusterA" \
         -u scale_admin:MyStrongPassword! \
         -o /etc/prometheus/scrape_configs/scale_clusterA.yml
  ```
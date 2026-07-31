
#### Related helpful media content

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/a2uICbUhOkI/0.jpg)](https://www.youtube.com/watch?v=a2uICbUhOkI)



#### Step 1. Ensure that IBM Storage Scale meets prerequisite conditions

The IBM Storage Scale system must run 5.1.9.4 or above. For older releases please check the [SUPPORT_ MATRIX](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/docs/SUPPORT_MATRIX.md) containing an overview about all grafana-bridge versions and related backend code levels.

The bridge works in permanent communication with the pmcollector. Therefore it is recommended to install and run this tool directly on a pmcollector node.

In a multi-collector environment, there is no need to run the bridge on each pmcollector node separately, provided that they are configured in federated mode. Federation basically allows pmcollectors to connect and collaborate with their peer pmcollectors. If the peers have been specified, any query for measurement data must be directed to any of the pmcollectors listed in the peer definition. The chosen pmcollector will collect and assemble a response based on all relevant data from all pmcollectors. For more information, please read [Performance Monitoring tool overview](https://www.ibm.com/docs/en/storage-scale/5.1.8?topic=monitoring-using-performance-tool).

On the pmcollector node the [CherryPy](https://cherrypy.dev/) Python package needs to be installed. For getting CherryPy packages on your machine follow [this](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Setup-CherryPy) instructions. **It is important to note** that the IBM Storage Scale Bridge for Grafana requires **Python to be at a minimum level of 3.8 (recommended 3.9)**. Read [What to do if your system is on Python < 3.8](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/What-to-do-if-your-system-is-on-a-Python-version-lower-than-3.8) for a possible solution.



#### Step 2. Meet the considerations for access control and secure communication

To query performance data from the pmcollector, the IBM Storage Scale Bridge for Grafana (grafana-bridge) requires API key authentication. Follow the step 1 & 2 in the [Configuring performance monitoring API key instructions](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configuring-a-performance-monitoring-API-key-for-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge) to generate an API key for the Grafana Bridge application.

For HTTP REST API requests from Grafana to the grafana-bridge (Datasource), [Basic Authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) is enabled by default. You will be required to provide basic authentication credentials when configuring grafana-bridge and Grafana.
Generate a Base64-encoded password string, f.e using CLI:

```shell

$ echo "MyVeryStrongPassw0rd!" |base64
TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==

```

You can increase the security of communication between Grafana and Grafana Bridge by switching to the HTTPS protocol. In this case, you will need to generate an SSL key and certificate. For more details, please read [How to setup HTTPS(SSL) connection for the IBM  Storage Scale bridge for Grafana](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/How-to-setup-HTTPS%28SSL%29-connection-for-the-IBM-Spectrum-Scale-bridge-for-Grafana#generate-ssl-certificates).

[[/images/grafana_bridge_access_control.png]]



#### Step 3. Set up the IBM Storage Scale Performance Monitoring Bridge

Download the [latest version](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/releases) in your favourite directory on the pmcollector node. 

Alternatively you can clone the source code including not published changes (This is not recommended way for environments in Production):

```shell
# git clone https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana.git grafana-bridge

```

Depending on whether you want to display the IBM Storage Scale metrics directly in the Grafana dashboard or export them to the Prometheus database, you must enable the corresponding communication port in the config.ini file. You can also monitor the performance data simultaneously with Grafana and write it to the Prometheus database.

IBM Storage Scale Performance Monitoring bridge for Grafana could be configured via command-line flags or a configuration file (config.ini).
To view all available command-line flags, run 

```shell
# cd ./grafana-bridge/source/

# python3 zimonGrafanaIntf.py -h

```

If the expected mandatory parameters are not passed through command-line flags, grafana-bridge tries to parse them from the config.ini file.
This file is located in the _./grafana-bridge/source_ directory by default. You can use the _--configFile_ flag to specify a different configuration file. Read [Configurable bridge settings](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configurable-bridge-settings) for more information.

Open the config.ini in the write mode

```shell
# vi ./grafana-bridge/source/config.ini

```
Uncomment the port in the "OpenTSDB API Connection Defaults" section if you want to analyse the metrics with Grafana. 

```
##################### OpenTSDB API Connection Defaults ########################
[opentsdb_plugin]
# Port number the bridge listening on for Grafana data requests over
# OpentTSDB plugin
# 
# 4242 - for HTTP connections 
# 8443 - for HTTPS connections 
# (Default: 4242)
# port = 4242
```

To activate the Prometheus Exporter, change the settings in the "Prometheus Exporter API Connection Defaults" section.

```
##################### Prometheus Exporter API Connection Defaults #############
[prometheues_exporter_plugin]
# Port number the bridge listening on for Prometheus server requests;
# prometheus = 9250
```
The IBM Storage Scale Performance Monitoring bridge for Grafana provides several configuration options for secure HTTP/S communication. The default protocol is set to HTTP with Basic Authentication. Comment in the "user_name" and "password" settings. Update these with your preferred username and the Base64-encoded password string that you generated earlier.

```
##################### API Basic Authentication ################################
[basic_auth]
# Basic authentication is enabled by default.
# It is recommended to leave Basic Authentication enabled, especially when 
# connecting via HTTP. The bridge will validate the username and password 
# from `Authorization` header of every incoming http request.
enabled = True

# user name used for bridge api http/s basic authentication
username = scale_admin

# Base64 encoded password string used for bridge api http/s basic authentication
# Example string encoding via cli:
#   $ echo "MyVeryStrongPassw0rd!" |base64
#   TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
#
password = TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg==
#
# alternatively you can store a Base64 encoded string in a file
# and specify the file location as the basic authentication password, f.e:
#   password = /etc/bridge_auth/basic_scale-21
```

You can increase the security of API communication by switching to the HTTPS protocol. In this case you will need to generate an SSL key and certificate and specify their location in the API SSL OAuth section.

```
##################### API SSL OAuth ############################################
[tls]
# Directory path of tls key and cert file location
tlsKeyPath = /etc/bridge_ssl/certs

# Name of tls private key file
tlsKeyFile = privkey.pem

# Name of tls certificate file
tlsCertFile = cert.pem
```




#### Step 4. Start the IBM Storage Scale Performance Monitoring Bridge

Start the bridge application by issuing:

```shell
# cd ./grafana-bridge/source/

# python3 zimonGrafanaIntf.py --apiKeyValue
```

You will be prompted by a command line interface to provide the 'password'. Enter the scale_grafana API key value, that you have generated during Step 2. You can also pass the key value directly (not recommended) by the zimonGrafanaIntf.py script invocation following the '--apiKeyValue' input parameter name. Alternatively, store the key value in the config.ini file. 

```shell
##################### GPFS Server ###############################################


# The name of REST HTTPS API key name
apiKeyName = scale_grafana

# The REST HTTPS API key value, f.e:
apiKeyValue = e40960c9-de0a-4c75-bc71-0bcae6db23b2

#
# alternatively you can store a string of 32 hexadecimal digits in a file
# and specify the file location as the REST HTTPS API key value, f.e:
#   apiKeyValue = /etc/bridge_ssl/apikey_scale-21
```

For more options configuring and invoking the API key for an IBM Storage Scale Performance Monitoring Bridge please read the [WiKi](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Configuring-a-performance-monitoring-API-key-for-the-IBM-Spectrum-Scale-Performance-Monitoring-Bridge) article.

You can also set up the systemd service to automatically start and stop the IBM Storage Scale Bridge for Grafana during system startup/shutdown. Read more about enabling the provided grafana-bridge.service file [here](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/wiki/Start-stop-and-restart-the-IBM-Storage-Scale-Bridge-for-Grafana-using-systemd).

If the bridge did establish the connection to the specified pmcollector and the initialization of the metadata was performed successfully, you should get the message "server started" at the end of line. 

```shell
2025-07-12 13:45 - MainThread                               - INFO     -  *** IBM Storage Scale bridge for Grafana - Version: 8.0.6 ***
2025-07-12 13:45 - MainThread                               - INFO     - Successfully retrieved MetaData
2025-07-12 13:45 - MainThread                               - INFO     - Received sensors:CPU, DiskFree, GPFSBufMgr, GPFSFilesystem, GPFSFilesystemAPI, GPFSNSDDisk, GPFSNSDFS, GPFSNSDPool, GPFSNode, GPFSNodeAPI, GPFSRPCS, GPFSTSCOM, GPFSVFSX, GPFSWaiters, GPFSmmhealth, IPFIX, Load, Memory, Netstat, Network, TopProc, CTDBDBStats, CTDBStats, SMBGlobalStats, SMBStats, GPFSDiskCap, GPFSFileset, GPFSInodeCap, GPFSPool, GPFSPoolCap
2025-07-12 13:45 - MainThread                               - INFO     - Initial cherryPy server engine start have been invoked. Python version: 3.9.18 (main, Jan 24 2024, 00:00:00)
[GCC 11.4.1 20231218 (Red Hat 11.4.1-3)], cherryPy version: 18.10.0.
2025-07-12 13:45 - MainThread                               - INFO     - Registered applications:
 OpenTSDB Api listening on Grafana queries,
 Prometheus Exporter Api listening on Prometheus requests,
 Prometheus Config Generator Api
2025-07-12 13:45 - MainThread                               - INFO     - server started

```

Otherwise check the zserver.log stored in the zimonGrafanaIntf  directory.  Additionally, check the pmcollector service running properly by issuing:

```shell
# systemctl status pmcollector
```



IBM Spectrum Scale bridge for Grafana has a number of configuration options that you can specify in the `config.ini` configuration file or specified using environment variables.

## Comments in a config.ini file

Hash sign (the `#` char) is used to comment out lines in a `config.ini` file. If you want to change a setting, you must delete the hash sign (`#`) in a front of the setting before it will work.

**Example**

```
[tls]
# Directory path of tls key and cert file location
#tlsKeyPath = /etc/bridge_cert/
```

> **Note:** You must restart the IBM Spectrum Scale bridge for Grafana for any configuration changes to take effect.
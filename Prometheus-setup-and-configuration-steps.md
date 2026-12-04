# Prometheus Setup and Configuration Steps

This repository provides a script to automate the installation and configuration of Prometheus. The script must be executed on the node where you intend to deploy Prometheus. This script is independent of the operating system and works across RHEL, Ubuntu, and SLES distributions. To check for the supported versions, refer to the [SUPPORT_MATRIX](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/docs/SUPPORT_MATRIX.md) documentation.

## Configuration

Before running the script, update the following variables to match your environment:

- **PROM_VERSION**: `latest` (default) or specific version
- **PROTOCOL**: `http` or `https` (default: `https`)
- **BRIDGE_NODE**: Grafana bridge setup node IP
- **BRIDGE_USER**: `root` (default) or user with sudo privileges

## Usage

Ensure the script has execution permissions:

```bash
sudo chmod +x ./install_and_configure_prometheus.sh
```

Run the script on the target node:

```bash
./install_and_configure_prometheus.sh
```

## Installation Script (`prometheus.sh`)

```bash
#!/bin/bash
# Automated Prometheus tarball installation and setup for RHEL
set -e

read -p "Enter Prometheus version (default: latest): " PROM_VERSION
PROM_VERSION=${PROM_VERSION:-latest}

read -p "Enter protocol (http/https, default: https): " PROTOCOL
PROTOCOL=${PROTOCOL:-https}

read -p "Enter Grafana bridge node IP: " BRIDGE_NODE

[ -f /etc/os-release ] && . /etc/os-release || { echo "Cannot detect OS."; exit 1; }
echo "Detected OS: $ID"

case "$ID" in
  rhel|centos|fedora)
    sudo yum install -y curl tar
    ;;
  ubuntu|debian)
    sudo apt-get update && sudo apt-get install -y curl tar
    ;;
  sles)
    sudo zypper install -y curl tar
    ;;
  *) echo "Unsupported OS: $ID"; exit 1 ;;
esac

if command -v prometheus >/dev/null 2>&1; then
    echo "Prometheus is already installed. Skipping installation."
else
    if [ "$PROM_VERSION" = "latest" ]; then
        CUT_PATH=$(command -v cut || echo "/usr/bin/cut")
        TARBALL_URL=$(curl -s https://api.github.com/repos/prometheus/prometheus/releases/latest \
            | grep '"browser_download_url":' \
            | grep 'linux-amd64.tar.gz' \
            | $CUT_PATH -d '"' -f4)
    else
        TARBALL_URL="https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz"
    fi
    
    TARBALL_FILE=$(basename "$TARBALL_URL")
    echo "Downloading $TARBALL_FILE..."
    curl -LO "$TARBALL_URL"

    tar -xzf "$TARBALL_FILE"
    DIR_NAME=$(basename "$TARBALL_FILE" .tar.gz)

    cp "$DIR_NAME"/{prometheus,promtool} /usr/local/bin/

    if ! id prometheus >/dev/null 2>&1; then
        useradd -m -s /bin/false prometheus
    fi
    mkdir -p /etc/prometheus /var/lib/prometheus /var/log/prometheus
    chown prometheus /etc/prometheus /var/lib/prometheus /var/log/prometheus
fi

BRIDGE_USER="root"  # or another user with sudo privileges
ssh ${BRIDGE_USER}@${BRIDGE_NODE} bash -s <<'EOF'
set -e
if ! systemctl is-active --quiet firewalld; then
  echo "Starting firewalld..."
  systemctl enable --now firewalld
fi

if ! firewall-cmd --query-port=9250/tcp >/dev/null 2>&1; then
  firewall-cmd --permanent --add-port=9250/tcp
  firewall-cmd --reload
fi
EOF

BRIDGE_URL="${PROTOCOL}://${BRIDGE_NODE}:9250/prometheus.yml"
TMP_PROM_FILE="/tmp/prometheus.yml"
if [ "$PROTOCOL" = "https" ]; then
  curl -s "$BRIDGE_URL" -k -o "$TMP_PROM_FILE"
  # copy SSL certs from bridge node to local
  SSL_DIR="/etc/grafanabridge/ssl/certs"
  sudo mkdir -p "$SSL_DIR"
  scp -r ${BRIDGE_USER}@${BRIDGE_NODE}:/etc/grafanabridge/ssl/certs/* "$SSL_DIR/"
  sudo chown prometheus "$SSL_DIR"/*
  echo "SSL certificates copied to $SSL_DIR and permissions set."
else
  AUTH="scale_admin:TXlWZXJ5U3Ryb25nUGFzc3cwcmQhCg=="
  curl -s "$BRIDGE_URL" -u "$AUTH" -o "$TMP_PROM_FILE"
fi

# Validate Prometheus config file
if command -v promtool >/dev/null 2>&1; then
    echo "Validating Prometheus config with promtool..."
    if ! promtool check config "$TMP_PROM_FILE"; then
        echo "Prometheus config validation failed with promtool."
    else
        echo "Prometheus config validation successful with promtool."
    fi
else
    echo "promtool not found. Falling back to PyYAML for syntax validation..."
    python3 -c "import yaml" 2>/dev/null || {
      echo "PyYAML not installed. Please install to proceed further."
      exit 1
    }

    python3 - <<PYCODE
import yaml, sys
try:
    yaml.safe_load(open("$TMP_PROM_FILE"))
    print("YAML validation successful (PyYAML).")
except Exception as e:
    print("YAML validation failed:", e)
    sys.exit(1)
PYCODE
fi

PROM_FILE="/etc/prometheus/prometheus.yml"
mv "$TMP_PROM_FILE" "$PROM_FILE"
chown prometheus "$PROM_FILE"

if ! systemctl is-active --quiet firewalld; then
  echo "Starting local firewalld..."
  systemctl enable --now firewalld
fi

if ! firewall-cmd --query-port=9090/tcp >/dev/null 2>&1; then
  firewall-cmd --permanent --add-port=9090/tcp
  firewall-cmd --reload
fi

tee /etc/systemd/system/prometheus.service > /dev/null <<EOL
[Unit]
Description=Prometheus Monitoring
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
ExecStart=/usr/local/bin/prometheus \\
  --config.file=/etc/prometheus/prometheus.yml \\
  --storage.tsdb.path=/var/lib/prometheus \\
  --web.listen-address=:9090
Restart=always

[Install]
WantedBy=multi-user.target
EOL

systemctl daemon-reload
systemctl start prometheus
systemctl enable prometheus

systemctl is-active --quiet prometheus && echo "Prometheus is running." || echo "Prometheus failed to start."
```

## Troubleshooting

If Prometheus fails to start, verify by running manually:

```bash
/usr/local/bin/prometheus \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/var/lib/prometheus \
  --web.listen-address=:9090
```

### Example Error

```text
time=2026-05-04T11:27:29.534+02:00 level=ERROR source=main.go:700 
msg="Error loading config (--config.file=/etc/prometheus/prometheus.yml)" 
file=/etc/prometheus/prometheus.yml 
err="parsing YAML file /etc/prometheus/prometheus.yml: yaml: unmarshal errors:
  line 259: cannot unmarshal !!seq into config.plain"
```

### Resolution

In `/etc/prometheus/prometheus.yml`, update the `storage.tsdb` block to mapping syntax instead of list syntax:

```yaml
# Incorrect (list syntax)
storage:
  tsdb:
    - out_of_order_time_window: 2d

# Correct (mapping syntax)
storage:
  tsdb:
    out_of_order_time_window: 2d
```

Validate and reload:

```bash
promtool check config /etc/prometheus/prometheus.yml && systemctl restart prometheus
```

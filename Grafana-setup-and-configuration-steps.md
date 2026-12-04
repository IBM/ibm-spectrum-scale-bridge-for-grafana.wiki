# Grafana Setup and Configuration Steps

This repository provides a script to automate the installation and configuration of Grafana OSS. The script must be executed on the node where you intend to deploy Grafana. It is independent of the operating system and works across RHEL, Ubuntu, and SLES distributions. Recommended Grafana version is Grafana 12.0.0 and above.

To check for the supported versions, take a look at the [SUPPORT_MATRIX](https://github.com/IBM/ibm-spectrum-scale-bridge-for-grafana/blob/master/docs/SUPPORT_MATRIX.md) documentation.

## Installation Script (`grafana.sh`)

```bash
#!/bin/bash
set -e

# Prompt for Grafana version and port (defaults if not provided)
read -p "Enter Grafana version [default: 12.0.0]: " GRAFANA_VERSION
GRAFANA_VERSION=${GRAFANA_VERSION:-12.0.0}

read -p "Enter Grafana port [default: 3000]: " GRAFANA_PORT
GRAFANA_PORT=${GRAFANA_PORT:-3000}

# Detect OS
[ -f /etc/os-release ] && . /etc/os-release || { echo "Cannot detect OS."; exit 1; }
echo "Detected OS: $ID"

# Installing Grafana [Reference: https://grafana.com/grafana/download?edition=oss]
RPM_URL="https://dl.grafana.com/grafana/release/${GRAFANA_VERSION}/grafana-${GRAFANA_VERSION}_24542347077_linux_amd64.rpm"
DEB_URL="https://dl.grafana.com/grafana/release/${GRAFANA_VERSION}/grafana_${GRAFANA_VERSION}_24542347077_linux_amd64.deb"

# Install Grafana
case "$ID" in
  rhel|centos|fedora)
    rpm -q grafana >/dev/null 2>&1 || sudo yum install -y "$RPM_URL"
    ;;
  ubuntu|debian)
    dpkg -l | grep -q grafana || {
      wget -q "$DEB_URL" -O /tmp/grafana.deb
      sudo apt-get update && sudo apt-get install -y /tmp/grafana.deb
    }
    ;;
  sles)
    rpm -q grafana >/dev/null 2>&1 || sudo zypper install -y "$RPM_URL"
    ;;
  *) echo "Unsupported OS: $ID"; exit 1 ;;
esac

# Update Grafana port
GREP_PATH=$(command -v grep || echo "/usr/bin/grep")
if $GREP_PATH -q ";*http_port *= *${GRAFANA_PORT}" /etc/grafana/grafana.ini; then
  sudo sed -i "s/^;*http_port *=.*/http_port = ${GRAFANA_PORT}/" /etc/grafana/grafana.ini
  echo "Grafana port set to ${GRAFANA_PORT}."
else
  echo "Port already configured."
fi

# Configure firewall
if command -v firewall-cmd >/dev/null; then
  systemctl is-active --quiet firewalld || { echo "Starting firewalld..."; sudo systemctl enable --now firewalld; }
  firewall-cmd --query-port=${GRAFANA_PORT}/tcp >/dev/null || {
    sudo firewall-cmd --add-port=${GRAFANA_PORT}/tcp --permanent
    sudo firewall-cmd --reload
  }
fi

# Enable and start Grafana service
sudo systemctl daemon-reload
sudo systemctl enable grafana-server
sudo systemctl start grafana-server

echo "Grafana ${GRAFANA_VERSION} installation and configuration completed successfully on port ${GRAFANA_PORT}."
```

## Configuration

Before running the script, update the following variables to match your environment:

- **GRAFANA_VERSION**: `12.0.0` or above (recommended)
- **PORT**: `3000` (default Grafana port)

## Usage

Ensure the script has execution permissions:

```bash
sudo chmod +x ./install_and_configure_grafana.sh
```

Run the script on the target node:

```bash
./install_and_configure_grafana.sh
```

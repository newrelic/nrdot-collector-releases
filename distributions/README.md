# Collector Distributions

This README covers topics that apply to all distributions. For distribution-specific information please refer to:
- [nrdot-collector](./nrdot-collector/README.md)
- [nrdot-collector-experimental](./nrdot-collector-experimental/README.md)

We also provide [FIPS-compliant docker images](../fips/README.md).

## Installation

### Docker
Each distribution is available as a Docker image under the [newrelic](https://hub.docker.com/u/newrelic?page=1&search=nrdot-collector) organization on Docker Hub.

In order to run the collector via docker, you'll have to supply the required environment variables, see also [Configuration](#configuration):
```bash
docker run -e NEW_RELIC_LICENSE_KEY='your-ingest-license-key' newrelic/nrdot-collector
```

### Linux packages and Archives 
All linux packages and archives are available under [Releases](https://github.com/newrelic/nrdot-collector-releases/releases), including checksums and signatures.

#### Verifying Signatures

```bash
#!/bin/bash

set -e

# Verify that gpg, jq, and curl are installed
for cmd in gpg jq curl; do
    if ! command -v $cmd &> /dev/null; then
        echo "$cmd could not be found. Please install $cmd."
        exit 1
    fi
done

# Get the most recent release version from GitHub
RELEASE=$(curl -s https://api.github.com/repos/newrelic/nrdot-collector-releases/releases/latest | jq -r '.tag_name')

echo "Verifying release: $RELEASE"

# Download and import public gpg key
curl -s "https://raw.githubusercontent.com/newrelic/nrdot-collector-releases/refs/tags/${RELEASE}/nrdot.gpg" | gpg --import

# (optional) To remove the trust signature warning you'll need to manually trust the key
# gpg --edit-key 87768BAEA82E2B136FB75CD61F2D1176E50959B0

# Store artifacts in temp folder
ARTIFACTS_DIR=$(mktemp -d -t artifacts.XXXXXXXX)

trap cleanup exit
cleanup () {
    echo "cleaning up"
    rm -rf "$ARTIFACTS_DIR"
}

ASSETS_URL="https://api.github.com/repos/newrelic/nrdot-collector-releases/releases/tags/${RELEASE}"
ASSETS=$(curl -s $ASSETS_URL | jq -r '.assets[] | .browser_download_url')

# Download each asset
for ASSET_URL in $ASSETS; do
    echo "Downloading $ASSET_URL"
    curl -L --output-dir "$ARTIFACTS_DIR" -O $ASSET_URL
done

echo "Downloaded artifacts:"
ls -la $ARTIFACTS_DIR

for file in $ARTIFACTS_DIR/*.asc; do
    echo "Verifying $file"
    gpg --verify $file
done
```

#### Packages
For linux packages, you can follow the instructions below to install them.

> Note: `systemd` is required for automatic service configuration.

##### DEB Installation
```bash
export collector_distro="nrdot-collector"
export collector_version="0.0.0-test-rotate-bot"
export collector_arch="amd64" # or arm64
export license_key="YOUR_LICENSE_KEY"

curl "https://github.com/newrelic/nrdot-collector-releases/releases/download/${collector_version}/${collector_distro}_${collector_version}_linux_${collector_arch}.deb" --location --output collector.deb
sudo dpkg -i collector.deb
echo "NEW_RELIC_LICENSE_KEY=${license_key}" | sudo tee -a /etc/${collector_distro}/${collector_distro}.conf > /dev/null
sudo systemctl reload-or-restart "${collector_distro}.service"
```

##### RPM Installation
```bash
export collector_distro="nrdot-collector"
export collector_version="0.0.0-test-rotate-bot"
export collector_arch="x86_64" # or arm64
export license_key="YOUR_LICENSE_KEY"

curl "https://github.com/newrelic/nrdot-collector-releases/releases/download/${collector_version}/${collector_distro}_${collector_version}_linux_${collector_arch}.rpm" --location --output collector.rpm
sudo rpm -i collector.rpm
echo "NEW_RELIC_LICENSE_KEY=${license_key}" | sudo tee -a /etc/${collector_distro}/${collector_distro}.conf > /dev/null
sudo systemctl reload-or-restart "${collector_distro}.service"
```

#### Archives
Archives contain the binary and the default configuration.
```bash
export collector_distro="nrdot-collector"
export collector_version="0.0.0-test-rotate-bot"
export collector_arch="amd64" # or arm64
export license_key="YOUR_LICENSE_KEY"
curl "https://github.com/newrelic/nrdot-collector-releases/releases/download/${collector_version}/${collector_distro}_${collector_version}_linux_${collector_arch}.tar.gz" --location --output collector.tar.gz
tar -xzf collector.tar.gz
NEW_RELIC_LICENSE_KEY="${license_key}" ./nrdot-collector --config ./config.yaml 
```

### Windows MSI and Archives
All windows install options are available under [Releases](https://github.com/newrelic/nrdot-collector-releases/releases). Windows binaries and MSI files are only provided for `amd64` architecture.

> Note: Windows binaries may be delayed compared to Linux if upstream Windows builds break. This is due to OpenTelemetry's upstream [tier 2 platform support policy](https://github.com/open-telemetry/opentelemetry-collector/blob/main/docs/platform-support.md#tiered-platform-support-model).

#### MSI Installation
NRDOT must be installed from an Administrator account, and will run as an automatic service under the `Local System` service account.

```powershell
$collector_distro = "nrdot-collector"
$collector_version = "0.0.0-test-rotate-bot"
$license_key = "YOUR_LICENSE_KEY"
Invoke-WebRequest -Uri "https://github.com/newrelic/nrdot-collector-releases/releases/download/${collector_version}/${collector_distro}_${collector_version}_windows_x64.msi" -OutFile "nrdot-collector.msi"
Start-Process -Wait -PassThru msiexec.exe -ArgumentList "/i nrdot-collector.msi /qn"
$RegistryArgs = @{
    Path         = "HKLM:\SYSTEM\CurrentControlSet\Services\$collector_distro"
    Name         = 'Environment'
    PropertyType = 'MultiString'
    Value        = @(
        "NEW_RELIC_LICENSE_KEY=$license_key"
        # Add any other config environment variables to this registry key (comma-separated)
    )
    Force        = $true
}
New-ItemProperty @RegistryArgs
Restart-Service -Name "$collector_distro"
```

#### Archives (.exe)
Zipped archives contain the .exe and default configuration. The collector will run as a background process and will not persist across reboots.

```powershell
$collector_distro = "nrdot-collector"
$collector_version = "0.0.0-test-rotate-bot"
$license_key = "YOUR_LICENSE_KEY"
Invoke-WebRequest -Uri "https://github.com/newrelic/nrdot-collector-releases/releases/download/$collector_version/${collector_distro}_${collector_version}_windows_amd64.zip" -OutFile "nrdot-collector.zip"
Expand-Archive -Path "nrdot-collector.zip" -DestinationPath "."
$env:NEW_RELIC_LICENSE_KEY = $license_key
Start-Process -FilePath ".\nrdot-collector.exe" -ArgumentList "--config", ".\config.yaml"
```

## Configuration

### Customize Default Configuration
If the distribution provides a default configuration, some options are exposed via environment variables:

| Environment Variable | Description | Default |
|---|---|---|
| `NEW_RELIC_LICENSE_KEY` | New Relic ingest key | N/A - Required |
| `NEW_RELIC_MEMORY_LIMIT_MIB` | Maximum amount of memory to be used | 100 |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | New Relic OTLP endpoint to export metrics to, see [official docs](https://docs.newrelic.com/docs/opentelemetry/best-practices/opentelemetry-otlp/) | `https://otlp.nr-data.net` |

### Advanced: Using your own collector configuration

We recommend using the default configuration, but you can always supply your own via the `--config` [flag](https://opentelemetry.io/docs/collector/configuration/). The full list of components available for configuration is available in the respective `manifest.yaml`.

### Security Best Practices

This section summarizes security practices we deem the most crucial. For comprehensive security guidance, refer to the [Collector configuration best practices](https://opentelemetry.io/docs/security/config-best-practices/).

#### Minimize Privileged Access

The collector should run as a non-root user whenever possible. If a use-case requires elevated privileges or RBAC, this will be documented in its installation instructions.

#### Store secrets securely
Store secrets like API keys or certificates in a dedicated secret store and avoid hardcoding secrets in your config and instead prefer [environment variable expansion](https://opentelemetry.io/docs/collector/configuration/#environment-variables).

#### Secure connections
Receivers and Exporters should always be configured to use a secure and authenticated connection. In practical terms this means
- using TLS for outgoing and incoming (requires [setting up certificates](https://opentelemetry.io/docs/collector/configuration/#setting-up-certificates)) connections
- require authentication for backends the collector writes to, e.g. via an API Key
- bind receivers to specific network interfaces, such as a pod’s IP, or `localhost` instead of `0.0.0.0` ([#1](https://opentelemetry.io/docs/security/config-best-practices/#protect-against-denial-of-service-attacks), [#2](https://cwe.mitre.org/data/definitions/1327.html)) to prevent exposing unintended access

## Additional Notes

### Healthcheck
Each NRDOT distribution enables the [healthcheckextension](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/extension/healthcheckextension/README.md) which the default configuration exposes at `localhost:13133`:
```
# curl localhost:13133
{"status":"Server available","upSince":"2025-01-01T23:46:56.653164293Z","uptime":"15.241689299s"}
```

## Troubleshooting

Please refer to our [troubleshooting guide](./TROUBLESHOOTING.md).

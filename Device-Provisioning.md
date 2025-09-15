# Device Provisioning

fleetd provides comprehensive device provisioning capabilities for various hardware platforms and operating systems.

## Overview

Device provisioning in fleetd involves:
1. Preparing bootable media with the fleetd agent
2. Configuring network and security settings
3. Automatic device registration and enrollment
4. Initial software deployment

## Supported Platforms

- **Raspberry Pi**: All models (Pi 3, 4, 5, Zero)
- **NVIDIA Jetson**: Nano, Xavier, Orin series
- **x86/x64**: Standard PCs and servers
- **ARM64**: Various ARM-based SBCs

## Provisioning Methods

### Command Line Interface

The `fleet provision` command provides full control over the provisioning process:

```bash
# Basic provisioning
fleet provision --device /dev/sdX --image raspios-lite

# With network configuration
fleet provision \
  --device /dev/sdX \
  --image raspios-lite \
  --wifi-ssid "MyNetwork" \
  --wifi-password "MyPassword"

# Advanced configuration
fleet provision \
  --device /dev/sdX \
  --image custom.img \
  --hostname "edge-device-01" \
  --ssh-key ~/.ssh/id_rsa.pub \
  --fleet "production" \
  --tags "location:warehouse,type:sensor"
```

### Web UI Provisioning Guide

The web dashboard includes an interactive provisioning guide that:
- Walks you through the provisioning process step-by-step
- Generates customized commands based on your configuration
- Provides quick templates for common scenarios

Access the guide at: http://localhost:3000/provisioning

### Programmatic Provisioning

Use the fleetd SDK for automated provisioning:

```go
import "fleetd.sh/sdk"

client := sdk.NewClient("http://localhost:8080")
err := client.Provision(sdk.ProvisionOptions{
    Device:   "/dev/sdX",
    Image:    "raspios-lite",
    Hostname: "device-001",
    Fleet:    "production",
})
```

## Image Types

### Stock Images
- Raspberry Pi OS (Lite, Desktop, Full)
- Ubuntu Server/Core
- Debian
- Alpine Linux

### Custom Images
Create custom images with pre-installed software:

```bash
fleet image create \
  --base raspios-lite \
  --packages "docker,k3s" \
  --scripts "setup.sh" \
  --output custom.img
```

## Network Configuration

### Ethernet
Devices with Ethernet will automatically use DHCP by default.

### WiFi
Configure WiFi during provisioning:

```bash
fleet provision \
  --wifi-ssid "NetworkName" \
  --wifi-password "Password" \
  --wifi-country "US"
```

### Static IP
For static network configuration:

```bash
fleet provision \
  --static-ip "192.168.1.100" \
  --gateway "192.168.1.1" \
  --dns "8.8.8.8,8.8.4.4"
```

## Security

### SSH Keys
Always provision devices with SSH keys for secure access:

```bash
fleet provision --ssh-key ~/.ssh/id_rsa.pub
```

### Device Authentication
Devices authenticate with the fleet server using:
- Unique device certificates
- API keys
- mTLS (mutual TLS)

### Secure Boot
Enable secure boot on supported platforms:

```bash
fleet provision --secure-boot --tpm
```

## Auto-Registration

Devices can automatically register with the fleet server using:

### mDNS Discovery
Devices on the same network automatically discover the fleet server:

```bash
fleet provision --auto-register --mdns
```

### Direct Registration
Specify the fleet server directly:

```bash
fleet provision --server https://fleet.example.com --api-key SECRET
```

## Post-Provisioning

After provisioning, devices will:
1. Boot with the configured OS
2. Start the fleetd agent
3. Register with the fleet server
4. Download and apply configurations
5. Begin sending telemetry data

## Troubleshooting

### Common Issues

**Device not booting**
- Verify the image was written correctly
- Check if secure boot needs to be disabled
- Ensure the device supports the chosen OS

**Network connection failed**
- Verify WiFi credentials
- Check if the network requires additional authentication
- Ensure the device has proper network drivers

**Registration failed**
- Verify the fleet server is accessible
- Check API key or certificate validity
- Review agent logs: `journalctl -u fleetd-agent`

### Debug Mode

Enable debug mode during provisioning for detailed logs:

```bash
fleet provision --debug --verbose
```

## Best Practices

1. **Use configuration templates** for consistent provisioning
2. **Always use SSH keys** instead of passwords
3. **Test images** on a single device before mass deployment
4. **Document your provisioning** workflow
5. **Automate repetitive tasks** using scripts or the SDK
6. **Monitor provisioning success** through the dashboard

## Next Steps

- [Fleet Management](Fleet-Management) - Organize your devices
- [Software Lifecycle](Software-Lifecycle) - Deploy software to devices
- [Complete Lifecycle](Complete-Lifecycle) - End-to-end management
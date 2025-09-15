# Provisioning Your First Device

This guide will walk you through provisioning your first device with fleetd. We'll use a Raspberry Pi as an example, but the process is similar for other devices.

## Prerequisites

Before you begin, you'll need:

1. **fleetd Platform Running**
   ```bash
   fleet start
   ```

2. **A Device to Provision**
   - Raspberry Pi (any model)
   - SD card (8GB minimum)
   - SD card reader

3. **Network Access**
   - WiFi credentials (if using WiFi)
   - Or Ethernet cable

## Step 1: Download an OS Image

First, download the operating system image for your device:

```bash
# For Raspberry Pi
fleet image download raspios-lite

# For other devices, see available images:
fleet image list
```

## Step 2: Insert Your SD Card

1. Insert the SD card into your computer
2. Find the device path:

```bash
# On macOS
diskutil list

# On Linux
lsblk

# On Windows (use diskpart)
```

Look for your SD card (usually `/dev/disk2` on macOS or `/dev/sdb` on Linux).

**WARNING**: Be absolutely sure you have the correct device! The next step will erase all data on the selected device.

## Step 3: Provision the Device

Now we'll write the OS image and configure the device:

### Basic Provisioning (Ethernet)

If your device will use Ethernet:

```bash
fleet provision \
  --device /dev/disk2 \
  --image raspios-lite \
  --hostname my-first-device
```

### With WiFi Configuration

If your device will use WiFi:

```bash
fleet provision \
  --device /dev/disk2 \
  --image raspios-lite \
  --hostname my-first-device \
  --wifi-ssid "YourNetworkName" \
  --wifi-password "YourPassword"
```

### With SSH Access

For secure remote access:

```bash
fleet provision \
  --device /dev/disk2 \
  --image raspios-lite \
  --hostname my-first-device \
  --ssh-key ~/.ssh/id_rsa.pub \
  --wifi-ssid "YourNetworkName" \
  --wifi-password "YourPassword"
```

## Step 4: Boot Your Device

1. **Eject the SD card** from your computer
   ```bash
   # macOS
   diskutil eject /dev/disk2

   # Linux
   sudo eject /dev/sdb
   ```

2. **Insert the SD card** into your Raspberry Pi

3. **Power on** the device

4. **Wait 2-3 minutes** for the device to:
   - Complete first boot
   - Connect to the network
   - Register with fleetd

## Step 5: Verify Device Registration

Check if your device has registered successfully:

### Using the Web UI

1. Open http://localhost:3000
2. Navigate to the "Devices" section
3. Look for "my-first-device"

### Using the CLI

```bash
fleet device list
```

You should see output like:
```
ID                                    HOSTNAME           STATUS    LAST SEEN
d7c4a8e6-9b2f-4e6d-8a1c-3f5e7d9b4c2a  my-first-device   online    just now
```

## Step 6: Connect to Your Device

Once the device is online, you can connect to it:

### Via fleetd (Recommended)

```bash
fleet device connect my-first-device
```

### Via SSH (if configured)

```bash
ssh pi@my-first-device.local
```

## Step 7: View Device Information

Get detailed information about your device:

```bash
fleet device info my-first-device
```

This shows:
- System information (OS, kernel, architecture)
- Network configuration
- Resource usage (CPU, memory, disk)
- Installed software

## Step 8: View Telemetry

Your device is now sending telemetry data. View it in real-time:

### Metrics
```bash
fleet device metrics my-first-device
```

### Logs
```bash
fleet device logs my-first-device
```

### Web Dashboard
Open http://localhost:3000/devices/my-first-device for a comprehensive view.

## What's Next?

Congratulations! You've successfully provisioned your first device. Here are some next steps:

### Deploy Software

Install software on your device:

```bash
# Install Docker
fleet device deploy my-first-device --package docker

# Run a container
fleet device run my-first-device --image nginx:latest
```

### Add More Devices

Provision additional devices to build your fleet:

```bash
fleet provision \
  --device /dev/disk2 \
  --image raspios-lite \
  --hostname my-second-device \
  --fleet production
```

### Create Fleets

Organize devices into logical groups:

```bash
# Create a fleet
fleet create production

# Add device to fleet
fleet device add my-first-device --fleet production
```

### Set Up Automation

Configure automatic updates and deployments:

```bash
fleet policy create \
  --fleet production \
  --auto-update \
  --schedule "0 2 * * *"
```

## Troubleshooting

### Device Not Appearing

If your device doesn't appear after 5 minutes:

1. **Check network connectivity**
   - Verify WiFi credentials
   - Check Ethernet cable connection

2. **Check agent status** (if you can access the device):
   ```bash
   ssh pi@my-first-device.local
   sudo systemctl status fleetd-agent
   ```

3. **Check logs**:
   ```bash
   sudo journalctl -u fleetd-agent -f
   ```

### Connection Refused

If you can't connect to the device:

1. **Verify the device is online** in the dashboard
2. **Check firewall settings** on your network
3. **Try using the IP address** instead of hostname

### Slow Performance

If the device is running slowly:

1. **Check resource usage**:
   ```bash
   fleet device metrics my-first-device
   ```

2. **Use a faster SD card** (Class 10 or better)
3. **Consider a lighter OS image** (like Alpine)

## Get Help

- Check the [FAQ](FAQ)
- Join our [Discord Community](https://discord.gg/fleetd)
- Open an [issue on GitHub](https://github.com/fleetd-sh/fleetd/issues)

## Next Steps

- [Fleet Management](Fleet-Management) - Organize multiple devices
- [Software Lifecycle](Software-Lifecycle) - Deploy and manage software
- [Production Guide](Production-Guide) - Best practices for production
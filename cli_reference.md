# CLI Reference

## fleetctl

The main management CLI for the fleetd platform.

### Platform Management

```bash
# Start all platform services
fleetctl start

# Stop all services
fleetctl stop

# Check platform status
fleetctl status

# View service logs
fleetctl logs [service]
```

### Device Management

```bash
# List all devices
fleetctl devices list

# Get device details
fleetctl devices get <device-id>

# Update device configuration
fleetctl devices update <device-id> --name "New Name"

# Delete a device
fleetctl devices delete <device-id>

# View device logs
fleetctl devices logs <device-id>

# View device metrics
fleetctl devices metrics <device-id>
```

### Device Discovery

```bash
# Discover devices on network
fleetctl discover

# Discover with custom timeout
fleetctl discover --timeout 60
```

### Fleet Configuration

```bash
# Get current configuration
fleetctl configure get

# Set configuration value
fleetctl configure set <key> <value>

# Apply configuration from file
fleetctl configure apply -f config.yaml

# Validate configuration
fleetctl configure validate -f config.yaml
```

### Database Migrations

```bash
# Run pending migrations
fleetctl migrate up

# Rollback last migration
fleetctl migrate down

# Check migration status
fleetctl migrate status

# Create new migration
fleetctl migrate create <name>

# Reset database (CAUTION!)
fleetctl migrate reset
```

### Device Provisioning

```bash
# Provision a new device
fleetctl provision <device-name> \
  --device /dev/disk2 \
  --wifi-ssid "NetworkName" \
  --wifi-pass "Password" \
  --fleet-server http://server:8080
```

### Deployments

```bash
# Deploy software to devices
fleetctl deploy <binary> --target <device-pattern>

# Rollback deployment
fleetctl rollback <deployment-id>
```

### Other Commands

```bash
# Show version information
fleetctl version

# Initialize new project
fleetctl init

# Login to fleet cloud
fleetctl login

# Generate code from protos
fleetctl generate
```

## fleets

The fleet management server.

```bash
# Start server with default settings
fleets

# Start with custom port
fleets --port 9090

# Specify database path
fleets --db /path/to/fleet.db

# Enable mDNS discovery
fleets --enable-mdns

# Configure rate limiting
fleets --valkey localhost:6379 \
       --rate-limit-requests 100 \
       --rate-limit-window 60

# Show version
fleets --version

# Show help
fleets --help
```

### Environment Variables

```bash
# JWT secret for authentication
export FLEETD_SECRET_KEY=your-secret-key
# or
export JWT_SECRET=your-secret-key

# Then start server
fleets
```

## fleetd

The device agent that runs on edge devices.

```bash
# Run agent
fleetd --server http://fleet-server:8080

# With custom configuration
fleetd --config /etc/fleetd/config.yaml

# Debug mode
fleetd --debug --verbose

# Show version
fleetd --version
```

### Configuration File

```yaml
# /etc/fleetd/config.yaml
server: http://fleet-server:8080
device_id: device-001
secret_key: device-secret
telemetry:
  interval: 60s
  metrics: true
  logs: true
```

## Common Patterns

### Development Workflow

```bash
# Start development environment
just dev

# Run tests
just test-all

# Format code
just format-all

# Build and test
just build-all && just test-all
```

### Production Deployment

```bash
# Build release binaries
just build-all

# Start production services
fleetctl start --profile production

# Monitor services
fleetctl status
fleetctl logs fleets -f
```

### Troubleshooting

```bash
# Check service health
fleetctl status

# View detailed logs
fleetctl logs fleets --tail 100
fleetctl logs postgres --follow

# Reset development environment
fleetctl reset --force
```
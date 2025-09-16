# Getting Started

This guide will help you get started with fleetd in minutes.

## Prerequisites

- Go 1.23+ (for building from source)
- Bun (for web development)
- Docker (for running platform services)
- Just (command runner)

## Quick Start

### 1. Clone and Build

```bash
# Clone the repository
git clone https://github.com/fleetd-sh/fleetd.git
cd fleetd

# Install dependencies
just install

# Build all components
just build-all
```

### 2. Start the Platform

```bash
# Start all platform services
fleetctl start
```

This starts:
- fleets server (API)
- Web dashboard
- PostgreSQL database
- VictoriaMetrics (metrics)
- Loki (logs)
- Valkey (cache)

### 3. Access the Dashboard

Open http://localhost:3000 in your browser to access the web dashboard.

### 4. Discover Devices

```bash
# Scan network for devices
fleetctl discover
```

## Development Setup

### Running in Development Mode

```bash
# Start backend and frontend in dev mode with hot reload
just dev
```

This runs:
- Backend server on http://localhost:8080
- Frontend on http://localhost:3000

### Building Individual Components

```bash
# Build specific binary
just build fleetd      # Device agent
just build fleets      # Server
just build fleetctl    # CLI tool
```

## Next Steps

- [Provision your first device](Device-Provisioning)
- [Configure fleet settings](Configuration)
- [Deploy software updates](Deployments)
- [Set up monitoring](Monitoring)

## Getting Help

- Check the [Troubleshooting](Troubleshooting) guide
- Search [existing issues](https://github.com/fleetd-sh/fleetd/issues)
- Ask in [Discussions](https://github.com/fleetd-sh/fleetd/discussions)
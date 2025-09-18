# fleetd Wiki

Welcome to the fleetd wiki! This is the central knowledge base for the fleetd edge device management platform.

## Overview

fleetd is a comprehensive platform for managing fleets of edge devices, providing provisioning, monitoring, updates, and security features.

## Quick Links

### Getting Started
- [Getting Started](getting_started)
- [Quick Start Guide](../QUICK_START.md)

### Architecture & Design
- [Architecture](architecture)
- [Dual API Architecture](dual_api_architecture)

### Deployment & Operations
- [Self-Hosted Deployment](self_hosted_deployment)
- [Production Deployment](production_deployment)
- [TLS Configuration](tls_configuration)

### Reference
- [CLI Reference](cli_reference)
- [Roadmap](roadmap)

## Components

### Core Binaries

- **fleetd** - Edge device agent that runs on managed devices
- **fleets** - Central management server
- **fleetctl** - Command-line management tool

### Platform Services

- PostgreSQL - Primary database
- VictoriaMetrics - Time-series metrics
- Loki - Log aggregation
- Valkey - Cache and pub/sub
- Web Dashboard - Management UI

## Community

- [GitHub Issues](https://github.com/fleetd-sh/fleetd/issues)
- [Discussions](https://github.com/fleetd-sh/fleetd/discussions)
- [Contributing Guide](Contributing)

## License

MIT License - See [LICENSE](https://github.com/fleetd-sh/fleetd/blob/main/LICENSE) file for details.
# fleetd Wiki

Welcome to the fleetd documentation! fleetd is a comprehensive device fleet management platform designed for IoT devices, edge computing, and distributed systems.

## Getting Started

- **[Quick Start Guide](quick_start)** - Get fleetd running in minutes
- **[Installation Guide](installation)** - Detailed installation instructions
- **[Device Provisioning](device_provisioning)** - Provision your first device

## Core Documentation

### Architecture
- **[System Architecture](architecture)** - Overall system design
- **[API Architecture](api_architecture)** - API design and patterns
- **[Data Architecture](data_architecture)** - Data flow and storage
- **[Authentication](authentication)** - Security and authentication

### User Guides
- **[Fleet Management](fleet_management)** - Managing device fleets
- **[Software Lifecycle](software_lifecycle)** - Managing software deployments
- **[IoT Device Support](iot_device_support)** - Supported device types

### Development
- **[Developer Guide](developer_guide)** - Getting started with development
- **[API Reference](api_reference)** - Complete API documentation

### Operations
- **[Production Guide](production_guide)** - Running fleetd in production
- **[Deployment Guide](deployment)** - Deployment strategies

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

- **[GitHub Repository](https://github.com/fleetd-sh/fleetd)**
- **[Issue Tracker](https://github.com/fleetd-sh/fleetd/issues)**
- **[Discussions](https://github.com/fleetd-sh/fleetd/discussions)**

## About fleetd

fleetd provides a complete platform for managing fleets of devices at scale:

- **Device Provisioning** - Automated OS installation and configuration
- **Fleet Management** - Organize devices into logical groups
- **Software Deployment** - Deploy and update software across your fleet
- **Monitoring & Telemetry** - Real-time metrics and logs
- **Security** - Secure device authentication and communication
- **Scalability** - Manage from 1 to 100,000+ devices

Start with our **[Quick Start Guide](quick_start)** to get fleetd running in minutes!
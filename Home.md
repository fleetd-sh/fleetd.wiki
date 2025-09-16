# fleetd Wiki

Welcome to the fleetd documentation! fleetd is a comprehensive device fleet management platform designed for IoT devices, edge computing, and distributed systems.

## Getting Started

- **[Quick Start Guide](Quick-Start)** - Get fleetd running in minutes
- **[Installation Guide](Installation)** - Detailed installation instructions
- **[Device Provisioning](Device-Provisioning)** - Provision your first device

## Core Documentation

### Architecture
- **[System Architecture](Architecture)** - Overall system design
- **[API Architecture](API-Architecture)** - API design and patterns
- **[Data Architecture](Data-Architecture)** - Data flow and storage
- **[Authentication](Authentication)** - Security and authentication

### User Guides
- **[Fleet Management](Fleet-Management)** - Managing device fleets
- **[Software Lifecycle](Software-Lifecycle)** - Managing software deployments
- **[IoT Device Support](IoT-Device-Support)** - Supported device types

### Development
- **[Developer Guide](Developer-Guide)** - Getting started with development
- **[API Reference](API-Reference)** - Complete API documentation

### Operations
- **[Production Guide](Production-Guide)** - Running fleetd in production
- **[Deployment Guide](Deployment)** - Deployment strategies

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

Start with our **[Quick Start Guide](Quick-Start)** to get fleetd running in minutes!
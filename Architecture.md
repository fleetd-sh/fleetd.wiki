# Architecture

## Overview

fleetd follows a distributed architecture designed for managing large fleets of edge devices efficiently and securely.

## System Components

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Device    │     │   Device    │     │   Device    │
│   fleetd    │     │   fleetd    │     │   fleetd    │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┴───────────────────┘
                           │
                    ┌──────▼──────┐
                    │   fleets    │
                    │   (Server)  │
                    └──────┬──────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
┌───────▼──────┐  ┌────────▼──────┐  ┌───────▼──────┐
│  PostgreSQL  │  │ VictoriaMetrics│  │     Loki     │
│  (Database)  │  │   (Metrics)    │  │    (Logs)    │
└──────────────┘  └───────────────┘  └──────────────┘
```

## Core Components

### fleetd (Device Agent)

The lightweight agent running on each edge device:

- **Responsibilities:**
  - Device registration and authentication
  - Telemetry collection and reporting
  - Software update management
  - Command execution
  - Health monitoring

- **Features:**
  - Small footprint (~15MB)
  - Automatic reconnection
  - Local caching for offline operation
  - mDNS advertisement for discovery

### fleets (Management Server)

The central management server:

- **API Endpoints:**
  - Device management (`/api/v1/devices`)
  - Telemetry ingestion (`/api/v1/telemetry`)
  - Software deployment (`/api/v1/deploy`)
  - Discovery (`/api/v1/discover`)

- **Technologies:**
  - Go with Connect-RPC
  - Protocol Buffers for API
  - JWT authentication
  - Rate limiting with Valkey

### fleetctl (Management CLI)

The command-line interface for operators:

- **Functions:**
  - Platform lifecycle management
  - Device operations
  - Configuration management
  - Database migrations
  - Deployment orchestration

## Data Architecture

### Primary Storage (PostgreSQL)

Stores:
- Device registry
- Configuration
- User accounts
- Deployment history
- Audit logs

### Time-Series Data (VictoriaMetrics)

Stores:
- Device metrics (CPU, memory, disk)
- Network statistics
- Application metrics
- Custom telemetry

### Log Aggregation (Loki)

Stores:
- Device logs
- Application logs
- System events
- Audit trails

### Cache Layer (Valkey)

Used for:
- Session management
- Rate limiting
- Temporary data
- Pub/sub messaging

## Communication Protocols

### Device ↔ Server

- **Protocol:** gRPC with Connect-RPC
- **Transport:** HTTP/2 with TLS
- **Authentication:** JWT tokens
- **Compression:** gzip

### Discovery

- **Protocol:** mDNS/Bonjour
- **Service Type:** `_fleetd._tcp`
- **Port:** 5353 (mDNS)

## Security Architecture

### Authentication

- JWT-based authentication
- Device certificates (optional)
- API key support
- Role-based access control (RBAC)

### Encryption

- TLS 1.2+ for all communications
- At-rest encryption for sensitive data
- Secure secret storage

### Audit

- All actions logged
- Tamper-proof audit trail
- Compliance reporting

## Deployment Patterns

### Single Server

Suitable for:
- Development
- Small deployments (<100 devices)
- Testing

```
fleets + PostgreSQL + Services
         (single host)
```

### High Availability

For production deployments:

```
Load Balancer
     │
┌────┴────┐
│ fleets  │  (multiple instances)
└────┬────┘
     │
┌────▼────┐
│Postgres │  (with replication)
└─────────┘
```

### Multi-Region

For global deployments:

```
Region A          Region B
fleets ◄─────────► fleets
   │     Sync        │
   ▼                 ▼
Database         Database
```

## Scalability

### Horizontal Scaling

- Multiple fleets instances behind load balancer
- Shared database with connection pooling
- Distributed cache with Valkey cluster

### Vertical Scaling

- Increase resources for database
- Optimize queries and indexes
- Use read replicas for queries

### Performance Targets

- Support 10,000+ devices per server
- Sub-second API response times
- Handle 1000 requests/second
- Process 1M metrics/minute

## Integration Points

### Webhooks

- Device events
- Deployment status
- Alert notifications

### External Systems

- Prometheus metrics export
- Syslog forwarding
- S3-compatible storage
- Kubernetes integration

### Plugins

- Custom provisioning scripts
- Deployment strategies
- Authentication providers
- Monitoring integrations
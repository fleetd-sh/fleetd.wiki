# Dual API Architecture

fleetd uses a dual API architecture to separate high-volume device traffic from platform management operations.

## Components

### 📡 Device API
**Port:** 8080
**Binary:** `device-api`
**Purpose:** High-volume device communications

The Device API handles all direct device communications:
- Device registration and authentication
- Telemetry data ingestion
- Metrics collection (forwarded to VictoriaMetrics)
- Log streaming (forwarded to Loki)
- Real-time device heartbeats and status updates
- Configuration distribution to devices

This API is optimized for high throughput and can scale independently based on device fleet size.

### 🎛️ Platform API
**Port:** 8090
**Binary:** `platform-api`
**Purpose:** Platform management and control plane

The Platform API provides management operations for:
- Fleet management and orchestration
- Deployment coordination
- Analytics and reporting
- Web UI backend
- CLI operations (fleetctl)
- Third-party integrations
- User management and authentication

This API scales based on management traffic, not device count.

## Data Flow

```
┌─────────────┐
│   Devices   │
└──────┬──────┘
       │
       ▼
┌─────────────┐     ┌──────────────────┐
│ Device API  │────▶│  Data Backends   │
│  Port 8080  │     │ • VictoriaMetrics│
└──────┬──────┘     │ • Loki           │
       │            │ • PostgreSQL     │
       │            │ • ClickHouse     │
       │            └──────────────────┘
       │                     ▲
       │                     │
       ▼                     │
┌─────────────┐             │
│Platform API │─────────────┘
│  Port 8090  │
└──────┬──────┘
       │
       ▼
┌─────────────────────────┐
│ • CLI (fleetctl)        │
│ • Web UI                │
│ • Third-party APIs      │
└─────────────────────────┘
```

## Configuration

The architecture is configured in `config.toml`:

```toml
# Device API - High-volume device traffic
[device_api]
enabled = true
port = 8080
host = "localhost"

# Platform API - Management operations
[platform_api]
enabled = true
port = 8090
host = "localhost"
```

## Benefits

1. **Independent Scaling**: Device API and Platform API can scale independently
2. **Performance Isolation**: Management operations don't compete with device traffic
3. **Clear Separation**: Each API has a focused responsibility
4. **Flexible Deployment**: APIs can be deployed on different hardware/regions
5. **Security**: Different authentication and rate limiting strategies per API

## Running the System

```bash
# Start Device API
JWT_SECRET=your-secret ./bin/device-api

# Start Platform API
JWT_SECRET=your-secret ./bin/platform-api

# Or use the Justfile for development
just server-dev
```

## Environment Variables

### Device API
- `DEVICE_API_SECRET_KEY` or `JWT_SECRET`: Authentication secret
- `DEVICE_API_PORT`: Override default port (8080)

### Platform API
- `PLATFORM_API_SECRET_KEY` or `JWT_SECRET`: Authentication secret
- `PLATFORM_API_PORT`: Override default port (8090)
- `DEVICE_API_URL`: Device API endpoint for forwarding

## Example Usage

```bash
# Build all binaries
just build-go

# Run in development
just server-dev

# Test with fleetctl
./bin/fleetctl devices list
```
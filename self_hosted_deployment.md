# Self-Hosted Deployment Guide

This guide covers deploying fleetd on your own infrastructure using Docker containers.

## Prerequisites

- Linux server (Ubuntu 22.04+ or similar)
- Docker 20.10+
- Go 1.21+ (for building from source)
- PostgreSQL 14+ (optional, can use Docker)
- 2GB RAM minimum
- 20GB disk space

## Deployment Options

### Option 1: Using fleetctl (Recommended)

The simplest way to deploy fleetd is using the built-in `fleetctl` command:

```bash
# Clone and build
git clone https://github.com/yourusername/fleetd.git
cd fleetd
just build-all

# Configure
cp config.toml config.production.toml
# Edit config.production.toml with your settings

# Start all services
FLEETD_AUTH_MODE=production ./bin/fleetctl start
```

This will start:
- PostgreSQL database
- Platform API (port 8090)
- Device API (port 8081)
- VictoriaMetrics (metrics)
- Loki (logging)
- Valkey/Redis (caching)
- Traefik (gateway)

### Option 2: Manual Docker Deployment

For more control, you can run each service individually:

```bash
# Create network
docker network create fleetd-network

# Start PostgreSQL
docker run -d \
  --name fleetd-postgres \
  --network fleetd-network \
  -e POSTGRES_PASSWORD=secure_password \
  -e POSTGRES_USER=fleetd \
  -e POSTGRES_DB=fleetd \
  -v fleetd-postgres-data:/var/lib/postgresql/data \
  postgres:15-alpine

# Start Redis/Valkey
docker run -d \
  --name fleetd-redis \
  --network fleetd-network \
  -v fleetd-redis-data:/data \
  valkey/valkey:7-alpine

# Build and run Platform API
docker build -f container/platform.dockerfile -t fleetd-platform .
docker run -d \
  --name fleetd-platform-api \
  --network fleetd-network \
  -p 8090:8090 \
  -e DB_HOST=fleetd-postgres \
  -e REDIS_ADDR=fleetd-redis:6379 \
  -e JWT_SECRET=your_secret_here \
  -e FLEETD_AUTH_MODE=production \
  fleetd-platform

# Build and run Device API
docker build -f container/device.dockerfile -t fleetd-device .
docker run -d \
  --name fleetd-device-api \
  --network fleetd-network \
  -p 8081:8081 \
  -e DB_HOST=fleetd-postgres \
  -e REDIS_ADDR=fleetd-redis:6379 \
  -e JWT_SECRET=your_secret_here \
  -e FLEETD_AUTH_MODE=production \
  fleetd-device
```

## Configuration

### Environment Variables

Required environment variables for production:

```bash
# Authentication
FLEETD_AUTH_MODE=production
JWT_SECRET=<strong-random-secret>
PLATFORM_API_SECRET_KEY=<api-secret>
DEVICE_API_SECRET_KEY=<api-secret>

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=fleetd
DB_USER=fleetd
DB_PASSWORD=<secure-password>

# Redis
REDIS_ADDR=localhost:6379

# Metrics (optional)
VICTORIA_METRICS_ENDPOINT=http://localhost:8428/api/v1/write
LOKI_ENDPOINT=http://localhost:3100/loki/api/v1/push
```

### config.toml

Example production configuration:

```toml
[project]
id = "fleetd-prod"
name = "fleetd Production"

[device_api]
enabled = true
port = 8081
host = "0.0.0.0"

[platform_api]
enabled = true
port = 8090
host = "0.0.0.0"

[db]
driver = "postgres"
host = "localhost"
port = 5432
name = "fleetd"
user = "fleetd"
max_connections = 25
connection_timeout = 30

[auth]
mode = "production"
jwt_access_ttl = "15m"
jwt_refresh_ttl = "168h"

[security]
rate_limit_enabled = true
rate_limit_requests = 100
rate_limit_window = "1m"
```

## TLS/HTTPS Setup

### Using Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name fleetd.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/fleetd.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fleetd.yourdomain.com/privkey.pem;

    # Platform API
    location /api/ {
        proxy_pass http://127.0.0.1:8090/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Device API
    location /device/ {
        proxy_pass http://127.0.0.1:8081/;
        proxy_http_version 1.1;
        client_max_body_size 100M;
    }
}
```

### Using Traefik

Traefik is included when using `fleetctl start` and provides automatic TLS with Let's Encrypt:

```yaml
# traefik.yml
entryPoints:
  web:
    address: ":80"
  websecure:
    address: ":443"

certificatesResolvers:
  letsencrypt:
    acme:
      email: admin@yourdomain.com
      storage: /data/acme.json
      httpChallenge:
        entryPoint: web
```

## Database Setup

### Migrations

Run database migrations:

```bash
# Using fleetctl
./bin/fleetctl migrate up

# Or directly with platform-api
./bin/platform-api --migrate-only
```

### Backup Strategy

```bash
#!/bin/bash
# backup.sh
BACKUP_DIR="/backups/fleetd"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Database backup
pg_dump -h localhost -U fleetd -d fleetd | gzip > "$BACKUP_DIR/db_$TIMESTAMP.sql.gz"

# Keep last 30 days
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +30 -delete
```

## Monitoring

### Prometheus Metrics

Both APIs expose metrics at `/metrics`:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'fleetd-platform'
    static_configs:
      - targets: ['localhost:8090']
    metrics_path: '/metrics'

  - job_name: 'fleetd-device'
    static_configs:
      - targets: ['localhost:8081']
    metrics_path: '/metrics'
```

### Health Checks

```bash
# Platform API health
curl http://localhost:8090/health

# Device API health
curl http://localhost:8081/health

# Security status
curl http://localhost:8090/security
```

## systemd Service

Create systemd services for production:

```ini
# /etc/systemd/system/fleetd-platform.service
[Unit]
Description=fleetd Platform API
After=network.target postgresql.service
Requires=postgresql.service

[Service]
Type=simple
User=fleetd
Group=fleetd
WorkingDirectory=/opt/fleetd
Environment="FLEETD_AUTH_MODE=production"
EnvironmentFile=/etc/fleetd/environment
ExecStart=/opt/fleetd/bin/platform-api
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
systemctl daemon-reload
systemctl enable fleetd-platform
systemctl start fleetd-platform
```

## Security Hardening

### Firewall Rules

```bash
# UFW example
ufw allow 22/tcp   # SSH
ufw allow 80/tcp   # HTTP
ufw allow 443/tcp  # HTTPS
ufw allow 8090/tcp # Platform API (if needed)
ufw allow 8081/tcp # Device API (if needed)
ufw enable
```

### User Permissions

```bash
# Create dedicated user
useradd -r -s /bin/false -d /opt/fleetd fleetd

# Set permissions
chown -R fleetd:fleetd /opt/fleetd
chmod 750 /opt/fleetd/bin/*
```

### Environment Security

- Never commit `.env` files
- Use strong, unique passwords
- Rotate JWT secrets regularly
- Enable rate limiting
- Use TLS for all connections
- Implement IP whitelisting for management API

## Troubleshooting

### Common Issues

#### Database Connection Failed
```bash
# Check PostgreSQL is running
systemctl status postgresql

# Test connection
psql -h localhost -U fleetd -d fleetd -c "SELECT 1"

# Check logs
journalctl -u fleetd-platform -f
```

#### High Memory Usage
```bash
# Check container stats
docker stats

# Adjust PostgreSQL settings
# postgresql.conf
shared_buffers = 256MB
work_mem = 4MB
```

#### API Not Responding
```bash
# Check process
ps aux | grep platform-api

# Check ports
netstat -tlnp | grep 8090

# Restart service
systemctl restart fleetd-platform
```

## Performance Tuning

### Database
```sql
-- Add indexes for common queries
CREATE INDEX idx_devices_fleet_id ON devices(fleet_id);
CREATE INDEX idx_telemetry_device_id ON telemetry(device_id);
CREATE INDEX idx_telemetry_timestamp ON telemetry(timestamp);
```

### API Limits
```toml
# config.toml
[limits]
max_request_size = "10MB"
max_devices_per_fleet = 10000
max_telemetry_batch = 1000
request_timeout = "30s"
```

## Scaling Considerations

For deployments with more than 1,000 devices:

1. **Database**: Use PostgreSQL with read replicas
2. **Caching**: Deploy Redis cluster
3. **Load Balancing**: Use HAProxy or Nginx
4. **Monitoring**: Implement comprehensive metrics collection
5. **Storage**: Use object storage for logs and backups

## Support

- Documentation: [/docs](../docs)
- Issues: [GitHub Issues](https://github.com/yourusername/fleetd/issues)
- Community: [Discord](https://discord.gg/fleetd)
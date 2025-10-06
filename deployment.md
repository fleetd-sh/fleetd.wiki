# Deployment Guide

This guide covers deploying fleetd on your own infrastructure, from development to production-ready deployments.

## Prerequisites

- Linux server (Ubuntu 22.04+ or similar)
- Docker 20.10+
- Go 1.21+ (for building from source)
- PostgreSQL 14+ (optional, can use Docker)
- Domain name with DNS configured (for production)
- SSL certificate (Let's Encrypt recommended for production)
- Minimum 2GB RAM, 2 CPU cores

## Quick Start with fleetctl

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

## Development Deployment

### Using Docker Compose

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
  postgres:17-alpine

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

## Production Deployment

### Security Checklist

**WARNING**: Never deploy with authentication disabled!

```bash
# Required environment variables
export FLEETD_AUTH_MODE=production
export PLATFORM_API_SECRET_KEY="$(openssl rand -base64 32)"
export DEVICE_API_SECRET_KEY="$(openssl rand -base64 32)"

# Verify authentication is enabled
curl https://your-domain.com/security
# Should show: {"authentication_enabled": true, "mode": "production"}
```

### Database Setup

#### PostgreSQL Configuration

```sql
-- Create database and user
CREATE DATABASE fleetd;
CREATE USER fleetd WITH ENCRYPTED PASSWORD 'strong-password-here';
GRANT ALL PRIVILEGES ON DATABASE fleetd TO fleetd;

-- Enable required extensions
\c fleetd
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pgcrypto";
```

#### Connection Configuration

```toml
# config-production.toml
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
password = "${DB_PASSWORD}"  # Use environment variable
max_connections = 25
max_idle = 5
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

## TLS/HTTPS Setup

### Option 1: Reverse Proxy (Recommended)

Using nginx with Let's Encrypt:

```nginx
server {
    listen 443 ssl http2;
    server_name fleetd.your-domain.com;

    ssl_certificate /etc/letsencrypt/live/fleetd.your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/fleetd.your-domain.com/privkey.pem;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Platform API
    location /api/ {
        proxy_pass http://127.0.0.1:8090/;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts for long-running operations
        proxy_connect_timeout 60s;
        proxy_send_timeout 300s;
        proxy_read_timeout 300s;
    }

    # Device API (high volume)
    location /device/ {
        proxy_pass http://127.0.0.1:8081/;
        proxy_http_version 1.1;
        client_max_body_size 100M;
        proxy_buffering off;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name fleetd.your-domain.com;
    return 301 https://$server_name$request_uri;
}
```

### Option 2: Using Traefik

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

### Option 3: Direct TLS (Future)

```toml
# config-production.toml
[platform_api]
tls_enabled = true
tls_cert = "/etc/fleetd/certs/fullchain.pem"
tls_key = "/etc/fleetd/certs/privkey.pem"
```

## systemd Service Files

### Platform API Service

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
Environment="PLATFORM_API_SECRET_KEY=your-secret-here"
EnvironmentFile=/etc/fleetd/environment
ExecStart=/opt/fleetd/bin/platform-api --config /etc/fleetd/config-production.toml
Restart=always
RestartSec=10
StandardOutput=append:/var/log/fleetd/platform-api.log
StandardError=append:/var/log/fleetd/platform-api.error.log

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/fleetd/data /var/log/fleetd

[Install]
WantedBy=multi-user.target
```

### Device API Service

```ini
# /etc/systemd/system/fleetd-device.service
[Unit]
Description=fleetd Device API
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=fleetd
Group=fleetd
WorkingDirectory=/opt/fleetd
Environment="DEVICE_API_SECRET_KEY=your-secret-here"
EnvironmentFile=/etc/fleetd/environment
ExecStart=/opt/fleetd/bin/device-api --config /etc/fleetd/config-production.toml
Restart=always
RestartSec=10
StandardOutput=append:/var/log/fleetd/device-api.log
StandardError=append:/var/log/fleetd/device-api.error.log

# Security hardening
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/fleetd/data /var/log/fleetd

[Install]
WantedBy=multi-user.target
```

## Database Migrations

Run database migrations:

```bash
# Using fleetctl
./bin/fleetctl migrate up

# Or directly with platform-api
./bin/platform-api --migrate-only
```

## Backup Strategy

### Database Backups

```bash
#!/bin/bash
# /opt/fleetd/scripts/backup.sh
BACKUP_DIR="/backup/fleetd"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Database backup
pg_dump -h localhost -U fleetd -d fleetd | gzip > "$BACKUP_DIR/db_$TIMESTAMP.sql.gz"

# Keep only last 30 days
find $BACKUP_DIR -name "db_*.sql.gz" -mtime +30 -delete

# Sync to S3 (optional)
aws s3 sync $BACKUP_DIR s3://your-backup-bucket/fleetd/
```

### Backup Cron

```cron
# /etc/cron.d/fleetd-backup
0 2 * * * fleetd /opt/fleetd/scripts/backup.sh
```

## Deployment Steps

1. **Prepare the server**
   ```bash
   # Create user
   useradd -r -s /bin/false -d /opt/fleetd fleetd

   # Create directories
   mkdir -p /opt/fleetd/{bin,data,logs}
   mkdir -p /etc/fleetd
   mkdir -p /var/log/fleetd

   # Set permissions
   chown -R fleetd:fleetd /opt/fleetd /var/log/fleetd
   ```

2. **Build and deploy binaries**
   ```bash
   # On build machine
   just build-all
   scp bin/{platform-api,device-api} server:/opt/fleetd/bin/
   ```

3. **Configure services**
   ```bash
   # Copy configuration
   scp config-production.toml server:/etc/fleetd/

   # Install service files
   scp systemd/*.service server:/etc/systemd/system/

   # Reload systemd
   systemctl daemon-reload
   ```

4. **Initialize database**
   ```bash
   # Run migrations
   /opt/fleetd/bin/platform-api --migrate-only
   ```

5. **Start services**
   ```bash
   systemctl enable --now fleetd-platform
   systemctl enable --now fleetd-device

   # Verify
   systemctl status fleetd-platform
   systemctl status fleetd-device
   ```

6. **Configure reverse proxy**
   ```bash
   # Install nginx
   apt install nginx certbot python3-certbot-nginx

   # Get certificate
   certbot --nginx -d fleetd.your-domain.com

   # Apply nginx configuration
   systemctl reload nginx
   ```

7. **Verify deployment**
   ```bash
   # Check health
   curl https://fleetd.your-domain.com/health

   # Check security
   curl https://fleetd.your-domain.com/security

   # Test authentication
   ./bin/fleetctl --config config-remote.toml devices list
   ```

## Monitoring & Health Checks

### Health Checks

```bash
# Platform API health
curl https://fleetd.your-domain.com/health

# Security status
curl https://fleetd.your-domain.com/security

# Device API health
curl https://fleetd.your-domain.com/device/health
```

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

## Logging

### Structured Logging Configuration

```toml
# config-production.toml
[logging]
level = "info"  # debug, info, warn, error
format = "json"  # json for production, text for development
output = "stdout"  # stdout, file, syslog
file_path = "/var/log/fleetd/app.log"
max_size = 100  # MB
max_backups = 7
max_age = 30  # days
```

### Log Rotation

```bash
# /etc/logrotate.d/fleetd
/var/log/fleetd/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    create 644 fleetd fleetd
    postrotate
        systemctl reload fleetd-platform
        systemctl reload fleetd-device
    endscript
}
```

## Performance Tuning

### PostgreSQL Tuning

```ini
# postgresql.conf adjustments
shared_buffers = 256MB
effective_cache_size = 1GB
work_mem = 4MB
maintenance_work_mem = 64MB
random_page_cost = 1.1
effective_io_concurrency = 200
max_connections = 200
```

### System Limits

```bash
# /etc/security/limits.d/fleetd.conf
fleetd soft nofile 65535
fleetd hard nofile 65535
fleetd soft nproc 32768
fleetd hard nproc 32768
```

### Database Indexes

```sql
-- Add indexes for common queries
CREATE INDEX idx_devices_fleet_id ON devices(fleet_id);
CREATE INDEX idx_telemetry_device_id ON telemetry(device_id);
CREATE INDEX idx_telemetry_timestamp ON telemetry(timestamp);
```

## Security Hardening

### Firewall Rules

```bash
# UFW example
ufw allow 22/tcp   # SSH
ufw allow 80/tcp   # HTTP (redirect)
ufw allow 443/tcp  # HTTPS
ufw enable
```

### Fail2ban Configuration

```ini
# /etc/fail2ban/jail.local
[fleetd-auth]
enabled = true
port = 443
filter = fleetd-auth
logpath = /var/log/fleetd/platform-api.log
maxretry = 5
bantime = 3600
```

### User Permissions

```bash
# Create dedicated user
useradd -r -s /bin/false -d /opt/fleetd fleetd

# Set permissions
chown -R fleetd:fleetd /opt/fleetd
chmod 750 /opt/fleetd/bin/*
```

## Troubleshooting

### Common Issues

#### 1. Authentication failures
- Verify `FLEETD_AUTH_MODE=production`
- Check JWT secret is set
- Ensure time sync (NTP) is working

#### 2. Database connection errors
- Check PostgreSQL is running
- Verify credentials and network access
- Check connection pool settings

#### 3. High memory usage
- Adjust connection pool sizes
- Enable swap if needed
- Monitor for memory leaks

#### 4. API Not Responding
```bash
# Check process
ps aux | grep platform-api

# Check ports
netstat -tlnp | grep 8090

# Restart service
systemctl restart fleetd-platform
```

### Debug Mode

```bash
# Enable debug logging temporarily
FLEETD_LOG_LEVEL=debug systemctl restart fleetd-platform

# Check logs
journalctl -u fleetd-platform -f
```

## Scaling Considerations

For deployments with more than 1,000 devices:

1. **Database**: Use PostgreSQL with read replicas
2. **Caching**: Deploy Redis cluster
3. **Load Balancing**: Use HAProxy or Nginx
4. **Monitoring**: Implement comprehensive metrics collection
5. **Storage**: Use object storage for logs and backups

### Performance Targets

- Support 10,000+ devices per server
- Sub-second API response times
- Handle 1000 requests/second
- Process 1M metrics/minute

## Monitoring Checklist

- [ ] Health endpoints responding
- [ ] Authentication enabled in production mode
- [ ] Database connections stable
- [ ] CPU usage < 80%
- [ ] Memory usage < 80%
- [ ] Disk space > 20% free
- [ ] Backup cron running
- [ ] SSL certificate valid
- [ ] Log rotation working
- [ ] No authentication bypass warnings in logs

## Support

- Documentation: [/docs](../docs)
- Issues: [GitHub Issues](https://github.com/yourusername/fleetd/issues)
- Community: [Discord](https://discord.gg/fleetd)
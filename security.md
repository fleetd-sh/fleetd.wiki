# Security & TLS Configuration

fleetd provides security features including TLS certificate management with automatic renewal and advanced security controls for self-hosted deployments.

## Overview

fleetd's security architecture includes:

- **Automatic Let's Encrypt** - Free SSL certificates with auto-renewal
- **User-Provided Certificates** - Support for commercial and internal CAs
- **Self-Signed Certificates** - Quick setup for development
- **Auto-Renewal System** - Prevents certificate expiry (Let's Encrypt)
- **Multiple Challenge Types** - HTTP-01, DNS-01, TLS-ALPN-01
- **Security Headers** - HSTS, CSP, X-Frame-Options, etc.
- **Modern Cryptography** - TLS 1.2+, ECDSA preferred, secure ciphers

## Quick Start

### Option 1: Automatic Let's Encrypt (Recommended)

```bash
# Initialize Let's Encrypt certificates
fleetctl certs init \
  --mode auto \
  --domain fleet.example.com \
  --email admin@example.com

# For multiple domains/wildcards
fleetctl certs init \
  --mode auto \
  --domain fleet.example.com \
  --domain api.fleet.example.com \
  --domain *.fleet.example.com \
  --email admin@example.com
```

### Option 2: User-Provided Certificates

```bash
# Use your own certificates
fleetctl certs init \
  --mode provided \
  --cert /path/to/certificate.pem \
  --key /path/to/private-key.pem \
  --ca /path/to/ca-bundle.pem  # Optional
```

### Option 3: Self-Signed (Development)

```bash
# Generate self-signed certificate
fleetctl certs init \
  --mode self-signed \
  --domain localhost \
  --domain fleet.local
```

## Certificate Management Commands

```bash
# Check certificate status
fleetctl certs status

# Manual renewal (Let's Encrypt)
fleetctl certs renew

# Force renewal
fleetctl certs renew --force

# Validate certificates
fleetctl certs validate
```

## Let's Encrypt Configuration

### HTTP-01 Challenge (Default)

```bash
fleetctl certs init \
  --mode auto \
  --domain fleet.example.com \
  --email admin@example.com \
  --challenge http-01 \
  --http-port 80
```

**Requirements**: Port 80 accessible from internet

### DNS-01 Challenge (Wildcards)

```bash
# Set DNS provider credentials
export CLOUDFLARE_API_TOKEN="your-api-token"

fleetctl certs init \
  --mode auto \
  --domain "*.fleet.example.com" \
  --email admin@example.com \
  --challenge dns-01 \
  --dns-provider cloudflare
```

**Supported Providers**: Cloudflare, Route53, Google Cloud DNS, Azure DNS, DigitalOcean

### TLS-ALPN-01 Challenge

```bash
fleetctl certs init \
  --mode auto \
  --domain fleet.example.com \
  --email admin@example.com \
  --challenge tls-alpn-01 \
  --tls-port 443
```

### Testing with Staging

```bash
# Use Let's Encrypt staging (won't be trusted)
fleetctl certs init \
  --mode auto \
  --domain fleet.example.com \
  --email admin@example.com \
  --staging
```

## Configuration File

```toml
# config.toml
[tls]
mode = "auto"
domains = ["fleet.example.com"]
email = "admin@example.com"
storage_dir = "/etc/fleetd/certs"
enable_renewal = true
renewal_days = 30

[tls.acme]
directory_url = "https://acme-v02.api.letsencrypt.org/directory"
challenge_type = "http-01"
http_port = 80
key_type = "ec256"  # Options: rsa2048, rsa4096, ec256, ec384

# For user-provided certificates
# [tls.provided]
# cert_file = "/path/to/cert.pem"
# key_file = "/path/to/key.pem"
# ca_file = "/path/to/ca.pem"
```

## Auto-Renewal System

- **Automatic Monitoring**: Daily expiry checks
- **Proactive Renewal**: 30 days before expiration (configurable)
- **Zero Downtime**: Certificates renewed without restart
- **Failure Recovery**: Automatic retry on failures

### How It Works

1. fleetd checks certificates every 12 hours (configurable)
2. Certificates are renewed 30 days before expiry (configurable)
3. Renewal is automatic and requires no downtime
4. Failed renewals are logged and retried

### Configuration

```toml
[tls]
enable_renewal = true
renewal_days = 30  # Renew 30 days before expiry

[tls.acme]
check_interval = "12h"     # Check every 12 hours
renewal_before = "720h"    # 30 days in hours
```

## Security Configuration

### TLS Settings
- **Minimum Version**: TLS 1.2
- **Preferred Ciphers**:
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305
  - TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305
- **Key Types**: EC256/EC384 preferred over RSA

### Security Headers (Automatic)
- **Strict-Transport-Security**: max-age=63072000
- **X-Frame-Options**: DENY
- **X-Content-Type-Options**: nosniff
- **Content-Security-Policy**: default-src 'self'
- **Referrer-Policy**: strict-origin-when-cross-origin

## Best Practices

### File Permissions

Ensure proper permissions on certificate files:

```bash
# Certificate files
chmod 644 /etc/fleetd/certs/*.pem

# Private key files
chmod 600 /etc/fleetd/certs/*.key

# Certificate directory
chmod 700 /etc/fleetd/certs
chown fleetd:fleetd /etc/fleetd/certs
```

### Firewall Configuration

For HTTP-01 challenge:
```bash
# Allow HTTP (port 80) for Let's Encrypt challenges
ufw allow 80/tcp

# Allow HTTPS (port 443) for your services
ufw allow 443/tcp
```

For DNS-01 challenge:
```bash
# Only HTTPS needed (no port 80 required)
ufw allow 443/tcp
```

### Backup Strategy

Regular certificate backups are essential:

```bash
# Daily backup script
#!/bin/bash
DATE=$(date +%Y%m%d)
fleetctl certs backup /backup/fleetd-certs-$DATE
find /backup -name "fleetd-certs-*" -mtime +30 -delete
```

## Environment Variables

Override configuration with environment variables:

```bash
export FLEETD_TLS_MODE=auto
export FLEETD_TLS_DOMAINS=fleet.example.com,api.fleet.example.com
export FLEETD_TLS_EMAIL=admin@example.com
export FLEETD_ACME_CHALLENGE=http-01
export FLEETD_ACME_DNS_PROVIDER=cloudflare
export CLOUDFLARE_API_TOKEN=your_token_here
```

## CLI Commands

### Initialize Certificates

```bash
# Let's Encrypt with HTTP-01 challenge
fleetctl certs init --mode auto --domain fleet.example.com --email admin@example.com

# Let's Encrypt with DNS-01 challenge
fleetctl certs init --mode auto --domain "*.fleet.example.com" --email admin@example.com --challenge dns-01 --dns-provider cloudflare

# Self-signed for development
fleetctl certs init --mode self-signed --domain localhost

# Use provided certificates
fleetctl certs init --mode provided --cert /path/to/cert.pem --key /path/to/key.pem
```

### Check Certificate Status

```bash
fleetctl certs status
```

Output:
```
Certificate Status:
  File:         /etc/fleetd/certs/cert.pem
  Subject:      CN=fleet.example.com
  Issuer:       CN=Let's Encrypt Authority X3
  Serial:       03:a7:0b:72:80:5c:81:54
  Not Before:   2024-01-01T00:00:00Z
  Not After:    2024-04-01T00:00:00Z
  DNS Names:    fleet.example.com

✓ Certificate valid for 75 more days
```

### Manual Renewal

```bash
# Check if renewal is needed and renew if necessary
fleetctl certs renew

# Force renewal even if not needed
fleetctl certs renew --force
```

### Validate Certificates

```bash
# Validate certificate file
fleetctl certs validate /path/to/cert.pem

# Validate certificates in storage directory
fleetctl certs validate
```

### Test Certificate Connectivity

```bash
# Test TLS connection to local server
fleetctl certs test --domain localhost --port 8443

# Test remote server
fleetctl certs test --domain fleet.example.com --port 443
```

### Backup Certificates

```bash
# Backup to timestamped directory
fleetctl certs backup

# Backup to specific directory
fleetctl certs backup /path/to/backup/dir
```

## Deployment Examples

### Docker Compose

```yaml
version: '3.8'
services:
  platform-api:
    image: fleetd/platform-api:latest
    ports:
      - "443:443"
      - "80:80"  # For Let's Encrypt HTTP-01
    volumes:
      - ./certs:/etc/fleetd/certs
      - ./config.toml:/etc/fleetd/config.toml
    environment:
      - TLS_MODE=auto
      - TLS_DOMAIN=fleet.example.com
      - TLS_EMAIL=admin@example.com
```

### Kubernetes

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fleetd-tls-config
data:
  config.toml: |
    [tls]
    mode = "auto"
    domains = ["fleet.example.com"]
    email = "admin@example.com"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: fleetd-platform
spec:
  template:
    spec:
      containers:
      - name: platform-api
        image: fleetd/platform-api:latest
        ports:
        - containerPort: 443
        - containerPort: 80
        volumeMounts:
        - name: tls-config
          mountPath: /etc/fleetd
        - name: certs
          mountPath: /etc/fleetd/certs
      volumes:
      - name: tls-config
        configMap:
          name: fleetd-tls-config
      - name: certs
        persistentVolumeClaim:
          claimName: fleetd-certs
```

### Behind a Reverse Proxy

If running behind nginx or another reverse proxy handling TLS:

```bash
# Run without TLS (proxy handles it)
./bin/device-api --port 8080

# nginx configuration
server {
    listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Monitoring TLS

Check TLS configuration:

```bash
# Test TLS connection
openssl s_client -connect localhost:443 -tls1_2

# Check certificate
curl -vI https://localhost:443

# Verify security headers
curl -I https://localhost:443/health | grep -E "Strict-Transport|X-Frame|Content-Security"
```

### Monitoring Renewal

Check logs for renewal activity:

```bash
# Follow logs during renewal
fleetctl logs --follow --filter "certificate"

# Check recent renewal events
fleetctl logs --since 24h --filter "ACME|certificate|renewal"
```

## Troubleshooting

### Common Issues

#### Let's Encrypt Rate Limits

Let's Encrypt has rate limits. Use staging for testing:

```toml
[tls.acme]
directory_url = "https://acme-staging-v02.api.letsencrypt.org/directory"
```

#### HTTP-01 Challenge Failures

- Verify domain DNS points to your server
- Ensure port 80 is open and accessible
- Check no other web server is running on port 80
- Verify firewall allows inbound traffic on port 80

#### DNS-01 Challenge Failures

- Verify DNS provider credentials are correct
- Check DNS provider API rate limits
- Ensure DNS propagation time (may take several minutes)

#### Certificate Not Trusted

For self-signed certificates, add to trusted store:

```bash
# On client machines
cp cert.pem /usr/local/share/ca-certificates/fleetd.crt
update-ca-certificates
```

### Port Permission Issues

```bash
# Allow binding to privileged ports
sudo setcap cap_net_bind_service=+ep $(which fleetctl)

# Or use port forwarding
sudo iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
sudo iptables -t nat -A PREROUTING -p tcp --dport 443 -j REDIRECT --to-port 8443
```

### Debug Commands

```bash
# Test ACME connectivity
curl -I https://acme-v02.api.letsencrypt.org/directory

# Check DNS resolution
nslookup fleet.example.com

# Test HTTP challenge endpoint
curl http://fleet.example.com/.well-known/acme-challenge/test

# Verify certificate chain
openssl s_client -connect fleet.example.com:443 -servername fleet.example.com
```

### Log Analysis

Important log patterns to monitor:

```bash
# Successful renewal
grep "Certificate renewed successfully" /var/log/fleetd.log

# Failed renewals
grep "Certificate renewal failed" /var/log/fleetd.log

# ACME challenges
grep "ACME.*challenge" /var/log/fleetd.log

# Certificate expiry warnings
grep "Certificate expires in" /var/log/fleetd.log
```

## Integration with Reverse Proxies

### nginx

```nginx
server {
    listen 443 ssl http2;
    server_name fleet.example.com;

    ssl_certificate /etc/fleetd/certs/cert.pem;
    ssl_certificate_key /etc/fleetd/certs/key.pem;

    location / {
        proxy_pass https://localhost:8443;
        proxy_ssl_verify off;  # fleetd uses self-signed for backend
    }
}

# HTTP redirect and ACME challenge handling
server {
    listen 80;
    server_name fleet.example.com;

    # Let's Encrypt challenges
    location /.well-known/acme-challenge/ {
        proxy_pass http://localhost:8080;
    }

    # Redirect other traffic to HTTPS
    location / {
        return 301 https://$server_name$request_uri;
    }
}
```

### Traefik

```yaml
# docker-compose.yml
services:
  traefik:
    image: traefik:v2.10
    command:
      - --providers.docker=true
      - --entrypoints.web.address=:80
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.letsencrypt.acme.email=admin@example.com
      - --certificatesresolvers.letsencrypt.acme.storage=/acme.json
      - --certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./acme.json:/acme.json
    ports:
      - "80:80"
      - "443:443"

  fleetd:
    image: fleetd:latest
    labels:
      - traefik.enable=true
      - traefik.http.routers.fleetd.rule=Host(`fleet.example.com`)
      - traefik.http.routers.fleetd.entrypoints=websecure
      - traefik.http.routers.fleetd.tls.certresolver=letsencrypt
```

## Advanced Configuration

### Multiple Domains

```toml
[tls]
mode = "auto"
domains = [
    "fleet.example.com",
    "api.fleet.example.com",
    "dashboard.fleet.example.com"
]
```

### Custom ACME Server

```toml
[tls.acme]
directory_url = "https://your-internal-ca.example.com/acme/directory"
```

### Certificate Hooks

Execute scripts on certificate events:

```bash
# /etc/fleetd/hooks/cert-renewed.sh
#!/bin/bash
echo "Certificate renewed at $(date)" >> /var/log/cert-events.log
systemctl reload nginx
```

## Migration Guide

### From Manual Certificates to Auto

1. Backup existing certificates
2. Update configuration to use auto mode
3. Restart fleetd services
4. Verify new certificates are issued

### From Self-Signed to Let's Encrypt

1. Ensure domain DNS is properly configured
2. Update configuration to auto mode
3. Add email for Let's Encrypt registration
4. Restart services and verify certificates

## API Integration

Access certificate information via API:

```bash
# Get certificate status
curl -H "Authorization: Bearer $API_TOKEN" \
     https://fleet.example.com/api/v1/certificates/status

# Trigger manual renewal
curl -X POST -H "Authorization: Bearer $API_TOKEN" \
     https://fleet.example.com/api/v1/certificates/renew
```

## DNS Provider Environment Variables

### Cloudflare
```bash
export CLOUDFLARE_API_TOKEN="your-token"
```

### AWS Route53
```bash
export AWS_ACCESS_KEY_ID="AKIAIOSFODNN7EXAMPLE"
export AWS_SECRET_ACCESS_KEY="wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
```

### Google Cloud DNS
```bash
export GCE_SERVICE_ACCOUNT_FILE="/path/to/service-account.json"
```

The certificate management system ensures your fleetd deployment maintains secure, automatically renewed certificates with minimal operational overhead.
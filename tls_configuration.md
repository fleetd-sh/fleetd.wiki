# TLS/HTTPS Configuration

This document describes how to configure TLS/HTTPS for production deployments of the fleetd APIs.

## Overview

Both the device-api and platform-api support TLS/HTTPS with the following features:

- Standard TLS with custom certificates
- Automatic TLS with Let's Encrypt
- Self-signed certificates for development
- HTTP to HTTPS redirect
- Security headers (HSTS, CSP, etc.)
- TLS 1.2+ with modern cipher suites

## Configuration Methods

### 1. Command-Line Flags

```bash
# Enable TLS with custom certificates
./bin/device-api \
  --tls \
  --tls-cert /path/to/cert.pem \
  --tls-key /path/to/key.pem

# Enable automatic TLS with Let's Encrypt
./bin/device-api \
  --tls \
  --tls-auto \
  --tls-domain fleetd.example.com

# Use self-signed certificate (development only)
./bin/device-api \
  --tls \
  --tls-self-signed
```

### 2. Environment Variables

```bash
# Custom certificates
export TLS_ENABLED=true
export TLS_CERT_FILE=/path/to/cert.pem
export TLS_KEY_FILE=/path/to/key.pem

# Automatic TLS
export TLS_ENABLED=true
export TLS_AUTO=true
export TLS_DOMAIN=fleetd.example.com

# Self-signed (development)
export TLS_ENABLED=true
export TLS_SELF_SIGNED=true
```

## Port Configuration

By default, when TLS is enabled:
- HTTPS: Port 443
- HTTP (redirect): Port 80

For development with non-root privileges:
- HTTPS: Port 8443 (when base port is 8080)
- HTTP (redirect): Port 8080

## Certificate Management

### Let's Encrypt (Recommended for Production)

Automatic certificate provisioning and renewal:

```bash
./bin/device-api \
  --tls \
  --tls-auto \
  --tls-domain api.yourcompany.com
```

Requirements:
- Domain must point to the server
- Port 80 must be accessible for ACME challenges
- Certificates are cached in `./certs` directory

### Custom Certificates

For existing certificates from a CA:

```bash
./bin/device-api \
  --tls \
  --tls-cert /etc/ssl/certs/server.crt \
  --tls-key /etc/ssl/private/server.key
```

### Self-Signed Certificates (Development Only)

Automatically generates a certificate valid for localhost:

```bash
./bin/device-api --tls --tls-self-signed
```

[WARNING] Self-signed certificates will show security warnings in browsers.
DO NOT use in production.

## Security Headers

When TLS is enabled, the following security headers are automatically added:

- **Strict-Transport-Security**: Forces HTTPS for 2 years
- **X-Frame-Options**: Prevents clickjacking
- **X-Content-Type-Options**: Prevents MIME type sniffing
- **X-XSS-Protection**: XSS protection for older browsers
- **Content-Security-Policy**: Restricts resource loading
- **Referrer-Policy**: Controls referrer information
- **Permissions-Policy**: Disables unused browser features

## TLS Configuration

The server uses secure TLS settings:

- **Minimum Version**: TLS 1.2
- **Cipher Suites**:
  - TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384
  - TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256
  - TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256
  - TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256
- **Curves**: P-256, X25519

## Production Deployment Example

### With Docker

```dockerfile
FROM alpine:latest
COPY device-api /usr/local/bin/
COPY certs/ /etc/fleetd/certs/

ENV TLS_ENABLED=true
ENV TLS_CERT_FILE=/etc/fleetd/certs/server.crt
ENV TLS_KEY_FILE=/etc/fleetd/certs/server.key

EXPOSE 443 80
CMD ["device-api"]
```

### With systemd

```ini
[Unit]
Description=Fleet Device API
After=network.target

[Service]
Type=simple
User=fleetd
ExecStart=/usr/local/bin/device-api
Environment="TLS_ENABLED=true"
Environment="TLS_AUTO=true"
Environment="TLS_DOMAIN=api.example.com"
Restart=always

[Install]
WantedBy=multi-user.target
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

## Troubleshooting

### Port Permission Denied

If you get permission denied on port 443/80:

```bash
# Option 1: Use capability (Linux)
sudo setcap 'cap_net_bind_service=+ep' ./bin/device-api

# Option 2: Use higher ports
./bin/device-api --port 8080 --tls
# This will use 8443 for HTTPS and 8080 for HTTP redirect

# Option 3: Use authbind
sudo apt-get install authbind
sudo touch /etc/authbind/byport/80
sudo touch /etc/authbind/byport/443
sudo chown fleetd /etc/authbind/byport/{80,443}
sudo chmod 755 /etc/authbind/byport/{80,443}
authbind --deep ./bin/device-api --tls
```

### Let's Encrypt Rate Limits

Let's Encrypt has rate limits. For testing, use staging:

```bash
# This would require modifying the code to support staging
# For now, use self-signed for testing
./bin/device-api --tls --tls-self-signed
```

### Certificate Errors

If clients get certificate errors:

1. Ensure the domain matches the certificate
2. Check certificate expiry: `openssl x509 -in cert.pem -noout -dates`
3. Verify certificate chain is complete
4. For self-signed, clients must explicitly trust the certificate

## Security Considerations

1. **Always use TLS in production** - Never expose APIs over plain HTTP
2. **Keep certificates secure** - Use proper file permissions (600)
3. **Regular updates** - Keep certificates renewed before expiry
4. **Monitor expiry** - Set up alerts for certificate expiration
5. **Use strong keys** - Minimum RSA 2048-bit or ECDSA P-256
6. **Disable weak protocols** - Only TLS 1.2+
7. **HSTS Preload** - Consider adding domain to HSTS preload list

## Performance Impact

TLS adds minimal overhead:
- ~1-5ms latency for handshake
- ~5-10% CPU overhead for encryption
- Negligible with modern hardware

For high-traffic deployments:
- Use HTTP/2 (enabled by default with TLS)
- Enable TLS session resumption
- Consider TLS termination at load balancer
- Use ECDSA certificates for better performance
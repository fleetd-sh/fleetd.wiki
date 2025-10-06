# Troubleshooting Guide

This guide helps diagnose and resolve common issues with the fleetd platform in production environments.

## Table of Contents
- [Quick Diagnostic Commands](#quick-diagnostic-commands)
- [Installation Issues](#installation-issues)
- [Service Startup Problems](#service-startup-problems)
- [API Errors](#api-errors)
- [Device Connection Issues](#device-connection-issues)
- [Database Problems](#database-problems)
- [Performance Issues](#performance-issues)
- [Authentication Problems](#authentication-problems)
- [Deployment Failures](#deployment-failures)
- [Certificate Problems](#certificate-problems)
- [Network Connectivity Issues](#network-connectivity-issues)
- [Monitoring & Logs](#monitoring--logs)
- [Error Code Reference](#error-code-reference)
- [Common Error Messages](#common-error-messages)
- [Advanced Debugging](#advanced-debugging)

## Quick Diagnostic Commands

### Rapid Health Check
```bash
#!/bin/bash
# quick-health-check.sh - Run this first for any issue

echo "=== fleetd Quick Health Check ==="

# Service status
echo "Services:"
systemctl is-active fleetd-platform-api && echo "✓ Platform API" || echo "✗ Platform API"
systemctl is-active fleetd-device-api && echo "✓ Device API" || echo "✗ Device API"

# Health endpoints
curl -sf http://localhost:8090/health > /dev/null && echo "✓ Platform API Health" || echo "✗ Platform API Health"
curl -sf http://localhost:8080/health > /dev/null && echo "✓ Device API Health" || echo "✗ Device API Health"

# Database
pg_isready -h localhost -U fleetd > /dev/null && echo "✓ Database" || echo "✗ Database"

# Resources
echo "CPU: $(top -bn1 | grep Cpu | awk '{print $2}')"
echo "Memory: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
echo "Disk: $(df / | tail -1 | awk '{print $5}')"

# Recent errors
error_count=$(journalctl --since "1 hour ago" --priority=err | grep -c fleetd || echo "0")
echo "Recent errors: $error_count"
```

### System Information Collection
```bash
#!/bin/bash
# collect-system-info.sh

echo "=== System Information ==="
echo "OS: $(uname -a)"
echo "fleetd Version: $(fleetctl version 2>/dev/null || echo 'unknown')"
echo "Docker: $(docker --version 2>/dev/null || echo 'not installed')"
echo "Uptime: $(uptime)"
echo "Load: $(cat /proc/loadavg)"

echo -e "\n=== Network Configuration ==="
echo "Listening ports:"
ss -tlnp | grep -E ':(22|80|443|5432|6379|8080|8090)'

echo -e "\n=== Environment Variables ==="
env | grep -E '^(FLEETD|DATABASE|REDIS|LOG)' | sort
```

## Installation Issues

### Problem: Installation script fails
```bash
curl -sSL https://get.fleetd.sh | sh
# Error: Permission denied
```

**Solution:**
```bash
# Use sudo or install to user directory
curl -sSL https://get.fleetd.sh | sudo sh
# Or
INSTALL_DIR=$HOME/.local/bin curl -sSL https://get.fleetd.sh | sh
```

### Problem: Docker not found
```
Error: Docker is not installed or not running
```

**Solution:**
```bash
# Install Docker
# macOS
brew install --cask docker

# Linux
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER

# Start Docker
sudo systemctl start docker  # Linux
open /Applications/Docker.app  # macOS
```

### Problem: Port already in use
```
Error: bind: address already in use
```

**Solution:**
```bash
# Find process using the port
sudo lsof -i :8080  # or :8090, :3000
# Kill the process
kill -9 <PID>

# Or use different ports
PLATFORM_API_PORT=8091 DEVICE_API_PORT=8082 just dev
```

## Service Startup Problems

### Problem: Services won't start
```bash
fleetctl start
# Error: services failed to start
```

**Debug steps:**
```bash
# Check service status
fleetctl status

# View logs
fleetctl logs platform-api
fleetctl logs device-api

# Check Docker containers
docker ps -a
docker logs fleetd-platform-api
docker logs fleetd-device-api

# Verify configuration
cat ~/.fleetd/config.toml
```

### Problem: Database connection failed
```
Error: dial tcp 127.0.0.1:5432: connect: connection refused
```

**Solution:**
```bash
# Check if PostgreSQL is running
docker ps | grep postgres

# Start PostgreSQL
docker-compose -f docker/docker-compose.production.yml up -d postgres

# Verify connection
psql -h localhost -U fleetd -d fleetd

# Check environment variables
echo $DATABASE_URL
```

### Problem: Valkey/Redis connection failed
```
Error: dial tcp 127.0.0.1:6379: connect: connection refused
```

**Solution:**
```bash
# Check if Valkey is running
docker ps | grep valkey

# Start Valkey
docker-compose -f docker/docker-compose.production.yml up -d valkey

# Test connection
docker exec -it fleetd-valkey valkey-cli ping
```

## API Errors

### Problem: 401 Unauthorized
```json
{"error": "unauthorized", "message": "Invalid or expired token"}
```

**Solution:**
```bash
# Login again
fleetctl login
# Or get a new API key
fleetctl api-key create --name debug

# Verify token
jwt decode $TOKEN
```

### Problem: 429 Too Many Requests
```json
{"error": "rate_limit_exceeded", "message": "Too many requests"}
```

**Solution:**
```bash
# Wait for rate limit to reset (check headers)
X-RateLimit-Reset: 1234567890

# Or increase rate limits in configuration
RATE_LIMIT_RPS=1000 just platform-api-dev
```

### Problem: 500 Internal Server Error
**Debug steps:**
```bash
# Check API logs
docker logs fleetd-platform-api --tail 100

# Enable debug logging
LOG_LEVEL=debug just platform-api-dev

# Check database
just db-migrate  # Run pending migrations
```

## Device Connection Issues

### Problem: Device enrollment fails
```
Error: enrollment failed: unauthorized
```

**Solution:**
```bash
# Generate new enrollment token
fleetctl fleet create-token --name test-device

# Verify token hasn't expired
echo $FLEET_ENROLLMENT_TOKEN | jwt decode

# Check device API is accessible
curl https://devices.fleet.yourdomain.com/api/v1/discovery
```

### Problem: Device not sending telemetry
**Debug steps:**
```bash
# Check device status
fleetctl device get <device-id>

# View device logs
fleetctl device logs <device-id>

# Test connectivity from device
curl -H "X-Device-Token: $TOKEN" https://devices.fleet.yourdomain.com/api/v1/device/heartbeat

# Check mTLS certificates (if enabled)
openssl s_client -connect devices.fleet.yourdomain.com:443 -cert device.crt -key device.key
```

### Problem: Devices going offline
**Possible causes:**
1. Network issues
2. Expired certificates
3. Device resource constraints

**Solutions:**
```bash
# Increase heartbeat timeout
DEVICE_TIMEOUT=10m just device-api-dev

# Check certificate expiry
openssl x509 -in device.crt -noout -dates

# Monitor device resources
ssh device "top -b -n 1"
```

## Database Problems

### Problem: Migration failed
```
Error: migration failed: syntax error
```

**Solution:**
```bash
# Check migration status
just db-migrate status

# Rollback last migration
just db-rollback

# Reset database (CAUTION: data loss)
just db-reset

# Run migrations manually
psql -h localhost -U fleetd -d fleetd -f internal/database/migrations/001_initial_schema.up.sql
```

### Problem: Database performance issues
**Debug steps:**
```bash
# Check slow queries
psql -c "SELECT * FROM pg_stat_statements ORDER BY mean_exec_time DESC LIMIT 10;"

# Check table sizes
psql -c "SELECT schemaname,tablename,pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;"

# Analyze tables
psql -c "ANALYZE;"

# Check connections
psql -c "SELECT count(*) FROM pg_stat_activity;"
```

## Performance Issues

### Problem: High CPU usage
**Debug steps:**
```bash
# Profile the application
go tool pprof http://localhost:8080/debug/pprof/profile?seconds=30

# Check goroutines
curl http://localhost:8080/debug/pprof/goroutine?debug=1

# Monitor metrics
curl http://localhost:8080/metrics | grep cpu
```

### Problem: Memory leak
**Debug steps:**
```bash
# Get heap profile
go tool pprof http://localhost:8080/debug/pprof/heap

# Monitor memory over time
while true; do curl -s http://localhost:8080/metrics | grep memory; sleep 10; done

# Force garbage collection
curl http://localhost:8080/debug/pprof/gc
```

### Problem: Slow API responses
**Solutions:**
```bash
# Enable caching
CACHE_ENABLED=true just platform-api-dev

# Increase database connections
DATABASE_MAX_CONNECTIONS=100 just platform-api-dev

# Add indexes
psql -c "CREATE INDEX idx_devices_fleet_id ON devices(fleet_id);"
```

## Authentication Problems

### Problem: Can't login
```
Error: invalid credentials
```

**Solution:**
```bash
# Reset admin password (development)
psql -U fleetd -d fleetd -c "UPDATE users SET password_hash = crypt('newpassword', gen_salt('bf')) WHERE email = 'admin@fleetd.local';"

# Create new admin user
fleetctl user create --email admin@example.com --role admin

# Check JWT secret
echo $JWT_SECRET  # Must match across services
```

### Problem: Token expired
```json
{"error": "token_expired", "message": "JWT token has expired"}
```

**Solution:**
```bash
# Login again
fleetctl login

# Use refresh token
curl -X POST http://localhost:8090/api/v1/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{"refresh_token": "'$REFRESH_TOKEN'"}'

# Increase token TTL
JWT_EXPIRY=24h just platform-api-dev
```

## Deployment Failures

### Problem: Deployment stuck at 0%
**Debug steps:**
```bash
# Check deployment status
fleetctl deployment get <deployment-id>

# View deployment logs
fleetctl deployment logs <deployment-id>

# Check device status
fleetctl fleet devices <fleet-id> --status updating

# Cancel stuck deployment
fleetctl deployment cancel <deployment-id>
```

### Problem: Devices failing update
**Common causes:**
1. Insufficient storage
2. Network timeout
3. Invalid artifact

**Solutions:**
```bash
# Verify artifact
sha256sum artifact.bin
curl -I https://updates.example.com/artifact.bin

# Increase timeout
fleetctl deployment create --timeout 3600

# Use staged rollout
fleetctl deployment create --strategy canary --canary-percent 10
```

## Monitoring & Logs

### View all logs
```bash
# Docker logs
docker-compose logs -f

# Service logs
just logs platform-api
just logs device-api

# System logs
journalctl -u fleetd -f

# Kubernetes logs
kubectl logs -n fleetd deployment/platform-api -f
```

### Enable debug logging
```bash
# Environment variable
LOG_LEVEL=debug just dev

# Configuration file
[logging]
level = "debug"
format = "json"

# Runtime change
curl -X POST http://localhost:8080/admin/log-level -d "level=debug"
```

### Metrics endpoints
```bash
# Prometheus metrics
curl http://localhost:8080/metrics
curl http://localhost:8081/metrics

# Health checks
curl http://localhost:8080/health
curl http://localhost:8080/health/ready
curl http://localhost:8080/health/live
```

## Common Error Messages

### "context deadline exceeded"
**Cause:** Request timeout
**Solution:** Increase timeout values or optimize slow operations

### "connection pool exhausted"
**Cause:** Too many concurrent database connections
**Solution:** Increase pool size or reduce connection usage

### "certificate verify failed"
**Cause:** Invalid or expired TLS certificate
**Solution:** Update certificates or disable verification (dev only)

### "insufficient resources"
**Cause:** System resource limits
**Solution:** Increase memory/CPU limits or scale horizontally

### "duplicate key value violates unique constraint"
**Cause:** Attempting to insert duplicate data
**Solution:** Check for existing records before insert

## Getting Help

If you're still experiencing issues:

1. **Check the documentation**
   - [Wiki](https://github.com/fleetd-sh/fleetd/wiki)
   - [API Docs](https://github.com/fleetd-sh/fleetd/tree/main/docs/api)

2. **Search existing issues**
   - [GitHub Issues](https://github.com/fleetd-sh/fleetd/issues)

3. **Ask the community**
   - [GitHub Discussions](https://github.com/fleetd-sh/fleetd/discussions)

4. **Report a bug**
   - Include Fleet version: `fleetctl version`
   - Include logs and error messages
   - Describe steps to reproduce
   - Mention your environment (OS, Docker version, etc.)

5. **Enable verbose logging**
   ```bash
   FLEETD_DEBUG=true LOG_LEVEL=trace just dev
   ```

Remember to sanitize sensitive information (passwords, tokens, etc.) before sharing logs or configuration files!

## Certificate Problems

### Problem: Certificate verification failed
```
Error: x509: certificate verify failed
```

**Debug steps:**
```bash
# Check certificate validity
openssl x509 -in /etc/ssl/fleetd/certs/server.crt -noout -dates
openssl x509 -in /etc/ssl/fleetd/certs/server.crt -noout -issuer -subject

# Verify certificate chain
openssl verify -CAfile /etc/ssl/fleetd/certs/ca.crt /etc/ssl/fleetd/certs/server.crt

# Check certificate permissions
ls -la /etc/ssl/fleetd/certs/
ls -la /etc/ssl/fleetd/private/

# Test certificate with curl
curl -v --cacert /etc/ssl/fleetd/certs/ca.crt https://localhost:8090/health
```

**Solution:**
```bash
# Regenerate certificates
fleetctl certs generate --force

# Or update certificate paths in config
vim /etc/fleetd/config.toml

# Fix permissions
chown -R fleetd:fleetd /etc/ssl/fleetd/
chmod 644 /etc/ssl/fleetd/certs/*
chmod 600 /etc/ssl/fleetd/private/*
```

### Problem: Certificate expired
```
Error: x509: certificate has expired
```

**Solution:**
```bash
# Check expiry date
openssl x509 -in /etc/ssl/fleetd/certs/server.crt -noout -enddate

# Renew certificates
fleetctl certs renew

# Update auto-renewal cron job
echo "0 2 * * * fleetd /usr/local/bin/fleetctl certs renew --quiet" | crontab -

# Restart services after renewal
systemctl restart fleetd-platform-api
systemctl restart fleetd-device-api
```

### Problem: mTLS handshake failure
```
Error: tls: handshake failure
```

**Debug steps:**
```bash
# Test mTLS connection
openssl s_client -connect localhost:8080 \
  -cert /etc/ssl/fleetd/certs/client.crt \
  -key /etc/ssl/fleetd/private/client.key \
  -CAfile /etc/ssl/fleetd/certs/ca.crt

# Check client certificate
openssl x509 -in /etc/ssl/fleetd/certs/client.crt -noout -text | grep -E "(Subject|Issuer|Not After)"

# Verify certificate trust chain
openssl verify -CAfile /etc/ssl/fleetd/certs/ca.crt /etc/ssl/fleetd/certs/client.crt
```

**Solution:**
```bash
# Regenerate client certificates
fleetctl certs generate-client --device-id test-device

# Update device configuration
fleetctl device config update --cert-path /etc/ssl/fleetd/certs/client.crt
```

## Network Connectivity Issues

### Problem: Cannot reach device API
```
Error: dial tcp: lookup devices.example.com: no such host
```

**Debug steps:**
```bash
# DNS resolution
nslookup devices.example.com
dig devices.example.com

# Network connectivity
ping devices.example.com
telnet devices.example.com 8080

# Check firewall rules
iptables -L
ufw status

# Check load balancer
curl -I http://load-balancer:8080/health
```

**Solution:**
```bash
# Update DNS records
# Configure load balancer health checks
# Open firewall ports
ufw allow 8080
ufw allow 8090

# Test connectivity from device
curl -v http://devices.example.com:8080/api/v1/discovery
```

### Problem: Intermittent connection timeouts
```
Error: context deadline exceeded
```

**Debug steps:**
```bash
# Monitor network latency
ping -c 100 devices.example.com | tail -5

# Check connection pool
curl -s http://localhost:8090/metrics | grep connection_pool

# Monitor active connections
ss -s
netstat -an | grep :8080 | wc -l

# Check for packet loss
mtr devices.example.com
```

**Solution:**
```bash
# Increase timeout values
export HTTP_TIMEOUT=60s
export DATABASE_TIMEOUT=30s

# Tune TCP settings
echo 'net.ipv4.tcp_keepalive_time = 300' >> /etc/sysctl.conf
sysctl -p

# Adjust connection pool
# In config.toml:
# max_open_connections = 100
# connection_max_lifetime = "1h"
```

## Error Code Reference

### HTTP Error Codes

| Code | Meaning | Common Causes | Solution |
|------|---------|---------------|----------|
| 400 | Bad Request | Invalid JSON, missing parameters | Validate request format |
| 401 | Unauthorized | Invalid/expired token | Re-authenticate or refresh token |
| 403 | Forbidden | Insufficient permissions | Check user role and permissions |
| 404 | Not Found | Resource doesn't exist | Verify resource ID |
| 409 | Conflict | Resource already exists | Use PUT instead of POST |
| 429 | Too Many Requests | Rate limit exceeded | Implement backoff and retry |
| 500 | Internal Server Error | Application error | Check server logs |
| 502 | Bad Gateway | Upstream server error | Check backend services |
| 503 | Service Unavailable | Service overloaded/maintenance | Check service capacity |
| 504 | Gateway Timeout | Upstream timeout | Increase timeout values |

### Database Error Codes

| Code | Meaning | Solution |
|------|---------|----------|
| 08000 | Connection exception | Check database connectivity |
| 08003 | Connection does not exist | Restart connection pool |
| 08006 | Connection failure | Check database server status |
| 23505 | Unique violation | Handle duplicate key errors |
| 40001 | Serialization failure | Implement retry logic |
| 53300 | Too many connections | Increase max_connections |

### Application Error Codes

| Code | Component | Description | Solution |
|------|-----------|-------------|----------|
| FLD001 | Authentication | Invalid credentials | Verify username/password |
| FLD002 | Device | Device not found | Check device ID |
| FLD003 | Fleet | Fleet not accessible | Verify permissions |
| FLD004 | Deployment | Deployment failed | Check device connectivity |
| FLD005 | Certificate | Certificate invalid | Regenerate certificates |
| FLD006 | Database | Connection failed | Check database status |
| FLD007 | Cache | Cache unavailable | Restart Redis/Valkey |
| FLD008 | Network | Network timeout | Check network connectivity |

## Advanced Debugging

### Memory Leak Investigation
```bash
# Generate heap profile
go tool pprof http://localhost:8090/debug/pprof/heap

# Monitor memory over time
watch -n 10 'ps -p $(pgrep fleetd-platform) -o pid,rss,vsz'

# Check for goroutine leaks
curl http://localhost:8090/debug/pprof/goroutine?debug=1 | head -20

# Memory analysis
curl http://localhost:8090/debug/pprof/heap > heap.prof
go tool pprof heap.prof
# (pprof) top10
# (pprof) list main.functionName
```

### CPU Performance Analysis
```bash
# CPU profiling
go tool pprof http://localhost:8090/debug/pprof/profile?seconds=30

# Real-time CPU monitoring
top -p $(pgrep fleetd-platform)

# Flame graph generation
curl http://localhost:8090/debug/pprof/profile?seconds=30 > cpu.prof
go tool pprof -http=:8081 cpu.prof
```

### Database Query Analysis
```sql
-- Slow query analysis
SELECT
  query,
  calls,
  total_exec_time,
  mean_exec_time,
  stddev_exec_time,
  rows
FROM pg_stat_statements
WHERE mean_exec_time > 1000  -- queries taking more than 1 second
ORDER BY mean_exec_time DESC
LIMIT 10;

-- Lock analysis
SELECT
  pid,
  query,
  state,
  wait_event_type,
  wait_event,
  query_start
FROM pg_stat_activity
WHERE wait_event_type IS NOT NULL;

-- Connection analysis
SELECT
  client_addr,
  state,
  count(*)
FROM pg_stat_activity
GROUP BY client_addr, state
ORDER BY count DESC;
```

### Debugging Checklist
```bash
#!/bin/bash
# debug-checklist.sh

echo "=== fleetd Debug Checklist ==="

# 1. System resources
echo "1. System Resources:"
echo "   CPU: $(top -bn1 | grep Cpu | awk '{print $2}')"
echo "   Memory: $(free | grep Mem | awk '{printf "%.1f%%", $3/$2 * 100.0}')"
echo "   Disk: $(df / | tail -1 | awk '{print $5}')"
echo "   Load: $(cat /proc/loadavg)"

# 2. Service status
echo -e "\n2. Service Status:"
for service in fleetd-platform-api fleetd-device-api postgresql redis; do
  if systemctl is-active $service > /dev/null; then
    echo "   ✓ $service: running"
  else
    echo "   ✗ $service: not running"
  fi
done

# 3. Network connectivity
echo -e "\n3. Network Connectivity:"
for port in 8080 8090 5432 6379; do
  if nc -z localhost $port; then
    echo "   ✓ Port $port: open"
  else
    echo "   ✗ Port $port: closed"
  fi
done

# 4. Log errors
echo -e "\n4. Recent Errors:"
error_count=$(journalctl --since "1 hour ago" --priority=err | grep -c fleetd || echo "0")
echo "   Error count (last hour): $error_count"

# 5. Configuration
echo -e "\n5. Configuration:"
if [ -f /etc/fleetd/config.toml ]; then
  echo "   ✓ Config file exists"
else
  echo "   ✗ Config file missing"
fi

# 6. Certificates
echo -e "\n6. Certificates:"
if [ -f /etc/ssl/fleetd/certs/server.crt ]; then
  expiry=$(openssl x509 -in /etc/ssl/fleetd/certs/server.crt -noout -enddate | cut -d= -f2)
  echo "   ✓ Certificate expires: $expiry"
else
  echo "   ✗ Certificate not found"
fi

echo -e "\n=== Debug Checklist Complete ==="
```
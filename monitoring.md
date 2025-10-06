# Monitoring & Observability

fleetd implements observability and protection through metrics, logging, tracing, and rate limiting with DDoS protection.

## Overview

The monitoring architecture combines the three pillars of observability with security controls:

- **Metrics**: Prometheus for time-series metrics
- **Logging**: Structured JSON logging with Loki aggregation
- **Tracing**: OpenTelemetry for distributed tracing with Jaeger
- **Rate Limiting**: Multi-layered protection with DDoS mitigation
- **Circuit Breakers**: Graceful degradation under load

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Metrics   │     │   Logging   │     │   Tracing   │
│ (Prometheus)│     │   (Loki)    │     │  (Jaeger)   │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                    │
       └───────────────────┴────────────────────┘
                           │
                    ┌──────▼──────┐
                    │   Grafana   │
                    │(Dashboards) │
                    └─────────────┘
```

## Quick Start

### 1. Start the Observability Stack

```bash
cd deployments/observability
docker-compose -f docker-compose.observability.yml up -d
```

### 2. Access the UIs

- **Grafana**: http://localhost:3000 (admin/admin)
- **Prometheus**: http://localhost:9090
- **Jaeger**: http://localhost:16686
- **Loki**: http://localhost:3100

### 3. Enable Observability in Your Services

```go
import "github.com/fleetd/fleetd/internal/observability"

// Initialize observability
obs, err := observability.New(ctx, observability.Config{
    ServiceName:    "fleetd-platform-api",
    ServiceVersion: "v1.0.0",
    Environment:    "production",

    // Metrics
    MetricsEnabled: true,
    MetricsAddr:   ":9091",

    // Logging
    LogLevel:  "info",
    LogFormat: "json",
    LogOutput: "stdout",

    // Tracing
    TracingEnabled:    true,
    TracingEndpoint:   "otel-collector:4317",
    TracingProtocol:   "grpc",
    TracingInsecure:   true,
    TracingSampleRate: 0.1,
})
defer obs.Shutdown(ctx)

// Use in HTTP server
http.Handle("/", obs.HTTPMiddleware(handler))

// Use logging
logger := obs.Logger
logger.Info("Service started")

// Use tracing
ctx, span := obs.Tracer.Start(ctx, "operation")
defer span.End()
```

## Metrics

### Key Metrics Exposed

#### Device Metrics
- `fleetd_devices_total`: Total number of devices by fleet and type
- `fleetd_devices_online`: Number of online devices
- `fleetd_devices_registrations_total`: Device registration counter
- `fleetd_devices_heartbeats_total`: Device heartbeat counter
- `fleetd_devices_errors_total`: Device error counter

#### Update Metrics
- `fleetd_updates_initiated_total`: Update initiation counter
- `fleetd_updates_successful_total`: Successful update counter
- `fleetd_updates_failed_total`: Failed update counter
- `fleetd_updates_duration_seconds`: Update duration histogram
- `fleetd_updates_rollbacks_total`: Rollback counter

#### API Metrics
- `fleetd_http_requests_total`: HTTP request counter
- `fleetd_http_request_duration_seconds`: Request duration histogram
- `fleetd_http_response_size_bytes`: Response size histogram
- `fleetd_http_active_connections`: Active connection gauge

#### System Metrics
- `fleetd_system_cpu_usage_percent`: CPU usage by core
- `fleetd_system_memory_usage_bytes`: Memory usage by type
- `fleetd_system_disk_usage_bytes`: Disk usage
- `fleetd_network_bytes_received_total`: Network bytes received
- `fleetd_network_bytes_transmitted_total`: Network bytes transmitted

### Custom Metrics

```go
// Record custom metrics
obs.Metrics.RecordDeviceRegistration("fleet-1", true)
obs.Metrics.RecordUpdateStart("fleet-1", "firmware", "v2.0.0")
obs.Metrics.RecordHTTPRequest("GET", "/api/devices", "200", duration, size)
```

### Prometheus Queries

Common queries for monitoring:

```promql
# Device availability
(sum(fleetd_devices_online) / sum(fleetd_devices_total)) * 100

# Update success rate (5m)
(sum(rate(fleetd_updates_successful_total[5m])) /
 sum(rate(fleetd_updates_initiated_total[5m]))) * 100

# API error rate
sum(rate(fleetd_http_requests_total{status=~"5.."}[5m])) /
sum(rate(fleetd_http_requests_total[5m]))

# P99 latency
histogram_quantile(0.99,
  sum(rate(fleetd_http_request_duration_seconds_bucket[5m])) by (le))
```

## Logging

### Structured Logging

All logs are output in JSON format with consistent fields:

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "info",
  "service": "fleetd-platform-api",
  "environment": "production",
  "version": "v1.0.0",
  "trace_id": "abc123",
  "span_id": "def456",
  "message": "Device registered",
  "device_id": "device-001",
  "fleet_id": "fleet-1"
}
```

### Log Levels

- **DEBUG**: Detailed debugging information
- **INFO**: General informational messages
- **WARN**: Warning messages for potential issues
- **ERROR**: Error messages for failures

### Using the Logger

```go
// Basic logging
logger.Info("Service started")
logger.Error("Failed to connect", zap.Error(err))

// With context fields
logger.WithDevice(deviceID, deviceType).Info("Device connected")
logger.WithUpdate(updateID, updateType, version).Warn("Update slow")

// With HTTP request context
logger.WithHTTPRequest(method, path, status, duration).Info("Request handled")

// Audit logging
logger.Audit("device.register", userID, deviceID, "success", metadata)

// Performance logging
logger.Performance("database.query", duration, metadata)
```

### Log Aggregation with Loki

Query logs in Grafana:

```logql
# All errors for a specific device
{service="fleetd-platform-api"} |= "device-001" | json | level="error"

# Slow API requests
{service="fleetd-platform-api"} | json | http_duration > 1

# Device registration failures
{service="fleetd-device-api"} |= "registration" | json | result="failure"
```

## Tracing

### Distributed Tracing with OpenTelemetry

fleetd uses OpenTelemetry for distributed tracing across services.

### Creating Spans

```go
// Start a span
ctx, span := tracer.Start(ctx, "ProcessDevice")
defer span.End()

// Add attributes
span.SetAttributes(
    attribute.String("device.id", deviceID),
    attribute.String("device.type", deviceType),
)

// Record errors
if err != nil {
    span.RecordError(err)
    span.SetStatus(codes.Error, err.Error())
}

// Add events
span.AddEvent("device.validated", trace.WithAttributes(
    attribute.String("validation.result", "passed"),
))
```

### Trace Context Propagation

```go
// HTTP client with trace propagation
client := &http.Client{
    Transport: otelhttp.NewTransport(http.DefaultTransport),
}

// gRPC with trace propagation
conn, err := grpc.Dial(addr,
    grpc.WithUnaryInterceptor(otelgrpc.UnaryClientInterceptor()),
    grpc.WithStreamInterceptor(otelgrpc.StreamClientInterceptor()),
)
```

## Rate Limiting & DDoS Protection

fleetd implements multi-layered rate limiting and DDoS protection to ensure service reliability and prevent abuse.

### Protection Architecture

```
┌─────────────────────────────────────────────────┐
│                  Client Request                  │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
              ┌────────────────┐
              │ DDoS Protection│ ◄── IP Blacklist/Whitelist
              └────────┬───────┘
                       │
                       ▼
              ┌────────────────┐
              │  Rate Limiter  │ ◄── Token Bucket Algorithm
              └────────┬───────┘
                       │
                       ▼
              ┌────────────────┐
              │ Circuit Breaker│ ◄── Error Threshold Monitor
              └────────┬───────┘
                       │
                       ▼
              ┌────────────────┐
              │   Application  │
              └────────────────┘
```

### Rate Limiting Configuration

```yaml
rate_limiting:
  enabled: true

  global:
    requests_per_second: 100
    burst_size: 200

  device:
    requests_per_minute: 60
    burst_size: 10
    metrics_rpm: 120        # Higher limit for metrics
    metrics_burst: 20

  ddos:
    enabled: true
    max_connections_per_ip: 100
    max_requests_per_ip_per_min: 1000
    ban_duration: 15m

  circuit_breaker:
    enabled: true
    error_threshold: 50
    error_window: 1m
    recovery_timeout: 30s
```

### Device Type Limits

```yaml
device_types:
  full:
    requests_per_minute: 120
    burst_size: 20
    description: "Full-featured devices (servers, powerful edge devices)"

  constrained:
    requests_per_minute: 60
    burst_size: 10
    description: "Resource-constrained devices (Raspberry Pi, small IoT)"

  minimal:
    requests_per_minute: 30
    burst_size: 5
    description: "Minimal devices (sensors, microcontrollers)"
```

### Implementation

```go
import (
    "github.com/fleetd/fleetd/internal/middleware"
    "github.com/fleetd/fleetd/internal/config"
)

// Initialize rate limiter
rlConfig := config.DefaultRateLimitConfig()
rateLimiter := middleware.NewRateLimiter(
    rlConfig.ToMiddlewareConfig(),
    logger,
)

// Apply to HTTP server
http.Handle("/", rateLimiter.Middleware(handler))
```

### Rate Limiting Headers

All rate-limited responses include standard headers:

```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1642098765
Retry-After: 60
```

### Error Responses

#### Rate Limit Exceeded (429)
```json
{
  "error": "rate_limit_exceeded",
  "message": "Rate limit exceeded",
  "retry_after": 60
}
```

#### Circuit Breaker Open (503)
```json
{
  "error": "service_unavailable",
  "message": "Service temporarily unavailable due to high error rate",
  "retry_after": 30
}
```

## Alerts

### Critical Alerts

- **HighAPIErrorRate**: API error rate > 5%
- **HighUpdateFailureRate**: Update failure rate > 10%
- **DatabaseConnectionPoolExhaustion**: > 90% connections active
- **HighDiskUsage**: Disk usage > 90%
- **HighAgentRestartRate**: Agent restarting > 0.1/sec
- **HighRejectionRate**: Rate limit rejection rate > 10/s
- **CircuitBreakerOpen**: Circuit breaker is open
- **DDoSAttack**: Potential DDoS attack detected

### Warning Alerts

- **HighAPILatency**: P99 latency > 1s
- **LowDeviceOnlineRate**: < 80% devices online
- **SlowUpdateDuration**: P95 update time > 1 hour
- **HighCPUUsage**: CPU > 80%
- **HighMemoryUsage**: Memory > 2GB

### Alert Configuration

Edit `deployments/observability/alertmanager/alertmanager.yml`:

```yaml
route:
  receiver: 'slack'
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty'
    - match:
        severity: warning
      receiver: 'slack'

receivers:
  - name: 'slack'
    slack_configs:
      - api_url: 'YOUR_SLACK_WEBHOOK_URL'
        channel: '#fleetd-alerts'

  - name: 'pagerduty'
    pagerduty_configs:
      - service_key: 'YOUR_PAGERDUTY_KEY'
```

## Grafana Dashboards

### Available Dashboards

1. **Fleet Overview**: High-level fleet metrics
   - Total devices by fleet
   - Online device percentage
   - Update success rate
   - API request rate and latency

2. **Device Details**: Per-device metrics
   - Device health status
   - Heartbeat frequency
   - Error rates
   - Resource usage

3. **Update Analytics**: Update system metrics
   - Update duration distribution
   - Rollback frequency
   - Success/failure rates by type
   - Campaign progress

4. **System Performance**: Infrastructure metrics
   - CPU/Memory/Disk usage
   - Network throughput
   - Database performance
   - Service health

5. **Rate Limiting Dashboard**: Protection metrics
   - Request rate by result (allowed/rejected/banned)
   - Rejection reasons breakdown
   - Active visitors count
   - Circuit breaker status
   - Ban events timeline

### Creating Custom Dashboards

1. Access Grafana at http://localhost:3000
2. Click "+" → "Create Dashboard"
3. Add panels with Prometheus queries
4. Save dashboard to `deployments/observability/grafana-dashboards/`

## SLIs and SLOs

### Service Level Indicators (SLIs)

- **Availability**: Percentage of successful API requests
- **Latency**: P99 response time < 1 second
- **Device Connectivity**: > 95% devices online
- **Update Success**: > 90% updates successful
- **Data Freshness**: Metrics < 1 minute old

### Service Level Objectives (SLOs)

| SLI | Target | Measurement Window |
|-----|--------|-------------------|
| API Availability | 99.9% | 30 days |
| API Latency P99 | < 1s | 1 hour |
| Device Connectivity | > 95% | 24 hours |
| Update Success Rate | > 90% | 7 days |
| Metrics Freshness | < 1min | 5 minutes |

### Error Budget

```promql
# Calculate error budget consumption
(1 - (sum(rate(fleetd_http_requests_total{status!~"5.."}[30d])) /
      sum(rate(fleetd_http_requests_total[30d])))) * 100
```

## Rate Limiting Metrics

### Prometheus Metrics

```promql
# Rate limit requests by result
fleetd_ratelimit_requests_total{result="allowed|rejected|banned"}

# Rejection reasons
fleetd_ratelimit_rejections_total{reason="rate_exceeded|circuit_open|banned"}

# Active visitors
fleetd_ratelimit_active_visitors

# Circuit breaker state (0=closed, 1=half-open, 2=open)
fleetd_circuit_breaker_state{service="api"}

# Ban events
fleetd_ratelimit_bans_total{reason="rate_abuse|suspicious_activity|ddos"}
```

### Key Queries

```promql
# Top rejected IPs (requires recording rule)
topk(10, sum by (ip) (
  rate(fleetd_ratelimit_rejections_total[5m])
))

# Rate limit efficiency
(
  sum(rate(fleetd_ratelimit_requests_total{result="allowed"}[5m]))
  /
  sum(rate(fleetd_ratelimit_requests_total[5m]))
) * 100

# Circuit breaker availability
avg_over_time(
  fleetd_circuit_breaker_state{service="api"}[1h]
) == 0
```

## Production Deployment

### Resource Requirements

| Component | CPU | Memory | Storage |
|-----------|-----|--------|---------|
| Prometheus | 2 cores | 4GB | 100GB SSD |
| Grafana | 1 core | 2GB | 10GB |
| Loki | 2 cores | 4GB | 100GB SSD |
| Jaeger | 2 cores | 4GB | 50GB SSD |
| OTEL Collector | 1 core | 2GB | 10GB |

### High Availability Setup

For production, deploy with replication:

```yaml
# prometheus-ha.yml
global:
  external_labels:
    replica: '1'

# Deploy multiple Prometheus instances with different replica labels
# Use Thanos or Cortex for long-term storage and global view
```

### Security Considerations

1. **Enable Authentication**:
   ```yaml
   # Grafana
   GF_SECURITY_ADMIN_USER: secure_user
   GF_SECURITY_ADMIN_PASSWORD: secure_password
   GF_AUTH_ANONYMOUS_ENABLED: false
   ```

2. **Use TLS**:
   ```yaml
   # Prometheus
   tls_config:
     cert_file: /etc/prometheus/cert.pem
     key_file: /etc/prometheus/key.pem
   ```

3. **Network Isolation**:
   - Deploy observability stack in separate network
   - Use firewall rules to restrict access
   - Enable service mesh for mTLS

### Backup and Retention

1. **Metrics Retention**:
   ```yaml
   # Prometheus
   --storage.tsdb.retention.time=90d
   --storage.tsdb.retention.size=100GB
   ```

2. **Log Retention**:
   ```yaml
   # Loki
   limits_config:
     retention_period: 744h # 31 days
   ```

3. **Backup Strategy**:
   ```bash
   # Backup Prometheus data
   tar -czf prometheus-backup.tar.gz /prometheus

   # Backup Grafana dashboards
   tar -czf grafana-backup.tar.gz /var/lib/grafana
   ```

## Troubleshooting

### Common Issues

1. **Metrics not appearing**:
   - Check service is exposing metrics endpoint
   - Verify Prometheus scrape configuration
   - Check network connectivity

2. **Logs not collected**:
   - Verify log format is JSON
   - Check Promtail configuration
   - Ensure log volume mounts are correct

3. **Traces incomplete**:
   - Verify trace propagation headers
   - Check sampling rate configuration
   - Ensure all services have tracing enabled

4. **High memory usage**:
   - Reduce retention periods
   - Increase compaction frequency
   - Add resource limits to containers

5. **Legitimate Traffic Blocked**:
   - Increase rate limits for affected endpoints
   - Whitelist trusted IPs
   - Implement API key tiers

### Debug Commands

```bash
# Check Prometheus targets
curl http://localhost:9090/api/v1/targets

# Verify Loki is receiving logs
curl http://localhost:3100/loki/api/v1/labels

# Check Jaeger service list
curl http://localhost:16686/api/services

# Test metrics endpoint
curl http://localhost:9091/metrics

# View OTEL Collector metrics
curl http://localhost:8888/metrics

# Test rate limit headers
for i in {1..150}; do
  curl -i http://localhost:8080/api/v1/devices \
    -H "X-API-Key: test-key" \
    | grep -E "X-RateLimit|HTTP"
  sleep 0.1
done
```

## Performance Optimization

### Metrics Cardinality

Keep cardinality low by:
- Limiting label values
- Avoiding high-cardinality labels (user_id, request_id)
- Using recording rules for complex queries

### Query Optimization

```yaml
# Recording rules for expensive queries
groups:
  - name: aggregations
    interval: 30s
    rules:
      - record: fleetd:api:request_rate
        expr: sum(rate(fleetd_http_requests_total[5m])) by (service)
```

### Resource Tuning

```yaml
# Prometheus memory calculation
memory_needed = retention_time * ingested_samples_per_second * bytes_per_sample

# Loki chunk cache
chunk_store_config:
  chunk_cache_config:
    embedded_cache:
      enabled: true
      max_size_mb: 500
```

### Rate Limiting Performance

Each visitor entry uses approximately:
- Base: 64 bytes
- Rate limiter: 32 bytes
- Circuit breaker: 48 bytes
- **Total: ~144 bytes per visitor**

With 10,000 active visitors: ~1.4 MB

Rate limiting adds minimal overhead:
- Token bucket check: ~50ns
- Visitor lookup: ~100ns (map access)
- Total overhead: <1% for typical workloads

## References

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [OpenTelemetry Documentation](https://opentelemetry.io/docs/)
- [Loki Documentation](https://grafana.com/docs/loki/)
- [Jaeger Documentation](https://www.jaegertracing.io/docs/)
- [Token Bucket Algorithm](https://en.wikipedia.org/wiki/Token_bucket)
- [Circuit Breaker Pattern](https://martinfowler.com/bliki/CircuitBreaker.html)
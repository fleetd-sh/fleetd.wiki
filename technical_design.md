# Technical Design

This document covers the technical design of fleetd, including agent implementation strategies and fleet service architecture.

## Agent Implementation Strategy

The fleetd agent is the on-device daemon that enables remote management. It must be lightweight while providing essential functionality across different hardware platforms.

### Platform Requirements

#### Tier 1: Microcontrollers (Most Constrained)
```yaml
ESP32:
  RAM: 320 KB
  Flash: 4-16 MB
  Network: WiFi
  Agent Size: < 100 KB
  Language: C

Arduino (Uno):
  RAM: 2 KB
  Flash: 32 KB
  Network: External module
  Agent Size: < 10 KB
  Language: C++

STM32:
  RAM: 20-256 KB
  Flash: 64KB-2MB
  Network: Various
  Agent Size: < 50 KB
  Language: C
```

#### Tier 2: RTOS Systems
```yaml
FreeRTOS:
  RAM: 128 KB+
  Flash: 512 KB+
  Agent Size: < 200 KB
  Language: C

Zephyr:
  RAM: 256 KB+
  Flash: 1 MB+
  Agent Size: < 300 KB
  Language: C
```

#### Tier 3: Linux Systems
```yaml
Raspberry Pi:
  RAM: 512 MB+
  Storage: SD Card
  Agent Size: < 5 MB
  Language: Go

Industrial Linux:
  RAM: 256 MB+
  Storage: eMMC
  Agent Size: < 5 MB
  Language: Go
```

### Core Agent Design

#### Minimal Core (All Platforms)
```c
// Absolute minimum functionality
struct fleetd_agent {
    char device_id[32];
    char api_endpoint[128];
    uint8_t auth_token[64];

    // Core functions
    void (*heartbeat)(void);
    void (*report_status)(void);
    void (*check_updates)(void);
};

// Basic protocol - fits in < 256 bytes
typedef struct {
    uint8_t  msg_type;    // HEARTBEAT, STATUS, UPDATE_CHECK
    uint16_t msg_len;
    uint32_t timestamp;
    uint8_t  device_id[16];
    uint8_t  payload[];   // Variable length
} fleetd_message_t;
```

#### Progressive Enhancement
```
Core (All Devices)
├── Heartbeat
├── Basic Status
└── Update Check

Enhanced (RTOS+)
├── Telemetry Collection
├── Configuration Management
└── Command Execution

Full (Linux)
├── Container Management
├── Log Streaming
├── File Transfer
├── Shell Access
└── Custom Metrics
```

### Implementation by Platform

#### ESP32 Agent

**Architecture**:
```c
// esp32/main/fleetd_agent.c

#define FLEETD_TASK_STACK_SIZE 4096
#define FLEETD_QUEUE_SIZE 10

void fleetd_task(void *pvParameters) {
    fleetd_config_t config;
    fleetd_load_config(&config);

    while (1) {
        // Heartbeat every 30 seconds
        if (xTaskGetTickCount() - last_heartbeat > pdMS_TO_TICKS(30000)) {
            fleetd_send_heartbeat(&config);
            last_heartbeat = xTaskGetTickCount();
        }

        // Check for updates every 5 minutes
        if (xTaskGetTickCount() - last_update > pdMS_TO_TICKS(300000)) {
            fleetd_check_updates(&config);
            last_update = xTaskGetTickCount();
        }

        // Process commands from queue
        fleetd_command_t cmd;
        if (xQueueReceive(command_queue, &cmd, 0) == pdTRUE) {
            fleetd_execute_command(&cmd);
        }

        vTaskDelay(pdMS_TO_TICKS(1000)); // 1 second loop
    }
}

// Minimal HTTPS client
esp_err_t fleetd_send_heartbeat(fleetd_config_t *config) {
    esp_http_client_config_t http_config = {
        .url = config->endpoint,
        .method = HTTP_METHOD_POST,
        .timeout_ms = 5000,
        .buffer_size = 512,  // Small buffer
    };

    esp_http_client_handle_t client = esp_http_client_init(&http_config);

    // Minimal JSON payload
    char payload[128];
    snprintf(payload, sizeof(payload),
        "{\"id\":\"%s\",\"fw\":\"%s\",\"up\":%lu}",
        config->device_id,
        APP_VERSION,
        esp_timer_get_time() / 1000000);

    esp_http_client_set_post_field(client, payload, strlen(payload));
    esp_err_t err = esp_http_client_perform(client);
    esp_http_client_cleanup(client);

    return err;
}
```

**Memory Optimization**:
```c
// Use static allocation where possible
static StaticTask_t fleetd_task_buffer;
static StackType_t fleetd_stack[FLEETD_TASK_STACK_SIZE];

// Reuse buffers
static uint8_t shared_buffer[256];  // Used for multiple purposes

// Compact data structures
typedef struct __attribute__((packed)) {
    uint16_t temp;      // Temperature * 100
    uint16_t humidity;  // Humidity * 100
    uint32_t uptime;    // Seconds
} sensor_data_t;     // Only 8 bytes!
```

#### Arduino Agent

**Ultra-Minimal Implementation**:
```cpp
// arduino/FleetdAgent/FleetdAgent.ino

class FleetdAgent {
private:
    char deviceId[17];  // 16 chars + null
    unsigned long lastHeartbeat;

public:
    void begin(const char* id) {
        strncpy(deviceId, id, 16);
        lastHeartbeat = 0;
    }

    void loop() {
        unsigned long now = millis();

        // Send heartbeat every 60 seconds
        if (now - lastHeartbeat > 60000) {
            sendHeartbeat();
            lastHeartbeat = now;
        }
    }

    void sendHeartbeat() {
        // Minimal UDP packet (no HTTPS on Uno)
        byte packet[32];
        packet[0] = 0x01;  // Heartbeat message type
        memcpy(&packet[1], deviceId, 16);

        // Add basic telemetry (4 bytes)
        int temp = analogRead(A0);
        packet[17] = temp >> 8;
        packet[18] = temp & 0xFF;

        uint16_t freeRam = getFreeRam();
        packet[19] = freeRam >> 8;
        packet[20] = freeRam & 0xFF;

        // Send via Ethernet/WiFi shield
        udp.beginPacket(serverIP, serverPort);
        udp.write(packet, 21);
        udp.endPacket();
    }

    int getFreeRam() {
        extern int __heap_start, *__brkval;
        int v;
        return (int)&v - (__brkval == 0 ? (int)&__heap_start : (int)__brkval);
    }
};
```

#### Linux Agent (Go)

**Full-Featured Implementation**:
```go
// linux/agent/agent.go

type Agent struct {
    config     *Config
    client     *DeviceAPIClient
    metrics    *MetricsCollector
    updater    *UpdateManager
    commander  *CommandExecutor
    discovery  *mDNSBroadcaster
}

func (a *Agent) Run(ctx context.Context) error {
    g, ctx := errgroup.WithContext(ctx)

    // Heartbeat loop
    g.Go(func() error {
        ticker := time.NewTicker(30 * time.Second)
        defer ticker.Stop()

        for {
            select {
            case <-ticker.C:
                if err := a.sendHeartbeat(); err != nil {
                    log.Error("heartbeat failed", "error", err)
                }
            case <-ctx.Done():
                return ctx.Err()
            }
        }
    })

    // Metrics collection
    g.Go(func() error {
        ticker := time.NewTicker(1 * time.Minute)
        defer ticker.Stop()

        for {
            select {
            case <-ticker.C:
                metrics := a.metrics.Collect()
                if err := a.client.SendMetrics(metrics); err != nil {
                    log.Error("metrics send failed", "error", err)
                    a.metrics.Buffer(metrics) // Store for retry
                }
            case <-ctx.Done():
                return ctx.Err()
            }
        }
    })

    // Update checking
    g.Go(func() error {
        ticker := time.NewTicker(5 * time.Minute)
        defer ticker.Stop()

        for {
            select {
            case <-ticker.C:
                if update, err := a.updater.CheckForUpdates(); err == nil && update != nil {
                    if err := a.updater.ApplyUpdate(update); err != nil {
                        log.Error("update failed", "error", err)
                    }
                }
            case <-ctx.Done():
                return ctx.Err()
            }
        }
    })

    // Command polling
    g.Go(func() error {
        for {
            commands, err := a.client.GetPendingCommands()
            if err != nil {
                time.Sleep(10 * time.Second)
                continue
            }

            for _, cmd := range commands {
                result := a.commander.Execute(cmd)
                a.client.ReportCommandResult(result)
            }

            time.Sleep(5 * time.Second)
        }
    })

    // mDNS broadcasting (if enabled)
    if a.config.EnableDiscovery {
        g.Go(func() error {
            return a.discovery.Broadcast(ctx)
        })
    }

    return g.Wait()
}
```

### Communication Protocol

#### Binary Protocol (MCUs)
```c
// Compact binary format for constrained devices
typedef enum {
    MSG_HEARTBEAT = 0x01,
    MSG_TELEMETRY = 0x02,
    MSG_UPDATE_CHECK = 0x03,
    MSG_UPDATE_RESPONSE = 0x04,
    MSG_COMMAND = 0x05,
    MSG_COMMAND_RESULT = 0x06,
} message_type_t;

// Total: 32 bytes for basic heartbeat
typedef struct __attribute__((packed)) {
    uint8_t  type;           // 1 byte
    uint8_t  version;        // 1 byte
    uint16_t length;         // 2 bytes
    uint32_t timestamp;      // 4 bytes
    uint8_t  device_id[16];  // 16 bytes
    uint8_t  payload[8];     // 8 bytes (varies)
} fleetd_packet_t;
```

#### JSON Protocol (Linux/RTOS)
```json
{
  "type": "heartbeat",
  "device_id": "rpi-001-workshop",
  "timestamp": 1704067200,
  "data": {
    "uptime": 86400,
    "version": "1.2.3",
    "cpu_usage": 15.2,
    "memory_used": 256000000,
    "temperature": 45.5
  }
}
```

### Resource Constraints

#### Memory Budget
```yaml
Platform      Total RAM    Agent Budget
Arduino Uno   2 KB         < 500 bytes
ESP8266      80 KB         < 10 KB
ESP32        320 KB        < 30 KB
STM32F4      192 KB        < 20 KB
RPi Zero     512 MB        < 10 MB
```

#### Network Optimization
```c
// Strategies for bandwidth reduction

// 1. Delta encoding for telemetry
uint16_t last_temp = 0;
void send_temp_delta(uint16_t current) {
    int8_t delta = current - last_temp;
    if (abs(delta) < 127) {
        send_byte(delta);  // 1 byte instead of 2
    } else {
        send_word(current | 0x8000);  // Full value
    }
    last_temp = current;
}

// 2. Batch small messages
#define BATCH_SIZE 10
metric_t batch[BATCH_SIZE];
int batch_count = 0;

void add_metric(metric_t m) {
    batch[batch_count++] = m;
    if (batch_count >= BATCH_SIZE) {
        send_batch();
        batch_count = 0;
    }
}

// 3. Compression for larger payloads
#ifdef USE_COMPRESSION
    size_t compressed_size;
    uint8_t* compressed = lz4_compress(data, size, &compressed_size);
    send_compressed(compressed, compressed_size);
#endif
```

## Fleet Service Design

The Public Fleet Service provides a unified, GitOps-friendly API for managing edge device deployments at scale.

### Architecture Overview

```mermaid
graph TB
    subgraph "CI/CD Layer"
        GA[GitHub Actions]
        GL[GitLab CI]
        CLI[fleetctl CLI]
    end

    subgraph "Control Plane"
        API[Public FleetService API]
        US[UpdateService]
        BS[BinaryService]
        DB[(Database)]
    end

    subgraph "Edge Devices"
        A1[Agent 1]
        A2[Agent 2]
        AN[Agent N]
    end

    GA --> API
    GL --> API
    CLI --> API

    API --> US
    API --> BS
    API --> DB

    US --> A1
    US --> A2
    US --> AN
```

### Core Concepts

#### 1. Deployment Manifest
A declarative YAML/JSON specification that defines the desired state of a fleet:

```yaml
apiVersion: fleet.v1
kind: Deployment
metadata:
  name: production-firmware
  namespace: warehouse-robots
spec:
  selector:
    matchLabels:
      environment: production
      type: warehouse-robot
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 10%
      maxSurge: 20%
  template:
    spec:
      artifacts:
        - name: robot-firmware
          version: v2.4.1
          url: ghcr.io/company/robot-firmware:v2.4.1
          checksum: sha256:abc123...
      config:
        motor_speed: 1.5
        sensor_threshold: 0.8
      healthCheck:
        httpGet:
          path: /health
          port: 8080
        initialDelaySeconds: 30
        periodSeconds: 10
```

#### 2. GitOps Workflow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repo
    participant CI as GitHub Actions
    participant Fleet as FleetService
    participant Device as Edge Devices

    Dev->>Git: Push deployment.yaml
    Git->>CI: Trigger workflow
    CI->>CI: Build & test artifacts
    CI->>Fleet: Apply deployment manifest
    Fleet->>Fleet: Validate & store intent
    Fleet->>Device: Schedule updates
    Device->>Fleet: Report status
    Fleet->>CI: Return deployment ID
    CI->>Git: Update status check
```

### API Design

#### Core Deployment Operations

##### 1. CreateDeployment
```protobuf
message CreateDeploymentRequest {
  string manifest = 1;  // YAML/JSON manifest
  bool dry_run = 2;     // Validate without applying
  string idempotency_key = 3;  // For retries
}

message CreateDeploymentResponse {
  string deployment_id = 1;
  DeploymentStatus status = 2;
  repeated ValidationWarning warnings = 3;
}
```

**Implementation:**
- Parse and validate manifest
- Check device selector matches
- Create UpdateCampaign via UpdateService
- Store deployment intent in database
- Return deployment ID for tracking

##### 2. GetDeployment
```protobuf
message GetDeploymentRequest {
  string deployment_id = 1;
  bool include_device_status = 2;
}

message GetDeploymentResponse {
  Deployment deployment = 1;
  repeated DeviceDeploymentStatus device_statuses = 2;
}
```

##### 3. RollbackDeployment
```protobuf
message RollbackDeploymentRequest {
  string deployment_id = 1;
  string target_version = 2;  // Optional specific version
}
```

### GitHub Actions Integration

#### Example Workflow

```yaml
name: Deploy to Fleet

on:
  push:
    branches: [main]
    paths:
      - 'deployments/*.yaml'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build Firmware
        run: |
          make build
          docker build -t ghcr.io/${{ github.repository }}/firmware:${{ github.sha }} .
          docker push ghcr.io/${{ github.repository }}/firmware:${{ github.sha }}

      - name: Deploy to Fleet
        uses: fleetd/deploy-action@v1
        with:
          manifest: deployments/production.yaml
          fleet_url: ${{ secrets.FLEET_URL }}
          api_key: ${{ secrets.FLEET_API_KEY }}
          wait: true
          timeout: 30m
        env:
          IMAGE_TAG: ${{ github.sha }}

      - name: Validate Deployment
        run: |
          fleetctl get deployment ${{ steps.deploy.outputs.deployment_id }}
          fleetctl wait --for=condition=complete deployment/${{ steps.deploy.outputs.deployment_id }}
```

### Security Considerations

#### Authentication & Authorization
```go
type DeploymentPolicy struct {
    Namespace string
    Verbs     []string // create, get, list, update, delete
    Selector  labels.Selector
}

func (s *FleetService) authorizeDeployment(ctx context.Context, verb string, deployment *Deployment) error {
    claims := auth.ClaimsFromContext(ctx)
    for _, policy := range claims.Policies {
        if policy.Allows(verb, deployment) {
            return nil
        }
    }
    return ErrUnauthorized
}
```

#### Deployment Signing
```yaml
apiVersion: fleet.v1
kind: Deployment
metadata:
  name: production-firmware
  signature:
    algorithm: RS256
    value: base64-encoded-signature
    keyID: deployment-signing-key
```

### Database Schema

```sql
-- Deployment intent table
CREATE TABLE deployments (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    namespace VARCHAR(255) NOT NULL,
    manifest JSONB NOT NULL,
    status VARCHAR(50) NOT NULL,
    strategy JSONB,
    selector JSONB,
    created_by VARCHAR(255),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE(namespace, name)
);

-- Deployment history
CREATE TABLE deployment_revisions (
    id UUID PRIMARY KEY,
    deployment_id UUID REFERENCES deployments(id),
    revision INT NOT NULL,
    manifest JSONB NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE(deployment_id, revision)
);

-- Device deployment status
CREATE TABLE device_deployments (
    device_id VARCHAR(255),
    deployment_id UUID REFERENCES deployments(id),
    status VARCHAR(50) NOT NULL,
    progress INT,
    message TEXT,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    PRIMARY KEY(device_id, deployment_id)
);

CREATE INDEX idx_deployments_namespace ON deployments(namespace);
CREATE INDEX idx_deployments_status ON deployments(status);
CREATE INDEX idx_device_deployments_status ON device_deployments(status);
```

## Testing Strategy

### Unit Testing (All Platforms)
```c
// test/test_protocol.c
void test_heartbeat_encoding() {
    fleetd_packet_t packet;
    create_heartbeat(&packet, "test-device-001");

    assert(packet.type == MSG_HEARTBEAT);
    assert(packet.version == PROTOCOL_VERSION);
    assert(memcmp(packet.device_id, "test-device-001", 15) == 0);
}
```

### Integration Testing
```bash
# Simulator for MCU agents
./fleetd-simulator --platform=esp32 --devices=100

# Hardware-in-the-loop testing
./fleetd-test --device=/dev/ttyUSB0 --platform=arduino
```

### Load Testing
```go
// Simulate thousands of agents
func TestLoadHandling(t *testing.T) {
    agents := make([]*SimulatedAgent, 10000)
    for i := range agents {
        agents[i] = NewSimulatedAgent(fmt.Sprintf("device-%d", i))
        go agents[i].Start()
    }

    // Monitor device API performance
    metrics := collectMetrics()
    assert.Less(t, metrics.P99Latency, 100*time.Millisecond)
}
```

## Deployment

### Firmware Integration
```c
// Integrate into existing firmware
void app_main() {
    // Initialize hardware
    init_hardware();

    // Initialize fleetd agent
    fleetd_config_t config = {
        .device_id = DEVICE_ID,
        .endpoint = CONFIG_ENDPOINT,
        .auth_token = AUTH_TOKEN,
    };
    fleetd_init(&config);

    // Start agent task
    xTaskCreate(fleetd_task, "fleetd", 4096, NULL, 5, NULL);

    // Continue with application
    app_run();
}
```

### Linux Service
```ini
# /etc/systemd/system/fleetd.service
[Unit]
Description=fleetd Device Agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=fleetd
ExecStart=/usr/bin/fleetd agent --config=/etc/fleetd/config.yaml
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

## Security Considerations

### MCU Security
- No dynamic memory allocation (prevent overflows)
- Fixed-size buffers with bounds checking
- Watchdog timer for hang detection
- Secure boot where available

### Linux Security
- Run as non-root user
- Capability-based permissions
- Seccomp filtering
- AppArmor/SELinux profiles

## Performance Considerations

### Update Mechanism

#### MCU Update Flow
```
1. Check for updates (poll)
2. Receive update metadata
3. Verify space available
4. Download in chunks
5. Verify checksum
6. Write to update partition
7. Set boot flag
8. Reboot
```

#### Linux Update Flow
```
1. Check for updates
2. Download update package
3. Verify signature
4. Create backup
5. Apply update
6. Verify success
7. Report status
8. Cleanup
```

## Conclusion

The fleetd technical design ensures adaptability from 2KB Arduino to full Linux systems through:

1. **Modular design**: Core + optional features
2. **Platform-specific optimization**: Custom implementation per platform
3. **Resource awareness**: Respect constraints
4. **Progressive enhancement**: More features on capable hardware
5. **Efficient protocols**: Binary for MCUs, JSON for Linux
6. **GitOps integration**: Declarative deployment management
7. **Security-first**: Comprehensive protection at all layers

This approach ensures fleetd can manage everything from tiny sensors to industrial gateways while providing enterprise-grade deployment capabilities.
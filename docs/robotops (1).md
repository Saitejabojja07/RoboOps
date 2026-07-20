# RobotOps

> A comprehensive operational platform for managing, monitoring, and orchestrating robotic fleets at scale.

---

## Table of Contents

| Section | Title | Description |
|---------|-------|-------------|
| 00 | [Vision](#00-vision) | The story, purpose, and guiding principles |
| 01 | [System Architecture](#01-system-architecture) | High-level design, components, and data flow |
| 02 | [Core Concepts](#02-core-concepts) | Foundational abstractions and terminology |
| 03 | [Data Model](#03-data-model) | Entities, relationships, and schema design |
| 04 | [Telemetry Platform](#04-telemetry-platform) | Collection, streaming, and processing pipeline |
| 05 | [Storage](#05-storage) | Persistence strategies and data stores |
| 06 | [Backend](#06-backend) | Server-side services and APIs |
| 07 | [Frontend](#07-frontend) | User interfaces and dashboards |
| 08 | [Plugin Framework](#08-plugin-framework) | Extensibility and custom integrations |
| 09 | [Robotics Modules](#09-robotics-modules) | Robot-specific capabilities and integrations |
| 10 | [AI Architecture](#10-ai-architecture) | Machine learning and intelligent systems |
| 11 | [Deployment](#11-deployment) | Release, packaging, and infrastructure |
| 12 | [Security](#12-security) | Authentication, authorization, and hardening |
| 13 | [APIs](#13-apis) | External interfaces and protocols |
| 14 | [Developer Guide](#14-developer-guide) | Contribution, setup, and best practices |
| 15 | [Testing](#15-testing) | Quality assurance and validation |
| 16 | [Roadmap](#16-roadmap) | Planned milestones and priorities |
| 17 | [Appendix](#17-appendix) | Glossary, references, and resources |

---

## 00. Vision

> *"RobotOps exists because robotics operations is broken today."*

### Purpose

This is the story. It answers:

> **Why should RobotOps exist?**

Without this, people won't understand the platform.

### Problems Today

| Problem | Description |
|---------|-------------|
| **Fragmented Tooling** | Every robot vendor ships their own dashboard. No unified view across fleets. |
| **Data Silos** | Telemetry lives in rosbags, metrics in Prometheus, logs in Elasticsearch, maps on disk. Nothing connects. |
| **No Observability** | When a robot fails, operators SSH into it and grep logs. There is no "robot health" equivalent to Datadog or New Relic. |
| **Vendor Lock-in** | Switching from one AMR vendor to another means rebuilding your entire operations stack. |
| **Manual Operations** | Fleet management is still largely manual — Excel sheets, Slack alerts, and on-call engineers. |
| **No Replay** | When something goes wrong, there is no way to replay the exact state of the robot at that moment. |
| **Missing AI** | There is no LLM or agent that can answer "Why did Robot-42 fail at 3:47 AM?" |

### Industry Gap

Current tooling falls into two categories:

1. **Robot-specific dashboards** — Vendor-locked, narrow scope, no interoperability.
2. **Generic observability** — Datadog, Grafana — great for servers, terrible for robots. They don't understand ROS topics, waypoints, or battery degradation curves.

RobotOps fills the gap: **observability purpose-built for robotics**.

### Design Philosophy

1. **Platform-first, not feature-first.**
   - Most robotics projects build a SLAM visualizer, then a fleet dashboard, then a rosbag parser.
   - RobotOps builds the platform first. Everything else is a plugin.

2. **Observability by default.**
   - If you can't see it, you can't manage it.
   - Every robot emits telemetry. Every mission is recorded. Every failure is replayable.

3. **Extensibility over completeness.**
   - We will never support every robot out of the box.
   - But we will make it trivial to add support via plugins.

4. **Real-time by default.**
   - Sub-second latency for critical operations.
   - The platform is designed for live fleet management, not batch reporting.

5. **Open and interoperable.**
   - Standards-based (ROS2, OpenTelemetry, Prometheus, OpenAPI).
   - Vendor-agnostic.
   - Community-driven.

### Goals

- [ ] Unified telemetry collection from any ROS2 robot
- [ ] Real-time fleet health monitoring and alerting
- [ ] Mission planning, execution, and replay
- [ ] Plugin marketplace for SLAM, navigation, perception, manipulation
- [ ] AI-powered diagnostics and root-cause analysis
- [ ] Multi-tenant SaaS and self-hosted deployment

### Non-Goals

- [ ] Replacing ROS2 — we integrate with it, we don't replace it
- [ ] Building SLAM algorithms — we visualize and debug them
- [ ] Robot hardware — we operate software, not manufacture robots
- [ ] Real-time control loops — we observe and command, robots execute

### Target Users

| User | Need |
|------|------|
| **Fleet Operator** | Monitor 100+ robots, respond to alerts, manage missions |
| **Robotics Engineer** | Debug navigation failures, replay rosbags, analyze telemetry |
| **DevOps / SRE** | Deploy, scale, and secure the RobotOps platform |
| **Plugin Developer** | Build and publish extensions (SLAM debugger, YOLO visualizer, etc.) |
| **Executive** | Fleet utilization reports, uptime SLAs, cost analytics |

### Open-Source Vision

RobotOps core is Apache 2.0. The plugin ecosystem is open. The community decides what gets built.

If executed well, RobotOps could become for robotics what the CNCF ecosystem is for cloud infrastructure: a common operational foundation where specialized tools all plug into the same telemetry, storage, and visualization layers.

---

## 01. System Architecture

### High-Level Architecture

```
Client Layer
  Web Dashboard (React) | Mobile App (Flutter) | CLI (Go) | External APIs
         |
         v
  API Gateway (Kong / Envoy) — Auth, Rate Limit, Routing, TLS
         |
    +----+----+----+
    |         |         |
    v         v         v
 Control   Telemetry   Plugin
 Plane     Plane       Engine
 (Go/gRPC) (Kafka/     (WASM/
           Flink)      gRPC)
    |         |         |
    +----+----+----+
         |
    AI / ML Layer (PyTorch / ONNX / Triton / vLLM)
         |
    +----+----+----+
    |         |         |
    v         v         v
 PostgreSQL  Redis    InfluxDB   S3/MinIO
 (Primary)   (Cache)  (Metrics)  (Objects)
    |
    v
 Robot Fleet Edge — ROS2 Agents (Bridge, Health, Command)
```

### Component Diagram

```
RobotOps Platform

Control Plane
  Fleet Manager      — CRUD fleets, robot state, health
  Mission Orchestrator — Schedule, allocate, monitor missions
  Auth Service       — OAuth2/OIDC, RBAC, API keys
  Plugin Service     — Registry, lifecycle, marketplace
  Replay Service     — Rosbag playback, state reconstruction
  Analytics Service  — KPIs, reports, dashboards
  Alert Manager      — Rule engine, multi-channel, escalation
  Config Service     — Dynamic config, feature flags

Telemetry Plane
  Ingestion Service  — MQTT broker, gRPC server, ROS2 bridge
  Stream Processor   — Filter, enrich, aggregate (Flink)
  Alert Engine       — Threshold, anomaly, correlation
  Replay Engine      — Rosbag indexing, playback

AI / ML Layer
  Anomaly Detector   — Unsupervised, real-time outlier detection
  Predictive Maint.  — Battery RUL, failure prediction
  LLM Agent          — Root cause, telemetry Q&A, natural language
  Path Optimizer     — Route optimization, conflict resolution
```

### Data Flow

```
Robot Sensors -> ROS2 Topics -> RobotOps Agent -> MQTT / gRPC
                                                    |
                              +---------------------+---------+
                              |                     |         |
                              v                     v         v
                           Kafka               InfluxDB    S3
                           (Raw)               (Metrics)   (Logs)
                              |
              +---------------+---------------+
              |               |               |
              v               v               v
           Flink          Flink          Flink
           (Filter)       (Enrich)       (Alert)
              |               |               |
              +---------------+---------------+
                              |
                              v
                    Downstream Consumers
                    (Dashboards, ML, APIs, Replay)
```

### Control Flow

```
Operator -> Web Dashboard -> API Gateway -> Mission Orchestrator
                                              |
                                              v
                                        Task Queue (Redis)
                                              |
                    +-------------------------+-------------------------+
                    |                         |                         |
                    v                         v                         v
                 Robot A                   Robot B                   Robot C
                 (Cmd)                     (Cmd)                     (Cmd)
                    |                         |                         |
                    v                         v                         v
                 Execute                   Execute                   Execute
                 Report                     Report                     Report
                    |                         |                         |
                    +-------------------------+-------------------------+
                                              |
                                              v
                                        State Store (PostgreSQL)
```

### Microservices

| Service | Responsibility | Language | Protocol |
|---------|---------------|----------|----------|
| Fleet Manager | Fleet/robot CRUD, health aggregation | Go | gRPC |
| Mission Orchestrator | Task scheduling, allocation, monitoring | Go | gRPC |
| Auth Service | OAuth2/OIDC, RBAC, API keys | Go | gRPC |
| Plugin Service | Registry, lifecycle, marketplace | Go | gRPC |
| Telemetry Ingestion | MQTT/gRPC ingestion, ROS2 bridge | Go | MQTT/gRPC |
| Stream Processor | Filtering, enrichment, aggregation | Java (Flink) | Internal |
| Alert Engine | Rule evaluation, multi-channel alerts | Go | gRPC |
| Replay Service | Rosbag playback, state reconstruction | Go/Python | gRPC |
| Analytics Service | KPIs, reports, dashboards | Go | gRPC |
| AI Inference | Model serving, real-time predictions | Python | gRPC |
| LLM Agent | Natural language queries, root cause | Python | gRPC |

### Communication

| Pattern | Technology | Use Case |
|---------|-----------|----------|
| Synchronous | gRPC + Connect | Service-to-service, client-to-API |
| Asynchronous | Kafka | Telemetry streams, event sourcing |
| Pub/Sub | Redis | Real-time updates, command broadcast |
| Request/Reply | NATS | Lightweight service messaging |
| Real-time | WebSocket | Dashboard live updates |

### Event Bus

All significant events are published to Kafka topics:

```
robotops.events.robot.{robot_id}.telemetry
robotops.events.robot.{robot_id}.health
robotops.events.robot.{robot_id}.command
robotops.events.mission.{mission_id}.status
robotops.events.fleet.{fleet_id}.alert
robotops.events.system.{service}.log
```

Consumers:
- **Stream Processor** -> Filtering, enrichment, aggregation
- **Alert Engine** -> Rule evaluation
- **Analytics** -> Time-series storage
- **Audit Log** -> Compliance logging
- **Replay Engine** -> Rosbag recording

### Deployment Architecture

```
Cloud Region
  Kubernetes Cluster (EKS/GKE/AKS)
    API Pods (HPA) | Worker Pods (HPA) | AI Pods (GPU HPA) | Plugin Pods (WASM)
    Telemetry Ingestion | Stream Processor | WebSocket Handler | Ingress Controller

  PostgreSQL (RDS) | Redis (ElastiCache) | Kafka (MSK) | InfluxDB (Managed)
  S3 (Object) | Elasticsearch (Search) | ClickHouse (Analytics)

Edge Sites (K3s)
  Edge Site 1          Edge Site 2          Edge Site N
  Gateway (MQTT)       Gateway (MQTT)       Gateway (MQTT)
  Agent (Bridge)       Agent (Bridge)       Agent (Bridge)
       |                    |                    |
       v                    v                    v
  Robot Fleet          Robot Fleet          Robot Fleet
```

---

## 02. Core Concepts

Every platform needs vocabulary. Like Kubernetes has Pod, Deployment, Namespace, RobotOps has its own language.

### Core Entities

| Concept | Definition | Example |
|---------|-----------|---------|
| **Fleet** | A logical grouping of robots under common management | warehouse-north, delivery-zone-3 |
| **Robot** | A physical or simulated autonomous agent with a unique ID | turtlebot-001, drone-alpha-7 |
| **Mission** | A high-level task assigned to one or more robots | Patrol perimeter, Deliver package #1234 |
| **Run** | A single execution instance of a mission | mission-42-run-3 |
| **Session** | A continuous operational period for a robot | session-2026-07-15-08-00 |
| **Task** | An atomic unit of work within a mission | Navigate to waypoint A, Pick object |
| **Waypoint** | A geographic or spatial target for navigation | lat: 37.7749, lng: -122.4194 |
| **Telemetry** | Real-time data stream from robot sensors and state | /cmd_vel, /battery/state, /camera/image |
| **Replay** | Reconstruction of robot state from recorded data | Replay rosbag at 2x speed |
| **Artifact** | A file or object produced during a mission | Map file, camera recording, log bundle |
| **Node** | A ROS2 computational unit running on a robot | navigation_node, perception_node |
| **Topic** | A named bus over which ROS2 nodes exchange messages | /odom, /scan, /map |
| **Event** | A discrete, timestamped occurrence in the system | robot_online, mission_completed, battery_low |
| **Health** | The operational status of a robot or service | healthy, degraded, critical, unknown |
| **Plugin** | An extension module adding custom functionality | SLAM debugger, YOLO visualizer |

### State Machines

#### Robot State
```
         UNKNOWN
            |
            v
         OFFLINE <---------------------------+
            |                               |
            | connect()                     | disconnect()
            v                               |
         ONLINE --------error()-------> ERROR
            |                               |
            | maintenance()                 | recover()
            v                               |
      MAINTENANCE --------------------------+
            |           complete()
            | decommission()
            v
      DECOMMISSIONED
```

#### Mission State
```
         PENDING
            |
            | start()
            v
         ACTIVE <----------------------------+
            |                                |
    +-------+-------+                        |
    |       |       |                        |
    v       v       v                        |
  PAUSE   FAIL   CANCEL                     |
    |       |       |                        |
    |resume()|       |                        |
    +---+---+       |                        |
        |           |                        |
        v           v                        |
    +-----------------------+                |
    |      COMPLETED        |<---------------+
    +-----------------------+
```

### Relationships

```
Fleet --1:N--> Robot --1:N--> Mission --1:N--> Run
  |              |              |
  |              |              +--> Task
  |              |              |
  |              |              +--> Waypoint
  |              |
  |              +--> Telemetry Stream
  |              +--> Command Queue
  |              +--> Health Status
  |              +--> Session
  |
  +--> Policy
  +--> Alert Rule
  +--> Plugin
```

---

## 03. Data Model

One of the most important books. Everything becomes data. Instead of random JSONs, define entities.

### Entity-Relationship Diagram

```
Fleet ----1:N----> Robot ----1:N----> Mission ----1:N----> Run
  |                   |                   |
  |                   |                   +--> Task
  |                   |                   |
  |                   |                   +--> Waypoint
  |                   |
  |                   +--> Telemetry
  |                   +--> Command
  |                   +--> Health
  |                   +--> Session
  |
  +--> Alert Rule
  +--> Plugin
```

### Schema Definitions

#### Fleet
```sql
CREATE TABLE fleets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL UNIQUE,
    description TEXT,
    config JSONB DEFAULT '{}',
    organization_id UUID NOT NULL REFERENCES organizations(id),
    status VARCHAR(50) DEFAULT 'active',
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_fleets_org ON fleets(organization_id);
CREATE INDEX idx_fleets_status ON fleets(status);
```

#### Robot
```sql
CREATE TABLE robots (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fleet_id UUID NOT NULL REFERENCES fleets(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    model VARCHAR(255) NOT NULL,
    firmware_version VARCHAR(100),
    hardware_version VARCHAR(100),
    status VARCHAR(50) DEFAULT 'offline',
    battery_level DECIMAL(5,2),
    location GEOGRAPHY(POINT, 4326),
    capabilities TEXT[],
    metadata JSONB DEFAULT '{}',
    last_seen_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE(fleet_id, name)
);

CREATE INDEX idx_robots_fleet ON robots(fleet_id);
CREATE INDEX idx_robots_status ON robots(status);
CREATE INDEX idx_robots_location ON robots USING GIST(location);
CREATE INDEX idx_robots_capabilities ON robots USING GIN(capabilities);
```

#### Mission
```sql
CREATE TABLE missions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fleet_id UUID NOT NULL REFERENCES fleets(id),
    name VARCHAR(255) NOT NULL,
    type VARCHAR(100) NOT NULL,
    status VARCHAR(50) DEFAULT 'pending',
    priority INTEGER DEFAULT 5 CHECK (priority BETWEEN 1 AND 10),
    assigned_robots UUID[] DEFAULT '{}',
    waypoints JSONB DEFAULT '[]',
    schedule VARCHAR(255), -- cron expression
    config JSONB DEFAULT '{}',
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    started_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_missions_fleet ON missions(fleet_id);
CREATE INDEX idx_missions_status ON missions(status);
CREATE INDEX idx_missions_schedule ON missions(schedule) WHERE schedule IS NOT NULL;
```

#### Run
```sql
CREATE TABLE runs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    mission_id UUID NOT NULL REFERENCES missions(id) ON DELETE CASCADE,
    status VARCHAR(50) DEFAULT 'pending',
    rosbag_path VARCHAR(500),
    metrics JSONB DEFAULT '{}',
    logs JSONB DEFAULT '{}',
    camera_recordings TEXT[],
    trajectory JSONB DEFAULT '[]',
    configuration JSONB DEFAULT '{}',
    git_commit VARCHAR(40),
    started_at TIMESTAMPTZ DEFAULT NOW(),
    completed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_runs_mission ON runs(mission_id);
CREATE INDEX idx_runs_status ON runs(status);
```

#### Telemetry
```sql
CREATE TABLE telemetry (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    robot_id UUID NOT NULL REFERENCES robots(id) ON DELETE CASCADE,
    session_id UUID,
    timestamp TIMESTAMPTZ NOT NULL,
    topic VARCHAR(500) NOT NULL,
    payload JSONB NOT NULL,
    qos SMALLINT DEFAULT 0 CHECK (qos IN (0, 1, 2)),
    source VARCHAR(100) DEFAULT 'sensor',
    size_bytes INTEGER,
    created_at TIMESTAMPTZ DEFAULT NOW()
) PARTITION BY RANGE (timestamp);

-- Monthly partitions
CREATE TABLE telemetry_2026_07 PARTITION OF telemetry
    FOR VALUES FROM ('2026-07-01') TO ('2026-08-01');

CREATE INDEX idx_telemetry_robot ON telemetry(robot_id, timestamp DESC);
CREATE INDEX idx_telemetry_topic ON telemetry(topic, timestamp DESC);
CREATE INDEX idx_telemetry_source ON telemetry(source, timestamp DESC);
```

#### Health
```sql
CREATE TABLE health_checks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    robot_id UUID NOT NULL REFERENCES robots(id) ON DELETE CASCADE,
    status VARCHAR(50) NOT NULL,
    metrics JSONB DEFAULT '{}',
    checks JSONB DEFAULT '[]',
    latency_ms INTEGER,
    timestamp TIMESTAMPTZ NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_health_robot ON health_checks(robot_id, timestamp DESC);
CREATE INDEX idx_health_status ON health_checks(status, timestamp DESC);
```

#### Command
```sql
CREATE TABLE commands (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    robot_id UUID NOT NULL REFERENCES robots(id) ON DELETE CASCADE,
    type VARCHAR(100) NOT NULL,
    payload JSONB NOT NULL,
    status VARCHAR(50) DEFAULT 'pending',
    priority INTEGER DEFAULT 5,
    issued_by UUID REFERENCES users(id),
    issued_at TIMESTAMPTZ DEFAULT NOW(),
    executed_at TIMESTAMPTZ,
    completed_at TIMESTAMPTZ,
    result JSONB,
    error TEXT
);

CREATE INDEX idx_commands_robot ON commands(robot_id, issued_at DESC);
CREATE INDEX idx_commands_status ON commands(status);
```

#### Plugin
```sql
CREATE TABLE plugins (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL UNIQUE,
    version VARCHAR(50) NOT NULL,
    type VARCHAR(100) NOT NULL,
    runtime VARCHAR(50) NOT NULL, -- wasm, native, python
    manifest JSONB NOT NULL,
    source_url VARCHAR(500),
    author VARCHAR(255),
    status VARCHAR(50) DEFAULT 'inactive',
    config_schema JSONB,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_plugins_type ON plugins(type);
CREATE INDEX idx_plugins_status ON plugins(status);
```

#### Alert Rule
```sql
CREATE TABLE alert_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fleet_id UUID NOT NULL REFERENCES fleets(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    condition JSONB NOT NULL, -- structured rule definition
    severity VARCHAR(50) NOT NULL,
    channels JSONB DEFAULT '[]',
    cooldown_seconds INTEGER DEFAULT 300,
    enabled BOOLEAN DEFAULT TRUE,
    created_by UUID NOT NULL REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_alert_rules_fleet ON alert_rules(fleet_id);
CREATE INDEX idx_alert_rules_enabled ON alert_rules(enabled);
```

#### User & RBAC
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    name VARCHAR(255),
    role VARCHAR(50) DEFAULT 'operator',
    organization_id UUID NOT NULL REFERENCES organizations(id),
    last_login_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE roles (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL UNIQUE,
    permissions JSONB NOT NULL,
    created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE user_fleet_permissions (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    fleet_id UUID REFERENCES fleets(id) ON DELETE CASCADE,
    role_id UUID REFERENCES roles(id),
    granted_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (user_id, fleet_id)
);
```

### Indexes Strategy

| Table | Index | Purpose |
|-------|-------|---------|
| robots | (fleet_id, status) | Fleet health dashboard |
| robots | USING GIST(location) | Geo-spatial fleet view |
| telemetry | (robot_id, timestamp DESC) | Time-series queries |
| telemetry | (topic, timestamp DESC) | Topic analytics |
| missions | (fleet_id, status, created_at) | Mission history |
| runs | (mission_id, started_at DESC) | Run timeline |
| health_checks | (robot_id, timestamp DESC) | Health trends |
| commands | (robot_id, issued_at DESC) | Command history |

### Schema Migrations
- Managed via Atlas or golang-migrate
- Backward-compatible rolling deployments
- Versioned alongside application releases
- Every migration is reversible


---

## 04. Telemetry Platform

The heart of RobotOps. Equivalent to OpenTelemetry, but purpose-built for robotics.

### Architecture

```
Telemetry Platform

Collection Layer
  ROS2 Bridge    — Subscribe to topics, map types
  MQTT Agent     — Publish telemetry, QoS 0/1/2
  gRPC Agent     — Bidirectional streaming, compression
  File Import    — Rosbag, CSV, JSON batch import

Streaming Layer
  Kafka          — Partitioned by robot_id, 7-30 day retention
  Buffer         — In-memory ring buffer, overflow to disk
  Compression    — Zstd / LZ4 per topic, configurable levels
  Sampling       — Head-based, tail-based, rate-based, adaptive

Processing Layer
  Filter         — Drop noise, rate limit, blacklist topics
  Enrich         — Add fleet, add robot, geo lookup
  Aggregate      — Windowed avg/max/min, custom functions
  Transform      — Unit conversion, schema normalization, type cast

Storage Layer
  Hot (0-7 days)     — In-memory + SSD, sub-ms queries
  Warm (7-30 days)   — SSD-backed TSDB, millisecond queries
  Cold (30-365 days) — Object storage, batch analytics
  Archive (1+ years) — Glacier/cold tier, compliance & research
```

### Collectors

| Collector | Protocol | Use Case | Throughput |
|-----------|----------|----------|------------|
| ROS2 Bridge | DDS / ROS2 | Native robot integration | Fleet-local |
| MQTT Agent | MQTT 5.0 | Lightweight telemetry | 1M+ msg/s |
| gRPC Agent | HTTP/2 | High-fidelity streaming | 100K+ streams |
| File Import | File upload | Historical rosbags, CSVs | Batch |

### Agents

The RobotOps Agent runs on every robot (or edge gateway):

```yaml
# /etc/robotops/agent.yaml
agent:
  id: "robot-001"
  fleet: "warehouse-north"

  collectors:
    ros2:
      enabled: true
      topics:
        - "/cmd_vel"
        - "/odom"
        - "/battery/state"
        - "/camera/image_raw:throttle:5hz"
        - "/scan:downsample:0.1"

    mqtt:
      enabled: true
      broker: "mqtt.robotops.io:8883"
      qos: 1

    health:
      interval: 30s
      checks:
        - disk_usage
        - memory_usage
        - cpu_usage
        - network_latency
        - ros2_node_health

  buffering:
    max_memory_mb: 512
    max_disk_gb: 10
    flush_interval: 5s
    compression: zstd

  sampling:
    default_rate: 1.0
    overrides:
      "/camera/image_raw": 0.2
      "/scan": 0.1
      "/diagnostics": 0.05
```

### Streaming

```
Robot
  |
  | Publish telemetry
  v
Edge Gateway (MQTT)
  |
  | Forward (compressed, batched)
  v
Kafka (Partitioned by robot)
  |
  +---> Flink (Stream Processing) ---> Consumers (Storage, ML, Alerts)
```

### Buffering

- **In-memory ring buffer**: 512MB per agent, overflow to disk
- **Disk buffer**: 10GB max, FIFO eviction
- **Backpressure**: When upstream is slow, agent samples more aggressively
- **Offline mode**: Queue telemetry locally, sync when connection restored

### Compression

| Algorithm | Ratio | Speed | Use Case |
|-----------|-------|-------|----------|
| Zstd | 5:1 | Fast | Default telemetry |
| LZ4 | 3:1 | Very Fast | Real-time critical |
| Gzip | 7:1 | Slow | Archive, batch export |

### Filtering

```yaml
filters:
  # Drop noisy topics entirely
  blacklist:
    - "/rosout"
    - "/parameter_events"

  # Rate limit high-frequency topics
  rate_limit:
    "/camera/image_raw": "5hz"
    "/scan": "2hz"
    "/imu/data": "10hz"

  # Drop fields to reduce payload
  field_drop:
    "/camera/image_raw":
      - "header.frame_id"

  # Only forward if value changes
  deduplicate:
    "/battery/state": ["percentage"]
```

### Transformation

```yaml
transforms:
  # Normalize units
  unit_conversion:
    "/odom/twist/linear/x": "m/s"
    "/battery/voltage": "V"
    "/temperature": "celsius"

  # Add computed fields
  enrich:
    battery_health:
      source: "/battery/state"
      expression: "voltage > 11.5 ? 'good' : 'degraded'"

  # Schema normalization
  schema:
    version: "v2"
    add_timestamp: true
    add_robot_id: true
    add_fleet_id: true
```

### Sampling

| Strategy | Description | Use Case |
|----------|-------------|----------|
| Head-based | Sample at ingestion, propagate decision | Distributed tracing |
| Tail-based | Collect all, sample at storage | Post-hoc analysis |
| Rate-based | Fixed percentage per topic | Cost control |
| Adaptive | Increase sampling when anomalies detected | Alert-driven |

### Event Bus

All telemetry events flow through Kafka:

```
Topics:
  robotops.telemetry.raw.{robot_id}
  robotops.telemetry.processed.{fleet_id}
  robotops.telemetry.aggregated.{fleet_id}
  robotops.health.{robot_id}
  robotops.commands.{robot_id}
  robotops.alerts.{fleet_id}
  robotops.events.system
```

---

## 05. Storage

Where everything lives. Metrics, logs, rosbags, maps, camera feeds, LiDAR, events, metadata.

### Technology Stack

| Purpose | Technology | Rationale |
|---------|------------|-----------|
| Primary Data | PostgreSQL 16 | ACID compliance, rich types, JSONB, PostGIS |
| Cache & Sessions | Redis 7 | Sub-millisecond latency, pub/sub, streams |
| Time-Series Metrics | InfluxDB 3 / TimescaleDB | High cardinality, compression, retention policies |
| Object Storage | S3 / MinIO | Unstructured data, backups, rosbags, camera feeds |
| Search | Elasticsearch / Meilisearch | Full-text, geospatial queries on logs and events |
| Analytics | ClickHouse | OLAP, fast aggregations over billions of rows |
| Graph (optional) | Neo4j | Relationship-heavy queries (robot dependencies) |

### Data Categories

```
Storage Layout

PostgreSQL (Primary)
  Fleets | Robots | Missions | Users
  Runs   | Tasks  | Commands | Plugins
  Alert Rules | Sessions | Health | Config

Time-Series (InfluxDB)
  Metrics (counters, gauges)
  Sensor Data (LiDAR, IMU, GPS)
  Battery (voltage, current)
  Performance (CPU, mem, network)

Object Storage (S3)
  s3://robotops/rosbags/     — Raw rosbags
  s3://robotops/camera/      — Camera recordings
  s3://robotops/maps/        — SLAM maps
  s3://robotops/logs/        — Archived logs

Search (Elasticsearch)
  Log Search | Event Discovery | Error Analysis | Audit Trail
```

### Metrics Storage

```sql
-- InfluxDB schema (line protocol example)
robotops_battery, robot_id=robot-001, fleet_id=warehouse-north voltage=12.4,current=2.1,percentage=87.5 1721001600000000000
robotops_odom, robot_id=robot-001, fleet_id=warehouse-north linear_x=0.5,angular_z=0.1 1721001600000000000
robotops_cpu, robot_id=robot-001, fleet_id=warehouse-north usage=45.2,memory=2.1 1721001600000000000
```

### Logs Storage

| Retention | Storage | Query Latency |
|-----------|---------|---------------|
| 0-7 days | Hot (Elasticsearch) | <100ms |
| 7-30 days | Warm (Elasticsearch) | <500ms |
| 30-365 days | Cold (S3 + Athena) | <5s |
| 1+ years | Archive (Glacier) | Hours |

### Rosbags

```
S3 Structure:
  s3://robotops-assets/
    rosbags/
      {fleet_id}/
        {robot_id}/
          {date}/
            {run_id}.bag
            {run_id}.bag.metadata.json
    camera/
      {fleet_id}/{robot_id}/{date}/{run_id}/
        camera_0/
          frame_000001.jpg
        camera_1/
    maps/
      {fleet_id}/{map_id}/
        map.pgm
        map.yaml
        map_metadata.json
    artifacts/
      {fleet_id}/{mission_id}/
```

### Caching Strategy

| Layer | Technology | TTL | Use Case |
|-------|-----------|-----|----------|
| L1 | In-memory (Go map) | 1s | Hot robot state |
| L2 | Redis | 30s | Fleet summaries, health |
| L3 | CDN | 1h | Static assets, maps |
| L4 | Browser | Session | Dashboard state |

### Sharding Strategy

- **Fleet-based sharding** — Natural isolation boundary, multi-tenant
- **Time-based partitioning** — Efficient TTL and archiving (monthly partitions)
- **Geo-replication** — Low-latency access across regions

### Backup & DR

- **Continuous WAL archiving** to S3
- **Point-in-time recovery (PITR)** to any second
- **Cross-region replication** with RPO < 1 minute
- **Quarterly disaster recovery drills**
- **Rosbag immutability** — Write-once, read-many, checksum verified

---

## 06. Backend

Every service. The engine room of RobotOps.

### Service Catalog

| Service | Responsibility | Language | Scale |
|---------|---------------|----------|-------|
| Fleet Manager | CRUD fleets, robots, health aggregation | Go | 10K req/s |
| Mission Orchestrator | Schedule, allocate, monitor missions | Go | 1K missions/s |
| Auth Service | OAuth2/OIDC, RBAC, API keys, SSO | Go | 5K auth/s |
| Plugin Service | Registry, lifecycle, marketplace, WASM runtime | Go/Rust | 100 plugins |
| Telemetry Ingestion | MQTT broker, gRPC server, ROS2 bridge | Go | 1M msg/s |
| Stream Processor | Filtering, enrichment, aggregation | Java (Flink) | 10M events/s |
| Alert Engine | Rule evaluation, multi-channel alerts | Go | 100K alerts/hr |
| Replay Service | Rosbag playback, state reconstruction | Go/Python | 100 replays/s |
| Analytics Service | KPIs, reports, dashboards, exports | Go | 1K reports/hr |
| AI Inference | Model serving, real-time predictions | Python | 10K inferences/s |
| LLM Agent | Natural language queries, root cause analysis | Python | 100 queries/min |
| Config Service | Dynamic configuration, feature flags | Go | 50K reads/s |
| Audit Service | Immutable audit logging | Go | 10K events/s |

### Tech Stack

- **Language**: Go 1.22+ (services), Python 3.11+ (AI/ML)
- **Framework**: gRPC + Connect (REST fallback)
- **DI**: Wire
- **ORM**: Bun / sqlc
- **Validation**: go-playground/validator
- **Observability**: OpenTelemetry + Prometheus + Jaeger + Grafana

### Service Layout

```
backend/
cmd/
  api/              — Main API server (public-facing)
  fleet/            — Fleet Manager service
  mission/          — Mission Orchestrator service
  auth/             — Auth Service
  telemetry/        — Telemetry Ingestion service
  stream-processor/ — Flink jobs
  alert/            — Alert Engine
  replay/           — Replay Service
  analytics/        — Analytics Service
  ai-inference/     — AI model serving
  llm-agent/        — LLM-powered agent
  plugin/           — Plugin Service
  cli/              — Admin CLI (robotopsctl)

internal/
  domain/           — Business logic (fleet, robot, mission, telemetry, alert, plugin)
  application/      — Use cases and orchestration
  infrastructure/   — DB, cache, message queue adapters
  interfaces/         — HTTP/gRPC handlers, DTOs

pkg/
  proto/            — Generated protobuf code
  errors/           — Domain error types
  middleware/       — Auth, logging, metrics, tracing
  utils/            — Shared utilities

plugins/
  sdk-go/           — Go plugin SDK
  sdk-rust/         — Rust plugin SDK
  sdk-python/       — Python plugin SDK

migrations/         — Database migrations (Atlas)
deployments/        — K8s manifests, Helm charts
Makefile
```

### API Design

- **gRPC** for internal services (performance, type safety, streaming)
- **REST** for external consumers (OpenAPI 3.1 spec, generated from protobuf)
- **WebSocket** for real-time dashboard updates
- **GraphQL** for complex, client-driven queries (future)

### Protocol Buffers

```protobuf
syntax = "proto3";
package robotops.v1;

service FleetService {
  rpc GetFleet(GetFleetRequest) returns (Fleet);
  rpc ListFleets(ListFleetsRequest) returns (ListFleetsResponse);
  rpc CreateFleet(CreateFleetRequest) returns (Fleet);
  rpc UpdateFleet(UpdateFleetRequest) returns (Fleet);
  rpc DeleteFleet(DeleteFleetRequest) returns (DeleteFleetResponse);
  rpc StreamFleetHealth(StreamFleetHealthRequest) returns (stream HealthEvent);
}

service RobotService {
  rpc GetRobot(GetRobotRequest) returns (Robot);
  rpc ListRobots(ListRobotsRequest) returns (ListRobotsResponse);
  rpc StreamRobotTelemetry(StreamRobotTelemetryRequest) returns (stream TelemetryEvent);
  rpc SendCommand(SendCommandRequest) returns (Command);
  rpc StreamCommands(StreamCommandsRequest) returns (stream Command);
}

service MissionService {
  rpc CreateMission(CreateMissionRequest) returns (Mission);
  rpc GetMission(GetMissionRequest) returns (Mission);
  rpc ListMissions(ListMissionsRequest) returns (ListMissionsResponse);
  rpc StartMission(StartMissionRequest) returns (Mission);
  rpc CancelMission(CancelMissionRequest) returns (Mission);
  rpc StreamMissionStatus(StreamMissionStatusRequest) returns (stream MissionStatus);
}

message Robot {
  string id = 1;
  string fleet_id = 2;
  string name = 3;
  string model = 4;
  string firmware_version = 5;
  string status = 6;
  float battery_level = 7;
  GeoPoint location = 8;
  repeated string capabilities = 9;
  google.protobuf.Struct metadata = 10;
  google.protobuf.Timestamp created_at = 11;
  google.protobuf.Timestamp updated_at = 12;
}

message TelemetryEvent {
  string id = 1;
  string robot_id = 2;
  google.protobuf.Timestamp timestamp = 3;
  string topic = 4;
  google.protobuf.Struct payload = 5;
  int32 qos = 6;
  string source = 7;
}

message Command {
  string id = 1;
  string robot_id = 2;
  string type = 3;
  google.protobuf.Struct payload = 4;
  string status = 5;
  int32 priority = 6;
  google.protobuf.Timestamp issued_at = 7;
}
```

### Communication Patterns

```
Service Communication

Synchronous (gRPC)
  Client -> API Gateway -> Service
  Dashboard | Mobile | CLI -> Rate Limit | Auth | Routing -> Fleet Mgr | Mission Orch. | Auth

Asynchronous (Kafka)
  Producer -> Kafka -> Consumer
  Telemetry Ingestion -> Kafka -> Stream Processor | Alert | Analytics | ML

Real-time (WebSocket)
  Browser <-> WebSocket Handler
  Live telemetry | Alert stream | Mission status -> Broadcast to clients

Pub/Sub (Redis)
  Service -> Redis Channel -> Subscribers
  Fleet health updates | Command broadcast | Real-time notifications
```

---

## 07. Frontend

React architecture for managing robots at scale.

### Tech Stack

- **Framework**: React 18 + TypeScript 5
- **State**: Zustand (global) + TanStack Query (server state)
- **Styling**: Tailwind CSS + shadcn/ui
- **Charts**: Recharts + D3.js
- **Maps**: MapLibre GL (self-hosted, no API key)
- **3D**: Three.js / React Three Fiber
- **Build**: Vite
- **Testing**: Vitest + Playwright

### Module Structure

```
frontend/
src/
  app/                  — Next.js-style routing (React Router 6)
    layout.tsx          — Root layout (sidebar, header)
    page.tsx            — Dashboard (default route)
    fleet/
      page.tsx          — Fleet list
      [id]/
        page.tsx        — Fleet detail
        robots/         — Robots in fleet
        missions/       — Missions in fleet
        analytics/      — Fleet analytics
    robot/
      [id]/
        page.tsx        — Robot detail
        telemetry/      — Live telemetry
        health/         — Health history
        missions/       — Robot missions
        replay/         — Replay rosbags
    mission/
      page.tsx          — Mission list
      [id]/
        page.tsx        — Mission detail
        timeline/       — Mission timeline
        map/            — Mission map view
    replay/
      page.tsx          — Replay browser
      [id]/             — Replay player
    analytics/
      page.tsx          — Analytics dashboard
    settings/
      page.tsx          — Settings
      plugins/          — Plugin marketplace
      alerts/           — Alert rules

  components/
    ui/                 — shadcn/ui primitives (Button, Card, Dialog, etc.)
    layout/             — Shell, sidebar, header, breadcrumbs
    fleet/              — Fleet management views
    robot/              — Robot detail & telemetry
    mission/            — Mission planning & monitoring
    replay/             — Replay controls, timeline scrubber
    dashboard/          — Overview widgets, KPI cards
    charts/             — Recharts wrappers, custom D3
    map/                — MapLibre fleet view, robot markers
    3d/                 — Three.js robot visualization
    telemetry/          — Topic browser, live data tables
    alerts/             — Alert feed, severity badges
    plugins/            — Plugin cards, install flow

  hooks/
    useFleet.ts         — Fleet data fetching
    useRobot.ts         — Robot data fetching
    useTelemetry.ts     — Real-time telemetry WebSocket
    useMission.ts       — Mission state management
    useReplay.ts        — Replay controls
    useWebSocket.ts     — Generic WebSocket hook
    usePlugin.ts        — Plugin lifecycle

  stores/
    fleetStore.ts       — Zustand fleet state
    robotStore.ts       — Zustand robot state
    uiStore.ts          — UI state (sidebar, theme, modals)
    authStore.ts        — Auth state

  lib/
    api/                — Generated API client (from OpenAPI)
    websocket/          — Real-time connection manager
    utils/              — Helpers & formatters
    constants/          — App constants, feature flags

  types/                — Shared TypeScript types

public/
  maps/                 — Offline map tiles
  models/               — 3D robot models (GLB)

e2e/                    — Playwright tests
```

### Pages

| Page | Purpose | Key Features |
|------|---------|-------------|
| **Dashboard** | Fleet overview at a glance | KPI cards, live map, recent alerts, fleet health |
| **Fleet** | Manage fleets | Create, edit, delete fleets; view robots; fleet analytics |
| **Robot Detail** | Deep-dive into single robot | Live telemetry, health history, command panel, missions |
| **Mission** | Plan and monitor missions | Create missions, assign robots, live tracking, timeline |
| **Replay** | Replay historical runs | Rosbag playback, time scrubber, synchronized multi-robot |
| **Timeline** | Event timeline view | Filterable by robot, topic, severity; zoomable |
| **Analytics** | Fleet analytics | Utilization, uptime, battery trends, custom reports |
| **Settings** | Platform configuration | Users, roles, API keys, integrations, feature flags |
| **Plugin Marketplace** | Discover and install plugins | Search, ratings, install, configure |

### Real-Time Features

- **WebSocket connection** per fleet view
- **Optimistic UI updates** for commands
- **Virtualized lists** for large fleets (10K+ robots)
- **Progressive image loading** for camera feeds
- **Live map updates** with robot position markers
- **Telemetry topic browser** with live data tables

### 3D Visualization

```
3D Fleet View (React Three Fiber)
  Scene
    +-- Grid (warehouse floor)
    +-- Robot Models (GLB, positioned by telemetry)
    |     +-- TurtleBot
    |     +-- Drone
    |     +-- AMR
    +-- Waypoints (spheres, colored by status)
    +-- Trajectories (lines, fading over time)
    +-- Obstacles (LiDAR point clouds)
    +-- Camera Frustums (visualize FOV)
    +-- Heatmap (fleet density)
```

---

## 08. Plugin Framework

One of the coolest parts. Everything is a plugin.

### Plugin Types

| Type | Description | Examples |
|------|-------------|----------|
| **Input Plugin** | Custom data sources | New robot protocols, hardware bridges |
| **Processor Plugin** | Transform/enrich telemetry | Unit conversion, anomaly scoring |
| **Output Plugin** | Export to external systems | Slack, PagerDuty, Salesforce |
| **Alert Plugin** | Custom notification channels | SMS, PagerDuty, custom webhook |
| **UI Plugin** | Dashboard widgets and visualizations | SLAM map viewer, YOLO bounding boxes |
| **AI Plugin** | Custom ML models | Custom anomaly detector, path planner |
| **Robot Plugin** | Robot-specific capabilities | Nav2 integration, MoveIt2 planner |

### Architecture

```
Plugin Host
  +-- WASM Runtime (Wasmtime)
  |     +-- Plugin A (Rust)
  |     +-- Plugin B (Go)
  |     +-- Plugin C (AssemblyScript)
  |
  +-- Native Extensions (gRPC)
  |     +-- Plugin D (Python)
  |     +-- Plugin E (C++)
  |     +-- Plugin F (Java)
```

### SDK

- **Go SDK**: github.com/robotops/plugin-sdk-go
- **Rust SDK**: github.com/robotops/plugin-sdk-rust
- **Python SDK**: pip install robotops-plugin-sdk

### Lifecycle

```
Upload -> Validate -> Sign -> Register -> Activate -> Configure -> Run -> Monitor -> Deactivate -> Unregister
```

### Extension Points

| Extension Point | Description |
|-----------------|-------------|
| `telemetry.ingest` | Intercept and transform incoming telemetry |
| `telemetry.filter` | Add custom filtering rules |
| `alert.channel` | Add custom alert destinations |
| `dashboard.widget` | Add custom dashboard widgets |
| `robot.capability` | Add robot-specific capabilities |
| `mission.planner` | Add custom mission planners |
| `replay.renderer` | Add custom replay visualizations |
| `ai.model` | Register custom ML models |

### Security

- Sandboxed WASM execution with capability-based permissions
- Code signing and verification before loading
- Resource limits (CPU, memory, network) per plugin
- Network isolation — plugins cannot access internal services directly

---

## 09. Robotics Modules

The robotics knowledge. Includes SLAM, localization, navigation, planning, perception, control, manipulation.

### Supported Platforms

| Platform | ROS Version | Status |
|----------|-------------|--------|
| Ubuntu 22.04 | ROS2 Humble | Production |
| Ubuntu 20.04 | ROS2 Foxy | Production |
| Ubuntu 24.04 | ROS2 Jazzy | Beta |
| Yocto Linux | micro-ROS | Experimental |

### ROS2 Integration

```
RobotOps Agent (ROS2 Node)
  +-- Bridge (MQTT)      — Bridge ROS2 topics to RobotOps platform
  +-- Health Monitor     — Monitor ROS2 node health, topic rates
  +-- Command Handler    — Receive and execute commands from platform
  +-- Telemetry Collector — Collect and forward telemetry
  +-- Config Manager     — Dynamic configuration updates
  +-- OTA Updater        — Firmware and software updates
```

### Module Breakdown

| Module | ROS2 Integration | Metrics | Visualizations | Debugging |
|--------|-----------------|---------|---------------|-----------|
| **SLAM** | Cartographer, SLAM Toolbox | Map quality, loop closure rate | 2D/3D map, trajectory | Loop closure viewer |
| **Localization** | AMCL, particle filter | Particle count, convergence | Pose estimate, covariance | Particle cloud |
| **Navigation** | Nav2 | Path length, planning time, success rate | Costmap, path, waypoints | Planner comparison |
| **Planning** | MoveIt2, OMPL | Planning time, success rate, trajectory smoothness | Joint states, trajectory | Collision detection |
| **Perception** | YOLO, OpenCV, PCL | Detection rate, false positive rate | Bounding boxes, point clouds | Confidence heatmap |
| **Control** | ROS2 Control | PID error, actuator effort, latency | Control signals, error plots | Tuning wizard |
| **Manipulation** | MoveIt2 | Grasp success, execution time | Gripper state, object pose | Grasp quality |

### Metrics per Module

Each module exposes standardized metrics:

```yaml
slam:
  map_quality_score: float
  loop_closure_count: int
  loop_closure_rate: float
  map_size_mb: float
  processing_latency_ms: int

navigation:
  path_length_m: float
  planning_time_ms: int
  execution_time_ms: int
  success_rate: float
  collision_count: int
  recovery_count: int

perception:
  detection_rate_hz: float
  false_positive_rate: float
  inference_time_ms: int
  objects_detected: int
  confidence_mean: float
```

### Replay per Module

Each module supports replay:

```
Replay SLAM      — Replay odometry + scan, reconstruct map
Replay Navigation — Replay costmap + path, visualize planning
Replay Perception — Replay camera + detections, visualize bounding boxes
Replay Control    — Replay control signals, visualize PID response
```

### Health per Module

```yaml
health_checks:
  slam:
    - map_quality > threshold
    - loop_closure_rate > threshold
    - processing_latency < threshold

  navigation:
    - planning_time < threshold
    - success_rate > threshold
    - collision_count == 0

  perception:
    - inference_time < threshold
    - detection_rate > threshold
    - false_positive_rate < threshold
```

### KPIs per Module

| Module | KPI | Target |
|--------|-----|--------|
| SLAM | Map quality score | >0.85 |
| Localization | Position accuracy | <5cm |
| Navigation | Mission success rate | >99% |
| Planning | Planning time | <100ms |
| Perception | Detection latency | <50ms |
| Control | Control loop frequency | >100Hz |

### Simulation

- **Gazebo** — Physics-based simulation
- **NVIDIA Isaac Sim** — Photorealistic synthetic data
- **Digital Twin Sync** — Real-world to simulation state mirroring

---

## 10. AI Architecture

The future. LLM, embeddings, knowledge graph, RAG, telemetry query, agent, root cause engine.

### ML Pipeline

```
Raw Telemetry -> Feature Store -> Model Training -> Model Registry -> Inference Service
     |                |                  |                  |                |
     |                |                  |                  |                |
     v                v                  v                  v                v
 Data Lake      Feast / Redis     Kubeflow / Ray     MLflow / DVC     Triton / ONNX
 (Parquet)      (Feature Store)   (Training)         (Registry)       (Runtime)
```

### Active Models

| Model | Purpose | Latency | Framework |
|-------|---------|---------|-----------|
| Anomaly Detection | Detect abnormal sensor patterns | <50ms | ONNX |
| Path Predictor | Predict robot trajectory conflicts | <100ms | PyTorch |
| Battery Degradation | Estimate remaining useful life | <200ms | XGBoost |
| Object Detection | Identify obstacles from camera | <30ms | TensorRT |
| NLP Intent | Parse natural language commands | <100ms | ONNX |
| Root Cause | Diagnose failure from telemetry | <2s | LLM + RAG |

### LLM Agent Architecture

```
User Query
  |
  v
Intent Classifier (Small LLM)
  |
  +---> Telemetry Query -> RAG -> Vector DB -> SQL Generator -> Execute -> Summarize
  |
  +---> Root Cause Analysis -> Knowledge Graph -> Traversal -> Hypothesis -> Verify
  |
  +---> Mission Planning -> Constraints -> Optimization -> Generate Plan
  |
  +---> General Question -> LLM (vLLM) -> Answer
```

### Knowledge Graph

```
Robot -> HasSensor -> LiDAR
Robot -> HasBattery -> Battery
Battery -> HasMetric -> Voltage
Voltage -> HasAnomaly -> Spike
Spike -> CausedBy -> PowerDrain
PowerDrain -> RelatedTo -> MotorOverload
MotorOverload -> Affects -> Navigation
```

### RAG Pipeline

```
User: "Why did Robot-42 fail at 3:47 AM?"
  |
  v
Embedding (text-embedding-3-large)
  |
  v
Vector Search (Pinecone / pgvector)
  |
  v
Retrieved Context:
  - Telemetry around 3:47 AM
  - Similar past failures
  - Documentation snippets
  - Runbook entries
  |
  v
LLM (GPT-4 / Claude / Llama 3)
  |
  v
Answer: "Robot-42 experienced a motor overload at 3:47 AM due to an unexpected obstacle in the navigation path. The battery voltage dropped from 12.4V to 10.1V over 30 seconds. Similar failures occurred on Robot-17 and Robot-31 in the same zone. Recommended action: Inspect the zone for new obstacles and recalibrate the costmap."
```

### MLOps

- **Experiment Tracking**: MLflow
- **Feature Store**: Feast
- **Model Serving**: Triton Inference Server
- **A/B Testing**: Shadow deployments + canary releases
- **Monitoring**: Data drift detection + performance degradation alerts

---

## 11. Deployment

Infrastructure. Docker, Compose, Kubernetes, cloud, edge, hybrid, scaling.

### Infrastructure as Code

```
terraform/
modules/
  eks/          — Kubernetes cluster
  rds/          — Managed PostgreSQL
  kafka/        — MSK or self-hosted
  s3/           — Object storage
  vpc/          — Networking
  redis/        — ElastiCache
  influxdb/     — Managed TSDB
environments/
  dev/
  staging/
  production/
global/           — Cross-environment resources
```

### CI/CD Pipeline

```
PR Open -> Lint + Test -> Build -> Integration Tests -> Deploy Staging
                                                          |
                                                          v
                                                Manual Approval
                                                          |
                                                          v
                                                Canary (5%) -> 25% -> 100%
                                                          |
                                                          v
                                                Automated Rollback (if error rate > 0.1%)
```

### Deployment Targets

| Environment | Kubernetes | Purpose |
|-------------|------------|---------|
| Edge | K3s / MicroK8s | On-premise, low-resource |
| Cloud | EKS / GKE / AKS | Primary platform |
| Hybrid | Fleet + Cloud | Mixed workloads |

### Helm Charts

```
helm/
robotops/
  Chart.yaml
  values.yaml
  values.dev.yaml
  values.staging.yaml
  values.prod.yaml
  templates/
    api-deployment.yaml
    api-service.yaml
    api-hpa.yaml
    telemetry-deployment.yaml
    telemetry-hpa.yaml
    ai-deployment.yaml
    ai-hpa.yaml
    plugin-deployment.yaml
    ingress.yaml
    configmap.yaml
    secrets.yaml
    serviceaccount.yaml
```

### Edge Deployment

```
Edge Site (K3s)
  +-- robotops-edge-gateway (MQTT broker)
  +-- robotops-edge-agent (telemetry bridge)
  +-- robotops-edge-cache (Redis)
  +-- robotops-edge-storage (MinIO)
  |
  +-- Robot Fleet (ROS2)
```

---

## 12. Security

Authentication, authorization, RBAC, secrets, encryption, audit, multi-tenancy.

### Threat Model

```
Threat Vectors
  Network (MITM, DDoS)
  Application (Injection, XSS)
  Physical (Theft, tampering)
  Identity (Compromise, credential stuffing)
  Data (Leakage, exfiltration)
  Supply Chain (Malware, backdoors)
```

### Security Controls

| Control | Implementation |
|---------|---------------|
| **Authentication** | OAuth 2.0 + OIDC, mTLS for robot connections |
| **Authorization** | RBAC with fine-grained resource permissions |
| **Encryption** | AES-256 at rest, TLS 1.3 in transit |
| **Secrets** | HashiCorp Vault with dynamic credentials |
| **Audit** | Immutable audit logs with tamper detection |
| **Compliance** | SOC 2 Type II, ISO 27001, GDPR-ready |

### RBAC

```
Roles:
  super_admin    — Full platform access
  org_admin      — Organization-level access
  fleet_admin    — Fleet-level CRUD
  operator       — Monitor fleets, send commands
  viewer         — Read-only access
  plugin_dev     — Plugin development and publishing
  auditor        — Audit log access only
```

### Robot Security

- Secure boot and firmware signing
- OTA updates with rollback capability
- Network segmentation (VLANs per fleet)
- Intrusion detection on edge gateways
- mTLS for all robot-to-platform communication

### Multi-Tenancy

- Organization isolation at the database level
- Fleet-level permissions within organizations
- Resource quotas per organization
- Dedicated namespaces in Kubernetes

---

## 13. APIs

Every endpoint. REST, gRPC, WebSockets, events, examples.

### REST API (External)

Base URL: `https://api.robotops.io/v1`

```http
# Fleets
GET    /fleets
GET    /fleets/{id}
POST   /fleets
PATCH  /fleets/{id}
DELETE /fleets/{id}
GET    /fleets/{id}/robots
GET    /fleets/{id}/missions
GET    /fleets/{id}/health

# Robots
GET    /robots
GET    /robots/{id}
GET    /robots/{id}/telemetry
POST   /robots/{id}/commands
GET    /robots/{id}/commands
GET    /robots/{id}/health
GET    /robots/{id}/missions

# Missions
GET    /missions
GET    /missions/{id}
POST   /missions
PATCH  /missions/{id}
DELETE /missions/{id}
POST   /missions/{id}/start
POST   /missions/{id}/cancel
GET    /missions/{id}/runs
GET    /missions/{id}/status

# Runs
GET    /runs
GET    /runs/{id}
GET    /runs/{id}/telemetry
GET    /runs/{id}/replay
GET    /runs/{id}/artifacts

# Telemetry
GET    /telemetry
GET    /telemetry/topics
GET    /telemetry/robots/{id}
GET    /telemetry/fleets/{id}

# Alerts
GET    /alerts
GET    /alerts/{id}
POST   /alerts/{id}/acknowledge
POST   /alerts/{id}/resolve

# Plugins
GET    /plugins
GET    /plugins/{id}
POST   /plugins
POST   /plugins/{id}/install
POST   /plugins/{id}/uninstall

# Auth
POST   /auth/login
POST   /auth/logout
POST   /auth/refresh
GET    /auth/me
GET    /auth/permissions
```

### gRPC API (Internal)

```protobuf
service FleetService {
  rpc GetFleet(GetFleetRequest) returns (Fleet);
  rpc ListFleets(ListFleetsRequest) returns (ListFleetsResponse);
  rpc CreateFleet(CreateFleetRequest) returns (Fleet);
  rpc UpdateFleet(UpdateFleetRequest) returns (Fleet);
  rpc DeleteFleet(DeleteFleetRequest) returns (DeleteFleetResponse);
  rpc StreamFleetHealth(StreamFleetHealthRequest) returns (stream HealthEvent);
}

service RobotService {
  rpc GetRobot(GetRobotRequest) returns (Robot);
  rpc ListRobots(ListRobotsRequest) returns (ListRobotsResponse);
  rpc StreamRobotTelemetry(StreamRobotTelemetryRequest) returns (stream TelemetryEvent);
  rpc SendCommand(SendCommandRequest) returns (Command);
  rpc StreamCommands(StreamCommandsRequest) returns (stream Command);
}

service MissionService {
  rpc CreateMission(CreateMissionRequest) returns (Mission);
  rpc GetMission(GetMissionRequest) returns (Mission);
  rpc ListMissions(ListMissionsRequest) returns (ListMissionsResponse);
  rpc StartMission(StartMissionRequest) returns (Mission);
  rpc CancelMission(CancelMissionRequest) returns (Mission);
  rpc StreamMissionStatus(StreamMissionStatusRequest) returns (stream MissionStatus);
}

service TelemetryService {
  rpc IngestTelemetry(IngestTelemetryRequest) returns (IngestTelemetryResponse);
  rpc QueryTelemetry(QueryTelemetryRequest) returns (QueryTelemetryResponse);
  rpc StreamTelemetry(StreamTelemetryRequest) returns (stream TelemetryEvent);
}

service AlertService {
  rpc CreateAlertRule(CreateAlertRuleRequest) returns (AlertRule);
  rpc EvaluateAlertRule(EvaluateAlertRuleRequest) returns (Alert);
  rpc StreamAlerts(StreamAlertsRequest) returns (stream Alert);
}

service PluginService {
  rpc RegisterPlugin(RegisterPluginRequest) returns (Plugin);
  rpc ActivatePlugin(ActivatePluginRequest) returns (Plugin);
  rpc DeactivatePlugin(DeactivatePluginRequest) returns (Plugin);
  rpc ExecutePlugin(ExecutePluginRequest) returns (ExecutePluginResponse);
}
```

### WebSocket (Real-Time)

```
wss://api.robotops.io/v1/ws/fleets/{fleet_id}

// Subscribe to topics
{"action": "subscribe", "topics": ["telemetry", "alerts", "commands"]}

// Incoming events
{"type": "telemetry", "robot_id": "...", "data": {...}}
{"type": "alert", "severity": "warning", "message": "..."}
{"type": "command_status", "command_id": "...", "status": "executed"}
```

### SDKs

| Language | Package | Install |
|----------|---------|---------|
| Python | robotops | `pip install robotops` |
| Go | robotops-go | `go get github.com/robotops/robotops-go` |
| JavaScript | @robotops/sdk | `npm install @robotops/sdk` |
| Rust | robotops | `cargo add robotops` |
| Java | robotops-java | `gradle implementation 'io.robotops:robotops-java'` |

---

## 14. Developer Guide

How contributors build RobotOps.

### Prerequisites

- Go 1.22+
- Node.js 20+
- Docker & Docker Compose
- kubectl + kind (local K8s)
- Terraform 1.7+
- Python 3.11+ (for AI/ML)
- Buf (for protobuf)

### Quick Start

```bash
# Clone the monorepo
git clone https://github.com/robotops/robotops.git
cd robotops

# Start local infrastructure
docker-compose -f docker-compose.dev.yml up -d

# Run backend
make backend-dev

# Run frontend
make frontend-dev

# Run tests
make test
make test-e2e

# Run linting
make lint

# Generate protobuf
make proto

# Run migrations
make migrate-up
```

### Folder Structure

```
robotops/
  docs/                 — Documentation (this repo)
  backend/              — Go backend services
  frontend/             — React frontend
  agent/                — RobotOps Agent (ROS2, edge)
  plugins/              — Plugin SDKs and examples
  infrastructure/       — Terraform, K8s manifests
  proto/                — Shared protobuf definitions
  scripts/              — Build and dev scripts
  .github/              — GitHub Actions, PR templates
  Makefile
  docker-compose.yml
  docker-compose.dev.yml
  README.md
  LICENSE
  CONTRIBUTING.md
```

### Coding Style

- **Go**: gofumpt, golangci-lint, 80% test coverage
- **TypeScript**: ESLint + Prettier, strict mode enabled
- **Python**: Black, ruff, mypy, 80% test coverage
- **Protobuf**: buf lint, breaking change detection
- **Docs**: Markdown with MDX for interactive components

### Testing

| Test Type | Tool | Scope |
|-----------|------|-------|
| Unit | Go test, Vitest, pytest | Individual functions, components |
| Integration | Docker Compose, Testcontainers | Service interactions |
| E2E | Playwright | Full user flows |
| Performance | k6, Locust | Load testing |
| Contract | Pact | API contract verification |

### CI/CD

```
GitHub Actions
  +-- Lint & Format (Go, TS, Python, Proto)
  +-- Unit Tests
  +-- Integration Tests
  +-- Build Docker Images
  +-- Security Scan (Trivy, Snyk)
  +-- Deploy to Staging
  +-- E2E Tests on Staging
  +-- Manual Approval -> Deploy to Production
```

### Releases

- Semantic versioning (v1.2.3)
- Conventional Commits
- Automated changelog generation
- GitHub Releases with release notes
- Docker images tagged with version
- Helm charts versioned alongside app

---

## 15. Testing

Robot simulation, unit tests, integration, regression, performance, stress, fault injection.

### Test Pyramid

```
        /\
       /  \
      / E2E \     — Playwright, full user flows (10%)
     /--------\
    / Integration\ — Service interactions, Testcontainers (20%)
   /--------------\
  /    Unit        \ — Go test, Vitest, pytest (70%)
 /------------------\
```

### Robot Simulation

```
Simulation Tests
  +-- Gazebo Simulation
  |     +-- Spawn robot in simulated warehouse
  |     +-- Run mission
  |     +-- Inject faults (sensor failure, obstacle)
  |     +-- Verify recovery
  |
  +-- NVIDIA Isaac Sim
  |     +-- Photorealistic synthetic data
  |     +-- Train perception models
  |     +-- Validate in simulation before deployment
  |
  +-- Digital Twin
        +-- Mirror real robot state in simulation
        +-- Test configuration changes
        +-- Predict behavior before deployment
```

### Fault Injection

| Fault | Injection Method | Expected Behavior |
|-------|-----------------|-------------------|
| Network partition | iptables drop | Agent buffers, reconnects |
| Sensor failure | Mock null data | Health check fails, alert fired |
| High latency | tc delay | Backpressure, sampling increase |
| Memory pressure | cgroup limit | Graceful degradation |
| Disk full | tmpfs limit | FIFO eviction, alert fired |
| Kafka outage | Stop broker | Agent offline mode, queue locally |

### Performance Testing

| Test | Target | Metric |
|------|--------|--------|
| Telemetry ingestion | 1M msg/s | Latency <100ms p99 |
| Fleet health query | 10K robots | Response <200ms |
| Dashboard load | 100 concurrent | Load <2s |
| Replay playback | 10x real-time | No frame drops |
| AI inference | 10K req/s | Latency <50ms |

---

## 16. Roadmap

Future. v0.1, v0.5, v1.0, v2.0. Features, milestones.

### v0.1 — Foundation (Q3 2026)

- [x] Core telemetry ingestion (MQTT, ROS2 bridge)
- [x] Basic fleet and robot management
- [x] Real-time dashboard (map, health, telemetry)
- [x] Alert engine with email/Slack
- [x] Rosbag recording and basic replay
- [x] Plugin framework v1 (WASM)
- [x] OAuth2 authentication
- [x] Self-hosted deployment (Docker Compose)

### v0.5 — Scale (Q4 2026)

- [ ] Multi-robot collaborative mission planning
- [ ] Advanced 3D fleet visualization
- [ ] Native iOS/Android mobile apps
- [ ] Plugin marketplace v1
- [ ] Digital twin synchronization
- [ ] Predictive maintenance GA
- [ ] Edge AI inference on robot
- [ ] Kubernetes deployment (Helm)
- [ ] SOC 2 Type II certification

### v1.0 — Production (Q1 2027)

- [ ] 100K robot fleet support
- [ ] Autonomous mission generation (LLM-powered)
- [ ] Cross-vendor robot interoperability
- [ ] Public cloud marketplace listing
- [ ] Advanced analytics and reporting
- [ ] Multi-tenant SaaS
- [ ] Enterprise SSO (SAML, SCIM)
- [ ] 99.99% uptime SLA

### v2.0 — Intelligence (Q2 2027+)

- [ ] Swarm intelligence algorithms
- [ ] Haptic feedback for teleoperation
- [ ] AR/VR fleet management interface
- [ ] Open-source core release
- [ ] Self-healing fleets
- [ ] Zero-touch deployment
- [ ] Cross-domain orchestration (AMR + drone + fixed)

### Long-Term Vision (2028-2030)

- **Collective Intelligence** — Fleet-wide learning where insights from one robot improve all
- **Natural Language Operations** — Operators manage fleets through conversational AI
- **Predictive World Modeling** — Anticipate operational needs before they arise
- **Robot-as-a-Service 2.0** — Fully autonomous business outcomes, not just robot rentals
- **Human-Robot Symbiosis** — Intuitive collaboration without explicit programming
- **Planetary Scale** — Managing fleets across Earth, orbit, and beyond

---

## 17. Appendix

Glossary, ROS terms, SLAM terms, references, research papers, useful links.

### Glossary

| Term | Definition |
|------|------------|
| **AMR** | Autonomous Mobile Robot |
| **DDS** | Data Distribution Service — middleware for ROS2 |
| **FOV** | Field of View |
| **IMU** | Inertial Measurement Unit |
| **KPI** | Key Performance Indicator |
| **LiDAR** | Light Detection and Ranging |
| **mTLS** | Mutual TLS |
| **ODOM** | Odometry — robot position estimation |
| **RAG** | Retrieval-Augmented Generation |
| **RUL** | Remaining Useful Life |
| **SLAM** | Simultaneous Localization and Mapping |
| **TSDB** | Time-Series Database |
| **UAV** | Unmanned Aerial Vehicle (drone) |
| **WASM** | WebAssembly |

### ROS Terms

| Term | Definition |
|------|------------|
| **Node** | A process that performs computation |
| **Topic** | A named bus over which nodes exchange messages |
| **Message** | A data structure used to communicate between nodes |
| **Service** | A request/response communication pattern |
| **Action** | A long-running request/response pattern with feedback |
| **Bag** | A file format for recording ROS message data |
| **Launch** | A tool for starting multiple nodes |
| **Parameter** | A configuration value for a node |

### SLAM Terms

| Term | Definition |
|------|------------|
| **Loop Closure** | Recognizing a previously visited place to correct drift |
| **ICP** | Iterative Closest Point — point cloud registration |
| **Occupancy Grid** | A map representation where cells are free, occupied, or unknown |
| **Particle Filter** | A probabilistic localization method |
| **Covariance** | A measure of uncertainty in pose estimation |

### References

- ROS2 Documentation: https://docs.ros.org/en/humble/
- OpenTelemetry: https://opentelemetry.io/
- Kubernetes Documentation: https://kubernetes.io/docs/
- CNCF Landscape: https://landscape.cncf.io/
- Nav2 Documentation: https://navigation.ros.org/
- MoveIt2 Documentation: https://moveit.ros.org/

### Research Papers

- "ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial and Multi-Map SLAM" — Campos et al., 2021
- "Probabilistic Robotics" — Thrun, Burgard, Fox, 2005
- "Attention Is All You Need" — Vaswani et al., 2017 (Transformer architecture)
- "A Survey on Multi-Robot Systems" — Farinelli et al., 2017

### Useful Links

- RobotOps GitHub: https://github.com/robotops/robotops
- RobotOps Documentation: https://docs.robotops.io
- RobotOps Discord: https://discord.gg/robotops
- RobotOps Blog: https://blog.robotops.io

---

## License

RobotOps is licensed under the [Apache License 2.0](LICENSE).

## Community

- Discord: https://discord.gg/robotops
- Twitter/X: https://twitter.com/robotops
- Email: hello@robotops.io
- Blog: https://blog.robotops.io

---

*Built with robots, for robots, by humans.*

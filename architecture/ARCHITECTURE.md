# System Architecture - Real-Time Edge Anomaly Detector

## Executive Summary

This document describes the complete architectural design of a production-grade hybrid cloud system that performs real-time anomaly detection at the network edge while maintaining centralized data storage and historical analytics in the cloud.

## 1. Architectural Layers

### Tier 2: Edge Computing Layer (On-Premise Linux VM)

**Purpose:** Lightweight, always-on anomaly detection at the source

**Components:**
- **Metric Collector** (psutil-based)
  - Samples system metrics every 2 seconds
  - Captures: CPU %, Memory %, Disk I/O (MB/s), Network traffic (bytes/s)
  - Maintains 10-second rolling window in `heartbeat.log`
  - Exports metrics as JSON (schema version controlled)

- **ML Engine** (scikit-learn Isolation Forest)
  - Unsupervised anomaly detection (no labeled training data required)
  - Trains on 1 hour of baseline normal system activity
  - Prediction score ranges [-1 (anomaly), 0-1 (normal with confidence)]
  - Retraining triggered weekly or on deployment
  - Model serialized with joblib for quick inference (<50ms per prediction)

- **Alert Dispatcher**
  - Asynchronous HTTP POST to Azure Function
  - Payload: Timestamp, Hostname, Metrics Dict, Anomaly Score
  - Connection pooling with connection timeout (5s)
  - Retry logic: Exponential backoff (5s → 10s → 20s → stop after 5 retries)
  - Failed alerts buffered to local SQLite (max 1000 records)

- **Systemd Service**
  - Auto-restart on failure (RestartSec=5)
  - Runs as unprivileged user (not root)
  - Rotating logs with 100MB max size
  - Health checks via systemd watchdog

**Data Flow:**
```
psutil.cpu_percent()
         ↓
    [2s sampling loop]
         ↓
    [Rolling 10s window]
         ↓
    heartbeat.log (JSON)
         ↓
    [Isolation Forest inference]
         ↓
    [anomaly_score > threshold?]
         ├─→ YES: HTTP POST → Azure Function
         └─→ NO: Skip (log metrics only)
```

### Tier 3: Cloud Ingestion & Storage (Azure + PostgreSQL)

**Purpose:** Serverless ingestion, validation, and long-term storage

**Components:**

- **Azure Function (HTTP Trigger)**
  - Runtime: Python 3.10+
  - Authentication: X-API-Key header validation
  - Concurrency: Auto-scaling (default 200 concurrent instances)
  - Execution time: <2s typical
  - Memory: 512MB default (sufficient for JSON parsing + DB write)

  **Responsibilities:**
  1. Receive JSON anomaly alert from edge
  2. Validate JSON schema (jsonschema library)
  3. Enrich payload: Add cloud timestamp, ingestion server IP
  4. Extract/create edge host record if new
  5. Write metrics to PostgreSQL (system_metrics table)
  6. Log event to Application Insights
  7. Return 200 OK or appropriate error

- **PostgreSQL Database** (Managed Azure Database for PostgreSQL)
  - Version: 13+ (compatibility with asyncpg)
  - Tier: General Purpose (2+ vCores recommended)
  - Storage: Initial 128GB, auto-grow enabled
  - Backup: Automated daily, 7-day retention
  - SSL/TLS: Required for all connections

  **Connection Pooling:**
  - pgBouncer in front (if using traditional connections)
  - asyncpg for async connection management in Azure Functions
  - Connection pool size: 10 (Azure Function concurrent limit)
  - Connection timeout: 5s
  - Idle timeout: 5 minutes

- **Azure Application Insights**
  - All function invocations logged
  - Custom metrics: Ingestion rate, validation failures
  - Alerts: If error rate > 5% or latency > 5s
  - Log retention: 90 days (queryable via KQL)

**Data Flow:**
```
HTTP POST from Edge
         ↓
[API Key validation]
         ↓
[JSON schema validation]
         ↓
[Extract hostname]
         ↓
[Query edge_hosts table]
         ├─→ Exists: Update last_seen
         └─→ New: Insert record
         ↓
[Insert system_metrics row]
         ↓
[Log to App Insights]
         ↓
[Return 200 OK]
```

### Tier 1: Dashboard & Analytics (Frontend + Backend)

**Purpose:** Real-time monitoring UI + historical trend analysis

**Backend (FastAPI Server)**
- Framework: FastAPI 0.95+
- Concurrency: 4 worker processes (uvicorn)
- Port: 8000
- CORS: Enabled for frontend

  **Endpoints:**
  1. `GET /api/health` - Edge service health status
  2. `GET /api/history?limit=20&offset=0` - Paginated historical anomalies
  3. `GET /api/stats` - Aggregate stats (anomaly rate, avg CPU)
  4. `WS /ws/metrics` - WebSocket stream of real-time heartbeat

  **Backend Implementation:**
  - Reads local `heartbeat.log` file continuously
  - WebSocket sends new lines as they appear (event-driven)
  - Queries PostgreSQL for historical data with pagination
  - Connection pooling via asyncpg
  - Caching: 5-minute TTL on /api/stats

**Frontend (React + Tailwind CSS)**
- Build tool: Vite
- State management: React Hooks + Context API
- Charts: Recharts (lightweight, animation support)
- Real-time: WebSocket client with auto-reconnect logic

  **Components:**
  1. **MetricsChart** - Line chart of CPU/RAM over 10 minutes
     - X-axis: Time (MM:SS format)
     - Y-axis: Percentage (0-100%)
     - Animated path transitions
     - Tooltip on hover

  2. **StatusIndicator** - Traffic light status
     - Green: No anomalies in last 5 minutes
     - Yellow: Anomaly detected but resolved
     - Red: Active anomaly
     - Pulse animation on red state

  3. **AnomaliesTable** - Recent anomaly history
     - Columns: Timestamp, Hostname, CPU%, RAM%, Score
     - Sortable by timestamp
     - Paginated (20 per page)
     - Row color-coded by severity

**Data Flow:**
```
WebSocket Connection
         ↓
[FastAPI /ws/metrics handler]
         ↓
[Tail heartbeat.log in real-time]
         ↓
[Parse JSON lines]
         ↓
[Send to React via WebSocket]
         ↓
[React component updates state]
         ↓
[Recharts re-renders with animation]
         ↓
[User sees live updating chart]
```

## 2. Data Models

### PostgreSQL Schema

**edge_hosts Table**
```sql
CREATE TABLE edge_hosts (
  id SERIAL PRIMARY KEY,
  hostname VARCHAR(255) UNIQUE NOT NULL,
  ip_address INET NOT NULL,
  location VARCHAR(255),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  last_seen TIMESTAMPTZ DEFAULT NOW(),
  is_active BOOLEAN DEFAULT true
);
```

**system_metrics Table**
```sql
CREATE TABLE system_metrics (
  id BIGSERIAL PRIMARY KEY,
  edge_host_id INTEGER NOT NULL REFERENCES edge_hosts(id),
  metric_timestamp TIMESTAMPTZ NOT NULL,
  cpu_percent NUMERIC(5, 2) NOT NULL,
  memory_percent NUMERIC(5, 2) NOT NULL,
  disk_io_read_mb NUMERIC(10, 2),
  disk_io_write_mb NUMERIC(10, 2),
  network_bytes_sent BIGINT,
  network_bytes_recv BIGINT,
  anomaly_flag BOOLEAN DEFAULT false,
  anomaly_score NUMERIC(3, 2),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- BRIN index on timestamp for time-series efficiency
CREATE INDEX idx_system_metrics_timestamp 
  ON system_metrics USING BRIN (metric_timestamp);

-- B-tree index for host queries
CREATE INDEX idx_system_metrics_host_id 
  ON system_metrics (edge_host_id);

-- Composite index for anomaly queries
CREATE INDEX idx_system_metrics_anomaly 
  ON system_metrics (anomaly_flag, metric_timestamp DESC);
```

### Local heartbeat.log Format

```json
{"timestamp": "2026-05-18T12:45:30.123Z", "cpu_percent": 45.2, "memory_percent": 62.1, "disk_io_read_mb": 12.5, "network_bytes_sent": 50000}
{"timestamp": "2026-05-18T12:45:32.456Z", "cpu_percent": 48.1, "memory_percent": 63.2, "disk_io_read_mb": 15.2, "network_bytes_sent": 51000}
...
```

### Azure Function Payload (Edge → Cloud)

```json
{
  "timestamp": "2026-05-18T12:45:30Z",
  "hostname": "edge-server-01",
  "metrics": {
    "cpu_percent": 95.2,
    "memory_percent": 87.5,
    "disk_io_read_mb": 150.3,
    "disk_io_write_mb": 120.1,
    "network_bytes_sent": 1024000,
    "network_bytes_recv": 2048000
  },
  "anomaly_score": 0.92,
  "edge_version": "1.0.0"
}
```

## 3. Network Architecture

### Firewall Rules

**Edge → Azure Function:**
- Protocol: HTTPS (TLS 1.2+)
- Port: 443
- Direction: Outbound
- Authentication: API Key in X-API-Key header
- Rate limit: 100 requests/minute (configurable)

**Dashboard → PostgreSQL:**
- Protocol: PostgreSQL (encrypted)
- Port: 5432
- Direction: Outbound
- Authentication: Username/password (from connection string)
- Network: Azure private endpoint (recommended)

**Dashboard Client → Dashboard Backend:**
- Protocol: HTTPS
- Port: 443 (production) / 8000 (local dev)
- WebSocket: WSS/WS

### Network Resilience

**Scenario 1: Azure Function Unreachable**
- Edge service catches connection exception
- Alert buffered to local SQLite table `pending_alerts`
- Retry scheduled every 30 seconds
- Dashboard shows: "Buffering X alerts for cloud sync"
- When cloud restored: Async background job syncs buffered alerts

**Scenario 2: PostgreSQL Connection Lost**
- Azure Function detects psycopg2.Error
- Logs error to Application Insights
- Returns 503 Service Unavailable
- Edge retries HTTP POST after backoff
- Dashboard shows: "Database connection error"

**Scenario 3: Dashboard Backend Down**
- Frontend WebSocket auto-reconnects every 3 seconds
- Metrics chart shows last known state (gray-out)
- Historical query falls back to cached data (if available)
- User sees: "Reconnecting..." banner

## 4. Security Model

### Authentication & Authorization

**Edge → Azure Function:**
- API Key in `X-API-Key` header (managed via Azure Key Vault)
- No user identity (service-to-service)
- Rate limiting per IP (100 req/min)

**Dashboard → PostgreSQL:**
- Service Principal or Managed Identity (recommended)
- Alternative: Username/password stored in Azure Key Vault
- SSL/TLS enforced
- Connection pooling isolates credentials

**Dashboard Client → Dashboard Backend:**
- HTTPS only (in production)
- Optional: API key or OAuth2 for multi-user scenarios
- CORS policy restricted to frontend domain

### Data Protection

**In Transit:**
- TLS 1.2+ for all network connections
- HTTPS for HTTP endpoints
- PostgreSQL SSL/TLS enabled

**At Rest:**
- PostgreSQL: Transparent Data Encryption (TDE) at infrastructure level
- Azure Key Vault: Stores all sensitive configs (API keys, DB credentials)
- Local SQLite (edge buffering): File permissions 0600 (owner read/write only)

**Logging:**
- Application Insights: All cloud events logged
- Edge service logs: Rotated daily, retained 7 days
- Sensitive data masked in logs (API keys, passwords)

## 5. Performance & Scalability

### Edge Service
- **Metric Sampling:** 2 seconds (non-blocking, parallel)
- **ML Inference:** <50ms per prediction (Isolation Forest)
- **HTTP POST:** Asynchronous (doesn't block metric collection)
- **Memory:** ~50MB steady state (Python VM + model)
- **CPU:** <5% on idle, <20% during anomaly storm

### Azure Function
- **Concurrency:** Auto-scales to 200 instances
- **Latency:** <2s per request (typical)
- **Throughput:** 100 inserts/second per instance (1000+ with scaling)
- **Cold start:** <3s (Python runtime)

### PostgreSQL
- **Throughput:** 1000+ inserts/second (with proper indexing)
- **Query Latency:** <100ms for paginated anomaly queries
- **Storage:** 1 month of data ≈ 2GB (100 metrics/sec)
- **BRIN Index Size:** <1MB (vs 100MB for B-tree on ts column)

### Dashboard
- **WebSocket Connections:** 100+ concurrent (single FastAPI server)
- **Historical Query:** <1s (with connection pooling)
- **Frontend:** Sub-1s chart updates (React Recharts optimized)

## 6. Deployment Topology

### Development Environment
```
Local Machine
├── Docker Compose
│   ├── PostgreSQL (container)
│   ├── Edge Service (container)
│   ├── FastAPI Backend (container)
│   └── React Frontend (Vite dev server)
└── Docker volumes for data persistence
```

### Production Environment
```
On-Premise Edge
└── Ubuntu VM (2vCPU, 4GB RAM)
    ├── Edge Python Service (systemd)
    ├── Log rotation (logrotate)
    └── Local SQLite (buffering)

Azure Cloud
├── Resource Group
├── Function App
│   └── HTTP-triggered function (autoscale)
├── Azure Database for PostgreSQL
│   ├── High Availability (2 replicas)
│   └── Automated backup
├── Application Insights
│   └── Monitoring & alerting
├── Key Vault
│   └── Secrets management
└── App Service (Dashboard)
    ├── Linux container
    ├── Auto-scale rules
    └── CDN for static assets
```

## 7. Comparison to Banking Systems

This architecture mirrors production banking anomaly detection systems:

1. **Edge Processing:** Like ATM anomaly scoring (local, low-latency)
2. **Cloud Validation:** Like transaction processors (centralized, auditable)
3. **Long-term Storage:** Like compliance databases (immutable, time-indexed)
4. **Network Resilience:** Like offline-capable payments (local buffer, eventual sync)
5. **Audit Trail:** Like regulatory reporting (all events logged with timestamps)

**Key Similarity:** Decisions made at the edge (anomaly flagging) with verification and storage at the center (cloud database), ensuring both responsiveness and auditability.

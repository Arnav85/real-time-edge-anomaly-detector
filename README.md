# Real-Time Edge Anomaly Detector (Hybrid Cloud)

**Production-Grade Hybrid Infrastructure for Real-Time Anomaly Detection**

## Overview

This project implements a sophisticated 3-tier hybrid cloud architecture where:
- **Tier 2 (Edge):** Local Linux VM runs lightweight ML anomaly detection on system metrics
- **Tier 3 (Cloud):** Azure serverless functions + managed PostgreSQL for ingestion and storage
- **Tier 1 (Dashboard):** Real-time monitoring UI with live metrics and historical analytics

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Tier 1: Dashboard (Frontend)              │
│  React/Streamlit UI + FastAPI Backend (WebSocket/REST)      │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS REST API
                       │ WebSocket Stream
┌──────────────────────┴──────────────────────────────────────┐
│          Tier 2: Edge ML Engine (On-Premise)                │
│  Python Service: Metric Collection + Isolation Forest ML     │
│  Output: heartbeat.log (local) + Azure HTTP POST (alerts)   │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTPS POST (Anomaly Alerts)
┌──────────────────────┴──────────────────────────────────────┐
│     Tier 3: Cloud (Azure + PostgreSQL)                       │
│  Azure Function: Validation & Storage                         │
│  PostgreSQL: edge_hosts, system_metrics tables               │
└──────────────────────────────────────────────────────────────┘
```

## Project Structure

```
real-time-edge-anomaly-detector/
├── README.md                          # This file
├── architecture/
│   ├── ARCHITECTURE.md               # Detailed system design
│   ├── DEPLOYMENT.md                 # Step-by-step deployment guide
│   └── SECURITY.md                   # Security best practices
├── database/
│   ├── schema.sql                    # PostgreSQL DDL & indexes
│   ├── init_db.py                    # Database initialization script
│   └── migrations/
│       └── v1_initial_schema.sql     # Versioned migration
├── edge/
│   ├── edge_detector.py              # Main edge ML service
│   ├── ml_model.py                   # Isolation Forest trainer
│   ├── config.yaml                   # Edge configuration
│   ├── requirements.txt               # Python dependencies
│   ├── systemd/
│   │   └── edge-detector.service     # Systemd service file
│   └── docker/
│       └── Dockerfile                # Edge service containerization
├── cloud/
│   ├── azure_function/
│   │   ├── main.py                   # Azure Function handler
│   │   ├── function_app.py           # Function app config
│   │   ├── function.json             # Function metadata
│   │   ├── requirements.txt          # Azure dependencies
│   │   └── config.py                 # Secure config management
│   └── terraform/
│       ├── main.tf                   # Azure infrastructure
│       ├── variables.tf              # Terraform variables
│       └── outputs.tf                # Terraform outputs
├── dashboard/
│   ├── backend/
│   │   ├── main.py                   # FastAPI server
│   │   ├── config.py                 # Configuration
│   │   ├── requirements.txt          # Dependencies
│   │   └── database.py               # DB connection pooling
│   └── frontend/
│       ├── package.json              # React dependencies
│       ├── src/
│       │   ├── App.jsx               # Main React component
│       │   ├── components/
│       │   │   ├── MetricsChart.jsx  # Live metrics visualization
│       │   │   ├── StatusIndicator.jsx
│       │   │   └── AnomaliesTable.jsx
│       │   └── styles/
│       │       └── tailwind.config.js
│       └── Dockerfile                # Frontend containerization
├── tests/
│   ├── test_edge_detector.py         # Edge service tests
│   ├── test_azure_function.py        # Cloud function tests
│   └── test_dashboard.py             # Dashboard API tests
├── docker-compose.yml                 # Local development stack
└── .env.example                       # Environment template
```

## Quick Start

### Prerequisites
- Python 3.10+
- Docker & Docker Compose
- Azure CLI
- PostgreSQL 13+
- Node.js 18+ (for dashboard frontend)

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/Arnav85/real-time-edge-anomaly-detector.git
cd real-time-edge-anomaly-detector

# 2. Set up environment
cp .env.example .env

# 3. Start local stack (PostgreSQL + Edge Service + Dashboard)
docker-compose up -d

# 4. Initialize database
python database/init_db.py

# 5. Access dashboard
open http://localhost:3000
```

### Production Deployment

See [DEPLOYMENT.md](architecture/DEPLOYMENT.md) for comprehensive Azure deployment guide.

## Key Features

✅ **Real-Time Anomaly Detection** - Isolation Forest ML model (unsupervised learning)  
✅ **Hybrid Architecture** - On-premise edge + cloud ingestion + central storage  
✅ **High-Frequency Monitoring** - 2-second metric sampling interval  
✅ **Secure Communication** - HTTPS POST with API key validation  
✅ **Network Resilience** - Local buffering when cloud is unreachable  
✅ **Time-Series Optimization** - BRIN indexes on PostgreSQL timestamps  
✅ **Scalable Dashboard** - WebSocket streaming + REST historical API  
✅ **Production-Ready** - Logging, error handling, health checks  

## Configuration

### Edge Service (`edge/config.yaml`)
```yaml
edge:
  metric_interval: 2          # seconds
  heartbeat_log_size: 10      # seconds rolling window
  anomaly_threshold: 0.7      # confidence threshold
  
azure:
  function_url: "https://<function-app>.azurewebsites.net/api/anomaly"
  api_key: "${AZURE_API_KEY}"  # From Key Vault
  timeout: 5                   # seconds
  
ml_model:
  contamination: 0.05         # Expected anomaly rate
  random_state: 42
  n_estimators: 100
```

### Environment Variables
```bash
# Edge Service
AZURE_FUNCTION_URL=https://<function-app>.azurewebsites.net/api/anomaly
AZURE_API_KEY=<secure-api-key>
HOSTNAME=<server-hostname>

# PostgreSQL
PG_HOST=<db-host>
PG_DATABASE=anomaly_detector
PG_USER=<db-user>
PG_PASSWORD=<secure-password>

# Dashboard
DASHBOARD_PORT=3000
API_BASE_URL=http://localhost:8000
```

## API Endpoints

### Dashboard Backend (FastAPI)

**WebSocket - Real-Time Metrics**
```
GET ws://localhost:8000/ws/metrics
```
Streams live heartbeat.log entries as JSON

**REST - Historical Anomalies**
```
GET /api/history?limit=20&offset=0
```
Fetches last N anomalies from PostgreSQL

**REST - Edge Status**
```
GET /api/health
```
Returns edge service health status

### Azure Function

**HTTP POST - Anomaly Ingestion**
```
POST https://<function-app>.azurewebsites.net/api/anomaly
Content-Type: application/json
X-API-Key: <api-key>

{
  "timestamp": "2026-05-18T12:45:30Z",
  "hostname": "edge-server-01",
  "metrics": {
    "cpu_percent": 95.2,
    "memory_percent": 87.5,
    "disk_io_read_mb": 150.3,
    "network_bytes_sent": 1024000
  },
  "anomaly_score": 0.92
}
```

## Database Schema

### edge_hosts Table
Tracks server metadata and connectivity status

### system_metrics Table
High-frequency time-series data with optimized indexes

See [database/schema.sql](database/schema.sql) for complete DDL.

## Monitoring & Observability

- **Edge Logs:** `${EDGE_LOG_DIR}/edge_detector.log`
- **Azure Application Insights:** Connected via Azure Function integration
- **Dashboard:** Real-time UI metrics and historical trending
- **Health Checks:** Systemd watchdog on edge service

## Network Resilience

When Azure is unreachable:
1. Edge service buffers anomalies to local SQLite (max 1000 records)
2. Automatic retry with exponential backoff (5s, 10s, 20s...)
3. Once connectivity restored, buffered events sync to cloud
4. Dashboard shows local heartbeat continuously (no cloud dependency)

## Security Best Practices

✅ API Keys stored in Azure Key Vault (not in code)  
✅ HTTPS-only communication between tiers  
✅ PostgreSQL connection pooling with pgBouncer  
✅ Input validation on all cloud ingestion  
✅ Network isolation via Azure NSGs  
✅ Systemd service runs as unprivileged user  
✅ Encrypted storage for sensitive configs  

See [SECURITY.md](architecture/SECURITY.md) for detailed security model.

## Performance Metrics

- **Edge Detection Latency:** <500ms (Isolation Forest inference)
- **Cloud Ingestion:** <2s (end-to-end from detection to DB write)
- **Dashboard Refresh:** <1s (WebSocket real-time)
- **DB Query Performance:** <100ms (with BRIN indexes on ts column)

## Troubleshooting

### Edge Service Not Starting
```bash
sudo journalctl -u edge-detector.service -n 50
```

### Azure Function Connection Issues
```bash
# Test connectivity
curl -X POST <function_url> \
  -H "X-API-Key: <key>" \
  -d @test_payload.json
```

### PostgreSQL Connection Pool Exhaustion
```sql
SELECT count(*) FROM pg_stat_activity WHERE datname = 'anomaly_detector';
```

## Contributing

1. Create feature branch: `git checkout -b feature/enhancement`
2. Commit changes: `git commit -am 'Add feature'`
3. Push to branch: `git push origin feature/enhancement`
4. Open Pull Request with test coverage

## License

MIT License - See LICENSE file

## Support

For issues, questions, or contributions:
- 📧 Create an issue on GitHub
- 📚 See [ARCHITECTURE.md](architecture/ARCHITECTURE.md) for design decisions
- 🚀 See [DEPLOYMENT.md](architecture/DEPLOYMENT.md) for production setup

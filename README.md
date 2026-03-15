# Sequora Deployment Guide

> Deploy the entire Sequora DEX stack with one command on a single cloud VM.

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [VM Requirements](#vm-requirements)
3. [Quick Start](#quick-start)
4. [Detailed Setup](#detailed-setup)
5. [Service Details](#service-details)
6. [Verification](#verification)
7. [Operations Guide](#operations-guide)
8. [Monitoring & Logging](#monitoring--logging)
9. [Troubleshooting](#troubleshooting)

---

## Architecture Overview

```
Internet → nginx :80 → / (frontend)    → sequora-web
                      → /api/*  (REST)  → sequora-engine :3000
                      → /ws (WebSocket) → sequora-engine :3000

Internal:
  sequora-engine ──gRPC──→ sequora-prover :50051
  sequora-prover ──HTTP──→ onchain-verifier :3001 ──→ BaseSepolia
  market-maker   ──HTTP──→ sequora-engine :3000
```

**Data flow:** User trade → engine → batch → STARK proof → SNARK proof → on-chain verification → settlement

---

## VM Requirements

### Recommended (GCP)

| Instance | vCPUs | RAM | Storage | Cost/mo |
|----------|-------|-----|---------|---------|
| **`e2-standard-8`** | 8 | 32 GB | 100 GB SSD | ~$195 |
| `e2-highmem-4` (budget) | 4 | 32 GB | 100 GB SSD | ~$135 |
| `e2-standard-4` (minimum) | 4 | 16 GB | 80 GB SSD | ~$97 |

> **Tip:** Use Spot VMs for ~60-70% discount. `restart: unless-stopped` auto-recovers containers after preemption.

### Software
- Docker Engine 24+
- Docker Compose v2+
- Git

---

## Quick Start

```bash
# 1. Clone the repos (all in one parent directory)
mkdir sequora && cd sequora
git clone <engine-repo>     sequora-engine
git clone <prover-repo>     sequora-prover
git clone <verifier-repo>   onchain-verifier
git clone <market-maker-repo> sequora-market-maker
git clone <web-repo>        sequora-web
git clone <deployment-repo> sequora-deployment

# 2. Configure environment
cd sequora-deployment
cp .env.example .env
vim .env   # Fill in private keys and contract addresses

# 3. Build and launch everything
docker compose up --build -d

# 4. Verify
docker compose ps
curl http://localhost/api/health
```

---

## Detailed Setup

### 1. Provision the VM

```bash
# GCP example
gcloud compute instances create sequora-testnet \
    --machine-type=e2-standard-8 \
    --zone=us-central1-a \
    --boot-disk-size=100GB \
    --boot-disk-type=pd-ssd \
    --image-family=debian-12 \
    --image-project=debian-cloud \
    --tags=http-server,https-server
```

### 2. Install Docker

```bash
# Install Docker Engine
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker

# Verify
docker --version
docker compose version
```

### 3. Clone Repositories

```bash
mkdir -p ~/sequora && cd ~/sequora

# Clone all repos into the same parent directory
git clone <your-engine-url>        sequora-engine
git clone <your-prover-url>        sequora-prover
git clone <your-verifier-url>      onchain-verifier
git clone <your-market-maker-url>  sequora-market-maker
git clone <your-web-url>           sequora-web

# The sequora-deployment folder is already committed alongside the repos
# or clone separately:
#   git clone <deployment-repo> sequora-deployment
```

The final directory structure should look like:
```
~/sequora/
├── sequora-engine/
├── sequora-prover/
├── onchain-verifier/
├── sequora-market-maker/
├── sequora-web/
└── sequora-deployment/       ← run docker compose from here
    ├── docker-compose.yml
    ├── .env.example
    ├── .env                  ← created by you (not in git)
    ├── nginx/
    │   └── nginx.conf
    ├── market-maker-config.toml
    └── volumes/
        └── state-db/         ← SQLite state.db lives here
```

### 4. Configure Environment

```bash
cd ~/sequora/sequora-deployment
cp .env.example .env
```

Edit `.env` with your actual values:

```ini
# Required: Engine settlement
SETTLEMENT_PRIVATE_KEY=<your-deployer-private-key>

# Required: Onchain verifier
SEQUENCER_PRIVATE_KEY=<your-sequencer-private-key>
STRATOS_STATE_CONTRACT=<deployed-contract-address>
NETWORK_PRIVATE_KEY=<succinct-network-key>

# Optional: Celestia (if enabled in config.toml)
CELESTIA_RPC_URL=wss://...
CELESTIA_AUTH_TOKEN=...

# Optional: Demo user keys
USER1_PVT_KEY=...
USER2_PVT_KEY=...
USER3_PVT_KEY=...
DEPLOYER_PVT_KEY=...
```

### 5. Configure Engine (if needed)

The engine's `config.toml` is mounted from `../sequora-engine/config.toml`. Key settings to verify:

```toml
[prover]
endpoint = "http://sequora-prover:50051"   # Set automatically by docker-compose env
enabled = true

[settlement]
enabled = true
state_contract = "0x..."   # Must match your deployed contract
```

> **Note:** The `PROVER_ENDPOINT` environment variable in docker-compose overrides the config.toml value.

### 6. Build and Launch

```bash
cd ~/sequora/sequora-deployment

# First build (takes 20-30+ minutes for Rust services)
docker compose up --build -d

# Watch build progress
docker compose logs -f --tail=50

# Subsequent deploys (rebuilds only changed layers)
docker compose up --build -d
```

---

## Service Details

| Service | Port | Protocol | Health Check | Notes |
|---------|------|----------|-------------|-------|
| **nginx** | 80 (public) | HTTP | `wget /` | Public entrypoint |
| **sequora-engine** | 3000 (internal) | HTTP/WS | `curl /health` | State in `volumes/state-db/` |
| **sequora-prover** | 50051 (internal) | gRPC | TCP probe | Memory: 8-16 GB |
| **onchain-verifier** | 3001 (internal) | HTTP | `curl /health` | Receives from prover |
| **sequora-web** | 80 (internal) | HTTP | `wget /` | Static Vite build |
| **sequora-market-maker** | — | — | — | Outbound HTTP only |

### Startup Order

1. `sequora-engine` + `sequora-prover` + `sequora-web` — start independently
2. `nginx` — starts after `sequora-web` and `sequora-engine` are healthy
3. `sequora-market-maker` — starts after `sequora-engine` is healthy
4. `onchain-verifier` — starts independently, receives proofs when prover sends them

---

## Verification

### Check all containers are running

```bash
docker compose ps
```

Expected output: all services `Up (healthy)`.

### Check individual services

```bash
# Engine health
curl http://localhost/api/health

# Frontend loads
curl -I http://localhost/

# WebSocket upgrade
curl -H "Upgrade: websocket" -H "Connection: upgrade" http://localhost/ws

# Prover TCP
docker compose exec sequora-prover bash -c 'echo > /dev/tcp/localhost/50051 && echo OK'

# Verifier health
docker compose exec onchain-verifier curl -s http://localhost:3001/health

# Market maker logs (should show order placement)
docker compose logs sequora-market-maker --tail=20
```

### Verify state persistence

```bash
# Check state.db exists
ls -la volumes/state-db/

# Restart engine and verify state survives
docker compose restart sequora-engine
sleep 10
curl http://localhost/api/health
ls -la volumes/state-db/state.db  # Should still exist
```

---

## Operations Guide

### Common Commands

```bash
# Start all services
docker compose up -d

# Stop all services (preserves volumes)
docker compose down

# Restart a specific service
docker compose restart sequora-engine

# Rebuild and restart a specific service
docker compose up --build -d sequora-engine

# Pull latest code and redeploy
cd ../sequora-engine && git pull && cd ../sequora-deployment
docker compose up --build -d sequora-engine

# View resource usage
docker stats

# Shell into a container
docker compose exec sequora-engine bash
```

### Updating Services

```bash
# Update engine
cd ../sequora-engine && git pull
cd ../sequora-deployment && docker compose up --build -d sequora-engine

# Update all
for dir in sequora-engine sequora-prover onchain-verifier sequora-market-maker sequora-web; do
  cd ../$dir && git pull
done
cd ../sequora-deployment && docker compose up --build -d
```

---

## Monitoring & Logging

### Log Viewing

```bash
# Tail all service logs
docker compose logs -f

# Tail specific service
docker compose logs -f sequora-engine

# Last 100 lines from engine
docker compose logs --tail=100 sequora-engine

# Follow the full pipeline (all backend services)
docker compose logs -f sequora-engine sequora-prover onchain-verifier
```

### Log Configuration

All services use JSON log driver with rotation:
- **Max size:** 100 MB per file (50 MB for lighter services)
- **Max files:** 5 (3 for lighter services)
- **Location:** `/var/lib/docker/containers/<id>/<id>-json.log`

### Monitoring Suggestions

1. **Prometheus + Grafana** — Add a Prometheus scraper for container metrics
2. **cAdvisor** — Container resource monitoring (`docker run google/cadvisor`)
3. **Uptime monitoring** — Monitor `http://<vm-ip>/api/health` externally
4. **Disk alerts** — Set up alerts when disk usage exceeds 80%
5. **Log aggregation** — Consider Loki for centralized log search

### Quick health monitoring script

```bash
#!/bin/bash
# save as monitor.sh, run via cron every 5 minutes
HEALTH=$(curl -sf http://localhost/api/health | grep -c '"status":"ok"')
if [ "$HEALTH" != "1" ]; then
    echo "$(date): Engine health check failed!" >> /var/log/sequora-monitor.log
    docker compose -f ~/sequora/sequora-deployment/docker-compose.yml restart sequora-engine
fi
```

---

## Troubleshooting

### Container won't start

```bash
# Check build logs
docker compose logs <service-name>

# Check why a container exited
docker inspect <container-name> --format='{{.State.ExitCode}} {{.State.Error}}'
```

### Engine can't reach prover

```bash
# Verify both are on the same network
docker network inspect sequora-deployment_sequora-net

# Test connectivity from engine
docker compose exec sequora-engine curl -v http://sequora-prover:50051
```

### State.db corruption

```bash
# Stop engine
docker compose stop sequora-engine

# Backup current state
cp volumes/state-db/state.db volumes/state-db/state.db.bak

# Restart
docker compose start sequora-engine
```

### Build failures

```bash
# Clean Docker build cache if builds are failing
docker builder prune -f

# Rebuild from scratch (no cache)
docker compose build --no-cache <service-name>
```

### Out of disk space

```bash
# Clean unused Docker resources
docker system prune -a --volumes

# Check disk usage
df -h
docker system df
```

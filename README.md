# Infrastructure Monitoring

Prometheus + Grafana observability stack with Node Exporter and AlertManager — monitors the Migration Arc app with Slack and email alerts, deployable locally and on AWS.

---

## Overview

This project builds a production-style monitoring layer that sits on top of the [Migration Arc](https://github.com/imrajankumar95/the-migration-arc) deployment. It collects system and application metrics, visualizes them in Grafana dashboards, and fires alerts through Slack and email when thresholds are breached.

The same Docker Compose stack runs locally and on an AWS cloud VM — giving real parity between dev and production monitoring environments.

---

## Architecture

```
                    ┌─────────────────────────────────┐
                    │         Target Systems           │
                    │  Migration Arc App (Docker/ECS)  │
                    │  AWS EC2 / Local VM              │
                    └────────────┬────────────────────┘
                                 │ metrics scrape
                    ┌────────────▼────────────────────┐
                    │         Node Exporter            │
                    │   (host-level metrics agent)     │
                    └────────────┬────────────────────┘
                                 │
                    ┌────────────▼────────────────────┐
                    │           Prometheus             │
                    │   (metrics collection + TSDB)    │
                    └──────┬─────────────┬────────────┘
                           │             │
              ┌────────────▼──┐    ┌─────▼──────────────┐
              │    Grafana    │    │   AlertManager       │
              │  (dashboards) │    │  (alert routing)     │
              └───────────────┘    └──────┬──────────────┘
                                          │
                              ┌───────────▼──────────┐
                              │  Slack + Email Alerts │
                              └──────────────────────┘
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Prometheus | Metrics collection and time-series storage |
| Grafana | Dashboard visualization |
| Node Exporter | Host-level metrics (CPU, memory, disk, network) |
| AlertManager | Alert routing and deduplication |
| Docker Compose | Local and cloud deployment orchestration |
| AWS EC2 | Cloud VM for production monitoring deployment |
| Slack | Real-time alert notifications |
| Email (SMTP) | Alert fallback and escalation |

---

## Features

- **System metrics** — CPU, memory, disk I/O, network throughput via Node Exporter
- **Pre-built Grafana dashboards** — visualize Migration Arc app health at a glance
- **AlertManager rules** — fire alerts when CPU > 80%, memory > 90%, or service goes down
- **Slack integration** — real-time alert messages to a dedicated ops channel
- **Email fallback** — SMTP alerts for escalation or offline notification
- **Cloud-ready** — same Docker Compose stack deploys to AWS EC2 with no changes

---

## Repository Structure

```
infrastructure-monitoring/
├── docker-compose.yml           # Full stack definition
├── prometheus/
│   ├── prometheus.yml           # Scrape configs and targets
│   └── alert-rules.yml          # AlertManager rule definitions
├── alertmanager/
│   └── alertmanager.yml         # Routing: Slack + email config
├── grafana/
│   ├── provisioning/
│   │   └── dashboards/          # Auto-provisioned dashboards
│   └── dashboards/
│       └── migration-arc.json   # Main app dashboard
└── scripts/
    └── deploy-aws.sh            # Push stack to AWS EC2
```

---

## Prerequisites

- [Docker](https://www.docker.com/) + [Docker Compose](https://docs.docker.com/compose/)
- Slack workspace with an incoming webhook URL
- SMTP credentials for email alerts (Gmail app password works)
- AWS EC2 instance (for cloud deployment)

---

## Quick Start

### Local Setup
```bash
# Clone the repo
git clone https://github.com/imrajankumar95/infrastructure-monitoring.git
cd infrastructure-monitoring

# Add your Slack webhook and SMTP credentials
cp alertmanager/alertmanager.example.yml alertmanager/alertmanager.yml
# Edit alertmanager.yml with your Slack webhook URL and email config

# Start the full stack
docker compose up -d

# Access Grafana at http://localhost:3000 (admin / admin)
# Access Prometheus at http://localhost:9090
# Access AlertManager at http://localhost:9093
```

### Deploy to AWS EC2
```bash
# SSH into your EC2 instance and run
bash scripts/deploy-aws.sh

# Or manually copy and run
scp -r . ec2-user@<your-ec2-ip>:~/infrastructure-monitoring
ssh ec2-user@<your-ec2-ip> "cd infrastructure-monitoring && docker compose up -d"
```

---

## Alert Rules

| Alert | Condition | Severity |
|---|---|---|
| HighCPUUsage | CPU > 80% for 5 min | Warning |
| CriticalCPUUsage | CPU > 95% for 2 min | Critical |
| HighMemoryUsage | Memory > 90% for 5 min | Warning |
| ServiceDown | Target unreachable for 1 min | Critical |
| DiskSpaceLow | Disk > 85% used | Warning |

---

## Related Projects

- **[the-migration-arc](https://github.com/imrajankumar95/the-migration-arc)** — The app this monitoring stack observes: Docker → AWS ECR → ECS → EKS pipeline provisioned with Terraform.

---

## Status

| Component | Status |
|---|---|
| Prometheus + Node Exporter | ✅ Running locally |
| Grafana dashboards | 🔄 In Progress |
| AlertManager (Slack) | 🔄 In Progress |
| AlertManager (Email) | 🔄 In Progress |
| AWS EC2 cloud deployment | 🔄 In Progress |

# DevOps FastAPI Home Lab

[![CI/CD](https://github.com/DerbSwag/Devops-fastapi-lab/actions/workflows/docker.yml/badge.svg)](https://github.com/DerbSwag/Devops-fastapi-lab/actions/workflows/docker.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Application delivery lab for FastAPI, Docker, Kubernetes, Helm, GitHub Actions, GitOps, monitoring, and incident documentation.

This repository is designed as a learning and portfolio project. It shows the application side of a DevOps workflow: build an API, containerize it, test it, publish an image, deploy it to Kubernetes, observe it, and document operational behavior.

## Home Lab Scope

This project is a personal DevOps home lab designed to simulate real production workflows in a controlled environment. Some defaults are intentionally simplified for learning, demos, and local infrastructure constraints:

- Demo/local values may use lab-only domains such as `fastapi.local`.
- Some manifests include placeholder or demo credentials for reproducible exercises.
- Local Docker Compose deployments may use the `latest` image tag for convenience.
- TLS, ingress, alerting, and secret management examples are intended to show implementation patterns, not turnkey production policy.

For production use, replace lab shortcuts with hardened controls such as external secret management, immutable image tags, policy enforcement, stricter CI gates, and environment-specific security baselines.

---

## Portfolio Highlights

- Built a full CI/CD path from GitHub Actions to GHCR and local/home-lab deployment.
- Deployed FastAPI to Kubernetes with Helm and GitOps workflows.
- Practiced progressive Kubernetes operations: ingress, HPA, StatefulSet, RBAC, TLS, service mesh, policy, backup, and chaos engineering topics.
- Integrated observability with Prometheus, Grafana, Loki, Alertmanager, Discord/Lark notifications, and dashboard evidence.
- Documented operational learning through runbooks, incident notes, screenshots, and a level-based roadmap.

---

## Quick Start

```bash
git clone https://github.com/DerbSwag/Devops-fastapi-lab.git
cd Devops-fastapi-lab
cp .env.example .env
docker compose -f compose/app.yml up -d
```

For full Kubernetes deployment, see [docs/getting-started.md](docs/getting-started.md).

---

## What This Lab Demonstrates

- FastAPI application development and health endpoints.
- Docker image build and Docker Compose runtime.
- GitHub Actions CI/CD with GHCR image publishing.
- Container vulnerability scanning with Trivy.
- Kubernetes manifests, Services, Ingress, probes, and HPA.
- Helm chart packaging for repeatable deployments.
- Argo CD GitOps sync and self-healing workflow.
- Prometheus, Grafana, Loki, and Alertmanager observability.
- Backup notes, incident docs, and progressive learning levels.

---

## Key Results

| Metric | Value |
| --- | --- |
| Kubernetes levels completed | 8 / 8 |
| HPA auto-scaling verified | 1 to 6 pods under CPU load |
| GitOps | Argo CD auto-sync and self-heal |
| CI/CD pipeline | Push to build to GHCR to deploy |
| Observability | Prometheus, Grafana, Loki, Alertmanager |
| Environments | Local Docker lab and k3s Kubernetes lab |

---

## Architecture

```mermaid
graph LR
    Dev[Developer] --> GHA[GitHub Actions CI]
    GHA --> GHCR[GHCR Registry]
    GHCR --> ArgoCD[Argo CD GitOps]
    ArgoCD --> K8s[Kubernetes Pods]
    K8s --> FastAPI[FastAPI App]
    FastAPI --> Prometheus[Prometheus]
    Prometheus --> Grafana[Grafana]
    Prometheus --> Alertmanager[Alertmanager]
    FastAPI --> Loki[Loki Logs]
    Loki --> Grafana
```

CI/CD flow:

```text
git push
  -> GitHub Actions
  -> build Docker image
  -> push to GHCR
  -> Argo CD reconciles Kubernetes
  -> rolling update completes
```

Observability flow:

```text
Application metrics -> Prometheus -> Grafana dashboards
Application logs    -> Loki       -> Grafana log search
Alerts              -> Alertmanager / webhook receiver
```

---

## Tech Stack

| Category | Tools |
| --- | --- |
| Application | FastAPI, Python |
| Containers | Docker, Docker Compose, GHCR |
| CI/CD | GitHub Actions |
| Orchestration | Kubernetes, k3s, Helm |
| GitOps | Argo CD |
| Networking | Nginx Ingress Controller, cert-manager, Traefik |
| Observability | Prometheus, Grafana, Loki, Alertmanager, Node Exporter, cAdvisor |

---

## Learning Roadmap

| Level | Topic | Highlights |
| --- | --- | --- |
| 1 | Docker and CI/CD | Containerization, GitHub Actions, GHCR |
| 2 | Kubernetes and Helm | k3s cluster, Helm chart, ConfigMap, Secret |
| 3 | GitOps and Monitoring | Argo CD auto-sync, Prometheus stack, alert routing |
| 4 | Advanced Kubernetes | Ingress, NetworkPolicy, HPA |
| 5 | StatefulSet and RBAC | PostgreSQL StatefulSet, RBAC, multi-env Helm |
| 6 | TLS | cert-manager, self-signed ClusterIssuer, HTTPS |
| 7 | Stress Testing | HPA verified under CPU load |
| 8 | Logging | Loki, Promtail, Grafana log search |

Detailed level-by-level walkthrough: [docs/roadmap.md](docs/roadmap.md)

---

## Project Structure

```text
.
|-- app/                    # FastAPI application
|-- compose/                # Docker Compose files
|-- docker/                 # Dockerfile
|-- helm/fastapi/           # Helm chart
|-- k8s/                    # Kubernetes manifests by level
|-- monitoring/             # Prometheus, Grafana, Alertmanager configs
|-- nginx/                  # Reverse proxy config
|-- scripts/                # Setup and deploy scripts
|-- tests/                  # Application tests
`-- .github/workflows/      # CI/CD pipelines
```

---

## Service URLs

| Service | URL |
| --- | --- |
| FastAPI with Docker | `http://localhost:8000` |
| FastAPI through Kubernetes Ingress | `http://fastapi.local:30080` |
| Prometheus | `http://localhost:9090` |
| Grafana | `http://localhost:3000` |
| Alertmanager | `http://localhost:9093` |
| Argo CD | `https://<VM_IP>:8888` |

These URLs are for local lab use only. Do not expose them without proper authentication and network controls.

---

## Monitoring & Alerting

| Alert | Condition | Severity |
| --- | --- | --- |
| HighCPUUsage | CPU over threshold | warning |
| HighMemoryUsage | memory over threshold | warning |
| DiskSpaceLow | disk usage over threshold | critical |
| InstanceDown | service unavailable | critical |
| ContainerHighCPU | container CPU over threshold | warning |

Webhook integrations use environment variables such as `DISCORD_WEBHOOK_URL`. Real webhook URLs are not committed.

---

## Screenshots

| Argo CD GitOps | Grafana Dashboard |
| --- | --- |
| ![ArgoCD](docs/screenshots/argocd-sync.png) | ![Grafana](docs/screenshots/grafana-cluster-dashboard.png) |

| Discord Alert | HPA Auto-scaling |
| --- | --- |
| ![Discord](docs/screenshots/discord-alert.png) | ![HPA](docs/screenshots/hpa-scaling.png) |

| Zabbix Monitoring | Proxmox Cluster |
| --- | --- |
| ![Zabbix](docs/screenshots/zabbix-dashboard.png) | ![Proxmox](docs/screenshots/proxmox-cluster.png) |

| Alertmanager to Lark |
| --- |
| ![Lark Alert](docs/screenshots/lark-alertmanager.png) |

---

## Documentation

| Doc | Description |
| --- | --- |
| [Getting Started](docs/getting-started.md) | Docker and Kubernetes setup guide |
| [Learning Roadmap](docs/roadmap.md) | Detailed level-by-level walkthrough |
| [Runbook](RUNBOOK.md) | Operational troubleshooting notes |
| [Incidents](INCIDENTS.md) | Public-safe incident summaries |

---

## Security Notes

- Secrets are loaded from environment variables, CI/CD secrets, or local override files.
- Kubernetes secret templates use placeholders only.
- Real secret files, real `.env` files, and local override values are excluded through `.gitignore`.
- This repo is for lab and portfolio use, not direct production deployment.

> Note: values committed for lab reproducibility must be treated as demo-only. Do not store real production credentials in Git.

---

## Production Hardening Checklist

Use this checklist when promoting the lab patterns toward a real production environment.

### Secrets & Configuration

- [ ] Replace demo secrets with External Secrets Operator, SOPS, SealedSecrets, Vault, or a cloud secret manager.
- [ ] Remove all real credentials from Git history and rotate anything that was ever committed.
- [ ] Split default, development, staging, and production values clearly.
- [ ] Validate required environment variables at application startup.

### CI/CD & Supply Chain

- [ ] Run unit tests and lint checks before building container images.
- [ ] Fail the pipeline on critical/high vulnerability findings where appropriate.
- [ ] Deploy immutable image tags or digests instead of relying on `latest`.
- [ ] Generate SBOMs and keep image scan results as build artifacts.
- [ ] Add branch/environment protection for production deployments.

### Container & Kubernetes Runtime

- [ ] Run containers as non-root users.
- [ ] Set `runAsNonRoot`, `allowPrivilegeEscalation: false`, dropped Linux capabilities, and read-only root filesystems where possible.
- [ ] Add NetworkPolicies for application, database, ingress, and monitoring traffic.
- [ ] Add PodDisruptionBudgets for workloads that need high availability.
- [ ] Move HPA configuration into Helm values for consistent environment promotion.

### Observability & Reliability

- [ ] Expose application metrics and scrape them with Prometheus.
- [ ] Alert on user-impacting symptoms such as 5xx rate, latency, readiness failures, and unavailable replicas.
- [ ] Define basic SLOs for availability and latency.
- [ ] Add dashboard panels for request rate, error rate, latency, pod restarts, and DB connectivity.
- [ ] Keep runbooks linked from alerts.

### Backup, Recovery & Operations

- [ ] Test restore procedures for stateful services, not only backup creation.
- [ ] Document rollback steps for Docker Compose, Helm, and ArgoCD paths.
- [ ] Add disaster-recovery notes for node loss, registry outage, and database failure.
- [ ] Periodically review resource requests, limits, and capacity headroom.

---

## License

MIT


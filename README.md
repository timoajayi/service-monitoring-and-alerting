# Service Monitoring and Alerting

This repository shows how to monitor a small machine learning service after it has been deployed. It starts with a FastAPI spam classification API, then shows how to expose service metrics, scrape them with Prometheus, visualize them in Grafana, and reason about basic alerts.

The goal is not to train a new model, but to understand the operational layer around a served model: uptime, request volume, latency, dashboards, and alerts.

## Learning Path

- [01 - Create the API](01-create-an-api.md): Inspect the FastAPI service, prediction route, health route, Dockerfile, and Prometheus instrumentation.
- [02 - Set up Prometheus](02-set-up-prometheus.md): Configure scrape targets and a starter `InstanceDown` alert.
- [03 - Set up Grafana](03-set-up-grafana.md): Provision the Prometheus data source and a dashboard from files.
- [04 - Run the stack with Docker Compose](04-docker-compose.md): Start the local stack, generate traffic, inspect metrics and test the alert path.
- [05 - Observability experiments](05-observability-experiments.md): Run small experiments that connect traffic, failures, PromQL queries, dashboards and alert behavior.

## Architecture

```mermaid
flowchart LR
    learner["Your browser<br>or curl"] -->|"HTTP requests"| api["FastAPI model service<br/>localhost:8080"]
    api -->|"loads at startup"| model["model.bin<br>pre-trained classifier"]
    prometheus["Prometheus<br>localhost:9090"] -->|"scrapes /metrics"| api
    grafana["Grafana<br>localhost:3000"] -->|"queries PromQL"| prometheus
```

The lesson focuses on service observability. Prometheus and Grafana can show whether the API is reachable, receiving traffic, and responding quickly; they do not measure classifier quality unless you add model-specific metrics later.

## Code and Config

- [service/main.py](service/main.py): FastAPI spam classification service.
- [service/model.bin](service/model.bin): Pre-trained spam classification model used by the API.
- [service/Dockerfile](service/Dockerfile): Container image for the model service.
- [service/requirements.txt](service/requirements.txt): Python dependencies for the model service.
- [prometheus/prometheus.yaml](prometheus/prometheus.yaml): Prometheus scrape configuration.
- [prometheus/alert.yaml](prometheus/alert.yaml): Starter alert rule.
- [grafana/dashboards/service-dashboard.json](grafana/dashboards/service-dashboard.json): Provisioned Grafana dashboard.
- [docker-compose.yaml](docker-compose.yaml): Local stack with the model service, Prometheus and Grafana.

## Local Stack

The Docker Compose stack exposes three local services:

| Service | URL | Purpose |
| --- | --- | --- |
| Model service | <http://localhost:8080> | Serves predictions and `/metrics`. |
| Prometheus | <http://localhost:9090> | Scrapes metrics and evaluates alerts. |
| Grafana | <http://localhost:3000> | Visualizes metrics in a dashboard. |

## Mermaid Diagrams

This repository contains Mermaid diagrams. If you want them to render in VS Code, we recommend installing the `Markdown Preview Mermaid Support` extension:

- [Install in VS Code](vscode:extension/bierner.markdown-mermaid)
- [View on Marketplace](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)

## Environment

Please make sure you **use this repository as a template**.

The main tutorial runs through Docker Compose, with the model service Docker image using Python 3.11.13. If you want to run the FastAPI service locally outside Docker, create a fresh virtual environment and install the service dependencies using the following commands:

### **`macOS`**

```bash
pyenv local 3.11.13
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r service/requirements.txt
```

### **`Windows`**

For `Git Bash` CLI:

```bash
pyenv local 3.11.13
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install -r service/requirements.txt
```

For `PowerShell` CLI:

```powershell
pyenv local 3.11.13
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r service\requirements.txt
```

The [service/requirements.txt](service/requirements.txt) file contains the Python libraries needed to run the FastAPI model service locally.

## Setup

You will need **Docker Desktop** installed and running on your machine. If you do not have it installed, please follow the [installation instructions](https://docs.docker.com/get-docker/).

## Learning Objectives

By the end of this repository, you should be able to:

- Serve a pre-trained text classification model with FastAPI.
- Expose request and latency metrics for Prometheus.
- Configure Prometheus scrape targets and a starter alert rule.
- Provision a Grafana data source and dashboard from files.
- Read basic uptime, request-count and response-time signals.
- Run small observability experiments and explain what each signal means.
- Explain the difference between service-level metrics and model-quality metrics.

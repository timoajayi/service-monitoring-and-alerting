# Set Up Prometheus

Prometheus is the monitoring service in this tutorial. It repeatedly calls metrics endpoints, stores the resulting time series and evaluates alert rules against those metrics.

In this repository, Prometheus scrapes two targets:

- itself, so you can see Prometheus uptime metrics;
- the FastAPI model service, so you can monitor API traffic and latency.

## Scrape lifecycle

```mermaid
sequenceDiagram
    participant P as Prometheus
    participant A as FastAPI service
    participant R as Rule evaluator
    participant G as Grafana

    P->>A: GET /metrics every 30s
    A-->>P: Request counters and latency histograms
    P->>R: Evaluate alert rules
    G->>P: Query PromQL for dashboard panels
```

## Configuration file

The Prometheus configuration lives in [prometheus/prometheus.yaml](prometheus/prometheus.yaml):

```yaml
global:
  scrape_interval: 30s
  scrape_timeout: 10s

rule_files:
  - alert.yaml

scrape_configs:
  - job_name: services
    metrics_path: /metrics
    static_configs:
      - targets:
          - "prometheus:9090"
          - "model-service:8080"
```

The target names come from Docker Compose service names. Inside the Compose network, Prometheus can reach `model-service:8080` even though your browser reaches the same API through `localhost:8080`.

## What each section does

| Section | Role |
| --- | --- |
| `global.scrape_interval` | How often Prometheus scrapes each target. |
| `global.scrape_timeout` | How long Prometheus waits before marking a scrape as failed. |
| `rule_files` | Alert rule files to load. |
| `scrape_configs` | The list of metric endpoints Prometheus should collect from. |

## Starter alert

The alert rule in [prometheus/alert.yaml](prometheus/alert.yaml) is intentionally simple:

```yaml
groups:
  - name: service-health
    rules:
      - alert: InstanceDown
        expr: up{job="services"} < 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "{{ $labels.instance }} is down"
          description: "Prometheus has been unable to scrape {{ $labels.instance }} for 5 minutes."
```

The `up` metric is `1` when Prometheus successfully scrapes a target and `0` when it cannot. This alert fires when a service in the `services` job stays down for five minutes. The label and annotations make the alert easier to read in alert views and notifications.

## Try it

Once the stack is running, open Prometheus at <http://localhost:9090> and query:

```promql
up{job="services"}
```

If you just started the stack, wait about 30 seconds before checking target health. Prometheus only updates these values after a scrape.

You should see one series for Prometheus and one for the model service. Then generate API traffic and query:

```promql
increase(http_requests_total[1m])
```

That query should increase after you call the FastAPI endpoint.

The HTTP metrics come from the FastAPI instrumentation layer. They answer service questions such as "Is the API receiving traffic?" and "Are requests slow?". They do not answer model-quality questions such as "Is spam recall dropping?" without additional custom model metrics.

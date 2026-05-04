# Run the Stack with Docker Compose

This step runs the model service, Prometheus and Grafana together on one local Docker network.

```mermaid
flowchart TB
    subgraph compose["Docker Compose network"]
        api["model-service:8080"]
        prom["prometheus:9090"]
        graf["grafana:3000"]
        prom -->|"scrapes /metrics"| api
        graf -->|"queries Prometheus"| prom
    end

    learner["Browser or curl<br>on localhost"] --> api
    learner --> prom
    learner --> graf
```

## Compose file

The root [docker-compose.yaml](docker-compose.yaml) defines the three services:

```yaml
services:
  model-service:
    build:
      context: service
      dockerfile: Dockerfile
    ports:
      - 8080:8080

  prometheus:
    image: prom/prometheus:v3.7.3
    ports:
      - 9090:9090
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    command: --web.enable-lifecycle --config.file=/etc/prometheus/prometheus.yaml

  grafana:
    image: grafana/grafana:13.0.1
    ports:
      - 3000:3000
    restart: unless-stopped
    environment:
      GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
      GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES: "false"
      GF_PLUGINS_PREINSTALL_DISABLED: "true"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning
      - ./grafana/dashboards:/etc/grafana/dashboards
      - grafana-data:/var/lib/grafana

volumes:
  prometheus-data:
  grafana-data:
```

## Start the services

From the repository root, run:

```bash
docker compose up --build
```

If your Docker installation uses the older command name, run:

```bash
docker-compose up --build
```

The Prometheus and Grafana image tags are pinned so the tutorial remains reproducible.

The model service image is built locally from [service/Dockerfile](service/Dockerfile). It also includes a Docker healthcheck. After startup, `docker compose ps` should show the service as `healthy`.

Open the services:

| Service | URL |
| --- | --- |
| Model service | <http://localhost:8080> |
| Prometheus | <http://localhost:9090> |
| Grafana | <http://localhost:3000> |

Grafana credentials:

- Username: `admin`
- Password: `admin`

## Generate traffic

Prometheus and Grafana become more useful after the API has traffic:

```bash
curl "http://localhost:8080/health"
curl "http://localhost:8080/spam_detection_path/free%20prize%20now"
curl "http://localhost:8080/spam_detection_path/meeting%20at%20ten"
curl "http://localhost:8080/spam_detection_path/claim%20your%20reward"
```

Then open the Grafana dashboard and watch the request-count and response-time panels.

You can also check the same signals from the command line:

```bash
sleep 35
curl "http://localhost:9090/api/v1/query?query=up%7Bjob%3D%22services%22%7D"
curl "http://localhost:3000/api/health"
```

The short wait gives Prometheus one scrape interval to discover both configured targets.

## Test the alert

To test the `InstanceDown` alert, stop only the model service:

```bash
docker compose stop model-service
```

Prometheus should eventually mark `model-service:8080` as down. The alert rule uses `for: 5m`, so it will not fire immediately.

The Prometheus alert rule can also be inspected in the UI:

- In Prometheus, open **Alerts** to see whether `InstanceDown` is inactive, pending or firing.
- In Grafana, use the **Alerting** pages to inspect alert state after Grafana has queried Prometheus.

Start the service again with:

```bash
docker compose start model-service
```

Then confirm the health endpoint responds again:

```bash
curl "http://localhost:8080/health"
```

## Stop everything

```bash
docker compose down
```

Add `-v` if you also want to remove the named Prometheus and Grafana volumes:

```bash
docker compose down -v
```

## Conclusion

You have served a machine learning model, exposed API metrics, scraped them with Prometheus, and visualized them with Grafana. This is the foundation for production monitoring: first make the service observable, then turn the most important signals into dashboards and alerts.

Continue with [05 - Observability Experiments](05-observability-experiments.md) to practice reading those signals during traffic and failure scenarios.

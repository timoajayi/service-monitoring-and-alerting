# Set Up Grafana

Grafana is the dashboard layer for this tutorial. Prometheus stores the metrics; Grafana makes them easier to inspect, compare and share.

The repository provisions Grafana from files so you can start with a working dashboard instead of clicking through a long manual setup.

## Dashboard provisioning flow

```mermaid
flowchart LR
    compose["Docker Compose<br>mounts repo files"] --> datasource["Data source provisioning<br>prometheus_ds.yaml"]
    compose --> provider["Dashboard provider<br>all.yaml"]
    datasource --> grafana["Grafana starts with<br>Prometheus ready"]
    provider --> dashboard["Model Service Monitoring<br>dashboard"]
    dashboard --> prometheus["Prometheus queries"]
```

Provisioning means the dashboard is reproducible: if you restart the stack or clone the repo on another machine, Grafana reads the same configuration files again.

## Provision the Prometheus data source

The data source configuration lives in [grafana/provisioning/datasources/prometheus_ds.yaml](grafana/provisioning/datasources/prometheus_ds.yaml):

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

Important fields:

| Field | Meaning |
| --- | --- |
| `name` | The display name Grafana uses for the data source. |
| `uid` | The stable ID dashboard panels use to refer to this data source. |
| `access: proxy` | Grafana queries Prometheus from inside the Docker network. |
| `type: prometheus` | Tells Grafana which query engine and UI to use. |
| `url` | The Prometheus service URL inside Docker Compose. |
| `isDefault` | Makes this data source the default for dashboard panels. |

## Keep startup quiet

Docker Compose sets three Grafana environment variables:

```yaml
environment:
  GF_ANALYTICS_CHECK_FOR_UPDATES: "false"
  GF_ANALYTICS_CHECK_FOR_PLUGIN_UPDATES: "false"
  GF_PLUGINS_PREINSTALL_DISABLED: "true"
```

Those settings disable update checks and background preinstalled-plugin downloads. These features are useful in managed Grafana installations, but they can create noisy startup logs or network-dependent behavior in a tutorial Docker stack.

## Provision the dashboard folder

The dashboard provider configuration lives in [grafana/provisioning/dashboards/all.yaml](grafana/provisioning/dashboards/all.yaml):

```yaml
apiVersion: 1

providers:
  - name: service-monitoring
    orgId: 1
    folder: Service Monitoring
    type: file
    disableDeletion: false
    editable: true
    options:
      path: /etc/grafana/dashboards
```

This tells Grafana to load dashboard JSON files from `/etc/grafana/dashboards`, which Docker Compose maps to the repo's [grafana/dashboards](grafana/dashboards) directory.

The empty `grafana/provisioning/alerting` and `grafana/provisioning/plugins` directories are kept in the repo with placeholder files. Grafana checks those paths on startup, even when this tutorial does not provision alert rules or plugins through Grafana.

## Starter dashboard

The starter dashboard is [grafana/dashboards/service-dashboard.json](grafana/dashboards/service-dashboard.json). It includes three panels:

| Panel | Query | What it shows |
| --- | --- | --- |
| Average Response Time | `sum by (handler) (rate(http_request_duration_seconds_sum[5m])) / sum by (handler) (rate(http_request_duration_seconds_count[5m]))` | Average request duration by route over the last five minutes. |
| Requests Per Minute | `sum by (method, handler) (increase(http_requests_total[1m]))` | How request volume changes as you call the API. |
| Scrape Target Health | `up{job="services"}` | Whether Prometheus can currently scrape each target. |

After the stack is running, open <http://localhost:3000> and log in with `admin` / `admin`. The dashboard should appear as `Model Service Monitoring` in the `Service Monitoring` folder.

## Add a panel manually

You can also add a panel from the Grafana UI:

![Grafana add panel screenshot](images/grafana_add_panel.png)

Use the existing provisioned dashboard as a reference: create a new panel, choose the `Prometheus` data source, paste one of the queries below, and give the panel a title that states the operational question it answers.

Useful starter PromQL queries:

```promql
up{job="services"}
```

```promql
increase(http_requests_total[1m])
```

```promql
rate(http_request_duration_seconds_sum[5m])
/
rate(http_request_duration_seconds_count[5m])
```

## Summary

The important habit is to connect each dashboard panel or alert to a question about the service:

- Is the API up?
- Is traffic reaching the service?
- Are requests becoming slower?
- Did the service stop responding long enough to page someone?

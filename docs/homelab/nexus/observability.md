---
title: Monitoring and observability
description: Combine availability checks, host and container metrics, and live container logs.
---

# Monitoring and observability

## Objective

Create operational visibility into the service VM without introducing a large centralized monitoring platform.

## Environment

Ubuntu, Docker, Uptime Kuma, Prometheus, Grafana, Node Exporter, cAdvisor and Dozzle. Tested November 29–December 7, 2026.

## Monitoring architecture

| Tool | Role |
|---|---|
| Uptime Kuma | Availability and response checks |
| Node Exporter | Linux host metrics |
| cAdvisor | Container resource metrics |
| Prometheus | Scrape and retain time-series data |
| Grafana | Visualize metrics |
| Dozzle | Inspect live Docker container logs |
| Docker socket proxy | Restricted API access for log viewing |

## Procedure

1. Deploy Uptime Kuma and create monitors for infrastructure reachability and service availability. Create a status page for the Homepage integration.
2. Deploy Prometheus and Grafana in the monitoring stack. Expose monitoring endpoints only as needed for local scrapes and management.
3. Configure Node Exporter for host resource metrics and import a Node Exporter dashboard into Grafana.
4. Deploy cAdvisor for container metrics. Investigate missing container metadata rather than immediately exposing additional runtime sockets.
5. Deploy Dozzle with a restricted Docker socket proxy. Keep mutating Docker API actions disabled for the logging workflow.

## Verification

[![Uptime Kuma baseline with six monitors up](../../assets/images/homelab/nexus/uptime-kuma-baseline.png)](../../assets/images/homelab/nexus/uptime-kuma-baseline.png)

*November 29 baseline. Six checks were up and zero were down at capture time.*

[![Grafana host dashboard with CPU and memory metrics](../../assets/images/homelab/nexus/grafana-node-exporter-dashboard.png)](../../assets/images/homelab/nexus/grafana-node-exporter-dashboard.png)

*November 29 Node Exporter dashboard showing CPU, memory and disk metrics on the Ubuntu VM.*

## Troubleshooting: container names in Grafana

cAdvisor supplied raw cgroup resource metrics, but useful Docker container names were missing. Rather than granting access to another runtime socket solely for labels, I used a Node Exporter textfile metric mapping full Docker cgroup IDs to container names, then joined the metrics in PromQL.

The mapping used the full cgroup path in the `id` label, not a truncated container ID. The textfile metric used a value of one so multiplying by it preserved the measured memory value.

Reconstructed query based on the working panel:

```promql
sum by (name) (
  container_memory_working_set_bytes{
    job="cadvisor", id=~"/system.slice/docker-.*"
  }
  * on(hostname,id) group_left(name)
  docker_container_info{job="node"}
)
```

This query assumes both sides share matching `hostname` and `id` labels, and that the metadata metric has one series per pair. Inspect both label sets before adapting it to another host. Regenerate the textfile inventory when containers are recreated. The saved dashboard state and the inventory refresh schedule still need verification.

[![Grafana container memory series labelled by service name](../../assets/images/homelab/nexus/grafana-container-memory.png)](../../assets/images/homelab/nexus/grafana-container-memory.png)

*November 29–30 panel test: named container memory series visible in Grafana. Cropped to the graph and legend.*

## Security notes

Docker socket access is highly privileged. Restrict read-only logging API operations and do not assume a read-only filesystem socket mount itself enforces read-only API methods. Dozzle and Prometheus are protected by Caddy authentication; Grafana and Kuma retain their application authentication. Availability checks and dashboard views do not replace alert tuning or log retention policy.

## What I learned

The same symptom can originate at different layers: missing scrape targets, missing metadata, incorrect label matching or the dashboard itself. Working from raw metrics toward visualizations helped isolate the cause.

## References

- [Prometheus documentation](https://prometheus.io/docs/)
- [Prometheus vector matching](https://prometheus.io/docs/prometheus/latest/querying/operators/)
- [Grafana documentation](https://grafana.com/docs/)
- [Node Exporter](https://github.com/prometheus/node_exporter)
- [cAdvisor](https://github.com/google/cadvisor)
- [Dozzle documentation](https://dozzle.dev/)
- [Uptime Kuma](https://github.com/louislam/uptime-kuma)

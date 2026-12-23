# monitoring-gitops

RAM-lean Helm values for in-cluster Kubernetes Observability (**Prometheus**, **Grafana**, **Alertmanager**, **Loki**, **Grafana Alloy**), tuned for a 31 GiB host running 6 VMs (`~1.1 GiB` total across all monitoring pods).

## Components & Observed Footprint

| File | Chart | Role | Live RAM |
|---|---|---|---|
| `values-kps.yaml` | `prometheus-community/kube-prometheus-stack` | Prometheus (`retention: 2d / 2GB`, `3Gi` PVC), Grafana (`grafana.k8s.local`), Alertmanager, `node-exporter`, `kube-state-metrics` | ~473 MiB (Prom) / ~422 MiB (Grafana) / ~25 MiB (AM) |
| `values-loki.yaml` | `grafana-community/loki` | Single-binary `Monolithic` Loki (`filesystem`, `tsdb/v13`, `2Gi` PVC, no gateway/caches/canary) | ~171 MiB |
| `values-alloy.yaml` | `grafana/alloy` | 1-replica `Deployment` collecting pod logs via `loki.source.kubernetes` (K8s API, non-privileged) | ~71 MiB |

## Key Design Choices

* `serviceMonitorSelectorNilUsesHelmValues: false` & `ruleSelectorNilUsesHelmValues: false` allow Prometheus Operator to pick up application-level `ServiceMonitor` and `PrometheusRule` manifests (e.g. `ops-hub`) from any namespace.
* Noisy Kubespray localhost-bound control-plane targets (`kubeEtcd`, `kubeControllerManager`, `kubeScheduler`, `kubeProxy`) are disabled to keep alert noise down.
* `Alloy` replaces deprecated `Promtail` and uses K8s API discovery instead of a privileged `DaemonSet`, keeping master-node memory free.

## Install / Upgrade

```bash
helm upgrade --install kps prometheus-community/kube-prometheus-stack -n monitoring --create-namespace -f values-kps.yaml --rollback-on-failure --timeout 6m
helm upgrade --install loki grafana-community/loki -n monitoring -f values-loki.yaml --rollback-on-failure --timeout 4m
helm upgrade --install alloy grafana/alloy -n monitoring -f values-alloy.yaml --rollback-on-failure --timeout 4m
```

## CI Pipeline

Uses shared `ci-templates` (`v1.0.0`): `gitleaks` (full history) → `yaml_check` (`yamllint -d relaxed .`) → manual `mirror_github` (`main` only, repo-scoped Deploy Key).

# Observability (Prometheus · Grafana · Loki)

## Was deployt wird

Alle Komponenten liegen unter `platform/observability/` und werden als drei Argo-CD-Apps ausgerollt:

| App | Namespace | Chart | Inhalt |
|---|---|---|---|
| `prometheus` | `prometheus` | `kube-prometheus-stack` 74.2.0 | Prometheus, Alertmanager, Prometheus-Operator, Node-Exporter, kube-state-metrics, Standard-Alert-Regeln |
| `grafana` | `grafana` | `grafana/grafana` 8.8.5 | Grafana (Datasources Prometheus + Loki werden automatisch provisioniert) |
| `loki` | `loki` | `grafana/loki` 6.55.0 + `grafana/promtail` 6.17.1 | Loki (SingleBinary) + Promtail-DaemonSet für Container-Logs |

Dimensionierung ist auf den 16-GB-Node (HP260G4) abgestimmt; Daten liegen auf
Longhorn-PVCs (Prometheus 10 Gi, Grafana 5 Gi, Loki 5 Gi).

> Hinweis: `kube-prometheus-stack` läuft ohne Admission-Webhooks (die Helm-Hooks sind
> unter Argo CD + ServerSideApply fehleranfällig) und ohne die Talos-inkompatiblen
> etcd/scheduler/controller-manager-Scrapes. Der Traefik-ServiceMonitor wird über
> `serviceMonitorSelector: {}` automatisch eingesammelt.

## Zugriff

* **Grafana:** nur intern unter `https://grafana.lab` (Traefik `ipAllowList` 192.168.178.0/24).
  Der Hostname wird per AdGuard-DNS-Rewrite auf `192.168.178.100` aufgelöst (siehe
  SECURITY-HARDENING.md, „AdGuard neu aufsetzen").
* **Admin-Zugangsdaten:** liegen im SOPS-Secret `platform/observability/grafana/secret-grafana-admin.enc.yaml`.

```bash
sops --decrypt platform/observability/grafana/secret-grafana-admin.enc.yaml
```

  User ist `admin`. Passwort nach dem ersten Login in der Grafana-UI ändern
  (Grafana-PVC hält die Änderung dauerhaft).

## Empfohlene Dashboards

Die Grafana-Datensources sind vorbereitet; Dashboards einmalig importieren
(UI → Dashboards → Import):

| ID | Inhalt |
|---|---|
| `1860` | Node Exporter Full |
| `15757` | Kubernetes / Views / Nodes |
| `315` | Kubernetes / Compute Resources / Namespace (Pods) |
| `10000` | Loki / Logs (Log-Explorer-artig, vorher Loki-Datasource wählen) |

## Alerting (Alerts nach außen)

Standardmäßig feuern die kube-prometheus-Alert-Regeln lokal (Receiver `null`) —
ohne externen Empfänger. Für Push-Benachrichtigungen (ntfy/Telegram/Discord)
die Alertmanager-Konfiguration in `platform/observability/prometheus/helm-values.yaml`
ergänzen:

```yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      receiver: "null"          # -> auf den eigenen Receiver umstellen
      group_by: ["alertname"]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
    receivers:
      - name: "null"
```

Für ntfy: `receivers: [{ name: ntfy, webhook_configs: [{ url: https://ntfy.sh/<topic>, send_resolved: true }] }]`
und `route.receiver: ntfy`. Der ntfy-URL kann bei Bedarf als SOPS-Secret abgelegt werden.

Zusätzlich ein **externes** Uptime-Monitoring (z. B. Healthchecks.io / UptimeRobot auf
`ha.theuer.me`) einrichten, damit ein kompletter Heim-Ausfall auffällt (der Cluster
selbst kann dann nicht mehr alarmieren).

## Loki

Promtail sammelt `/var/log/pods` aller Pods (DaemonSet, nur auf dem always-on-Node,
da nipogi einen eigenen Taint hat) und pusht an `loki:3100/loki/api/v1/push`.
Logs über die Grafana-Datasource „Loki" abfragen.

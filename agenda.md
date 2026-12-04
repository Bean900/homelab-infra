# Agenda / Cluster-Status

## Zugriff
- Kubeconfig: `talos/kubeconfig`
- Cluster-Endpoint: `https://192.168.178.101:6443`
- Cluster-Name: `homelab`
- Befehl zum Zugriff: `export KUBECONFIG=talos/kubeconfig`

## Nodes
| NAME    | STATUS                    | ROLES           | VERSION |
|---------|---------------------------|-----------------|---------|
| hp260g4 | Ready                     | control-plane   | v1.37.1 |
| nipogi  | NotReady, SchedulingDisabled | worker      | v1.37.1 |

> `nipogi` ist aktuell nicht bereit und nicht schedulierbar. Pods, die auf `nipogi` laufen sollen (z. B. `kube-flannel`, `kube-proxy`, `prometheus-node-exporter`), sind Pending.

## Talos-Konfiguration (im Repo)
- `talos/controlplane.yaml` / `talos/controlplane.enc.yaml`
- `talos/worker.yaml` / `talos/worker.enc.yaml` (nipogi)
- `talos/secrets.yaml` / `talos/secrets.enc.yaml`
- `talos/patch.yaml`, `talos/patch-nipogi.yaml`
- `talos/talosconfig` / `talos/talosconfig.enc`

## Beobachtungen im Cluster
- Viele Completed/Error-Pods in `argocd`, `longhorn-system`, `cert-manager`, `prometheus` (wahrscheinlich alte ReplicaSets/Jobs).
- `kube-flannel` und `kube-proxy` auf `nipogi` sind Pending (Node nicht Ready).
- ArgoCD, Headlamp, Grafana, Prometheus, Traefik, AdGuard, Home Assistant, Minecraft, Longhorn sind installiert.

## Ziel
Erweiterung des Server-Setups (Talos/Kubernetes). Neue Sessions sollten diese Datei als Kontext verwenden.

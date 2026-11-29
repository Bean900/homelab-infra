# Automatische Updates (Renovate + Longhorn-Backup)

Ziel: Software im Homelab wird automatisch aktualisiert, ohne dass du dich darum
kümmern musst — mit einem lokalen Backup als Sicherheitsnetz.

## Überblick

```
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Backup (im Cluster)                                              │
│    Longhorn-Snapshots der PVCs alle 6 h (auf dem Server)            │
├─────────────────────────────────────────────────────────────────────┤
│ 2. Renovate (CronJob, täglich 03:00)                                 │
│    findet neue Versionen (Helm-Charts, Images, Talos, ArgoCD)       │
├─────────────────────────────────────────────────────────────────────┤
│ 3. Auto-Merge                                                       │
│    Minor/Patch  -> Renovate merged den MR automatisch               │
│    Major        -> offener MR, den du selbst mergst                 │
├─────────────────────────────────────────────────────────────────────┤
│ 4. Argo CD sync (bereits vorhanden: automated + selfHeal)           │
│    rollt die Änderung automatisch ins Cluster                       │
└─────────────────────────────────────────────────────────────────────┘
```

## Was aktualisiert wird

| Quelle | Manager | Beispiel |
|---|---|---|
| Helm-Charts in `kustomization.yaml` | `kustomize` | Longhorn, metrics-server, cert-manager, Traefik |
| Container-Images in Kubernetes-Manifesten | `kubernetes` | Home Assistant, AdGuard, kube-vip, busybox, curl, python, ksops |
| Talos-Version (`makefile` + Power-Manager) | `regex` | `siderolabs/talos` |
| Argo CD (`cluster/argo-cd/kustomization.yaml`) | `regex` | `argoproj/argo-cd` |
| Minecraft-Spielversion (`applications/games/minecraft/statefulset.yaml`) | `regex` + `custom.minecraft` | `VERSION` (Mojang Manifest) |
| Renovate selbst (CronJob-Image) | `kubernetes` | `renovate/renovate` |

Bewusst **nicht** automatisiert (kein Auto-Merge / deaktiviert):

- **Minecraft Container-Tag** (`itzg/minecraft-server:latest`): `:latest` bleibt
  absichtlich unangetastet. Die eigentliche Spielversion (`VERSION`-Env, z. B. `26.3`)
  wird über Mojangs Version-Manifest überwacht und öffnet bei neuen Releases
  einen **offenen MR** (kein Auto-Merge, weil ein Update Welt/Clients betreffen kann).
- **SOPS-verschlüsselte Dateien** (`*.enc.yaml`) werden ignoriert.

## Auto-Merge-Regeln & Sicherheits-Puffer

- **Minor / Patch / Digest** → werden nach **3 Tagen Wartezeit (`minimumReleaseAge`)**
  automatisch gemerged (Schutz vor fehlerhaften `.0`-Releases und Supply-Chain-Angriffen).
  Der MR wird sofort geöffnet (Status-Check `renovate/stability-days`), sodass du bei
  dringenden Fixes jederzeit auch manuell sofort mergen kannst.
- **Security-Alerts (`vulnerabilityAlerts` + `osvVulnerabilityAlerts`)** → umgehen die
  3-Tage-Frist (`minimumReleaseAge: null`) und werden mit Label `security` sofort
  auto-gemerged. *(Hinweis: GitHub/OSV-Advisories decken Sprach-Ökosysteme wie Python/Go/npm
  ab, jedoch keine Container-Images, Helm-Charts oder GitHub-Releases — dort bleibt der
  MR 3 Tage offen, bis du ihn manuell vorziehst oder der Auto-Merge greift.)*
- **Major**, **`0.x`-Minor-Updates** (`kube-vip`, `adguardhome`) sowie **monatliche
  Home-Assistant-Releases (`YYYY.M.0`)** → Renovate lässt einen offenen MR stehen,
  den du in Ruhe selbst prüfst und mergst.
- **Container-Digests (`pinDigests`)** → Container-Images werden per SHA256-Digest
  gepinnt, sodass auch CVE-Rebuilds derselben Tag-Version (z. B. `python:3.13-alpine`,
  `busybox:1.38`) als `digest`-Update erkannt und nach der Wartezeit übernommen werden.
- Einige risikoarme Init-Container (`busybox`, `curl`, `python`, `ksops`) werden
  auch bei Major automatisch gemerged.

> ℹ️ Da dieses Repo **kein CI** (keine GitHub Actions/Tests) hat, ist in der
> Config `"ignoreTests": true` gesetzt. Ohne diesen Schalter würde Renovate auf
> bestandene Checks warten, die nie kommen, und die MRs blieben offen.

### Was ist das „Dependency Dashboard“?

Renovate pflegt unter **Issues** ein automatisch aktualisiertes Issue
(„Dependency Dashboard“). Es ist nur eine **Übersicht** aller ausstehenden Updates
mit Checkboxen, über die du Updates manuell anstoßen/ablehnen kannst. Du musst es
nicht benutzen — die offenen Major-MRs kannst du wie gewohnt direkt im PR-Bereich
mergen. Das Dashboard dient rein als Übersicht.

## Backup (Longhorn-Snapshots)

Datei: `infrastructure/storage/longhorn/recurring-jobs.yaml`

- Snapshots laufen **alle 6 h** und behalten die letzten **4** Snapshots (24 h).
- Abgedeckt: `adguard`, `home-assistant`, `minecraft` (Zuordnung über das PVC-Label
  `recurring-job-group.longhorn.io/<gruppe>: enabled`).
- Die Snapshots liegen **auf dem Server** (Longhorn-Disks) und sind damit der
  „Backup vor dem Update“-Schutz: Da Renovate nur Minor/Patch automatisch merged
  und das Backup höchstens ~6 h alt ist, kannst du nach einem fehlgeschlagenen
  Update auf einen frischen Stand zurück.

> ⚠️ Longhorn-Snapshots liegen auf derselben Disk wie die Daten. Gegen einen
> **Disk-/Node-Ausfall** schützen sie nicht. Für 3-2-1-Sicherheit später ein
> `task: backup` auf ein S3-Ziel (z. B. dein Garage) ergänzen.

> ℹ️ Empfehlung: Da du nur **einen** Control-Plane-Node hast, ist zusätzlich ein
> **etcd-Snapshot** sehr sinnvoll (Cluster-Zustand/Secrets). Das ist hier noch nicht
> eingerichtet — sag Bescheid, wenn ich es ergänzen soll.

## Einmalige Einrichtung

1. **GitHub-PAT erzeugen** (Scope: `repo`), den der Renovate-Bot zum Öffnen/Mergen
   der MRs nutzt. GitHub → *Settings → Developer settings → Personal access tokens*.
2. Token verschlüsselt ablegen und pushen:
   ```bash
   make renovate-secret
   git add platform/automation/renovate/secret.enc.yaml && git commit && git push
   ```
   Argo CD rollt die Renovate-App dann automatisch aus (Namespace `renovate`).
3. Optional sofort testen: `make renovate-run` (siehe unten).

## Renovate manuell starten

```bash
make renovate-run
```

- Startet einen einmaligen Renovate-Lauf **außerhalb** des nächtlichen CronJobs.
- Nutzt dieselbe Konfiguration (`renovate.json`) und denselben Token wie der CronJob.
- Alte manuelle Jobs (`renovate-manual-*`) werden vorher automatisch aufgeräumt.

> Der Bot-Account (Besitzer des PAT) braucht **Schreibrechte** auf das Repo, damit
> Renovate MRs mergen kann. Als Repo-Owner ist das automatisch gegeben.

## Talos-Upgrade (OS) — ein Sonderfall

Renovate aktualisiert `TALOS_VERSION` im `makefile` (und den talosctl-Download im
Power-Manager) und merged den MR automatisch. **Aber:** Der Merge ändert nur die
Versionsreferenz in Git — die **Nodes selbst** werden davon nicht upgegradet.
Talos ist das Betriebssystem; ein Upgrade ist ein `talosctl upgrade` + **Reboot**
jedes Nodes.

```bash
make talos-upgrade
```

Das Target liest `TALOS_VERSION`/`SCHEMATIC_ID` aus dem `makefile` und upgraded
erst den Control-Plane, wartet auf `talosctl health`, dann den Worker (falls er an ist).

> ⚠️ **Wichtige Eigenheiten deines Setups:**
> - **Single-Control-Plane** → während des Reboots ist der API-Server (kurz) weg,
>   das ganze Cluster pausiert.
> - `--drain=false`, weil auf dem CP-Node alle Always-on-Workloads laufen (ein
>   Drain würde dort hängen). Minecraft/Home Assistant vorher ggf. sauber stoppen.
> - Notfall-Rollback: `talosctl rollback --nodes <ip>` (bootet das vorherige A/B-Image).

**Warum nicht vollautomatisch?** Ein automatisches Talos-Upgrade (CronJob im
Cluster) wäre möglich, bräuchte aber die Talos-Rolle `os:admin` (hohe Rechte) und
würde selbsttätig Cluster-Ausfälle erzeugen. Für ein Single-Control-Plane-Homelab
ist der **eine manuelle Befehl** (`make talos-upgrade`) nach jedem Talos-MR der
sichere Kompromiss: Renovate erledigt Erkennen + MR + Merge, du stößt nur den
Reboot an.

## Wichtige Hinweise / Optimierungen gegenüber dem ursprünglichen Vorgehen

1. **Backup läuft dauerhaft im Cluster statt „einmalig vor dem Merge“.** Renovate
   arbeitet asynchron; ein einzelnes Backup direkt vor dem Merge ist ohne Tunnel
   von GitHub ins Homelab nicht zuverlässig triggerbar. Ein 6-h-Snapshot-Zyklus
   garantiert immer ein frisches Backup.
2. **Blind alles zu mergen ist riskant** — deshalb nur Minor/Patch automatisch,
   Major als offener MR.
3. **Versions-Drift behoben:** der Power-Manager lud `talosctl v1.14.1`, das
   `makefile` nutzt `v1.14.5`. Beide werden jetzt von Renovate **gemeinsam**
   aktualisiert (ein MR, beide Dateien).

## Zeitplan anpassen

- Renovate-Zeitpunkt: `spec.schedule` in
  `platform/automation/renovate/cronjob.yaml` (Standard: täglich 03:00).
- Snapshot-Intervall: `spec.cron` in
  `infrastructure/storage/longhorn/recurring-jobs.yaml`.

# Sicherheit & Internet-Exposition

Der Server ist 24/7 in Betrieb und aus dem Internet erreichbar (DynDNS `theuer.me`,
Home Assistant unter `ha.theuer.me`). Dieses Dokument fasst zusammen, was im Repo
bereits abgesichert ist und welche **manuellen Schritte** noch nötig sind.

## Bereits umgesetzt (per GitOps)

* **Admin-UIs nur intern:** Argo CD (`argo.theuer.me`), AdGuard (`adguard.theuer.me`),
  Longhorn (`longhorn.theuer.me`), Traefik-Dashboard (`traefik.theuer.me`) und Grafana
  (`grafana.theuer.me`) sind per Traefik-`ipAllowList` (192.168.178.0/24) aufs LAN
  begrenzt + Security-Header; Zertifikate kommen von Let's Encrypt. Die `.lab`-Routen
  (internal-ca) bleiben als Fallback bestehen.
* **Home Assistant** läuft öffentlich unter `ha.theuer.me` (Let's Encrypt) und zusätzlich
  intern unter `homeassistant.lab`. `ip_ban_enabled` + `login_attempts_threshold: 5`
  sind aktiv; die öffentliche Route hat ein Traefik-Rate-Limit.
* **Minecraft** gehärtet: `ONLINE_MODE=TRUE`, Whitelist
  (`Bean900`, `Laxsw`, `Tiefkuehlfritten`, OP `Bean900`), non-root, `readOnlyRootFilesystem`,
  fester Image-Tag `java25`, keine RCON.
* **Traefik:** `externalTrafficPolicy: Local` (echte Client-IP für ipAllowList/ip_ban),
  Rate-Limit/Security-Header/TLS-1.2-Cipher-Suites, Memory-Limit auf 512 Mi erhöht.
* **HTTP→HTTPS** über Middleware + Catch-All-Route, die den ACME-Challenge-Pfad ausnimmt
  (sonst bricht die Let's-Encrypt-Ausstellung für `ha.theuer.me`).
* **AppProject-Rechte:** `applications` nur auf die eigenen Namespaces + `Namespace`
  beschränkt; alle Projekte nur auf dieses Repo + den lokalen Cluster.
* **Pod-Security-Standards:** `restricted` für Minecraft/Renovate, `baseline` für AdGuard
  usw.; `securityContext`/Probes/Ressourcen für AdGuard, kube-vip, Minecraft nachgezogen.
* **Secrets:** AdGuard-Klartext-Config aus Git entfernt, `.gitignore` auf `secret.yaml`
  korrigiert, Grafana-Admin-Passwort als SOPS-Secret.
* **NetworkPolicies** für Traefik, Argo CD, AdGuard, Longhorn, Home Assistant, Minecraft,
  Power-Manager, Renovate (siehe unten: CNI).
* **CI:** `.github/workflows/validate.yaml` (kubeconform + kustomize build) als Safety-Net
  für Renovate-Auto-Merges.

## Noch manuell zu erledigen

### 1. FritzBox: Ports für `ha.theuer.me` freigeben

Für Let's Encrypt HTTP-01 müssen **Port 80 und 443** von außen auf die VIP
`192.168.178.100` weitergeleitet werden (Traefik LoadBalancer).

* **Port 53 (AdGuard DNS), 6443 (K8s-API) und 50000 (Talos-API) NIEMALS freigeben**
  (sonst Open-DNS-Resolver/DDoS-Amplification bzw. Cluster-Übernahme).
* Falls die FritzBox selbst Port 80/443 für ihre Weboberfläche nutzt: deren Port in der
  FritzBox ändern.

### 2. Öffentliches DNS für die `.theuer.me`-Subdomains

Alle öffentlichen Hosts müssen auf die DynDNS-Adresse der FritzBox auflösen
(z. B. Wildcard `*.theuer.me -> <dyndns-host>.theuer.me` oder einzelne CNAMEs):

* `ha.theuer.me` (Home Assistant, öffentlich)
* `argo.theuer.me`, `adguard.theuer.me`, `longhorn.theuer.me`, `traefik.theuer.me`,
  `grafana.theuer.me` (Admin-UIs, nur per `ipAllowList` aus dem LAN erreichbar)

Ohne diese Records schlägt Let's Encrypt HTTP-01 fehl.

### 3. AdGuard neu aufsetzen + Passwort rotieren

Die Klartext-`AdGuardHome.yaml` wurde aus Git entfernt, aber der alte root-Passwort-Hash
liegt in der Git-History → **Passwort rotieren**.

```bash
# AdGuardHome.yaml lokal mit NEUEM Passwort erzeugen, dann:
make -C platform/dns/adguard secret
```

Die `.lab`-DNS-Rewrites dabei wieder eintragen (sonst sind die internen UIs nicht erreichbar):

| Domain | Antwort |
|---|---|
| traefik.lab / argo.lab / longhorn.lab / adguard.lab / homeassistant.lab / grafana.lab | 192.168.178.100 |

> Der Init-Container überschreibt die Config nur noch, wenn sie auf dem PVC fehlt —
> die UI-Konfiguration bleibt bei Neustarts erhalten.

### 4. Home Assistant: MFA erzwingen

In Home Assistant 2FA/MFA aktivieren (Einstellungen → Benutzer). Bei öffentlicher
Erreichbarkeit ist das der wichtigste manuelle Schutz. Traefik setzt `X-Forwarded-For`
sauber (echte Client-IP), daher sperrt `ip_ban` bei Fehlversuchen den echten Client,
nicht den Proxy.

> Hinweis Home Assistant 2026: Die HTTP-Proxy-Einstellungen (`use_x_forwarded_for`,
> `trusted_proxies`, `ip_ban_enabled`, `login_attempts_threshold`) werden **nicht** mehr
> aus `configuration.yaml`, sondern aus `.storage/http` gelesen (einmalige YAML-Migration,
> danach wird YAML ignoriert). Der init-Container schreibt diese Datei beim Ersteinrichten
> (`applications/smart-home/home-assistant/ha-http-storage.json`); bei einer bestehenden
> Instanz lassen sich die Werte in der HA-UI (Einstellungen → System → Netzwerk) ändern.

### 5. NetworkPolicies: CNI beachten

Die NetworkPolicies sind vorbereitet, greifen aber erst, wenn der CNI sie durchsetzt.
Talos nutzt standardmäßig **Flannel** (durchsetzt NetworkPolicies **nicht**). Für echte
Pod-zu-Pod-Segmentierung auf **Cilium** wechseln (Node-Maintenance, nicht rein per
GitOps). Bis dahin sind die Policies wirkungslos, aber unschädlich.

### 6. CI als Required Status Check

* Repo-Secret `SOPS_AGE_KEY` anlegen (Inhalt von `~/.config/sops/age/keys.txt`), damit
  ein künftiger vollständiger kustomize-Build auch SOPS-Secrets entschlüsseln kann.
* Den Workflow `validate` in den Branch-Protection-Regeln von `main` als
  **Required Status Check** setzen.

### 7. Backups (teilweise noch offen)

* **Lokal:** Longhorn-Snapshots alle 6 h (bereits aktiv).
* **Offsite (demnächst):** Longhorn-BackupTarget auf S3 (Backblaze B2 / Hetzner Object
  Storage) mit `task: backup`-RecurringJobs.
* **etcd:** regelmäßig `talosctl etcd snapshot` auf externes Ziel.
* **Age-Key:** den privaten Age-Key (`~/.config/sops/age/keys.txt`) sicher offsite sichern —
  ohne ihn sind alle SOPS-Secrets unwiederbringlich.

### 8. Hardware-Resilienz

* USV für den HP260G4 einplanen.
* BIOS: „Restore on AC Power Loss = Power On", damit der Single-Node nach Stromausfall
  selbstständig wieder startet (etcd/Longhorn sauber hochfahren).

### 9. Supply-Chain (später nachziehen)

* **Renovate-Token:** klassisches PAT mit vollem `repo`-Scope durch einen Fine-Grained-PAT
  (nur dieses Repo, `Contents`/`Pull requests`, keine Workflows) oder eine GitHub App ersetzen.
* **Externe Start-Abhängigkeiten:**
  * `platform/automation/power-manager` lädt `talosctl` im Init-Container live von GitHub
    (bei Internet/GitHub-Störung startet der Pod nicht neu). → Als Container-Image mit festem
    Digest bauen oder das Binary vorab cachen.
  * `cluster/argo-cd` referenziert das Remote-`install.yaml` (wird bei jedem Argo-CD-Sync
    neu geladen). → Manifest lokal vendoren oder per Digest pinnen.

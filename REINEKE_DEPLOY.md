# Reineke RMM — Deployment-Runbook (Debian-VPS)

Schritt-für-Schritt-Anleitung zum produktiven Ausrollen von Reineke RMM auf einem
eigenen Server, inkl. Linux/macOS-Agents ohne Code-Signing-Token. Begleitend zu
[REINEKE.md](REINEKE.md) (Überblick & Änderungen).

---

## 1. Voraussetzungen

| Punkt | Anforderung |
|-------|-------------|
| Server | **Debian 11 oder 12**, frische VM (kein LXC), x86_64 oder aarch64 |
| Ressourcen | min. 2 vCPU / 4 GB RAM / 40 GB SSD (Empfehlung: 4 vCPU / 8 GB für >100 Agents) |
| Zugriff | Nicht-root-User mit `sudo`, SSH |
| Domains | 3 Subdomains einer Domain, die du kontrollierst |
| GitHub | Die 3 Forks unter `ReinekeTechnikGmbH` gepusht (siehe §3) |
| Apple (optional) | Developer-ID für macOS-Notarisierung (siehe §6) |

> Wichtig: Der Server muss **frisch** sein. `install.sh` erwartet keine vorhandene
> Postgres/Nginx/Redis-Installation.

---

## 2. DNS

Drei A-Records auf die Server-IP (Beispiel-Domain `rmm.example.de`):

| Record | Zweck |
|--------|-------|
| `rmm.<domain>`  | Web-Oberfläche |
| `api.<domain>`  | Backend-API |
| `mesh.<domain>` | MeshCentral (Remote-Control) |

Alle drei auf dieselbe IP. Vor dem Install müssen sie auflösen (sonst schlägt die
Let's-Encrypt-Zertifikatserstellung fehl).

---

## 3. Vor dem Deploy: Forks pushen & Releases bauen

Einmalig, lokal von deinem Rechner (in jedem der drei Repos):

```bash
# Backend
cd reineke-rmm
git remote add origin git@github.com:ReinekeTechnikGmbH/reineke-rmm.git
git push -u origin reineke

# Frontend
cd ../reineke-rmm-web
git remote add origin git@github.com:ReinekeTechnikGmbH/reineke-rmm-web.git
git push -u origin reineke

# Agent
cd ../reineke-rmm-agent
git remote add origin git@github.com:ReinekeTechnikGmbH/reineke-rmm-agent.git
git push -u origin reineke
```

Dann Releases auslösen (die CI-Workflows bauen die Artefakte automatisch):

```bash
# Frontend-Webtar (build-release.yml) -> trmm-web-v0.101.64.tar.gz
cd ../reineke-rmm-web   && git tag v0.101.64 && git push origin v0.101.64

# Agent-Binaries (release.yml) -> Linux + macOS (macOS signiert, wenn Secrets gesetzt)
cd ../reineke-rmm-agent && git tag v2.11.0   && git push origin v2.11.0
```

Prüfen: unter **GitHub → Actions** laufen beide Workflows grün durch, und unter
**Releases** liegen `trmm-web-v0.101.64.tar.gz` bzw. die `tacticalagent-…`-Dateien.

---

## 4. Installation auf dem Server

Als sudo-User (NICHT root):

```bash
wget https://raw.githubusercontent.com/ReinekeTechnikGmbH/reineke-rmm/reineke/install.sh
chmod +x install.sh
./install.sh
```

Das Skript fragt nach den drei Domains und einem Admin-Login und richtet alles ein
(Postgres, Redis, Nginx, Python-venv, MeshCentral, NATS, Let's-Encrypt-Zertifikate).
Laufzeit ca. 15–30 Min. Am Ende werden MeshCentral-Login und der 2FA-QR-Code
angezeigt — **notieren**.

> Andere GitHub-Org als `ReinekeTechnikGmbH`? Vor dem Lauf setzen:
> ```bash
> export REINEKE_BACKEND_REPO="https://github.com/<ORG>/reineke-rmm.git"
> export REINEKE_WEB_REPO="<ORG>/reineke-rmm-web"
> export REINEKE_INSTALL_SCRIPT_URL="https://raw.githubusercontent.com/<ORG>/reineke-rmm/reineke/install.sh"
> ```
> Und in `/rmm/api/tacticalrmm/tacticalrmm/local_settings.py` ergänzen:
> `AGENT_DL_REPO = "<ORG>/reineke-rmm-agent"`

---

## 5. Smoke-Test nach dem Login

1. **Branding**: `https://rmm.<domain>` zeigt rotes Theme, Fuchs-Logo, „Reineke RMM".
2. **Linux** (das Kernziel): *Agents → Install Agent → Linux* →
   es erscheint ein `curl … && sudo ./… -m install …`-Befehl **statt** der
   Meldung „Linux/Mac agents require code signing". Auf einem Debian/Ubuntu-Host
   ausführen → Agent taucht im Dashboard auf.
3. **macOS**: *Install Agent → macOS* → Befehl auf einem Test-Mac ausführen →
   Agent erscheint. Bei Notarisierung keine Gatekeeper-Warnung.
4. **Windows**: *Install Agent → Windows* → **PowerShell**-Methode verwenden →
   Agent erscheint. (Die „exe"-Methode hängt noch an AmidaWares Token; PowerShell
   und „Manual" funktionieren tokenfrei.)

---

## 6. macOS-Notarisierung (für saubere Mac-Agents)

Im Agent-Repo unter **Settings → Secrets and variables → Actions** anlegen:

| Secret | Inhalt |
|--------|--------|
| `APPLE_CERT_P12_BASE64` | `base64 -i DeveloperID.p12` (Developer-ID-Application-Zertifikat) |
| `APPLE_CERT_PASSWORD` | Passwort des .p12 |
| `APPLE_SIGN_IDENTITY` | z.B. `Developer ID Application: Reineke Technik (TEAMID)` |
| `APPLE_ID` | Apple-ID-Mail des Developer-Accounts |
| `APPLE_APP_PASSWORD` | App-spezifisches Passwort (appleid.apple.com) |
| `APPLE_TEAM_ID` | 10-stellige Team-ID |

Danach den Agent-Tag neu pushen → macOS-Binaries werden signiert + notarisiert.
Ohne diese Secrets baut der Workflow trotzdem (unsignierte Mac-Binaries + Warnung).

---

## 7. Updates (später)

```bash
# Upstream-Änderungen von AmidaWare übernehmen (in jedem Repo)
git fetch upstream
git rebase upstream/master      # Konflikte i.d.R. nur in den wenigen geänderten Dateien
git push --force-with-lease origin reineke
# danach: neue Tags für web/agent, dann auf dem Server: ./update.sh
```

`update.sh` ist analog zu `install.sh` auf unseren Fork ausgerichtet, wenn nötig
dieselben `REINEKE_*`-Variablen setzen.

---

## 8. Alternative: lokaler Docker-Stack (zum Testen)

Für einen Integrationstest ohne öffentlichen Server (siehe `docker/`):

```bash
cd reineke-rmm/docker
cp .env.example .env          # Domains, Passwörter, Cert eintragen
# Branding: docker/branding/trmm-web-v<ver>.tar.gz wird automatisch verwendet,
# wenn vorhanden (sonst Zug aus ReinekeTechnikGmbH/reineke-rmm-web).
./image-build.sh              # baut Images aus diesem Fork (Backend-Code + Branding)
docker compose up -d
```

Hostnamen via `/etc/hosts` oder `*.nip.io` auflösen; für TLS ein selbstsigniertes
Wildcard-Cert in `CERT_PUB_KEY`/`CERT_PRIV_KEY` (base64) hinterlegen.

---

## 9. Troubleshooting

| Symptom | Ursache / Fix |
|---------|---------------|
| Install bricht bei Let's Encrypt ab | DNS der 3 Subdomains zeigt (noch) nicht auf den Server |
| „Linux/Mac require code signing" erscheint noch | alter Backend-Code — Branch `reineke` deployt? `get_agent_url`/Gate prüfen |
| Linux-Agent-Download 404 | Agent-Release fehlt/falscher Tag → `tacticalagent-v<ver>-linux-<arch>` muss im Release liegen; `AGENT_DL_REPO` korrekt? |
| macOS „kann nicht geöffnet werden" | Binary nicht notarisiert → Apple-Secrets setzen (§6) oder Quarantäne entfernen |
| Frontend ungebrandet | Webtar stammt von AmidaWare → Web-Release unter eurer Org getaggt? `REINEKE_WEB_REPO` korrekt? |

# Reineke RMM — Fork-Dokumentation & Deployment

Fork von [amidaware/tacticalrmm](https://github.com/amidaware/tacticalrmm) für den
**Eigenbetrieb bei Reineke Technik**: Reineke-Branding und Einbindung von
**Linux- und macOS-Systemen ohne AmidaWare-Sponsor-/Code-Signing-Token**.

## Repos (jeweils Branch `reineke`)

| Repo | Basis-Tag | Inhalt |
|------|-----------|--------|
| `reineke-rmm` (dieses) | v1.5.1 | Django-Backend + `install.sh` |
| `reineke-rmm-web` | v0.101.64 | Vue/Quasar-Frontend (Branding) |
| `reineke-rmm-agent` | v2.11.0 | Go-Agent + Linux/macOS-Release-Pipeline |

`upstream` zeigt jeweils auf das AmidaWare-Original (für spätere Updates:
`git fetch upstream && git rebase upstream/master`).

## Was wurde geändert

### Linux/macOS ohne Token (Backend)
- `agents/views.py` — Gate „Linux/Mac require code signing" entfernt.
- `agents/utils.py` `get_agent_url()` — Linux/macOS aus **unseren** GitHub-Releases
  (`AGENT_DL_REPO`), Windows weiter vom öffentlichen Upstream-Installer
  (`WIN_AGENT_DL_REPO`). Kein Token nötig.
- `agents/models.py` — Auto-Update nutzt `.exe` nur unter Windows.
- `settings.py` — neue, per Env überschreibbare Variablen `AGENT_DL_REPO`
  (Default `ReinekeTechnikGmbH/reineke-rmm-agent`) und `WIN_AGENT_DL_REPO`
  (Default `amidaware/rmmagent`).

### Branding
- Frontend: Reineke-Rot `#DC0C23` + Graphit-Dark-Theme, App-Name „Reineke RMM",
  Fuchs-Logo (transparent) in Login/Reports/Script-UI, echtes Reineke-Favicon.
- Backend: sichtbare „Tactical RMM"-Texte (Test-Mail, API-Titel, Audit-Log,
  Deinstall-Hinweis) → „Reineke RMM".
- **Unangetastet** (Lizenzpflicht): `LICENSE.md`, alle `ee/`-Dateien, Copyright-
  Header im Quellcode.

### Agent-Releases (`reineke-rmm-agent`)
- `.github/workflows/release.yml` — baut auf Tag `v*` die Linux- (amd64/386/
  arm64/arm) und macOS-Binaries (amd64/arm64), signiert+notarisiert macOS bei
  gesetzten Apple-Secrets, legt ein GitHub-Release an.
- `build-reineke.sh` — gleiche Builds lokal.

## Voraussetzungen vor dem Ausrollen
1. **GitHub-Org/Repos** anlegen und die drei Forks pushen. Default-Annahme der
   Konfiguration ist die Org `ReinekeTechnikGmbH`. Andere Org? → in `install.sh`
   (Kopf) bzw. per Env `REINEKE_*` und `REINEKE_AGENT_REPO` setzen.
2. **Server**: Debian 11/12 (frische VM, kein LXC), x86_64 oder aarch64.
3. **DNS**: drei A-Records auf den Server, z.B.
   `rmm.example.de`, `api.example.de`, `mesh.example.de`.
4. **macOS-Signing** (optional, empfohlen): Apple-Developer-ID-Zertifikat als
   GitHub-Secrets im Agent-Repo: `APPLE_CERT_P12_BASE64`, `APPLE_CERT_PASSWORD`,
   `APPLE_SIGN_IDENTITY`, `APPLE_ID`, `APPLE_APP_PASSWORD`, `APPLE_TEAM_ID`.

## Deployment

```bash
# 1) Forks pushen (einmalig, lokal in jedem Repo)
git remote add origin git@github.com:<ORG>/<repo>.git
git push -u origin reineke

# 2) Frontend-Webtar bauen (CI im Web-Repo): Tag pushen
cd reineke-rmm-web && git tag v0.101.64 && git push origin v0.101.64
#   -> Release mit trmm-web-v0.101.64.tar.gz entsteht automatisch

# 3) Agent-Binaries bauen (CI im Agent-Repo): Tag pushen
cd reineke-rmm-agent && git tag v2.11.0 && git push origin v2.11.0
#   -> Release mit Linux/macOS-Binaries (macOS signiert, wenn Secrets gesetzt)

# 4) Server aufsetzen (als nicht-root sudo-User auf dem Debian-Server)
wget https://raw.githubusercontent.com/<ORG>/reineke-rmm/reineke/install.sh
chmod +x install.sh && ./install.sh
```

Stimmt die Org nicht mit `ReinekeTechnikGmbH` überein, vor Schritt 4 setzen:

```bash
export REINEKE_BACKEND_REPO="https://github.com/<ORG>/reineke-rmm.git"
export REINEKE_WEB_REPO="<ORG>/reineke-rmm-web"
export REINEKE_INSTALL_SCRIPT_URL="https://raw.githubusercontent.com/<ORG>/reineke-rmm/reineke/install.sh"
# und in der Backend-local_settings.py / per Env:  REINEKE_AGENT_REPO="<ORG>/reineke-rmm-agent"
```

## Lizenz-Hinweise (Kurzfassung)
- Hauptlizenz erlaubt Fork/Modifikation und **In-House-Betrieb**. **Nicht** erlaubt:
  als SaaS/Managed-Service/kostenpflichtigen Dienst anbieten oder verkaufen.
- AmidaWare-Copyright bleibt erhalten; `LICENSE.md` nicht ändern; bei öffentlicher
  Weitergabe Quelloffenlegung.
- `ee/`-Code (SSO/Reporting/White-Label) steht unter separater, strengerer
  EE-Lizenz und wird **nicht** modifiziert/umgangen.
- Für den kommerziellen Einsatz vor Produktivnahme anwaltlich gegenprüfen lassen.

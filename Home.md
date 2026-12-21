# 🏁 Multi-Race-Timer Wiki

Willkommen im offiziellen Wiki des **Multi-Race-Timer** Projekts.

---

## Inhaltsverzeichnis

| Seite | Zielgruppe | Beschreibung |
|---|---|---|
| [Installation](Installation) | Hoster | Docker, lokaler Start, Updates, Backups |
| [Konfiguration](Konfiguration) | Hoster | Umgebungsvariablen, Ports, Versionierung |
| [Sicherheit](Sicherheit) | Hoster | Admin-Zugang, Secret Key, HTTPS, Rate-Limits |
| [Anpassung & Branding](Anpassung) | Hoster | Logo, App-Name, Farben |
| [Benutzer & Rechte](Benutzerverwaltung) | Admins | Benutzer anlegen, Berechtigungen, Renn-Zugriff |
| [Benutzerhandbuch](Benutzerhandbuch) | Anwender | Rennen erstellen, Zeiten erfassen |
| [Kiosk-Modus](Kiosk-Modus) | Anwender | Selbst-Anmeldung für Teilnehmer vor Ort |
| [Export & Drucken](Export) | Anwender | PDF, Excel, CSV, Backup |
| [Impressum & Datenschutz](Rechtliches) | Betreiber | DSGVO, ECG |

---

## Schnellübersicht

Das System besteht aus zwei Teilen:
- **Backend** (Python/FastAPI, Daten in SQLite): REST API auf Port `5002`
- **Frontend** (HTML/JS, ohne Build-Schritt): auf Port `80` (Docker, nginx) oder `8000` (lokal)

Im Docker-Betrieb erreicht das Frontend die API über `/api/` – nginx leitet intern an das Backend weiter. Die interaktive API-Dokumentation (Swagger) ist im Docker-Betrieb standardmäßig ausgeschaltet; mit `DISABLE_SWAGGER_DOC=false` ist sie direkt unter `http://<server>:5002/` erreichbar.

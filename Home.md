# 🏁 Multi-Race-Timer Wiki

Willkommen im offiziellen Wiki des **Multi-Race-Timer** Projekts.

---

## Inhaltsverzeichnis

| Seite | Zielgruppe | Beschreibung |
|---|---|---|
| [Installation](Installation) | Hoster | Server-Setup, Docker, Lokaler Start |
| [Konfiguration](Konfiguration) | Hoster | Umgebungsvariablen, Passwörter, Ports |
| [Sicherheit](Sicherheit) | Hoster | Admin-Zugangsdaten, HTTPS, Empfehlungen |
| [Anpassung & Branding](Anpassung) | Hoster | Logo, App-Name, Farben |
| [Benutzerhandbuch](Benutzerhandbuch) | Anwender | Rennen erstellen, Zeiten erfassen |
| [Kiosk-Modus](Kiosk-Modus) | Anwender | Selbst-Anmeldung für Teilnehmer |
| [Export & Drucken](Export) | Anwender | PDF, Excel, CSV |
| [Impressum & Datenschutz](Rechtliches) | Betreiber | DSGVO, ECG, Österreich |

---

## Schnellübersicht

Das System besteht aus zwei Teilen:
- **Backend** (Python/Flask): REST API auf Port `5002`
- **Frontend** (HTML/JS): Statische Webseite auf Port `80` (Docker) oder `8000` (lokal)

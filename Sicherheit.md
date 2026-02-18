# 🔒 Sicherheit

---

## Admin-Passwort ändern

Das Standard-Passwort `password` **muss** vor dem produktiven Einsatz geändert werden.

### Option 1: `users.json` direkt bearbeiten

```json
{
  "admin": "mein-sicheres-passwort-2026!"
}
```

### Option 2: Umgebungsvariablen (Docker)

```yaml
# docker-compose.yml
environment:
  - ADMIN_USER=meinadmin
  - ADMIN_PASS=mein-sicheres-passwort-2026!
  - SECRET_KEY=zufaelliger-langer-string-hier-einfuegen
```

---

## Secret Key

Der `SECRET_KEY` wird für die Verschlüsselung der Admin-Sessions verwendet. Ein unsicherer Key ermöglicht es Angreifern, Admin-Sessions zu fälschen.

### Sicheren Key generieren

```bash
python3 -c "import secrets; print(secrets.token_hex(32))"
```

---

## HTTPS

Für den produktiven Betrieb ist HTTPS **dringend empfohlen**, da sonst Passwörter im Klartext übertragen werden.

Empfohlene Lösung: **Caddy** (automatisches HTTPS mit Let's Encrypt)

```
# Caddyfile
deine-domain.at {
    reverse_proxy /race/* localhost:5002
    reverse_proxy /auth/* localhost:5002
    reverse_proxy /public/* localhost:5002
    reverse_proxy * localhost:80
}
```

---

## Datei-Sicherheit

- `users.json` enthält Zugangsdaten und ist in `.gitignore` eingetragen – **nicht in Git einchecken**
- Das `data/`-Verzeichnis enthält personenbezogene Daten (Namen, Zeiten) – regelmäßig sichern
- Signierte PDFs in `data/signed/` enthalten Unterschriften der Teilnehmer

---

## Zugriffskontrolle

Folgende Endpunkte sind **öffentlich** zugänglich (kein Login erforderlich):

| Endpunkt | Beschreibung |
|---|---|
| `GET /public/races` | Liste aller nicht-versteckten Rennen |
| `GET /public/results/<race>` | Ergebnisse eines abgeschlossenen Rennens |
| `GET /public/info` | App-Version und Copyright |
| `POST /public/register/<race>` | Teilnehmer-Anmeldung |

Alle anderen Endpunkte (`/race/`, `/auth/`) erfordern einen Admin-Login.

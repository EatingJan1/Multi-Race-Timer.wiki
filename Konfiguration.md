# 🔧 Konfiguration

---

## Admin-Zugangsdaten

Die Admin-Zugangsdaten werden in der Datei `var/users.json` im Hauptverzeichnis gespeichert.

### Standardwerte

```json
{
  "admin": "password"
}
```

### Passwort ändern

Bearbeite die Datei `users.json` direkt:

```json
{
  "admin": "mein-sicheres-passwort"
}
```

Oder setze Umgebungsvariablen (empfohlen für Docker):

```yaml
# docker-compose.yml
services:
  backend:
    environment:
      - ADMIN_USER=admin
      - ADMIN_PASS=mein-sicheres-passwort
      - SECRET_KEY=ein-langer-zufaelliger-string
```

> ⚠️ Die Datei `users.json` sollte **nicht** in Git eingecheckt werden (ist bereits in `.gitignore`).

---

## Umgebungsvariablen

| Variable | Standard | Beschreibung |
|---|---|---|
| `ADMIN_USER` | `admin` | Benutzername für den Admin-Login |
| `ADMIN_PASS` | `password` | Passwort für den Admin-Login |
| `SECRET_KEY` | `super-secret-key-change-me` | Flask Session Secret Key – **unbedingt ändern!** |
| `FLASK_ENV` | `development` | `production` für den Produktivbetrieb |

---

## Ports

| Port | Dienst | Beschreibung |
|---|---|---|
| `80` | Frontend (Docker) | Nginx-Webserver |
| `8000` | Frontend (lokal) | Python HTTP-Server |
| `5002` | Backend API | Flask REST API |

Die Ports können in `docker-compose.yml` geändert werden:

```yaml
ports:
  - "8080:80"   # Frontend auf Port 8080 statt 80
```

---

## Versionierung

Die angezeigte Version im Footer wird automatisch aus dem letzten **Git-Tag** gelesen.

```bash
# Neue Version taggen
git tag v1.2.0
git push origin v1.2.0
```

Das Backend liest den Tag beim Start via `git describe --tags --abbrev=0` und stellt ihn über den `/public/info` Endpunkt bereit.

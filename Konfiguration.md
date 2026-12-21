# 🔧 Konfiguration

Die Konfiguration erfolgt ausschließlich über **Umgebungsvariablen**. Bei Docker werden sie aus der Datei `.env` gelesen (Vorlage: `.env.example`).

```bash
cp .env.example .env
```

---

## Erster Admin-Benutzer

Beim allerersten Start (leere `var/users.db`) legt das Backend einen Admin an:

| Variable | Bedeutung |
|---|---|
| `ADMIN_USER` | Benutzername (Standard: `admin`) |
| `ADMIN_PASS` | Passwort. Ist es leer, wird ein **zufälliges Initialpasswort** erzeugt und im Log ausgegeben. |

```bash
docker compose logs backend | grep -i pass
```

> ℹ️ `ADMIN_USER`/`ADMIN_PASS` wirken nur beim Anlegen. Spätere Passwortänderungen erfolgen in der Oberfläche unter **Einstellungen → Mein Profil**. Weitere Benutzer: siehe [Benutzer & Rechte](Benutzerverwaltung).

Eine Datei `users.json` gibt es nicht mehr – Benutzer und Passwort-Hashes liegen in `var/users.db`.

---

## Umgebungsvariablen

| Variable | Standard | Beschreibung |
|---|---|---|
| `SECRET_KEY` | – | Signiert die Session-Cookies. **Pflicht in Produktion/Docker** – ohne startet das Backend nicht. Lokal wird sonst pro Start ein temporärer Key erzeugt (alle Logins verfallen beim Neustart). |
| `ADMIN_USER` | `admin` | Name des ersten Admins |
| `ADMIN_PASS` | – | Passwort des ersten Admins (mind. 8 Zeichen) |
| `FLASK_ENV` / `ENV` | – | `production` erzwingt einen gesetzten `SECRET_KEY` (Name `FLASK_ENV` aus Kompatibilitätsgründen beibehalten) |
| `SESSION_COOKIE_SECURE` | `false` | `true` bei HTTPS – Cookie wird dann nur verschlüsselt übertragen |
| `SESSION_COOKIE_SAMESITE` | `lax` | SameSite-Attribut des Session-Cookies |
| `SESSION_TTL_HOURS` | `12` | Gültigkeit einer Anmeldung in Stunden |
| `CORS_ALLOWED_ORIGINS` | localhost-Varianten | Kommagetrennte Liste erlaubter Origins, z. B. `https://deine-domain.at` |
| `MAX_PDF_SIZE_BYTES` | `5242880` (5 MB) | Maximale Größe eines signierten Anmelde-PDFs |
| `MAX_CONTENT_LENGTH` | `12582912` (12 MB) | Maximale Größe einer Anfrage |
| `TRUST_PROXY_HEADERS` | `false` (Docker: `true`) | Nur auf `true` setzen, wenn **genau ein** vertrauenswürdiger Proxy vor dem Backend steht. Dann wird für Rate-Limits und Login-Sperre die IP aus `X-Forwarded-For` verwendet. In `docker-compose.yml` ist das nginx-Frontend dieser Proxy, daher steht es dort auf `true`. |
| `DISABLE_SELF_UPDATE` | `true` (Docker) | Schaltet die Update-Funktion in der Oberfläche ab |
| `DISABLE_SWAGGER_DOC` | `false` (Docker: `true`) | `true` blendet die Swagger-API-Doku (`/` und `/openapi.json`) aus. In `docker-compose.yml` standardmäßig aus; zum Entwickeln `DISABLE_SWAGGER_DOC=false` setzen. |

> ℹ️ In der mitgelieferten `docker-compose.yml` werden nur `SECRET_KEY`, `ADMIN_USER`, `ADMIN_PASS`, `CORS_ALLOWED_ORIGINS` und `SESSION_COOKIE_SECURE` aus `.env` an den Container durchgereicht. Für weitere Variablen den `environment:`-Block des Backends ergänzen.

---

## Ports

| Port | Dienst | Beschreibung |
|---|---|---|
| `80` | Frontend (Docker) | nginx – liefert die Seite aus und leitet `/api/` an das Backend weiter |
| `8000` | Frontend (lokal) | Python HTTP-Server |
| `5002` | Backend API | FastAPI/uvicorn; bei Docker nur auf `127.0.0.1` gebunden |

Ports in `docker-compose.yml` ändern:

```yaml
ports:
  - "8080:80"   # Frontend auf Port 8080 statt 80
```

---

## Versionierung

Die Version im Footer wird automatisch aus dem letzten **Git-Tag** gelesen:

```bash
git tag v1.2.0
git push origin v1.2.0
```

Das Backend liest den Tag beim Start (`git describe --tags --abbrev=0`) und stellt ihn über `GET /public/info` bereit. Im Docker-Image ist kein Git vorhanden – dort wird `v1.0.0` als Fallback angezeigt.

Admins sehen in der Oberfläche einen Hinweis, wenn auf GitHub ein neueres Release verfügbar ist.

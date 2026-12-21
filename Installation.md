# ⚙️ Installation & Hosting

Diese Seite richtet sich an **Hoster und Administratoren**, die den Multi-Race-Timer auf einem Server betreiben möchten.

---

## Methode 1: Docker (Empfohlen)

### Voraussetzungen
- [Docker](https://docs.docker.com/get-docker/) mit Docker Compose (Befehl `docker compose`)

### Schritte

```bash
# 1. Repository klonen
git clone https://github.com/EatingJan1/Multi-Race-Timer.git
cd Multi-Race-Timer

# 2. Konfiguration anlegen
cp .env.example .env
# In .env mindestens SECRET_KEY und ADMIN_PASS setzen – siehe "Konfiguration"

# 3. Container bauen und starten
docker compose up -d --build

# 4. Logs prüfen
docker compose logs -f
```

> ⚠️ Ohne gesetzten `SECRET_KEY` startet das Backend im Docker-Betrieb **nicht** (Absicht, siehe [Sicherheit](Sicherheit)).

Die App ist dann erreichbar unter:
- **Frontend:** `http://<server-ip>/`
- **API:** `http://<server-ip>/api/` (über nginx)

Das Backend ist zusätzlich auf `127.0.0.1:5002` gebunden – also nur vom Server selbst aus erreichbar, nicht von außen.

### Container stoppen

```bash
docker compose down
```

### Update auf neue Version

```bash
git pull
docker compose up -d --build
```

> ℹ️ Die Update-Funktion in der Admin-Oberfläche ist im Docker-Betrieb deaktiviert (`DISABLE_SELF_UPDATE=true`). Updates laufen immer über `git pull` und Neubau.

---

## Methode 2: Lokaler Start (Entwicklung / Test)

### Voraussetzungen
- [uv](https://docs.astral.sh/uv/) (`brew install uv` oder `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- Git

Python muss nicht separat installiert sein – `uv` lädt Python 3.14 bei Bedarf automatisch.

### Schritte

```bash
git clone https://github.com/EatingJan1/Multi-Race-Timer.git
cd Multi-Race-Timer
./start.sh
```

Die App ist dann erreichbar unter:
- **Frontend:** http://localhost:8000
- **Backend / Swagger:** http://localhost:5002

Das Skript
- beendet Prozesse, die noch auf Port 5002/8000 laufen,
- legt ein `venv` an (bzw. neu an, falls es eine andere Python-Version nutzt),
- installiert die Abhängigkeiten aus `backend/requirements.txt`,
- startet das Backend mit Auto-Reload (`uvicorn`) und das Frontend mit `python -m http.server`.

Beenden mit **Strg+C**.

> ℹ️ Wenn `ADMIN_PASS` nicht gesetzt ist, erzeugt das Backend beim ersten Start ein temporäres Initialpasswort und gibt es im Log aus.

### Self-Update (nur ohne Docker)

Bei einer Installation direkt auf dem Host kann ein Admin in der Oberfläche auf das neueste GitHub-Release aktualisieren. Das Backend prüft dabei das Frontend-Verzeichnis, verlangt einen sauberen Git-Arbeitsstand (keine uncommitteten Änderungen), checkt das Release-Tag aus und installiert die Abhängigkeiten neu. Danach muss das Backend neu gestartet werden.

---

## Datenpersistenz

Seit der Umstellung auf SQLite liegen die Daten in zwei Verzeichnissen:

```
var/
├── users.db              # Benutzer, Passwort-Hashes, Rechte
└── races.db              # Rennen, Einstellungen, Teilnehmer, PDF-Vorlagen
data/
└── signed/               # Signierte Anmeldeformulare (PDF)
    └── MeinRennen/
        └── 101_Max_Mustermann.pdf
```

Bei Docker sind beide Verzeichnisse als Volume eingebunden (`./data:/app/data`, `./var:/app/var`), die Daten bleiben bei Neustart und Neubau erhalten.

> ℹ️ **Migration von älteren Versionen:** Alte `data/<Rennen>.json`-Dateien und eine alte `var/users.json` werden beim ersten Start automatisch in die SQLite-Datenbanken übernommen.

### Backup

```bash
# Am besten bei gestopptem Backend, damit die SQLite-Dateien konsistent sind
docker compose stop backend
tar czf backup_$(date +%Y%m%d).tar.gz var/ data/
docker compose start backend
```

Einzelne Rennen lassen sich zusätzlich in der Oberfläche als `.race`-Datei sichern (siehe [Export](Export)).

---

## Reverse Proxy (HTTPS)

Für den produktiven Einsatz mit HTTPS gehört ein Reverse Proxy (z. B. Caddy, nginx, Traefik) vor den Frontend-Container. Da die API bereits über `/api/` im Frontend-Container läuft, reicht **eine** Weiterleitung auf Port 80:

### Beispiel: Caddy (automatisches HTTPS)

```
deine-domain.at {
    reverse_proxy localhost:80
}
```

### Beispiel: nginx mit Let's Encrypt

```nginx
server {
    listen 443 ssl;
    server_name deine-domain.at;

    ssl_certificate     /etc/letsencrypt/live/deine-domain.at/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/deine-domain.at/privkey.pem;

    client_max_body_size 12M;

    location / {
        proxy_pass http://localhost:80;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Mit HTTPS in `.env` außerdem setzen:

```bash
SESSION_COOKIE_SECURE=true
CORS_ALLOWED_ORIGINS=https://deine-domain.at
```

Das Frontend erkennt die API-Adresse automatisch (relativ über `/api`), eine Anpassung im JavaScript ist nicht mehr nötig.

> ℹ️ Wenn der vorgeschaltete Proxy den Frontend-Container auf einen anderen Port als 80 umleitet (z. B. `8080:80`), funktioniert das ebenfalls – das Frontend nutzt immer den aktuellen Origin plus `/api`.

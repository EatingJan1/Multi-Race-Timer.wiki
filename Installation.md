# ⚙️ Installation & Hosting

Diese Seite richtet sich an **Hoster und Administratoren**, die den Multi-Race-Timer auf einem Server betreiben möchten.

---

## Methode 1: Docker (Empfohlen)

Docker ist die einfachste und zuverlässigste Methode für den produktiven Betrieb.

### Voraussetzungen
- [Docker](https://docs.docker.com/get-docker/) installiert
- [Docker Compose](https://docs.docker.com/compose/install/) installiert

### Schritte

```bash
# 1. Repository klonen
git clone https://github.com/EatingJan1/Multi-Race-Timer.git
cd Multi-Race-Timer

# 2. (Optional) Konfiguration anpassen – siehe Seite "Konfiguration"

# 3. Container starten
docker-compose up -d

# 4. Logs prüfen
docker-compose logs -f
```

Die App ist dann erreichbar unter:
- **Frontend:** `http://<server-ip>/`
- **Backend API:** `http://<server-ip>:5002/`

### Container stoppen

```bash
docker-compose down
```

### Update auf neue Version

```bash
git pull
docker-compose down
docker-compose up -d --build
```

---

## Methode 2: Lokaler Start (Entwicklung / Test)

Für lokale Tests ohne Docker.

### Voraussetzungen
- Python 3.8+
- Git

### Schritte

```bash
git clone https://github.com/EatingJan1/Multi-Race-Timer.git
cd Multi-Race-Timer
./start.sh
```

Die App ist dann erreichbar unter:
- **Frontend:** http://localhost:8000
- **Backend:** http://localhost:5002

> ℹ️ Das Skript erstellt automatisch ein Python-`venv` und installiert alle Abhängigkeiten.

---

## Datenpersistenz

Alle Renndaten werden im Verzeichnis `data/` gespeichert:

```
data/
├── MeinRennen.json       # Renndaten (Teilnehmer, Zeiten, Einstellungen)
├── signed/               # Signierte Anmeldeformulare (PDF)
│   └── MeinRennen/
│       └── 1_Max_Mustermann.pdf
```

Bei Docker ist dieses Verzeichnis als Volume eingebunden (`./data:/app/data`), sodass die Daten auch nach einem Container-Neustart erhalten bleiben.

### Backup

```bash
# Einfaches Backup des data-Verzeichnisses
cp -r data/ data_backup_$(date +%Y%m%d)/
```

---

## Reverse Proxy (HTTPS mit nginx)

Für den produktiven Einsatz mit HTTPS empfiehlt sich ein Reverse Proxy wie nginx oder Caddy.

### Beispiel: nginx mit Let's Encrypt (Certbot)

```nginx
server {
    listen 443 ssl;
    server_name deine-domain.at;

    ssl_certificate /etc/letsencrypt/live/deine-domain.at/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/deine-domain.at/privkey.pem;

    # Frontend
    location / {
        proxy_pass http://localhost:80;
    }

    # Backend API
    location /race/ {
        proxy_pass http://localhost:5002/race/;
    }
    location /auth/ {
        proxy_pass http://localhost:5002/auth/;
    }
    location /public/ {
        proxy_pass http://localhost:5002/public/;
    }
}
```

> ⚠️ Wenn du HTTPS verwendest, musst du in `frontend/app.js` die API-Basis-URL anpassen (von `http://` auf `https://` bzw. relative Pfade).

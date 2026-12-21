# 🔒 Sicherheit

---

## Admin-Zugang

Ein Standardpasswort gibt es nicht mehr. Der erste Admin wird über `ADMIN_USER`/`ADMIN_PASS` angelegt; ohne `ADMIN_PASS` erzeugt das Backend ein zufälliges Initialpasswort und schreibt es ins Log (siehe [Konfiguration](Konfiguration)).

- Passwörter müssen mindestens **8 Zeichen** lang sein.
- Passwörter werden nur als Hash gespeichert (`scrypt`/`pbkdf2` über Werkzeug). Alte Klartext-Passwörter aus früheren Versionen werden beim Migrieren automatisch gehasht.
- Eigenes Passwort ändern: **Einstellungen → Mein Profil** (aktuelles Passwort nötig; andere Sitzungen werden dabei abgemeldet).

---

## Secret Key

Der `SECRET_KEY` signiert die Session-Cookies. Wer ihn kennt, kann sich als beliebiger Benutzer ausgeben.

- In Produktion/Docker verweigert das Backend den Start ohne `SECRET_KEY` (oder mit dem Platzhalter `change-me-before-production`).
- Ein Wechsel des Keys meldet alle Benutzer ab.

### Sicheren Key generieren

```bash
openssl rand -hex 32
# oder
python3 -c "import secrets; print(secrets.token_hex(32))"
```

---

## HTTPS

Für den produktiven Betrieb ist HTTPS **dringend empfohlen**, sonst gehen Passwörter und Session-Cookies im Klartext über das Netz. Einrichtung siehe [Installation → Reverse Proxy](Installation#reverse-proxy-https). Danach `SESSION_COOKIE_SECURE=true` setzen.

---

## Eingebaute Schutzmaßnahmen

| Maßnahme | Details |
|---|---|
| **Login-Rate-Limit** | max. 20 Login-Versuche pro Minute und IP |
| **Konto-Sperre** | nach 5 Fehlversuchen (IP + Benutzer) für 5 Minuten gesperrt |
| **Anmelde-Rate-Limit** | max. 10 öffentliche Anmeldungen pro Minute und IP |
| **Passwortänderung** | max. 10 Anfragen pro Minute und IP |
| **Größenlimits** | Anfragen max. 12 MB, signierte PDFs max. 5 MB; PDFs werden auf gültigen PDF-Header geprüft |
| **Eingabe-Prüfung** | Rennnamen, Tags, Zeitstempel, Dateinamen und Rechte werden serverseitig bereinigt; Pfade können das Datenverzeichnis nicht verlassen |
| **Formular-HTML** | das im Formular-Designer erstellte HTML wird serverseitig auf erlaubte Elemente gefiltert (keine Skripte, Event-Handler oder `javascript:`-Links), auch bei schon gespeicherten Formularen |
| **Rechte pro Rennen** | Manager können auch pro Rennen nur Rechte vergeben, die sie für dieses Rennen selbst haben |
| **Kiosk-Key** | zufälliges Token pro Rennen, zeitkonstant verglichen, nie in öffentlichen Antworten enthalten |
| **Security-Header** | nginx: CSP (Skripte nur von der eigenen Seite und festen CDNs, kein `unsafe-inline`/`unsafe-eval`), HSTS (wirkt, sobald die Seite per HTTPS ausgeliefert wird), X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy – für alle Seiten, Skripte und Styles; Backend zusätzlich COOP |
| **CDN-Bibliotheken** | feste Versionen mit Integritätsprüfung (SRI): eine veränderte Datei auf dem CDN wird vom Browser nicht ausgeführt |
| **Container** | `no-new-privileges`, Backend-Port nur lokal gebunden |

> ℹ️ Die Rate-Limits liegen im Speicher des Backend-Prozesses. Das Backend läuft daher bewusst mit **einem** Worker; ein Neustart setzt die Zähler zurück.

Hinter einem eigenen Reverse Proxy sieht das Backend sonst nur die IP des Proxys. Bei genau einem vertrauenswürdigen Proxy davor kann `TRUST_PROXY_HEADERS=true` gesetzt werden, damit die echte Client-IP aus `X-Forwarded-For` zählt. Im Docker-Setup ist das bereits gesetzt (nginx ist der Proxy). Ohne diese Einstellung würden sich alle Besucher eine IP teilen – fünf falsche Logins von irgendwem würden dann auch den echten Admin für fünf Minuten aussperren. Steht vor nginx noch ein weiterer Proxy (z. B. für HTTPS), muss nginx die echte IP von dort übernehmen (`real_ip`-Modul).

---

## Datei-Sicherheit

- `var/users.db` enthält Benutzer und Passwort-Hashes – nicht weitergeben, nicht in Git einchecken (`var/` und `data/` sind in `.gitignore`).
- `var/races.db` und `data/` enthalten personenbezogene Daten (Namen, Zeiten, Kategorien) – regelmäßig sichern.
- `data/signed/` enthält Unterschriften der Teilnehmer.
- `.env` enthält den `SECRET_KEY` und das Admin-Passwort.

---

## Zugriffskontrolle

### Öffentliche Endpunkte (ohne Login)

| Endpunkt | Beschreibung |
|---|---|
| `GET /public/info` | App-Version, Laufzeitumgebung |
| `GET /public/time` | Serverzeit für den Uhrabgleich der Geräte |
| `GET /public/races` | Rennen für die Startseite (ohne Ausgeblendet, Privat/Vorbereitung und Kiosk) |
| `GET /public/race/<rennen>` | Einstellungen, Teilnehmer nur bei **Beendet** (Ausgeblendet/Vorbereitung → nur eingeloggt, Kiosk → nur mit Key) |
| `GET /public/settings/<rennen>` | nur Einstellungen, gleiche Regeln |
| `GET /public/results/<rennen>` | Ergebnisse – nur bei Status **Beendet** |
| `POST /public/register/<rennen>` | Anmeldung – nur bei **Anmeldung offen** oder **Kiosk** (mit Key); bei Vorbereitung nur eingeloggt |
| `POST /public/kiosk/register/<rennen>` | Kiosk-Einstellungen mit Key abrufen (ohne Teilnehmernamen) |
| `GET /public/template/<rennen>` | PDF-Vorlage des Anmeldeformulars (Ausgeblendet/Vorbereitung → nur eingeloggt) |

### Geschützte Endpunkte

Alle Endpunkte unter `/race/` und `/auth/users`, `/auth/profile`, `/auth/update/*` erfordern einen Login **und** die passende Berechtigung (z. B. `can_start` für Start, `can_edit_settings` für Einstellungen). Details: [Benutzer & Rechte](Benutzerverwaltung).

Die vollständige API-Beschreibung zeigt die Swagger-Oberfläche unter `http://<server>:5002/`. Im Docker-Setup ist sie standardmäßig aus (`DISABLE_SWAGGER_DOC=true`).

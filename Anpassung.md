# 🎨 Anpassung & Branding

Diese Seite erklärt, wie du das Erscheinungsbild des Multi-Race-Timers an deine Organisation anpassen kannst.

---

## Logo austauschen

Das Logo wird auf der Startseite, im Admin-Bereich und als App-Icon (PWA) verwendet.

### Schritte

1. Erstelle dein Logo als **PNG-Datei** (empfohlen: quadratisch, mindestens 512×512 px)
2. Benenne die Datei `logo.png`
3. Ersetze die Datei im Verzeichnis `frontend/`:

```bash
cp /pfad/zu/deinem/logo.png frontend/logo.png
```

4. Starte den Server neu (bei Docker: `docker-compose restart frontend`)

> ℹ️ Das Logo wird auch als **Favicon** und **PWA-Icon** verwendet. Für beste Ergebnisse ein quadratisches Bild mit transparentem Hintergrund verwenden.

---

## App-Name ändern

Der App-Name erscheint im Browser-Tab und in der PWA-Installation.

### `frontend/index.html`

```html
<title>Mein Vereins-Timer</title>
```

### `frontend/manifest.json`

```json
{
  "name": "Mein Vereins-Timer",
  "short_name": "Timer"
}
```

---

## Farben & Design anpassen

Das gesamte Farbschema ist über CSS-Variablen in `frontend/style.css` steuerbar:

```css
:root {
    --bg-dark: #0f172a;        /* Hintergrundfarbe */
    --card-bg: #1e1b4b;        /* Karten-Hintergrund */
    --primary: #6366f1;        /* Primärfarbe (Lila) */
    --accent-blue: #3b82f6;    /* Akzentfarbe Blau */
    --accent-green: #22c55e;   /* Start-Button */
    --accent-red: #ef4444;     /* Stop-Button */
    --text-main: #f8fafc;      /* Haupttextfarbe */
    --text-muted: #94a3b8;     /* Gedämpfte Textfarbe */
}
```

**Beispiel: Vereinsfarben Rot/Weiß**

```css
:root {
    --primary: #cc0000;
    --accent-blue: #ff4444;
}
```

---

## Impressum & Datenschutz befüllen

Die Seiten `frontend/impressum.html` und `frontend/datenschutz.html` enthalten Platzhalter, die du ausfüllen musst:

| Platzhalter | Beschreibung |
|---|---|
| `[Name des Vereins/Unternehmens]` | Vollständiger rechtlicher Name |
| `[Straße Hausnummer]` | Adresse |
| `[PLZ Ort]` | Postleitzahl und Ort |
| `[E-Mail-Adresse]` | Kontakt-E-Mail |
| `[ZVR-Nummer einfügen]` | Nur für Vereine: ZVR-Zahl |

Im Impressum sind drei Varianten vorbereitet (Verein, Unternehmen, Privatperson). Aktiviere die passende Variante, indem du die HTML-Kommentare (`<!-- -->`) entsprechend verschiebst.

---

## Startseiten-Text anpassen

Der Untertitel auf der öffentlichen Startseite befindet sich in `frontend/index.html`:

```html
<p class="hero-subtitle">Alle Rennen im Überblick. Melde dich jetzt an oder verfolge die Ergebnisse.</p>
```

---

## PWA (Progressive Web App)

Die App kann auf Smartphones und Tablets als vollwertige App installiert werden.

### `frontend/manifest.json` anpassen

```json
{
  "name": "Mein Vereins-Timer",
  "short_name": "Timer",
  "theme_color": "#cc0000",
  "background_color": "#0f172a",
  "display": "standalone",
  "start_url": "/"
}
```

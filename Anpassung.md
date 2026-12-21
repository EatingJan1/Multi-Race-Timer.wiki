# 🎨 Anpassung & Branding

Diese Seite erklärt, wie du das Erscheinungsbild des Multi-Race-Timers an deine Organisation anpassen kannst. Nach Änderungen am Frontend bei Docker neu bauen:

```bash
docker compose up -d --build frontend
```

---

## Logo & Icons austauschen

Logo, Favicon und PWA-Icons liegen im Ordner `frontend/icons/`:

| Datei | Verwendung |
|---|---|
| `icon-16.png`, `icon-32.png`, `icon-48.png` | Favicon; `icon-48.png` ist auch das Logo in der Kopfzeile |
| `icon-192.png`, `icon-512.png` | PWA-Icons und Apple-Touch-Icon |
| `icon-3000.png` | Hochauflösende Vorlage |

### Schritte

1. Erstelle dein Logo als **quadratisches PNG** mit transparentem Hintergrund (mindestens 512×512 px)
2. Exportiere es in den oben genannten Größen und ersetze die Dateien in `frontend/icons/` (Dateinamen beibehalten)
3. Frontend neu bauen bzw. Browser-Cache leeren

> ℹ️ Logos für einzelne Ergebnislisten oder Anmeldeformulare brauchen keine Dateiänderung – sie werden direkt im [Export-Menü](Export) bzw. im [Formular-Designer](Kiosk-Modus#anmeldeformular-gestalten-formular-designer) hochgeladen.

---

## App-Name ändern

Der App-Name erscheint im Browser-Tab und bei der PWA-Installation.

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

> ⚠️ Die Update-Prüfung (Self-Update ohne Docker) warnt, wenn `short_name` im Manifest vom Standard abweicht, und verlangt dann eine Bestätigung.

---

## Farben & Design anpassen

Das Farbschema ist über CSS-Variablen in `frontend/css/variables.css` steuerbar. Die übrigen Stylesheets liegen ebenfalls in `frontend/css/` und werden in `index.html` einzeln per `<link>` eingebunden (Impressum und Datenschutz laden nur die nötigen):

```css
:root {
    --bg-dark: #0f172a;        /* Hintergrundfarbe */
    --card-bg: #1e1b4b;        /* Karten-Hintergrund */
    --primary: #6366f1;        /* Primärfarbe (Indigo) */
    --accent-blue: #3b82f6;    /* Akzentfarbe Blau / Info */
    --accent-green: #22c55e;   /* Start-Button / Erfolg */
    --accent-red: #ef4444;     /* Stop-Button / Fehler */
    --accent-orange: #f59e0b;  /* Warnungen */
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

Die Seiten `frontend/impressum.html` und `frontend/datenschutz.html` enthalten Platzhalter in eckigen Klammern, die du ausfüllen musst – Details auf der Seite [Impressum & Datenschutz](Rechtliches).

---

## Startseiten-Text anpassen

Der Untertitel auf der öffentlichen Startseite befindet sich in `frontend/index.html`:

```html
<p class="hero-subtitle">Alle Rennen in einem klaren Live-Portal. Anmeldung, Teilnehmerliste und Ergebnisse in einem modernen Ablauf.</p>
```

---

## PWA (Progressive Web App)

Die App kann auf Smartphones und Tablets als App installiert werden (Browser-Menü → „Zum Startbildschirm hinzufügen").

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

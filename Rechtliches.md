# ⚖️ Rechtliches (Impressum & Datenschutz)

Diese Seite richtet sich an **Betreiber** der App, die sie öffentlich zugänglich machen.

---

## Impressum

In Österreich ist ein Impressum für öffentlich zugängliche Webseiten nach **§ 5 ECG** (E-Commerce-Gesetz) und **§ 25 Mediengesetz** verpflichtend, in Deutschland nach **§ 5 DDG**.

Die App enthält eine vorgefertigte Impressum-Seite unter `frontend/impressum.html` mit drei Varianten:

| Variante | Für wen |
|---|---|
| **A: Eingetragener Verein** | Sportvereine (Standard, aktiv) |
| **B: Unternehmen / Gewerbetreibender** | Firmen mit Rechtsform, Firmenbuch/Handelsregister, UID |
| **C: Privatperson** | Privatpersonen ohne gewerbliche Tätigkeit |

### Variante wechseln

Die Varianten B und C sind in `frontend/impressum.html` in HTML-Kommentare (`<!--` … `-->`) eingeschlossen. Zum Wechseln die Kommentarzeichen um die gewünschte Variante entfernen und Variante A auskommentieren:

```html
<!--
<div class="impressum-section" id="variant-firma">
    ...
</div>
-->
```

### Pflichtangaben ausfüllen

Die Vorlage ist länderneutral formuliert. Ersetze alle Platzhalter in eckigen Klammern, z. B.:

| Platzhalter | Beispiel |
|---|---|
| `[Vollständiger Vereinsname laut Satzung]` | Laufverein Musterstadt |
| `[Vereinsregisternummer / ZVR-Zahl / VR-Nummer je nach Land]` | ZVR 123456789 |
| `[Ort der Hauptniederlassung, Land]` | Wien, Österreich |
| `[Name]` (Vorsitz / Stellvertretung) | Max Mustermann |
| `[Straße, PLZ, Ort, Land]` | Musterstraße 1, 1010 Wien, Österreich |
| `[E-Mail-Adresse]` | kontakt@meinverein.at |
| `[Zuständige Behörde gemäß nationalem Vereinsrecht]` | Landespolizeidirektion Wien |
| `[Nationales Vereinsgesetz …]` | Vereinsgesetz 2002 (AT) |

---

## Datenschutzerklärung (DSGVO)

Die App verarbeitet personenbezogene Daten (Namen, Kategorien, Zeiten, Unterschriften der Teilnehmer) und benötigt daher eine **Datenschutzerklärung gemäß DSGVO**.

Die vorgefertigte Seite `frontend/datenschutz.html` deckt folgende Punkte ab:

1. **Verantwortlicher** (Art. 13 Abs. 1 lit. a)
2. **Erhobene Daten und Zwecke** – Serverprotokolle, Anmeldedaten, öffentliche Ergebnislisten, Admin-Sessions (Cookies)
3. **Empfänger der Daten**
4. **Betroffenenrechte** (Art. 15–22)
5. **Zuständige Datenschutzbehörde** (Art. 77)
6. **Hosting & Datensicherheit**
7. **Aktualität der Erklärung**

### Pflichtangaben ausfüllen

Abschnitt 1 (Verantwortlicher):

```html
[Name des Vereins / Unternehmens / Person]
[Straße Hausnummer]
[PLZ Ort, Land]
E-Mail: [E-Mail-Adresse]
```

Abschnitt 6 (Hosting):

```html
Diese Webseite wird auf [Eigenem Server / Name des Hosters, Land] gehostet.
```

### Externe Dienste prüfen

Das Frontend lädt Bibliotheken und Schriften von Drittanbietern. Dabei wird die IP-Adresse der Besucher an diese Anbieter übertragen:

| Anbieter | Zweck |
|---|---|
| jsDelivr (`cdn.jsdelivr.net`) | PDF-Erzeugung, Unterschriften-Feld |
| SheetJS (`cdn.sheetjs.com`) | Excel-Export und -Import (nur im Admin-Bereich) |
| cdnjs / Cloudflare (`cdnjs.cloudflare.com`) | PDF-Vorschau (pdf.js), QR-Code-Bibliothek (nur im Admin-Bereich) |
| Iconify (`code.iconify.design`, Icon-API) | Symbole |
| Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`) | Schriftarten |

Diese Dienste werden in der mitgelieferten Datenschutzerklärung **nicht** genannt. Entweder in Abschnitt 3 (Empfänger) ergänzen oder die Dateien selbst hosten.

---

## Wichtiger Hinweis

> ⚠️ Die bereitgestellten Vorlagen sind eine **Orientierungshilfe** und ersetzen keine Rechtsberatung. Für eine verbindliche Prüfung wende dich an einen Anwalt oder deine Interessenvertretung (z. B. WKO).


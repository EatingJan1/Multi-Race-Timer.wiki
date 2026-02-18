# ⚖️ Rechtliches (Impressum & Datenschutz)

Diese Seite richtet sich an **Betreiber** der App, die sie öffentlich zugänglich machen.

---

## Impressum (Österreich, ECG)

Gemäß **§ 5 ECG** (E-Commerce-Gesetz) und **§ 25 Mediengesetz** ist ein Impressum für öffentlich zugängliche Webseiten in Österreich verpflichtend.

Die App enthält eine vorgefertigte Impressum-Seite unter `frontend/impressum.html` mit drei Varianten:

| Variante | Für wen |
|---|---|
| **A: Verein** | Sportvereine mit ZVR-Zahl (Standard, aktiv) |
| **B: Unternehmen** | Gewerbetreibende mit UID-Nummer |
| **C: Privatperson** | Privatpersonen ohne gewerbliche Tätigkeit |

### Variante aktivieren

Öffne `frontend/impressum.html` und entferne die HTML-Kommentare (`<!-- -->`) um die gewünschte Variante:

```html
<!-- Variante B aktivieren: Kommentare entfernen -->
<div class="impressum-section" id="variant-firma">
    ...
</div>
```

### Pflichtangaben ausfüllen

Ersetze alle Platzhalter in eckigen Klammern:

| Platzhalter | Beispiel |
|---|---|
| `[Vollständiger Name laut Statuten]` | Laufverein Musterstadt |
| `[ZVR-Nummer einfügen]` | 123456789 |
| `[Ort der Hauptniederlassung]` | Wien |
| `[Name]` (Obmann etc.) | Max Mustermann |
| `[Straße, PLZ, Ort]` | Musterstraße 1, 1010 Wien |
| `[E-Mail-Adresse]` | kontakt@meinverein.at |

---

## Datenschutzerklärung (DSGVO)

Die App verarbeitet personenbezogene Daten (Namen, Zeiten der Teilnehmer) und benötigt daher eine **Datenschutzerklärung gemäß DSGVO**.

Die vorgefertigte Seite `frontend/datenschutz.html` deckt folgende Punkte ab:

1. **Verantwortlicher** – Deine Kontaktdaten
2. **Datenerhebung** – Serverlog-Daten und Anmeldedaten
3. **Ergebnislisten** – Rechtsgrundlage für die Veröffentlichung
4. **Speicherdauer** – Wie lange Daten gespeichert werden
5. **Betroffenenrechte** – Auskunft, Löschung, Widerspruch (Art. 15–21 DSGVO)
6. **Hosting** – Wo die Daten gespeichert werden

### Pflichtangaben ausfüllen

In `frontend/datenschutz.html` unter **Abschnitt 1 (Verantwortlicher)**:

```html
[Name des Vereins/Unternehmens]
[Straße Hausnummer]
[PLZ Ort]
E-Mail: [E-Mail-Adresse]
```

Unter **Abschnitt 6 (Hosting)**:

```html
Diese Webseite wird auf [Eigenem Server / Name des Hosters einfügen] gehostet.
```

---

## Wichtiger Hinweis

> ⚠️ Die bereitgestellten Vorlagen sind eine **Orientierungshilfe** und ersetzen keine Rechtsberatung. Für eine verbindliche rechtliche Prüfung wende dich an einen Anwalt oder die Wirtschaftskammer Österreich (WKO).

**Nützliche Links:**
- [WKO Impressum-Generator](https://www.wko.at/service/wirtschaftsrecht-gewerberecht/muster-impressum.html)
- [Datenschutzbehörde Österreich](https://www.dsb.gv.at/)
- [RIS – Rechtsinformationssystem](https://www.ris.bka.gv.at/)

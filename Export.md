# 📤 Export & Drucken

---

## Export-Menü öffnen

Klicke in der Steuerleiste auf das **Export-Symbol** oder drücke **Strg + P** (bzw. **⌘ + P**) – die Tastenkombination öffnet in der App das Export-Menü statt des normalen Browser-Drucks.

---

## PDF (Druckansicht)

Erzeugt eine druckfertige Ergebnisliste.

1. Klicke auf **„Druckansicht (PDF)"**
2. Optional: Lade ein **Wettbewerbs-Logo** hoch (wird oben auf der Liste angezeigt)
3. Wähle eine **Kategorie** zum Filtern (oder „Alle")
4. Wähle die **Sortierung** (Platzierung, Startnummer, Name, Startzeit)
5. Wähle die **Spalten**, die im Export erscheinen sollen
6. Der Browser-Druckdialog öffnet sich – wähle „Als PDF speichern"

---

## Excel (.xlsx)

Exportiert die Teilnehmer mit den gewählten Spalten (z. B. Platz, Startnummer, Name, Kategorien, Startzeit, Endzeit, Dauer, Rückstand) als Excel-Datei.

1. Klicke auf **„Excel (.xlsx) herunterladen"**

---

## CSV

Wie Excel, aber als kommagetrennte Textdatei (kompatibel mit allen Tabellenkalkulationen).

1. Klicke auf **„CSV herunterladen"**

---

## Full Backup (.race)

Exportiert alle Daten des Rennens (Teilnehmer, Zeiten, Einstellungen) als `<Rennname>.race`-Datei.

1. Klicke auf **„Full Backup (.race) exportieren"**

### Backup importieren

1. Klicke auf das **Import-Symbol** (Neu-Button)
2. Wähle eine `.race`-Datei aus
3. Teilnehmer, Zeiten und Einstellungen werden wiederhergestellt

> ℹ️ Für eine Sicherung des gesamten Systems (alle Rennen, Benutzer, PDFs) siehe [Installation → Backup](Installation#backup).

---

## Signierte PDFs (Anmeldeformulare)

Wenn Teilnehmer sich online oder über den Kiosk-Modus angemeldet haben, wird ein signiertes PDF gespeichert.

### Herunterladen

1. Aktiviere den **Bearbeitungs-Modus**
2. Klicke in der Zeile des Teilnehmers auf das ✉️-Symbol
3. Das PDF öffnet sich in einem neuen Tab

Zum Herunterladen ist das Recht `can_see_all` (oder Admin) nötig.

### Speicherort (Server)

```
data/signed/<Rennname>/<Startnummer>_<Name>.pdf
```

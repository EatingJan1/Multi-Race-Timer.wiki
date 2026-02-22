# 👤 Benutzerhandbuch

Diese Seite richtet sich an **Anwender** (Zeitnehmer, Veranstalter), die das System im Alltag bedienen.

---

## 1. Anmelden

1. Öffne die App-URL im Browser
2. Klicke auf **„Admin Login"** (oben rechts auf der Startseite)
3. Gib Benutzername und Passwort ein
4. Du wirst automatisch zur Admin-Oberfläche weitergeleitet

---

## 2. Rennen erstellen

1. Klicke auf das **„+"** (Neu) Symbol in der Steuerleiste
2. Wähle Hochladen oder Leere Tabelle und vergebe einen namen
3. Das Rennen erscheint in der Auswahlliste

### Per CSV/Excel importieren

1. Klicke auf das **Import-Symbol** (Neu-Button)
2. Wähle eine `.csv` oder `.xlsx` Datei aus
3. Bei `.xlsx` müssen die Spalten Überschriften haben:
   - `Name` oder `Full Name` → Name
   - `Startnummer`, `Startnr.` oder `#` → Startnummer
   - `Kategorie` oder `Tags` → Kategorien
4. Bei `.csv` ist werden keine Überschriften verwendet
   - Erste Spalte → Name
   - Zweite Spalte → Startnummer
   - Dritte Spalte → Kategorien


---

## 3. Teilnehmer verwalten

### Manuell hinzufügen

1. Aktiviere den **Bearbeitungs-Modus** (Zahnrad → Bearbeitungs-Modus einschalten)
2. Klicke auf **„+ Teilnehmer hinzufügen"**
3. Fülle Name, Startnummer und Kategorien aus



### Teilnehmer bearbeiten

Im Bearbeitungs-Modus erscheint in jeder Zeile ein ✏️-Symbol.

---

## 4. Zeiten erfassen

### Ablauf

1. Wähle einen Teilnehmer aus der Liste (Klick auf die Zeile oder Pfeiltasten)
2. Der Teilnehmer erscheint im **Aktiv-Bereich** oben
3. Drücke **„START DRÜCKEN"** → Startzeit wird gespeichert
4. Drücke **„STOP DRÜCKEN"** → Endzeit und Dauer werden berechnet

`Start und Stop kann auch über die Leertaste aktiviert werden´

### Verzögerter Start (Beep-Countdown)

Aktiviere im Einstellungs-Menü **„Verzögerter Start"**. Nach dem Drücken ertönt ein Countdown-Beep, bevor die Zeit läuft.

### Zeiten manuell korrigieren

Im Bearbeitungs-Modus kannst du Start- und Endzeiten direkt in der Tabelle bearbeiten.
**⚠️ Coming soon **

---

## 5. Kategorien (Tags) filtern

Über das **Kategorien-Dropdown** in der Steuerleiste kannst du die Tabelle nach einer Kategorie filtern (z.B. nur „U18" anzeigen).

---

## 6. Renn-Status verwalten

Im Einstellungs-Menü (Zahnrad) → **„Status des Rennens"**:

| Status | Beschreibung |
|---|---|
| **Vorbereitung (Privat)** | Rennen ist nur für Admins sichtbar |
| **Kiosk Modus** | Anmeldung nur im Kiosk Modus möglich |
| **Anmeldung Offen** | Öffentliche Anmeldung ist möglich |
| **Anmeldung geschlossen** | Anmeldung gesperrt, Teilnehmerliste öffentlich |
| **Rennen Beendet** | Ergebnisliste ist öffentlich einsehbar |
| **Versteckt** | Rennen ist nirgendwo sichtbar |

---

## 7. Anmeldung

Über das Einstellungs-Menü kann du dir dein eigenes Anmelde Formular konfigurieren.

Über dieses können ein Startnummer Bereich festgelegt werden, Name usw. Automatisch ins Rennen Eingepflegt werden.
Die Formulare können dann im Bearbeitungsbereich aufgerufen werden.


## 8. Spalten konfigurieren

Im Einstellungs-Menü kannst du Spalten ein-/ausblenden und per **Drag & Drop** neu anordnen.

---

## 9. Abmelden

Einstellungs-Menü (Zahnrad) → **„Abmelden"**

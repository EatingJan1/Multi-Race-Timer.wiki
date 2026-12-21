# 👤 Benutzerhandbuch

Diese Seite richtet sich an **Anwender** (Zeitnehmer, Veranstalter), die das System im Alltag bedienen. Welche Funktionen sichtbar sind, hängt von den eigenen Rechten ab (siehe [Benutzer & Rechte](Benutzerverwaltung)).

---

## 1. Anmelden

1. Öffne die App-URL im Browser
2. Klicke auf **„Admin Login"** (oben rechts auf der Startseite)
3. Gib Benutzername und Passwort ein
4. Du wirst zur Admin-Oberfläche weitergeleitet

Eine Anmeldung bleibt standardmäßig 12 Stunden gültig. Läuft sie ab, erscheint das Login-Fenster automatisch wieder.

---

## 2. Rennen erstellen

Klicke in der Steuerleiste auf **„Neu"** und wähle:

- **Leere Tabelle erstellen** → Namen vergeben (z. B. `Lauf_2026`), Teilnehmer danach manuell eintragen
- **CSV/XLSX Import** → Datei hochladen; der Dateiname wird zum Rennnamen, die Teilnehmer werden übernommen (siehe unten)

Das Rennen erscheint anschließend in der Auswahlliste.

> ℹ️ Leerzeichen und Sonderzeichen im Namen werden automatisch durch Unterstriche ersetzt.

---

## 3. Teilnehmer verwalten

### Manuell hinzufügen

1. Aktiviere den **Bearbeitungs-Modus** (Einstellungen → Bearbeitungs-Modus)
2. Klicke auf **„+ Teilnehmer hinzufügen"**
3. Fülle Name, Startnummer und Kategorien aus

### Per CSV/Excel importieren

1. Klicke auf **„Neu" → „CSV/XLSX Import"** (neues Rennen) bzw. auf den Import im geöffneten Rennen (Teilnehmer ergänzen) und wähle eine `.csv`- oder `.xlsx`-Datei
2. Die **erste Zeile muss Spaltenüberschriften** enthalten (bei CSV getrennt durch `,` oder `;`). Erkannt werden:
   - `Name` oder `Full Name` → Name
   - `Startnummer`, `Startnr.` oder `#` → Startnummer
   - `Kategorie` oder `Tags` → Kategorien (getrennt durch Komma oder Leerzeichen)
   - `Dauer`, `Duration` oder `Zeit` → bereits bekannte Zeit (optional)
3. In der **Vorschau** wählst du aus, welche Personen übernommen werden. Bereits vergebene Startnummern werden auf die nächste freie Nummer im Startnummern-Bereich umgelegt.

### Teilnehmer bearbeiten

Im Bearbeitungs-Modus erscheint in jeder Zeile ein ✏️-Symbol. Dort lassen sich Name, Startnummer, Kategorien und Zeiten ändern.

---

## 4. Zeiten erfassen

### Ablauf

1. Wähle einen Teilnehmer aus der Liste (Klick auf die Zeile oder **Pfeiltasten ↑/↓**)
2. Der Teilnehmer erscheint im **Aktiv-Bereich** oben, die laufende Zeit wird live angezeigt
3. Drücke **„START"** → Startzeit wird gespeichert
4. Drücke **„STOP"** → Endzeit und Dauer werden berechnet
5. Statt der Buttons kann auch die **Leertaste** verwendet werden (Start bzw. Stop)
6. Nach dem Stoppen springt die Auswahl automatisch zum nächsten Teilnehmer (nach Startnummer), der noch keine Endzeit hat

Wird ein bereits beendeter Teilnehmer erneut gestartet, beginnt ein neuer Lauf (alte End-Zeit und Dauer werden verworfen).

Die Tabelle aktualisiert sich alle 2 Sekunden von selbst – mehrere Zeitnehmer können also gleichzeitig an verschiedenen Geräten arbeiten (z. B. einer am Start, einer im Ziel). Ist der Tab im Hintergrund, pausiert die Aktualisierung und holt beim Zurückkehren sofort nach.

Wird währenddessen auf einem Gerät die Tabelle bearbeitet (Name, Kategorie, Löschen …), gehen Zeiten, die ein anderes Gerät inzwischen gestoppt hat, und neue Online-Anmeldungen dabei nicht verloren.

**Uhrzeit der Geräte:** Alle Geräte rechnen mit der Uhrzeit des Servers, nicht mit ihrer eigenen. Beim Öffnen und danach alle 5 Minuten gleicht jedes Gerät seine Uhr automatisch ab. Start am einen und Stopp am anderen Gerät ergeben so eine korrekte Laufzeit, auch wenn die Geräteuhren unterschiedlich gehen. Weicht eine Geräteuhr mehr als 2 Sekunden ab, erscheint ein Hinweis; die Zeiten werden trotzdem korrigiert. Wie genau der Abgleich ist, zeigt der Tooltip über der großen Zeitanzeige.

### Verzögerter Start (Beep-Countdown)

Aktiviere in den Einstellungen **„Verzögerter Start"**. Nach dem Drücken auf Start ertönt ein Countdown-Signal, Nach drei kurzen Pieptönen kommt ein langer, hoher „Go“-Ton – genau in diesem Moment startet die Zeit. Die Startzeit wird aus der tatsächlichen Wiedergabe des Tons berechnet; Verzögerungen beim Abspielen oder ein langsames Gerät verschieben sie nicht. Kann der Ton nicht abgespielt werden, erscheint ein Hinweis und die Zeit startet ohne Ton nach 3 Sekunden.

> Bei Bluetooth-Lautsprechern kommt der Ton technisch bedingt etwas später aus dem Lautsprecher (oft 0,1–0,3 s). Für genaue Starts einen kabelgebundenen oder den eingebauten Lautsprecher verwenden.

### Zeiten manuell korrigieren

Im Bearbeitungs-Modus lassen sich Start-/Endzeit oder direkt die Dauer eines Teilnehmers bearbeiten. Über das Symbol neben der Dauer kann eine manuell eingetragene Dauer gelöscht werden – sie wird dann wieder aus den Zeitstempeln berechnet.

---

## 5. Kategorien (Tags) filtern

Über das **Kategorien-Dropdown** in der Steuerleiste kannst du die Tabelle nach einer Kategorie filtern (z. B. nur „U18").

---

## 6. Renn-Status verwalten

Einstellungen → **Renn-Einstellungen → „Status des Rennens"**:

| Status | Startseite | Anmeldung | Teilnehmer-/Ergebnisliste |
|---|---|---|---|
| **Privat/Vorbereitung** | nicht sichtbar | nur eingeloggt (zum Testen) | nur für eingeloggte Benutzer |
| **Anmeldung Offen** | sichtbar | öffentlich möglich | – |
| **Kiosk Anmeldung** | nicht sichtbar | nur über den Kiosk-Link (siehe [Kiosk-Modus](Kiosk-Modus)) | – |
| **Anmelde-Stopp** | sichtbar | gesperrt | – |
| **Ausgeblendet** | nicht sichtbar | gesperrt | nur für eingeloggte Benutzer |
| **Beendet** | sichtbar unter Ergebnissen | gesperrt | offizielle Ergebnisliste öffentlich |

Teilnehmernamen sind für Besucher erst bei **Beendet** sichtbar. Eingeloggte Benutzer können ein Rennen in Vorbereitung über die Vorschau weiterhin ansehen und testweise anmelden.

### Startnummern-Bereich

Unter **Startnummern Bereich (Von – Bis)** legst du fest, welche Nummern bei Online-/Kiosk-Anmeldung und beim Import automatisch vergeben werden. Es wird immer die niedrigste freie Nummer genommen. Ist der Bereich voll, schlägt die Anmeldung mit einer Meldung fehl.

---

## 7. Wertung

Unter **Event & Anmeldung → Statistik & Wertung** wählst du, wie die öffentliche Rangliste berechnet wird: **Bestzeit** und/oder **Durchschnitt**.

---

## 8. Spalten konfigurieren

Unter **Tabellen-Konfiguration** kannst du Spalten (Startnr., Name, Status, Startzeit, Dauer, Endzeit, Platz, Rückstand) ein-/ausblenden und per **Drag & Drop** neu anordnen. Startnummer, Name und Status sind Pflichtspalten.

---

## 9. Abmelden

Einstellungen → **„Abmelden"**

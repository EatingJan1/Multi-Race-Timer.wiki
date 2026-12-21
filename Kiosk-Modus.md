# 📱 Kiosk-Modus (Selbst-Anmeldung)

Der Kiosk-Modus ermöglicht es Teilnehmern, sich selbst auf einem Tablet vor Ort anzumelden, ohne dass ein Admin daneben stehen muss. Der Zugang ist durch einen geheimen Schlüssel (Kiosk-Key) pro Rennen geschützt.

---

## Kiosk-Modus starten

1. Wähle das gewünschte Rennen aus
2. Setze den Status auf **„Kiosk Anmeldung"** (Einstellungen → Renn-Einstellungen) und speichere
3. Unter **Event & Anmeldung → Tablet-Kiosk Modus**:
   - **Starten** öffnet das Anmeldeformular in einem neuen Tab – ideal direkt auf dem Tablet
   - **Show QR** zeigt einen QR-Code mit dem Kiosk-Link zum Scannen und einen Button zum Kopieren des Links. Der QR-Code wird direkt im Browser erzeugt; der Link mit dem Kiosk-Key geht an keinen fremden Dienst.

Beim ersten Start wird für das Rennen automatisch ein zufälliger Kiosk-Key erzeugt (Recht `can_edit_settings` nötig). Der Link hat die Form:

```
https://deine-domain.at/?k=<rennname-kodiert>&y=<kiosk-key>
```

> ⚠️ Wer den Link kennt, kann sich für das Rennen anmelden. Gib ihn nur an Geräte weiter, die vor Ort stehen.

Rennen mit Status **Kiosk Anmeldung** erscheinen nicht auf der öffentlichen Startseite.

---

## Verhalten im Kiosk-Modus

- Der **Zurück-Button** und der Seitenkopf sind ausgeblendet
- Nach erfolgreicher Anmeldung wird die vergebene **Startnummer angezeigt** und das Formular setzt sich **automatisch zurück**
- Der Browser-Zurück-Button ist deaktiviert (verhindert versehentliches Verlassen)

---

## Anmeldeformular gestalten (Formular-Designer)

**Einstellungen → Event & Anmeldung → Formular-Designer → „Jetzt Designen"** (Recht `can_edit_form`).

Der Designer ist ein Editor im A4-Layout, aus dem später das PDF-Anmeldeformular entsteht:

- Text formatieren (Fett, Kursiv, Unterstrichen, Ausrichtung, Listen, Schriftart, Größe, Farbe)
- **Eingabefelder** einfügen (z. B. Name, Verein) und **Auswahlfelder** (z. B. Kategorie)
- **Logo** einfügen und per Drag & Drop positionieren
- Optionale **Fußzeile** (z. B. Teilnahmebedingungen)
- Vorschau des aktuell aktiven PDFs („PDF anzeigen")

Alternativ kann pro Rennen eine fertige **PDF-Vorlage** hochgeladen werden, die dann als Grundlage dient.

> ℹ️ Der Designer ist nur am Desktop verfügbar, nicht auf Tablets/Smartphones.

---

## Unterschrift

Das Anmeldeformular enthält ein **Unterschriften-Feld**. Die Unterschrift wird zusammen mit den Formulardaten als **PDF** erzeugt und auf dem Server gespeichert:

```
data/signed/<Rennname>/<Startnummer>_<Name>.pdf
```

Bei der normalen Online-Anmeldung (Status „Anmeldung Offen") bekommt der Teilnehmer seinen Beleg zusätzlich als PDF-Download.

---

## Anmeldungen im Admin einsehen

Nach der Anmeldung erscheint der Teilnehmer sofort in der Admin-Tabelle. Signierte PDFs können im Bearbeitungs-Modus über das ✉️-Symbol heruntergeladen werden (siehe [Export](Export#signierte-pdfs-anmeldeformulare)).

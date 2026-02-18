# 📱 Kiosk-Modus (Selbst-Anmeldung)

Der Kiosk-Modus ermöglicht es Teilnehmern, sich selbst auf einem Tablet oder Bildschirm vor Ort anzumelden, ohne dass ein Admin anwesend sein muss.

---

## Kiosk-Modus starten

### Über die Admin-Oberfläche

1. Wähle das gewünschte Rennen aus
2. Öffne das Einstellungs-Menü (Zahnrad)
3. Klicke auf **„Selbst-Anmeldung Starten (Kiosk)"**
4. Das Anmeldeformular öffnet sich im Vollbild

### Direkt per URL

```
http://deine-domain.at/?k=<base64-kodierter-rennname>
```

Den Link generiert die App automatisch beim Klick auf „Kiosk starten".

---

## Verhalten im Kiosk-Modus

- Der **Zurück-Button** ist ausgeblendet
- Nach erfolgreicher Anmeldung setzt sich das Formular **automatisch zurück**
- Der Browser-Zurück-Button ist deaktiviert (verhindert versehentliches Verlassen)
- Ideal für ein Tablet auf einem Anmeldetisch

---

## Anmeldeformular konfigurieren

Das Formular kann im Admin-Bereich unter **Einstellungen → Anmeldeformular Designer** angepasst werden:

1. Klicke auf **„+ Feld hinzufügen"**
2. Wähle den Feldtyp:
   - **Textfeld** (z.B. Name, Verein)
   - **Dropdown** (z.B. Kategorie)
   - **Textblock** (Informationstext, z.B. Teilnahmebedingungen)
3. Felder können per **Drag & Drop** neu angeordnet werden
4. Felder können mit dem 🗑️-Symbol gelöscht werden

### Startnummern-Bereich

Im Einstellungs-Menü kann ein Bereich für automatisch vergebene Startnummern festgelegt werden:

- **Von:** Niedrigste Startnummer
- **Bis:** Höchste Startnummer

Wenn ein Bereich definiert ist, wird die nächste freie Startnummer automatisch vergeben.

---

## Unterschrift

Das Anmeldeformular enthält ein **Unterschriften-Feld** (Signatur-Pad). Die Unterschrift wird zusammen mit den Formulardaten als **PDF gespeichert** und kann vom Admin heruntergeladen werden.

---

## Anmeldungen im Admin einsehen

Nach der Anmeldung erscheint der Teilnehmer sofort in der Admin-Tabelle. Signierte PDFs können im Bearbeitungs-Modus über das ✉️-Symbol heruntergeladen werden.

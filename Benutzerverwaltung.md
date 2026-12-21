# 👥 Benutzer & Rechte

Der Multi-Race-Timer unterstützt mehrere Benutzer mit fein abgestuften Rechten – z. B. einen Zeitnehmer, der nur starten und stoppen darf, oder einen Helfer, der nur bei einem bestimmten Rennen Teilnehmer nachtragen darf.

---

## Benutzerverwaltung öffnen

**Einstellungen (Zahnrad) → Benutzerverwaltung**

Sichtbar für Admins und für Benutzer mit dem Recht **Benutzer verwalten** (`can_manage_users`).

### Benutzer anlegen / bearbeiten

1. Benutzername und Passwort (mind. 8 Zeichen) eingeben
2. **Berechtigungen** (global) auswählen
3. Optional unter **Rennen-Zugriff** einzelne Rennen hinzufügen und dort eigene Rechte vergeben
4. Speichern

Beim Bearbeiten kann das Passwort leer bleiben – dann bleibt das bisherige erhalten.

### Eigenes Passwort ändern

**Einstellungen → Mein Profil**

Dazu wird immer das **aktuelle Passwort** abgefragt. Nach der Änderung sind alle anderen Geräte, auf denen der Benutzer angemeldet war, automatisch abgemeldet. Das gilt auch, wenn ein Admin oder Manager das Passwort eines Benutzers neu setzt. Nach 5 falschen Eingaben des aktuellen Passworts ist die Änderung für 5 Minuten gesperrt.

---

## Berechtigungen

| Schlüssel | Bedeutung |
|---|---|
| `is_admin` | Voller Zugriff auf alle Funktionen und Rennen |
| `can_see_all` | Darf alle Rennen sehen (Teilnehmer, Einstellungen, Export, signierte PDFs) |
| `can_start` | Darf Läufe starten |
| `can_stop` | Darf Läufe stoppen |
| `can_add_participants` | Darf Teilnehmer hinzufügen/importieren |
| `can_edit_participants` | Darf Teilnehmerliste bearbeiten (inkl. Zeiten korrigieren) |
| `can_edit_settings` | Darf Renn-Einstellungen ändern, Rennen löschen, Kiosk-Key erzeugen, PDF-Vorlage hochladen |
| `can_edit_form` | Darf den Formular-Designer benutzen |
| `can_edit_stats` | Darf die Wertungsmethoden (Bestzeit/Durchschnitt) ändern |
| `can_manage_users` | Darf Benutzer verwalten (Manager) |
| `hide_ranking` | Blendet Platz und Rückstand in der Tabelle aus |
| `hide_duration` | Blendet die Dauer in der Tabelle aus |

---

## Globale Rechte vs. Rennen-Zugriff

Jeder Benutzer hat **globale Berechtigungen** und optional **rennspezifische Rechte** (Rennen-Zugriff). Für eine Aktion an einem Rennen gilt:

1. **Admin** → immer erlaubt.
2. Benutzer **mit** `can_see_all`:
   - Gibt es für dieses Rennen einen Eintrag im Rennen-Zugriff, zählen **nur** dessen Rechte (Überschreibung).
   - Sonst zählen die globalen Rechte.
3. Benutzer **ohne** `can_see_all`:
   - sieht nur Rennen, die im Rennen-Zugriff eingetragen sind, und hat dort nur die dort vergebenen Rechte.

**Beispiel:** Ein Zeitnehmer für ein einzelnes Rennen bekommt keine globalen Rechte und im Rennen-Zugriff für `Lauf_2026` die Rechte `can_start` und `can_stop`.

---

## Regeln für Manager

Benutzer mit `can_manage_users`, die kein Admin sind:

- können Admins weder bearbeiten noch löschen,
- können sich nicht selbst über die Benutzerverwaltung bearbeiten oder löschen,
- können keine Rechte vergeben, die sie selbst nicht haben, und keine Admins ernennen.

Der letzte verbleibende Benutzer kann nicht gelöscht werden.

---

## Hinweise

- Rechte werden bei jeder Anfrage frisch aus der Datenbank gelesen – Änderungen wirken sofort, auch bei bereits angemeldeten Benutzern.
- Wird ein Benutzer gelöscht, ist seine Sitzung sofort ungültig.

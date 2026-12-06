# Shutterbooks – Installer

Shutterbooks ist eine lokale Windows-App für Rechnungen und Buchhaltung eines kleinen Fotografie-Gewerbes
(Kleinunternehmerregelung, Einnahmen-Überschuss-Rechnung). Alle Daten bleiben auf dem eigenen PC.

Dieses Repository enthält **nur die Installer** (unter „Releases“) und diese Anleitung – keinen Quellcode.
Der Quellcode ist nicht öffentlich und nicht zur Weiterverwendung freigegeben.

## Herunterladen

**[Neueste Version herunterladen](https://github.com/Beneneu/shutterbooks-releases/releases/latest)** –
dort unter „Assets“ die Datei `Shutterbooks-Setup-<Version>.exe` laden und ausführen.

## Hinweis: Installer ist nicht signiert

Der Installer hat (noch) keine Code-Signatur. Windows warnt deshalb:

- **SmartScreen** („Der Computer wurde durch Windows geschützt“): „Weitere Informationen“ → „Trotzdem ausführen“.
- Ist **Smart App Control** eingeschaltet, blockiert Windows unsignierte Programme ganz. Dann lässt sich
  Shutterbooks derzeit nicht installieren. Smart App Control bitte nicht deshalb ausschalten, sondern
  beim Entwickler melden.

## Update

- **In der App** (ab Version 0.2.1): Einstellungen → Daten → Updates → „Nach Updates suchen“.
  Die App fragt nur auf diesen Klick bei GitHub nach, ob es eine neue Version gibt, lädt sie erst nach
  „Herunterladen“ und installiert sie nach Wahl sofort oder beim Schließen. **Vorher sichert sie
  automatisch** alle Daten.
- **Von Hand** (nötig beim ersten Update von 0.1.0 oder 0.2.0): neuen Installer oben herunterladen und über
  die bestehende Installation laufen lassen. Vorher in der App einmal „Jetzt sichern“.

Bei der Update-Prüfung werden keine Buchhaltungs- oder Nutzungsdaten übertragen; abgerufen werden nur die
Versionsinformation und der Installer von GitHub.

## Wo liegen meine Daten?

- Daten (Datenbank, Belege, PDFs): `Dokumente\Shutterbooks`
- Sicherungen ohne eigenen Backup-Pfad: `Dokumente\Shutterbooks-Backups`
- Programmeinstellungen: `%APPDATA%\Shutterbooks`

Diese Ordner bleiben bei Updates **und** bei der Deinstallation erhalten.

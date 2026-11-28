# BeamSimGUI

**English:** [README.md](README.md)

Windows-Desktop-App für Monte-Carlo-Teilchentransport mit TOPAS/Geant4, ohne Parameterdateien von Hand zu schreiben.
Aufbau konstruieren, Lauf starten und Ergebnisse auswerten geht alles in einem Fenster.

![Konstruktion → Lauf → Ergebnisse](docs/screenshots/demo.gif)

> **Nur für Forschung und Lehre, nicht für klinische Anwendungen.**
> BeamSimGUI ist ein unabhängiges Projekt und steht in keiner Verbindung zu den TOPAS- oder Geant4-Kollaborationen.

## Download

Den Installer gibt es unter [Releases](../../releases/latest): `BeamSimGUI_<Version>_x64-setup.exe`.

- **Voraussetzungen:** Windows 11 oder Windows 10 ab Version 2004. Außerdem nötig:
  - Virtualisierung im BIOS aktiviert;
  - ca. 10 GB freier Speicher;
  - Internet für einen einmaligen Download von ca. 1,9 GB.
- **Administratorrechte** sind nicht nötig.
- **Der Installer ist noch nicht signiert**, deshalb kann Windows SmartScreen warnen. Vor dem Start die Prüfsumme mit der `.sha256`-Datei am Release vergleichen:
  ```powershell
  Get-FileHash .\BeamSimGUI_<Version>_x64-setup.exe -Algorithm SHA256
  ```
- **Updates** bietet die App selbst an. Sie werden vor der Installation per minisign-Signatur geprüft.
- **Beim ersten Start** richtet ein Assistent WSL und die Linux-Umgebung ein. Danach lädt er die Geant4-Physikdaten direkt von CERN.

## Was die App kann

### Projekte
Alle Projekte stehen mit ihrem letzten Lauf in einer Liste. Von dort lässt sich ein Projekt neu anlegen, aus einer Vorlage starten oder importieren; der Sprung zu den Ergebnissen geht direkt.

![Projekte](docs/screenshots/01-projekte.png)

### Konstruktion
Im Szenenbaum werden festgelegt:
- der Strahl;
- Objekte und Materialien;
- Detektoren.

Jede Änderung erscheint sofort in der maßstäblichen XZ-Ansicht. Prüfmeldungen zeigen Probleme schon vor dem Rechnen.

![Konstruktion 2D](docs/screenshots/02-konstruktion.png)

Dieselbe Szene in 3D:

![Konstruktion 3D](docs/screenshots/03-konstruktion-3d.png)

### Lauf
Der *Testlauf* misst, wie schnell der Aufbau rechnet, und schätzt daraus die Gesamtdauer. Lange Läufe werden in Pakete zu ca. 10 Minuten aufgeteilt. Pausieren, Stoppen und Weiterrechnen geht jederzeit.

![Lauf](docs/screenshots/04-lauf.png)

### Ergebnisse
- **Spektren** je Detektor.
- **Wert vs. Abstand**.
- **Energieabhängige Karten** mit Energiefenster.

Alle Werte sind pro History normiert. Die Fehlerbalken zeigen 1 σ, berechnet aus der Streuung zwischen den Paketen. Jedes Diagramm lässt sich als PNG oder CSV exportieren.

![Spektren](docs/screenshots/05-spektren.png)

![Karte](docs/screenshots/06-karte.png)

### Parameterstudien
Eine Serie variiert einen Parameter, zum Beispiel die Absorberdicke. Jeder Detektor wird dann gegen diesen Parameter aufgetragen.

![Serie](docs/screenshots/07-serie.png)

### Vergleich
Ergebnisse aus verschiedenen Läufen oder Projekten lassen sich übereinanderlegen. Jede Kurve kann einen eigenen Faktor, eine eigene Beschriftung und eine eigene Farbe bekommen.

![Vergleich](docs/screenshots/08-vergleich.png)

## Modi
- **Einfach:** Vorlagen und die wichtigsten Einstellungen.
- **Fortgeschritten:**
  - verschachtelte Geometrie und mehr Formen;
  - eigene Materialien;
  - Punkt- und Volumenquellen mit Spektren;
  - Wahl der Physikliste;
  - eigene Scorer (Fluenz, Dosis, deponierte Energie u. a.);
  - Teilchenbahnen;
  - Warteschlange für Läufe.

## Quellcode
Dieses Repository enthält nur die kompilierten Versionen und diese Übersicht. Der Quellcode wird privat gepflegt.

## Lizenz
[MIT](LICENSE). Die TOPAS/Geant4-Laufzeitumgebung und die Geant4-Daten stehen unter eigenen Lizenzen und sind nicht Teil dieses Repositorys.

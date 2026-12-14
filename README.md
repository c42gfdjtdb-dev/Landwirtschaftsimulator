# Landwirtschafts-Simulator

Ein eigenständiger, browserbasierter 3D-Landwirtschafts-Simulator – erste spielbare Prototyp-Version.

## Starten

Die Datei `index.html` kann direkt lokal im Browser geöffnet werden. Für GitHub Pages:

1. Repository **Settings → Pages** öffnen.
2. Unter **Build and deployment** `Deploy from a branch` wählen.
3. Branch `main`, Ordner `/ (root)` auswählen und speichern.
4. Nach dem Deployment die angezeigte Pages-Adresse öffnen.

## Steuerung

- **W / Pfeil hoch:** vorwärts
- **S / Pfeil runter:** rückwärts
- **A / D:** lenken
- **Leertaste:** bremsen

Fahre zum markierten Feld und nutze **Feld bearbeiten**, um den ersten Feld-Arbeitsablauf auszuprobieren.

Die 3D-Darstellung nutzt Three.js über ein CDN; zum Laden wird eine Internetverbindung benötigt.

## Projektstatus

Aktuell enthalten: 3D-Hofwelt, Traktor mit Fahrsteuerung, Feldbereich, erste Feldaktionen und einfache Ernte-Verkaufslogik. Weitere Maschinen, realistischere Landwirtschaftsabläufe und Speichersystem folgen schrittweise.
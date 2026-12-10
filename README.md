# Wetterdashboard Notkersegg

Statisches Wetterdashboard für die MeteoSchweiz-Station St. Gallen / Notkersegg (STG).
Die Website besteht aus `index.html` und lädt CSV-Daten von MeteoSchweiz sowie ECharts und Papa Parse von jsDelivr. Es braucht keinen Build und keine Datenbank.

## GitHub Pages einrichten

1. Dieses Projekt als GitHub-Repository mit dem Hauptbranch `main` hochladen. Für GitHub Free ein öffentliches Repository verwenden.
2. Im Repository unter **Settings → Pages → Build and deployment → Source** die Option **GitHub Actions** wählen.
3. Unter **Actions → Website veröffentlichen → Run workflow** den ersten Lauf starten, falls der erste Push vor der Pages-Konfiguration erfolgt ist.
4. Den Website-Link unter **Settings → Pages** öffnen. Kollegen benötigen zum Aufrufen der öffentlichen Website kein GitHub-Konto.

Der Workflow `.github/workflows/pages.yml` veröffentlicht `index.html` automatisch nach Änderungen auf `main`. Dokumentation und andere Projektdateien werden nicht in das Website-Artefakt kopiert.

## Hier weiterarbeiten

Diesen Projektordner in Codex öffnen und Änderungen beauftragen. Der Ablauf ist:

1. Änderungen lokal durchführen und prüfen.
2. Änderungen mit einem Git-Commit speichern.
3. Den Commit nach GitHub auf `main` pushen.
4. GitHub Actions veröffentlicht die aktualisierte Website unter demselben Link.

Das lokale Speichern allein ändert die öffentliche Website noch nicht. Falls auf GitHub oder einem zweiten Rechner gearbeitet wurde, vor weiteren Änderungen den aktuellen Stand holen (`git pull --ff-only`, bei sauberem Arbeitsverzeichnis).

Für eine lokale Vorschau im Projektordner `python3 -m http.server 8000` ausführen und `http://localhost:8000` öffnen. Mit `Ctrl+C` den Server beenden.

## Messdaten und Zoom

Die Stundenwerte werden in Schweizer Ortszeit angezeigt. Tages- und Monatswerte behalten das Quelldatum. Die Ladeanzeige meldet den jüngsten Messzeitpunkt im gewählten Datensatz. MeteoSchweiz aktualisiert die Dateien für das aktuelle Jahr täglich.

Der Regler im ersten Diagramm steuert den sichtbaren Zeitraum aller sechs Diagramme. Fehlende Messwerte bleiben leer. Bei Monatswerten steht keine Schneehöhe zur Verfügung.

## Quellen

- [MeteoSchweiz: Datenformat und Aktualisierung](https://opendatadocs.meteoswiss.ch/de/general/download)
- [GitHub Pages mit GitHub Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

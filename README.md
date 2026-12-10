# Wetterdashboard Notkersegg

Statisches Wetterdashboard für die MeteoSchweiz-Station St. Gallen / Notkersegg (STG).
Die Website besteht aus `index.html` und lädt CSV-Daten von MeteoSchweiz sowie ECharts und Papa Parse von jsDelivr. Es braucht keinen Build und keine Datenbank.

## GitHub Pages einrichten

1. Dieses Projekt als GitHub-Repository mit dem Hauptbranch `main` hochladen. Für GitHub Free ein öffentliches Repository verwenden.
2. Im Repository unter **Settings → Pages → Build and deployment → Source** die Option **Deploy from a branch** wählen.
3. Unter **Branch** den Branch **main** und den Ordner **/ (root)** auswählen und speichern.
4. Den Website-Link unter **Settings → Pages** öffnen. Kollegen benötigen zum Aufrufen der öffentlichen Website kein GitHub-Konto.

GitHub Pages veröffentlicht die Website bei einem Push auf `main`. Die Datei `.nojekyll` sorgt dafür, dass die statische Website ohne Jekyll ausgeliefert wird.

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

Die Standardansicht zeigt Stundenwerte für die letzten sieben Schweizer Kalendertage bis heute. Die laufende Datei wird mit den neuesten verfügbaren Stundenwerten ergänzt. Stundenarchive stehen ab 15. Juli 1981 zur Verfügung und werden nach Jahrzehnt geladen und innerhalb der Sitzung zwischengespeichert. Die Tagesauswahl reicht bis 1864 zurück.

Der Jahresschieber verschiebt eine Woche oder einen Kalendermonat tageweise durch das gewählte Jahr. Start und Ende stehen über dem Schieber. Die Kalenderwahl springt zu einer bestimmten Woche oder einem Monat. In der Jahresansicht ist das vollständige Jahr sichtbar. «Letzte Woche» führt zurück zur Standardansicht.

Das Winddiagramm zeigt die Geschwindigkeit in km/h und die Richtung als Punkte auf einer Kompassachse. Für Monatswerte stehen weder Windrichtung noch Schneehöhe zur Verfügung.

## Quellen

- [MeteoSchweiz Open Data: Datendateien der Station STG](https://data.geo.admin.ch/api/stac/v1/collections/ch.meteoschweiz.ogd-smn/items/stg)
- [MeteoSchweiz: Datenformat und Aktualisierung](https://opendatadocs.meteoswiss.ch/de/general/download)
- [GitHub Pages mit GitHub Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

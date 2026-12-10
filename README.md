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

Das Dashboard verwendet ausschliesslich Stundenwerte in Schweizer Ortszeit. Beim Öffnen erscheinen die letzten sieben Kalendertage einschliesslich heute. Historische Stundenwerte stehen ab 15. Juli 1981 zur Verfügung und werden jahrzehntweise bei Bedarf geladen.

Ein Winterjahr beginnt am 1. August und endet am 31. Juli des Folgejahres. Der Schieber verschiebt Wochen, Monate oder Dreimonatsfenster tageweise durch dieses Winterjahr. Wochen zeigen Stundenwerte. Monats- und Dreimonatsfenster zeigen Niederschlag und Sonnenscheindauer als Tagessummen und die übrigen Messgrössen als Tagesmittel. Bei der Schneehöhe zeigt eine zweite Kurve zusätzlich das höchste gemessene Stundenresultat pro Tag. Summen und Mittel berücksichtigen nur die vorhandenen Stundenwerte. Teilsummen sind schraffiert und mit einem Stern markiert. Der Tooltip und die aufklappbare Liste am Diagramm nennen die vorhandenen und erwarteten Stunden und berücksichtigt Tage mit 23 oder 25 Stunden. Fehlen alle Messungen einer Grösse für einen Zeitraum, bleibt der Wert leer. Seit 2018 wird die um Schweizer Mitternacht endende Stunde dem Vortag zugerechnet. Ältere Stunden folgen wegen anderer Messintervalle ihrem Zeitstempel. Die Windrichtung wird auf dem Kompasskreis gemittelt. Liegt die mittlere Vektorlänge unter 0,35, erscheint stattdessen eine Raute für «wechselnd». Die Raute liegt am unteren Diagrammrand und codiert keinen Geschwindigkeitswert.

## Quellen

- [MeteoSchweiz Open Data: Datendateien der Station STG](https://data.geo.admin.ch/api/stac/v1/collections/ch.meteoschweiz.ogd-smn/items/stg)
- [MeteoSchweiz: Datenformat und Aktualisierung](https://opendatadocs.meteoswiss.ch/de/general/download)
- [GitHub Pages mit GitHub Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

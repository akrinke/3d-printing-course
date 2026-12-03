# Kurs: 3D-Druck und Konstruktion

Du bist technisch interessiert und willst Schülern die Freude am 3D-Druck und der Konstruktion eigener Objekte vermitteln? Dann bist Du hier genau richtig!

Seit 2023 betreue ich ein Ganztagsangebot zum Thema „3D-Druck und Konstruktion“ für Oberschüler und Gymnasiasten der 5. und 6. Klasse.

Die wesentlichen Inhalte des Kurses sind:
- Bedienung eines 3D-Druckers
- Herunterladen und Druck fertiger Objekte aus dem Internet
- Anpassen von Objekten
- Konstruktion *eigener* Objekte, vor allem mit Tinkercad

Hauptinhalt dieser Seite ist dabei die Konstruktion. Du findest hier zahlreiche Anleitungen für Projekte, die die Schüler selbst durchführen können. Die Ergebnisse können dann mit dem 3D-Drucker hergestellt werden.

## Lokal entwickeln

Benötigt werden Hugo 0.170.1, Git und Go (mindestens 1.25, siehe `go.mod`). Hugo Book verwendet ab der hier eingebundenen Version 0.16.0 CSS; Dart Sass wird für diese Website nicht mehr benötigt. Eigene Styles stehen in `assets/styles/custom.css`.

```sh
hugo server
```

Die lokale Vorschau ist unter <http://localhost:1313/> erreichbar. Mit `hugo --minify --panicOnWarning` lässt sich der Produktionsbuild einschließlich Warnungen prüfen.

Das Theme kann mit `hugo mod get github.com/alex-shpak/hugo-book@latest` aktualisiert werden. Go-Module speichern die dabei aufgelöste Version in `go.mod` und die Prüfsummen in `go.sum`, damit nachfolgende Builds reproduzierbar bleiben.

`layouts/_shortcodes/badge.html` erhält den in den Kursseiten verwendeten Badge-Shortcode, der in Hugo Book 0.16.0 nicht mehr enthalten ist.

`layouts/_shortcodes/image.html` verwendet für zoombare Bilder (`{{< image src="image.png" >}}`) dieselbe WebP-Konvertierung wie Markdown-Bilder. Die WebP-Datei wird beim Build erzeugt und wiederverwendet; im Markdown bleibt der ursprüngliche Dateiname stehen. Bilder aus `static/` und externe Bild-URLs werden unverändert eingebunden.

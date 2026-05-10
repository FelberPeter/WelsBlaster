# Wels Blaster

Ein kleines Browser-Spiel in einer einzigen statischen HTML-Datei. Ziele mit der Kanone, lade rechtzeitig nach und lass keinen Wels entkommen.

## Online spielen

https://felberpeter.github.io/WelsBlaster/

## Spielen

Öffne `index.html` direkt im Browser oder starte lokal einen einfachen Webserver:

```powershell
python -m http.server 8000
```

Danach ist das Spiel unter `http://localhost:8000` erreichbar.

## Steuerung

- `←` / `→` oder `A` / `D`: zielen
- `Leertaste`: schießen
- `R`: nachladen
- `P`: pausieren
- Auf Touch-Geräten erscheinen Bildschirm-Buttons.

## Statistiken

Das HUD zeigt Punkte, Trefferquote und getroffene Welse. Munition und Herzen liegen im Spielfeld. Jeder entkommene Wels kostet ein Herz; nach 10 verlorenen Herzen endet die Runde.

## Projektstruktur

```text
.
├── index.html
├── README.md
├── LICENSE
├── .gitignore
└── AGENTS.md
```

Das Spiel hat keine Build-Abhängigkeiten und kann über GitHub Pages direkt aus dem Repository veröffentlicht werden.

## Entwicklung

Da alles in `index.html` steckt, reicht ein Browser für Änderungen. Für lokale Tests empfiehlt sich ein Webserver, damit Browser-Verhalten dem späteren GitHub-Pages-Hosting entspricht.

## Lizenz

MIT, siehe `LICENSE`.

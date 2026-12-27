# Blocktakt

Fallblock-Puzzle für Handy und PC von FDStudios. Steine stapeln, Reihen füllen, Combos für den Frenzy-Modus sammeln. Vier Designs, vier Techno-Themes, Powerups.

Spielen: https://fdstudios2k.github.io/blocktakt/ (sobald GitHub Pages für dieses Repo eingeschaltet ist)

Das ganze Spiel steckt in `index.html`.

## Stand 27.12.2026

- Im Menü steht unten rechts „© FDStudios“.
- Web-App für den Home-Bildschirm: `manifest.webmanifest`, Symbole `icon-*.png`, `sw.js` (Start auch ohne Netz).
- Vollbild: über das Symbol auf dem Home-Bildschirm startet das Spiel ohne Browserleisten. Am iPhone in Safari „Teilen“, dann „Zum Home-Bildschirm“. Auf Android und am PC gibt es zusätzlich den Knopf „Vollbild“.
- Spielstand: Das laufende Spiel wird nach jedem Stein im Browser des Geräts gespeichert (`blocktakt-spiel`). Nach dem Schließen geht es als Pause mit „Weiter“ weiter. Rekord und Einstellungen liegen wie bisher unter `blocktakt`.
- Nach jeder Änderung am Spiel `python3 sw.py` aufrufen, sonst liefert der Service Worker alte Dateien.

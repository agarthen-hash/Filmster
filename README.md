# Filmster

Standbild-Ratespiel mit Zeitstrahl für 2 bis 6 Spieler an einem Bildschirm. Ein Standbild ohne Titel erscheint, und wer dran ist, sortiert den Film nach Erscheinungsjahr in seinen Zeitstrahl ein.

**Spielen:** https://agarthen-hash.github.io/Filmster/

## Erster Start

1. Link öffnen, Box öffnen.
2. Auf der Startseite bei **TMDB-Key** deinen API-Key (v3) eintragen und speichern. Den Key gibt es kostenlos bei [themoviedb.org](https://www.themoviedb.org/settings/api).
3. Der Key wird nur im Browser gespeichert (localStorage), nicht im Repo. Jedes Gerät und jeder Browser braucht ihn einmal.

Aufs Handy oder Tablet: Link öffnen, dann Teilen → Zum Home-Bildschirm (iPhone) bzw. ⋮ → Zum Startbildschirm (Android).

## Technik

- `index.html`: das ganze Spiel in einer Datei (HTML, CSS, Vanilla-JavaScript), kein Build-Schritt.
- `Bilder/`: Schachtelbilder, relativ eingebunden.
- `Archiv/`: frühere Versionen.
- `PROJEKT.md`: Regeln, Technik, Änderungen und offene Punkte.
- Speicherung im Browser unter `filmster_v1` (Einstellungen, Spielernamen, gespielte Filme, TMDB-Key).

Das Repo ist öffentlich: **nie einen API-Key in den Code schreiben.**

This product uses the TMDB API but is not endorsed or certified by TMDB.

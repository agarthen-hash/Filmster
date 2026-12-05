# Filmster

Standbild-Ratespiel mit Zeitstrahl für 2 bis 6 Spieler an einem Bildschirm. Ein Standbild ohne Titel erscheint, und wer dran ist, sortiert den Film nach Erscheinungsjahr in seinen Zeitstrahl ein.

**Spielen:** https://agarthen-hash.github.io/Filmster/

## Erster Start

1. Link öffnen, Box öffnen.
2. Auf der Startseite bei **TMDB-Key** deinen API-Key (v3) eintragen und speichern. Den Key gibt es kostenlos bei [themoviedb.org](https://www.themoviedb.org/settings/api).
3. Der Key wird nur im Browser gespeichert (localStorage), nicht im Repo. Jedes Gerät und jeder Browser braucht ihn einmal.

Optional **Speichern in GitHub**: Auf der Startseite einen GitHub-Token mit nur "Gists: Read and write" eintragen, dann liegt der Spielstand zusätzlich in einem privaten Gist und ist auf allen Geräten da. Anleitung steht im Spiel.

Aufs Handy oder Tablet: Link öffnen, dann Teilen → Zum Home-Bildschirm (iPhone) bzw. ⋮ → Zum Startbildschirm (Android).

## Technik

- `index.html`: das ganze Spiel in einer Datei (HTML, CSS, Vanilla-JavaScript), kein Build-Schritt.
- `Bilder/`: Schachtelbilder, relativ eingebunden.
- `Archiv/`: frühere Versionen.
- `PROJEKT.md`: Regeln, Technik, Änderungen und offene Punkte.
- Speicherung im Browser unter `filmster_v1` (Einstellungen, Spielernamen, gespielte Filme, aussortierte Bilder, angefangenes Spiel, TMDB-Key, GitHub-Token), optional zusätzlich im privaten Gist.

Das Repo ist öffentlich: **nie einen API-Key oder Token in den Code schreiben.**

This product uses the TMDB API but is not endorsed or certified by TMDB.

# Filmster – Projektstand

Stand: 05.12.2026 · Version 1.5 · Datei: `index.html`

Repo: `agarthen-hash/Filmster` (öffentlich), Branch `main`. Gespielt wird über GitHub Pages: https://agarthen-hash.github.io/Filmster/. Gearbeitet wird nur noch im Repo, nicht mehr lokal.

## Ordner

- Hauptordner: `index.html` (immer die aktuelle Version, Name fest wegen GitHub Pages), `README.md` und diese Datei.
- `Archiv/`: frühere Versionen (aktuell v0.1, v0.2, v0.5 bis v0.8, v1.0 bis v1.4; v0.3 und v0.4 fehlen, weil sie in der Datei selbst weiterentwickelt wurden, bevor sie archiviert werden konnten. Künftig zuerst archivieren, dann ändern). Bei jedem Versionssprung wird die vorherige Version dorthin kopiert (`filmster_vX.Y.html`), `index.html` bleibt im Hauptordner. v1.0 liegt dort als `filmster_v1.0_span1.html`.
- `Bilder/`: `box-zu.jpg` (geschlossene Schachtel) und `box-offen.jpg` (offene Schachtel mit leerem Einsatz in der Mitte), beide 1672x941, von ChatGPT erzeugt. In `Bilder/Original/` liegen die PNG-Originale.
- Die HTML-Datei lädt die Bilder relativ aus `Bilder/`. Auf GitHub Pages passt das automatisch.

## Idee

Standbild-Ratespiel mit Zeitstrahl (ähnlich Hitster, nur mit Filmen). Ein Standbild ohne Titel erscheint. Die Spieler müssen raten, wann der Film lief, und ihn in ihren eigenen Zeitstrahl einsortieren.

## Technik

- Eine einzige HTML-Datei mit CSS und JavaScript (Vanilla, kein Framework), läuft im Browser.
- Filmdaten und Bilder kommen von TMDB (`api.themoviedb.org/3`, Bilder `image.tmdb.org/t/p/w1280`). Es braucht Internet.
- TMDB-API-Key (v3): wird im Spiel auf der Startseite (Karte "TMDB-Key") eingetragen und nur im localStorage des Browsers gespeichert (`data.tmdbKey`). Jedes Gerät braucht ihn einmal. Die Konstante `TMDB_API_KEY` im Code bleibt leer (nur Rückfall, Repo ist öffentlich). **Nie einen Key committen**, vor jedem Push prüfen.
- Pflichthinweis zu TMDB steht im Footer.
- Design: Adrians Design-System, Theme "chrome" (dunkel, Akzent Lila `#D9B8FF`).
- Speicherung: `localStorage`, Schlüssel `filmster_v1`. Gespeichert werden Einstellungen, Spielernamen, die Liste bereits gespielter Film-IDs, die aussortierten Bilder (`gesperrt`, seit 1.3), der TMDB-Key und seit 1.4 das angefangene Spiel (`laufend`), der GitHub-Token (`ghToken`), die Gist-ID (`gistId`), der Zeitstempel der letzten Änderung (`geaendert`) und wann die gespielten Filme zuletzt zurückgesetzt wurden (`resetAm`).
- Speichern in GitHub (seit 1.4): Mit einem GitHub-Token (Fine-grained, nur "Gists: Read and write") schreibt das Spiel den Stand zusätzlich in einen **privaten Gist** im Account des Nutzers, Datei `filmster-spielstand.json`. Inhalt: Einstellungen, Spieler, gespielt, gesperrt, laufend, geaendert, resetAm. **Nie** TMDB-Key oder Token. Der Token liegt nur im localStorage, wie der TMDB-Key. Auf einem neuen Gerät sucht das Spiel den Gist über die Liste der eigenen Gists (Dateiname) und merkt sich die ID.
  - Abgleich (`cloudLaden`): beim Laden der Seite, nach dem Speichern des Tokens und per "Jetzt abgleichen". Gespielte Filme werden vereinigt (außer eine Seite wurde später zurückgesetzt, dann gilt deren Liste). Alles andere kommt vom Stand mit dem neueren `geaendert`. Ist der lokale Stand neuer, wird er hochgeladen.
  - Schreiben (`cloudSchreiben`): jedes `save()` plant 1,5 s später einen PATCH auf den Gist, beim Verstecken des Tabs sofort (mit `keepalive`). `save(true)` speichert nur lokal ohne neuen Zeitstempel. Ohne Netz bleibt alles lokal, die Kopfzeile zeigt "GitHub: nur lokal".
  - Grenze: Zeitstempel kommen von der Uhr des jeweiligen Geräts. Wird auf zwei Geräten gleichzeitig am selben Spiel gespielt, gewinnt der zuletzt gespeicherte Stand. (Der frühere Ton-Schalter `ton` wird seit 1.2 nicht mehr gelesen, ein alter Wert im Speicher stört nicht.)

## Spielregeln (wie umgesetzt)

- Angefangenes Spiel (seit 1.4): wird am Anfang jedes Zugs (`spielMerken(false)`) und nach dem Legen bzw. dem Bonuspunkt (`spielMerken(true)`) gespeichert. "Weiterspielen" (`spielFortsetzen`) stellt Spieler, Karten, Bonus, Runde, wer dran ist und die Einstellungen des Spiels wieder her. War der Zug schon fertig, geht es mit dem nächsten Spieler weiter, sonst bekommt derselbe Spieler ein neues Bild. Spielende, "Spiel beenden" und "Verwerfen" löschen den Spielstand. Neues Spiel bei vorhandenem Spielstand fragt nach.

- 2 bis 6 Spieler, reihum. Jeder startet mit einer Karte (Film mit Jahr und Titel) im Zeitstrahl.
- Wer dran ist, bekommt ein Standbild und zieht es in die Lücke im Zeitstrahl, in die der Film zeitlich passt, oder klickt die Lücke an (seit 1.2).
- Gleiches Jahr wie eine Nachbarkarte zählt als richtig.
- Richtig: Karte bleibt im Zeitstrahl. Falsch: Karte ist weg.
- Bonus: Wer den Titel vorher laut genannt hat, bekommt nach der Auflösung per Klick +1 Bonuspunkt, aber nur wenn die Karte richtig einsortiert war (seit 0.7).
- Spielende: Sobald nach einer vollen Runde jemand die eingestellte Kartenzahl hat. Wertung = Karten + Bonuspunkte, bei Gleichstand zählen die Karten.
- Joker (seit 0.8): Pro Runde darf der aktive Spieler genau einen wählen, kostenlos. Tipp (Genre und Originalsprache), Andere Karte (neues Bild) oder Zweite Chance (bei Fehler noch ein Versuch, die falsche Lücke wird gesperrt). Der frühere Knopf "Bild überspringen" ist in "Andere Karte" aufgegangen.
- Bereits gespielte Filme kommen nicht nochmal, bis sie auf der Startseite zurückgesetzt werden.
- Bild unbrauchbar (seit 1.3): Beim Raten kann ein Standbild nach Rückfrage an die Mitspieler dauerhaft aussortiert werden. Sofort kommt ein neuer Film, kein Joker wird verbraucht.

## Einstellungen (Startseite)

| Einstellung | Standard | Bereich |
|---|---|---|
| Mindest-Stimmen bei TMDB | 3000 | 0–50000 |
| Karten zum Sieg | 10 | 3–30 |
| Jahrgang von | 1970 | 1900–2100 |
| Jahrgang bis | aktuelles Jahr | 1900–2100 |

## Ablauf im Code (grob)

- `poolAuffuellen` holt über `/discover/movie` zufällige Seiten (nach Popularität sortiert) und füllt einen Pool. Nur Filme mit Backdrop und Erscheinungsjahr.
- `bildFuer` holt Backdrops ohne Sprache (also ohne Text im Bild), bevorzugt Breite ab 1280, wählt zufällig aus den ersten 10 und lädt das Bild vor.
- Das nächste Bild wird schon im Hintergrund geladen (`vorlaufStarten`), während der aktuelle Spieler rät.
- Phasen im Spiel: `laden` → `raten` → `aufgeloest` → `weiter` (plus `fehler` mit "Erneut versuchen").

## Änderungen

### 1.5 (05.12.2026)
- Box passt ins Fenster: `main` hat keine Maximalbreite mehr (vorher 1180 px), die Box ist so groß, wie Breite und Höhe zulassen (`100dvh` minus `--rand`). `randMessen()` misst Kopfzeile, Abstände von `main` und Footer und setzt `--rand`, bei jeder Fenstergröße neu. Die Seite ist damit genau fensterhoch, der TMDB-Hinweis steht mittig darunter. Auf großen Bildschirmen wird die Box deutlich größer (1920x1080: ca. 1730 statt 1148 px breit). Hintergrund: Adrians Chrome läuft mit 125 % Skalierung, dadurch war es knapp.
- Zeitstrahl ohne Scrollen (`zeitstrahlDichte()`, CSS-Variable `--kb` = Kartenbreite): Passen alle Karten mit breiten Lücken und mind. 120 px Kartenbreite, bleibt alles wie in 1.4. Sonst Klasse `dicht`: Lücken 16 px schmal (Hover ohne Verbreitern), Karten schmaler, Jahr und Titel kleiner (Titel bis 5 Zeilen, Silbentrennung). Beim Ziehen geht die Ziel-Lücke auf 104 px auf, die Karten geben per `flex-shrink` nach. Gerechnet wird immer mit den Lücken von `raten`, damit die Karten nach dem Legen nicht springen. Bis 11 Karten (Ziel 10) passt alles, darunter liegt die Untergrenze 52 px, bei sehr vielen Karten (ab ca. 15) scrollt der Zeitstrahl wieder, Rand-Scrollen beim Ziehen ist geblieben.
- `zielSuchen()` hat einen Puffer um die Kartenmitte, sonst sprang das Ziel bei schmalen Karten zwischen zwei Lücken hin und her.
- Handy (bis 760 px): keine dichte Ansicht, breite Lücken, Karten 110–150 px, Zeitstrahl scrollt wie bisher.
- v1.4 liegt im Archiv.
- Getestet im Playwright-Chromium mit nachgebauten TMDB-Antworten und Spielstand per "Weiterspielen": 1536x792 (= Adrians 1920x1080 bei 125 %), 1536x700, 1920x1080, 1366x657, 1280x950, 2560x1440, 1024x600: Seite scrollt nie, Footer sichtbar. Zeitstrahl mit 3, 6, 7, 10 und 11 Karten ohne Scrollen, 20 Karten scrollt. Drag & Drop über alle Lücken (Ziel wechselt sauber 0→11 ohne Springen), Ablegen richtig und falsch (verlorene Karte passt mit rein), Klick auf schmale Lücke, Startseite zu und offen, Handy (Pixel 7). Keine Konsolenfehler.
- Nicht getestet: echter Touch auf Handy/Tablet, Safari, echte TMDB-Daten mit langen Titeln, Adrians Rechner selbst.

### 1.4 (05.12.2026)
- Angefangenes Spiel wird gemerkt, Karte "Angefangenes Spiel" auf der Startseite mit "Weiterspielen" und "Verwerfen" (Details siehe Spielregeln).
- Speichern in GitHub über einen privaten Gist (Details siehe Technik). Startseite: Link "Speichern in GitHub" öffnet die Karte mit Token-Feld (Zeigen, Speichern, Entfernen), Status, "Jetzt abgleichen" und aufklappbarer Anleitung zum Token. Kopfzeile zeigt den Stand ("GitHub ✓ 12:42", "GitHub: nur lokal").
- Hilfe um einen Absatz zum Speichern ergänzt.
- Zusammen mit 1.3 auf einem Branch gebaut, v1.3 liegt im Archiv.
- Getestet im Playwright-Chromium mit nachgebauten TMDB- und GitHub-Antworten (Gist-Speicher im Test): falscher Token (401-Meldung), Gist wird privat angelegt, weder Token noch TMDB-Key im Gist, Spielstand nach Zuganfang und nach dem Legen, Neuladen und Weiterspielen (richtiger Spieler, Karten erhalten), zweites Gerät findet den Gist über den Token und übernimmt Spiel, Namen und gespielte Filme, kein doppelter Gist, offline weiterspielen und danach Hochladen des neueren Stands, Spiel beenden und Spielende löschen den Spielstand, Rückfrage bei neuem Spiel, aussortiertes Bild wandert über den Gist auf das andere Gerät, Schmalansicht (390 px). Keine unerwarteten Konsolenfehler.
- Nicht getestet: echtes GitHub mit echtem Token (CORS, Fine-grained-Rechte), Handy/Safari, Schließen des Tabs direkt nach einem Zug (keepalive), gleichzeitiges Spielen auf zwei Geräten.

### 1.3 (05.12.2026)
- Knopf "Bild unbrauchbar" als kleine Pille unten rechts in der Bildfläche, nur in der Phase `raten` sichtbar (in der Knopfleiste wäre er umgebrochen und hätte das Layout verschoben). Klick öffnet ein Fenster mit Vorschau und "Ist Ben einverstanden?" bzw. "Sind Ben und Cem einverstanden?" (`bildAussortieren`). Bestätigen sperrt das Bild und holt über `rundeStarten(true)` den nächsten Film, der Joker bleibt. Ein Fehlversuch der Zweiten Chance gehörte zum alten Bild und wird zurückgesetzt, der Joker selbst bleibt aktiv.
- Gesperrt wird das Bild (TMDB-`file_path`), nicht der Film. Grund: Der Film ist ohnehin als gespielt markiert und kommt bis zum Zurücksetzen nicht wieder. Danach darf er mit einem anderen Backdrop wiederkommen, das schlechte Bild nie. `bildFuer` filtert gesperrte Pfade raus, hat ein Film nur gesperrte Bilder, wird er übersprungen.
- Speicherung in `data.gesperrt` als Liste `{ pfad, id, titel, jahr }`, im Speicher als Set `gesperrtSet`. `load()` übernimmt sie sanft. "Zurücksetzen" der gespielten Filme lässt die Sperren in Ruhe.
- Startseite, Karte Einstellungen: "Aussortierte Bilder: N" mit "Ansehen". Das Fenster zeigt Vorschaubild (w300), Titel und Jahr, "Freigeben" pro Bild und "Alle freigeben" (mit Rückfrage) (`gesperrtOeffnen`).
- Hilfe und Änderungsliste ergänzt.
- Getestet im Playwright-Chromium mit nachgebauten TMDB-Antworten und Testbildern: Abbrechen (nichts passiert), Aussortieren ohne Joker, mit Tipp (bleibt, zeigt den neuen Film) und mit Zweiter Chance nach Fehlversuch, Speicherung in localStorage und nach Neuladen, `bildFuer` liefert kein gesperrtes Bild (Film mit zwei Bildern bekommt immer das freie), Rückfragetext bei 2 und 3 Spielern, Drag & Drop geht weiter, Knopf nach der Auflösung weg, Liste ansehen, einzeln und alle freigeben, Handy-Ansicht (Pixel 7). Keine Konsolenfehler. Nicht getestet: echte TMDB-Daten, echtes Handy, Safari/iOS.

### 1.2 (05.12.2026)
- Töne komplett entfernt (`ton()`, `note()`, `rauschen()`, Knopf "Ton an/aus", Hilfe-Zeile). Adrian fand sie schlecht, gute Töne nur aus Code ohne Anhören sind Glückssache.
- Drag & Drop (`dragStart/dragMove/dragEnde`, Pointer-Events, also Maus, Stift und Finger): Das Standbild lässt sich ab 6 px Bewegung als kleine Karte (Bild + "?") ziehen. Die Karte schwebt über dem Zeiger, damit die Lücke darunter sichtbar bleibt. Beim Ziehen pulsieren alle Lücken, die Ziel-Lücke öffnet sich auf Kartenbreite ("Hier?"). Ziel wird über die Kartenmitten bestimmt (`zielSuchen`), dadurch springt es nicht, wenn die Lücke aufgeht. Am Rand scrollt der Zeitstrahl automatisch (`randScrollen`). Loslassen ohne Ziel oder Esc: Karte fliegt zurück. Gesperrte Lücken (Zweite Chance) sind kein Ziel. Klick auf eine Lücke geht weiterhin. Auf dem Bild ist `touch-action: none`, damit der Finger zieht statt scrollt.
- Lücken im Ruhezustand deutlicher (Lila gestrichelt, breiter), Karten im Zeitstrahl mittig.
- Animationen: Bild blendet weich ein, Schimmer beim Laden, "Am Zug"-Einblendung beim Spielerwechsel (`zugBannerZeigen`), Zeitstrahl fächert sich pro Zug auf, Fach "Am Zug" gleitet rein, Runden-Zahl springt bei neuer Runde, Auflösung fährt hoch, Jahr rattert wie ein Zählwerk (`jahrRollen`), Rahmen leuchtet grün bzw. rot, bei falsch wackelt das Bild, gewonnene Karte landet, Knopfleiste blendet bei neuem Abschnitt ein, Spielende mit gestaffelter Rangliste. Einmal-Animationen über `einmal()` (Klasse wird nach dem Ende entfernt). Bei `prefers-reduced-motion` laufen die CSS-Animationen nicht, Jahr und Landeflug werden übersprungen.
- Fix nebenbei: Das Hinscrollen zur neuen Karte nutzt nicht mehr `scrollIntoView` (hat den ganzen Einsatz der Box seitlich verschoben, wenn der Zeitstrahl nicht scrollen konnte), sondern scrollt nur den Zeitstrahl.
- Getestet im Playwright-Chromium mit nachgebauten TMDB-Antworten und Testbildern: Maus-Drag in die richtige Lücke, Klick auf falsche Lücke, Drag ohne Ziel (fliegt zurück), Klick aufs Bild ohne Ziehen (passiert nichts), Spielerwechsel, Zweite Chance per Drag (Lücke gesperrt), 9 Karten mit Auto-Scroll am Rand, Spielende, reduzierte Bewegung, Handy-Ansicht (Pixel 7) mit echtem Touch-Drag über CDP. Keine Konsolenfehler. Nicht getestet: echtes Handy/Tablet, Safari/iOS, echte TMDB-Daten, wie flüssig es auf Adrians Rechner läuft.

### 1.1 (05.12.2026)
- Umzug auf GitHub Pages: Hauptdatei heißt jetzt `index.html` im Root, v1.0 ins `Archiv/` verschoben. `README.md` neu.
- TMDB-Key im Spiel: Karte "TMDB-Key" auf der Startseite mit Feld (verdeckt, "Zeigen"), "Speichern" (prüft den Key gleich mit `/configuration` bei TMDB und meldet Erfolg oder 401) und "Entfernen" (mit Rückfrage). Ist ein Key gespeichert, ist die Karte zu und neben "Spiel starten" steht "TMDB-Key ändern", damit der Start-Knopf ohne Scrollen sichtbar bleibt. Hinweis-Banner, Fehlermeldung bei 401 und Hilfe-Text angepasst. `load()` übernimmt `tmdbKey` sanft (fehlt er, bleibt er leer).
- Getestet im Playwright-Chromium über einen lokalen Webserver mit nachgebauten TMDB-Antworten: Banner ohne Key, falscher Key (401-Meldung), richtiger Key, Speichern über Neuladen, Zeigen/Verbergen, Entfernen, Spielstart mit gespeichertem Key bis zum ersten Bild, Schmalansicht. Keine Konsolenfehler. Adrian hat Pages am 05.12.2026 eingeschaltet und bestätigt: läuft. Nicht gesondert getestet: Handy.

### 1.0 (01.11.2026)
- Inhaltlich identisch mit 0.8, nur als erste vollständige Version gekennzeichnet (Versionsnummer, Titel, CHANGELOG). Von Adrian als "wirklich gut" abgenommen.

### 0.8 (01.11.2026)
- Töne (`ton()`): Mit der Web Audio API erzeugt, keine Dateien. Klacken beim Öffnen der Box, richtig, falsch, Bonus, Joker, Spielende. Schalter "Ton an/aus" in der Kopfzeile, gespeichert in `data.ton` (localStorage). Browser starten Ton erst nach einem Klick, das passt hier, weil jeder Ton auf einen Klick folgt.
- Joker (`jokerNutzen()`): Zustand pro Zug in `spiel.joker` ('tipp', 'andere', 'zweite'), zurückgesetzt in `rundeStarten()`. "Andere Karte" und Neuladen nach Fehler behalten den Joker (`rundeStarten(true)`). Nach der Wahl sind die beiden anderen Knöpfe gesperrt.
- Tipp: Genre (fest hinterlegte TMDB-Genre-IDs auf Deutsch, bis zu 3) und Originalsprache (`Intl.DisplayNames`). Daten kommen aus der Discover-Abfrage, kein zusätzlicher Aufruf. Anzeige als Leiste oben im Bild.
- Zweite Chance: Man muss sie vor dem Legen wählen. Bei einem Fehler wird die Auflösung nicht gezeigt (sonst wäre das Jahr verraten), nur die gelegte Lücke wird rot gesperrt. Beim zweiten Versuch zählt das Ergebnis normal, auch der Bonus bei richtiger Karte.
- Getestet im Vorschau-Browser mit eingesetztem Spielstand (alle drei Joker, Sperre, zweiter Versuch), keine Konsolenfehler. Die Töne selbst habe ich nicht gehört.

### 0.7 (01.11.2026)
- Regeländerung: Bonuspunkt gibt es nur bei richtig einsortierter Karte. Bei falscher Karte erscheint statt "Titel gewusst / Nicht gewusst" nur "Weiter". Zusätzlich sperrt `titelAntwort()` den Bonus bei falschem Ergebnis.
- Regel "Titel" im Spielregel-Abschnitt oben und in der Hilfe entsprechend angepasst. Nicht im Browser getestet, nur geändert.

### 0.6 (01.11.2026)
- Bonus-Animation (`bonusAnimation()`): Bei "Titel gewusst" springt die Zahl im Bonus-Fach hoch, ein +1 steigt auf, nach 800 ms (`BONUS_ANIM_MS`) kommt der nächste Spieler. Ohne sichtbare Fächer (schmale Ansicht) gibt es keine Verzögerung. "Nicht gewusst" geht sofort weiter.
- Stapel anderer Spieler: Die Zeilen im Fach "Stand" sind Knöpfe. Klick zeigt den Stapel dieses Spielers im Fach oben links (Label "Stapel von"), nochmal klicken oder die nächste Runde bringt den aktiven Spieler zurück (`spiel.ansicht`).
- Verlorene Karte: Bei falscher Einsortierung erscheint der Film als rote, durchgestrichene Karte an der gewählten Stelle im Zeitstrahl, wackelt und blasst aus (`.karte.verloren`, `spiel.platzIndex`). Sie verschwindet mit dem nächsten Bild.
- Spielende: Das Fach oben rechts zeigt die Platzierung (Platz, Name, Wertung). Klick auf einen Platz zeigt dessen Kartenstapel im Fach oben links, Bonus und Runden passen sich an.
- Hilfetext um die Fächer ergänzt.
- Getestet im Vorschau-Browser mit eingesetzten Spielständen (falsche Karte, Stapelwechsel, Bonus-Verzögerung, Ende mit Klick auf Platz 2), keine Konsolenfehler. Nicht getestet: echtes Spiel mit TMDB, Schmalansicht.

### 0.5 (01.11.2026)
- Kartenstapel (`stapel()`): Im Fach oben links liegt unter "Am Zug" der Stapel des aktiven Spielers. Karten nach Jahr sortiert, pro Karte ein Streifen mit dem Jahr, Abstand schrumpft bei vielen Karten (reiner CSS-`calc`, passt sich der Fachhöhe an). Die zuletzt gewonnene Karte ist hervorgehoben und rutscht mit einer kurzen Animation herein.
- Spielende in der Box: Rangliste im Einsatz (auf dieselbe Weise skaliert wie das Spiel, `#skalEnde`), Fächer zeigen den Sieger mit Kartenstapel, Bonus und Anzahl Runden. Das Fach "Stand" ist am Ende leer. Bei Gleichstand zeigt der Stapel den ersten Sieger.
- Getestet im Vorschau-Browser mit einem eingesetzten Beispielspielstand (Spiel und Ende, Desktop-Breite). Nicht getestet: echtes Spiel mit TMDB, Schmalansicht.

### 0.4 (01.11.2026)
- Das Spiel läuft in der offenen Box. Start und Spiel liegen im selben Einsatz (`.box`), Deckel und Hintergrundbild bleiben. Nur das Spielende (Rangliste) ist noch eine normale Seite ohne Box.
- Spielfläche (`#skal`) hat eine feste Entwurfsgröße von 900 px Breite und wird per `scale()` auf den Einsatz der Box skaliert (`skalieren()`, ResizeObserver auf der Box). Das Bild nimmt die restliche Höhe, der Zeitstrahl ist 168 px hoch. Dadurch bleibt das Layout wie in 0.2 stabil, ohne Springen.
- Die vier Fächer zeigen den Spielstand (`faecherRendern()`): oben links "Am Zug" mit Karten, oben rechts "Stand" aller Spieler (Karten + Bonus, aktiver Spieler hervorgehoben), unten links (Chips) die Bonuspunkte des aktiven Spielers, unten rechts (Figuren) die Runde und das Ziel. Schriftgröße über `cqw`, skaliert also mit der Box.
- Die Auflösung (Jahr, Titel, Ergebnis) liegt als Leiste über dem unteren Bildrand. Das automatische Hinscrollen zu den Knöpfen ist entfernt, weil sie immer sichtbar sind.
- Unter 760 px: keine Fächer, keine Skalierung. Spielstand als Chips oben (wie in 0.1/0.2), Bild mit fester Höhe darunter der Zeitstrahl.
- Getestet im Vorschau-Browser mit einem eingesetzten Beispielspielstand (Desktop-Breite). Nicht getestet: ein echtes Spiel mit TMDB-Daten, Schmalansicht mit Spiel.

### 0.3 (01.11.2026)
- Startseite als Spielbox: Beim Laden liegt die geschlossene Schachtel mit Knopf "Box öffnen". Klick (auch auf das Bild) klappt den Deckel nach oben weg (CSS-3D, ca. 1 s), darunter erscheint die offene Box. Das Formular "Neues Spiel" (Spieler, Einstellungen) liegt im mittleren Einsatz und scrollt dort bei Bedarf.
- Nach dem Öffnen bleibt die Box offen. Zurück zur Startseite (Spiel beenden, Neues Spiel) zeigt direkt die offene Box, ohne Animation.
- Bildschirme unter 760 px: Die geschlossene Box bleibt, nach dem Öffnen wird das Formular normal darunter dargestellt (offenes Box-Bild ausgeblendet).
- Im Vorschau-Browser getestet (Desktop und schmal). Nicht getestet: der Wechsel von Box zu Spiel mit echten TMDB-Daten.

### 0.2 (01.11.2026)
- Layout-Fix: Beim Bildwechsel sprang das Fenster. Jetzt feste Maße für Bildfläche (46 % Fensterhöhe, 260–560 px), Zeitstrahl (180 px) und Knopfzeile (mind. 36 px). Der Auflösungsbereich ist vor der Auflösung nur unsichtbar statt ausgeblendet. Platz für die Scrollleiste ist reserviert. Von Adrian getestet, funktioniert sehr gut.

### 0.1 (01.11.2026)
- Prototyp mit allem oben Beschriebenen.

## Offen / Ideen


- Echtes Spiel mit TMDB durchspielen und Rückmeldungen einarbeiten.
- Ggf. Bildhöhe auf kleinen Fenstern anpassen (Auflösung kann dort aus dem Sichtfeld rutschen).

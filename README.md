# Blitzturnier

Badminton-Turniere im Browser organisieren, vom Eintragen der Namen bis zur Siegerehrung. Die Turnierleitung kann die App am Handy oder am Rechner bedienen.

**[Blitzturnier öffnen](https://dmeender.github.io/blitzturnier/)**

## Mit 30 Spielern ausprobieren

Öffne am Handy **Mehr → Daten & Sicherung → Demo mit 30 Spielern laden**. Am Rechner findest du **Daten & Sicherung** unter **Vorbereitung**. Die Demo startet mit sechs Feldern, Einzel, Gruppenphase und einem Satz bis 11.

**Die Demo ersetzt nach Bestätigung den aktuellen Turnierstand.** Sichere ein laufendes Turnier vorher mit **Backup sichern**.

## Ein Turnier leiten

1. **Turnier festlegen.** Gib den Turniernamen und die Zahl der Felder ein. Wähle Turnierform, Turniermodus und Spielmodus.
2. **Teilnehmende eintragen.** Füge Namen einzeln hinzu oder füge eine Liste mit einem Namen pro Zeile ein. Über die Suche kannst du Personen umbenennen, ersetzen oder ausscheiden lassen.
3. **Einteilung prüfen.** Bei festen Doppeln legst du die Paare fest. Bei einer Gruppenphase kannst du die Gruppenzahl ändern, neu mischen oder Plätze tauschen.
4. **Runde starten.** Wähle bei Bedarf einen gemeinsamen Rundentimer oder einzelne Feldtimer. Lose die erste Runde aus und starte die Uhr, sobald gespielt wird.
5. **Ergebnisse erfassen.** Tippe am Handy unter **Spiele** auf ein Feld. Trage die Satzstände auf der Klapptafel ein. Bei 1:1 erscheint der dritte Satz. Mit **Speichern & nächstes offenes Feld** wechselst du direkt zur nächsten Begegnung.
6. **Runde abschließen.** Sobald alle Ergebnisse vorliegen, schließt du die Runde ab. Der Hauptbutton am Handy führt zur nächsten Auslosung oder zur Endrunde.

Ein gerade gespeichertes Ergebnis kannst du in der offenen Runde acht Sekunden lang rückgängig machen. Zum Korrigieren öffnest du das Feld erneut.

## Turnierformen

| Variante | Ablauf |
| --- | --- |
| Einzel | Jede Person spielt einmal gegen jede andere. |
| Feste Doppel | Jedes Paar spielt einmal gegen jedes andere Paar. |
| Wechselnde Doppel · jeder mit jedem | Jede Partnerpaarung soll einmal gemeinsam spielen. Gegner können sich wiederholen. |
| Wechselnde Doppel · jeder gegen jeden | Jede Gegnerpaarung kommt höchstens einmal vor. Partner können sich wiederholen. |

Für **Einzel und feste Doppel** gibt es zusätzlich die **Gruppenphase mit Endrunde**. Ein festes Paar zählt als ein Teilnehmer. Die App schlägt möglichst Gruppen mit drei oder vier Teilnehmern vor. Innerhalb jeder Gruppe spielt jeder gegen jeden.

Bei zwei Gruppen treffen die Gruppensieger im Halbfinale auf die Zweitplatzierten der jeweils anderen Gruppe. Bei mehr Gruppen kommen alle Gruppensieger weiter. Freie Plätze gehen an die besten übrigen Teilnehmer. Dafür zählen zuerst die Siegquote, dann die Satzdifferenz und die Punktdifferenz je Spiel. Ein Spiel um Platz 3 lässt sich vor der ersten Auslosung zuschalten.

## Spielzeit und Tabelle

- **Standard** spielt ihr auf zwei Gewinnsätze bis 21, mit zwei Punkten Vorsprung und höchstens 30 Punkten pro Satz.
- **Kurz** spielt ihr einen Satz bis 11, mit zwei Punkten Vorsprung und höchstens 15 Punkten.
- Ein optionales Zeitlimit für den Rundentimer lässt die Ergebniseingabe auch nach Ablauf der Zeit zu.
- Bei Einzel und festen Doppeln schätzt die App nach mindestens zwei gemessenen Spielen die Endzeit anhand der Spieldauer und Feldzahl. Pausen sind dabei ausgeklammert.
- Unter **Tabelle** öffnet ein Tipp auf einen Namen am Handy die Statistik mit bisherigen Gegnern und erfassten Spielzeiten. Bei Gruppenspielen kannst du nach Gruppe filtern.

## Hallenansicht und Siegerehrung

Öffne die Hallenansicht am Handy unter **Mehr** oder unter **Spielrunde** am Rechner. Ziehe den zweiten Tab für die Projektion in ein eigenes Fenster und aktiviere dort das Vollbild. Die Tabelle kannst du in der Turnierleitung ein- und ausblenden.

Nach Turnierende kannst du erst die weiteren Plätze und dann Bronze, Silber und Gold mit Konfetti enthüllen. In der Hallenansicht funktionieren auch diese Tasten.

| Taste | Aktion |
| --- | --- |
| Leertaste oder → | Nächste Platzierung zeigen |
| ← | Einen Schritt zurückgehen |
| R | Siegerehrung zurücksetzen |

## Speichern und offline spielen

Die App speichert das Turnier lokal im verwendeten Browser. Die Hallenansicht übernimmt Änderungen in einem zweiten Tab desselben Browserprofils auf demselben Gerät. Ein separat geöffnetes Handy hat einen eigenen Datenstand.

Für einen Gerätewechsel exportierst du unter **Daten & Sicherung** ein JSON-Backup und importierst es auf dem Zielgerät. Der Import ersetzt nach Bestätigung den dortigen Stand.

Für den Offlinebetrieb kannst du die [index.html](index.html) herunterladen und im Browser öffnen. Einen online begonnenen Spielstand kannst du per Backup in die lokale Datei übernehmen.

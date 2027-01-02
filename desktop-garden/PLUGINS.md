# Desktop Garden: Anleitung für die Plugins

[Zurück zu Desktop Garden](../README.md#desktop-garden)

Desktop Garden bringt 13 Plugins mit. Jedes läuft in einem eigenen Beet auf dem Desktop, und zum
Installieren brauchst du kein Internet. Ohne den Garden-Look oder mit abgeschalteten Gartenwörtern
heißt ein Beet im Programm „Bereich“, sonst ist alles gleich.

![Die Plugins nebeneinander auf dem Desktop](assets/plugins/alle.jpg)

Alle Bilder zeigen eine Testkopie mit erfundenen Beispieldaten.

| Plugin | Wofür |
| --- | --- |
| [Notizen](#notizen) | Zettel auf dem Desktop, mit Kästchen zum Abhaken |
| [Aufgaben](#aufgaben) | Schlichte Aufgabenliste mit Erinnerungen |
| [Aufgabenplaner](#aufgabenplaner) | Große Aufgabenliste mit Unteraufgaben, Tags, Fälligkeit und Wiederholung |
| [Uhr](#uhr) | Uhrzeit und Datum, so groß wie das Beet |
| [Kalender](#kalender) | Monatsblatt zum Blättern, auf Wunsch mit Kalenderwochen |
| [Countdown](#countdown) | Tage bis zu deinen Terminen |
| [Wetter](#wetter) | Wetter jetzt und in den nächsten Tagen |
| [Starter](#starter) | Programme, Dateien und Ordner mit einem Klick öffnen |
| [Zwischenablage-Verlauf](#zwischenablage-verlauf) | Was du zuletzt kopiert hast |
| [Läuft gerade](#läuft-gerade) | Musik und Videos sehen, anhalten, weiterspringen |
| [PC-Status](#pc-status) | Auslastung, Netzwerk, IP-Adresse und freier Platz |
| [Pomodoro](#pomodoro) | Zeit für Arbeit und Pausen |
| [Home Assistant](#home-assistant) | Sensoren, Lichter und Schalter aus deinem Heimnetz |

## Ein Plugin hinzufügen

1. Öffne **Einstellungen › Werkzeuge**. Schneller geht es mit einem Rechtsklick auf den Titel eines
   Beets: **Zum Desktop hinzufügen › Neues Werkzeug…**. Im Tray-Menü steht **Neues Werkzeug…** auch.
2. Klicke beim gewünschten Plugin auf **Installieren**.
3. Das Programm zeigt, was das Plugin darf. Mit **Installieren und hinzufügen** kommt es als neues Beet auf
   den Desktop.

![Die Liste der Plugins in den Einstellungen](assets/plugins/einstellungen.png)

![Die Frage vor dem Installieren, hier beim Wetter](assets/plugins/frage.png)

Brauchst du ein Plugin mehrmals, etwa das Wetter für zwei Städte, wähle **Neues Werkzeug** und dann
seinen Namen. Dort stehen die installierten Plugins. Zur ganzen Liste führt **Aus dem Plugin-Store hinzufügen…**,
auch wenn es hier keinen Store gibt: Sie kommt aus dem Programm. Jedes Beet hat eigene Einstellungen und eigene
Daten.

Siehst du kein einziges Plugin auf dem Desktop, prüfe den Schalter **Werkzeuge** oben auf derselben Seite. Ist er
aus, sind alle Plugins ausgeblendet und angehalten.

## Einstellen, verschieben, entfernen

Ein Rechtsklick auf den Titel des Beets, im Garden-Look auch ein Klick auf die Blume, öffnet sein Menü:

- **Plugin-Einstellungen** führt zu den Einstellungen dieses Beets. Der Eintrag ist grau, wenn das
  Plugin keine hat.
- **Plugin-Details** zeigt Beschreibung und Rechte.
- **Plugin neu starten** hilft, wenn ein Plugin hängt.
- Manche Plugins haben hier eigene Befehle, der Kalender zum Beispiel „Nächster Monat“.

![Das Menü eines Plugin-Beets](assets/plugins/menue.png)

Verschieben, Größe ändern, einrollen und als Tab zusammenlegen geht wie bei jedem anderen Beet.
Eingerollt zeigen Uhr, Kalender, Countdown, Pomodoro und Aufgabenplaner das Wichtigste im Titel.

**Beet löschen** entfernt nur dieses eine Beet, Strg+Z holt es zurück. Seine Daten räumt das Programm beim
nächsten Start weg, außer ein Schnappschuss enthält das Beet noch.
**Deinstallieren** in den Details des Plugins löscht alle seine Beete samt Daten, auch den Text von
Notizen. Das Programm fragt vorher.

## Die Plugins

### Notizen

<img src="assets/plugins/notes.png" alt="Notizen mit Kästchen" width="446">

- Klicke in den Text und schreib los. Esc, Strg+Enter oder ein Klick daneben speichert.
- Eine Zeile, die mit `[ ]` beginnt, bekommt ein Kästchen. Abhaken kannst du es, ohne den Text zu öffnen.
- Enter in einer solchen Zeile legt das nächste Kästchen an, im Beetmenü geht das mit **Aufgabe hinzufügen**.

### Aufgaben

<img src="assets/plugins/todo.png" alt="Aufgabenliste mit Erinnerungen" width="446">

- Klicke in die oberste Zeile, tippe die Aufgabe und drücke Enter. Ein Klick auf eine Aufgabe hakt sie ab.
- Ein Rechtsklick auf eine Aufgabe bietet **Bearbeiten**, **Erinnerung setzen…** und **Löschen**.
- Erinnerungen gibt es einmalig, täglich, wöchentlich und monatlich. Zur gewählten Zeit erscheint eine Karte in der
  Ecke des Bildschirms, mit Ton, auch wenn das Beet eingerollt oder ausgeblendet ist.
- Eine wiederkehrende Aufgabe, die du abhakst, öffnet sich zum nächsten Termin von selbst wieder.
- **Erledigte Aufgaben löschen** steht im Beetmenü.

Einstellung: **Erledigte Aufgaben ausblenden**. Ein Beet fasst höchstens 200 Aufgaben. Erinnern kann
das Plugin nur, solange Desktop Garden läuft. War der PC aus, kommt die letzte verpasste Erinnerung nach.

### Aufgabenplaner

<img src="assets/plugins/flow-todo.png" alt="Aufgabenplaner mit Unteraufgaben und Tags" width="646">

Der große Bruder der Aufgaben, für Projekte mit mehreren Schritten.

- Oben eintippen, Enter speichert. **Alt+Umschalt+T** springt von überall in dieses Feld.
- Das Menü **⋯** an einer Aufgabe, oder ein Rechtsklick, setzt Priorität, Fälligkeit, Tags, Wiederholung, Erinnerung
  und Kartenfarbe.
- Unteraufgaben legst du mit **+** an, oder du ziehst eine Aufgabe auf eine andere.
- Ein Klick auf den Titel benennt um, ein Doppelklick öffnet die Notiz zur Aufgabe (Markdown).
- Bilder ziehst du aus dem Explorer auf eine Aufgabe. Das Plugin legt eine Kopie an.
- Filter, Sortierung, Gruppierung, Verlauf und Vorlagen stehen in der Leiste darüber.

Die Einstellungen sitzen im Plugin selbst, hinter dem Zahnrad oder der Taste `,`. Unter **Daten** kannst du die
Liste als JSON sichern und wieder einlesen. Dort steht auch die Übersicht der Tastenkürzel.

Dieses Plugin läuft als Webseite in WebView2 und braucht deshalb deutlich mehr Arbeitsspeicher als die
anderen. Reicht dir eine einfache Liste, nimm **Aufgaben**.

### Uhr

<img src="assets/plugins/clock.png" alt="Uhr mit Datum" width="446">

Uhrzeit und Datum im Format, das in Windows eingestellt ist. Die Schrift wächst mit dem Beet.
Einstellung: **Sekunden anzeigen**.

### Kalender

<img src="assets/plugins/calendar.png" alt="Kalender mit Kalenderwochen" width="446">

- **<** und **>** blättern durch die Monate, **Heute** springt zurück. Dasselbe steht im Beetmenü.
- Der heutige Tag ist umrandet.
- Termine zeigt der Kalender nicht, er ist nur ein Monatsblatt.

Einstellungen: **Erster Wochentag**, **ISO-Kalenderwochen anzeigen**, **Heutiges Datum im eingeklappten Zustand
anzeigen**, **Größere Kalenderschrift**.

### Countdown

<img src="assets/plugins/countdown.png" alt="Countdown zu mehreren Terminen" width="446">

Zeigt, wie viele Tage es bis zu deinen Terminen sind, den nächsten zuerst. Die Termine trägst du in den
Plugin-Einstellungen unter **Daten** ein, getrennt durch Semikolons:

```
2027-05-15 Tomaten ins Beet; 03-20 Frühlingsanfang; 15 Kompost wenden
```

| Schreibweise | Bedeutung |
| --- | --- |
| `2027-05-15 Name` | genau dieser Tag (Jahr-Monat-Tag) |
| `03-20 Name` | jedes Jahr am 20. März |
| `15 Name` | jeden Monat am 15. |

Monat und Tag haben in den ersten beiden Formen immer zwei Ziffern. Was das Plugin nicht versteht, zeigt es orange an.
Einstellung: **Vergangene Daten anzeigen**.

![Die Einstellungen des Countdowns](assets/plugins/details-countdown.png)

### Wetter

<img src="assets/plugins/weather.png" alt="Wetter in Berlin" width="446">

- Trage in den Plugin-Einstellungen unter **Stadt** deinen Ort ein. Bleibt das Feld leer, schätzt der Dienst den
  Ort aus deiner IP-Adresse.
- Ist das Beet hoch genug, siehst du drei Tage nebeneinander, sonst heute und morgen in einer Zeile.
- Das Wetter wird alle 30 Minuten neu geholt, solange das Beet zu sehen ist, oder mit dem Knopf oben rechts.

Die Daten kommen von `wttr.in`. Gesendet werden nur der Ort und die Sprache, und wie bei jeder Webseite
sieht der Dienst deine IP-Adresse.

### Starter

<img src="assets/plugins/launcher.png" alt="Starter mit Programmen und Ordnern" width="446">

- Zieh Programme, Dateien oder Ordner in das Beet, bis zu 20 auf einmal. Oder nutze im Beetmenü **Programm
  hinzufügen…**, **Datei hinzufügen…** und **Ordner hinzufügen…**.
- Ein einfacher Klick öffnet den Eintrag.
- Die Reihenfolge änderst du durch Ziehen oder per Rechtsklick mit **Nach oben**, **Nach unten** und **Ganz nach oben**.
- Entfernen geht in den Plugin-Einstellungen. Die Datei selbst bleibt, wo sie ist.

In den Plugin-Einstellungen kannst du dem Befehl **Starter anzeigen** ein Tastenkürzel geben. Es holt das Beet
über alle Fenster.

### Zwischenablage-Verlauf

<img src="assets/plugins/clipboard-history.png" alt="Verlauf der Zwischenablage" width="446">

- Ein Klick auf einen Eintrag kopiert ihn wieder. Ein Doppelklick zeigt mehr davon.
- Die Nadel heftet einen Eintrag an, der Papierkorb löscht ihn. Angeheftetes bleibt auch nach einem Neustart.
- **Alle löschen** entfernt alles, was nicht angeheftet ist.
- **Einträge bereinigen in** löscht nicht angeheftete Einträge nach der gewählten Zeit von selbst.
- Ohne den Haken bei **Einträge anzeigen** ist alles unscharf, bis die Maus darauf steht. Praktisch, wenn
  jemand mitschaut.

Das Plugin merkt sich Texte, Bilder und Dateilisten, die neuesten 30 Einträge ohne die angehefteten.
Es hört auch mit, wenn das Beet eingerollt oder ausgeblendet ist. Was ein Passwortmanager als vertraulich
markiert, lässt es aus. Kopierst du ein Passwort von Hand aus einer Textdatei, steht es im Verlauf. Alles
bleibt auf deinem PC.

### Läuft gerade

<img src="assets/plugins/now-playing.png" alt="Läuft gerade mit Titel, Cover und Knöpfen" width="446">

Zeigt Titel, Interpret und Cover und hat Knöpfe für zurück, Pause und weiter. Es sieht alles, was ein Programm an
Windows meldet, zum Beispiel Musik und Videos in Edge. VLC 3 und AIMP melden nichts und
bleiben deshalb unsichtbar. Einstellungen gibt es keine.

Verdeckt der Zaun die Knöpfe, zieh das Beet etwas höher.

### PC-Status

<img src="assets/plugins/pc-status.png" alt="PC-Status mit Auslastung und Laufwerken" width="446">

- CPU, Arbeitsspeicher, Grafikkarte, Netzwerk und der Platz auf jedem Laufwerk, alle 2 Sekunden neu. Hohe
  Werte werden orange oder rot, ein Laufwerk mit weniger als 10 % freiem Platz rot.
- Ein Klick auf die IP-Adresse kopiert sie.
- **Task-Manager öffnen** macht genau das.

Die Temperatur der Grafikkarte erscheint nur, wenn ihr Treiber sie meldet. Ohne Grafikkarte, etwa in
einer virtuellen Maschine, fehlt die Zeile. Einstellungen gibt es keine.

### Pomodoro

<img src="assets/plugins/pomodoro.png" alt="Pomodoro, angehalten" width="446">

25 Minuten arbeiten, 5 Minuten Pause, und nach vier Runden eine lange Pause von 15 Minuten.

- **Start**, **Pause**, **Überspringen** und **Zurücksetzen** steuern die Uhr. Im Beetmenü wechselst du direkt zu
  Fokus, kurzer oder langer Pause.
- Am Ende einer Phase erscheint eine Karte in der Ecke, auch wenn das Beet ausgeblendet ist.
- Unten steht, wie viel du heute geschafft hast.

Einstellungen: **Fokusdauer**, **Kurze Pause**, **Lange Pause**, **Fokuseinheiten bis zur langen Pause**, **Nächste
Phase automatisch starten** und **Ton bei Benachrichtigung abspielen**.

### Home Assistant

<img src="assets/plugins/home-assistant.png" alt="Home Assistant mit Beispielgeräten" width="446">

Zeigt Geräte aus deinem [Home Assistant](https://www.home-assistant.io). Lichter und Schalter, Ventilatoren und
Helfer vom Typ „Schalter“ kannst du direkt schalten, alles andere wird nur angezeigt. Einrichten in den Plugin-Einstellungen:

1. **Adresse von Home Assistant**: zum Beispiel `192.168.1.20` oder `homeassistant.local`. Der Port ist
   immer 8123.
2. **Langlebiges Zugriffstoken**: legst du in Home Assistant in deinem Profil unter „Sicherheit“ an. Es liegt
   verschlüsselt auf diesem PC, auf einem anderen PC trägst du es neu ein.
3. **Angezeigte Entitäten**: die Kennungen mit Kommas getrennt, etwa `light.schreibtisch,
   sensor.wohnzimmer`, höchstens 30. Leer zeigt die ersten 30. Bei sehr vielen Geräten bittet dich das Plugin, sie
   einzutragen.

![Die Einstellungen von Home Assistant](assets/plugins/details-home-assistant.png)

Die Werte werden alle 30 Sekunden gelesen. Das Plugin spricht nur mit der Adresse, die du einträgst, und
unverschlüsselt über `http`. Nutze es also nur im eigenen Netz.

## Was geht ins Netz, was liegt wo

Nur zwei Plugins verbinden sich nach außen: **Wetter** mit `wttr.in` und **Home Assistant** mit dem Gerät, das
du einträgst. Alle anderen arbeiten ohne Netz.

Der Text von **Notizen** und die Plugin-Einstellungen stecken in der Konfiguration und damit auch in den täglichen Sicherungen.
Die Listen von Aufgaben und Aufgabenplaner, der Stand von Pomodoro und angeheftete Kopien liegen
dagegen in `plugins-data` im Konfigurationsordner, bei der portablen Version
`config\<PC-Name>\plugins-data`. Die täglichen Sicherungen enthalten sie nicht. Wer sie behalten will, kopiert diesen
Ordner mit, solange das Programm beendet ist.

## Wenn etwas nicht klappt

| Problem | Lösung |
| --- | --- |
| Alle Plugins sind weg | Schalter **Werkzeuge** unter Einstellungen › Werkzeuge einschalten |
| Ein Plugin meldet, dass es beendet wurde | Es startet nach 5 Sekunden neu. Nach drei Abstürzen in einer Stunde hilft **Plugin neu starten** |
| Wetter: „Gerade kein Wetter von wttr.in“ | Der Dienst antwortet nicht. Das Plugin versucht es zur genannten Zeit wieder |
| Wetter: falscher Ort | **Stadt** eintragen, der Ort aus der IP-Adresse ist nur geschätzt |
| Aufgabenplaner bleibt leer und nennt WebView2 | WebView2 installieren oder aktualisieren, dann Desktop Garden neu starten |
| Starter öffnet sich nicht per Tastenkürzel | Ein anderes Programm hält das Kürzel. In den Plugin-Einstellungen ein anderes wählen |
| Home Assistant antwortet nicht | Adresse prüfen. Das Plugin erreicht nur Port 8123 über `http` |
| Home Assistant nimmt das Token nicht an | Neues langlebiges Token anlegen und eintragen |

Eigene Plugins lädst du unter Einstellungen › Werkzeuge mit **Lokales Plugin laden…**. Niemand prüft sie, nimm
also nur welche, denen du vertraust.

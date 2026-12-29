# Neu in Murmel

> Was sich in welcher Version getan hat. Murmel holt sich Updates selbst.

https://atomicwastaken.github.io/murmel-app/neues/

## 1.0.29: Kein „Das hat nicht geklappt“ mehr mitten im Diktat (2026-12-29)

- Behoben: Mac: Manchmal stürzt die Spracherkennung von macOS ab, während du sprichst. Bisher brach Murmel das Diktat dann ab. Jetzt schreibt dein geladenes Sprachmodell den Text allein fertig.

## 1.0.28: Die Kapsel ist auch im Vollbild da (2026-12-29)

- Behoben: Mac: Beim Diktieren in einer Vollbild-App blieb die Kapsel manchmal unsichtbar. Jetzt erscheint sie auch dort.

## 1.0.27: Ein neues Sprachmodell, das weniger falsch versteht (2026-12-28)

- Neu: Unter „Einstellungen → Erkennung“ gibt es jetzt „Am genauesten“ (2,4 GB). Es macht weniger Fehler, vor allem bei Lärm, und läuft wie alles andere nur auf deinem Rechner. Dahinter steckt Cohere Transcribe 2. Dein bisheriges Modell bleibt eingestellt, bis du wechselst.
- Neu: Einzelne Diktate kannst du damit im Verlauf auch nachträglich neu erkennen lassen.

## 1.0.26: Verbesserungen ohne fremde Zeichen (2026-12-28)

- Behoben: Hast du am Ende zwei Wörter durch eins ersetzt, landete manchmal Text aus der nächsten Zeile im Verlauf. Jetzt zählt nur noch, was zum Diktat gehört.
- Behoben: Linux: Strg + Rücktaste löscht auch mit der rechten Strg-Taste und mit der Feststelltaste als Strg ganze Wörter im Verlauf mit. Bei Wörtern wie „it’s“ rät Murmel nicht mehr.

## 1.0.25: Die KI gibt nicht mehr so schnell auf (2026-12-28)

- Behoben: Linux: Ist auf deinem System ein Proxy eingerichtet, startete die KI nie. Jetzt spricht Murmel direkt mit ihr.
- Behoben: Kommt das Sprachmodell mit deiner Grafikkarte nicht zurecht, rechnet es auf dem Prozessor weiter, statt aufzugeben. Und braucht es zum Laden länger als eine Minute, lädt es weiter, statt von vorn anzufangen.
- Neu: Fehlerbericht: Klappt etwas nicht, sicherst du unter „Einstellungen → Allgemein“ eine Datei, die du weitergeben kannst. Darin steht, was Murmel wann in welcher App gemacht hat, aber nie, was du diktierst oder tippst. Von selbst verschickt Murmel nichts.

## 1.0.24: Verbesserungen kommen zuverlässig an (2026-12-28)

- Behoben: Linux: In Discord, Slack, VS Code und ähnlichen Apps ging eine Verbesserung verloren, wenn du danach gleich weitergeschrieben oder neu diktiert hast. Murmel bekommt sie jetzt mit.
- Besser: Linux: Eingefügte Wörter, Akzente und „Rückgängig“ zählen beim Verbessern jetzt mit. Unter Hyprland und Sway liest Murmel die Markierung auch direkt aus Apps, die über XWayland laufen.
- Besser: Antwortet eine App kurz nicht, achtet Murmel trotzdem weiter auf deine Verbesserung.

## 1.0.23: Schreibstile erfinden nichts mehr dazu (2026-12-28)

- Behoben: Beim Anpassen des Tons hängte die KI manchmal einen Satz an, den du nie gesagt hast. Das passiert nicht mehr, und auch kein Wochentag wird mehr vertauscht.
- Besser: Verbesserst du dich auf Spanisch, Französisch, Italienisch oder Portugiesisch mitten im Satz, bleibt nur die richtige Fassung stehen.
- Behoben: „En camel case“ und „main punto swift“ schreiben jetzt auch in diesen Sprachen richtigen Code.

## 1.0.22: Murmel spricht vier neue Sprachen (2026-12-28)

- Neu: Murmel gibt es jetzt auch auf Spanisch, Französisch, Italienisch und brasilianischem Portugiesisch. Die Sprache wählst du unter „Einstellungen → Allgemein“, sonst richtet sie sich nach deinem System.
- Neu: Sprachbefehle verstehen diese Sprachen auch: Apps öffnen und schließen, rechnen, im Web suchen und das letzte Diktat ändern.
- Besser: In diesen Sprachen verschwinden jetzt auch Füllwörter, und „nueva línea“ oder „à la ligne“ beginnt eine neue Zeile.

## 1.0.21: Verbessern klappt jetzt auch in Discord unter Linux (2026-12-28)

- Behoben: Linux: Murmel merkt jetzt auch in Discord, VS Code, Slack und Terminals, wenn du ein Diktat von Hand verbesserst. Diese Apps verraten ihren Text nicht, deshalb verfolgt Murmel dort nach dem Einfügen bis zu zwei Minuten lang deine Tasten. Gespeichert wird nur das geänderte Diktat.
- Besser: Linux: Der Befehl zum Einrichten heißt jetzt auch --setup, das Rückgängigmachen auch --remove.
- Behoben: Mac: Im Verlauf wird „Von dir verbessert“ nicht mehr abgeschnitten.

## 1.0.20: Murmel merkt, was du änderst (2026-12-28)

- Neu: Verbesserst du ein Diktat von Hand, zeigt dir Murmel kurz, dass es die Änderung bemerkt hat. Im Verlauf steht dann der verbesserte Text mit dem Hinweis „Von dir verbessert“.
- Besser: „Mach das kürzer“ und „Letztes Diktat einfügen“ benutzen jetzt deinen verbesserten Text.

## 1.0.19: „Mach das kürzer“ (2026-12-28)

- Neu: Letztes Diktat per Sprache ändern: Sag als Sprachbefehl „Mach das kürzer“ oder „Ersetz Dienstag durch Mittwoch“. Markieren musst du nichts. „Rückgängig“ holt den alten Text zurück.
- Neu: Noch einmal erkennen: Hat Murmel dich falsch verstanden, hört es im Verlauf noch einmal hin, mit anderem Modell oder in anderer Sprache. Schalte dafür unter „Einstellungen → Datenschutz“ das Behalten von Aufnahmen ein.

## 1.0.18 (2026-12-28)

- Neu: Beim Laden eines Modells siehst du Prozent und Geschwindigkeit, in der Einführung und in den Einstellungen.
- Besser: Linux: Auch beim Laden einer neuen Version siehst du Prozent und Geschwindigkeit.

## 1.0.17: Welche KI darf es sein? (2026-12-28)

- Neu: Die Einführung fragt jetzt, ob und welche KI dir helfen soll. Ansehen kannst du sie unter „Einstellungen → Allgemein“ noch einmal.
- Besser: Linux: Die Einführung führt Schritt für Schritt durch Tastatur, Sprachen und KI, und am Ende probierst du es gleich aus.
- Besser: Ist die KI aus, ist alles, was sie braucht, ausgegraut und gesperrt, statt zu verschwinden.
- Besser: Mehrere Modelle laden jetzt nacheinander, ohne dass du warten musst.

## 1.0.16: Alles an seinem Platz (2026-12-28)

- Neu: Mac: Du wählst, welche KI schreibt: Apple Intelligence oder ein geladenes Modell. Beides läuft auf deinem Mac und lässt sich unter „Einstellungen → KI“ abschalten.
- Neu: Mac: Zur Erkennung gibt es jetzt auch das kleine, schnelle Modell. Downloads lassen sich abbrechen und später fortsetzen.
- Neu: Linux: Fährst du mit der Maus auf die wartende Kapsel, öffnet sich eine Leiste: freihändig diktieren, Sprachbefehl, Umschreiben, Schreibstil und mehr. Dafür muss „Murmel immer anzeigen“ an sein.
- Neu: Linux: Murmel sitzt jetzt auch in der Systemleiste, mit allen Befehlen und der Wahl des Mikrofons.
- Besser: Die Einstellungen sind neu sortiert. Aufnahme, Erkennung, KI, Text und Updates haben eigene Bereiche.
- Besser: Alle Seiten und Einstellungen sind auf Mac und Linux gleich aufgebaut.
- Behoben: Linux: Die genaue KI lässt sich wieder laden. In 1.0.14 und 1.0.15 schlug der Download fehl.

## 1.0.15 (2026-12-28)

- Neu: Murmel zeigt dir nach jedem Update, was neu ist. Nachlesen kannst du es unter „Einstellungen → Updates“.

## 1.0.14: KI auch unter Linux (2026-12-28)

- Neu: Linux: KI auf dem eigenen Rechner: Sie löst Selbstkorrekturen auf, trifft den Tonfall und ändert markierten Text auf Zuruf. Laden kannst du sie unter „Einstellungen → KI“.
- Neu: Linux: Strg+Super+U öffnet deine Vorlagen für markierten Text.
- Behoben: Beim Umschreiben bleibt deine eigene Anrede stehen, und Platzhalter wie „[Ihr Name]“ fallen weg.

## 1.0.13 (2026-12-27)

- Behoben: Mac: Beim Umschreiben wird ein Datum wie „14. März“ nicht mehr zerteilt.

## 1.0.12: Musik aus, Mikro an (2026-12-27)

- Neu: Auf Wunsch sind Musik und Videos still, solange du diktierst.
- Neu: Linux: Diktate passen sich dem Satz an, in den du sie einfügst.
- Neu: Linux: Verbesserst du einen Namen nach dem Einfügen, merkt Murmel ihn sich.

## 1.0.11: Linux holt auf (2026-12-27)

- Neu: Linux: Beim Sprechen liest du in der Kapsel mit, und sie kann immer sichtbar bleiben.
- Neu: Linux: Apps per Stimme schließen und ausblenden.
- Neu: Linux: Ein Notizfenster zum Drauflosreden und eine Karte, die Korrekturen zeigt.
- Neu: Linux: Mikrofon auswählen. Unterbrochene Diktate gehen nicht mehr verloren.

## 1.0.10 (2026-12-27)

- Behoben: Mac: Der Rand des Fensters ist in den Ecken gleichmäßig breit.

## 1.0.9: Stumm in Anrufen (2026-12-27)

- Neu: In Anrufen hört dich niemand, solange du diktierst.
- Besser: Ein Ring um das Schließen-Kreuz zeigt, wie lange ein Hinweis noch bleibt.
- Besser: Die Seitenleiste meldet sich nur noch, wenn es etwas zu tun gibt.
- Behoben: Linux: Einstellungen bleiben nach einem Neustart erhalten.

## 1.0.8: So sprichst du (2026-12-27)

- Neu: Statistik mit Stimmprofil: wie viel, wann und wie schnell du sprichst.
- Neu: Auf der Startseite steht jedes Mal ein anderer Tipp.
- Besser: Der Verlauf ist in Seiten aufgeteilt.
- Behoben: Kopierte Bilder und Dateien bleiben nach dem Einfügen in der Zwischenablage.

## 1.0.7 (2026-12-27)

- Behoben: Linux: Die Kapsel erscheint auf dem Bildschirm, den du gerade benutzt.
- Behoben: Linux: Kein breiter Rand mehr um das Fenster.

## 1.0.6 (2026-12-27)

- Neu: Du kannst die Einführung wiederholen und alle Daten zurücksetzen.
- Behoben: Mac: In Auswahlmenüs reicht ein Klick.

## 1.0.5 (2026-12-27)

- Besser: Nach Updates suchen und sie installieren sind jetzt zwei getrennte Schritte.

## 1.0.4: Hello, Murmel (2026-12-27)

- Neu: Murmel spricht Englisch: Die Sprache der Oberfläche stellst du unter „Allgemein“ ein.
- Neu: Freihändig diktieren: Diktattaste und Leertaste drücken, dann loslassen.
- Besser: Neues App-Symbol.
- Besser: Mac: Das Installationsfenster zeigt, wohin Murmel gehört.

## 1.0.3: Immer auf dem neuesten Stand (2026-12-27)

- Neu: Murmel hält sich selbst aktuell.
- Neu: Helles und dunkles Aussehen, oder wie im System.

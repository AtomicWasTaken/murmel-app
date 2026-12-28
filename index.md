# Murmel

> Murmel ist die kostenlose Diktier-App für Mac und Linux. Sie schreibt in jeder App mit, ohne Ähms, mit Punkt und Komma.

Kostenlos. Für macOS 26 auf Apple Silicon, auch für Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/

## Laden

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## Was mit deinen Daten passiert

- **Aufnahme:** Wird nach dem Diktat gelöscht, außer du behältst sie, um noch einmal hinhören zu lassen. Nach einem Absturz rettet Murmel daraus deinen Text.
- **Fenster:** Murmel liest beim Diktieren mit, damit Namen stimmen. Gespeichert wird davon nichts, Passwortfelder bleiben außen vor.
- **Verlauf:** Liegt in deinem Benutzerordner. Du kannst ihn jederzeit löschen.
- **Internet:** Nur, um die Modelle für Erkennung und KI einmal zu laden, nach Updates zu schauen und wenn du eine Websuche diktierst. Die Update-Suche lässt sich abschalten.

## Tasten

- **Diktieren:** Halten, reden, loslassen. Der Text steht dort, wo dein Cursor ist. Mac: fn. Linux: Strg rechts.
- **Freihändig:** Lass los und rede weiter. Ein Druck auf die Diktiertaste beendet das Diktat. Mac: fn + Leertaste. Linux: Strg rechts + Leertaste.
- **Befehl geben:** Halten und sagen, was passieren soll. „Mach das kürzer“ ändert dein letztes Diktat. Mac: fn + ⌃. Linux: Strg rechts + Strg links.
- **Umschreiben:** Text markieren, drücken, wählen: kürzer, förmlicher oder als Liste. Mac: ⌃ + ⌘ + U. Linux: Strg + Super + U.
- **Noch mal einfügen:** Setzt dein letztes Diktat an einer anderen Stelle ein. Mac: ⌃ + ⌘ + V. Linux: Strg + Super + V.
- **Notiz:** Öffnet ein kleines Fenster für alles, was noch keinen Platz hat. Mac: ⌃ + ⌘ + M. Linux: Strg + Super + M.

## Fragen und Antworten

### Welchen Rechner brauche ich?

Einen Mac mit Apple Silicon und macOS 26 oder neuer. Oder Linux mit glibc ab 2.39, zum Beispiel Arch, Fedora oder Ubuntu ab 24.04. Beide Versionen können dasselbe.

### Wozu ist die KI da?

Sie löst Versprecher auf, trifft den Tonfall und ändert Text auf Zuruf. Auf dem Mac nimmt Murmel Apple Intelligence oder ein geladenes Modell, unter Linux ein geladenes. Sie läuft nur auf deinem Rechner. Ohne sie entfernt Murmel weiter Füllwörter und beachtet dein Wörterbuch.

### Geht das ohne Internet?

Ja, sobald die Sprachmodelle einmal geladen sind. Für die Spracherkennung sind das bis zu 574 MB. Auf Wunsch kommt eine KI mit 3,4 oder 5,2 GB dazu.

### Welche Sprachen versteht es?

Abgestimmt ist Murmel auf Deutsch, Englisch, Spanisch, Französisch, Italienisch und brasilianisches Portugiesisch, auch bei Sprachbefehlen und in der App selbst. Bis zu drei Sprachen stellst du ein, und Murmel erkennt, welche du gerade sprichst. Weitere wie Niederländisch oder Polnisch schreibt es mit, räumt sie aber weniger gründlich auf.

### Klappt es wirklich in jeder App?

Einfügen kann Murmel fast überall, nur nicht in Passwortfelder. Namen aus dem Fenster und das Lernen neuer Wörter funktionieren in Apps, die ihren Text für die Bedienungshilfen freigeben. Unter Linux lernt Murmel auch in anderen Apps wie Discord, indem es nach dem Einfügen bis zu zwei Minuten deine Tasten verfolgt. Das letzte Diktat ändern geht nicht in Terminals.

### Warum braucht es Freigaben?

Das Mikrofon zum Zuhören, die Bedienungshilfen zum Einfügen und um die Taste zu bemerken. Auf Wunsch kommt die Zwischenablage dazu, damit Kopiertes erhalten bleibt. Unter Linux nimmt dich Murmel in die Gruppe input auf, damit es die Diktattaste bemerkt. Das gilt dann für alle Programme, die du startest: Auch sie könnten deine Tastatur mitlesen.

# Diktieren unter Linux

> Murmel bringt Spracheingabe in jede Linux-App. Du hältst die rechte Strg-Taste, redest, lässt los, und der Text steht am Cursor.

Stand: 28. Dezember 2026 · https://atomicwastaken.github.io/murmel-app/linux/

## Installieren

Murmel ist ein AppImage, also eine einzige Datei. Leg sie zuerst dorthin, wo sie bleiben soll, denn sie aktualisiert sich selbst.

```sh
curl -LO https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage
chmod +x murmel-linux-x86_64.AppImage
./murmel-linux-x86_64.AppImage --einrichten
```

Danach einmal ab- und wieder anmelden, die Datei starten, die **rechte Strg-Taste** halten und losreden.

- **ARM:** Nimm die [Datei für aarch64](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage).
- **Ubuntu und Debian:** Bei jeder [Version](https://github.com/AtomicWasTaken/murmel-app/releases/latest) liegt auch ein `.deb`. Es meldet Updates nur, statt sie zu installieren.

## Was du brauchst

Eine Distribution mit glibc ab 2.39, zum Beispiel Arch, Fedora oder Ubuntu ab 24.04, auf x86_64 oder arm64. Murmel läuft unter X11 und über XWayland auch unter Wayland. Eine Grafikkarte hilft über Vulkan, ist aber keine Pflicht.

## Wichtig: die Gruppe input

`--einrichten` nimmt dich in die Gruppe `input` auf. Sonst bemerkt Murmel die Diktattaste nicht. **Das gilt dann für alle Programme, die du startest:** Jedes davon könnte deine Tastatur mitlesen. Mit `--einrichten --entfernen` machst du es rückgängig.

## Was unter Wayland anders ist

- Getestet haben wir Murmel unter X11 und unter Wayland mit Sway. Auf anderen Desktops kann es kleine Unterschiede geben.
- Apps per Stimme schließen oder ausblenden geht unter X11, Sway und Hyprland. GNOME und KDE verraten unter Wayland nicht, welche Fenster offen sind. Dort öffnet Murmel Apps nur.

## Was Murmel aus deinen Worten macht

- Es streicht Ähms und setzt Punkt und Komma.
- Es schreibt Namen und Fachbegriffe so, wie sie in deinem Wörterbuch stehen.
- Mit KI löst es Versprecher auf, trifft den Ton der App und ändert Text auf Zuruf. Die KI ist Gemma 4 über llama.cpp, 3,4 oder 5,2 GB groß, freiwillig und läuft auf deinem Rechner.

## Die wichtigsten Tasten

| Taste | Wirkung |
| --- | --- |
| Strg rechts halten | Diktieren |
| Strg rechts und Leertaste | Freihändig weiterreden |
| Strg rechts und Strg links halten | Befehl geben oder letztes Diktat ändern |
| Strg+Super+U | Markierten Text umschreiben |
| Strg+Super+V | Letztes Diktat noch mal einfügen |
| Esc | Abbrechen |

## Weiterlesen

- [Diktieren auf dem Mac](https://atomicwastaken.github.io/murmel-app/mac/)
- [Murmel und Wispr Flow im Vergleich](https://atomicwastaken.github.io/murmel-app/wispr-flow-alternative/)
- [Datenschutz](https://atomicwastaken.github.io/murmel-app/datenschutz/)

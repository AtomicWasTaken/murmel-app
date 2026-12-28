<p align="center">
  <a href="https://atomicwastaken.github.io/murmel-app/"><img src="bilder/banner.png" alt="Red einfach drauflos" width="100%"></a>
</p>

<p align="center">
  <b>Taste halten, reden, loslassen.</b><br>
  Murmel schreibt in jeder App mit, streicht Ähms und Versprecher und setzt Punkt und Komma.<br>
  Auf deinem Rechner, nicht in der Cloud.
</p>

<p align="center">
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg"><img src="bilder/knopf-mac.png" alt="Für den Mac laden" height="52"></a>
  &nbsp;
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage"><img src="bilder/knopf-linux.png" alt="Für Linux laden" height="52"></a>
</p>

<p align="center">
  <a href="https://atomicwastaken.github.io/murmel-app/">Webseite</a> ·
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases">Alle Versionen</a> ·
  <a href="https://github.com/AtomicWasTaken/murmel-app/issues/new/choose">Fehler melden</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="bilder/start-dunkel.png">
  <img src="bilder/start-hell.png" alt="Murmels Startseite mit dem Verlauf der letzten Diktate">
</picture>

## Aus Gerede wird Text

| Gesagt | Geschrieben |
| --- | --- |
| Hallo Jonas, <del>ähm,</del> wir treffen uns am <del>Dienstag, äh, nein, am</del> Mittwoch um 10 Uhr. Kannst du<del>, ähm, kannst du</del> bitte die Unterlagen mitbringen? Und<del>, äh,</del> sag Mia Bescheid, dass<del>, dass</del> sie auch kommen soll. | Hallo Jonas, wir treffen uns am Mittwoch um 10 Uhr. Kannst du bitte die Unterlagen mitbringen? Und sag Mia Bescheid, dass sie auch kommen soll. |

Ein echtes Ergebnis vom Mac. Im Verlauf steht zu jedem Diktat, was Murmel geändert hat.

## Was es kann

| | Mac | Linux |
| --- | :---: | :---: |
| In jeder App diktieren, auf Deutsch, Englisch und in weiteren Sprachen | ✓ | ✓ |
| Beim Sprechen mitlesen | ✓ | ✓ |
| Füllwörter streichen, Satzzeichen setzen | ✓ | ✓ |
| Wörterbuch für Namen und Fachbegriffe | ✓ | ✓ |
| Snippets: ein Stichwort sagen, ganzen Text bekommen | ✓ | ✓ |
| Per Sprache Apps öffnen, rechnen, im Web suchen | ✓ | ✓ |
| Apps per Sprache schließen und ausblenden | ✓ | ✓ ¹ |
| Ein Diktat noch einmal erkennen, mit anderem Modell oder in anderer Sprache | ✓ | ✓ |
| In Anrufen stumm, solange du diktierst | ✓ ² | ✓ |
| Notizfenster, Verlauf und Statistik | ✓ | ✓ |
| Oberfläche auf Deutsch oder Englisch, hell oder dunkel | ✓ | ✓ |
| **Mit KI auf deinem Rechner** | | |
| Versprecher auflösen („Dienstag, nein, Mittwoch“) | ✓ | ✓ |
| Tonfall je App: förmlich, freundlich, knapp | ✓ | ✓ |
| Text markieren und sagen, was anders werden soll | ✓ | ✓ |
| Letztes Diktat ändern: „Mach das kürzer“ | ✓ | ✓ |

¹ Unter X11, Sway und Hyprland. ² In Apps wie Discord und Teams, nicht im Browser.

Die KI ist freiwillig. Auf dem Mac nimmt Murmel Apple Intelligence oder ein geladenes Modell, unter Linux ein geladenes: „Genau“ (5,2 GB, ab 12 GB Arbeitsspeicher) oder „Schnell“ (3,4 GB). Ohne KI bleibt alles aus dem oberen Teil der Tabelle.

<table>
  <tr>
    <td width="50%"><img src="bilder/schreibstil.png" alt="Schreibstil für private Nachrichten, E-Mail und Arbeit"></td>
    <td width="50%"><img src="bilder/umschreiben.png" alt="Vorlagen zum Umschreiben von markiertem Text"></td>
  </tr>
  <tr>
    <td align="center">Für jede App der passende Ton</td>
    <td align="center">Markierten Text umschreiben</td>
  </tr>
</table>

## Installieren

### Mac

Braucht macOS 26 und Apple Silicon.

1. [Murmel.dmg](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg) öffnen und Murmel in „Programme“ ziehen.
2. Murmel starten. Die App ist nicht von Apple beglaubigt, deshalb blockiert macOS sie beim ersten Mal. Unter **Systemeinstellungen → Datenschutz & Sicherheit** auf **Dennoch öffnen** klicken.
3. Mikrofon und Bedienungshilfen freigeben, <kbd>fn</kbd> halten und losreden.

### Linux

Eine einzige Datei für Arch, Fedora, Ubuntu ab 24.04 und andere mit glibc ab 2.39:

```sh
curl -LO https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage
chmod +x murmel-linux-x86_64.AppImage
./murmel-linux-x86_64.AppImage --einrichten
```

Danach einmal ab- und wieder anmelden, die Datei starten, die **rechte Strg-Taste** halten und losreden.

> [!WARNING]
> `--einrichten` nimmt dich in die Gruppe `input` auf, sonst bemerkt Murmel die Diktattaste nicht. Das gilt für alle Programme, die du startest: Jedes davon könnte deine Tastatur mitlesen. `--einrichten --entfernen` macht es rückgängig.

<details>
<summary>Andere Pakete</summary>

- **ARM:** [murmel-linux-aarch64.AppImage](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)
- **Ubuntu und Debian:** ein `.deb` liegt bei jeder [Version](https://github.com/AtomicWasTaken/murmel-app/releases/latest). Es meldet Updates nur, statt sie zu installieren. Eingerichtet wird mit `murmel-einrichten`.
- **Prüfsummen:** `SHA256SUMS` bei jeder Version.

</details>

## Tasten

| | Mac | Linux |
| --- | --- | --- |
| Diktieren | <kbd>fn</kbd> halten | <kbd>Strg rechts</kbd> halten |
| Freihändig | <kbd>fn</kbd> <kbd>Leertaste</kbd> | <kbd>Strg rechts</kbd> <kbd>Leertaste</kbd> |
| Befehl geben | <kbd>fn</kbd> <kbd>⌃</kbd> halten | <kbd>Strg rechts</kbd> <kbd>Strg links</kbd> halten |
| Letztes Diktat ändern | <kbd>fn</kbd> <kbd>⌃</kbd> halten und „Mach das kürzer“ sagen | <kbd>Strg rechts</kbd> <kbd>Strg links</kbd> halten und „Mach das kürzer“ sagen |
| Vorlage auf markierten Text | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>U</kbd> | <kbd>Strg</kbd> <kbd>Super</kbd> <kbd>U</kbd> |
| Notizfenster | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>M</kbd> | <kbd>Strg</kbd> <kbd>Super</kbd> <kbd>M</kbd> |
| Letztes Diktat einfügen | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>V</kbd> | <kbd>Strg</kbd> <kbd>Super</kbd> <kbd>V</kbd> |
| Abbrechen | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

Die Diktattaste lässt sich umstellen.

## Was deinen Rechner verlässt

Deine Stimme und deine Texte nicht. Ins Internet geht Murmel nur, um die Modelle für Erkennung und KI einmal zu laden, nach Updates zu schauen und wenn du eine Websuche diktierst. Die Update-Suche lässt sich in den Einstellungen abschalten.

Aufnahmen löscht Murmel nach dem Diktat, außer du behältst sie in den Einstellungen für eine Weile.

Neue Versionen lädt Murmel im Hintergrund. Installiert wird nur, was die richtige Unterschrift trägt.

## Gebaut mit

[whisper.cpp](https://github.com/ggml-org/whisper.cpp), [llama.cpp](https://github.com/ggml-org/llama.cpp) mit Gemma 4 und [Silero VAD](https://github.com/snakers4/silero-vad), auf dem Mac dazu Apples Sprachmodelle und [Sparkle](https://sparkle-project.org), unter Linux [GTK 4](https://gtk.org).

Hier liegen die fertigen Dateien und die Webseite. Der Quellcode ist nicht öffentlich.

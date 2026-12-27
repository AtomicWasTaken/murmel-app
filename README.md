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
| In jeder App diktieren, Deutsch und Englisch | ✓ | ✓ |
| Oberfläche auf Deutsch oder Englisch, hell oder dunkel | ✓ | ✓ |
| Füllwörter streichen, Satzzeichen setzen | ✓ | ✓ |
| Wörterbuch für Namen und Fachbegriffe | ✓ | ✓ |
| Snippets: ein Stichwort sagen, ganzen Text bekommen | ✓ | ✓ |
| Per Sprache Apps öffnen, rechnen, im Web suchen | ✓ | ✓ |
| Versprecher auflösen („Dienstag, nein, Mittwoch“) | ✓ | |
| Tonfall je App: förmlich, freundlich, knapp | ✓ | |
| Text markieren und sagen, was anders werden soll | ✓ | |
| Beim Sprechen mitlesen | ✓ | |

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

Braucht macOS 26 und Apple Silicon. Zum vollständigen Aufräumen und Umschreiben muss Apple Intelligence eingeschaltet sein.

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
| Markierten Text umschreiben | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>U</kbd> | |
| Abbrechen | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

Die Diktattaste lässt sich umstellen.

## Was deinen Rechner verlässt

Deine Stimme und deine Texte nicht. Ins Internet geht Murmel nur, um einmal die Sprachmodelle zu laden, nach Updates zu schauen und wenn du eine Websuche diktierst. Die Update-Suche lässt sich in den Einstellungen abschalten.

Neue Versionen lädt Murmel im Hintergrund. Installiert wird nur, was die richtige Unterschrift trägt.

## Gebaut mit

[whisper.cpp](https://github.com/ggml-org/whisper.cpp) und [Silero VAD](https://github.com/snakers4/silero-vad), auf dem Mac dazu Apples Sprachmodelle und [Sparkle](https://sparkle-project.org), unter Linux [GTK 4](https://gtk.org).

Hier liegen die fertigen Dateien und die Webseite. Der Quellcode ist nicht öffentlich.

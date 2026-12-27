# Murmel

Diktieren in jeder App, ohne Cloud: Taste halten, sprechen, loslassen. Hier liegen die fertigen Dateien für Mac und Linux.

- **Webseite:** https://atomicwastaken.github.io/murmel-app/
- **Mac** (macOS 26, Apple Silicon): [Murmel.dmg](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg) öffnen und Murmel in „Programme“ ziehen. Die App ist nicht von Apple beglaubigt: Beim ersten Start unter Systemeinstellungen → Datenschutz & Sicherheit auf „Dennoch öffnen“ klicken.
- **Linux** (x86_64, glibc ab 2.39, etwa Arch, Fedora oder Ubuntu 24.04):

      curl -LO https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage
      chmod +x murmel-linux-x86_64.AppImage
      ./murmel-linux-x86_64.AppImage --einrichten

  Danach einmal ab- und wieder anmelden und die Datei starten. `--einrichten` nimmt dich in die Gruppe `input` auf, damit Murmel die Diktattaste bemerkt. Das gilt für alle Programme, die du startest: Jedes davon könnte deine Tastatur mitlesen.

Beide aktualisieren sich danach selbst.

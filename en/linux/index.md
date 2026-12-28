# Dictation on Linux

> Murmel brings voice typing to every Linux app. Hold the right Ctrl key, talk, let go, and the text appears at your cursor.

As of December 28, 2026 · https://atomicwastaken.github.io/murmel-app/en/linux/

## Install

Murmel is an AppImage, a single file. Put it where you want to keep it first, because it updates itself.

```sh
curl -LO https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage
chmod +x murmel-linux-x86_64.AppImage
./murmel-linux-x86_64.AppImage --einrichten
```

Then log out and back in, start the file, hold the **right Ctrl key**, and start talking. (`--einrichten` is German for “set up”.)

- **ARM:** Use the [aarch64 file](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage).
- **Ubuntu and Debian:** Each [release](https://github.com/AtomicWasTaken/murmel-app/releases/latest) also has a `.deb`. It only tells you about updates instead of installing them.

## What you need

A distribution with glibc 2.39 or later, for example Arch, Fedora, or Ubuntu from 24.04, on x86_64 or arm64. Murmel runs on X11 and, through XWayland, on Wayland. A graphics card helps through Vulkan but isn’t required.

## Important: the input group

`--einrichten` adds you to the `input` group. Without it, Murmel can’t notice the dictation key. **This then applies to every program you start:** any of them could read your keyboard. Run `--einrichten --entfernen` to undo it.

## What is different on Wayland

- We have tested Murmel on X11 and on Wayland with Sway. Other desktops may differ slightly.
- Closing or hiding apps by voice works on X11, Sway, and Hyprland. On Wayland, GNOME and KDE don’t reveal which windows are open, so Murmel can only open apps there.

## What Murmel does with your words

- It drops the ums and adds punctuation.
- It writes names and technical terms the way they are in your dictionary.
- With AI, it resolves slips of the tongue, matches the tone of the app, and changes text when you ask. The AI is Gemma 4 running through llama.cpp. It takes 3.4 or 5.2 GB, is optional, and runs on your computer.

## The most important keys

| Key | What it does |
| --- | --- |
| Hold right Ctrl | Dictate |
| Right Ctrl and Space | Keep talking hands-free |
| Hold right Ctrl and left Ctrl | Give a command or change the last dictation |
| Ctrl+Super+U | Rewrite selected text |
| Ctrl+Super+V | Paste the last dictation again |
| Esc | Cancel |

## Read on

- [Dictation on Mac](https://atomicwastaken.github.io/murmel-app/en/mac/)
- [Murmel and Wispr Flow compared](https://atomicwastaken.github.io/murmel-app/en/wispr-flow-alternative/)
- [Privacy](https://atomicwastaken.github.io/murmel-app/en/privacy/)

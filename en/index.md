# Murmel

> Murmel is the free dictation app for Mac and Linux. It types along in every app, without the ums and with the commas in place.

Free. For macOS 26 on Apple silicon, also for Linux (x86_64, arm64). https://atomicwastaken.github.io/murmel-app/en/

## Download

- [Mac (DMG)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg)
- [Linux x86_64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage)
- [Linux arm64 (AppImage)](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)

## What happens to your data

- **Recording:** Deleted after each dictation, unless you keep it so Murmel can listen again. After a crash, Murmel uses it to rescue your text.
- **Window:** Murmel reads along while you dictate so that it gets names right. None of it is stored, and password fields are left alone.
- **History:** Lives in your user folder. You can delete it at any time.
- **Internet:** Only to download the speech and AI models once, to check for updates, and when you dictate a web search. You can turn off the update check.

## Keys

- **Dictate:** Hold, talk, let go. The text appears where your cursor is. Mac: fn. Linux: Ctrl right.
- **Go hands-free:** Let go and keep talking. Press the dictation key once more to finish. Mac: fn + Space. Linux: Ctrl right + Space.
- **Give a command:** Hold and say what should happen. “Make it shorter” changes your last dictation. Mac: fn + ⌃. Linux: Ctrl right + Ctrl left.
- **Rewrite:** Select text, press, pick one: shorter, more formal, or as a list. Mac: ⌃ + ⌘ + U. Linux: Ctrl + Super + U.
- **Paste again:** Puts your last dictation in another place. Mac: ⌃ + ⌘ + V. Linux: Ctrl + Super + V.
- **Take a note:** Opens a small window for anything that doesn’t have a place yet. Mac: ⌃ + ⌘ + M. Linux: Ctrl + Super + M.

## Questions and answers

### What computer do I need?

A Mac with Apple silicon and macOS 26 or later. Or Linux with glibc 2.39 or later, for example Arch, Fedora, or Ubuntu from 24.04. Both versions can do the same things.

### What is the AI for?

It resolves slips of the tongue, finds the right tone, and changes text when you ask. On the Mac, Murmel uses Apple Intelligence or a downloaded model, on Linux a downloaded one. It runs only on your computer. Without it, Murmel still removes filler words and follows your dictionary.

### Does it work offline?

Yes, once the language models are downloaded. Speech recognition takes up to 574 MB. If you want the AI, that adds 3.4 or 5.2 GB.

### Which languages does it understand?

Murmel is tuned for English, German, Spanish, French, Italian, and Brazilian Portuguese, including voice commands and the app itself. You can set up to three languages, and Murmel detects which one you are speaking. It also writes others such as Dutch or Polish, but cleans them up less thoroughly.

### Does it really work in every app?

Murmel can insert text almost anywhere except in password fields. Picking up names from the window and learning new words work in apps that share their text with the accessibility features. On Linux, Murmel also learns in other apps such as Discord by following your keys for up to two minutes after inserting. Changing the last dictation doesn’t work in terminals.

### Why does it need permissions?

The microphone to listen, and accessibility to insert text and notice the key. If you like, you can add the clipboard, so that what you copied is kept. On Linux, Murmel adds you to the input group so that it notices the dictation key. That then applies to every program you start: they could read your keyboard too.

<p align="center">
  <a href="https://atomicwastaken.github.io/murmel-app/en/"><img src="images/banner.png" alt="Just start talking" width="100%"></a>
</p>

<p align="center">
  <b>Hold a key, talk, let go.</b><br>
  Murmel types along in every app, cuts the ums and slips, and adds the punctuation.<br>
  On your computer, not in the cloud.
</p>

<p align="center">
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg"><img src="images/button-mac.png" alt="Download for Mac" height="52"></a>
  &nbsp;
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage"><img src="images/button-linux.png" alt="Download for Linux" height="52"></a>
</p>

<p align="center">
  <a href="https://atomicwastaken.github.io/murmel-app/en/">Website</a> ·
  <a href="https://atomicwastaken.github.io/murmel-app/en/changelog/">What’s new</a> ·
  <a href="https://github.com/AtomicWasTaken/murmel-app/releases">All versions</a> ·
  <a href="https://github.com/AtomicWasTaken/murmel-app/issues/new/choose">Report a bug</a> ·
  <a href="https://atomicwastaken.github.io/murmel-app/">Auf Deutsch</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/home-dark.png">
  <img src="images/home-light.png" alt="Murmel’s home page with the history of recent dictations">
</picture>

## From talk to text

| Said | Written |
| --- | --- |
| Hi Jonas. <del>Um,</del> let's meet on <del>Tuesday, I mean</del> Wednesday at 10 AM. Could you<del>, um, could you</del> bring the documents? And <del>uh,</del> let Emma know <del>that, that</del> she should come too. | Hi Jonas. Let's meet on Wednesday at 10 AM. Could you bring the documents? And let Emma know she should come too. |

A real result from the Mac. The history shows what Murmel changed in each dictation.

## What it can do

| | Mac | Linux |
| --- | :---: | :---: |
| Dictate in every app, in English, German, and more languages | ✓ | ✓ |
| Read along while you speak | ✓ | ✓ |
| Remove filler words, add punctuation | ✓ | ✓ |
| Dictionary for names and technical terms | ✓ | ✓ |
| Snippets: say a keyword, get the whole text | ✓ | ✓ |
| Open apps, do math, and search the web by voice | ✓ | ✓ |
| Quit and hide apps by voice | ✓ | ✓ ¹ |
| Recognize a dictation again, with another model or in another language | ✓ | ✓ |
| Muted in calls while you dictate | ✓ ² | ✓ |
| Note window, history, and statistics | ✓ | ✓ |
| Interface in English or German, light or dark | ✓ | ✓ |
| **With AI on your computer** | | |
| Resolve slips (“Tuesday, no, Wednesday”) | ✓ | ✓ |
| Tone per app: formal, friendly, concise | ✓ | ✓ |
| Select text and say what should change | ✓ | ✓ |
| Change the last dictation: “Make it shorter” | ✓ | ✓ |

¹ On X11, Sway, and Hyprland. ² In apps such as Discord and Teams, not in the browser.

The AI is optional. On the Mac, Murmel uses Apple Intelligence or a downloaded model, on Linux a downloaded one: “Accurate” (5.2 GB, from 12 GB of memory) or “Fast” (3.4 GB). Without AI you keep everything in the upper part of the table.

<table>
  <tr>
    <td width="50%"><img src="images/writing-style.png" alt="Writing style for personal messages, email, and work"></td>
    <td width="50%"><img src="images/rewrite.png" alt="Templates for rewriting selected text"></td>
  </tr>
  <tr>
    <td align="center">The right tone for every app</td>
    <td align="center">Rewrite selected text</td>
  </tr>
</table>

## Install

### Mac

Requires macOS 26 and Apple silicon.

1. Open [Murmel.dmg](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/Murmel.dmg) and drag Murmel to Applications.
2. Start Murmel. The app is not notarized by Apple, so macOS blocks it the first time. Under **System Settings → Privacy & Security**, click **Open Anyway**.
3. Allow the microphone and Accessibility, hold <kbd>fn</kbd>, and start talking.

### Linux

A single file for Arch, Fedora, Ubuntu 24.04 or later, and others with glibc 2.39 or later:

```sh
curl -LO https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-x86_64.AppImage
chmod +x murmel-linux-x86_64.AppImage
./murmel-linux-x86_64.AppImage --setup
```

Then log out and back in, start the file, hold the **right Ctrl key**, and start talking.

> [!WARNING]
> `--setup` adds you to the `input` group; without it, Murmel can’t notice the dictation key. This applies to every program you start: any of them could read your keyboard. `--setup --remove` undoes it.

<details>
<summary>Other packages</summary>

- **ARM:** [murmel-linux-aarch64.AppImage](https://github.com/AtomicWasTaken/murmel-app/releases/latest/download/murmel-linux-aarch64.AppImage)
- **Ubuntu and Debian:** there is a `.deb` with every [version](https://github.com/AtomicWasTaken/murmel-app/releases/latest). It only tells you about updates instead of installing them. Set it up with `murmel-setup`.
- **Checksums:** `SHA256SUMS` with every version.

</details>

## Keys

| | Mac | Linux |
| --- | --- | --- |
| Dictate | Hold <kbd>fn</kbd> | Hold <kbd>Right Ctrl</kbd> |
| Hands-free | <kbd>fn</kbd> <kbd>Space</kbd> | <kbd>Right Ctrl</kbd> <kbd>Space</kbd> |
| Give a command | Hold <kbd>fn</kbd> <kbd>⌃</kbd> | Hold <kbd>Right Ctrl</kbd> <kbd>Left Ctrl</kbd> |
| Change the last dictation | Hold <kbd>fn</kbd> <kbd>⌃</kbd> and say “Make it shorter” | Hold <kbd>Right Ctrl</kbd> <kbd>Left Ctrl</kbd> and say “Make it shorter” |
| Template for selected text | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>U</kbd> | <kbd>Ctrl</kbd> <kbd>Super</kbd> <kbd>U</kbd> |
| Note window | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>M</kbd> | <kbd>Ctrl</kbd> <kbd>Super</kbd> <kbd>M</kbd> |
| Paste the last dictation | <kbd>⌃</kbd> <kbd>⌘</kbd> <kbd>V</kbd> | <kbd>Ctrl</kbd> <kbd>Super</kbd> <kbd>V</kbd> |
| Cancel | <kbd>Esc</kbd> | <kbd>Esc</kbd> |

You can change the dictation key.

## What leaves your computer

Not your voice and not your text. Murmel only goes online to download the speech and AI models once, to check for updates, and when you dictate a web search. You can turn off the update check in the settings.

Murmel deletes recordings after each dictation, unless you choose to keep them for a while in the settings.

It downloads new versions in the background and only installs what carries the right signature.

## Built with

[whisper.cpp](https://github.com/ggml-org/whisper.cpp), [llama.cpp](https://github.com/ggml-org/llama.cpp) with Gemma 4, and [Silero VAD](https://github.com/snakers4/silero-vad), plus Apple’s language models and [Sparkle](https://sparkle-project.org) on the Mac, and [GTK 4](https://gtk.org) on Linux.

This repo holds the finished files and the website. The source code is not public.

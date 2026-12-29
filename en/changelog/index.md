# New in Murmel

> What changed in which version. Murmel fetches updates by itself.

https://atomicwastaken.github.io/murmel-app/en/changelog/

## 1.0.29: No more “That didn’t work” in the middle of a dictation (2026-12-29)

- Fixed: Mac: Sometimes the speech recognition in macOS crashes while you speak. Until now, Murmel then gave up on the dictation. Now your downloaded speech model finishes the text on its own.

## 1.0.28: The capsule also shows in full screen (2026-12-29)

- Fixed: Mac: When dictating in a full-screen app, the capsule sometimes stayed invisible. Now it appears there too.

## 1.0.27: A new speech model that mishears less (2026-12-28)

- New: Under “Settings → Recognition” there is now “Most accurate” (2.4 GB). It makes fewer mistakes, especially with background noise, and like everything else it runs only on your computer. Behind it is Cohere Transcribe 2. Your current model stays selected until you switch.
- New: You can also use it to recognize single dictations in the history again.

## 1.0.26: Edits without stray characters (2026-12-28)

- Fixed: If you replaced two words at the end with one, text from the next line sometimes ended up in the history. Now only what belongs to the dictation counts.
- Fixed: Linux: Ctrl+Backspace now also counts as deleting a whole word with the right Ctrl key and with Caps Lock set up as Ctrl. With words such as “it’s”, Murmel no longer guesses.

## 1.0.25: The AI no longer gives up so easily (2026-12-28)

- Fixed: Linux: If your system uses a proxy, the AI never started. Murmel now talks to it directly.
- Fixed: If the language model can’t cope with your graphics card, it continues on the processor instead of giving up. And if it takes longer than a minute to load, it keeps loading instead of starting over.
- New: Report: if something goes wrong, save a file under “Settings → General” that you can pass on. It says what Murmel did, when and in which app, but never what you dictate or type. Murmel sends nothing by itself.

## 1.0.24: Edits are noticed reliably (2026-12-28)

- Fixed: Linux: In Discord, Slack, VS Code and similar apps, an edit got lost if you kept writing or dictated again right away. Murmel now catches it.
- Improved: Linux: Pasted words, accents and “Undo” now count when you edit. On Hyprland and Sway, Murmel also reads the selection directly from apps running through XWayland.
- Improved: If an app doesn’t respond for a moment, Murmel still keeps watching for your edit.

## 1.0.23: Writing styles no longer make things up (2026-12-28)

- Fixed: When adjusting the tone, the AI sometimes added a sentence you never said. That no longer happens, and weekdays are no longer swapped either.
- Improved: When you correct yourself mid-sentence in Spanish, French, Italian or Portuguese, only the right version stays.
- Fixed: “En camel case” and “main punto swift” now write proper code in these languages too.

## 1.0.22: Murmel speaks four new languages (2026-12-28)

- New: Murmel is now available in Spanish, French, Italian and Brazilian Portuguese. Choose the language in “Settings → General”, otherwise it follows your system.
- New: Voice commands understand these languages too: opening and closing apps, calculating, searching the web and changing your last dictation.
- Improved: Filler words now disappear in these languages too, and “nueva línea” or “à la ligne” starts a new line.

## 1.0.21: Edits are now noticed in Discord on Linux (2026-12-28)

- Fixed: Linux: Murmel now also notices in Discord, VS Code, Slack and terminals when you correct a dictation by hand. These apps don’t share their text, so Murmel follows your keys there for up to two minutes after inserting. Only the corrected dictation is saved.
- Improved: Linux: Setting up now also works with --setup, and undoing it with --remove.
- Fixed: Mac: The history no longer cuts off “Edited by you”.

## 1.0.20: Murmel notices your edits (2026-12-28)

- New: When you correct a dictation by hand, Murmel briefly shows that it noticed. The history then has the corrected text, marked “Edited by you”.
- Improved: “Make it shorter” and “Paste last dictation” now use your corrected text.

## 1.0.19: “Make it shorter” (2026-12-28)

- New: Change your last dictation by voice: as a voice command, say “Make it shorter” or “Replace Tuesday with Wednesday”. No need to select anything. “Undo” brings the old text back.
- New: Recognize again: if Murmel misheard you, it can listen again from the history, with another model or in another language. To use it, turn on keeping recordings under “Settings → Privacy”.

## 1.0.18 (2026-12-28)

- New: While a model downloads, you can see the percentage and speed, in the introduction and in the settings.
- Improved: Linux: You also see the percentage and speed while a new version downloads.

## 1.0.17: Pick your AI (2026-12-28)

- New: The introduction now asks whether and which AI should help you. You can see it again under “Settings → General”.
- Improved: Linux: The introduction walks you through keyboard, languages and AI step by step, and you can try it right away at the end.
- Improved: When the AI is off, everything that needs it is greyed out and locked instead of disappearing.
- Improved: Several models now download one after another, without you having to wait.

## 1.0.16: Everything in its place (2026-12-28)

- New: Mac: Choose which AI does the writing: Apple Intelligence or a downloaded model. Both run on your Mac and can be turned off under “Settings → AI”.
- New: Mac: Recognition now also offers the small, fast model. Downloads can be cancelled and resumed later.
- New: Linux: Point at the waiting capsule and a toolbar opens: hands-free dictation, voice commands, rewriting, writing style and more. “Always show Murmel” must be on for this.
- New: Linux: Murmel now also lives in the system tray, with all commands and the choice of microphone.
- Improved: Settings are sorted anew. Recording, recognition, AI, text and updates have their own tabs.
- Improved: All pages and settings are arranged the same way on Mac and Linux.
- Fixed: Linux: The accurate AI can be downloaded again. In 1.0.14 and 1.0.15 the download failed.

## 1.0.15 (2026-12-28)

- New: After every update, Murmel shows you what’s new. You can look it up any time under “Settings → Updates”.

## 1.0.14: AI on Linux, too (2026-12-28)

- New: Linux: AI on your own computer: it resolves self-corrections, matches your tone and edits selected text when you ask. Download it under “Settings → AI”.
- New: Linux: Ctrl+Super+U opens your templates for selected text.
- Fixed: Rewriting keeps your own greeting and drops placeholders such as “[Your name]”.

## 1.0.13 (2026-12-27)

- Fixed: Mac: Rewriting no longer splits German dates such as “14. März”.

## 1.0.12: Music off, mic on (2026-12-27)

- New: Music and videos can go quiet while you dictate.
- New: Linux: Dictations adapt to the sentence you insert them into.
- New: Linux: If you correct a name after inserting, Murmel remembers it.

## 1.0.11: Linux catches up (2026-12-27)

- New: Linux: Read along in the capsule while you speak, and keep it visible all the time if you like.
- New: Linux: Quit and hide apps by voice.
- New: Linux: A note window for talking away, and a card that shows corrections.
- New: Linux: Choose your microphone. Interrupted dictations are no longer lost.

## 1.0.10 (2026-12-27)

- Fixed: Mac: The window rim is even in the corners.

## 1.0.9: Muted in calls (2026-12-27)

- New: Nobody on a call hears you while you dictate.
- Improved: A ring around the close button shows how long a notice stays.
- Improved: The sidebar only speaks up when there is something to do.
- Fixed: Linux: Settings survive a restart.

## 1.0.8: This is how you talk (2026-12-27)

- New: Statistics with a voice profile: how much, when and how fast you speak.
- New: The home page shows a different tip each time.
- Improved: The history is split into pages.
- Fixed: Copied images and files stay on the clipboard after inserting text.

## 1.0.7 (2026-12-27)

- Fixed: Linux: The capsule appears on the screen you are using.
- Fixed: Linux: No more wide border around the window.

## 1.0.6 (2026-12-27)

- New: You can repeat the introduction and reset all data.
- Fixed: Mac: One click is enough in selection menus.

## 1.0.5 (2026-12-27)

- Improved: Checking for updates and installing them are now separate steps.

## 1.0.4: Hello, Murmel (2026-12-27)

- New: Murmel speaks English: choose the interface language under “General”.
- New: Hands-free dictation: press the dictation key and space, then let go.
- Improved: New app icon.
- Improved: Mac: The install window shows where Murmel belongs.

## 1.0.3: Always up to date (2026-12-27)

- New: Murmel keeps itself up to date.
- New: Light and dark appearance, or the same as your system.

# ATLAS

**Audio-Triggered Local Assistant System.** An offline voice assistant for Windows.

Most software makes you learn how it works. ATLAS does the opposite: its job is to understand *you*, and to work for you the way *you* want it to work.

Say "hey Atlas", wait for the beep, then say a command like "volume up", "open Notepad then maximize" or "close Chrome".

No cloud. No account. No internet while it runs. The wake word, the speech recognition and the voice all run on your own PC.

> **This is an early test build (v0.1.0-test).** It is for a small group of testers and it stops working after 14 days. Your feedback decides what gets fixed first.

---

## What you can say

| Area | Examples |
| --- | --- |
| Sound | "volume up", "volume fifty percent", "mute" |
| Apps | "open Spotify", "switch to Chrome", "close Notepad" |
| Windows | "snap Chrome left", "maximize Notepad", "restore Notepad" |
| Chains | "open Notepad then maximize", "open Spotify then play music" |
| Media | "play music", "pause", "next song", "restart the song" |
| System | "take a screenshot", "what time is it", "lock my PC" |
| Dictation | "start dictation", then talk, then "stop dictation" |
| Your PC's apps | "scan for apps" teaches ATLAS the apps installed on your PC |

**No need to say "hey Atlas" every time.** After a command, ATLAS keeps listening for about 6 seconds. Say the next command straight away. Serious commands (shutdown, restart, sign out) always need the wake word.

If ATLAS is unsure, it asks "Did you mean ...?". Say yes or no. After a "no", just say what you meant.

## Install

1. Go to the [Releases page](https://github.com/Keonii01/atlas-voice-assistant/releases) and download `ATLAS-Setup.exe`.
2. Run it. Windows may show a blue **"Windows protected your PC"** screen, because this test build is not signed yet. Click **More info**, then **Run anyway**.
3. Follow the installer. A short setup window opens the first time ATLAS starts: pick your microphone, stay quiet for a few seconds, and say "hey Atlas" three times.
4. Look for the ATLAS ring in the system tray (bottom right, near the clock). It has small eyes that blink.

Works on Windows 10 and Windows 11. It needs a microphone. The installer is about 330 MB. Dictation needs an extra download of about 150 to 480 MB, which the installer lets you choose.

**Check the download if you like.** The SHA256 and the VirusTotal result are written in the release notes.

## Good to know

- **ATLAS needs your microphone.** If it cannot hear you, open Windows Settings, then Privacy (or Privacy and security), then Microphone, and make sure desktop apps are allowed to use it.
- **The first start can take a little while**, especially on older PCs. ATLAS plays a soft sound when it has finished loading and is ready to listen.
- **To pause or stop it**, click the ATLAS ring in the system tray. The flyout has Pause listening and Quit.
- **Some apps open slowly.** ATLAS shows a small message at the top of your screen the moment it understands you, for example "Opening WhatsApp." If the window takes a few seconds to appear, that is the app starting up. It is not ATLAS being slow.
- **Wait for the beep** after "hey Atlas" on the first command. After that, follow-ups need no wake word and no beep.
- **It listens a little longer after each command.** That is how follow-ups work.
- **Older PCs** (about 2012-era) take longer to start, and their second-guessing step takes 4 to 5 seconds. Everything still works.
- **In a loud room or with a video playing**, ATLAS may wake by mistake. Pause it from the tray or use the shortcut **Ctrl+Alt+Space**, which wakes it without the name.
- **Unusual app names** such as inZOI may not be understood yet. Smarter app names are on the list.
- **"Restart the song"** presses Previous. In the first 3 seconds of a song, Spotify goes to the earlier track instead.
- **Nothing leaves your PC.** ATLAS keeps a small log of what it heard in `%APPDATA%\ATLAS\atlas.log`. It never sends it anywhere. If you report a problem, you may be asked to share part of it.

## Help me test it

Please use ATLAS normally for a day or two, then fill in the short feedback form: **[Open the feedback form](https://docs.google.com/forms/d/e/1FAIpQLSc3e79cuILuJaKEl0dvT7rvYbK1HogOjnx0jyjB6iMjD-Hpmg/viewform)**

Things worth paying attention to while you use it:

- Does "hey Atlas" wake it when you say it, and does it stay quiet when you do not?
- Does it understand your accent and your microphone?
- Which command did it get wrong, and what did you say?
- Did it ever wake by itself (from music, a video, or people talking)?
- Do follow-ups feel natural, or does the 6-second window get in the way?
- Which apps did it fail to open, and which ones were slow?

If something goes wrong, note what you said and what happened. A short description is enough.

## Test build rules

- It stops after 14 days, or on the end date written in the release notes, whichever comes first. When it ends, ATLAS tells you and offers to remove itself.
- To remove it any time: Windows Settings, Apps, ATLAS, Uninstall.

## Roadmap

Finish Version 1 with the test round. Then a settings window, live dictation, smarter app names, and a small set of safe PC-fixing skills. Everything optional that needs the internet will be clearly separate from the offline core.

## Contact

Built by **Osho Moboluware (Keon)**. Questions and bug reports: oshomoboluwareo@gmail.com

---

*Built with Python, Vosk, Piper, Whisper, pycaw and pywin32, with a React interface in pywebview.*

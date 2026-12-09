# ATLAS

**Audio-Triggered Local Assistant System.** An offline voice assistant for Windows. Say "hey Atlas", wait for the beep, then say a command.

## What it can do

- Volume, brightness, screenshots, lock, time and battery
- Open apps and folders, and close them
- Move windows: "put Notepad on the left side", maximize, minimize, restore
- Media keys: play, pause, next track
- Two commands in one: "open Spotify and play music"
- Plain English: if it is unsure it asks "Did you mean...?" and remembers your answer
- Dictation: speak and it types into the app you choose (optional download)

## Private by design

The wake word, speech recognition and the voice all run on your own PC. There is no account and no cloud, and ATLAS does not need the internet while you use it. It only reacts after you say "hey Atlas".

It keeps a plain text log of what it heard (atlas.log) on your PC to help with testing. That file never leaves your PC unless you choose to send it.

The internet is used only for two optional things during setup: a Microsoft component the setup window needs on some PCs, and the dictation model if you tick it.

## Download

Go to **Releases** (on the right of this page) and download `ATLAS-Setup.exe` from the latest release. You need Windows 10 or 11 and a working microphone.

## Install

1. Run `ATLAS-Setup.exe`.
2. Windows may show "Windows protected your PC", because the app is new and not signed yet. Click **More info**, then **Run anyway**.
3. Follow the setup. A short wizard tunes ATLAS to your microphone and room.
4. Say "hey Atlas", wait for the beep, and try a command.

To check your download is exactly what I built, compare its SHA256 hash with the one in the release notes. In PowerShell: Get-FileHash ATLAS-Setup.exe -Algorithm SHA256

## About this test build

This is version 0.1.0, a test build. It works for 14 days from the first time you start it, and it stops for everyone on 1 January 2027. When it ends it tells you and asks if you want it removed. It never removes itself unless you say yes.

## Help me test it

Please fill in the test card (about 30 minutes): https://docs.google.com/forms/d/e/1FAIpQLSc3e79cuILuJaKEl0dvT7rvYbK1HogOjnx0jyjB6iMjD-Hpmg/viewform

Then send me the filled card and your atlas.log file. To find the log, press the Windows key and R together, type %APPDATA%\ATLAS and press Enter.

## About

Built by Osho Moboluware (Keon). The source code is not public yet.

Contact: [oshomoboluwareo@gmail.com | +234-913-733-0077]

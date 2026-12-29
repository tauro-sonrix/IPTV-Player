![IPTV-Player](images/banner.png)

**English** · [Deutsch](README.de.md) · [Русский](README.ru.md)

# IPTV-Player

A simple IPTV player for Windows. Paste your M3U link, pick a channel, watch and record.

**[⬇ Download the installer](../../releases/latest)** (Windows 10 version 1809 or later and Windows 11, 64-bit)

![Player with channel list and running programmes](images/player-en.png)

## Features

- **Your own link:** M3U playlists, direct streams and local M3U files
- **Recording:** one click, original quality, saved as MKV, MP4 or TS
- **One connection:** live picture and recording share a single connection to your provider
- **Scheduled and background recording:** record one channel while you watch another, if your provider allows two connections
- **Programme guide (EPG):** see what is on now and next, and schedule recordings from the guide
- **On now:** filter channels by running programmes, or search for a programme title
- **Large lists:** groups, favorites and fast search, tested with 20,000 channels
- **Reconnects by itself** and continues the recording if the stream drops
- **20 languages**, chosen during installation

| Programme guide | Recordings |
|---|---|
| ![Programme guide](images/guide-en.png) | ![Recordings](images/recordings-en.png) |

## Installation

1. Download `IPTV-Player-Setup.exe` from [Releases](../../releases/latest).
2. Run it and choose your language. No administrator rights are needed.
3. Paste your link at the top and click **Load**.

The installer is not code-signed, so Windows may show a SmartScreen warning. Only continue if you downloaded the file from this page: **More info → Run anyway**.

## Keyboard shortcuts

| Key | Action |
|---|---|
| Space | Pause / resume |
| F11 or double-click | Full screen |
| Esc | Leave full screen |
| M | Mute |
| Ctrl+R | Start / stop recording |

## Good to know

- **No channels are included.** You need your own link. Only use and record streams you are allowed to.
- The programme guide only appears if your provider supplies the data. You can also add your own XMLTV link under **My lists**.
- For scheduled recordings, the PC must be on and the program open.
- Links and settings, including login details, are stored unencrypted in `%APPDATA%\IPTV-Player`. Do not share this folder.
- Windows 7, 8 and 32-bit Windows are not supported.

## Languages

Belarusian, Bulgarian, Chinese (Simplified), Czech, Dutch, English, French, German, Hungarian, Italian, Polish, Portuguese, Portuguese (Brazil), Romanian, Russian, Slovak, Spanish, Swedish, Turkish, Ukrainian

Found a wrong translation? Please open an issue.

## Bugs and questions

Open an [issue](../../issues), write to [@tauro_sonrix](https://t.me/tauro_sonrix) on Telegram or send an email to tauro.sonrix@gmail.com. Never post your playlist link, because it contains your login details.

## Included software

[Python](https://www.python.org) 3.13 (PSF), [Qt / PySide6](https://www.qt.io) 6.8 (LGPLv3), [mpv](https://mpv.io) and python-mpv (GPLv2+ / LGPLv2.1+), [FFmpeg](https://ffmpeg.org) 9.0 "essentials" build by gyan.dev (GPLv3)

©tauro_sonrix

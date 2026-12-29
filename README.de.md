![IPTV-Player](images/banner.png)

[English](README.md) · **Deutsch** · [Русский](README.ru.md)

# IPTV-Player

Ein einfacher IPTV-Player für Windows. M3U-Link einfügen, Sender auswählen, ansehen und aufnehmen.

**[⬇ Installer herunterladen](../../releases/latest)** (Windows 10 ab Version 1809 und Windows 11, 64 Bit)

![Player mit Senderliste und laufenden Sendungen](images/player-de.png)

## Funktionen

- **Dein eigener Link:** M3U-Listen, direkte Streams und lokale M3U-Dateien
- **Aufnehmen:** ein Klick, Originalqualität, gespeichert als MKV, MP4 oder TS
- **Eine Verbindung:** Live-Bild und Aufnahme teilen sich eine Verbindung zum Anbieter
- **Planen und im Hintergrund aufnehmen:** einen Sender aufnehmen und einen anderen ansehen, wenn der Anbieter zwei Verbindungen erlaubt
- **Fernsehprogramm (EPG):** sehen, was jetzt und danach läuft, und Aufnahmen direkt daraus planen
- **Läuft gerade:** Sender nach laufenden Sendungen filtern oder nach einem Titel suchen
- **Große Listen:** Gruppen, Favoriten und schnelle Suche, getestet mit 20.000 Sendern
- **Verbindet sich selbst neu** und nimmt weiter auf, wenn der Stream abreißt
- **20 Sprachen**, wählbar bei der Installation

| Programm | Aufnahmen |
|---|---|
| ![Programm](images/guide-de.png) | ![Aufnahmen](images/recordings-de.png) |

## Installation

1. Lade `IPTV-Player-Setup.exe` unter [Releases](../../releases/latest) herunter.
2. Starte die Datei und wähle deine Sprache. Administratorrechte sind nicht nötig.
3. Füge oben deinen Link ein und klicke auf **Laden**.

Der Installer ist nicht signiert, deshalb kann Windows eine SmartScreen-Warnung zeigen. Fahre nur fort, wenn du die Datei von dieser Seite hast: **Weitere Informationen → Trotzdem ausführen**.

## Tasten

| Taste | Funktion |
|---|---|
| Leertaste | Pause / Weiter |
| F11 oder Doppelklick | Vollbild |
| Esc | Vollbild beenden |
| M | Ton aus |
| Strg+R | Aufnahme starten / beenden |

## Gut zu wissen

- **Es sind keine Sender enthalten.** Du brauchst einen eigenen Link. Nutze und nimm nur Streams auf, für die du die Erlaubnis hast.
- Das Fernsehprogramm erscheint nur, wenn dein Anbieter die Daten liefert. Unter **Meine Listen** kannst du auch einen eigenen XMLTV-Link eintragen.
- Für geplante Aufnahmen muss der PC an und das Programm geöffnet sein.
- Links und Einstellungen, auch Zugangsdaten, liegen unverschlüsselt in `%APPDATA%\IPTV-Player`. Gib diesen Ordner nicht weiter.
- Windows 7, 8 und 32-Bit-Windows werden nicht unterstützt.

## Fehler und Fragen

Erstelle ein [Issue](../../issues), schreib an [@tauro_sonrix](https://t.me/tauro_sonrix) auf Telegram oder per E-Mail an tauro.sonrix@gmail.com. Poste nie deinen Listen-Link, denn er enthält deine Zugangsdaten.

## Enthaltene Software

[Python](https://www.python.org) 3.13 (PSF), [Qt / PySide6](https://www.qt.io) 6.8 (LGPLv3), [mpv](https://mpv.io) und python-mpv (GPLv2+ / LGPLv2.1+), [FFmpeg](https://ffmpeg.org) 9.0 „essentials“ von gyan.dev (GPLv3)

©tauro_sonrix

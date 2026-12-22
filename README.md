# SCM Macro

Watches your screen for the timing bar and left-clicks as the black line reaches the red slit. It can also play a combo on the target in front of you: one is included, and you can record your own.

## Install

1. Download `SCM-Macro-Setup-1.2.0.exe` from [Releases](https://github.com/longerhumid/scm-macro/releases).
2. Run it. It installs for you only and needs no administrator rights. The app is not signed, so Windows SmartScreen will probably warn you. You can compare the file's SHA-256 with the one on the release page.
3. Open **SCM Macro** from the Start menu and follow the short setup.

Windows 10 or 11, 64-bit. Tested only on one Windows 11 computer.

## The panel

![The control panel](docs/panel.png)

- **Keys:** change every key. Mouse side buttons work too.
- **Combo:** pick one of your saved combos, or record a new one.
- **Settings:** beep volume, on-screen messages, always on top, animations.
- A small version of the panel, for when you have one screen.

## Keys

These are the keys it starts with.

| Key | What it does |
|---|---|
| F1 / F2 | Arm / disarm |
| F3 | Close |
| Z | Play the combo, or stop it |
| F4 | Start or stop recording your own combo |
| F8 | Beep on or off |
| PgUp / PgDn | Click earlier / later |

The included combo uses the keys 1, 2, 4, Space and left click. It fits only if your abilities are on the same keys and your camera turns about as far. Otherwise, record your own.

## How well it works

| Screen | Version | Hit |
|---|---|---|
| 2560 x 1440 | 1.0.1 | 34 of 39 bars |
| 1920 x 1080, 60 fps | 1.0.0 | 44 of 46 bars |

That is one session each, on one computer. Bars clicked by hand are not counted. Newer versions click the same way as 1.0.1. Other screen sizes, HDR, colour filters and Windows scaling above 100% are not tested in the game.

Settings, logs and combos stay on your own computer, in `%LOCALAPPDATA%\SCM Macro`. Nothing is sent anywhere: the macro has no internet functions.

## License

Copyright (c) 2026 longerhumid. All rights reserved. You may download and use the app for yourself. You may not copy, change, sell or share it, or publish it anywhere else. See [LICENSE.txt](LICENSE.txt).

The parts made by others (such as Python, NumPy and Qt) keep their own licenses. Those are in the `licenses` folder of the installed app.

SCM Macro is not made, approved or supported by Roblox.

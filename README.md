# SCM Macro

Watches your screen for the timing bar and left-clicks as the black line reaches the red slit. It can keep your camera locked on a target, and play a combo on it: one is included, and you can record your own.

## Install

1. Download `SCM-Macro-Setup-1.3.0.exe` from [Releases](https://github.com/longerhumid/scm-macro/releases).
2. Run it. It installs for you only and needs no administrator rights. The app is not signed, so Windows SmartScreen will probably warn you. You can compare the file's SHA-256 with the one on the release page.
3. Open **SCM Macro** from the Start menu and follow the short setup.

If you have an older version, close it and install this one over it. Your settings, keys and combos stay.

Windows 10 or 11, 64-bit. Tested only on one Windows 11 computer.

## New in 1.3.0

- **Better timing.** The macro now measures the bar on its own, apart from everything around it. It follows the line at every speed the game uses, and other red things near the bar don't fool it.
- **Target lock that stays on.** The camera stays on your target during the whole combo, also after a hit that carries you past it, and when your hand moves the mouse.
- **A key to lock on yourself.** Point at someone and press X. Press X again to let go.
- **Anyone can be a target.** The lock looks for the shape of a Roblox character. It doesn't matter what they wear or what their name says, and signs don't fool it.
- **Combos fit your mouse.** The camera turns as far as it should at your own mouse sensitivity.

## The panel

![The control panel](docs/panel.png)

- **Keys:** change every key. Mouse side buttons work too.
- **Combo:** pick one of your saved combos, or record a new one. The target lock is here too.
- **Settings:** beep volume, on-screen messages, always on top, animations.
- A small version of the panel, for when you have one screen.

## Keys

These are the keys it starts with.

| Key | What it does |
|---|---|
| F1 / F2 | Arm / disarm |
| Z | Play the combo, or stop it |
| X | Lock the camera onto the one at your mouse, or let go |
| F4 | Start or stop recording your own combo |
| F8 | Beep on or off |
| PgUp / PgDn | Click earlier / later |
| F3 | Close |

With Shift Lock on, the mouse is always in the middle. X then takes whoever is nearest to the middle of the screen. As long as the lock has its target, your mouse doesn't turn the camera sideways: press X again to look around freely.

While you type in the chat, letters like X and Z do nothing here, as long as you open the chat with the `/` key.

The included combo uses the keys 1, 2, 4, Space and left click, so it fits only if your abilities are on the same keys. Turn Shift Lock on, stand a few steps in front of the target and press Z.

## How well it works

| Screen | Version | Hit |
|---|---|---|
| 2560 x 1440, about 140 fps | test versions of 1.3.0 | 503 of 507 bars |
| 1920 x 1080, 75 Hz | the last test versions and 1.3.0 | 123 of 125 bars |

Two nights of practice on one computer, against practice targets that stand still. Of the "7:3" bars, 298 of 300 were hit. Two of the bars at 1920 x 1080 were stopped by the game because the target hit back. In the last 54 combos of the first night the target stayed stunned from the first hit to the last 53 times. In all 40 combos of the second night it stayed stunned to the end, or until it was defeated. Bars that move faster than the game makes them now were only tested in a simulated game.

It can still miss, most often when the game runs at 30 frames per second or stutters. Other players as targets, other screen sizes, HDR, colour filters and Windows scaling above 100% are not tested in the game.

Settings, logs and combos stay on your own computer, in `%LOCALAPPDATA%\SCM Macro`. Nothing is sent anywhere: the macro has no internet functions. It reads one thing from Roblox's settings file, your mouse sensitivity, and never changes that file.

## License

Copyright (c) 2026 longerhumid. All rights reserved. You may download and use the app for yourself. You may not copy, change, sell or share it, or publish it anywhere else. See [LICENSE.txt](LICENSE.txt).

The parts made by others (such as Python, NumPy and Qt) keep their own licenses. Those are in the `licenses` folder of the installed app.

SCM Macro is not made, approved or supported by Roblox.

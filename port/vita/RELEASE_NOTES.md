A native PS Vita port of *Super Mario 64 DS*, built from the community [decompilation](https://github.com/tangosdev/sm64ds-decomp). It has been played from start to the ending with 80 stars.

**You need your own European ROM (ASMP).** This release has no game data.

## Install

1. The console needs `ur0:data/libshacccg.suprx`. If you do not have it, get it with [ShaRKBR33D](https://github.com/Rinnegatamante/ShaRKBR33D).
2. Copy your ROM to `ux0:data/sm64ds/sm64ds.nds`.
3. Install `sm64ds-vita-v0.5.0.vpk` with VitaShell and start it.

Coming from v0.4.0: install it over the old one. Your save and settings are kept; make a new save state, because states belong to the version that saved them. To get the new defaults, delete `ux0:data/sm64ds/settings.txt`.

## What's new

- **Auto-change screens** (on by default): the touch screen is the large one in the title, the main menu, the file select and the minigames, and the top screen is in the adventure.
- The defaults are now Widescreen 16:9 at the screen's own resolution.
- The settings most players never need are in ADVANCED SETTINGS.
- The log is `ux0:data/sm64ds/sm64ds.log` (it was `gate11.log`), and `results.txt` is no longer written.

## Buttons

| | |
| --- | --- |
| Settings | D-pad Right + Square |
| Cheats | D-pad Left + Circle |
| Save a state | D-pad Up + R |
| Load it | D-pad Down + L |

## Known limits

- Not every star and minigame has been played.
- Minigames with many objects on both screens can drop to 20-30 fps, and some show stripes for a moment while they open.
- No VS mode, wireless play or microphone.

The rest is in the [README](https://github.com/JackRuss9/sm64ds-vita#readme). If something goes wrong, turn on **Debug log** (Settings > Advanced settings), do it again, and open an [issue](https://github.com/JackRuss9/sm64ds-vita/issues) with `sm64ds.log`.

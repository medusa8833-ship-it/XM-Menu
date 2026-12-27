# XM-Menu

A mod menu for the unofficial GTA VI PC builds, for **offline single player only**. One installer finds the launchers on your PC and sets the menu up in each of them. One script keeps it up to date.

## What's inside

- **Player:** god mode options, noclip, abilities and speed settings
- **Wardrobe:** a character editor for Jason and Lucia, saved outfits, body and face sliders
- **Weapons:** loadouts, custom builds, rapid fire, and dual wield with both arms aiming and both guns reloading
- **Vehicles:** spawner, special and tuned versions, digital speedometer
- **World:** time, weather, traffic, crowds and police
- **Homes and garages:** buy, edit and store your cars
- **Dances:** an emote wheel with 128 dances
- **Camera:** free camera, field of view and scene tools
- **Interface:** mouse or keyboard control, colour themes, and a key of your choice for almost any feature
- **Languages:** a new install starts in English; switch to Turkish or one of nine other languages in the menu's settings. An update keeps the language you use

## Supported launchers

| Launcher | Menu key |
| --- | --- |
| LarpMoreBetter (LMB) | F4 |
| VODKA and VODKA Continued | F4 |
| Coroq | F4 |
| Darner | F6 |

Made for game build 1.0.2.1 on Windows 10 or 11.

## Install

1. Open [Releases](../../releases) and download `XM-Menu-<version>.rar` from the newest release that has it.
2. Extract the whole archive to a folder. Don't run it from inside the archive.
3. Close the game and every launcher.
4. Run `INSTALL.bat`. It lists the launchers it found.
5. Press Enter to install to all of them, or type a number to pick one.

**Coroq needs one more step:** open the game's page, go to the **Mods** tab and turn on **ViceHook**.

If a launcher isn't found, start it once, close it and try again. You can also drag the launcher's folder onto `INSTALL.bat`.

## Update

1. Close the game and every launcher.
2. Run `UPDATE.bat` in the folder you extracted.

It checks this repository for the newest release, downloads only the parts that changed, verifies them and updates every launcher that is behind. Your settings, outfits and homes are kept.

No GitHub account or sign-in is needed.

**If `UPDATE.bat` asks you to sign in,** your folder has the older updater. Download `XM-Menu-Updater.zip` from the newest release that has it, extract it into your `XM-Menu-Setup` folder, replace the files and run `UPDATE.bat` again.

## Use

1. Start the game in story mode and press the menu key.
2. Move with the mouse, or with the arrow keys and Enter.
3. Change the menu key, language and theme in the menu's settings.

## Uninstall

Run `UNINSTALL.bat` and choose a launcher.

## Release files

| File | What it is |
| --- | --- |
| `XM-Menu-<version>.rar` | Full package for a first install |
| `XM-Menu-Updater.zip` | Replaces an older updater that asks for a sign-in |
| `temel.zip` | The menu and installer, used by the updater |
| `danslar.zip` | The dances, used by the updater |
| `surum.json` | Version details, used by the updater |

## Troubleshooting

- **The menu doesn't open:** check the menu key for your launcher. On Coroq, check that ViceHook is on.
- **The installer says something is open:** close the game and the launcher, then run it again.
- **Something else is wrong:** look at `ViceHook.log` in the launcher's `mods` folder. It starts fresh each time the game starts.

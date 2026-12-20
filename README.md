# RADIANT Launcher

An all-in-one launcher for **MX Simulator** on Windows. It puts everything around the game in one place: offline races, servers, installing and creating mods, upcoming races to sign up for, your screenshots and setups, and how much you've played. You can drive all of it with a controller.

It never touches the game while it runs. It only starts MX Simulator and copies or removes files, and it asks before it changes anything.

**Questions, bug reports or ideas?** Join the [Discord](https://discord.gg/KMqctt4fcR).

![RADIANT Launcher home screen](images/home.png)

## Download

**Latest version: v1.0.1**: [download RadiantLauncher-v1.0.1.exe](https://github.com/radiantdecalsmx/Radiant-Launcher/releases/download/v1.0.1/RadiantLauncher-v1.0.1.exe) (45.5 MB)

All versions are on the [Releases page](https://github.com/radiantdecalsmx/Radiant-Launcher/releases).

### Requirements
- Windows 10 or 11 (64-bit)
- MX Simulator installed

That's it: the launcher is one file with everything it needs inside, so there's nothing else to install.

### Install
1. Download the exe above.
2. Put it wherever you like (for example on your desktop or in `Documents`) and run it.
3. On first start, it finds your game folders. If it can't, set them under **Settings**.

**Updates:** when it starts, RADIANT Launcher checks this page for a newer version and asks if you want it. **Update now** downloads it from here, checks it against GitHub's checksum and restarts; you can also choose **Later** or **Skip this version**, or turn the check off in Settings. To update by hand, download the new exe and use it in place of the old one. Your settings, play time, banner image and installed-mods list are kept in `%LOCALAPPDATA%\MxsHub`, so they carry over.

**Game snapshots:** when you press PLAY, RADIANT Launcher checks whether jlv has posted a newer MX Simulator snapshot on the forum and asks before doing anything. **Update and play** downloads it from mxsimulator.com, checks it, keeps your old `mx.exe` as `mx-<old version>.exe.old` and puts the new one in place. You can also play without updating, skip that snapshot, or turn the check off in Settings.

**Check your download:** the SHA-256 of `RadiantLauncher-v1.0.1.exe` is `336add85643541dafc6a43075a423fb04fbb9bef859864754ceebaa34d6b5022`.

## Screenshots

| Play | Mods |
|---|---|
| ![Play tab: set up an offline race](images/play.png) | ![Mods tab: your installed mods](images/mods.png) |
| **Servers** | **Race** |
| ![Servers tab: every public server](images/servers.png) | ![Race tab: upcoming races to sign up for](images/race.png) |

## What it does

| Page | What you can do |
|---|---|
| **Home** | PLAY button (with **Change image** to put your own picture on the banner), play time (total, last 7 days, sessions, last played), recently installed mods, the busiest servers, and a Quick Join bar on every page. Pressing PLAY offers new game snapshots from jlv. |
| **Play** | Set up an offline race: track (any installed track or `.saf`), bike (all 80 in the game), laps, minutes, demo recording, and robots (how many, Novice / Amateur / Expert, and their bikes). The game opens with it set up, and you press Start. |
| **Mods** | Drag and drop `.zip`, `.rar`, `.7z`, `.saf` or folders to install them, with a preview first. See and delete installed mods, enable or disable them, browse the MXS forum's Tracks and Models & Skins boards and install with one click, and make your own mods with **Create New Mod**. |
| **Race** | Upcoming MX Simulator races from RaceMeUp, RaceFactoryGaming and MXS Lobby, with details and a **Sign up** button that opens the race's page. |
| **Servers** | The public server list with live rider counts where servers report them, search, favourites, ping and Join. Before joining, it checks you have the server's track and offers to get it. |
| **Screenshots** | All your screenshots in a grid, a full-size viewer with arrows, keys or D-pad, and Show in Explorer. |
| **Setups** | Every bike setup with all its settings. **Load into game** uses a setup's suspension, gearing, brakes, assists and steering while keeping your name, number, bike and graphics; restart the race to use it. Drag setups in to add them, or delete them (to the Recycle Bin). |
| **Settings** | Game and personal folders, featured servers, the mod index and approved-graphics list, live server data, update checks, and Reduce motion. |

### Create New Mod
Make bikes, gear, helmets, wheels or a full team pack from your own JMs and PNGs:
- Each file gets the game's own name. Skins are named `<prefix>-<jm name>-<skin name>.png`, and the spec and normal maps `<prefix>-<jm name>_spec.png` / `_norm.png`. The prefix is the stock bike (for example `250sxfv2016`), `wheels`, `rider_body` or `rider_head`.
- Put one bike skin on several stock bikes at once.
- Export as a folder or a ready-to-share `.saf`, with optional built-in scramming (no mxscram.exe needed).
- Your original files are never changed. Only copies go into the new mod.

### Controller
Use the whole launcher with a controller (DualSense, Xbox and others): D-pad or stick to move, **A** select, **B** back, **LB / RB** switch page, **Start** for the menu. The controller only moves around the launcher while its window is active, and never sends anything to the game.

## Safe by design
- **Never sends input to the game**: no keystrokes, mouse or window messages.
- **Never loads, runs or injects a DLL.** Mods are only copied in or removed, and every installed file is recorded with a checksum so removing a mod is clean.
- **Never reads your registration key** (`regkey`).
- The game's `config` is only changed by the Play tab: only the race lines, only while the game is closed, and after a backup (in `%LOCALAPPDATA%\MxsHub\config-backups`).
- Deletes go to the **Recycle Bin**.
- **No accounts and no telemetry.** It only contacts the public server list, the MXS forum, the race sites, a live-server source if you set one, mxsimulator.com for game snapshots, and GitHub to check for a newer RADIANT Launcher (it always asks before updating, and both checks can be turned off in Settings).

## Good to know
- **Play time** is counted while RADIANT Launcher is open. It counts the whole session even if you open the launcher after the game.
- Many official, league and private tracks aren't posted on the forum. For those, the missing-track download hands you the link so you can download the track yourself.
- For servers that don't report live data, the server list shows each server's **last race**, so the track may have changed since.
- **Windows SmartScreen** may warn the first time you run it, because the app isn't code-signed. Choose **More info → Run anyway** if you downloaded it from this page.

## Troubleshooting
- **"Set the game folder in Settings"**: open **Settings** and point *Install folder* at the folder with `mx.exe`, and *Personal folder* at `%LOCALAPPDATA%\MX Simulator`.
- **The Play tab won't start a race**: close MX Simulator first. The game saves its own settings when it closes, which would undo the race you set up.
- **A mod didn't install**: the install preview says why. If you're unsure what type a mod is, the launcher asks instead of guessing.
- **Still stuck?** Ask on the [Discord](https://discord.gg/KMqctt4fcR).

## Version history
- **[v1.0.1](https://github.com/radiantdecalsmx/Radiant-Launcher/releases/tag/v1.0.1)** (20 Dec 2026): One-file exe, game snapshot updates on PLAY, launcher update checks, built-in scramming, Load into game for setups, and your own Home banner image.
- **[v1.0.0](https://github.com/radiantdecalsmx/Radiant-Launcher/releases/tag/v1.0.0)** (19 Dec 2026): First release: Home, Play, Mods (with Create New Mod), Race, Servers, Screenshots, Setups, controller support and play time.

## Credits
- Sidebar and mod type icons from [Font Awesome Free](https://fontawesome.com) (CC BY 4.0), and the [Inter](https://rsms.me/inter/) font (SIL OFL 1.1).
- Built with Avalonia UI, SharpCompress and Silk.NET.
- MX Simulator is not part of RADIANT Launcher. You need your own copy of the game.

<div align="center">

<img src="images/icon.png" width="144" height="144" alt="The HC3 icon">

# HC3

**A custom media player for Windows, styled like a car head unit and built around your music.**

*HC3 by Hell0W*

HC3 stands for **Hell0W's Codec 3**.

### [Download HC3.exe](https://github.com/Hell0W-Creations/HC3/releases/latest/download/HC3.exe)

Windows 10 and 11 · 64-bit · Nothing to install

[Features](#features) · [Download](#download) · [Getting started](#getting-started) · [Plugins](#plugins) · [Requirements](#requirements) · [Privacy](#privacy) · [Legal](#legal)

</div>

---

> [!IMPORTANT]
> **HC3 is a personal project, shared with friends.** It's **not code-signed**, so Windows may warn you before it opens. Only run a copy you downloaded from this page, and use it at your own risk. See [Before you run it](#before-you-run-it).

> [!WARNING]
> **Photosensitivity warning.** HC3 has flashing lights, strobe and lightning effects, and visuals that pulse with the music. They may trigger seizures in people with photosensitive epilepsy, even people who have never had one. Read the full warning in the [Terms of Service](TERMS-OF-SERVICE.md#photosensitivity-and-seizure-warning) before you use HC3.

## About

HC3 is a music and video player with a look of its own: a glowing head-unit display, crystal-clear glass panels, and live backgrounds that move with whatever is playing. Bring in your collection, build a queue, and let the room light up.

It's one program, `HC3.exe`. There's no installer to run, no account to make and no ads.

## Features

### Your library
- **Every song on one card.** The MP3 and MP4 copies of a song share a card, with cover art, quality and format badges.
- **Instant search** across songs, artists, albums and genres.
- **Smart lists:** Today, Yesterday, This Week, Last Week, This Month, This Year, Most Played, Least Played and Favourites. Play counts are kept for you.
- **Sort, filter and size** the grid however you like, with hover cards that show everything about a song.
- **Favourites, tags and artwork,** edited in place.

### Playlists
- **Your own lists** of songs from your library, with a name, a description and a cover (your own, or made from the top songs). Drag to reorder, shuffle, or send a whole list to Up next.

### The player
- **Up next:** drag to reorder, see each song's place in the queue, bring a song to the top with **Play next**, and clear the list in one click (with undo).
- **Shuffle, repeat one or all,** a smooth seek bar, and full-screen video for MP4s.
- **Share** a song as a file, or copy its link.
- **Controls everywhere:** volume knobs, media keys, shortcuts you can change to any key, taskbar buttons, and song notifications while HC3 is minimized.

### The head unit
- **A dashboard display** with eight styles: Hell0W's own signature style, chrome mirror, deep sea, spectrum, peak meters, oscilloscope, graphic EQ and mirror EQ.
- **Status lights and a live clock,** right on the unit.

### Visuals
- **Live backgrounds** drawn on your graphics card: *Smoked* (smoke and storm clouds over a dark wood, with branching lightning that strikes on every low beat), the *EQ Deck*, and *HC3 Rip*, a nebula black hole.
- **The Visualizer:** the background full screen, in three modes. **Span** makes all your monitors one picture, the same size on each, and a large bolt of lightning crosses from one to the next. You can line it up once so it runs straight across their frames. **Mirror** plays the same background on every monitor. **Single Screen** shows it on one. The others go to sleep, or, with **Put other screens to sleep** switched off, stay on so you can use them meanwhile.
- **Wet glass, your way:** every panel and menu is a pane of glass over the live background, and lights up when lightning does. Choose Crystal (clear), Blurred or Frosted in Settings › Visuals. Drops of water, large and small, bead up on the glass, join when they touch, and run down once they're heavy or your pointer comes near them, leaving a row of beads.
- **Reacts to sound,** from HC3's own player or from anything playing on your PC.

### Made to fit
- **Scaling per screen,** separate scaling for the head unit and for menus and pop-outs.
- **RGB lighting effects,** or turn every effect off for a calm, still look.
- **Ready when it opens:** your library, covers and every page load first. Start with Windows, and Start menu and taskbar shortcuts.

### For streamers *(optional)*
- **Song requests from chat,** vote-to-skip and moderator controls through the streaming tools you already use.
- **Browser-source overlays** that show what's playing.
- Off until you switch it on in **Settings › API & connections**.

## Download

1. Download [**`HC3.exe`**](https://github.com/Hell0W-Creations/HC3/releases/latest/download/HC3.exe). That's the whole program.
2. Put it wherever you like (for example a folder in *Documents*) and double-click it.

| File in a release | What it is | Do you need it? |
|---|---|---|
| `HC3.exe` | HC3 itself | **Yes** |
| Everything else | Belongs to HC3's updater | No |

### Updates

HC3 tells you when a new version is out, and you choose when to update.

## Getting started

1. **Open HC3.** The boot screen shows its version and the status of everything it needs, then the photosensitivity warning.
2. **Accept the Terms** the first time (and again whenever they change).
3. **Add your music:** bring songs in from your folders, drives and devices with **File Manager › Importer**, or drag files onto the window.
4. **Press play.** Open **Settings** (the gear on the head unit, or **Ctrl+,**) to choose your display, background, effects and scaling.

## Plugins

Plugins add features to HC3. They're made by other people: they aren't part of HC3, and each has its own terms.

1. Open **Settings › Plugins** and choose **Open Plugins folder**.
2. Put the plugin's `.dll` or `.zip` in that folder. Don't unpack it.
3. HC3 finds it by itself and asks: **Enable**, **Not now** or **Remove**. Nothing in a plugin runs before you choose **Enable**, and HC3 asks again if its files change.

You can switch a plugin off or remove it at any time in **Settings › Plugins**, without a restart.

> [!WARNING]
> **A plugin is a program.** Once you enable it, it can do anything you can do on your PC, and HC3 can't check what it does. Only enable plugins from people you trust.

**Want to make one?** In HC3, choose **Settings › Plugins › Create a plugin** for an example that builds as it is, and follow the [**plugin guide**](PLUGINS.md): setting up, every option, a complete example, packaging, testing and troubleshooting.

## Requirements

| | |
|---|---|
| **System** | Windows 10 or Windows 11, 64-bit (x64) |
| **Runtime** | Nothing to install: everything HC3 needs is inside `HC3.exe` |
| **Graphics** | Any modern graphics card is recommended for the live backgrounds (without one, HC3 draws them on the processor) |
| **Disk** | About 200 MB for HC3, plus your music |
| **Internet** | Optional. Used for updates and anything online you choose to play |

## Before you run it

- **It isn't signed.** HC3 doesn't have a code-signing certificate, so Windows SmartScreen may say *"Windows protected your PC."* If you trust where you got it, choose **More info › Run anyway**.
- **Only download it from this page,** [github.com/Hell0W-Creations/HC3](https://github.com/Hell0W-Creations/HC3). A copy from anywhere else could have been changed.
- **It's made for friends.** It's shared as is, with no support, warranty or promises. See the [Terms of Service](TERMS-OF-SERVICE.md).
- **It's for a computer, not a car.** HC3 only looks like a head unit. Never watch or use it while driving.
- **You're responsible for what you do with it.** Everyone who downloads or uses HC3 does so by their own choice, at their own risk, and is solely responsible for their own actions and what comes of them. To the maximum extent the law allows, the creator isn't liable for any of it. The full wording is in sections [21](TERMS-OF-SERVICE.md#21-your-sole-responsibility-for-how-you-use-hc3) to [26](TERMS-OF-SERVICE.md#26-indemnification) of the Terms.

## Privacy

- **No accounts, no analytics, no ads, no tracking.** Nothing about you or your music is sent to the creator.
- **Everything stays on your PC:** your library, settings, favourites and play counts.
- **HC3 only goes online for you:** to check for updates, and to reach the services you choose to use.
- **Removing it is clean:** **Settings › About & legal › Uninstall HC3** removes HC3, its settings, and any plugins you added. Your music stays unless you choose otherwise.

Full details are in [section 20 of the Terms](TERMS-OF-SERVICE.md#20-privacy-data-retention-and-deletion).

## Legal

| Document | What it covers |
|---|---|
| [TERMS-OF-SERVICE.md](TERMS-OF-SERVICE.md) | The Terms of Service and End User License Agreement you accept in HC3 |
| [LICENSE.txt](LICENSE.txt) | HC3's license: what you may and may not do with it, and the files on this page |
| [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) | The third-party components in HC3, and their licenses |

HC3 is **proprietary software**. It is **not open source**. This repository holds **only** HC3's published programs and these documents; no source code is published here. Copying, redistributing, reverse engineering, recreating or reusing any part of HC3 is not allowed (see [LICENSE.txt](LICENSE.txt)).

All product names, logos and brands mentioned by HC3 belong to their owners. HC3 isn't affiliated with, sponsored by or endorsed by any of them.

When you show HC3 in a stream, video or post, please credit it as **"HC3 by Hell0W"**.


---

<div align="center">

**HC3 by Hell0W**

Copyright © 2026 Hell0W. All rights reserved.

</div>

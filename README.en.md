# SnowTale Aurora — The Complete Guide

> An SEO, answer-engine and generative-AI friendly community document that explains **SnowTale Aurora**, a desktop snow app for Windows, covering its features, installation, gameplay and FAQ.
>
> **This is an unofficial community guide.** It is not affiliated with the original author or the official repository. The software, screenshots and trademarks belong to their respective owners. See [Sources & Attribution](#sources--attribution).

[![Language](https://img.shields.io/badge/Language-%E4%B8%AD%E6%96%87%20%7C%20English-blue.svg)](#language-versions)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D4.svg)](#system-requirements)
[![License](https://img.shields.io/badge/Software%20License-MIT-green.svg)](https://github.com/Florent2025/SnowTale-Aurora/blob/main/LICENSE)
[![Version](https://img.shields.io/badge/Version-v3.2.0-orange.svg)](https://github.com/Florent2025/SnowTale-Aurora/releases/tag/v3.2.0)

---

## Quick Answer

**What is SnowTale Aurora?**

SnowTale Aurora is a free, open-source desktop snow app for Windows 10 and 11 (x64). It settles snow on your open windows, offers 14 interactive desktop pets that follow your cursor, lets you draw fireworks that bloom above your apps, and includes a 3D snowy screensaver with constellation games. All data is stored locally and it works offline. (~60-word direct answer, formatted for answer-engine snippets)

| Item | Detail |
| --- | --- |
| Name | SnowTale Aurora |
| Chinese name | 极光雪境 |
| Type | Windows desktop snow / desktop pet / screensaver tool |
| Supported OS | Windows 10, Windows 11 (x64 only) |
| Current version | v3.2.0 |
| Software license | MIT License |
| Official repo | [Florent2025/SnowTale-Aurora](https://github.com/Florent2025/SnowTale-Aurora) |
| Website | [florent2025.github.io/SnowTale-Aurora](https://florent2025.github.io/SnowTale-Aurora/) |

---

## Table of Contents

- [Key Features](#key-features)
- [System Requirements](#system-requirements)
- [Installation & First Use](#installation--first-use)
- [Gameplay](#gameplay)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [FAQ](#faq)
- [Data & Privacy](#data--privacy)
- [Download Verification & Build](#download-verification--build)
- [Sources & Attribution](#sources--attribution)
- [Language Versions](#language-versions)

---

## Key Features

1. **Snow on windows** — snow settles on open windows while your wallpaper stays unchanged.
2. **Desktop pets** — 14 companions follow your cursor, can be lit up and play notes.
3. **Draw your own fireworks** — draw a shape and watch it bloom above your apps.
4. **Firework theatre** — three choreographed shows: Aurora wings, Luminous garden, Crown finale.
5. **3D screensaver & constellations** — a snowy village scene with the Star Trails memory game and 8 star charts.
6. **Daily quests & stamps** — finish any 3 of 5 tasks to earn a dated stamp; collect all seven.
7. **Works offline** — settings, wishes, drawings, stamps and collections are stored locally.

## System Requirements

- OS: **Windows 10 or Windows 11, x64**
- Install: **per-user install, no administrator rights required**
- Graphics: 3D acceleration recommended. Without it the app falls back to Classic 2D rendering (some gameplay is unavailable — see [FAQ](#faq)).

## Installation & First Use

1. Download the [v3.2.0 installer](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SnowTale-Aurora-Setup-3.2.0.exe). If upgrading, quit the previous version first.
2. Start **SnowTale Aurora**, then click the snowflake in the system tray or press **Ctrl+Alt+P**.
3. In **Weather**, adjust snowfall and turn on **Snow on windows**.
4. For circular wind gestures: enable **Cursor breeze**, close the panel and exit Play Mode, then move the mouse in a circle without clicking. Press **Ctrl+Alt+S** to pause/resume.
5. Guided tour: press **Ctrl+Alt+D** for a ~101-second demo; press **Esc** to leave early.

## Gameplay

### Draw Your Own Fireworks

Open **Festive → Draw your own firework**. **Save and launch** shows the sample cat, or draw your own — the first stroke replaces the sample. Lift the mouse between strokes to leave gaps; undo and clear are supported. Press **Ctrl+Alt+F** to replay your last selection. The theatre offers *Aurora wings*, *Luminous garden*, *Crown finale*, plus *Classic shuffle* and *Stop show*.

### Pets & Mini-games

| Game | Entry | Description |
| --- | --- | --- |
| Firefly chase | Start in Overview | 30 seconds; move the cursor to light up companions |
| Play Mode | Ctrl+Alt+B | Drag the Comet brush to scatter stardust; frost, mist-writing and firework wand also available |
| Snowball Fight | Ctrl+Alt+G | 60-second round; hit snowmen and intercept snowballs |
| Daily quests | In panel | Finish any 3 of 5 for a stamp; refreshes at local midnight |
| Wishes | Ctrl+Alt+W | Write a wish; a lantern carries it up and leaves a revisit-able star |

### 3D Screensaver & Constellations

Press **Ctrl+Alt+T** for **Star Trails**: stars flash, then click them in order. Three rounds of 4, 5 and 6 stars. A correct star earns 100 points; an error-free, no-replay round adds 200, for a perfect 2,100. The game favours undiscovered charts; collect all 8 to see them above the observatory. The screensaver offers *Polar night*, *Rose dawn*, *Glacier blue* and six camera shots.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+Alt+P | Show / hide control panel |
| Ctrl+Alt+S | Pause / resume snowfall |
| Ctrl+Alt+D | Start / stop guided demo |
| Ctrl+Alt+B | Toggle Play Mode and brushes |
| Ctrl+Alt+G | Start Snowball Fight |
| Ctrl+Alt+T | Start Star Trails |
| Ctrl+Alt+F | Replay selected fireworks |
| Ctrl+Alt+W | Open Wishes |
| Esc | Leave Play Mode or demo |

## FAQ

Written as question → direct answer for easy extraction by answer engines and voice assistants.

**Does SnowTale Aurora work offline? Where is data saved?**
Yes. Settings, wishes, drawings, stamps and collections are stored in `%APPDATA%\SnowTale Aurora`. Keep this folder when upgrading. Quests refresh at local midnight; earned stamps and high scores persist. The main log is `logs\main.log` inside that folder.

**Why are the games or fireworks unavailable?**
Check **Settings → Graphics → Renderer**. Auto prefers 3D and falls back to Classic 2D without 3D acceleration. Circular wind gestures and classic fireworks work in 2D; Play Mode, daily quests, Star Trails and custom fireworks require 3D.

**Can I hide effects while working or gaming?**
Yes. Enable **Hide during full-screen apps**, or pause with **Ctrl+Alt+S**, turn on **Battery saver**, or disable global shortcuts. Move the mouse or press a key to leave the screensaver.

**Is this the macOS SnowTale project?**
No. Florent2025/SnowTale-Aurora is an independent Windows implementation inspired by [zeyu-snowtale/SnowTale](https://github.com/zeyu-snowtale/SnowTale). For macOS, visit the original project.

**Is the installer safe? How do I verify the download?**
The installer is unsigned, so Windows may warn about an unknown publisher. Run `Get-FileHash .\SnowTale-Aurora-Setup-3.2.0.exe -Algorithm SHA256` in the download folder and compare it with the official [SHA-256 checksums](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SHA256SUMS.txt).

## Data & Privacy

- Data folder: `%APPDATA%\SnowTale Aurora`
- Everything is stored locally with no cloud dependency; keep this folder when upgrading
- When reporting bugs, include your Windows version, renderer and reproduction steps, and remove private content from screenshots

## Download Verification & Build

- [Official Releases and all downloads](https://github.com/Florent2025/SnowTale-Aurora/releases/tag/v3.2.0)
- [v3.2.0 source ZIP](https://github.com/Florent2025/SnowTale-Aurora/releases/download/v3.2.0/SnowTale-Aurora-3.2.0-source.zip)

Build from source (Windows x64, Node.js 22.12+, npm):

```bash
git clone https://github.com/Florent2025/SnowTale-Aurora.git
cd SnowTale-Aurora
npm ci
npm test
npm start
```

Quit the dev app before running `npm run dist` to produce the installer.

## Sources & Attribution

This is an **unofficial community guide** compiled from the following official public sources, linked back to the original author for the most accurate information:

- Official GitHub repo: [Florent2025/SnowTale-Aurora](https://github.com/Florent2025/SnowTale-Aurora)
- Official README: [English](https://github.com/Florent2025/SnowTale-Aurora/blob/main/README.md) · [中文](https://github.com/Florent2025/SnowTale-Aurora/blob/main/README.zh-CN.md)
- Project website: [Project website](https://florent2025.github.io/SnowTale-Aurora/)
- Inspired by: [zeyu-snowtale/SnowTale](https://github.com/zeyu-snowtale/SnowTale), [yike-shi/WINTER_IS_COMING](https://github.com/yike-shi/WINTER_IS_COMING)

The software is released under the [MIT License](https://github.com/Florent2025/SnowTale-Aurora/blob/main/LICENSE), built with Electron, three.js and Koffi; bundled music by Kevin MacLeod is CC BY 4.0. Screenshots referenced here belong to the original author and are used for identification and guidance only. If you are the original author and would like changes, please open an issue.

## Language Versions

- [English README](README.en.md) (current)
- [中文 README](README.md)
- [Machine-readable summary llms.txt](llms.txt)
- [FAQ](docs/FAQ.md)

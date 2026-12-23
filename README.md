# NDGFX Stable Tweaks

**The game launcher that tunes your game before you play.**
Install, update, tune, mod and play **LarpCity** and **VODKA** from one app, with a driver centre, live gaming news and a community page built in.

> Made by **NDGFX** · Free forever · Unofficial community tool · Not affiliated with LarpCity/larp, VODKA or the game's publisher
>
> **Latest: v3.6** 👂 Sound Sight: footsteps, gunfire and explosions as lights around your screen, for deaf and hard of hearing gamers (Creator and Pro)

[![Download](https://img.shields.io/github/v/release/NDGFX/NDGFX-larp-Stable-Tweaks?label=Download&color=FF4FA3)](../../releases/latest)
[![Discord](https://img.shields.io/badge/Discord-Join%20NDGFX-5865F2?logo=discord&logoColor=white)](https://discord.gg/MVJbwtEc9W)
[![Buy me a coffee](https://img.shields.io/badge/Support-Buy%20me%20a%20coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/ndgfx)

---

## Download

Get **`NDGFX-Stable-Tweaks.exe`** from **[Releases](../../releases/latest)** and double-click it. Only download it from this page.

- **New player:** the setup wizard installs it like any Windows program (default `C:\Program Files\NDGFX Stable Tweaks`), with desktop and Start menu shortcuts.
- **On v1.4.0:** open your tool and click **Check for updates**. It installs v1.5.0 for you.
- **"Windows protected your PC"?** Click **More info → Run anyway**. The tool is new and not signed with a paid certificate, so Windows doesn't know it yet. It isn't a virus warning.

## What it does

### 🚀 Launcher
- **Your game library:** every game on your PC, found automatically, with covers, details and its own colour theme. Choose List, Grid or Big covers, set your own cover, or add a game by hand.
- **PLAY:** start LarpCity or VODKA straight from the tool with your tuned settings. After **Apply**, a **PLAY NOW** card takes you right into the game.
- **Ports in one click:** install and update **LarpCity** (the right build for NVIDIA, AMD or Intel Arc) and **VODKA** (NVIDIA RTX) from their official GitHub pages. A green **Game update** box flashes when a new build is out.
- **Live gaming news** on Home, refreshed every 3 hours, readable inside the tool.

### 🎛️ Tuner
- **Auto-tuning:** reads your graphics card, video memory, processor, RAM and screen, then picks a profile from **Super Potato** to **Extreme**.
- **LarpCity and VODKA side by side**, each with its own resolution, frame cap, frame generation, upscaler, picture and controls settings.
- **Native ultrawide** on LarpCity v1.3.0+: 5120×1440, 3440×1440 and 3840×1200.
- **Smart frame cap**, **frame generation picker with A/B test**, **Smart Upscaler**, **Laptop Mode**, **shader warm-up**, **VRAM Guard** and a **session benchmark** you can share on Discord.
- **RIG SYNC**, **OVERDRIVE** (+10% NVIDIA power limit within your card's own maximum, fully reversible, no overclocking) and **Game Boost+**.
- **VODKA runtimes and controls:** each runtime checked by SHA-256, plus keyboard, mouse and DualSense settings (adaptive triggers, haptics, light bar).
- **Undo** puts every file back.

### 🧩 Mods
One-click mods for both ports: **NoTopGradient** by NDGFX, **OptiScaler + DLSS**, **ultrawide** (VI-Ultrawide by outcome), **NeuralScreen** and Nexus Mods trending. Every mod is downloaded from **its own author** when you ask for it. None are bundled.

### 🚗 Driver HQ
NVIDIA, AMD and Intel Arc tabs: your installed driver vs the newest one, with one-click download and install straight from the maker. Each download is checked for the maker's signature first.

### 🩺 Crash Doctor
Game crashed? Crash Doctor reads larp's own logs, explains what went wrong in plain words, and fixes what it can after one **Yes**. Your files are backed up first. NDGFX Play runs it by itself after a crash.

| Crash | What Crash Doctor does |
|---|---|
| "GPU device removed" (`0x887A0005`, exit `-2005270523`) | sets the NVIDIA shader heap (1024 MB on 8 GB cards, 2048 MB on bigger ones), turns on hardware-accelerated GPU scheduling, eases video memory |
| 30-second freeze (`+0x2215c35` / `+0x23cf683`) | eases video memory |
| White or missing graphics on an 8 GB NVIDIA card | shader heap to 1024 MB |
| "Texture memory full" | raises the texture budget by 1000 MB |
| Wrong LarpCity build for your card | one-click fix to the right build |
| OptiScaler installed | asks separately (default No); never deleted |

### 📸 Moments
Share your best screenshots with the community and like the best ones. Every picture is checked by NDGFX before anyone sees it. Report hides a picture for you right away.

### 🌍 12 languages
English, العربية, 简体中文, Español, हिन्दी, Português (Brasil), Русский, Français, Deutsch, 日本語, Türkçe and 한국어. The tool starts in your Windows language. Arabic shows right-to-left.

## Requirements

- Windows 10 or 11, and your game files.
- A ray-tracing graphics card: NVIDIA RTX 20 or newer, AMD Radeon RX 6000 or newer, Intel Arc, or AMD Radeon 680M / 780M / 890M. GTX, MX and Intel UHD / Iris Xe can't run larp.
- VODKA: NVIDIA RTX only.

## Verify your download

GitHub shows the **SHA-256** next to each file on the release page. Check yours in PowerShell:

```powershell
Get-FileHash .\NDGFX-Stable-Tweaks.exe -Algorithm SHA256
```

If it doesn't match, don't run it. Download it again from this page.

## Privacy

- **Usage count and "online now":** once a day, and every few minutes while it is open, the launcher tells our counter it is running, so everyone can see how many people are online. It sends a random number made on your PC, the tool version and your graphics brand (NVIDIA, AMD or Intel). It sends no name, email, files or game list. From v3.6 every launcher is counted: the old `no-count.txt` switch no longer turns it off.
- **Moments:** sent only when you click *Share a moment*: the picture you pick, your nickname and caption.
- **Nexus Mods:** only with your own key, and only when you click.

## About me

Hi, I'm **Nader**, also known as **NDGFX**. I make fixes, tweaks and guides for games and share them with the community. This tool started from tuning larp on my own PC, fixing its crashes and stutter one by one. It grew into a launcher that works on everyone's hardware.

Questions, feedback or bug reports: join the **[NDGFX Discord](https://discord.gg/MVJbwtEc9W)**. If you like the tool, you can **[buy me a coffee ☕](https://buymeacoffee.com/ndgfx)**. It's free and always will be.

## Credits

- **NDGFX**: the launcher, tuning, mods, testing.
- **larp / LarpCity**: [LarpCity](https://github.com/larpcity/larp) and the original CNF build, based on [VIctory](https://github.com/Marvisak/VIctory) by Marvisak.
- **VODKA**: by [skuza](https://github.com/skuza-oss/vodka).
- **Mods:** VI-Ultrawide and VI-DLL-Loader by outcome, OptiScaler by its team, NeuralScreen by perseval-BLR.

NDGFX Stable Tweaks contains no larp, VODKA or game files. Ports, mods and drivers are downloaded from their own authors when you ask for them.

## License

Copyright © 2026 NDGFX. All rights reserved. See [LICENSE](LICENSE).
You may download and use this tool on your own PC. Please share the link to this repository instead of re-uploading the files.
The source code is private.

# NDGFX Stable Tweaks for larp

**One-click auto-tuning for larp.** It reads your PC (graphics card, video memory, processor, RAM, screen), picks a profile that fits, and sets larp up for steady frames without the known crashes.

> Made by **NDGFX** · Unofficial community tool · Not affiliated with the LarpCity/larp developers or the game's publisher
>
> **Latest: v1.4.0**: Potato and Super Potato profiles for weak PCs, built-in updater, fix for white or missing graphics on 8 GB cards, tidy folder · made for LarpCity v1.3.0

[![Discord](https://img.shields.io/badge/Discord-Join%20NDGFX-5865F2?logo=discord&logoColor=white)](https://discord.gg/MVJbwtEc9W)

---

## Download

Get it from **[Releases](../../releases/latest)**. Each release has just two files: `NDGFX-Stable-Tweaks.exe` (the tool) and `NDGFX-Install-Guide.txt` (how to install it). Only download it from this page.

## How to use

1. Close the game.
2. Copy `NDGFX-Stable-Tweaks.exe` into your **Larp folder**, the one with `series-x.cmd` and the `bin` folder.
3. Double-click **`NDGFX-Stable-Tweaks.exe`**. A window opens:
   - It shows what it found on your PC, with the suggested profile already selected.
   - Leave the frame-rate cap on **Smart**: it picks 30 or 40 for your PC and screen. With frame generation you see double.
   - Leave **Windows boost** ticked, and tick closing programs or cleaning temp files if you want them.
   - Click **Apply**. The **العربية** button switches the window to Arabic.
4. From now on, start the game with the **NDGFX Play** shortcut, which the tool creates in the same folder (and on the desktop if you tick it).

Everything else the tool keeps is in one **`NDGFX`** folder inside the Larp folder (start script, backups, downloaded mods, and a `README.txt` explaining them).

**Updates:** click **Check for updates** in the window. It downloads the new version from this repository, checks its SHA-256 and installs it. The first start of a new version applies your last choices again with the new settings, so nothing old is left behind.

**Still not smooth?** Run it again and choose one profile lower.
**Undo:** click **Undo** in the window, or run `NDGFX-Stable-Tweaks.exe -Undo`, to put your previous files back.

## Ultrawide (21:9, 32:9)

The game itself only draws 16:9, so on an ultrawide screen larp stretches it. Click **Ultrawide** in the tool: it downloads **[VI-Ultrawide](https://github.com/outcome/VI-Ultrawide)** and **[VI-DLL-Loader](https://github.com/outcome/VI-DLL-Loader)** by **outcome** from the author's GitHub and sets them up, keeping OptiScaler. You get a real wide picture with the HUD in the right place. Tested by NDGFX on LarpCity v1.3.0 with an RTX 4090 at 5120x1440, with OptiScaler.

- larp's own resolution stays on default: the mod sets your screen's size (both at once crash the game).
- Click the button again, or **Undo**, to remove it.
- All credit for the ultrawide mod goes to outcome. NDGFX Stable Tweaks only downloads and installs it; the mod's files aren't part of this tool.

## Crash Doctor

Game crashed? Click **Crash Doctor**. It reads larp's own logs (`play.log` and `crashes.log`), tells you in plain words what went wrong, and after one **Yes** fixes everything it can. Your files are backed up first, so **Undo** works.

| Crash | What Crash Doctor does |
|---|---|
| "GPU device removed" (`0x887A0005`, exit `-2005270523`) | sets the NVIDIA shader heap with larp's own `nv-profile` command (1024 MB on 8 GB cards, 2048 MB on bigger ones) and turns on hardware-accelerated GPU scheduling (one admin prompt; restart after), eases video memory, swaps a 60 cap for the smart cap |
| 30-second freeze (`+0x2215c35` / `+0x23cf683`) | eases video memory (textures one level down, smaller texture budget) |
| `+0x247af2d` (custom resolution on older builds) | resolution back to default |
| White or missing graphics (white phone screen) on an 8 GB NVIDIA card: shader heap at 2048 MB | sets the shader heap to 1024 MB, larp's value for 8 GB cards (one admin prompt) |
| "Texture memory full" (`TileHeap` full, then `0x80000003`) | raises the texture budget by 1000 MB |
| OptiScaler installed | asks separately (default No); renamed to `dxgi.dll.off`, never deleted |
| Wrong LarpCity build, no ray tracing (exit 78), AMD driver crash, overclocking tool | explains what to do |

**NDGFX Play runs it by itself** when the game crashes, and stays silent after a normal exit.

## Smoothness

larp translates console code on your processor, so smoothness comes from steady frame times and giving the processor room, more than from graphics settings.

| Feature | What it does |
|---|---|
| Smart frame cap (default) | 30 for most PCs; 40 for High/Ultra on a 100 Hz+ screen (keep G-Sync/FreeSync on). A steady cap feels smoother than a jumping fps. |
| Core pinning (checkbox, test it) | keeps larp on the V-Cache cores of two-CCD Ryzen X3D chips, or the performance cores of Intel 12th gen+. Only offered on those processors. |
| Bigger NVIDIA shader cache (checkbox) | raises the driver's shader cache to 16 GB if it's smaller, so fewer shaders are rebuilt. May ask for admin; Undo restores it. |
| Memory speed check | tells you when your RAM runs at its basic speed, so you can turn on XMP/EXPO in BIOS |
| SSD check | warns when larp is on a hard drive (stutter when new areas stream in) |
| Overlay and browser warning | overlays, recorders and browsers with graphics acceleration running beside the game |
| Memory Integrity note | explains the small speed cost; the tool never turns this security feature off |
| Preload game files (checkbox, 64 GB+ RAM) | reads the game's biggest files into the Windows memory cache at the lowest priority, so new areas stream from memory; always leaves 16 GB free |
| Before-start check and heat watch | NDGFX Play warns about the above, about a new graphics driver (shader cache rebuilt) and about heat slow-downs in your last session |

## Windows boost (optional)

After the profile, the tool offers a Windows boost. Press Enter to apply it; Undo reverts all of it.

| What | Why |
|---|---|
| Game Mode on | Windows gives the game priority for processor and GPU time |
| High performance power plan | stops the processor and GPU from clocking down mid-game |
| Xbox Game Bar background recording off | it records constantly in the background and costs frames |
| `larp.exe` on the high-performance graphics card | fixes laptops running the game on built-in graphics |
| Game at above-normal priority | background programs give way to the game |
| Close memory-heavy programs (asks first) | browsers, Discord, Wallpaper Engine, OBS and more: frees real memory, closed normally |
| Delete old temp files (asks first) | frees disk space for larp's shader cache |

It also checks hardware-accelerated GPU scheduling, your pagefile and free disk space, and tells you if any need changing.

No admin rights needed. It doesn't use RAM "cleaners" or delete shader caches, because both cause *more* stutter.

**Realistic goal on low-end PCs:** a steady 30 fps with frame generation, which shows a smooth 60 on screen. larp translates console code on your processor, so a true 60 needs a strong CPU.

## How the profile is picked

| Your PC | Profile |
|---|---|
| 24 GB+ video memory, 16+ threads, 32 GB+ RAM (RTX 4090 / 5090, RX 7900 XTX) | **Extreme** |
| 15 GB+ video memory | **Ultra** |
| 12 GB | **High** |
| 8–10 GB | **Medium** |
| Under 8 GB | **Low** |
| Processor under 12 threads | at most Medium |
| Processor under 8 threads, or under 16 GB RAM | Low |
| Under ~5.5 GB video memory (4 GB cards, integrated graphics), or under 12 GB RAM | **Potato** |

## What each profile sets

| | Mode | Output size | Upscaler mode | Textures | Distance, trees, shadows |
|---|---|---|---|---|---|
| **Ultra** | Series X | your screen (1440p / 1080p), 4K screens keep 4K | quality | full | game's own |
| **High** | Series X | your screen (1440p / 1080p), 4K screens keep 4K | balanced | 1 level down | game's own |
| **Medium** | Series S | 1080p | quality | 1 level down | shorter distance, lower trees, shadows and fog |
| **Low** | Series S | 1080p | performance | 2 levels down | everything low (object distance 0.75) |
| **Extreme** | Series X | like Ultra | quality, even at 4K | full, sharper further out, ultra limits | ultra reflections, water and fog; distance and cars at console level |
| **Potato** | Series S | 720p | ultra performance | 2 levels down | shortest distance, and about 25 more settings at their lowest |
| **Super Potato** | Series S | 720p | ultra performance | blurriest larp allows | like Potato, plus more small objects hidden |

Every profile also gets:
- DLSS on NVIDIA, FSR on AMD and Intel
- Frame generation 2x (RTX 50: 3x/4x only if you tick it, with a 40 cap), and NVIDIA Reflex on NVIDIA cards (boost on Extreme)
- Ray-traced and soft shadows on low, which fixes blocky square shadows
- A borderless window and fewer shader-compile hitches (`LARP_PIPELINE_WAIT_MS=8`)
- A texture memory cap (`stream_budget`) from LarpCity's own VRAM table: High 3000, Medium 2500, Low 1500, Potato 2000, Super Potato 1500 MB

On older larp builds, the output size always stays at default, because custom sizes crashed them (`+0x247af2d`).

## What it changes

Before changing anything, it backs up your files into `NDGFX\backup\<date-time>\`, along with a `pc-report.txt` of what it detected.

| File | Change |
|---|---|
| `options.ini` | frame-rate cap and texture memory budget |
| `data\7952987A\settings.ini` | resolution, upscaler, frame generation, Reflex, textures, shadows, distances |
| `bin\launch.ps1` | borderless window, shader-hitch budget, core pinning if ticked |
| `NDGFX\NDGFX-Play.cmd` | new: runs the before-start check, then `series-x.cmd` or `series-s.cmd` for your profile |
| `NDGFX\NDGFX-state.ini` | new: your last Apply, so a new version can apply it again |
| `bin\NDGFX-prelaunch.ps1`, `bin\NDGFX-monitor.ps1` | new: the before-start check and the heat watch (`logs\NDGFX-session.txt`) |
| NVIDIA shader cache size | only if ticked; the old value is saved in the backup |

It never touches `larp.exe`, the game files or your saves.

## Requirements

- **LarpCity** v1.3.0 (v1.2.x and the older CNF build work too)
- A ray-tracing graphics card: NVIDIA RTX 20 or newer, AMD Radeon RX 6000 or newer, Intel Arc, or AMD Radeon 680M / 780M / 890M integrated graphics. GTX, MX and Intel UHD / Iris Xe can't run larp.
- AMD users: use the **AMD Radeon [Test]** build of larp.
- NVIDIA users: `logs\play.log` should say *"the shader heap setting is set"* (larp's `configure.cmd` sets it). On 8 GB cards it must be 1024 MB; Crash Doctor fixes it.

## Notes

- A larp update can replace `bin\launch.ps1`, so run the tool again after updating.
- The first launch after a driver or larp update shows "Compiling pipelines". Let it finish.
- The distance, tree and shadow options are from larp's **Untested** settings page. If one looks wrong, change it back in F10.

## Verify your download

On the release page, GitHub shows the **SHA-256** next to `NDGFX-Stable-Tweaks.exe`. Check yours in PowerShell:

```powershell
Get-FileHash .\NDGFX-Stable-Tweaks.exe -Algorithm SHA256
```

If the hash doesn't match, don't run the file. Download it again from this repository's Releases page.

## Update check

When the tool starts, it asks GitHub for this repository's newest release (4 seconds at most). If a newer version is out, the **Check for updates** button turns green: one click shows what's new, downloads the new exe from this repository's releases, checks it against the SHA-256 GitHub reports for it and installs it (the old exe is kept until the next start). With no internet, it just skips the check.

## Privacy

From v1.5.0, the tool counts itself once a day so NDGFX knows how many people use it. It sends a random number made on your PC, the tool version and your graphics brand (NVIDIA, AMD or Intel). Nothing else: no name, no email, no files, no game list. To turn it off, create an empty file `NDGFX\no-count.txt` in your Larp folder.

## About me

Hi, I'm **Nader**, also known as **NDGFX**. I make fixes, tweaks and guides for games and share them with the community. This tool started from tuning larp on my own PC, fixing its crashes and stutter one by one, and I turned it into something that works on everyone's hardware.

Questions, feedback or bug reports: join the **[NDGFX Discord](https://discord.gg/MVJbwtEc9W)**. When reporting a problem, include a screenshot of the window and the `pc-report.txt` from `NDGFX\backup`.

## Credits

- **NDGFX**: tweaks, auto-tuning, testing and this tool
- **larp / LarpCity**: [LarpCity](https://github.com/larpcity/larp) (formerly the gamingwithhomie/larp fork) and the original CNF build, based on [VIctory](https://github.com/Marvisak/VIctory) by Marvisak (GPL-3.0-or-later). The tool contains no larp code or game files; it only edits larp's settings files.

## License

Copyright © 2026 NDGFX. All rights reserved. See [LICENSE](LICENSE).
You may download and use this tool on your own PC. Please share the link to this repository instead of re-uploading the files.
The source code is private.

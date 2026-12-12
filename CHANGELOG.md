# Changelog

## v1.5.0: the big one — from tuner to launcher (2026-12-12)

NDGFX Stable Tweaks is now a game launcher: a new window with your game library, a real installer, LarpCity and VODKA install, update, tune and PLAY, Driver HQ, live news, Moments and 12 languages.

### ✨ A whole new look
- **New window, built from scratch.** Dark neon "Vice City" design, with a sidebar for Home, Tune, Mods, Moments, Crash Doctor and Driver HQ.
- **Your game library.** Every game on your PC is found automatically, with cover art, details and its own colour theme. Choose **List, Grid or Big covers**, or set **your own cover**.
- **Add any game by hand.** The **+** tile adds a game the scan missed.
- **Live gaming news on Home.** A slideshow of the latest stories from top gaming sites, with their pictures, refreshed every 3 hours. Click a story to read it inside the tool.
- **PLAY right from the tool.** After **Apply**, a "Tuned for your PC" card offers **PLAY NOW** for LarpCity or VODKA.
- **12 languages.** English, العربية, 简体中文, Español, हिन्दी, Português (Brasil), Русский, Français, Deutsch, 日本語, Türkçe and 한국어. The tool starts in your Windows language, the menu sits at the bottom of the sidebar, and Arabic shows right-to-left.

### 🖥️ A real installer
- **Proper setup wizard:** Welcome → License → Folders & Options → Install → Finish.
- **Installs into `C:\Program Files\NDGFX Stable Tweaks`** with desktop and Start menu shortcuts. Windows asks for permission once, and the tool itself always runs as you.
- **Pick your game folder and game exe** with the neon **Select** buttons.
- **Install LarpCity and/or VODKA for you** during setup, if you don't have them yet.
- **Uninstall like any program:** Windows Settings → Apps. It asks whether to put LarpCity's own settings back first.
- **"Run without installing"** is still there if you prefer the old way.

### 🍸 VODKA support (NVIDIA RTX)
- **Auto-detected**, with its own Tune page next to LarpCity and a port switch.
- **One-click install and update** from VODKA's official GitHub. The green **Game update** box flashes when a new VODKA is out, even if you updated VODKA from its own launcher.
- **PLAY VODKA from NDGFX**, no VODKA launcher needed.
- **Runtimes card:** Agility SDK, DLSS, Streamline, FSR, XeSS, SDL3 and MFG-Unlocker, each checked by SHA-256, with Install missing / Repair in one click.
- **Controls card:** keyboard and mouse bindings plus DualSense adaptive triggers, haptics and light bar.
- **Copy your story saves** between LarpCity and VODKA. Your saves are backed up first.
- **One-click VODKA mods:** ultrawide, no top gradient, upscaler runtimes, NeuralScreen and your own mod files.

### 🎮 LarpCity
- **Build manager:** every LarpCity release and pre-release, newest first, with Install / Update / Reinstall and **release notes for the build you pick**.
- **The right build for your card:** NVIDIA, AMD or the new **Intel Arc** build. A wrong build gets a warning and a one-click fix.
- **Native ultrawide (LarpCity v1.3.0+):** 5120×1440, 3440×1440 and 3840×1200 in Resolution. **Auto** picks your ultrawide screen. If you choose native ultrawide, the tool offers to remove VI-Ultrawide, because the two conflict.
- **PLAY button** on the Tune page.

### ⚡ Performance
- **RIG SYNC:** one click to sync your PC's settings with the game.
- **OVERDRIVE:** reads your PC, adds +10% NVIDIA power limit within your card's own maximum, and sets aggressive CPU boost. Fully reversible, with no overclocking. It stays off on laptops.
- **Game Boost+:** Ultimate Performance power plan, every core awake, high priority.
- **Frame generation picker** with an **A/B test**, **Smart Upscaler**, **Laptop Mode**, pipeline cache on your fastest drive, shader **warm-up**, **VRAM Guard** and a **session benchmark** you can copy to Discord.
- **Community best settings** per graphics card.

### 🧩 Mods
- **LarpCity and VODKA side by side**, all one-click.
- **NoTopGradient by NDGFX:** removes the dark top-of-screen gradient, with F11 to toggle in game.
- **OptiScaler + DLSS** for any game, **ultrawide**, **NeuralScreen** and Nexus Mods trending (with your own key).
- Every mod is downloaded from **its own author** when you ask for it. None are bundled.

### 🚗 Driver HQ
- **NVIDIA, AMD and Intel Arc tabs**, each in its brand colours.
- **Installed vs newest driver** at a glance, with **one-click download and install** straight from NVIDIA, AMD or Intel. Each download is checked for the maker's signature first.

### 📸 Moments
- **Share your best screenshots** with the community, like the best ones, and sort by **Newest** or **Most liked**.
- **Every picture is approved by NDGFX** before anyone sees it.
- **Report** hides a picture for you right away. After three reports it's hidden for everyone until NDGFX checks it.

### 🛠️ Fixes and under the hood
- Fixed: LarpCity v1.3.1's **Intel Arc** zip was taken as the NVIDIA build.
- Fixed: the **VODKA update** notice didn't show after VODKA updated itself.
- Fixed: VODKA **"Install missing"** runtimes stopped with exit code 1.
- Fixed: empty build lists on some PCs, and the release notes panel scrolls on its own.
- **Antivirus-friendlier:** no packed data, no logon tasks and no hidden admin windows. The tool runs as small, readable parts, and its helper scripts ship as plain files.
- The **3-step start check** on every launch also finds newly installed games.
- New **Support NDGFX ☕** button. The tool is free and always will be.

## v1.4.0: Potato profiles, built-in updater, white-screen fix, tidy folder (2026-12-09)

- **New: Potato profile** for 4 GB cards, integrated graphics and weak PCs: 720p (the game's smallest size) with DLSS/FSR ultra performance, textures 2 levels down, a 2000 MB texture budget, the shortest object and grass distance, no high-detail cars, and about 25 more quality settings (shadows, lighting, water, reflections, hair, decals, tessellation) at their lowest. Windows boost and closing heavy programs are always on with it.
- **New: Super Potato**: Potato plus the blurriest textures larp allows and more small objects hidden, for PCs that still struggle (1500 MB texture budget).
- **Smart profile picks Potato** for cards under about 5.5 GB or PCs under 12 GB RAM.
- **Cards that can't run larp are told up front:** Intel UHD / Iris Xe, NVIDIA MX / GT and older AMD integrated graphics have no ray tracing (exit 78), so not even Potato helps there. Intel Arc and AMD Radeon 680M / 780M / 890M can run it.
- **New: built-in updater.** A **Check for updates** button turns green when a new version is out, shows what's new, then downloads it from this repository's releases, checks it against `SHA256SUMS.txt`, installs it and restarts the tool. If anything fails, nothing is changed.
- **New: every new version cleans up after the old one.** The first time a new version starts, it applies your last choices again with its own settings (saved in `NDGFX\NDGFX-state.ini`), so no old settings stay behind. A backup is made first, so Undo works. It never runs while the game is open.
- **Tidy Larp folder:** everything the tool keeps is now in one `NDGFX` folder (the start script, your backups, downloaded mods, and a `README.txt` that explains them). The Larp folder only gets the tool and the **NDGFX Play** shortcut. Old `NDGFX-backup` and `NDGFX-mods` folders are moved in by themselves.
- **Fixed: white phone screen / white or missing graphics on 8 GB NVIDIA cards.** The NVIDIA shader heap at 2048 MB is too big for an 8 GB card, so the driver can't build some of the game's effects (the phone's background blur turns into white blocks). larp's own value for 8 GB cards is 1024 MB. The tool now warns when an 8 GB card has it at 2048, and **Crash Doctor** sets 1024 in one click. It also warns when the last session's log shows effects the driver couldn't build. Thanks to the player who tested this.
- **Crash Doctor: new crash it knows.** "Texture memory full" (the game's crash report says `TileHeap` full, then `0x80000003`): the texture budget is too small, and the fix raises it by 1000 MB. Its video-memory fix now never goes below 1500 MB.
- **Fixed: switching profiles left the old profile's settings behind.** After Potato or Extreme, another profile kept some of their settings, which made trees and textures flicker. Applying any profile now puts those settings back to the game's own values.
- **Fixed: duplicate settings lines.** LarpCity renamed some settings (for example `people_texture_limit`, `texture_distance_all`). The tool now writes the new names and removes the old duplicates. larp reads only the first line, so some of the tool's settings never took effect before.
- **Coming from v1.3.1:** download v1.4.0 from GitHub once. From then on, updates come through the button.

## v1.3.1: Ultrawide, resolution choice, frame generation fix (2026-12-09)

- **New: one-click ultrawide** (21:9, 32:9 and wider screens). The **Ultrawide** button downloads **VI-Ultrawide** and **VI-DLL-Loader** by **outcome** from the author's GitHub, checks they're genuine, and sets them up the way NDGFX tested on LarpCity v1.3.0 (RTX 4090, 5120x1440): OptiScaler stays `bin\dxgi.dll`, the loader is `bin\winmm.dll`, the mod `bin\DLL_Loader\dlls\VI-Ultrawide.dll`. larp's resolution goes to default, because a larp size plus the mod's size crash the game at once (`0x80000003`). A copy stays on your PC (`NDGFX-mods\`) for reinstalls without a download. If the download fails: Retry, or pick the files you already have. The same button removes it; Undo too. Console: `-Ultrawide install` / `-Ultrawide remove`. Credit: VI-Ultrawide and VI-DLL-Loader by outcome (github.com/outcome).
- **Fixed:** the tool and the Crash Doctor now read a `dxgi.dll`'s real name, so they never mistake VI-Ultrawide for OptiScaler, and never offer to turn off the wrong file.
- **Fixed:** with the ultrawide mod installed, Apply keeps larp's resolution on default, and the resolution box shows "Auto (ultrawide mod)".
- **Crash Doctor:** catches the ultrawide + larp-resolution crash (`0x80000003`) and fixes it, and asks (default No) before turning the ultrawide mod off after a crash.
- **Ultrawide screens without the mod** get a short note explaining the stretched 16:9 picture.
- **New: choose your resolution.** A box next to the frame-rate cap: **Auto** (the profile picks, like before) or one of the game's own sizes: 3840x2160 (4K), 2560x1440, 1920x1080, 1664x936, 1280x720. These five are all the game has: larp's own code shows any other size (8K included) leads to the `+0x247af2d` crash, so the tool doesn't offer them. Console: `-Resolution 2560x1440`.
- **Fixed:** on RTX 50 cards, v1.3.0 turned on 3x/4x frame generation by itself. With the smart 30 cap on a 120 Hz+ screen that meant **4x on top of 30 real fps**, which felt laggy. Frame generation is now **2x for everyone** again.
- **New checkbox (RTX 50 only, off by default):** "frame gen 3x/4x". It only works with a 40 cap and a 120 Hz+ screen, where 3x/4x still feels good.
- **If you had this problem:** open the tool and click **Apply** again (or set Frame generation to 2x in F10).

## v1.3.0: New window, Arabic, smoothness, Extreme profile, made for LarpCity v1.3.0 (2026-12-08)

The version number now matches LarpCity v1.3.0. There is no v1.2.0 release: everything planned for it is in here.


- **A real window:** the black console questions are replaced by a window. It shows your PC, a profile list (with the suggested one first), the frame-rate cap, checkboxes for the Windows boost, closing programs and cleaning temp files, **Apply** and **Undo** buttons, and a live log.
- **Arabic language (العربية):** one button switches the whole window to Arabic, right-to-left. The detailed log stays in English so support can read it.
- **Update check:** the tool asks GitHub for its newest release (4 seconds at most) and shows a link when there's a newer version. Nothing is sent except that request.
- **SHA-256 checksums:** every release now lists the checksums of the zip and the `.exe`, so you can check your download is the real one.
- **Picture extras** (checkboxes, work with any profile):
  - **Motion blur off** (ticked by default): a clearer picture.
  - **Ray tracing at minimum:** more fps. The game can't run with ray tracing fully off, so everything that uses it goes to its lowest: shadows of distant lights and moving objects off, ray-tracing structures and reflections low.
  - **Extra sharpening:** DLSS/FSR sharpening 0.3.
- **Real program:** `NDGFX-Stable-Tweaks.exe` with the neon NDGFX icon and version info (Properties → Details). The gear-icon `.bat` files are gone; Undo is a button in the window.
- **Shortcuts with the NDGFX icon:** "NDGFX Play" and "NDGFX Stable Tweaks" in the Larp folder, plus an optional "NDGFX Play" on the desktop.
- **Neon look:** an 80s Miami-night theme (pink, cyan and purple) with a neon edition of the NDGFX logo.
- **LarpCity v1.3.0:** the window says "made for LarpCity v1.3.0". The **Low** profile's object distance goes from 0.5 to 0.75, because LarpCity v1.3.0 makes that setting actually take effect (before, the game reset it).
- **Console mode** is still there: run `NDGFX-Stable-Tweaks.exe -Console`, or it opens by itself when the window can't.
- `pc-report.txt` now includes your larp version.
- **Smoothness** (larp is held back by the processor, so this is about steady frame times):
  - **Smart frame cap** (the new default): 30 for most PCs, 40 for High/Ultra on a 100 Hz+ screen, with a reminder to keep G-Sync/FreeSync on.
  - **Core pinning** (checkbox, off by default): keeps larp on the V-Cache cores of two-CCD Ryzen X3D chips or on the performance cores of Intel 12th gen and newer. The tool reads the core layout from Windows, and only offers it on those processors.
  - **Bigger NVIDIA shader cache** (checkbox): raises the driver's shader cache to 16 GB if it's smaller, never lower. May show the admin prompt. Undo restores it.
  - **New checks in the log:** memory running at its basic speed (XMP/EXPO off), larp on a hard drive, Memory Integrity (explained, never turned off), and overlays, recorders or browsers with graphics acceleration running beside the game.
  - **NDGFX Play checks before every start:** overlays and browsers, a new graphics driver (the shader cache is rebuilt, so expect a few stuttery sessions), and last session's heat.
  - **Extreme profile** for 24 GB+ cards (RTX 4090 / 5090, RX 7900 XTX) with 16+ threads and 32 GB+ RAM: DLSS/FSR quality even at 4K, sharper textures further out, ultra texture limits for people, cars and weapons, ultra reflections, water and fog, and Reflex boost. Object distance and car count stay at console level, because those load the processor, which sets larp's fps limit.
  - **Multi frame generation on RTX 50:** 3x or 4x, as many as the screen can show (40 cap × 4 = 160 on a 165 Hz screen). Other cards keep 2x.
  - **Preload game files** (checkbox, 64 GB+ RAM): NDGFX Play reads the game's biggest files into the Windows memory cache at the lowest priority, so new areas stream from memory. It always leaves 16 GB free.
  - No pagefile warning on PCs with 64 GB+ RAM.
  - **Crash Doctor:** one button reads larp's own logs (`play.log`, `crashes.log`), explains the crash in plain words, and fixes what it can after one Yes. It sets the NVIDIA shader heap (larp's own `nv-profile`, 1024 MB on 8 GB cards and 2048 MB on bigger ones; the cause of most "GPU device removed" `0x887A0005` crashes) and turns on hardware-accelerated GPU scheduling, with one admin prompt for both, eases video memory after a device-removed crash or the 30-second freeze, swaps a 60 cap for the smart cap, and resets the resolution after the `+0x247af2d` crash. OptiScaler is asked about separately and never turned off without a Yes. Files are backed up first, so Undo works. It also explains what it can't fix: a wrong LarpCity build, a card without ray tracing (exit 78), an AMD driver crash, or an overclocking tool.
  - **NDGFX Play runs the Crash Doctor by itself** when the game crashes, and warns before launch when the last start says the shader heap wasn't set. The window also checks the shader heap with larp itself when it opens and warns if it isn't set.
  - **Heat watch:** a small hidden script runs beside the game. It reads processor speed and NVIDIA temperature every 30 seconds, and the next start tells you if the PC slowed down from heat. Nothing is changed or sent.


## v1.1.0: Windows boost + LarpCity v1.2.5 compatibility (2026-12-07)

**New: Windows boost** (optional, on by default, everything undoable):
- Windows Game Mode on
- **High performance** power plan (laptops without it get told where to set Best performance)
- Xbox Game Bar background recording off. It records constantly and costs frames.
- `larp.exe` pinned to the **high-performance graphics card**, which fixes laptops running the game on built-in graphics
- The game runs at **above-normal priority**, so background programs give way to it
- **Free memory the honest way:** it lists programs using memory beside the game (browsers, Discord, Wallpaper Engine, OBS and more) and offers to close them normally. Nothing is force-killed.
- Optional cleanup of temporary files older than 2 days. This frees disk space for larp's shader cache.
- Checks you get told about: hardware-accelerated GPU scheduling, a pagefile that's too small, low free disk space

What it deliberately does **not** do: memory "cleaners" that force programs out of memory (they cause stutter) or deleting shader caches (they cause recompile stutter).

**LarpCity v1.2.5 compatibility:**
- **Renamed setting:** this larp release renamed the object distance setting (`lod_scale` → `object_detail_distance`). The tool now writes whichever name your build uses, so it keeps working on both old and new builds.
- **Texture memory caps now follow LarpCity's own VRAM table:** High 3000 MB (12 GB cards on Series X), Medium 2500 MB (8–10 GB), Low 1500 MB (6 GB).
- **Low profile** now uses DLSS/FSR **performance**, as LarpCity recommends for 6 GB cards.
- **Clearer GTX warning:** new builds stop with exit code 78 on cards without ray tracing.
- Credits and links updated for LarpCity (github.com/larpcity/larp).
- **Shows your larp version** at the top of the window (read from `BUILD.txt`), so support screenshots show which build you're on.

## v1.0.0: First release (2026-12-07)

The first public release of **NDGFX Stable Tweaks for larp**.

- **Auto-tuning:** it detects your graphics card, video memory, processor, RAM and screen, and suggests an Ultra, High, Medium or Low profile. You can accept it or pick another one.
- **Frame-rate cap:** choose 30, 40 or 60. Frame generation 2x shows double that.
- **Crash fixes:** a safe output resolution for your larp build (custom sizes crashed older builds at `+0x247af2d`), and texture memory limits so cards don't run out of video memory.
- **Stutter fixes:** textures lowered to fit video memory, an 8 ms shader-compile budget, and smoother frame pacing with a locked cap plus frame generation.
- **Visual fix:** blocky square shadows, using larp's own NVIDIA workaround of low ray-traced and soft shadows.
- **Borderless window**, so you don't need Alt+Enter.
- **`NDGFX-Play.cmd`:** starts the right console mode for your profile.
- **Safe:** it backs up every file before changing it, writes a `pc-report.txt`, and comes with a one-click undo.
- **Single file:** everything is inside `NDGFX-Stable-Tweaks.bat`, so there's nothing else to copy.

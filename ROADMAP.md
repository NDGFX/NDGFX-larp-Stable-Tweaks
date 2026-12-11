# NDGFX Stable Tweaks for larp: roadmap

Updated 2026-12-09. Done so far: v1.0.0 (auto-tuning), v1.1.0 (Windows boost, LarpCity v1.2.5),
v1.3.0 (window, Arabic, update check, SHA-256 checksums, neon theme and logo, LarpCity v1.3.0,
and the smoothness features below; numbered to match LarpCity, there is no v1.2.0), v1.3.1 (ultrawide,
resolution choice), v1.4.0 (Potato profiles, built-in updater, 8 GB white-graphics fix, tidy NDGFX folder).

## Next: v1.5.0 (in progress)
- A new modern window (WPF): game cover cards, smooth and lag-free (all scanning in the background).
- Game library: finds the games on the PC (Steam, Epic, GOG, Xbox app) and installs OptiScaler + NVIDIA DLSS
  into any of them in one click (downloaded from the official GitHub pages), with an exact Remove.
- larp: one-click setup and PLAY on the home page; Mods page with OptiScaler, Ultrawide and
  neural rendering (NeuralScreen by perseval-BLR, downloaded from the author's GitHub).

## Focus: stability and smoothness (graphics extras dropped)
Goal: prevent every known crash cause, catch the rest early, recover with one click,
and make the game feel smoother. larp is limited by CPU translation, so smoothness comes from
steady frame times and giving the CPU room, not from graphics settings.

## Done in v1.3.0: smoothness (added 2026-12-08)
Built into the tool; needs testing on real PCs (Nader).
- **Smart FPS cap** (default): larp's own frame_rate cap, picked from profile and screen: 40 for High/Ultra on a
  100 Hz+ screen (with a G-Sync/FreeSync reminder), else 30. Works on every card.
- **Core pinning** (checkbox, off by default): keeps larp on the V-Cache cores of two-CCD Ryzen X3D chips or the
  performance cores of Intel 12th gen+. Core layout read from Windows; only offered on those processors.
- **RAM speed check:** memory at its basic speed (or below its rated speed) -> turn on XMP/EXPO in BIOS. Skipped on laptops.
- **Bigger NVIDIA shader cache** (checkbox): raises the driver's shader cache to 16 GB through nvapi64.dll, only when
  it is smaller (the newest drivers already default to 16 GB). May ask for admin; Undo restores it.
  NDGFX Play warns after a driver update that the cache was rebuilt (first sessions stutter).
- **SSD check:** warning when larp is on a hard drive.
- **Overlay / browser warning:** in the log and before every NDGFX Play start: Game Bar recording, NVIDIA overlay,
  Discord, Overwolf, OBS, Medal, and browsers with graphics acceleration on. Warnings only.
- **Memory Integrity note:** explains the small speed cost; never turns it off.
- **Extreme profile** (24 GB+ cards, 16+ threads, 32 GB+ RAM): quality upscaling even at 4K, sharper/further textures,
  ultra texture limits, ultra reflections/water/fog, Reflex boost. Distance and cars stay at console level (CPU limit).
  Checked in larp's source: stream_budget can only go lower, and there is no DLAA mode.
- **Multi frame generation:** 2x for everyone; RTX 50 cards can tick 3x/4x (v1.3.1: opt-in, 40 cap only, as many as the screen allows).
- **Preload game files** (checkbox, 64 GB+ RAM): reads the game's biggest files into the Windows cache, keeps 16 GB free.
- **Heat watch:** hidden script beside the game (processor speed and NVIDIA temperature every 30 s); the next
  start says if the PC slowed down from heat.

## Done in v1.3.0: Crash Doctor (added 2026-12-08)
- **Crash Doctor button:** reads larp's `play.log` and `crashes.log` (in `%LOCALAPPDATA%\<build>\logs\`, e.g. CNF-Larp-Community,
  or `logs\`), explains the crash in plain words and fixes what it can after one Yes (backup first, Undo works):
  - NVIDIA shader heap not set -> larp's own `nv-profile --mb 1024/2048` (CNF: `nvprofile`), plus GPU scheduling on, one admin prompt
  - GPU device removed (0x887A0005) or the 30-second freeze watchdog (+0x2215c35 / +0x23cf683) -> textures one level down,
    smaller texture budget, and the smart cap instead of 60
  - +0x247af2d -> resolution back to default
  - OptiScaler -> asked separately, default No (renamed, never deleted)
  - explained only: wrong LarpCity build, exit 78 (no ray tracing), AMD driver crash (amdxc64), overclocking tools running
- **After a crash, automatically:** NDGFX Play runs the check when the game closes and offers the fixes (silent after a normal exit).
- **Before launch:** NDGFX Play warns when the last start says the shader heap setting was not set.

## Done in v1.3.1 (2026-12-09)
- One-click ultrawide: VI-Ultrawide + VI-DLL-Loader by outcome, downloaded from the author's GitHub (not shipped:
  no license file), OptiScaler kept, larp resolution default, local copy, Crash Doctor support.
- Resolution choice (the game's five sizes), frame generation 2x default (3x/4x opt-in), DLL identity check.
- Asked the author for permission to bundle the mods (pending).

## v1.4.0: the tool fixes it for you
1. **Crash Doctor, next steps:** add "you have mods on, try turning them off" once the Mods tab exists, and larp's `zip-logs` for Discord support.
2. **Health check:** a green/red checklist for the shader heap, game folder, larp version, GPU scheduling, pagefile, free disk space and driver age, with a Fix button where possible.
3. **Survives larp updates:** `NDGFX-Play.cmd` re-applies the tweaks before launch if an update wiped them.
4. **Smart launcher (NDGFX Play):**
   - runs the health check and re-applies the tweaks before every start
   - after a crash, runs the Crash Doctor and larp's `zip-logs` automatically
   - offers "Start in Safe Mode"
5. **Safe Mode:** one click to the most stable known setup:
   - Series S, textures 2 levels down, a low texture budget, ray tracing at minimum
   - frame generation off, mods and OptiScaler off
6. **VRAM guard:** reads `play.log` after each session; if graphics memory hit its limit, it lowers the texture budget for the next start.
7. **Known-bad setup blocker:**
   - warns before launch about the wrong larp build for the card, OptiScaler `dxgi.dll` present, a custom resolution on old builds, and the NVIDIA shader heap not set (fix via `larp.exe nv-profile`)
8. **Mods tab:**
   - shows the mods in larp's `mods\` folder (for example WorldSmith), each with an on/off switch (off moves the file to a disabled folder, nothing deleted)
   - "Install a mod" for a file the user downloaded themselves
   - a link to each mod's official page, plus a toggle for larp's built-in trainer (`LARP_TRAINER`)
   - no bundled third-party mods (authors' rights, malware risk, Take-Two's stance on mod menus)

## Later
9. **Session report:** fps, stutter spikes, VRAM and GPU load from `play.log`, shown as a graph after playing.
10. **Auto-tune from real play:** suggests going one profile up or down from that report, with one click to apply.
11. **larp updater:** check LarpCity releases, download, verify, install, keep cache and saves, re-apply the tweaks.
12. **Controller setup:** keyboard and mouse, Xbox or PlayStation (larp options and button prompts).
13. **Desktop "Play" shortcut** with the neon logo.
14. **Share codes:** export and import settings as a short code for Discord.
15. **Community presets:** tested settings per GPU kept in the repo; the tool offers the one matching the user's card.
16. **Help button:** one zip with logs, `pc-report.txt` and a screenshot for Discord support.
17. **Laptop-on-battery warning.**
18. **Optional Defender exclusion** for larp's shader cache (faster first launch).
19. **Code signing,** so antivirus stops flagging it.
20. **No tracking, said in the app:** the update check is the only time it goes online.

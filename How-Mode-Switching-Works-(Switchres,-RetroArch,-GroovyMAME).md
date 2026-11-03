# Switchres API Explained (GroovyMAME & RetroArch)

This page explains what people mean by **“Switchres API”**, how automatic resolution switching works in **GroovyMAME** and **RetroArch (CRTSwitchRes)**, and how this ties into the **Batocera CRT Script** workflow.

Useful links:
- [Switchres (What is it?)](https://github.com/antonioginer/switchres?tab=readme-ov-file#what-is-switchres)
- [RetroArch CRTSwitchRes guide](https://docs.libretro.com/guides/crtswitchres/)
- [Batocera CRT Script](https://github.com/ZFEbHVUE/Batocera-CRT-Script)
- [Recommended Emulator Settings (CRT Script Wiki)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings)


---

## What “Switchres” is (and what “Switchres API” means)

**Switchres** is a modeline/mode selection engine for CRT output.

Given:
- a game’s target output (width, height, refresh, rotation)
- your selected **monitor profile** (15 kHz TV, 25 kHz arcade, 31 kHz VGA CRT, etc.)

…it calculates the **best matching video mode** your display can safely handle, and switches the system to that mode.

When people say **“Switchres API”**, they usually mean:
- Switchres is being called **from inside** an emulator (library/API style), not just as an external tool.

In the Batocera CRT Script ecosystem, the most important “API users” are:
- **GroovyMAME (MAME standalone)**
- **RetroArch CRTSwitchRes (RetroArch + libretro cores in Batocera, for example SNES: SNES9x/bsnes, GBA: VBA-M/mGBA, C64: VICE x64, plus many others)**

---

## Big picture: Batocera UI vs. Game modes

A typical “best practice” setup looks like this:

- **EmulationStation (Batocera UI):**
  - 15 kHz CRT TV: run the UI at **480i**
  - 31 kHz VGA CRT: run the UI at **480p**
  - 320x240 boot/UI is not officially supported due to theme/UI limitations

- **Games (per-system/per-game):**
  - Let **Switchres API** (GroovyMAME / RetroArch) switch to the correct mode automatically
  - In Batocera settings, this means **[VideoMode = AUTO](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)**  for the systems using Switchres API
Why this matters:
- If you force a mode globally, you can cause unnecessary mode switching (ES switches, then the emulator switches again)
- AUTO keeps the workflow clean: menu uses a stable mode, games use accurate per-title modes

---

## GroovyMAME: How the Switchres API works

GroovyMAME is designed around accurate CRT timings and per-game modes.

### What happens when you launch a game
1. MAME already knows the game’s “native” video timing
   - resolution (often ~320x240-ish for 15 kHz era)
   - refresh (often ~59–61 Hz, sometimes not exactly 60.000)
   - rotation (vertical games, etc.)
2. GroovyMAME sends that target (w, h, refresh, rotation) into Switchres
3. Switchres checks your **monitor profile limits**, then decides:
   - Can it generate a mode extremely close to native?
   - If not, what is the closest safe mode that preserves geometry and refresh as much as possible?
4. GroovyMAME switches to that mode for the duration of the game
5. If the game changes resolution mid-run, it can switch again (depending on settings)

### Why GroovyMAME is recommended for arcade
- It’s extremely strong at **per-game** accuracy
- It aims to keep refresh/geometry close to the original hardware
- It was built specifically for CRT workflows

---

## RetroArch CRTSwitchRes: How the Switchres API works

RetroArch includes **CRTSwitchRes**, which integrates Switchres and uses it while running libretro cores (FBNeo, etc.).

### What happens when you launch a game
1. The libretro core reports its current video geometry and refresh to RetroArch
2. RetroArch passes that into Switchres
3. Switchres picks/calculates the best mode for your monitor profile
4. RetroArch switches to that mode automatically

- By default it's configured correctly, it will switch per-game without you manually selecting modes.

### Super resolutions (important concept)
RetroArch also supports **super resolutions** (example: 2560x240).

Why people use them:
- Helps with hardware dotclock constraints
- RetroArch then scales internally to the core’s real width

---

## How this ties into Batocera CRT Script

The CRT Script aims to make mode switching “just work” by:
- preconfiguring **RetroArch + GroovyMAME** to use the **Switchres API**
- providing monitor profiles and resolution lists for other emulators and use cases
- encouraging **[VideoMode = AUTO](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)** where Switchres API is responsible for the switching

Related pages:
- [Recommended Emulator Settings](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings)
- [switchres.ini Override](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/switchres.ini-Override)
- [Adding resolutions in videomodes.conf](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Adding-resolutions-in-videomodes.conf)

---

## Quick checklist (if switching doesn’t behave as expected)

- Are you launching the system with **[VideoMode = AUTO](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)** (for the systems that should use Switchres API)?
- Are you using the intended emulator path?
  - Arcade: GroovyMAME (standalone) for maximum accuracy
  - Libretro cores: RetroArch CRTSwitchRes enabled/configured correctly

---

## FAQ

### Can I have Batocera UI at 480i and games at 240p/480i depending on system?
Yes. That’s the normal setup:
- UI uses a stable mode (480i on 15 kHz CRTs, 480p on 31 Khz CRT's)
- games switch per-title using Switchres API (GroovyMAME / RetroArch CRTSwitchRes)

### Should classic arcade be 240p or 480i?
Most classic 2D arcade titles were designed around 15 kHz progressive output (240p-like).
Later boards and some specific hardware may use 480i/480p (or higher scan rates).
Per-game switching is the goal.

# Switchres API Explained (GroovyMAME & RetroArch)

This page explains what people mean by **“Switchres API”**, how automatic resolution switching works in **GroovyMAME** and **RetroArch (CRTSwitchRes)**, and how this ties into the **Batocera CRT Script** workflow.

Useful links:
- [Switchres (What is it?)](https://github.com/antonioginer/switchres?tab=readme-ov-file#what-is-switchres)
- [RetroArch CRTSwitchRes guide](https://docs.libretro.com/guides/crtswitchres/)
- [Batocera CRT Script](https://github.com/ZFEbHVUE/Batocera-CRT-Script)
- [Recommended Emulator Settings (CRT Script Wiki)](Recommended-Emulator-Settings)


---

## What “Switchres” is (and what “Switchres API” means)

**Switchres** is a modeline/mode selection engine for CRT output.

Given:
- a game’s target output (width, height, refresh, rotation)
- your selected **monitor profile** (15 kHz TV, 25 kHz arcade, 31 kHz VGA CRT, etc.)

…it calculates or selects the **best matching video mode** within the configured monitor profile. The emulator uses the Switchres library and its video backend to request the mode from the graphics system.

A modeline describes the complete video timing, including pixel clock, active resolution, blanking intervals, sync pulses and progressive/interlaced operation. Switchres depends on accurate monitor limits and a compatible GPU, driver and output chain. A generated modeline is not, by itself, proof that the physical CRT can safely display it.

When people say **“Switchres API”**, they usually mean:
- Switchres is being called **from inside** an emulator (library/API style), not just as an external tool.

In the Batocera CRT Script ecosystem, the most important “API users” are:
- **GroovyMAME (MAME standalone)**
- **RetroArch CRTSwitchRes (RetroArch + libretro cores in Batocera, for example SNES: SNES9x/bsnes, GBA: VBA-M/mGBA, C64: VICE x64, plus many others)**

---

## Big picture: Batocera UI vs. Game modes

A typical “best practice” setup looks like this:

- **EmulationStation (Batocera UI):**
  - 15 kHz CRT TV: run the UI at **480i** (or a compatible configured 576i mode for a 50 Hz setup)
  - 31 kHz VGA CRT: run the UI at **480p**, provided the display supports the selected timing
  - 320x240 boot/UI is not officially supported due to theme/UI limitations

- **Games (per-system/per-game):**
  - Let **Switchres API** (GroovyMAME / RetroArch) switch to the correct mode automatically
  - In Batocera settings, this means **[VideoMode = AUTO](Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)**  for the systems using Switchres API
Why this matters:
- If you force a mode globally, you can cause unnecessary mode switching (ES switches, then the emulator switches again)
- AUTO keeps the workflow clean: the menu uses a stable mode, and the emulator can request appropriate per-title modes.
- AUTO does not enable Switchres on its own. The selected emulator must be configured to use the Switchres API. Other emulators may still require Batocera video-mode configuration.
- The configured EmulationStation mode should be restored when the game exits. This is a separate transition from in-game mode switching; if restoration fails, investigate the exit/restore path rather than assuming a DAC fault.

---

## GroovyMAME: How the Switchres API works

GroovyMAME is designed around accurate CRT timings and per-game modes.

### What happens when you launch a game
1. MAME knows the emulated video geometry and timing
   - resolution (varies with the original arcade hardware)
   - refresh (often near 60 Hz, but many boards use other rates)
   - rotation (vertical games, etc.)
2. GroovyMAME sends that target (w, h, refresh, rotation) into Switchres
3. Switchres checks your **monitor profile limits**, then decides:
   - Can it generate a mode extremely close to native?
   - If not, what is the closest safe mode that preserves geometry and refresh as much as possible?
4. GroovyMAME requests the selected mode through the appropriate video backend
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

When CRTSwitchRes is correctly configured, RetroArch can select the mode automatically without manual per-game selection. If a core reports a change in video geometry or refresh during gameplay, RetroArch may request another mode. The actual behavior depends on the core, RetroArch version, video backend and Switchres settings.

### Super resolutions (important concept)
RetroArch also supports **super resolutions** (example: 2560x240).

[![Native 320 x 240 versus super resolution 2560 x 240: simplified grids showing eight times as many horizontal samples with the same vertical line count](https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Switchres-Native-vs-Super-Resolution.png)](https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Switchres-Native-vs-Super-Resolution.png)

*Conceptual comparison of horizontal sampling density. The simplified grids contain 16 x 12 and 128 x 12 cells, with each cell representing 20 horizontal samples and 20 active lines. The illustrated widths are not to scale and do not represent the physical aspect ratio of the CRT picture.*

For a 320x240 source, a 2560x240 super resolution provides eight horizontal output samples per source pixel when integer horizontal scaling is used. The number of active vertical lines remains 240. This does not create new source detail or require a physically wider picture. The actual pixel clock also depends on the complete modeline, including blanking and refresh rate.

Why people use them:
- A wider output mode can help meet GPU, driver or DAC minimum pixel clock constraints.
- RetroArch scales the core's image horizontally to the wider output mode, with appropriate aspect ratio handling.
- The intended vertical resolution and scan timing can be retained where supported by the selected monitor profile.

Super resolutions do not add detail to the original game. A fixed super width can reduce mode changes caused solely by differences in the game's horizontal resolution, but it does not prevent changes in vertical resolution, refresh rate or progressive/interlaced timing.

Native horizontal resolutions are also possible when the complete output path supports them. Switchres can use `dotclock_min` to account for minimum pixel clock constraints and select a wider mode where appropriate. Do not assume a particular minimum pixel clock applies to every GPU or DAC, or change it globally without checking the resulting modelines.

---

## Mode Switching with Native Analog Output and DisplayPort DACs

The GPU and its driver generate the video timings. A DisplayPort-to-VGA DAC converts those timings into analog RGB; it does not generate a new CRT resolution or convert 31 kHz into 15 kHz.

### Recommended output paths

```text
Native analog:
Emulator / Switchres -> GPU / driver -> VGA or DVI-I -> CRT interface (if needed) -> CRT

DisplayPort:
Emulator / Switchres -> GPU / driver -> DisplayPort -> DAC -> CRT interface (if needed) -> CRT
```

- Native VGA or DVI-I is a preferred option on compatible hardware with an analog output.
- For supported AMD systems using DisplayPort, the [njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is the preferred DAC. CableDeconn (RTD2166/2168), Cable Matters 102026 and biaze ZH277 remain supported alternatives as documented in [Digital to Analog (DAC)](Digital-to-Analog-(DAC)).
- A suitable analog interface may be required for the CRT's input and sync format. [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) provides additional horizontal frequency protection on all video outputs when enabled and configured appropriately. It is not a scan converter.
- DP2VGA supports downstream EDID passthrough, including VideoAmp's optional hardware EDID. This does not replace the CRT Script's software EDID or Switchres monitor profile configuration.

A compatible DAC does not remove GPU or driver restrictions, including interlaced-mode generation and minimum pixel clock limits. See [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs).

### Why a mode change can take time

A resolution change can involve several distinct stages. The following table describes possible contributors, not a mandatory sequence or a measured timing breakdown.

| Stage | What may happen |
|---|---|
| Emulator | Detects a video geometry or refresh change, requests a new mode and may reconfigure its rendering path |
| Switchres | Calculates or selects a suitable modeline within the configured constraints |
| Video backend and GPU driver | Requests and applies the mode, reconfigures the display pipeline as needed |
| DisplayPort link (DAC setups) | Stream configuration or link training may be required, depending on the change and implementation |
| DAC | Receives the digital stream and produces stable analog video and sync according to its firmware and hardware |
| Analog interface and CRT | May temporarily suppress out-of-range sync, or need time to acquire and stabilize synchronization |

Not every change requires a full display pipeline reconfiguration, DisplayPort link retraining or a disconnect/reconnect event. An illuminated HPD LED on the DP2VGA does not prove that no link operations occurred.

Native analog output avoids the DisplayPort link and external DAC stages, but still involves GPU mode changes and CRT synchronization. Switching behavior varies with the whole signal chain; there is no universal switching time for either output path.

**A temporary black screen during a mode change is not the same as steady-state input latency during gameplay.** Timing a return to a stable visible picture measures the combined behavior of the tested setup, not the DAC's internal conversion latency alone.

### Progressive and interlaced transitions

Some games change video modes during gameplay, for example when opening a menu or displaying a cinematic sequence. On a compatible 15 kHz display, a transition from 240p to 480i can preserve a similar horizontal scan frequency while changing the field structure. The CRT and output hardware may still need to resynchronize. Do not assume identical scan frequencies imply an instantaneous transition.

DP2VGA supports progressive and interlaced video, and operation at low pixel clocks has been demonstrated. The exact switching behavior depends on the selected modes, source hardware, firmware and display. No fixed switching time is specified. Experimental DAC firmware and graphics-driver modifications are not required for normal operation.

---

## How this ties into Batocera CRT Script

The CRT Script aims to make mode switching “just work” by:
- preconfiguring **RetroArch + GroovyMAME** to use the **Switchres API**
- providing monitor profiles and resolution lists for other emulators and use cases
- encouraging **[VideoMode = AUTO](Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)** where Switchres API is responsible for the switching

Related pages:
- [Recommended Emulator Settings](Recommended-Emulator-Settings)
- [Switchres.ini Overrides for RetroArch](Switchres.ini-Overrides-for-RetroArch)
- [Adding resolutions in videomodes.conf](Adding-resolutions-in-videomodes.conf)

---

## Testing and Diagnosing Mode Switching

> [!WARNING]
> Only test modes within the connected CRT's specified horizontal and vertical frequency ranges, sync requirements and other timing limits. A resolution or refresh rate alone does not establish compatibility. Keep an unverified signal disconnected from the CRT. See [Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).

### Isolate the source of a delay

1. Check the selected monitor profile, output connector and effective Switchres configuration. Confirm whether the generated mode matches the intended progressive or interlaced timing.
2. Test a known compatible game normally. Record the transition being tested (launch, in-game resolution change or return to EmulationStation).
3. Consult the emulator's launch logs:

   ```text
   /userdata/system/logs/es_launch_stdout.log
   /userdata/system/logs/es_launch_stderr.log
   ```

   Look for the requested resolution and generated/selected modeline, plus any mode-setting or restoration errors. Logging detail depends on the version and configuration. A log entry stating that a mode was generated does not prove that the physical display has synchronized to it.
4. Where available, use the Switchres grid tool with the appropriate backend for the active session to test the same compatible mode requests outside the emulator. This helps separate emulator-specific work from the underlying display path, but the test may still include GPU, DAC and CRT delays.
5. If comparing DACs or native analog output, keep the monitor, equivalent actual modelines, driver, software settings and downstream interface unchanged wherever possible. Record any unavoidable differences. Allow the display to stabilize between changes, repeat the test and distinguish time to a stable picture from software-reported mode-setting duration.

For practical in-game tests, *Castlevania: Symphony of the Night*, *Silent Hill* and *The Adventures of Lomax* are useful candidates. The precise transitions depend on the game version, emulator and configuration. See [DP2VGA: Testing Resolution Switching](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)#testing-resolution-switching) for additional test requests and precautions.

### Optional fixed-mode workaround for RetroArch

Dynamic mode switching remains the intended workflow for compatible setups. If a particular game suffers from disruptive or unreliable transitions, a game-specific fixed output mode may be a useful workaround. It trades native mode changes for a more stable output and may require scaling or compromise the original refresh/geometry. A fixed width alone does not necessarily lock every timing parameter.

Use the most specific override needed rather than disabling dynamic mode switching for every game. See [RetroArch: How to Disable Mode Switching for AMD APUs & dGPUs using a DAC](RetroArch-%E2%80%90-How-to-Disable-Mode-Switching-for-AMD-APUs-&-dGPUs-using-a-DAC) for the existing override workflow. There is no general requirement to disable mode switching when using a DAC, including the DP2VGA.

---

## Quick checklist (if switching doesn’t behave as expected)

- Are you launching the system with **[VideoMode = AUTO](Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)** (for the systems that should use Switchres API)?
- Are you using the intended emulator path?
  - Arcade: GroovyMAME (standalone) for maximum accuracy
  - Libretro cores: RetroArch CRTSwitchRes enabled/configured correctly
- Does the monitor profile match the exact CRT and input in use?
- Is the generated mode compatible with the GPU, driver, DAC (if used) and display?
- Is the correct output connector selected? Are software EDID settings and any downstream EDID understood?
- If using VideoAmp, is its horizontal frequency filter configured appropriately? Do not bypass protection to obtain a picture from an unverified mode.
- Is the issue specific to one game, a progressive/interlaced transition, a refresh change, or restoration of the UI mode?
- If a mode is rejected at a low pixel clock, check the complete output path and relevant `dotclock_min` / super-resolution settings before applying a targeted override.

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

### Does a DisplayPort-to-VGA DAC require disabling Switchres?
No. Compatible DACs are intended to support dynamic mode switching. Use a fixed-mode override only when a particular configuration benefits from it.

### Is EDID passthrough a form of frequency protection?
No. EDID describes display capabilities; it does not electrically block an unsupported timing. VideoAmp's enabled horizontal frequency filter provides an additional layer of protection, but does not validate every other timing parameter.

### Does a temporary black screen mean the DAC adds input lag?
No. The interruption during a resolution change is a separate behavior from latency while displaying a stable video mode. Investigate the complete mode-setting and synchronization path rather than assigning the entire delay to the DAC.

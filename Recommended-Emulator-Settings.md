# 🎮 Recommended Emulator Settings

This page explains the optimal emulator configuration for CRT users running Batocera with the CRT Script. It provides clear recommendations for emulator/core selection, proper use of `VideoMode`, and Switchres API integration.

---

## ✅ General Guidelines

- 9 out of 10 times, **Libretro (RetroArch cores)** should be used because they support the **Switchres API** for automatic modeline switching.
- Only use **standalone emulators** for:
  - **PS2** → PCSX2
  - **GameCube/Wii** → Dolphin
  - **DOS** → DOSBox
  - **ScummVM**
  - **Windows/Steam**
  - **GroovyMAME (MAME)** (instead of Libretro MAME if possible)

---

## ⚙️ Libretro (RetroArch) Systems

- Set **VideoMode = AUTO** in Batocera for all Libretro systems. **Never change it.**
- RetroArch and GroovyMAME (MAME) use the **Switchres API**, which dynamically selects the best modeline based on the game resolution and monitor profile.

> ❗ Forcing a `VideoMode` before launching RetroArch or GroovyMAME (MAME) is **unnecessary** and may cause double-switching:  
> First, from EmulationStation’s current resolution, then again by the emulator via Switchres API.  
> Let the API handle resolution switching for you.

---

### 🧠 Recommended Core Settings – MSX2 (libretro: bluemsx)

To avoid unwanted black borders on MSX2:

1. Launch an MSX2 game using the **libretro: bluemsx** core.
2. Open the **Quick Menu** in RetroArch.
3. Navigate to:
   - `Quick Menu → Core Options → Crop Overscan → Off`
4. Then restart the core:
   - `Quick Menu → Quick Menu → Restart`
5. Re-check that the overscan setting is still off:
   - `Quick Menu → Core Options → Crop Overscan → Off`
6. Finally, save the override to persist across sessions:
   - `Quick Menu → Overrides → Save Content Directory Overrides`

---

### 🧠 Recommended Core Settings – Master System (libretro: genesisplusgx)

To avoid unwanted black borders on Master System:

1. Launch an MS game using the **libretro: genesisplusgx** core.
2. Open the **Quick Menu** in RetroArch.
3. Navigate to:
   - `Quick Menu → Core Options → Video → Borders → Top/Bottom`
4. Then restart the core:
   - `Quick Menu → Quick Menu → Restart`
5. Re-check that the Borders setting is still on:
   - `Quick Menu → Core Options → Video → Borders → Top/Bottom`
6. Finally, save the override to persist across sessions:
   - `Quick Menu → Overrides → Save Content Directory Overrides`

**Master System (libretro: gearsystem)**
   - `Quick Menu → Core Options → Overscan → Top+Bottom`
   - `Quick Menu → Overrides → Save Content Directory Overrides`

> *"No such settings for Picodrive & Smsplus"*

---

### 🧠 Recommended Core Settings – To display interlaced resolutions correctly on Genesis / Mega Drive :

1. Launch an Genesis / Mega Drive game using the **libretro: genesisplusgx** core.
2. Open the **Quick Menu** in RetroArch.
3. Navigate to:
   - `Quick Menu → Core Options → Video → Interlaced Mode 2 Output → Double Field`
4. Then restart the core:
   - `Quick Menu → Quick Menu → Restart`
5. Re-check that the Borders setting is still on:
   - `Quick Menu → Core Options → Video → Interlaced Mode 2 Output → Double Field`
6. Finally, save the override to persist across sessions:
   - `Quick Menu → Overrides → Save Content Directory Overrides`

---

### 🧠 Recommended Core Settings – SWANSTATION (libretro: swanstation)
Make sure you set the following for that core:

QUICK MENU → Core Options → Display settings
Crop mode: All Borders

1. Navigate to:
   - `Quick Menu → Core Options → Display settings → Crop mode: Only Overscan Area`
   - `Change it to: All Borders`
   2. Then restart the core:
   - `Quick Menu → Quick Menu → Restart`
3. Re-check that the overscan setting is still set to All Borders:
   - `Quick Menu → Core Options → Crop Overscan → All Borders`
4. Finally, save the override to persist across sessions:
   - `Quick Menu → Overrides → Save Content Directory Overrides`   

## 🐬 GameCube / Wii (Dolphin)

- Use **Standalone Dolphin**, not the Libretro core.
- Configure Dolphin settings:
  - **VideoMode:** `640x480` (or `320x240` as an example resolution, depending on if you're downscaling GameCube/Wii ports of older titles or WiiWare games for CRT output)
  - **Aspect Ratio:** Stretch to Window
  - **Renderer:** Vulkan
  - **VSync:** Enabled

---

## 🎮 PS2 (PCSX2)

- Use **Standalone PCSX2**, not Libretro.
- Recommended settings:
  - **VideoMode:** `640x480` (for general use)
  - Use `320x240` only for PS2 games that support native 240p.
  - [📜 PS2 240p Game List](https://shmups.system11.org/viewtopic.php?t=55420)
  - **Aspect Ratio:** Stretch to Window
  - **Renderer:** Vulkan
  - **DISPLAY → VSYNC → Enabled**

---

## 🎮 PSP (PPSSPP)

- Use **Standalone PPSSPP**, not Libretro.
- Recommended settings:
- **ADVANCED SYSTEM OPTIONS**
  - **EMULATOR: PPSSPP**
  - **VideoMode:** `480x240`
  - **RENDERING  →** 
  - **GRAPHICS API: VULCAN/OPENGL** (Vulcan recommended) 
  - **RENDERING RESOLUTION: 1X-10X**  
  - **VSYNC: ENABLE**
  - **PERFORMANCE  →** 
  - **RENDER DUPLICATE FRAMES TO 60 HZ: ON** 
---
  - From with-in PPSSPP press Hotkey+A
  - Navigate to **Display layout & effects**

  - **Preferences: →**
  - **Full Screen with Aspect Ratio 4:3**
  - **Integer Scale Factor: ON** 

  - **Correct Aspect Ratio 16:9**
  - **Aspect Ratio: 1.30**
  - **Integer Scale Factor: ON**
---
> ❗ Note: Sadly Integer Scale Factor is not saved on exit and has to be done everytime.
> Will look into a fix for v43.


---

## 🕹️ DOS (DOSBox)

- Use **Standalone DOSBox**, not Libretro.
- DOS games often use **320x200** stretched to 4:3:
  - **Game Aspect Ratio:** 4/3 or FULL

📺 **Why do some DOS games use 320x200 but appear 4:3?**  
➡️ [Watch this explainer](https://youtu.be/YvckyWxHAIw?si=Qd4Hru9hI2VCum6N) by *Displaced Gamers*

---

## 🧩 ScummVM

- Use **Standalone ScummVM** for best compatibility and scaling.
- RetroArch ScummVM core often has issues with cropping and aspect ratio that don’t persist between sessions.
- If you must use the core, consider an override:
  - [📘 Switchres.ini Overrides for RetroArch](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Switchres.ini-Overrides-for-RetroArch)
  - Configs are stored at:  
    `/userdata/system/configs/retroarch/config/<core_name>`

---

## 🎮 N64

- Libretro cores may not support in-game resolution switching.
- A standalone emulator can be used if desired.
  - Set a specific `VideoMode` for best scaling on CRT.

---

## 📦 Windows, Steam & Non-API Emulators

Emulators that don’t support the Switchres API rely on the resolutions listed in your `videomodes.conf`.

- The CRT Script already adds ~40–50 modelines to support these.
- You can add more if needed.
- Use `VideoMode` per emulator to force a static resolution:
  - Example: 640x480 or 320x240 for fullscreen scaling

---

## 📚 External Resources

- [Scaling and Overlays Tool for handheld systems](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Scaling-and-Overlays-Tool-for-handheld-systems)
- [Scaling for Handheld system (manual setup)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Scaling-for-Handheld-system-(manual-setup))
- [Switchres.ini Overrides for RetroArch](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Switchres.ini-Overrides-for-RetroArch)
- [Complete CRT Tech Talk Playlist](https://www.youtube.com/playlist?list=PLn5sTGew1WGCMO7Bi-MD7VgFWAoeXbU93)

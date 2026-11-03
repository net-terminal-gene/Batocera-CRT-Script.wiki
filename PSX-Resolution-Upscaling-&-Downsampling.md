# PSX Resolution Upscaling & Downsampling (RetroArch on Batocera)

This page shows how to upscale PlayStation (PSX) internally, then **downsample** back to your CRT resolution for a sharper image.

Tested with **SwanStation** and **Beetle PSX HW** using **Vulkan**.

---

## Prereqs

- RetroArch **Graphics API**: **VULKAN** (recommended for these cores).
- Consider using **super resolutions** and a per-core **`switchres.ini` override** (see below).

---

## Per-core `switchres.ini` override (recommended)

Follow:  
[**Switchres override guide**](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/switchres.ini-override)

**Examples (per-core file paths):**
```
/userdata/system/configs/retroarch/config/Beetle PSX HW/psx.switchres.ini
/userdata/system/configs/retroarch/config/SwanStation/psx.switchres.ini
```
---

## SwanStation (libretro) — Steps

**EmulationStation**  
> Advanced System Option (Global) / Advanced Game Option  
> Emulator: **LIBRETRO SWANSTATION**  
> GRAPHICS API: **VULKAN**

Do the following **in this order**:

1) **QUICK MENU → Core Options → Enhancements settings**
   - **Internal Resolution Scale:** choose **2x/4x/8x/16x**  
     *(avoid 5x/6x/9x to keep scaling neat for downsampling)*

2) **QUICK MENU → Core Options → Display settings**
   - **Crop mode:** **All Borders**
   - **Downsampling:** **Box / Adaptive** (pick what looks best per game)

3) **QUICK MENU → Core Options → Manage Core Options**
   - **Save Content Directory Options (Global)** / **Save Game Options**

Exit and start the game again for a much crisper image.

**Where SwanStation saves options:**
`/userdata/system/configs/retroarch/config/SwanStation/`
Files typically end with:
`.opt`


---

## Beetle PSX HW (libretro) — Steps

**EmulationStation**  
> Advanced System Option (Global) / Advanced Game Option  
> Emulator: **LIBRETRO MEDNAFEN PSX** (Beetle PSX HW)  
> GRAPHICS API: **VULKAN**

Do the following **in this order**:

1) **QUICK MENU → Core Options → Video**
   - **Internal GPU resolution:** **2x/4x/8x/16x**
   - **Supersampling (Downsample to native resolution):** **ON**

2) **QUICK MENU → Core Options → Manage Core Options**
   - **Save Content Directory Options (Global)** / **Save Game Options**

Exit and restart the game for the sharper, downsampled image.

**Where Beetle PSX HW saves options:**
`/userdata/system/configs/retroarch/config/Beetle PSX HW/`
Files typically end with:
`.opt`



---

## Notes & Tips

- Upscale **internally** (core option), then let **Switchres** output your CRT-native timing, this preserves motion clarity while improving detail.
- If a game looks off after changing options, **restart the core/game**.



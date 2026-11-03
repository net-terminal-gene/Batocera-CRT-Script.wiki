# 🔍 Scaling for Handheld Systems (manual setup)

<details>
<summary>📑 Table of Contents</summary>

1. ✅ [Why We Use `pixel_aa_xform` or `box_filter_aa_xform`](#-why-we-use-pixel_aa_xform-or-box_filter_aa_xform)  
2. 📐 [Typical Handheld Native Resolutions](#-typical-handheld-native-resolutions)  
3. 🧩 [Why the `_xform` Shaders Matter](#-why-the-_xform-shaders-matter)  
4. 📌 [Special Case: Game Gear](#-special-case-game-gear)  
5. ⚡ [Alternative: Manual Setup (Not Recommended)](#-alternative-manual-setup-not-recommended)  
6. 🕹️ [Example: GameBoy Advance Using a Shader](#example-gameboy-advance-using-a-shader)  
7. 🕹️ [Example: Game Gear Using a Shader](#example-game-gear-using-a-shader)  
8. 🎮 [Overlays in RetroArch Using a Shader](#overlays-in-retroarch-using-a-shader)  
9. ⚙️ [Example: GameBoy Advance Without Using a Shader (Not Recommended)](#example-gameboy-advance---without-using-a-shader-not-recommended)  
10. ℹ️ [Super Game Boy - Not Pixel Perfect](#super-game-boy---not-pixel-perfect)
11. ⚡ [Super Game Boy - Clock Speed & Stutter](#super-game-boy---clock-speed--stutter)
12. ✅ [When you use Scaling for Handheld System](#-when-you-use-scaling-for-handheld-system)


</details>

---

## ✅ Why We Use `pixel_aa_xform` or `box_filter_aa_xform`

For handheld systems, we do **not** upscale the native resolution to fill the whole screen.  
Instead, we display the original handheld image inside a larger CRT mode (typically 320×240) while keeping the native pixels intact.

---

## 📐 Typical Handheld Native Resolutions

- **Game Boy Advance:** 240×160
- **Game Boy Color:** 160×144
- **Game Gear:** 160×144 (but see note below)

---

## 🧩 Why the `_xform` Shaders Matter

We use `pixel_aa_xform` or `box_filter_aa_xform` **with the `_xform` transform pass only**, to:
- Force **integer scaling** when needed.
- Lock the **correct aspect ratio**.
- Position the native image inside the CRT canvas *without unwanted stretching*.
- **No smoothing or filtering** is applied — only the transform part is used.

These shaders were created by **fishcu** to solve tricky cases like **Game Gear** stretching without manual aspect hacks.

---

## 📌 Special Case: Game Gear

Game Gear is unique:
- Internally renders at **160×144**.
- Original hardware stretches this horizontally to 4:3 on the Game Gear LCD.
- So the *internal aspect* is closer to **10:9**, but the *final output* is displayed stretched.

The `_xform` shaders handle this for you automatically.  
Manual aspect correction in RetroArch is tedious and easily breaks.

---

## ⚡ Alternative: Manual Setup (Not Recommended)

You *can* do this manually by adjusting integer scale, aspect ratio, and overscan —  
but it’s more work and easily breaks the Game Gear stretch or handheld positioning.

[📄 See manual example](#example-gameboy-advance---without-using-a-shader-not-recommended)

---

**In short:**  
The `_xform` shaders keep the handheld image **pixel-perfect**, correctly positioned and scaled, with minimum hassle — especially for special cases like Game Gear.


## Example GameBoy Advance using a Shader

1. Start a game from Emulation Station
2. Go into the Quick Menu with [HOTKEY] + South button or Shift+F1
3. Now back to the Main Menu
4. **Settings -> Video -> Scaling -> Aspect Ratio**
5. Set it from **Core provided** to **Full**
6. Now back again to the Quick Menu
7. **Override -> Save Content Directory Override**
8. Exit out from the emulator and go into the newly created folder named in this example to `VBA-M` in the folder `/userdata/system/configs/retroarch/config`
9. Edit the file `gba.cfg` and delete everything except these two lines:
   - `aspect_ratio_index = "24"`
   - `auto_shaders_enable = "true"`
10. Now let's make a `switchres.ini` override file:
   - From the terminal type:  
     `cp /etc/switchres.ini /userdata/system/configs/retroarch/config/VBA-M/gba.switchres.ini`
11. Edit the file `gba.switchres.ini`  
   Find the line:  
   - `user_mode auto`  
   Change it to:  
   - `user_mode 320x240`
12. Save the file.  
13. Start the GBA game again from Emulation Station  
14. Go into the Quick Menu with [HOTKEY] + South button or Shift+F1  
15. Quick Menu -> Shaders -> Load Preset
   - Navigate to the Pixel-art-scaling folder
   - Then choose the `shader pixel_aa_xform.slangp` or `box_filter_aa_xform.slangp` (more lightweight) 
16. Go into Shader Parameters and change the following settings in this order:
   - Force integer scaling horizontally = (1.00)
   - Force integer scaling vertically = (1.00)
17. Go out of the Shader Parameters and save the shader setting.
   - Shaders -> Save Preset -> Save Content Directory Preset
   - The file named `gba.slangp` will now be saved to the directory `/userdata/system/configs/retroarch/config/VBA-M`
   - Next time you load up any GameBoy Advance game, the settings will be applied to all games.

---

## Example Game Gear using a Shader

Game Gear is a special case since it needs to be stretched to 4:3.  
The original hardware internally outputs 160x144 pixels, then horizontally stretched to 4:3 on the hardware while the internal aspect ratio is 10:9.

1. Start a game from Emulation Station
2. Go into the Quick Menu with [HOTKEY] + South button or Shift+F1
3. Now back to the Main Menu
4. **Settings -> Video -> Scaling -> Aspect Ratio**
5. Set it from **Core provided** to **Full**
6. Now back again to the Quick Menu
7. **Override -> Save Content Directory Override**
8. Exit out from the emulator and go into the newly created folder named in this example to `Genesis Plus GX` in the folder `/userdata/system/configs/retroarch/config`
9. Edit the file `gamegear.cfg` and delete everything except these two lines:
   - `aspect_ratio_index = "24"`
   - `auto_shaders_enable = "true"`
10. Now let's make a `switchres.ini` override file:
    - From the terminal type:  
      `cp /etc/switchres.ini /userdata/system/configs/retroarch/config/Genesis Plus GX/gamegear.switchres.ini`
11. Edit the file `gamegear.switchres.ini`  
    Find the line:  
    - `user_mode auto`  
    Change it to:  
    - `user_mode 320x240`
    - You can also use super resolutions if you want a little bit crisper image.
      - 320*8 = 2560
    - `user_mode 2560x240`
    Also change this:  
    - `dotclock_min 0`  
    To this:  
    - `dotclock_min 25.0`
12. Save the file.  
13. Start the GBA game again from Emulation Station  
14. Go into the Quick Menu with [HOTKEY] + South button or Shift+F1  
15. Quick Menu -> Shaders -> Load Preset
    - Navigate to the Pixel-art-scaling folder
    - Then choose the `shader pixel_aa_xform.slangp` or `box_filter_aa_xform.slangp` (more lightweight) 
16. Go into Shader Parameters and change the following settings in this order:
    - Force aspect ratio = (0.00)
    - Horizontal aspect ratio = (4.00)
    - Vertical aspect ratio = (3.00)
    - Force integer scaling vertically = (1.00)
17. Go out of the Shader Parameters and save the shader setting.
    - Shaders -> Save Preset -> Save Content Directory Preset
    - The file named `gamegear.slangp` will now be saved to the directory `/userdata/system/configs/retroarch/config/Genesis Plus GX`
    - Next time you load up any Game Gear game, the settings will be applied to all games.

## Overlays in RetroArch using a Shader

Edit the file `*.*.cfg` and add these lines:

- `aspect_ratio_index = "24"`
- `auto_shaders_enable = "true"`
- `input_osk_overlay_opacity = "0.700000"`
- `input_overlay = "~/configs/retroarch/overlays/borders/overlay_name.cfg"`
- `input_overlay_enable = "true"`
- `input_overlay_enable_autopreferred = "true"`
- `input_overlay_opacity = "0.700000"`
- `input_overlay_scale_landscape = "1.000000"`
- `input_overlay_scale_portrait = "1.000000"`
- `input_overlay_behind_menu = "true"`

Overlays are in the folder `/userdata/system/Batocera-CRT-Script/extra/overlays`  
Copy the borders folder to `/userdata/system/configs/retroarch/overlays/`

---

## Example GameBoy Advance - Without Using a Shader (Not Recommended)

1. Start a game from Emulation Station
2. Go into the Quick Menu with [HOTKEY] + South button or Shift+F1
3. Now back to the Main Menu
4. **Settings -> Video -> Scaling -> Aspect Ratio**
5. Set it from **Core provided** to **custom**
6. Now back again to the Quick Menu
7. **Override -> Save Content Directory Override**
8. Exit out from the emulator and go into the newly created folder named in this example to `VBA-M` in the folder `/userdata/system/configs/retroarch/config`
9. Edit the file `gba.cfg` and delete everything except this line:
    - `aspect_ratio_index = "23"`
    Then add these 4 lines:
    - `menu_linear_filter = "true"`
    - `custom_viewport_height = "160"`
    - `custom_viewport_width = "240"`
    - `video_scale_integer = "true"`
10. Now let's make a `switchres.ini` override file:
    - From the terminal type:  
      `cp /etc/switchres.ini /userdata/system/configs/retroarch/config/VBA-M/gba.switchres.ini`
11. Edit the file `gba.switchres.ini`  
    Find the line:  
    - `user_mode auto`  
    Change it to:  
    - `user_mode 320x240`
    - You can also use super resolutions if you want a little bit crisper image.
      - 320*8 = 2560
    - `user_mode 2560x240`
    Also change this:  
    - `dotclock_min 0`  
    To this:  
    - `dotclock_min 25.0`
    - Next time you load up any GameBoy Advance game, the settings will be applied to all games.



### Super Game Boy - Not Pixel Perfect

The original **Super Game Boy** (SGB) and **Super Game Boy 2** display Game Boy games with an **incorrect aspect ratio**.  
The Game Boy’s true native resolution is **160×144**, but the SGB scales this image up to ~180×160 to fit the SNES’s 256×224 output mode.  
This stretches the pixels horizontally and vertically to fill the TV screen better — but means the pixels are no longer square or 1:1.

This is not a quirk of emulators — it’s **exactly how the original hardware worked**:
- 📄 [Pandocs Super Game Boy](https://problemkaputt.de/pandocs.htm#supergameboy)
- 📄 [Byuu’s BSNES/Higan dev notes (archived)](https://web.archive.org/web/20180720035500/https://board.byuu.org/viewtopic.php?t=2487)
- 📄 [NESDev discussion](https://forums.nesdev.org/viewtopic.php?t=12082)
- 📄 [SameBoy SGB code](https://github.com/LIJI32/SameBoy/blob/master/Core/sgb.c)
- 📄 [BizHawk Docs](https://tasvideos.org/Bizhawk/GB)


### Super Game Boy - Clock Speed & Stutter

The original **Super Game Boy** (SGB) did not just stretch the Game Boy’s native 160×144 image —  
it also ran the Game Boy hardware at the wrong speed.

The SGB used the SNES’s master clock, which didn’t match the Game Boy’s exact 4.194 MHz clock.  
As a result, all games ran about **2.4% too fast**, making both gameplay and music slightly higher pitched.

Nintendo fixed this with the **Super Game Boy 2**, which added an extra crystal oscillator for correct timing.  
However, the stretched aspect ratio remained, and there is still a **tiny bit of video stutter** because of how the SNES syncs the Game Boy’s output to the TV.

**Important:**  
If you run Super Game Boy emulation today — for example, using **Mesen-S**, **bsnes**, or any SNES core in SGB mode —  
you’ll reproduce the same quirks:  
- The **aspect ratio stretch**  
- The **original clock speed error** (if the emulator replicates real hardware faithfully)  
- The **possible micro stutter** due to how the SNES PPU handles Game Boy frames
---

- 📄 [nocash Pandocs](https://problemkaputt.de/pandocs.htm#supergameboy)  
- 📄 [Byuu’s dev notes](https://web.archive.org/web/20180720035500/https://board.byuu.org/viewtopic.php?t=2487)

---

### ✅ When you use Scaling for Handheld System

**When you use *Scaling for Handheld System*, it does none of this:**
- The Game Boy core runs at the **true clock speed**.
- The resolution is **pixel-perfect**, unstretched.
- The output matches the CRT’s refresh for **smooth scrolling**.


**Result:** You get *true-to-original handheld playback* — no speedup, no stretch, no unnecessary stutter.





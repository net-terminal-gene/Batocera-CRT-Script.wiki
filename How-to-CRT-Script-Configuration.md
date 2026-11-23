This guide is the CRT configuration questions. Read it when the script is asking about your card, output, and monitor.

On the x86_64 image, those are the questions in the only run.

On the Zen3 Wayland image, do not use this page for the first run. That run is Phase 1. It asks where to get the X11 image, then shuts down. Those questions are in [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)). Power on into X11, run the following command, and then use this page.

```
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
```

That second run is Phase 2.

Nothing you pick here is saved until the last question, **Confirm and save**. Cancel leaves the boot partition unchanged.

---

## Step 1: Accept the welcome

When the script asks you to **press ENTER**.

### What This Means

The first screens are the dedication and the welcome. They name the Batocera version, the people who work on the script, and two warnings:

- AMD Sea Islands cards do not do interlace on the `amdgpu` driver. Those cards use `radeon`.
- A 240p boot resolution is not supported. EmulationStation themes do not render correctly at 240p. Games can still switch to 240p after they launch.

### How to Choose

Press **ENTER** to leave the dedication, then press **ENTER** again to accept the terms and start. There is no other choice on these screens.

---

## Step 2: Select your graphics card

When the script asks: **"Make your choice for graphic card"**

### What This Means

The script lists the graphics devices it found. The number you pick is the card that will drive the CRT.

If the machine has only one graphics device, the script selects it and does not ask.

### How to Choose

Pick the card that the CRT cable is plugged into. On a machine with both a built-in AMD graphics chip and a separate card, pick the one the CRT is actually using.

### If the card is NVIDIA

The script then asks: **"Do you want Nvidia_Drivers or NOUVEAU"**

| Choice | What it means |
|--------|----------------|
| **Nvidia_Drivers** | The proprietary NVIDIA driver |
| **NOUVEAU** | The open-source driver |

If you pick **Nvidia_Drivers**, it asks for a driver version:

| Choice | What it means |
|--------|----------------|
| **true** | The current driver. This is marked as the recommended choice |
| **legacy580** | An older driver branch |
| **legacy470** | An older driver branch |

Pick **true** unless you already know this card needs one of the legacy branches.

### If the card is an ATI R9 380 or 380X

The script may tell you the card is not ready for 15 kHz and ask you to press **ENTER** so it can add `amdgpu.dc=0` to the boot file. It then asks you to press **ENTER** to reboot. After that reboot, start the script again. If the card is already ready, it only asks you to press **ENTER** to continue.

---

## Step 3: Select your CRT output port

When the script asks: **"Enter the number of the output you like to use for CRT output"**

### What This Means

The card has more than one video connector. The script scans them and shows a numbered list. You pick the connector the CRT is plugged into, or the connector you will move the CRT to after installation.

Press **R** if the connector you need is missing. That runs one rescan.

### Common Output Names

| Output Type | Example Names | Notes |
|-------------|---------------|-------|
| **VGA (D-Sub)** | `VGA-1`, `VGA-2` | Analog. This is the direct CRT connection |
| **DVI-I** | `DVI-I-1` | Has analog pins, so it can drive a CRT. `DVI-D` is digital only |
| **DisplayPort** | `DP-1`, `DP-2` | Needs a DisplayPort-to-VGA adapter for a CRT. `eDP-1` is a built-in laptop panel |
| **HDMI** | `HDMI-1`, `HDMI-2` | Digital only. It is not a direct CRT connection |

### How to Choose

1. **The CRT is already plugged in.** Pick the connector that cable uses.
2. **You are reading the menu on a temporary HDMI or DVI-D screen.** Pick the connector the CRT will use, not the temporary screen.
3. **You are not sure which name is which.** Follow the cable from the back of the card.
4. **The connector is not in the list.** Press **R** once.

> [!TIP]
> You can run the script again later and pick a different connector. The monitor file for that connector is written only after you confirm at the end.

---

## Step 4: Keep your geometry, or pick a new monitor

This question appears only when the current Switchres monitor line is `custom`.

When the script says a custom monitor profile is already saved, it asks:

- **1  Keep this geometry**
- **2  Pick a new monitor profile**

### What This Means

`custom` means Switchres is using timing ranges that were adjusted for this tube. Those ranges are the geometry: the size and position of the picture. Keeping them leaves that work in place. The script still applies the dotclock, super-resolution, and boot resolution you choose in this run.

### How to Choose

Pick **1** if this CRT was already adjusted and the picture size and position are right.

Pick **2** if you want to start from a named monitor profile. The next question is that list. Choosing 2 does not delete the custom file until you confirm the whole install at the end.

If the monitor line is not `custom`, the script skips this question and goes straight to the profile list.

---

## Step 5: Select your monitor profile

When the script asks: **"Make your choice for monitor type"**

This question is skipped when you chose **Keep this geometry**.

### What This Means

A monitor profile is a set of timings for a kind of CRT. The script uses it to decide which boot resolutions are safe to offer next.

### Monitor Profile Categories

| Category | Profiles | Best For |
|----------|----------|----------|
| **Generic CRT standards 15 KHz** | `generic_15`, `ntsc`, `pal` | A consumer CRT that has no matching model in the list |
| **Arcade fixed frequency 15 KHz** | `arcade_15`, `arcade_15ex` | A 15 kHz arcade monitor |
| **Arcade fixed frequency 25/31 KHz** | `arcade_25`, `arcade_31` | An arcade monitor locked to 25 kHz or 31 kHz |
| **Arcade multisync 15/25/31 KHz** | `arcade_15_25`, `arcade_15_31`, `arcade_15_25_31` | An arcade monitor that accepts more than one of those frequencies |
| **VESA GTF** | `vesa_480`, `vesa_600`, `vesa_768`, `vesa_1024` | A PC CRT that follows VESA GTF timings |
| **PC monitor 120 Hz** | `pc_31_120`, `pc_70_120` | A high-refresh PC CRT |
| **Hantarex** | `h9110`, `polo`, `pstar` | Those Hantarex models |
| **Wells Gardner** | `k7000`, `k7131`, `d9200`, `d9400`, `d9800` | Those Wells Gardner models |
| **Makvision** | `m2929` | That Makvision model |
| **Wei-Ya** | `m3129` | That Wei-Ya model |
| **Nanao** | `ms2930`, `ms929` | Those Nanao models |
| **Rodotron** | `r666b` | That Rodotron model |

### How to Choose

**A consumer CRT, broadcast monitor, or unmarked tube.** Try profiles in this order:

1. **`arcade_15`**
2. **`generic_15`**, if `arcade_15` does not look right
3. **`ntsc`**, if it is still wrong
4. **`pal`**, only if the tube is limited to PAL

> [!TIP]
> `arcade_15` is the usual first choice. Move down the list only if the picture is wrong after you have booted.

**You know the brand and model.** Pick that name. Examples: `ms929` for that Nanao, `k7000` for that Wells Gardner.

**The tube accepts more than one frequency.** Pick the multisync profile that lists the frequencies it supports. If you are not sure, start with `arcade_15`.

**It is a PC VGA CRT.** Pick a VESA profile: `vesa_480`, `vesa_600`, `vesa_768`, or `vesa_1024`.

### Profile Descriptions

| Profile | Use it for |
|---------|------------|
| **generic_15** | A basic 15 kHz CRT |
| **ntsc** | 15 kHz with NTSC color timing |
| **pal** | 15 kHz with PAL color timing |
| **arcade_15** | A standard 15 kHz arcade tube. This is the most common choice |
| **arcade_15ex** | The extended 15 kHz arcade variant |
| **arcade_25** | A tube locked to 25 kHz |
| **arcade_31** | A tube locked to 31 kHz |
| **arcade_15_25** | 15 kHz and 25 kHz |
| **arcade_15_31** | 15 kHz and 31 kHz |
| **arcade_15_25_31** | 15 kHz, 25 kHz, and 31 kHz |

### What Happens After Selection

The script loads that profile's timings and builds the boot-resolution list for the next question. A different profile can show a different list.

---

## Step 6: Select the boot resolution

When the script asks: **"Make your choice for the EDID Resolution"**

### What This Means

This is the resolution used to boot and to draw EmulationStation. It is a numbered list. You cannot type your own resolution. Lines marked disabled cannot be selected.

The form is **`WIDTHxHEIGHT@REFRESH Hz`**. `640x480@60Hz` is 640 pixels across, 480 down, redrawn 60 times a second.

### Common choices

| Resolution | Refresh | Use it for |
|-----------|---------|------------|
| 640×480 | 60 Hz | The usual 15 kHz and VGA choice |
| 768×576 | 50 Hz | A PAL-style 15 kHz tube, or more horizontal detail |
| 800×600 | 60 Hz | A 31 kHz PC CRT, when that line is offered |

### How to Choose

Start with **640×480 @ 60 Hz**. Use **768×576 @ 50 Hz** when the tube is PAL or you want a larger menu. On a 31 kHz PC CRT, use the 640×480 or 800×600 line the list offers for that profile.

> [!IMPORTANT]
> **240p cannot be selected as the boot or EmulationStation resolution.** The script disables those lines. Themes do not render correctly at 240p. Switchres can still switch a game to 240p after launch.

---

## Step 7: Select the physical rotation

When the script asks: **"Make your choice for the sens of your rotation screen"**

### What This Means

This is how the tube is sitting on the desk or in the cabinet, not how a single game is drawn.

| Option | The tube is |
|--------|-------------|
| **None** | Wider than it is tall. This is the normal horizontal setup |
| **Clockwise** | Turned 90 degrees clockwise, so it is taller than it is wide |
| **Counter-Clockwise** | Turned 90 degrees the other way |

### How to Choose

Choose **None** unless you have physically turned the tube. If you have turned it, pick the direction that matches the turn. If the picture is sideways after boot, run the script again and pick the other direction.

GroovyMAME can rotate a vertical game on its own. Other emulators are less consistent. The script prints that detail above the question.

---

## Step 8: Select the EmulationStation orientation

When the script asks: **"Select your EmulationStation orientation"**

### What This Means

This is how the EmulationStation menu is drawn on that tube. The script shows four positions, measured from a horizontal monitor:

| Choice | What you see | Degrees |
|--------|----------------|---------|
| **NORMAL** | Horizontal, upright | 0 |
| **TATE90** | Vertical, turned counter-clockwise | 90 |
| **INVERTED** | Horizontal, upside down | 180 |
| **TATE270** | Vertical, turned clockwise | 270 |

### How to Choose

For a normal horizontal tube, pick **NORMAL**.

For a tube turned on its side, pick the vertical entry that matches Step 7. **Counter-Clockwise** matches **TATE90**. **Clockwise** matches **TATE270**.

---

## Step 9: Advanced configuration

When the script asks: **"Do you want to enter the advanced configuration menu?"**

### What This Means

This menu changes the minimum dotclock and the super-resolution. Both have working defaults. The script tells you to press **ENTER** if you are not sure.

| Choice | What it means |
|--------|----------------|
| **1 YES** | Ask the dotclock and super-resolution questions |
| **2 NO**, or **ENTER** | Keep the defaults and skip those two questions |

> [!WARNING]
> A wrong dotclock or super-resolution can produce a black screen or unstable modes. Press **ENTER** unless you are changing one of those two values on purpose.

USB polling is the next question either way. It is not inside this menu.

---

## Step 10: Minimum dotclock and super-resolution

These two questions appear only if you answered **YES** to advanced configuration.

### Minimum dotclock

When the script asks: **"Choose a minimum dotclock threshold"**

This is the lowest pixel clock, in MHz, that Switchres may use. **0** is the default and is what AMD cards and recent NVIDIA cards are set up for.

| Choice | Value |
|--------|-------|
| **Low** | 0 MHz. Press **ENTER** for this |
| **Mild** | 6 MHz |
| **Medium** | 12 MHz |
| **High** | 25 MHz |
| **CUSTOM** | A number from 0 to 25 |

Raise it only if a game launches to a black screen because the mode is too slow for that card. Leave it at 0 if you do not have that problem.

### Super-resolution

When the script asks: **"Select your preferred super-resolution"**

This is a wide virtual width, in pixels. Switchres uses it so games can share modes instead of switching resolution as often.

| Choice | Width |
|--------|-------|
| **1920** | The Intel default |
| **2560** | The AMD and ATI default. Press **ENTER** to keep the default for your card |
| **3840** | The NVIDIA default |
| **CUSTOM** | Your own width, in pixels |

There is no separate MAME dotclock or MAME super-resolution question in this version. MAME uses the same values.

---

## Step 11: USB polling

When the script asks: **"Select your USB polling rate option"**

### What This Means

This changes how often the system reads USB controllers and encoders. Faster polling can make controls feel quicker. It can also use more CPU or misbehave with some devices.

| Choice | What it means |
|--------|----------------|
| **1 Activate (reduce input lag)** | Turn fast polling on |
| **2 Keep default**, or **ENTER** | Leave Batocera's normal polling |

Keep the default unless you have a reason to lower controller latency and you can test that the controllers still behave.

---

## Step 12: USB arcade encoders

When the script asks you to **select your USB arcade encoder(s)**.

### What This Means

Some USB encoder boards need a layout chosen here. You can pick more than one by typing the numbers with spaces or commas, for example `1 2 3`.

| Choice | What it means |
|--------|----------------|
| **ENTER**, or **0** | You have no encoder, or you want Batocera to handle it. This is the recommended answer |
| **One or more numbers** | Install the layout for those encoder names |

The script says to press **0** or **ENTER** unless you know you need one of the named layouts.

---

## Step 13: GunCon2 calibration resolution

When the script asks: **"Configure the resolution for calibrating your GunCon2 lightgun"** and then **"Make your choice"**.

### What This Means

This resolution is used only to calibrate a GunCon2 light gun. It does not change the boot resolution from Step 6.

| Choice | What it means |
|--------|----------------|
| **1 NO**, or **ENTER** | Use 320×240 at 60 Hz. This is the recommended calibration |
| **2 YES** | Type your own width, height, and refresh rate |

320×240 at 60 Hz is the accurate choice for AMD, ATI, and NVIDIA Maxwell or newer. An older NVIDIA card that needed a 25 MHz dotclock may need 640×480 at 60 Hz instead. Pick **YES** only to try that.

After the install, the calibration script is available at `/userdata/system/scripts/1_GunCon2.sh`.

---

## Step 14: EmulationStation menu position

This question appears only when a saved menu position is not centered. One of the four offsets has to be something other than zero.

The script shows:

- Horizontal position (`screenoffset_x`)
- Vertical position (`screenoffset_y`)
- Horizontal size (`screensizeoffset_x`)
- Vertical size (`screensizeoffset_y`)

Then it asks:

- **1  Keep this menu position**
- **2  Reset the menu position**

### What This Means

These numbers are how far the EmulationStation menu was moved and resized on this tube. Keeping them leaves that adjustment. Resetting them puts the menu back to the center, and the four values become 0.

### How to Choose

Pick **1** if you already lined the menu up on this CRT. Pick **2** if you want the menu back at the default position. If the menu was never moved, the script does not ask.

---

## Step 15: Review, then confirm, change, or cancel

When the script shows **"Review the CRT install"**.

### What This Means

This screen repeats the answers: card, driver, output, monitor profile, geometry, dotclock, super-resolution, boot resolution, rotation, EmulationStation orientation, whether you opened advanced settings, USB polling, encoders, and the GunCon2 calibration. The menu-position question in Step 14 is asked from this screen when it applies.

Nothing is written to the boot partition until you confirm.

| Choice | What it means |
|--------|----------------|
| **1 Confirm and save** | Write the boot entry, system files, and overlay, using the answers on this screen |
| **2 Change answers** | Discard the unconfirmed files and ask the questions again, starting from the graphics card |
| **3 Cancel** | Stop. The boot partition is not changed |

On a normal install, confirm reboots the machine into CRT mode. On a CRT dual-boot run, confirm saves the CRT overlay and then shuts the machine down. You power it on to boot CRT mode. The screen tells you which of those two will happen.

> [!TIP]
> Read the output name and the boot resolution on this screen before you press 1. Those are the two answers that most often send the picture to the wrong connector or the wrong size.

---

## After you confirm

1. EmulationStation should come up on the CRT at the resolution you picked.
2. The menu should be readable.
3. Open **Main Menu**, then **System Settings**, then **Hardware**, and check that **Video Output** and **Video Mode** match what you confirmed.

If the screen is black, the usual cause is the connector from Step 3 or a boot resolution the tube cannot display. Run the script again and change that answer. Cancel on the review screen if you are not ready to write the boot files.

---

## Running the script again

```bash
/userdata/system/Batocera-CRT-Script/Batocera_ALLINONE/./Batocera-CRT-Script-v44.sh
```

You can change any answer. The new answers are written only when you confirm again.

---

## Question list

1. Press **ENTER** to accept the welcome
2. **Graphics card**, when more than one card is present. NVIDIA then asks for the driver and, for the proprietary driver, the version
3. **CRT output** number. **R** rescans
4. **Keep this geometry** or **pick a new monitor profile**, only when the saved monitor is `custom`
5. **Monitor type**, unless you kept the custom geometry
6. **EDID resolution** for boot and EmulationStation
7. **Physical rotation**: None, Clockwise, or Counter-Clockwise
8. **EmulationStation orientation**: NORMAL, TATE90, INVERTED, or TATE270
9. **Advanced configuration**: YES, or NO / ENTER
10. **Dotclock** and **super-resolution**, only after YES
11. **USB polling**: activate, or keep the default
12. **USB arcade encoders**, or ENTER to skip
13. **GunCon2 calibration**: default 320×240 @ 60 Hz, or a custom size
14. **Menu position**: keep or reset, only when a saved position is not centered
15. **Confirm and save**, **Change answers**, or **Cancel**

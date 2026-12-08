# What Each Script Step Means

Read this while the script is asking its questions. **Nothing is saved until the last one, Confirm and save.**

> [!NOTE]
> **Zen3 dual-boot:** the first run is Phase 1 and asks different questions ([Dual-Boot Installation](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))). These questions are for Phase 2.

## Before the questions

- **First install:** the script saves copies of your original boot files and says where. Press **ENTER**.
- **Running it again:** see [Running the script again](#running-the-script-again).
- Some screens in between only show information. Press **ENTER** to move on.

## Short answers

| Step | The script asks | Pick |
|---|---|---|
| [1](#step-1-accept-the-welcome) | Welcome screens | Press **ENTER** twice. |
| [2](#step-2-select-your-graphics-card) | Which graphics card | The card your CRT is plugged into. NVIDIA: **Nvidia_Drivers**, then **true**. Not asked if you have only one card. An R9 380 may reboot once. |
| [3](#step-3-select-your-crt-output-port) | Which output for the CRT | The port your CRT uses: `VGA-1`, `DVI-I-1` or `DP-1` (with a DAC). Missing? Press **R**. |
| [4](#step-4-keep-your-geometry-or-pick-a-new-monitor) | Keep your geometry? | **1** if your picture was already adjusted and looks right. Only asked for a `custom` monitor. |
| [5](#step-5-select-your-monitor-profile) | Which monitor type | A normal CRT TV: **`arcade_15`**. Your exact model if it is listed. A PC CRT: a `vesa_` profile. |
| [6](#step-6-select-the-boot-resolution) | Boot resolution | The **640x480** line. It may read `@30` or `@60`. |
| [7](#step-7-select-the-physical-rotation) | Is the screen rotated | **ENTER** (None), unless you physically turned the CRT. |
| [8](#step-8-select-the-emulationstation-orientation) | EmulationStation orientation | **ENTER** (NORMAL), unless you turned the CRT. |
| [9](#step-9-usb-polling) | USB polling | **ENTER** to keep the default. |
| [10](#step-10-usb-arcade-encoders) | USB arcade encoders | **ENTER**, unless you know you need one. |
| [11](#step-11-guncon2-calibration-resolution) | GunCon2 resolution | **ENTER** to keep 320x240. |
| [12](#step-12-emulationstation-menu-position) | Keep the menu position | **1** if you already centred the menu. Only asked if it was moved. |
| [13](#step-13-review-then-confirm-change-or-cancel) | Review | Check the output and resolution, then **1 Confirm and save**. |

---

## Step 1: Accept the welcome

When the script asks you to **press ENTER**.

**Pick:** Press **ENTER** twice.

<details>
<summary>More about this step</summary>

**What This Means**

The first screens are the dedication and the welcome. They name the Batocera version, the people who work on the script, and two warnings:

- AMD Sea Islands cards do not do interlace on the `amdgpu` driver. Those cards use `radeon`.
- A 240p boot resolution is not supported. EmulationStation themes do not render correctly at 240p. Games can still switch to 240p after they launch.

**How to Choose**

Press **ENTER** to leave the dedication, then press **ENTER** again to accept the terms and start. There is no other choice on these screens.

</details>

---

## Step 2: Select your graphics card

When the script asks: **"Make your choice for graphic card"**

**Pick:** The card your CRT is plugged into. NVIDIA: **Nvidia_Drivers**, then **true**. Not asked if you have only one card. An R9 380 may reboot once: run the script again after it.

<details>
<summary>More about this step</summary>

**What This Means**

The script lists the graphics devices it found. The number you pick is the card that will drive the CRT.

If the machine has only one graphics device, the script selects it and does not ask.

**How to Choose**

Pick the card that the CRT cable is plugged into. On a machine with both a built-in AMD graphics chip and a separate card, pick the one the CRT is actually using.

**If the card is NVIDIA**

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

**If the card is an ATI R9 380 or 380X**

The script may tell you the card is not ready for 15 kHz and ask you to press **ENTER** so it can add `amdgpu.dc=0` to the boot file. It then asks you to press **ENTER** to reboot. After that reboot, start the script again. If the card is already ready, it only asks you to press **ENTER** to continue.

</details>

---

## Step 3: Select your CRT output port

When the script asks: **"Enter the number of the output you like to use for CRT output"**

**Pick:** The port your CRT uses: `VGA-1`, `DVI-I-1` or `DP-1` (with a DAC). Missing? Press **R**.

<details>
<summary>More about this step</summary>

**What This Means**

The card has more than one video connector. The script scans them and shows a numbered list. You pick the connector the CRT is plugged into, or the connector you will move the CRT to after installation.

Press **R** if the connector you need is missing. That runs one rescan.

**Common Output Names**

| Output Type | Example Names | Notes |
|-------------|---------------|-------|
| **VGA (D-Sub)** | `VGA-1`, `VGA-2` | Analog. This is the direct CRT connection |
| **DVI-I** | `DVI-I-1` | Has analog pins, so it can drive a CRT. `DVI-D` is digital only |
| **DisplayPort** | `DP-1`, `DP-2` | Needs a DisplayPort-to-VGA adapter for a CRT. `eDP-1` is a built-in laptop panel |
| **HDMI** | `HDMI-1`, `HDMI-2` | Digital only. It is not a direct CRT connection |

**How to Choose**

1. **The CRT is already plugged in.** Pick the connector that cable uses.
2. **You are reading the menu on a temporary HDMI or DVI-D screen.** Pick the connector the CRT will use, not the temporary screen.
3. **You are not sure which name is which.** Follow the cable from the back of the card.
4. **The connector is not in the list.** Press **R** once.

> [!TIP]
> You can run the script again later and pick a different connector. The monitor file for that connector is written only after you confirm at the end.

</details>

---

## Step 4: Keep your geometry, or pick a new monitor

**Pick:** **1** if your picture was already adjusted and looks right. Only asked for a `custom` monitor.

<details>
<summary>More about this step</summary>

This question appears only when the current Switchres monitor line is `custom`.

When the script says a custom monitor profile is already saved, it asks:

- **1  Keep this geometry**
- **2  Pick a new monitor profile**

**What This Means**

`custom` means Switchres is using timing ranges that were adjusted for this tube. Those ranges are the geometry: the size and position of the picture. Keeping them leaves that work in place. The script still applies the boot resolution you choose in this run.

**How to Choose**

Pick **1** if this CRT was already adjusted and the picture size and position are right.

Pick **2** if you want to start from a named monitor profile. The next question is that list. Choosing 2 does not delete the custom file until you confirm the whole install at the end.

If the monitor line is not `custom`, the script skips this question and goes straight to the profile list.

</details>

---

## Step 5: Select your monitor profile

When the script asks: **"Make your choice for monitor type"**

**Pick:** A normal CRT TV: **`arcade_15`**. Your exact model if it is listed. A PC CRT: a `vesa_` profile.

<details>
<summary>More about this step</summary>

This question is skipped when you chose **Keep this geometry**.

**What This Means**

A monitor profile is a set of timings for a kind of CRT. The script uses it to decide which boot resolutions are safe to offer next.

**Monitor Profile Categories**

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

**How to Choose**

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

**Profile Descriptions**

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

**What Happens After Selection**

The script loads that profile's timings and builds the boot-resolution list for the next question. A different profile can show a different list.

</details>

---

## Step 6: Select the boot resolution

When the script asks: **"Make your choice for the EDID Resolution"**

**Pick:** The **640x480** line. It may read `@30` or `@60`.

<details>
<summary>More about this step</summary>

**What This Means**

This is the resolution used to boot and to draw EmulationStation. It is a numbered list. You cannot type your own resolution. Lines marked disabled cannot be selected.

The form is **`WIDTHxHEIGHT@REFRESH Hz`**. `640x480@60Hz` is 640 pixels across, 480 down, redrawn 60 times a second.

**Common choices**

The list depends on your monitor profile, so the same resolution can show a different number after the `@`.

| You may see | What it is |
|-----------|---------|
| `640x480@30` or `640x480@60` | The usual choice. On profiles such as `arcade_15` and `generic_15` it reads `@30`, which is normal 480i |
| `768x576@25` or `768x576@50` | A PAL-style tube, or a larger menu |
| `800x600@60` | A 31 kHz PC CRT, when offered |

With the NOUVEAU driver the widths read `1280` instead, for example `1280x480@30`.

**How to Choose**

Start with the **640x480** line. Use **768x576** when the tube is PAL or you want a larger menu.

> [!IMPORTANT]
> **240p cannot be selected as the boot or EmulationStation resolution.** The script disables those lines. Themes do not render correctly at 240p. Switchres can still switch a game to 240p after launch.

</details>

---

## Step 7: Select the physical rotation

When the script asks: **"Make your choice for the sens of your rotation screen"**

**Pick:** **ENTER** (None), unless you physically turned the CRT.

<details>
<summary>More about this step</summary>

**What This Means**

This is how the tube is sitting on the desk or in the cabinet, not how a single game is drawn.

| Option | The tube is |
|--------|-------------|
| **None** | Wider than it is tall. This is the normal horizontal setup |
| **Clockwise** | Turned 90 degrees clockwise, so it is taller than it is wide |
| **Counter-Clockwise** | Turned 90 degrees the other way |

**How to Choose**

Choose **None** unless you have physically turned the tube. If you have turned it, pick the direction that matches the turn. If the picture is sideways after boot, run the script again and pick the other direction.

GroovyMAME can rotate a vertical game on its own. Other emulators are less consistent. The script prints that detail above the question.

</details>

---

## Step 8: Select the EmulationStation orientation

When the script asks: **"Select your EmulationStation orientation"**

**Pick:** **ENTER** (NORMAL), unless you turned the CRT.

<details>
<summary>More about this step</summary>

**What This Means**

This is how the EmulationStation menu is drawn on that tube. The script shows four positions, measured from a horizontal monitor:

| Choice | What you see | Degrees |
|--------|----------------|---------|
| **NORMAL** | Horizontal, upright | 0 |
| **TATE90** | Vertical, turned counter-clockwise | 90 |
| **INVERTED** | Horizontal, upside down | 180 |
| **TATE270** | Vertical, turned clockwise | 270 |

**How to Choose**

For a normal horizontal tube, pick **NORMAL**.

For a tube turned on its side, pick the vertical entry that matches Step 7. **Counter-Clockwise** matches **TATE90**. **Clockwise** matches **TATE270**.

</details>

---

## Step 9: USB polling

When the script asks: **"Select your USB polling rate option"**

**Pick:** **ENTER** to keep the default.

<details>
<summary>More about this step</summary>

**What This Means**

This changes how often the system reads USB controllers and encoders. Faster polling can make controls feel quicker. It can also use more CPU or misbehave with some devices.

| Choice | What it means |
|--------|----------------|
| **1 Activate (reduce input lag)** | Turn fast polling on |
| **2 Keep default**, or **ENTER** | Leave Batocera's normal polling |

Keep the default unless you have a reason to lower controller latency and you can test that the controllers still behave.

</details>

---

## Step 10: USB arcade encoders

When the script asks you to **select your USB arcade encoder(s)**.

**Pick:** **ENTER**, unless you know you need one.

<details>
<summary>More about this step</summary>

**What This Means**

Some USB encoder boards need a layout chosen here. You can pick more than one by typing the numbers with spaces or commas, for example `1 2 3`.

| Choice | What it means |
|--------|----------------|
| **ENTER**, or **0** | You have no encoder, or you want Batocera to handle it. This is the recommended answer |
| **One or more numbers** | Install the layout for those encoder names |

The script says to press **0** or **ENTER** unless you know you need one of the named layouts.

</details>

---

## Step 11: GunCon2 calibration resolution

When the script asks: **"Configure the resolution for calibrating your GunCon2 lightgun"** and then **"Make your choice"**.

**Pick:** **ENTER** to keep 320x240.

<details>
<summary>More about this step</summary>

**What This Means**

This resolution is used only to calibrate a GunCon2 light gun. It does not change the boot resolution from Step 6.

| Choice | What it means |
|--------|----------------|
| **1 NO**, or **ENTER** | Use 320×240 at 60 Hz. This is the recommended calibration |
| **2 YES** | Type your own width, height, and refresh rate |

320×240 at 60 Hz is the accurate choice for AMD, ATI, and NVIDIA Maxwell or newer. An older NVIDIA card that needed a 25 MHz dotclock may need 640×480 at 60 Hz instead. Pick **YES** only to try that.

After the install, the calibration script is available at `/userdata/system/scripts/1_GunCon2.sh`.

</details>

---

## Step 12: EmulationStation menu position

**Pick:** **1** if you already centred the menu. Only asked if it was moved.

<details>
<summary>More about this step</summary>

This question appears only when a saved menu position is not centered. One of the four offsets has to be something other than zero.

The script shows:

- Horizontal position (`screenoffset_x`)
- Vertical position (`screenoffset_y`)
- Horizontal size (`screensizeoffset_x`)
- Vertical size (`screensizeoffset_y`)

Then it asks:

- **1  Keep this menu position**
- **2  Reset the menu position**

**What This Means**

These numbers are how far the EmulationStation menu was moved and resized on this tube. Keeping them leaves that adjustment. Resetting them puts the menu back to the center, and the four values become 0.

**How to Choose**

Pick **1** if you already lined the menu up on this CRT. Pick **2** if you want the menu back at the default position. If the menu was never moved, the script does not ask.

</details>

---

## Step 13: Review, then confirm, change, or cancel

When the script shows **"Review the CRT install"**.

**Pick:** Check the output and resolution, then **1 Confirm and save**.

<details>
<summary>More about this step</summary>

**What This Means**

This screen repeats the answers: card, driver, output, monitor profile, geometry when you kept it, boot resolution, rotation, EmulationStation orientation, USB polling, USB encoders, and the GunCon2 calibration. The menu-position question in Step 12 is asked from this screen when it applies.

Nothing is written to the boot partition until you confirm.

| Choice | What it means |
|--------|----------------|
| **1 Confirm and save** | Write the boot entry, system files, and overlay, using the answers on this screen |
| **2 Change answers** | Discard the unconfirmed files and ask the questions again, starting from the graphics card |
| **3 Cancel** | Stop. The boot partition is not changed |

On a normal install, confirm reboots the machine into CRT mode. On a CRT dual-boot run, confirm saves the CRT overlay and then shuts the machine down. You power it on to boot CRT mode. The screen tells you which of those two will happen.

> [!TIP]
> Read the output name and the boot resolution on this screen before you press 1. Those are the two answers that most often send the picture to the wrong connector or the wrong size.

</details>

---

## After you confirm

EmulationStation should come up on your CRT. Under **Main Menu > System Settings > Hardware**, **Video Output** and **Video Mode** should match what you confirmed.

**Black screen?** Usually the wrong port (Step 3) or a resolution the CRT cannot show (Step 6). Run the script again and change that answer.

## Running the script again

```bash
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
```

It shows **A previous installation was found**. Press **Enter** to run the installer again. The other choices are on [Backup and Restore](Backup-and-Restore-to-Factory-HD-Mode).

After that it **reboots once** to clear the old screen setup. When it is back, run the same command, press **Enter** again, and the questions start.

<details>
<summary>Why it never asks about dotclock or super-resolution</summary>

The installer does not ask about these two settings.

- **Minimum dotclock** is set automatically from your graphics card and output. You do not choose it, and the review screen does not show it.
- **Super-resolution** is not set for the whole system. Set it per emulator, where a game or core needs it.

</details>

## Related pages

- [Quick Start](Home)
- [Troubleshooting FAQ](Troubleshooting-FAQ)

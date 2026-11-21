> New here? Start with the [Quick Start](Home) before continuing.

> [!IMPORTANT]
> **Use this guide only if you need the Zen3 image.**
>
> Zen3 Dual-Boot exists so you can run **Zen3 Wayland on an HD monitor** (or Steam Deck built-in display) **and X11 on a CRT**, and switch between them with the **[HD/CRT Mode Switcher](HD-CRT-Mode-Switcher)** app.
> 
> If you **DO NOT** plan on switching between HD/Handheld and CRT monitors using the Mode Switcher ONLY a CRT, then Zen3 Dual-Boot is a waste of time and you should follow [X11 Exclusive Installation](X11-Exclusive-Installation) instead
>
> ***The HD/CRT Mode Switcher is also available on X11 Exclusive Installation. Dual-Boot is **not** required.***

> [!CAUTION]
> **Leave the second output unplugged until Step 2 and the Steam Deck commands in Step 3 are finished.** That means EmulationStation **Multiscreen** and **Video Output** are both updated, and on a Steam Deck the commands below have been run and EmulationStation has come back. Plugging the CRT in before that turns the HD screen off.

## Dual-Boot Hardware Requirements

### PC Requirements

Same as standard installation. See [Batocera CRT Script Installation Guide](Batocera-CRT-Script-Installation-Guide-%E2%80%90-Wired-Or-Wireless-Connection).

### Handheld/Portable Device Requirements

For handheld devices like **Steam Deck**, **ROG Ally**, and other portable systems with USB-C and DisplayPort Alt Mode support:

You will need adapter(s) to connect your handheld device's USB-C output to your CRT. DisplayPort Alt Mode support is required.

> **For complete adapter chain details, compatibility lists, and device-specific information, see [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support)**

Key points:
- Most modern handheld devices support **DisplayPort Alt Mode over USB-C**
- A multi-step adapter chain is required (USB-C → DisplayPort → VGA → CRT)
- On Steam Deck, `DP-1` only appears in the output list when a display is plugged into the USB-C port

---

See the [pre-installation checklist](Batocera-CRT-Script-Installation-Guide-%E2%80%90-Wired-Or-Wireless-Connection#pre-installation-checklist) on the main installation guide, plus:

- [ ] HD monitor or handheld built-in display for Zen3 Wayland
- [ ] CRT with the adapter chain from [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support) if applicable

---

## Step 1: Flash Batocera v44

1. Download the Wayland image that matches the machine from [batocera.org/download](https://batocera.org/download):
    - **Steam Deck LCD**
    - **Steam Deck OLED**
    - **x86-64-v3+: Desktop PC, Laptop** for a desktop or laptop that should boot Wayland on the HD monitor

2. Flash the **Zen3 image** using [BalenaEtcher](https://etcher.balena.io/) or similar

3. Install the drive into your device

4. **Leave the second output unplugged before you power on, and leave it unplugged through Step 2.** On a Steam Deck it stays unplugged until the commands in Step 3 have run and EmulationStation is back. Plugging it in earlier turns the HD screen off.

> [!TIP]
> **Steam Deck Users:** You may need to go into the [Steam Deck BIOS](https://www.youtube.com/watch?v=0GNr6kEI7zM&t=328s) to boot Batocera from your drive.

---

## Step 2: Disable Black-Out Screen

The second output stays unplugged for this whole step. The Zen3 image is still on the built-in or HD screen.

1. Once Batocera has fully booted and you see the **Emulation Station** main page, press **START** to go into **Main Menu**
   - For a PC, go to **SYSTEM SETTINGS > MULTISCREENS > BACKGLASS > VIDEO OUTPUT** and assign it to **NONE**
   - Exit all the way back to the **Emulation Station** main page. That is what saves the change. Do not set **VIDEO OUTPUT** in this same trip.

2. From the main page, go back into **SYSTEM SETTINGS > VIDEO OUTPUT** and assign it to your **HD Output**
   - For Steam Deck users, this is **eDP-1** (the built-in display)
   - You will see the screen blink and come back

3. Exit back to the **Emulation Station** main page

> [!CAUTION]
> **Do not plug in the second output yet.** Multiscreen and Video Output are only half of this. On a Steam Deck, Step 3 runs two commands in the same SSH session as the installer. The second output stays unplugged until those commands have run and EmulationStation has come back.

---

## Step 3: Install Batocera-CRT-Script

### Option A: Installation via SSH (Recommended)

1. SSH into your Batocera system. The second output is still unplugged.
   ```bash
   ssh root@batocera.local
   ```
   (Default password: `linux`)

2. On a Steam Deck, run this before the installer. Setting **VIDEO OUTPUT** to **eDP-1** does not do it. v44 still treats the built-in panel as a handheld screen, and that panel turns off when the CRT adapter connects. There is no menu for this. The LCD Deck (`Jupiter`) and the OLED Deck (`Galileo`) both use `eDP-1`.

   ```bash
   batocera-settings-set display.handheld.eDP-1 0
   batocera-es-swissknife --restart
   ```

   Wait until EmulationStation is back on the built-in screen. **Now** you can plug in the second output. A PC can plug it in once Step 2 is done. Do not plug it in before that.

3. Install the CRT Script. Copy this into the SSH session. The second output is still unplugged.

   > [!CAUTION]
   > **Beta testing only.** This installs the `feat/v44-install-review` branch. It is not the release on `main`.

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/install-feat-v44-install-review.sh | sed 's/\r$//')
   ```

   This downloads that branch, extracts it, and runs `Batocera-CRT-Script-v44.sh`.

   > [!CAUTION]
   > **Use this `curl` command only once (Phase 1, Wayland / HD).** It replaces the entire `/userdata/system/Batocera-CRT-Script` folder.
   >
   > **Do not run it again after Phase 1.** Phase 1 also deploys `batocera-save-crt-overlay`, which lives in that folder. A second `curl` install deletes that file and Phase 2 can fail at overlay save.
   >
   > For **Phase 2 (X11)**, always start the installer manually (see Step 5). Do not use `curl`, and do not use the wiki `main` one-liner.

4. The script will detect that your system is **Zen3 Wayland** and present two options:

   **OPTION A - Let this script download the x86_64 X11 image**
   - The script will download x86_64 X11 directly from Batocera Linux
   - [![Download Video Demo](https://img.youtube.com/vi/9RbhngYhCk0/0.jpg)](https://youtu.be/9RbhngYhCk0)

   **OPTION B - Transfer the x86_64 X11 image yourself**
   - Download both files from [Batocera Linux](https://batocera.org/download):
     - **x86-64-v1+: Old Desktop/Laptop** (download & md5). That is the X11 image. Do not download **x86-64-v3+: Desktop PC, Laptop**.
       - `batocera-x86_64-44-*.img.gz`
       - `batocera-x86_64-44-*.img.gz.md5`
   - Transfer both files to `/userdata` on your Batocera device
   - The script will verify the MD5 checksum and then extract the image for dual-boot
   - [![Install Video Demo](https://img.youtube.com/vi/wBMKV1cuVOY/0.jpg)](https://youtu.be/wBMKV1cuVOY)

### Option B: Manual CRT Script Transfer (Alternative to SSH)

If you prefer to manually transfer the CRT Script files instead of using SSH:

1. Download the beta branch zip, [feat/v44-install-review.zip](https://github.com/net-terminal-gene/Batocera-CRT-Script/archive/refs/heads/feat/v44-install-review.zip), and take the `userdata/system/Batocera-CRT-Script` folder out of `Batocera-CRT-Script-feat-v44-install-review`

2. Access Batocera over your network via SMB:
   [📎 Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s%5B%5D=transfer#add_games_bios_files_to_batocera)

3. Drag and drop the `Batocera-CRT-Script` folder into `/userdata/system`

4. SSH in and run the script. The second output is still unplugged. On a Steam Deck, run the Step 3 commands first and wait until EmulationStation is back. Then plug in the second output and run:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```

**Note:** The dual-boot process will still use OPTION A or OPTION B (from Step 3 above) to obtain the x86_64 X11 image and MD5 file. This manual transfer is only for the CRT Script itself.

---

## Step 4: PHASE 1 — Zen3 Wayland + X11 Extract

The script will now extract the x86_64 X11 boot configuration. Follow the onscreen prompts:

1. If you chose **OPTION A**, the script will download and validate the x86_64 X11 image
   - It will run an MD5 check to ensure you have a supported version
   - Unsupported images will be rejected and the script will exit

2. The script will begin extracting X11 boot files to `/boot/crt/`
   - **This may take 1-2 minutes—be patient**

3. After extraction, you'll be asked if you want to **keep or delete** the downloaded image to save storage space

4. You will be prompted that a **shutdown is required**
   - Shutting down may take up to 30 seconds (Steam Deck shutdown is slower, this is normal)
   - Wait until the fan is completely off and the screen is black

---

## Step 5: PHASE 2 — Install Batocera-CRT-Script for X11 CRT Mode

After shutdown, power on your device. It will now boot in **X11 mode**. Follow these steps:

> [!IMPORTANT]
> **Phase 2: manual installer only. No `curl`.**
>
> Do **not** run the beta bootstrap `curl` again (`install-feat-v44-install-review.sh` or the wiki `bit.ly` / Pastebin install). Those commands wipe and replace the CRT Script tree and remove the Phase 1 overlay helper unless you use a branch that explicitly preserves it.
>
> SSH in and run **`Batocera-CRT-Script-v44.sh` directly** from the folder already on the device.

1. SSH back into your Batocera system:
   ```bash
   ssh root@batocera.local
   ```

2. Run the CRT Script again (**manual path only**):
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```

   If the installer says **"A backup was found"**, press **Enter** or **1** to continue (not **2** Restore) unless you want to undo the CRT Script install.

> [!IMPORTANT]
> 3. Follow the onscreen instructions for configuring your CRT output: See [How to CRT Script Configuration](How-to-CRT-Script-Configuration)

4. You will be prompted that a **shutdown is required**
   - Again, shutting down may take up to 30 seconds for handheld devices

5. After shutdown, power on your device
   - Wait 1 minute for the system to fully initialize
   - Then turn on your CRT Monitor

6. You should now see **Emulation Station** on your CRT

> **Verify the configuration:** Go to **MAIN MENU > SYSTEM SETTINGS**. You should see that **VIDEO OUTPUT** and **VIDEO MODE** are already set.

---

## Handheld Device Output Names

- **eDP-1** = Handheld built-in screen (HD Mode / Zen3 Wayland)
- **DP-1** = USB-C DisplayPort output (CRT Mode / X11)

> For complete handheld device information, output names, and troubleshooting, see [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support)

---

## Summary: Dual-Boot at a Glance

1. Flash Zen3 image and power on with the second output unplugged
2. On a PC, set **MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE**, exit all the way to the EmulationStation main screen so it saves, then set **VIDEO OUTPUT** to the HD output (**eDP-1** on a Steam Deck)
3. Keep the second output unplugged. On a Steam Deck, SSH in, run `batocera-settings-set display.handheld.eDP-1 0`, and restart EmulationStation
4. Plug in the second output only after Step 2 and those commands are done and EmulationStation is back
5. Run the CRT Script in that same SSH session
6. Choose Option A (download) or Option B (transfer) for x86_64 X11 extraction
7. Let script extract X11 boot files to `/boot/crt/` and shutdown (Phase 1)
8. Power back on in X11 mode, run CRT Script again (**manual `cd` + `./Batocera-CRT-Script-v44.sh` only; no `curl`**)
9. Select CRT output (DP-1 for Steam Deck) and configuration profile (Phase 2)
10. Reboot when script completes
11. Verify VIDEO OUTPUT & VIDEO MODE are set
12. Emulation Station should appear on your CRT

---

## Troubleshooting

### Black Screen on HD Display After Plugging in CRT

The second output was plugged in too early. Unplug it. On a PC, set **MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE**, exit all the way to the EmulationStation main screen so it saves, then set **VIDEO OUTPUT** to the HD output (**eDP-1** on a Steam Deck). On a Steam Deck, also run `batocera-settings-set display.handheld.eDP-1 0` and restart EmulationStation. Plug the second output back in only after EmulationStation is back. Video Output alone does not keep the built-in screen on.

### Stuck in Black Screen (Handheld, CRT Mode, No CRT Connected)

1. The built-in display will appear black (CRT timings don't work on LCD)
2. SSH in and manually edit the boot configuration, or use USB recovery
3. See [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support) for device-specific troubleshooting

### DP-1 Not Listed During Script

On Steam Deck and similar handhelds, `DP-1` only appears when a display is plugged into the USB-C port. Connect your adapter chain before running the script in Phase 2.

### Phase 2 Stops at "CRT overlay saver missing" or Overlay Save Failed

You likely ran the **`curl` install a second time** after Phase 1. Use Step 5 (manual installer only). Refresh the script tree only if needed (beta bootstrap with overlay preserve, or re-copy the zip), then run `./Batocera-CRT-Script-v44.sh` again and complete Confirm through power-off.

---

Return to: [Batocera CRT Script Installation Guide](Batocera-CRT-Script-Installation-Guide-%E2%80%90-Wired-Or-Wireless-Connection)

---

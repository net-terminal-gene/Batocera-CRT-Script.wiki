> **Not read the [Quick Start](Home) yet? Go there first.** It covers backing up from v43.1, GPU support, cables, which image to download, display setup, SSH, the install command and the questions. This page only adds what is specific to Zen3 Dual-Boot.

> [!IMPORTANT]
> **Use this guide only if you need the Zen3 image.**
>
> Zen3 Dual-Boot exists so you can run **Zen3 Wayland on an HD monitor** (or Steam Deck built-in display) **and X11 on a CRT**, and switch between them with the **[HD/CRT Mode Switcher](HD-CRT-Mode-Switcher)** app.
>
> If you only use a CRT, follow [X11 Exclusive Installation](X11-Exclusive-Installation) instead.
>
> ***The HD/CRT Mode Switcher also works on X11 Exclusive Installation. Dual-Boot is **not** required.***

## Before you start

> [!CAUTION]
> **Keep the CRT output unplugged** until you have finished the display setup in [Quick Start step 5](Home#5-turn-the-pc-on), including the two Steam Deck commands there. Plugging it in earlier turns the HD screen off.

- **Handhelds** (Steam Deck, ROG Ally and others) need USB-C with DisplayPort Alt Mode and an adapter chain: [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support). `DP-1` only appears in the output list when a display is plugged into the USB-C port.
- **Steam Deck:** you may need the [Steam Deck BIOS](https://www.youtube.com/watch?v=0GNr6kEI7zM&t=328s) to boot Batocera from your drive.

Now follow [Quick Start](Home#4-which-batocera-image-to-download) steps 4 to 7. The install command there starts Phase 1.

### Installing without the curl command

1. Download the beta branch zip, [feat/v44-install-review.zip](https://github.com/net-terminal-gene/Batocera-CRT-Script/archive/refs/heads/feat/v44-install-review.zip), and take the `userdata/system/Batocera-CRT-Script` folder out of it
2. Copy the `Batocera-CRT-Script` folder into `/userdata/system` over the network: [Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s%5B%5D=transfer#add_games_bios_files_to_batocera)
3. SSH in and run:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```

---

## Phase 1: Zen3 Wayland (HD screen)

The script detects **Zen3 Wayland** and asks where to get the X11 image:

**OPTION A - Let this script download the x86_64 X11 image**
- The script will download x86_64 X11 directly from Batocera Linux
- [![Download Video Demo](https://img.youtube.com/vi/9RbhngYhCk0/0.jpg)](https://youtu.be/9RbhngYhCk0)

**OPTION B - Transfer the x86_64 X11 image yourself**
- Download both files from [Batocera Linux](https://batocera.org/download):
  - **PC Older** (x86_64 image, X11 session; download & md5). That is the X11 image. Do not download **PC Recent**.
    - `batocera-x86_64-44-*.img.gz`
    - `batocera-x86_64-44-*.img.gz.md5`
- Transfer both files to `/userdata` on your Batocera device
- The script will verify the MD5 checksum and then extract the image for dual-boot
- [![Install Video Demo](https://img.youtube.com/vi/wBMKV1cuVOY/0.jpg)](https://youtu.be/wBMKV1cuVOY)

Then:

1. The script checks the image with MD5. Unsupported images are rejected and the script exits
2. It extracts the X11 boot files to `/boot/crt/`. **This takes 1 to 2 minutes**
3. It asks whether to **keep or delete** the downloaded image
4. It asks you to **shut down**. Handhelds can take up to 30 seconds. Wait until the fan is off and the screen is black

---

## Phase 2: X11 (CRT)

Power the device on. It now boots in **X11**.

> [!IMPORTANT]
> **Do not run the `curl` command again for Phase 2.** Run the script that is already on the device.

1. SSH back in and run:
   ```bash
   ssh root@batocera.local
   ```
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```
   If it says **A previous installation was found**, press **Enter** to continue.

2. Answer the questions: [How to CRT Script Configuration](How-to-CRT-Script-Configuration)
3. It asks you to **shut down**
4. Power on, wait one minute, then turn on your CRT
5. **EmulationStation** appears on your CRT. Under **MAIN MENU > SYSTEM SETTINGS**, **VIDEO OUTPUT** and **VIDEO MODE** are already set

---

## Handheld output names

- **eDP-1** = built-in screen (HD Mode / Zen3 Wayland)
- **DP-1** = USB-C DisplayPort output (CRT Mode / X11)

---

## Troubleshooting

### Black screen on the HD display after plugging in the CRT

The CRT output was plugged in too early. Unplug it, redo the display setup in [Quick Start step 5](Home#5-turn-the-pc-on) (including the Steam Deck commands), and plug it back in only after EmulationStation is back.

### The script says Phase 2 is waiting, but this is the HD boot

Reboot, pick **Batocera CRT (X11)** in the boot menu, then run the script again.

### Stuck on a black screen (handheld, CRT Mode, no CRT connected)

1. The built-in display stays black (CRT timings do not work on the LCD)
2. SSH in and edit the boot configuration, or use USB recovery
3. See [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support)

### DP-1 not listed during the script

On Steam Deck and similar handhelds, `DP-1` only appears when a display is plugged into the USB-C port. Connect your adapter chain before running Phase 2.

### Phase 2 stops at "CRT overlay saver missing" or the overlay save fails

Copy the script folder onto the device again (see **Installing without the curl command**), then run the script and complete Phase 2.

---

Return to: [Quick Start](Home)

> New here? Start with the [Quick Start](Home) before continuing.

> [!IMPORTANT]
> **This guide is for the standard x86_64 Batocera v44 image.**
>
> Use [Dual-Boot Installation](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)) **only** if you need the **Zen3 Wayland** image for an HD monitor (e.g. Steam Deck built-in display or supported PC Monitor Combo) **and** you plan to use the [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) to switch between HD and CRT. Otherwise, stay on this X11 path.

## Important Information

You're no longer locked to the connector used during installation. The installer lets you **choose the CRT output port** (including ports that appear "disconnected"). You can also **change the port later** by rerunning the script and selecting a different output.

### What this means in practice

- You may install while using **any temporary display** (HDMI monitor) **or SSH with no display at all**.
- During setup, simply **pick the port** that will drive your CRT (e.g., `VGA-1`, `DVI-I-1`, `DP-1` via DAC).
- The script writes a clean `10-monitor.conf` for your chosen connector and backs up any old one.
- **Later port changes are supported:** rerun the script, select another output, and the config will be updated safely.

> [!NOTE]
> **You do NOT need an LCD or temporary monitor connected to run the script.** SSH installation works headless. The "set VIDEO OUTPUT to HD first" step applies only to Dual-Boot/Zen3 Wayland setups, not X11 Exclusive.

---

## Step 1: Flash Batocera v44

1. Download **x86-64-v1+: Old Desktop/Laptop** from [batocera.org/download](https://batocera.org/download). That row is the X11 image. Do not download **x86-64-v3+: Desktop PC, Laptop** for this guide.

2. Flash the image using [BalenaEtcher](https://etcher.balena.io/) or similar

3. Install the drive into your PC

4. **CRT safety:** Keep your CRT **powered off** or on a different input during BIOS/post boot. The default output may send unsafe signals before Batocera initializes CRT-safe modelines.

---

## Step 2: Install the Batocera CRT Script

### Option A: Installation via SSH (Recommended)

1. Boot Batocera and connect to your network (WiFi or Ethernet)

2. SSH into your Batocera system:
   ```bash
   ssh root@batocera.local
   ```
   (Default password: `linux`)

3. In EmulationStation, before the installer, set the display in this order:
   1. On a PC, set **MAIN MENU > SYSTEM SETTINGS > MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE**
   2. Exit all the way back to the EmulationStation main screen so that change is saved
   3. Go back into **SYSTEM SETTINGS > VIDEO OUTPUT** and pick your HD output. On a Steam Deck, that is **eDP-1**.

4. Install the CRT Script. Copy this into the SSH session:

   > [!CAUTION]
   > **Beta testing only.** This installs the `feat/v44-install-review` branch. It is not the release on `main`.

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/install-feat-v44-install-review.sh | sed 's/\r$//')
   ```

   This downloads that branch, extracts it, and runs `Batocera-CRT-Script-v44.sh`.
 
> [!IMPORTANT]
> 5. Follow the onscreen instructions for configuring your CRT output: See [How to CRT Script Configuration](How-to-CRT-Script-Configuration)

6. When prompted, press **Enter** to reboot

### Option B: Manual Installation

Use this if installing via file transfer over the network:

1. Download the beta branch zip: [feat/v44-install-review.zip](https://github.com/net-terminal-gene/Batocera-CRT-Script/archive/refs/heads/feat/v44-install-review.zip)

2. Extract `Batocera-CRT-Script-feat-v44-install-review.zip`. The script folder is `userdata/system/Batocera-CRT-Script` inside that archive.

3. Access Batocera over your network:
   [📎 Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s[]=transfer#add_games_bios_files_to_batocera)

4. Drag and drop the extracted `Batocera-CRT-Script` folder into `/userdata/system` (Via SMB, you're already in `/userdata`)

5. Connect via SSH:
   [📎 Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)

6. Do the EmulationStation display setup in Option A step 3 before you start the script.

7. In SSH terminal, run:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
   chmod 755 Batocera-CRT-Script-v44.sh
   ./Batocera-CRT-Script-v44.sh
   ```

8. Follow the same onscreen prompts as Option A-5

> [!TIP]
> **AMD R9 380 and similar (analog not detected)**
>
> 1. Run the installer once then reboot when asked.
> 2. Manually run `cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
chmod 755 Batocera-CRT-Script-v44.sh
./Batocera-CRT-Script-v44.sh` and complete CRT setup.

---

## Step 3: After Reboot — Verify Settings

The script **automatically configures** VIDEO OUTPUT and VIDEO MODE during installation. After reboot, verify them in EmulationStation.

After rebooting:

1. Connect your CRT to the port you selected during installation

2. Wait for **Emulation Station** to load on your CRT

3. Press **START** → **SYSTEM SETTINGS > HARDWARE**

4. **Verify** (do not manually configure unless something is wrong):
   - **VIDEO OUTPUT** should show your CRT port (e.g., `VGA-1`, `DVI-I-1`, or `DP-1`)
   - **VIDEO MODE** should show a `Boot_` prefixed mode matching your chosen resolution (e.g., `Boot_480i 1.0:0:0 15KHz 60Hz`)

> [!NOTE]
> If both settings look correct, no changes are needed. The script handled this for you.

### If Settings Are Not Set

If VIDEO OUTPUT or VIDEO MODE are missing or wrong:

1. Manually set **VIDEO OUTPUT** to your CRT port
2. Manually set **VIDEO MODE** to the appropriate Boot profile:
   - **15kHz:** `Boot_480i 1.0:0:0 15KHz 60Hz` (640×480) or `Boot_576i 1.0:0:0 15KHz 50Hz` (768×576)
   - **31kHz:** `Boot_480i 1.0:0:0 31KHz 60Hz` (640×480)

---

## Troubleshooting

### Black Screen on CRT After Install

- Verify VIDEO OUTPUT matches the port your CRT cable is connected to
- Rerun the script and reselect the correct port if needed
- Check that your CRT is powered on and set to the correct input

### Port Not Listed During Script

- Press **R** to rescan outputs
- Try an EDID/dummy plug on the analog output
- For AMD R9 380 and similar: run the script once to re-enable analog outputs, reboot, then rerun manual script

### No Picture at All

- Confirm you selected the correct analog-capable port (VGA, DVI-I, or DP with DAC)
- HDMI and DVI-D cannot output 15 kHz analog signals directly
- Rerun the script and try a different port selection

---

Return to: [Batocera CRT Script Installation Guide](Batocera-CRT-Script-Installation-Guide-%E2%80%90-Wired-Or-Wireless-Connection)

---

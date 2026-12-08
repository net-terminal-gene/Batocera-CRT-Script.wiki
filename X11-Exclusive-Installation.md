> **Not read the [Quick Start](Home) yet? Go there first.** It covers backing up from v43.1, GPU support, cables, which image to download, display setup, SSH, the install command and the questions. This page only adds what is specific to the X11 install.

> [!IMPORTANT]
> **This guide is for the standard x86_64 Batocera v44 image** (**PC Older** on the download page).
>
> Use [Dual-Boot Installation](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)) **only** if you need the **Zen3 Wayland** image for an HD monitor (e.g. Steam Deck built-in display or supported PC Monitor Combo) **and** you plan to use the [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) to switch between HD and CRT. Otherwise, stay on this X11 path.

## Install

Follow [Quick Start](Home#4-which-batocera-image-to-download) from step 4 to step 10.

### Choosing the CRT port

You are not locked to the connector used during installation.

- During setup, pick the port that will drive your CRT (e.g. `VGA-1`, `DVI-I-1`, or `DP-1` via DAC). Ports that appear "disconnected" can be picked too.
- The script writes a clean `10-monitor.conf` for your chosen port and backs up any old one.
- To change the port later, run the script again and select another output.

> [!TIP]
> **AMD R9 380 and similar (analog not detected)**
>
> Run the installer once and reboot when asked. Then run the script that is already on the machine and finish the CRT setup:
>
> ```bash
> cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
> ```

### Installing without the curl command

Use this to install by copying the files over the network.

1. Download the beta branch zip: [feat/v44-install-review.zip](https://github.com/net-terminal-gene/Batocera-CRT-Script/archive/refs/heads/feat/v44-install-review.zip)
2. Extract it. The script folder is `userdata/system/Batocera-CRT-Script` inside the archive.
3. Copy the `Batocera-CRT-Script` folder into `/userdata/system` (over SMB you are already in `/userdata`). See the [Batocera Network File Transfer Guide](https://wiki.batocera.org/add_games_bios?s[]=transfer#add_games_bios_files_to_batocera).
4. Do the display setup in [Quick Start step 5](Home#5-turn-the-pc-on), then SSH in and run:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```

---

## After the reboot: check the settings

The script sets **VIDEO OUTPUT** and **VIDEO MODE** during installation.

1. Connect your CRT to the port you selected
2. Wait for **EmulationStation** to load on your CRT
3. Press **START** → **SYSTEM SETTINGS > HARDWARE**
4. Check:
   - **VIDEO OUTPUT** shows your CRT port (e.g. `VGA-1`, `DVI-I-1`, or `DP-1`)
   - **VIDEO MODE** shows a `Boot_` mode matching your chosen resolution (e.g. `Boot_480i 1.0:0:0 15KHz 60Hz`)

If they are missing or wrong, set them yourself:

- **VIDEO OUTPUT:** your CRT port
- **VIDEO MODE, 15kHz:** `Boot_480i 1.0:0:0 15KHz 60Hz` (640×480) or `Boot_576i 1.0:0:0 15KHz 50Hz` (768×576)
- **VIDEO MODE, 31kHz:** `Boot_480i 1.0:0:0 31KHz 60Hz` (640×480)

---

## Troubleshooting

### Black screen on CRT after install

- Check that VIDEO OUTPUT matches the port your CRT cable is in
- Run the script again and select the correct port
- Check that your CRT is on and set to the correct input

### Port not listed during the script

- Press **R** to rescan outputs
- Try an EDID/dummy plug on the analog output
- For AMD R9 380 and similar, see the tip above

### No picture at all

- Confirm you selected an analog-capable port (VGA, DVI-I, or DP with a DAC)
- HDMI and DVI-D cannot output 15 kHz analog signals directly
- Run the script again and try a different port

---

Return to: [Quick Start](Home)

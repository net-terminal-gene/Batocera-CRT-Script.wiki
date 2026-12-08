# Batocera CRT Script — Quick Start

New to CRT gaming on Batocera? Read this page first. It covers every decision you need to make before running the script.

---

## Upgrading from v43.1? Back up your CRT settings first

Flashing v44 erases your CRT settings. Save them before you flash. Not upgrading? Skip to [1. HDMI](#1-hdmi).

1. SSH into your v43.1 system and close any running game:
   ```bash
   ssh root@batocera.local
   ```
   Default password: `linux`

2. Run the backup command. It works in HD Mode or CRT Mode, and it only reads your system.

   > [!CAUTION]
   > **Beta testing only.** This uses the `feat/v44-install-review` branch.

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/backup-v43-feat-v44-install-review.sh | sed 's/\r$//')
   ```

3. It asks whether to include your BIOS and save files. Press **Enter** for yes. ROMs are never included.

4. Copy the whole `CRT-Settings-Backup` folder to your computer. Open the Batocera network share: `\\BATOCERA\share` on Windows, `smb://batocera.local/share` on a Mac. **Check that the copy is on your computer before you flash.**

5. Copy your ROMs and anything else you want to keep: [Upgrading Batocera](Upgrading-Batocera).

6. Flash v44 and follow this Quick Start from the top. In the script, pick the **same monitor profile and CRT port** as before.

7. When the CRT install is finished, copy `CRT-Settings-Backup` back into the network share. Then SSH in, run the script, and press **4** (Restore your settings from a backup):
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```

> [!WARNING]
> The backup folder holds your `batocera.conf`, which includes your Wi-Fi password. Do not post it or send it to anyone.

What is saved, and what is not: [Backup and Restore](Backup-and-Restore-to-Factory-HD-Mode).

---

## 1. HDMI

Do not use HDMI as the CRT output. Use VGA, DVI-I, or DisplayPort.

[Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output)

---

<a id="-hardware-compatibility"></a>
## 2. Is your GPU supported?

Before anything else, confirm your GPU can output a CRT signal. If it is not on the supported list, the script cannot help you.

- [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs) — AMD is the recommended choice. Both dGPUs and APUs are supported.
- [Supported NVIDIA Maxwell Cards (Proprietary Driver)](Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver)) — only Maxwell (GTX 750 through GTX 900 series) with the official NVIDIA proprietary driver.
- Intel iGPUs are not supported. There is no workaround.

---

## 3. The signal chain

The only outputs that can drive the CRT are **VGA**, **DVI-I**, or **DisplayPort**. What comes out is **RGBHV**: red, green, blue, horizontal sync, and vertical sync.

VGA and DVI-I already output that signal. If you are using DisplayPort, put a [DAC](Digital-to-Analog-(DAC)) on it before anything else. That DAC is what turns DisplayPort into RGBHV.

A [Steam Deck or ROG Ally](Handheld-&-Portable-Device-Support) has USB-C, not a DisplayPort plug. Add a USB-C DisplayPort Alt Mode hub before the DAC. The hub is what gives you DisplayPort. The DAC still comes next, and it still outputs RGBHV.

Anything you add after RGBHV stays analog. HDMI is covered in [Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output).

Match the RGBHV signal to the CRT:

| Your CRT input | What you need |
|---|---|
| VGA (HD-15) | A VGA cable. Nothing else. |
| SCART (RGB input) | A sync combiner that merges H+V sync into one wire. |
| Component (YPbPr) | A transcoder that converts RGB to component. |
| S-Video or Composite | An encoder that converts RGB to that format. |

See [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders) for a list of supported devices.

> [!WARNING]
> Devices that are not on this list will be deemed as **⚠️ Purchase at your own risk** and will
> be experimental only.
>
> If you have any questions on a non supported device, reach out to our [Discord ##crt-x86_64](https://discord.com/invite/JXhfRTr)

---

## 4. Which Batocera image to download

> [!CAUTION]
> **On an older version of Batocera and trying to upgrade?** Do not use **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS**. Flash a fresh image.
>
> Never turn on **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS > ARCHITECTURE UPDATE (X86-64-V3)**, even if you are already on this same Batocera version. That update enables Wayland, disables all CRT usage, and can cause problems reinstalling the CRT Script.
>
> Follow [Upgrading Batocera](Upgrading-Batocera).

Go to [batocera.org/download](https://batocera.org/download).

### Most people: download the PC Older image

On the download page, under **PC**, choose **PC Older** (x86_64 image, X11 session; the row that says "PC or laptop, or if you're not sure"). That is the X11 image this guide uses.

**PC Recent** (Zen3 image, Wayland session) is the download for a desktop or laptop. For X11, use **PC Older**.

This is the right choice if any one of these is your setup. You do not need all of them.
- You only have a CRT.
- You have a desktop or laptop and want CRT output on VGA, DVI-I, or DisplayPort.
- You have both an HD monitor and a CRT and want to switch between them. The [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) does that on this image.

When the script finishes, it reboots automatically.

### Zen3: return to an HD display

Use the Zen3 image when the mode switcher should return you to HD. On a handheld, that HD display is the built-in screen.

Download the row that matches the machine:

- **Valve Steam Deck LCD**
- **Valve Steam Deck OLED**
- **PC Recent** for a desktop or laptop that should boot Zen3 on the HD monitor

Stay on **PC Older** if you do not need to switch back to the Zen3 image.

> [!WARNING]
> **Using a desktop or laptop?** Confirm it can run the Zen3 image before you download **PC Recent**. The CPU needs to be Intel Haswell or newer, or AMD Zen, and the graphics need to be AMD or Intel. A desktop NVIDIA card should stay on **PC Older**.

Other handhelds on the download list have their own row. Use that row.

When the script finishes, the system shuts down. You power it back on yourself.

### PC CRT monitor (31 kHz, not a TV or arcade monitor)

Do not follow the 15 kHz steps above. Use the dedicated guide: [PC CRT's & Setup Instructions](Pc-CRT's-&-Setup-Instructions)

---

## 5. Turn the PC on

Once the image is flashed onto the drive, turn the PC on. Plug in **only the HD output**. Do not plug the CRT in yet.

Then disable the extra output in EmulationStation. Do backglass first, then Video Output. Setting both in one trip through the menu does not save.

1. On a PC, set **EmulationStation > MAIN MENU > SYSTEM SETTINGS > MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE**.
2. Exit all the way back to the EmulationStation main screen. That is what saves the change.
3. Go back into **SYSTEM SETTINGS > VIDEO OUTPUT** and pick your HD output. On a Steam Deck, that is **eDP-1**.

> [!CAUTION]
> **Steam Deck:** Setting **VIDEO OUTPUT** to **eDP-1** does not keep the built-in screen on. From the SSH session in the next section, before you plug the CRT in, run these two commands and wait until EmulationStation is back. This applies to the LCD Deck and the OLED Deck.
>
> ```bash
> batocera-settings-set display.handheld.eDP-1 0
> batocera-es-swissknife --restart
> ```

A Steam Deck runs those commands first. Then plug in the CRT output. If the picture stays up, continue.

The full menu path is in the guide for your image:

- X11: [X11 Exclusive Installation](X11-Exclusive-Installation)
- Wayland: [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))

---

## 6. Network and SSH

The CRT Script runs over SSH. You need your Batocera machine on the network before you run it.

1. The PC is already on. Connect it to Wi-Fi or plug in Ethernet.
2. From another device (phone, laptop, desktop) open a terminal and type:
   ```
   ssh root@batocera.local
   ```
   Default password: `linux`
3. If `batocera.local` does not resolve, go to Batocera's network settings and use the IP address shown there.

You do not need a second monitor. SSH works headless. Full SSH setup: [Batocera SSH Guide](https://wiki.batocera.org/access_the_batocera_via_ssh)

**iOS:** Blink Shell, Termius, a-Shell, WebSSH
**Android:** ConnectBot, JuiceSSH, Termius, Termux

---

## 7. Run the CRT Script

The PC is on, the extra output is disabled, and the CRT output is plugged in. If the picture stayed up, run this command from the SSH session:

> [!CAUTION]
> **Beta testing only.** This installs the `feat/v44-install-review` branch. It is not the release on `main`.

```bash
bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/install-feat-v44-install-review.sh | sed 's/\r$//')
```

Use this command to install. After that, and for Zen3 Phase 2, run the copy that is already on the machine.

The script will walk you through setup interactively.

On the x86_64 image, every prompt is a CRT configuration question. The full list is [What Each Script Step Means](How-to-CRT-Script-Configuration).

On the Zen3 image, the first run is Phase 1. It asks where to get the X11 image, then shuts down. Stay on [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)) for that run. Power on into X11, then run the following command and use the configuration page for that second run.

```
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
```

If you want the full installation guide for your image type:
- x86_64 image: [X11 Exclusive Installation](X11-Exclusive-Installation)
- Zen3 image: [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))

---

## 8. What the script asks you

These are the CRT configuration questions. On Zen3 they start on the second run, after Phase 1. Full detail: [How to CRT Script Configuration](How-to-CRT-Script-Configuration).

1. **Welcome.** Press Enter to accept the terms.
2. **Graphics card.** Asked only when more than one card is present. An NVIDIA card then asks for the driver. Pick `true` unless you know you need a legacy driver.
3. **Output port.** The connector the CRT uses. VGA, DVI-I, or DisplayPort. Not HDMI. See [Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output).
4. **Monitor.** If a custom geometry profile is already saved, you can keep it. Otherwise pick a profile. An unknown consumer tube starts at `arcade_15`.
5. **Boot resolution.** Start with 640x480. 240p cannot be selected for boot or EmulationStation.
6. **Rotation.** None, unless the tube is physically turned. Then pick the matching EmulationStation orientation.
7. **USB polling.** Press Enter to keep Batocera's default.
8. **USB encoders.** Press Enter unless you need a named encoder layout.
9. **GunCon2.** Press Enter unless you own that light gun.
10. **Menu position.** Asked only when the EmulationStation menu was already moved. Keep it, or reset it.
11. **Confirm and save.** This is the first point that writes the install. Change answers asks the questions again. Cancel leaves the boot partition unchanged.

---

## 9. When the script finishes

**X11 (x86_64 image):** Press Enter when prompted. The system reboots automatically.

**Dual-Boot (Zen3 image), Phase 1:** The system shuts down. Power it back on yourself. Wait about one minute for it to fully initialize in X11 mode before turning on your CRT. Then run the following command.

```
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
```

That second run is Phase 2, and confirming it shuts the machine down once more.

Leave the CRT off during this step.

**Have a backup to put back?** Once the CRT install is finished and you are in CRT Mode, run the script again and press **4**. See [Backup and Restore](Backup-and-Restore-to-Factory-HD-Mode).

---

## 10. Turn your CRT on last

During BIOS post, the GPU sends a standard PC scan rate. Consumer CRTs were not designed for that signal. Feeding it to a TV or arcade monitor at BIOS time can put stress on the deflection circuits.

Leave the CRT off or switched to a different input while the machine powers on. Once Batocera has loaded and the CRT Script has initialized the GPU into the correct 15 kHz modelines, then turn the CRT on.

For a detailed safety note: [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning%3A-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

## Something went wrong?

Common problems and their fixes are collected in the [Troubleshooting FAQ](Troubleshooting-FAQ).

---

## Done with Quick Start?

Geometry, emulator settings, lightgun setup, and the rest are grouped in the sidebar under **Advanced**. [What each Advanced section is for](Advanced) is the map. The [CRT Tools Guide](CRT-Tools-Guide) is the first thing to open after this page.

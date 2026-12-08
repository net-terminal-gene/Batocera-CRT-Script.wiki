# Batocera CRT Script — Quick Start

New to CRT gaming on Batocera? Read this page first. It covers every decision you need to make before running the script.

Already on an older Batocera and trying to upgrade? Start with [Upgrading Batocera](Upgrading-Batocera).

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

> [!CAUTION]
> **Batocera's drive (`/userdata`) must be ext4 or btrfs for all CRT Tools to work.** On NTFS or exFAT, the **Geometry** tool and the **Overlays and Scaling** tool for portable systems will not work, because those formats cannot keep Linux file permissions. If you never chose a format yourself, there is nothing to do.

Go to [batocera.org/download](https://batocera.org/download).

<details>
<summary><strong>PC, Desktop, Laptop</strong></summary>

You have two different choices here.

- **PC Older PC or laptop, or if you're not sure** (aka x86_64 image, X11 session) Works on any 64-bit PC
- **PC Recent PC or laptop (Intel Haswell+, AMD Zen)** (aka Zen3 image, Wayland session) Faster on recent PCs (2013+)

The only time you would pick **PC Recent** is

- You have both an HD monitor and a CRT and want to switch between them using the [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher). If you are sticking with a CRT exclusive then there is zero reason why you would utilize Wayland.
- Your device supports Zen3 Wayland

> [!WARNING]
> **Using a desktop or laptop?** Confirm it can run the Zen3 image before you download **PC Recent**. The CPU needs to be Intel Haswell or newer, or AMD Zen, and the graphics need to be AMD or Intel. A desktop NVIDIA card should stay on **PC Older**

**PC Older** will be a majority of users and does allow you to use the [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher).

</details>

<details>
<summary><strong>Handheld Devices</strong></summary>

Please see [Supported Handhelds](https://github.com/net-terminal-gene/Batocera-CRT-Script/wiki/Supported-AMD-dGPUs-&-APUs#handhelds) first.

Most devices will have their own download like

- **Valve Steam Deck LCD**
- **Valve Steam Deck OLED**

The Steam Deck images for example use Zen3 Wayland and complement very well with [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) enabling you to switch between the handheld screen and your CRT.

> [!TIP]
> For all handheld devices that are CRT supported but do not have their own download, try **PC Recent** first.

</details>

<details>
<summary><strong>PC CRT monitor (31 kHz, not a TV or arcade monitor)</strong></summary>

Do not follow the 15 kHz steps above. Use the dedicated guide: [PC CRT's & Setup Instructions](Pc-CRT's-&-Setup-Instructions)

</details>

---

## 5. Turn the PC on

Once the image is flashed onto the drive, turn the PC on. Plug in **only the HD output**. Do not plug the CRT in yet. Handhelds, your device screen is the **HD Output**.

Then disable the extra output in EmulationStation. Very important you do this in order. Do backglass first, then Video Output. Setting both in one trip through the menu does not save.

1. Set **EmulationStation > MAIN MENU > SYSTEM SETTINGS > MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE**.
2. Exit all the way back to the EmulationStation main screen. That is what saves the change. The screen will turn black for a few seconds and then come back.
3. Go back into **SYSTEM SETTINGS > VIDEO OUTPUT** and pick your HD output. On a Steam Deck, that is **eDP-1**.

> [!CAUTION]
> **Steam Deck:** There is one more step you need. From the SSH session in the next section, before you plug the CRT Output in, run these two commands and wait until EmulationStation is back. This applies to both the LCD Deck and the OLED Deck.
>
> ```bash
> batocera-settings-set display.handheld.eDP-1 0 && batocera-es-swissknife --restart
> ```

Now you can plug in the CRT output. The screen again will black out for a few and come back. If the picture stays up, continue.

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

The script will walk you through setup interactively.

> [!IMPORTANT]
> **Run the `curl` command only once.** It downloads the script into `/userdata/system/Batocera-CRT-Script` and starts it. Running it again while that folder still exists could cause issues.
>
> To run the script again, **ALWAYS** use this instead:
>
> ```bash
> cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
> ```

On the x86_64 image, every prompt is a CRT configuration question. The full list is [What Each Script Step Means](How-to-CRT-Script-Configuration).

On the Zen3 image, the first run is Phase 1. It asks where to get the X11 image, then shuts down. Power on into X11 still on your HD Monitor, then run the script again with the command above (not `curl`) and use the configuration page for the Phase 2 run. [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))

For more info specific to your image:
- x86_64 image: [X11 Exclusive Installation](X11-Exclusive-Installation)
- Zen3 image: [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))

---

## 8. What the script asks you

These are the CRT configuration questions. On Zen3 they start on the second run, after Phase 1. Full detail: [How to CRT Script Configuration](How-to-CRT-Script-Configuration).

1. **Welcome.** Press Enter to accept the terms.
2. **Graphics card.** Asked only when more than one card is present. An NVIDIA card then asks for the driver. Pick `Nvidia_Drivers`, then `true`, unless you know you need a legacy driver.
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

**Dual-Boot (Zen3 image), Phase 2 Complete:** The system shuts down and requires you to manually power it on again.

---

## 10. Turn your CRT on last

During BIOS post, the GPU sends a standard PC scan rate. Consumer CRTs were not designed for that signal. Feeding it to a TV or arcade monitor at BIOS time can put stress on the deflection circuits.

Leave the CRT off or switched to a different input while the machine powers on. Once Batocera has loaded and the CRT Script has initialized the GPU into the correct 15 kHz modelines, then turn the CRT on.

For a detailed safety note: [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning%3A-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

## Something went wrong?

Common problems and their fixes are collected in the [Troubleshooting FAQ](Troubleshooting-FAQ).

---

## Have a backup? Restore it now

If you saved your CRT settings earlier, restore them once the install is finished and you have **fully booted into CRT Mode**:

1. Copy the `CRT-Settings-Backup` folder to the top level of `/userdata`.
2. Run the script again (the command in step 7, not `curl`).
3. Press **4**, **Restore your settings from a backup**.

Your settings only restore fully with the same monitor profile and CRT port as the backup. More in [Backup and Restore](Backup-and-Restore-to-Factory-HD-Mode).

---

## Done with Quick Start?

Geometry, emulator settings, lightgun setup, and the rest are grouped in the sidebar under **Advanced**. [What each Advanced section is for](Advanced) is the map. The [CRT Tools Guide](CRT-Tools-Guide) is the first thing to open after this page.

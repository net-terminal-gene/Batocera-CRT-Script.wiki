# Batocera CRT Script — Quick Start

New to CRT gaming on Batocera? Read this page first. It covers every decision you need to make before running the script. Every topic has one short paragraph and a link to the full page.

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

Match the RGBHV signal to the CRT:

| Your CRT input | What you need |
|---|---|
| VGA (HD-15) | A VGA cable. Nothing else. |
| SCART (RGB input) | A sync combiner that merges H+V sync into one wire. |
| Component (YPbPr) | A transcoder that converts RGB to component. |
| S-Video or Composite | An encoder that converts RGB to that format. |

Anything you add after RGBHV stays analog. HDMI is covered in [Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output).

Other hardware: [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

## 4. Which Batocera image to download

> [!CAUTION]
> **On an older version of Batocera and trying to upgrade?** Do not use **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS**. Flash a fresh image.
>
> Never turn on **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS > ARCHITECTURE UPDATE (X86-64-V3)**, even if you are already on this same Batocera version. That update enables Wayland, disables all CRT usage, and can cause problems reinstalling the CRT Script.
>
> Follow [Upgrading Batocera](Upgrading-Batocera).

Go to [batocera.org/download](https://batocera.org/download).

### Most people: download the x86_64 image

Pick **Desktop PC, Laptop, NUC** from the download page.

This is the right choice if any one of these is your setup. You do not need all of them.
- You only have a CRT.
- You have a desktop or laptop and want CRT output on VGA, DVI-I, or DisplayPort.
- You have both an HD monitor and a CRT and want to switch between them. The [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) does that on this image.

When the script finishes, it reboots automatically.

### Handheld mode: download the Zen3 image

Pick **Steamdeck** from the download page. This is the Wayland dual-boot image. The same file also boots on a PC.

Use this when you want the mode switcher to return you to HD. On a handheld, that HD mode is the built-in screen. If you want to keep using the device as a handheld and also switch to a CRT, use this image. That is the setup we recommend for a Steam Deck, ROG Ally, or other x86 handheld.

A PC can use it for the same reason: you want to switch back to an HD Wayland session. If you do not, stay on x86_64.

> [!WARNING]
> **Using a PC?** Make sure the PC is Wayland compatible before you download this image. The CPU needs to be Intel Haswell or newer, or AMD Zen, and the graphics need to be AMD or Intel. A desktop NVIDIA card should stay on the x86_64 image.

The other handhelds on the Batocera download list have their own image. This download is only the x86 one.

When the script finishes, the system shuts down. You power it back on yourself.

### PC CRT monitor (31 kHz, not a TV or arcade monitor)

Do not follow the 15 kHz steps above. Use the dedicated guide: [PC CRT's & Setup Instructions](Pc-CRT's-&-Setup-Instructions)

---

## 5. Network and SSH

The CRT Script runs over SSH. You need your Batocera machine on the network before you run it.

1. Boot Batocera and connect to Wi-Fi or plug in Ethernet.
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

## 6. Run the CRT Script

Once you are in an SSH session, run this command:

```bash
bash <(curl -Ls https://bit.ly/batocera-crt-script | sed 's/\r$//')
```

The script will walk you through setup interactively. For a full step-by-step walkthrough of every prompt, see [What Each Script Step Means](How-to-CRT-Script-Configuration).

If you want the full installation guide for your image type:
- x86_64 image: [X11 Exclusive Installation](X11-Exclusive-Installation)
- Zen3 image: [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))

---

## 7. What the script asks you

After you run the command the script will prompt you through six steps. Here is what each one means. For full detail see [How to CRT Script Configuration](How-to-CRT-Script-Configuration).

1. **Output port** — pick the physical connector your CRT signal comes from. VGA-1, DVI-I-1, or DP-1 (via DAC). Not HDMI. See [Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output).
2. **Monitor profile** — describes your CRT's timing. If you have a consumer TV or unknown monitor, start with `arcade_15`.
3. **Resolution** — start with 640x480. You can change it later.
4. **Rotation** — choose None unless your tube is physically mounted sideways.
5. **Advanced Configuration** — skip this. Press Enter to accept defaults.
6. **GunCon2 Calibration** — skip unless you own that specific lightgun.

---

## 8. When the script finishes

**X11 (x86_64 image):** Press Enter when prompted. The system reboots automatically.

**Dual-Boot (Zen3 image):** The system shuts down. Power it back on yourself. Wait about one minute for it to fully initialize in X11 mode before turning on your CRT.

Leave the CRT off during this step.

---

## 9. Turn your CRT on last

During BIOS post, the GPU sends a standard PC scan rate. Consumer CRTs were not designed for that signal. Feeding it to a TV or arcade monitor at BIOS time can put stress on the deflection circuits.

Leave the CRT off or switched to a different input while the machine powers on. Once Batocera has loaded and the CRT Script has initialized the GPU into the correct 15 kHz modelines, then turn the CRT on.

For a detailed safety note: [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning%3A-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

## Done with Quick Start?

Geometry, emulator settings, lightgun setup, and the rest are grouped in the sidebar under **Advanced**. [What each Advanced section is for](Advanced) is the map. The [CRT Tools Guide](CRT-Tools-Guide) is the first thing to open after this page.

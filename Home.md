# Batocera CRT Script — Quick Start

New to CRT gaming on Batocera? Read this page first. It covers every decision you need to make before running the script. Every topic has one short paragraph and a link to the full page.

---

## 1. HDMI does not work

There is no HDMI-to-CRT path. No adapter, converter, or cable will make HDMI output a 15 kHz CRT signal. Do not buy one. Do not ask which one to use.

HDMI is fine for a temporary screen while you install — that is it. The signal that drives your CRT must come from VGA, DVI-I, or DisplayPort through a proper DAC.

---

<a id="-hardware-compatibility"></a>
## 2. Is your GPU supported?

Before anything else, confirm your GPU can output a CRT signal. If it is not on the supported list, the script cannot help you.

- [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs) — AMD is the recommended choice. Both dGPUs and APUs are supported.
- [Supported NVIDIA Maxwell Cards (Proprietary Driver)](Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver)) — only Maxwell (GTX 750 through GTX 900 series) with the official NVIDIA proprietary driver.
- Intel iGPUs are not supported. There is no workaround.

---

## 3. The signal chain

Your PC outputs **RGBHV** — five wires: red, green, blue, horizontal sync, vertical sync. That comes out of VGA, DVI-I (analog pins), or DisplayPort via a compatible DP-to-VGA DAC. Match that to your CRT input:

| Your CRT input | What you need |
|---|---|
| VGA (HD-15) | A VGA cable. Nothing else. |
| SCART (RGB input) | A sync combiner that merges H+V sync into one wire. |
| Component (YPbPr) | A transcoder that converts RGB to component. |
| S-Video or Composite | A transcoder that converts RGB to that format. |

If your monitor does not accept RGBHV directly, every device in that chain is analog-only. Do not use any box that says HDMI on it.

Product recommendations: [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

## 4. Which Batocera image to download

Go to [batocera.org/download](https://batocera.org/download). The decision comes down to one question: **do you need a Wayland session on a built-in or HD display at the same time as CRT output?**

### Most people: download the x86_64 image (X11)

Pick **Desktop PC, Laptop, NUC** from the download page.

This is the right choice if:
- You only have a CRT — no HD screen involved.
- You have a desktop or laptop and want CRT output on any port.
- You have both an HD monitor and a CRT and want to switch between them. The HD/CRT Mode Switcher works on X11. You do not need Dual-Boot for that.

X11 is simpler. When the script finishes, it reboots automatically.

### Handheld devices that need a Wayland session: download the Zen3 image

Pick **Steamdeck** from the download page. Despite the label, this image also works on a PC.

This is the right choice if:
- You have a Steam Deck, ROG Ally, or another handheld where the built-in screen needs Wayland to function correctly in HD mode.
- You want to switch between the built-in HD display (Wayland) and a CRT (X11) using the HD/CRT Mode Switcher.

If you do not need the Wayland session on a built-in display, do not use this image. It adds setup complexity for no benefit.

When the Dual-Boot script finishes, the system shuts down. You power it back on yourself.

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

1. **Output port** — pick the physical connector your CRT signal comes from. VGA-1, DVI-I-1, or DP-1 (via DAC). Never HDMI.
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

Geometry adjustments, per-system emulator tweaks, shaders, lightgun setup, mode-switching internals, and everything else are in the **Advanced** section of the sidebar.

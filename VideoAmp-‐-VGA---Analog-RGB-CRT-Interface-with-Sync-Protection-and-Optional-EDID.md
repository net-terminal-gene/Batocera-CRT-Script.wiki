# VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID

> **Documentation note:** This page is based on the current VideoAmp readme, the Gamoover and Arcade-Projects project threads, the VideoAmp EDID wiki, and the V5.2 PCB renders shared by **njz3**. The initial technical wording has been reviewed and approved by **njz3 / Bandicoot**, but the page may be updated in the future as the VideoAmp hardware, firmware, companion app, or documentation evolves.

The **VideoAmp** is a VGA-based analog RGB interface designed by **Bandicoot** and **njz3** for connecting a PC VGA/RGBHV output to CRT-friendly analog RGB output paths.

In a typical setup this means connecting to an arcade CRT monitor or an RGB SCART CRT television. However, VideoAmp can also be used as a clean RGB/sync interface before another compatible analog device, such as a Component video transcoder or an S-Video/Composite encoder, as long as that device accepts the signal type and scan rate being sent to it.

For PCs with supported AMD hardware that lack native analog output, the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is the preferred DisplayPort-to-VGA DAC. VideoAmp can receive its analog RGBHV output directly. Native VGA or DVI-I analog output remains suitable where available.

It combines several CRT-friendly functions in one board:

- RGB video amplification for arcade monitor input levels
- VGA RGBHV input
- Combined sync output for arcade / SCART use
- Selectable sync polarity
- Configurable horizontal frequency protection filters covering all video outputs when enabled
- Optional lowpass video filter for noisy video / EMC-noise troubleshooting (V5.2+)
- Optional EDID emulation for 15 kHz, 24 kHz, 31 kHz, and super-resolution modes
- RGB SCART output for consumer CRT TVs and compatible SCART RGB devices
- RGBS output for arcade monitors and compatible RGBS devices
- VGA pass-through / EDID output with RGBHV or RGB + combined sync options and 5 V power output on VGA pin 9
- Useful before compatible external transcoders / encoders that accept SCART RGB, RGBS, or VGA/RGBHV input
- GunCon / GunCon2 sync support
- Optional simple keyboard emulation
- Optional JammaMia / MegaAdapter extension support

---
## Table of Contents
<details>
<summary>📑 Table of Contents (click to expand)</summary>
---

- [Important Clarification - VideoAmp Is Not a Scaler](#important-clarification---videoamp-is-not-a-scaler)
- [Why This Matters for Batocera CRT Setups](#why-this-matters-for-batocera-crt-setups)
  - [Optional EDID Use in Batocera](#optional-edid-use-in-batocera)
- [Basic Signal Flow](#basic-signal-flow)
  - [Using VideoAmp with the DP2VGA](#using-videoamp-with-the-dp2vga)
- [V5.2 and Pro Model Render Notes](#v52-and-pro-model-render-notes)
- [Board Connectors and Controls](#board-connectors-and-controls)
  - [Connector / Control Overview](#connector--control-overview)
- [Close-Up: Sync, GunCon, Keyboard Emulation, VGA Options](#close-up-sync-guncon-keyboard-emulation-vga-options)
- [Close-Up: DIP Switches, RGB Gain, RGBS Output and Audio](#close-up-dip-switches-rgb-gain-rgbs-output-and-audio)
- [Power Inputs](#power-inputs)
  - [Powering VideoAmp and Connected Devices](#powering-videoamp-and-connected-devices)
- [DIP Switches and Frequency Protection](#dip-switches-and-frequency-protection)
- [EDID Emulation](#edid-emulation)
  - [Important Batocera Note](#important-batocera-note)
  - [Optional Single-Resolution EDID for Boot / Default Display](#optional-single-resolution-edid-for-boot--default-display)
  - [EDID Passthrough with the DP2VGA](#edid-passthrough-with-the-dp2vga)
  - [Windows / CRT Emudriver / VMMaker Note](#windows--crt-emudriver--vmmaker-note)
- [Companion App](#companion-app)
  - [Optional Lowpass Video Filter (V5.2+)](#optional-lowpass-video-filter-v52)
- [Modelines and EDID Limits](#modelines-and-edid-limits)
- [Super Resolutions](#super-resolutions)
  - [Linux / X11 / Frontend Caveat - Super Resolutions Are Not a Universal Workaround](#linux--x11--frontend-caveat---super-resolutions-are-not-a-universal-workaround)
- [Recommended Resolution Examples](#recommended-resolution-examples)
- [Using VideoAmp with Batocera CRT Script](#using-videoamp-with-batocera-crt-script)
  - [15 kHz Arcade Monitor / RGB SCART TV](#15-khz-arcade-monitor--rgb-scart-tv)
  - [24 kHz Medium-Resolution Arcade Monitor](#24-khz-medium-resolution-arcade-monitor)
  - [31 kHz Arcade Monitor / PC CRT](#31-khz-arcade-monitor--pc-crt)
  - [Tri-Sync Monitor](#tri-sync-monitor)
- [VideoAmp and Switchres](#videoamp-and-switchres)
- [GroovyMAME Notes](#groovymame-notes)
- [RetroArch Notes](#retroarch-notes)
- [SCART TV Usage](#scart-tv-usage)
- [Using VideoAmp Before External Transcoders / Encoders](#using-videoamp-before-external-transcoders--encoders)
  - [Using the njz3 AD723 Encoder](#using-the-njz3-ad723-encoder)
  - [Wireless RF Broadcasting](#wireless-rf-broadcasting)
- [Arcade Monitor Usage](#arcade-monitor-usage)
- [PC CRT / 31 kHz Usage](#pc-crt--31-khz-usage)
- [Adapter Compatibility](#adapter-compatibility)
  - [General VideoAmp EDID Passthrough](#general-videoamp-edid-passthrough)
  - [Batocera / GroovyArcade AMD Linux Output Path](#batocera--groovyarcade-amd-linux-output-path)
- [Linux / Batocera Notes](#linux--batocera-notes)
- [BIOS / Boot Screen Behavior](#bios--boot-screen-behavior)
- [DOS and Very Old OS Limitations](#dos-and-very-old-os-limitations)
- [Troubleshooting](#troubleshooting)
  - [No picture or power on a downstream AD723 encoder](#no-picture-or-power-on-a-downstream-ad723-encoder)
- [Pros](#pros)
- [Cons / Limitations](#cons--limitations)
- [Image Gallery](#image-gallery)
- [Quick FAQ](#quick-faq)
- [External Links / Sources](#external-links--sources)

</details>

## VideoAmp V5.2 overhead view
![VideoAmp V5.2 overhead view](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-overhead-view.png?raw=1)

## VideoAmp V5.2 underside view
![VideoAmp V5.2 underside view](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-underside-view.png?raw=1)
---

## Important Clarification - VideoAmp Is Not a Scaler

VideoAmp is **not** a scaler, downscaler, transcoder, frame buffer, or video processor.

It can be used before an external transcoder or encoder, but the external device performs that conversion. VideoAmp itself still outputs analog RGB/sync.

It does **not** convert:

```text
31 kHz -> 15 kHz
24 kHz -> 15 kHz
15 kHz -> 31 kHz
HDMI -> RGB by itself
480p -> 240p by itself
```

The PC/GPU must still output a correct CRT-compatible video mode.

VideoAmp helps by:

```text
1. Optionally providing EDID / monitor-detection data if you choose to use the VideoAmp EDID function.
2. Amplifying the analog RGB signal.
3. Combining sync into a CRT-friendly sync signal.
4. Blocking sync if the horizontal frequency is outside the selected safe range.
```

The EDID feature should be understood as optional. It is useful in some workflows, but it is not a replacement for proper driver, modeline, or Switchres configuration.

A good way to summarize it:

> VideoAmp does not change the scan rate of the incoming video. Its optional EDID can help the PC identify compatible modes, while its analog circuitry handles RGB levels and sync.

For downstream conversion options, see the Batocera CRT Script page: [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders).

---

## Why This Matters for Batocera CRT Setups

For **Batocera CRT Script** users, the most important VideoAmp features are normally:

```text
RGB video amplification
H/V sync to combined sync handling
Selectable sync polarity
15 / 24 / 31 kHz horizontal frequency protection
SCART RGB and RGBS arcade monitor outputs
```

The **EDID emulator is optional** in a Batocera setup.

Batocera CRT Script already generates an **EDID binary file** and applies it to the selected output connector. Because of this, you normally do **not** need VideoAmp to provide the EDID modes for Batocera.

In many Batocera setups, the cleaner approach is:

```text
Batocera CRT Script controls the EDID / modelines / monitor profile
VideoAmp handles the analog RGB output, sync handling, and frequency protection
```

This avoids having two different places trying to manage the same display modes.

### Optional EDID Use in Batocera

You can still use the VideoAmp EDID emulator if you want to, but it should be treated as optional.

A useful Batocera-specific idea is to flash only **one safe resolution** into the VideoAmp EDID emulator. This can help show text output, boot messages, or logs after BIOS POST and before the normal Batocera CRT setup has fully taken over.

For example:

```text
15 kHz setup: one safe 15 kHz mode
31 kHz setup: one safe 31 kHz mode
```

This is not required for normal Batocera use. When using DisplayPort, a DAC with EDID passthrough, such as the njz3 DP2VGA, is needed if the GPU is to read the VideoAmp hardware EDID through that path.

> For Linux setups using supported AMD dGPUs/APUs with the AMD 15 kHz / interlaced kernel patches, the VideoAmp EDID function is not required just to get interlaced modes working.  
> Batocera and GroovyArcade already include these patches by default.

The VideoAmp EDID can describe an interlaced mode, but the actual ability to activate that mode still depends on the GPU, driver, kernel patches, output path, and monitor profile.

The monitor profile still matters. A 15 kHz-only CRT should still use a 15 kHz-only Batocera/Switchres configuration.

---

## Basic Signal Flow

```text
PC / GPU VGA output
  |
  |  RGBHV over VGA
  v
VideoAmp
  |
  |-- Optional EDID emulation over VGA DDC
  |-- RGB video amplification
  |-- H/V sync handling and combined sync output
  |-- Horizontal frequency protection
  |
  +--> RGBS arcade monitor / compatible RGBS device output
  +--> RGB SCART TV / compatible SCART RGB device output
  +--> VGA pass-through / EDID output, RGBHV or RGB + combined sync depending on jumper setup
  +--> Compatible external transcoder / encoder input, if the device supports the signal
  +--> GunCon sync connector
  +--> Optional keyboard / extension features
```

Because the board does not buffer or scale frames, it should not add scaler/frame-buffer latency.

### Using VideoAmp with the DP2VGA

The [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is an active digital-to-analog converter based on the Realtek RTD2166-CG. It converts DisplayPort video to analog VGA RGBHV without scaling the video or changing the scan rate. VideoAmp then provides the analog RGB interface, sync handling and configurable frequency protection for the appropriate output.

```text
Supported AMD GPU / APU
        |
    DisplayPort
        |
    njz3 DP2VGA <--- 5 V USB-C power
        |
    VGA RGBHV
        |
    VideoAmp <--- separate 5 V power (USB or DC IN)
        |
        +--> RGB SCART OUT -> compatible RGB SCART CRT
        +--> RGBS OUT -> compatible arcade monitor
        +--> VGA OUT -> compatible VGA CRT or external encoder/transcoder
```

These branches are alternative output paths. Refer to the V5.2 and Pro model notes below before using multiple outputs simultaneously. Connect audio separately from the PC; the DP2VGA's VGA output does not carry audio.

The DP2VGA supports low pixel clocks, progressive and interlaced CRT modes and downstream EDID passthrough. The actual modes available still depend on the GPU, driver, monitor profile and complete signal path. Neither device performs scan-rate conversion.

See [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for the other supported DisplayPort-to-VGA DACs. CableDeconn, Cable Matters and biaze remain alternatives in the documented hardware configurations; they should not be assumed to offer the same EDID or power capabilities.

---

## V5.2 and Pro Model Render Notes

The images below show the **VideoAmp V5.2** board and the **VideoAmp V5.2 Pro model** render.

According to the developer note from **njz3**, the Pro model uses the same external connector layout as the regular V5.2 model. The main visible internal difference is that the Pro model has **three amplifier stages in the middle instead of one**.

Only the Pro model has the additional amplification specifically intended for simultaneous use of SCART OUT and the VGA pass-through port.

On the regular model, if the **VGA OUT / Passthrough with EDID** port is being used, it is highly recommended to leave **SCART OUT** disconnected. Only the Pro model has the additional amplifier stages for driving both ports simultaneously without the same risk of signal-level drop or visible degradation from loading the video signal.

So the simple difference is:

```text
Regular V5.2:
Best used as one active output path at a time.

V5.2 Pro:
Designed for simultaneous SCART OUT and VGA pass-through use.
```

> [!IMPORTANT]
> If you intend to use SCART OUT and the VGA pass-through port simultaneously, explicitly request the **VideoAmp V5.2 Pro model when ordering**. The additional amplification is a Pro-only hardware feature, not a setting that can be enabled in firmware.

This can be useful if you want to feed a CRT through SCART while also keeping the VGA output connected for pass-through, monitoring, capture, testing, or EDID-related use.

Another possible use of the V5.2 Pro is to feed an RGB SCART CRT from SCART OUT and the [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) from VGA OUT configured for RGBHV. Both outputs carry the same source timing; they are not independent video modes. Verify the downstream RGB and sync levels, termination, power configuration and scan-rate compatibility. With the regular V5.2, leave SCART OUT disconnected when using the VGA pass-through port.

## VideoAmp V5.2 Pro model overhead view
![VideoAmp V5.2 Pro model overhead view](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-pro-overhead-view.png?raw=1)

---

## Board Connectors and Controls

The V5.2 board has several connection options. On the regular model, treat the outputs as alternative wiring options. In particular, simultaneous use of SCART OUT and the VGA pass-through port is not recommended on the regular model; request the Pro model if this is required.

![VideoAmp V5.2 side view - RGBS output, VGA output, USB power, DC power](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-side-rgbs-vga-output-power.png?raw=1)

### Connector / Control Overview

| Name on board | What it does |
|---|---|
| **DC IN** | 5V power input using the screw terminal. |
| **USB / USB-C** | USB connection for the companion app and power, depending on setup. |
| **VGA IN** | Main VGA input from the PC/GPU. This is RGBHV input. |
| **VGA +5V jumper** | Allows common 5V connection from the VGA plug when supported. Use with care and only when your setup supports it. |
| **VGA OUT / Passthrough with EDID** | VGA output path used mainly for pass-through or optional EDID-style setups. Depending on jumper configuration, it can be used as normal VGA/RGBHV or as RGB with combined sync on the VGA sync pin. VideoAmp supplies 5 V on VGA pin 9 through this port to compatible downstream equipment, including when VideoAmp is powered by its own USB or DC input. This is not a scaler output. |
| **VGA OUT HSYNC jumper** | Selects what appears on VGA output pin 13: original HSync for RGBHV-style output, or combined CSync for RGB + sync use over the VGA connector, depending on jumper position. |
| **SYNC POL** | Selects the combined CSync polarity. Use the position required by your monitor/chassis. |
| **SYNC OK LED** | Lights when the selected filter accepts the current horizontal frequency and sync is allowed through. |
| **RGBS OUT pins** | 2.54 mm pin header for RGB + CSync output. |
| **RGBS/GND terminal** | Screw terminal output for RGB + CSync + ground. Useful for arcade monitor wiring. |
| **R/G/B gain pots** | Adjustable RGB gain reduction / brightness tuning for the RGBS output. |
| **SCART OUT** | RGB SCART output for CRT TVs or compatible devices with SCART RGB input. A 15 kHz 50/60 Hz video signal must be used for normal SCART CRT TVs. |
| **AUDIO IN to SCART** | 3.5 mm jack input routed to the SCART connector. |
| **L/R SWAP jumpers** | Allows left/right audio routing to be swapped if needed. |
| **KEYBOARD EMU header** | Pin header for simple USB keyboard emulation. Short an input pin to GND to emulate the configured key. |
| **GUNCON IN / sync connector** | RCA connector for GunCon / GunCon2 sync use. A correct 15 kHz CRT mode is still required. |
| **JammaMia / MegaAdapter connector** | Extension connector for JammaMia / MegaAdapter / racecab-related expansion. |

---

## Close-Up: Sync, GunCon, Keyboard Emulation, VGA Options

This area contains several important jumpers and helper connectors:

- GunCon sync connector
- Sync polarity selection
- Sync OK LED
- VGA HSYNC / CSync selection
- VGA 5V jumper
- Keyboard emulation pin header

![VideoAmp V5.2 close-up - sync, keyboard, VGA jumpers, GunCon connector](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-closeup-sync-keyboard-vga-jumpers.png?raw=1)

### Sync Polarity

The sync polarity jumper should match what your monitor/chassis expects.

Some monitors accept only a specific sync polarity. If the image does not lock, rolls, or behaves oddly, the sync polarity jumper is one of the first things to check.

### VGA OUT HSYNC / CSync Selection

The VGA output can expose either the original HSync or the combined CSync on the relevant VGA sync pin, depending on jumper setting.

This means the VGA output can be used as a normal RGBHV-style output, or as RGB with combined sync over the VGA connector for compatible downstream hardware.

This can be useful for special pass-through, EDID-related setups, monitoring, capture, or feeding a compatible external transcoder/encoder. Horizontal frequency protection applies to this output in either sync configuration when protection is enabled in firmware or through the onboard jumpers. It does not turn the VGA output into a scaler or transcoder.

### GunCon / GunCon2 Sync

The RCA GunCon connector is intended for GunCon / GunCon2 style sync use.

Important:

- Use a proper 15 kHz CRT mode.
- The lightgun must still be configured correctly in Batocera/emulator settings.
- The CRT must be compatible with the lightgun.
- The sync output does not replace calibration or input mapping.

---

## Close-Up: DIP Switches, RGB Gain, RGBS Output and Audio

This side of the board contains the RGBS screw terminal, DIP switches, RGB gain pots, audio input routing, and the extension connector area.

![VideoAmp V5.2 close-up - DIP switches, RGB gains, RGBS output and audio](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-closeup-dip-switches-rgb-gains-audio.png?raw=1)

### RGBS Output

The RGBS output is intended for direct connection to arcade monitors or other RGBS-compatible CRT setups.

The output includes:

```text
R
G
B
S / CSync
GND
```

Do not guess arcade monitor wiring. Always check the pinout for your specific chassis/cabinet.

### RGB Gain Pots

The R/G/B gain pots allow brightness/level adjustment for the RGBS output.

This is useful because many arcade monitors expect stronger RGB levels than normal PC VGA levels.

If the picture is too dim or too bright, adjust the monitor and VideoAmp carefully. Avoid using the VideoAmp gain controls to compensate for an incorrect video mode or badly configured emulator brightness.

### Audio to SCART and L/R Swap

The 3.5 mm audio jack is routed to the SCART output.

The L/R swap jumper area allows channel routing to be corrected if left and right audio are reversed.

![VideoAmp V5.2 close-up - audio input and JammaMia/MegaAdapter connector](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-closeup-audio-jammamia-adapter.png?raw=1)

---

## Power Inputs

VideoAmp uses 5V power.

Depending on the setup, power can be supplied through:

```text
USB / USB-C
DC IN screw terminal
VGA 5V jumper, if supported by the source device
```

For a stable setup, USB or the DC input is usually the cleanest option.

![VideoAmp V5.2 close-up - USB-C and DC 5V power inputs](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-closeup-usb-dc-power-inputs.png?raw=1)

### Powering VideoAmp and Connected Devices

VideoAmp itself supplies 5 V on VGA pin 9 of its **VGA OUT / Passthrough with EDID port**, including when powered by its own USB or DC IN supply. The incoming VGA signal does not need to carry 5 V for this output to supply power. This allows a compatible downstream encoder to receive power from VideoAmp, provided the supply and jumper configuration are suitable. The DP2VGA also provides 5 V on its own VGA output in its normal USB-powered configuration.

| Device | Power recommendation |
|---|---|
| DP2VGA | Suitable 5 V USB-C supply; normal USB-powered configuration |
| VideoAmp | Suitable 5 V supply through USB, DC IN or the VGA power input, as supported by the source and jumper configuration |
| AD723 encoder connected to VideoAmp VGA pass-through | VGA pin 9 power with `JVGA_VCC` closed, or separate suitable 5 V USB-C power with `JVGA_VCC` open |

For example, VideoAmp can power a downstream encoder from its own 5 V supply, even when the source DAC does not provide suitable VGA pin 9 power:

```text
Compatible analog RGBHV source
        |
    VideoAmp VGA IN
        |
    VideoAmp <--- 5 V USB or DC IN supply
        |
    VGA pass-through (RGBHV + 5 V on pin 9)
        |
    AD723 encoder (JVGA_VCC closed)
```

Alternatively, where the source and jumper configuration support powering VideoAmp from VGA, the signal and power path can be arranged as follows:

```text
DP2VGA (USB-C 5 V power)
        |
    VGA RGBHV + 5 V on pin 9
        |
    VideoAmp VGA IN
        |
    VideoAmp VGA pass-through
        |
    VGA RGBHV + 5 V on pin 9
        |
    AD723 encoder (JVGA_VCC closed)
```

With the regular VideoAmp V5.2, it is highly recommended to leave SCART OUT disconnected when using the VGA pass-through port. If both outputs are needed simultaneously, explicitly order the V5.2 Pro, which has the extra amplification for this purpose.

The DP2VGA also offers an alternate VGA-side supply configuration via `J_POWER`. Do not use its USB power input at the same time in that configuration. Follow the DP2VGA board instructions for the exact revision.

> [!WARNING]
> Disconnect power before changing jumpers. Do not connect independent 5 V supplies together through VGA pin 9 or backfeed the DAC, GPU or other equipment. 5 V power output on VGA pin 9 is available only through the VideoAmp VGA pass-through port. Ensure the chosen source and power path can supply the total current required by the connected devices. A maximum current rating for the complete chain is not specified here.

See the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) and [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) pages for their respective power instructions.

---

## DIP Switches and Frequency Protection

VideoAmp includes configurable horizontal frequency protection.

This is one of the most important safety features of the board.

When frequency protection is enabled in firmware or through the onboard jumpers, it applies to **all video outputs**, including SCART OUT, RGBS outputs and VGA OUT / Passthrough with EDID. This also applies when the VGA output is set to original HSync rather than combined CSync. If the incoming horizontal frequency is outside the selected range, VideoAmp blocks the sync signal from reaching the CRT. Without sync, the monitor should not lock onto the unsafe signal.

### DIP Switch Functions

| DIP switch | Function |
|---|---|
| **DIP1** | Frequency filter select bit 0 |
| **DIP2** | Frequency filter select bit 1 |
| **DIP3 / KEYB** | Keyboard emulation on/off at boot |
| **DIP4 / RESET** | Reset configuration at boot |

### DIP1 / DIP2 Filter Selection

| DIP1 | DIP2 | Filter | Typical signal range |
|---|---|---|---|
| OFF | OFF | Filter 1 | Default 15 kHz |
| ON | OFF | Filter 2 | Default 24 kHz |
| OFF | ON | Filter 3 | Default 31 kHz |
| ON | ON | Filter 4 | No limit / wide range, depending on configuration |

Typical default-style filter values from the VideoAmp readme:

| Filter | Min freq | Max freq | Typical use |
|---|---:|---:|---|
| Filter 1 | 14500 | 16800 | 15 kHz arcade / RGB SCART TV |
| Filter 2 | 23500 | 26000 | 24 kHz medium-resolution arcade |
| Filter 3 | 28500 | 32000 | 31 kHz arcade / VGA CRT |
| Filter 4 | 0 | 80000 | Wide / no-limit testing mode |

> For a 15 kHz-only CRT, do **not** use a wide/no-limit filter as the normal setting.

### SYNC OK LED

The **SYNC OK** LED should light when the selected filter accepts the current horizontal frequency.

If the board is powered but the CRT has no image, this LED is an important troubleshooting clue.

> [!WARNING]
> Frequency protection must be enabled in firmware or through the onboard jumpers, and the selected range must match the connected CRT. It applies to all video outputs, including VGA pass-through with original HSync selected. Protection is not a substitute for configuring the source for CRT-safe timings.

---

## EDID Emulation

VideoAmp includes an EDID emulator that can make the board appear as a programmable VGA monitor to the PC.

When the VideoAmp VGA input is connected, the PC can read monitor identification data through the VGA DDC pins. VideoAmp can then report the modes stored in its internal EDID data.

This is useful for systems that do not already have a CRT-friendly EDID workflow.

### Important Batocera Note

For **Batocera CRT Script**, you normally do **not** need to use the VideoAmp EDID function.

Batocera CRT Script already creates and applies an EDID binary file on the selected output connector. That means Batocera can expose the required CRT modes without relying on the VideoAmp EDID memory.

Recommended Batocera approach:

```text
Use Batocera CRT Script for EDID / modelines / monitor profile
Use VideoAmp for analog output, RGB amplification, sync, and protection
```

In this setup, the VideoAmp EDID function can be disabled in the companion app if you want.

### Optional Single-Resolution EDID for Boot / Default Display

One practical optional use is to flash only **one safe resolution** to the VideoAmp EDID emulator.

This can be useful if you want to see text output, error messages, or logs during early boot after BIOS POST, before the operating system has fully applied its normal CRT setup.

Examples:

```text
15 kHz setup: one safe 15 kHz mode
31 kHz setup: one safe 31 kHz mode
```

This is a convenience feature only. It is not required for normal Batocera operation, and it is not an upgrade over software that already handles EDID/modelines properly.

### EDID Passthrough with the DP2VGA

The [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) supports EDID passthrough from compatible downstream VGA equipment. When VideoAmp's optional EDID emulator is enabled, the GPU can read its display identification data through the DAC over DisplayPort.

```text
Video path: GPU -> DisplayPort -> DP2VGA -> VGA -> VideoAmp -> CRT
EDID path:  GPU <- DisplayPort <- DP2VGA <- VGA DDC <- VideoAmp
```

The CRT does not need to provide its own EDID for VideoAmp to advertise its configured EDID. This is particularly useful for RGB SCART and arcade CRTs that do not provide VGA-style display identification.

For Batocera CRT Script, there are still two separate functions:

- **Hardware EDID:** VideoAmp can optionally provide one safe default/boot mode to the GPU through the DP2VGA, including before Batocera applies its own EDID, where the system firmware supports this.
- **Software EDID:** Batocera CRT Script generates and applies an EDID on the selected output connector. Its monitor profile and Switchres configuration continue to control the normal CRT workflow.

Using a minimal safe hardware EDID for early boot and letting Batocera handle normal mode selection is a valid combination. Neither EDID guarantees that the BIOS will output a safe mode, that the driver will accept every modeline, or that an unsupported scan rate will be converted to a safe one.

If using native analog output, a DAC is not required. If using another DAC, verify its EDID passthrough capabilities rather than assuming they match the DP2VGA.

### Windows / CRT Emudriver / VMMaker Note

For **Windows** with a supported **AMD dGPU** using **CRT Emudriver**, **VMMaker** is normally the recommended tool for EDID emulation, modelist generation, CRT-safe mode installation, and CRT Emudriver / Switchres integration.

In this workflow, VideoAmp should be treated primarily as the hardware interface in the signal chain, while VMMaker and CRT Emudriver handle the software-side mode management.

For CRT Emudriver users, the main VideoAmp benefits are:

```text
RGB video amplification
Physical monitor/load detection convenience
H/V sync to combined sync handling
Configurable frequency protection
SCART RGB / RGBS / VGA output options
GunCon / GunCon2 sync support
Other hardware convenience features
```

The VideoAmp EDID function can still be used deliberately, but it is optional. It is not required as a replacement for VMMaker, and it should not be treated as an upgrade over CRT Emudriver's normal software workflow.

A simple rule is:

```text
For CRT Emudriver + VMMaker users, use VMMaker for EDID/modelist generation by default.
Use VideoAmp EDID only if you have a specific reason for that workflow.
Avoid duplicating mode-management in multiple places unless you know exactly why you need it.
```

This note is specific to:

```text
Windows
Supported AMD dGPU
CRT Emudriver
VMMaker / Switchres workflows
```

It should not be generalized to stock Windows drivers, NVIDIA, Intel, or Linux/Batocera setups.

For the full Windows workflow, see the dedicated VideoAmp wiki pages linked near the bottom of this page.

### What EDID Can Do

EDID can tell the GPU that a monitor supports modes such as:

```text
1280x240p@60
1024x384p
640x480i
320x240p@120
```

The GPU/driver then decides whether those modes are accepted and exposed to the OS.

### What EDID Cannot Do

EDID cannot force a GPU to output something that the GPU or driver refuses to support.

Possible limitations:

- GPU minimum pixel clock limits
- HDMI / adapter timing limitations
- Driver filtering of interlaced modes
- Adapter EDID passthrough limitations
- OS-specific modeline handling
- Laptop GPU/display mirroring behavior
- BIOS/UEFI behavior before the OS loads

For Batocera and GroovyArcade on supported AMD hardware, interlaced output support normally comes from the included AMD kernel patches, not from the VideoAmp EDID function itself.

---

## Companion App

VideoAmp is configured using a Windows companion application.

The companion app can be used to:

- Connect to the board over USB
- Read current board status
- Show the measured horizontal frequency
- Show DIP switch/filter status
- Show whether HSync is enabled for output
- Enable, disable, or configure the VideoAmp EDID function
- Import modelines
- Write EDID data to the board
- Configure frequency protection filters
- Enable or disable the optional lowpass video filter
- Configure keyboard emulation
- Update firmware
- Reset the board configuration
- Trigger a video/GPU restart on supported systems

Once the board has been configured, the settings are stored in flash memory. You do not need to keep the companion app open during normal use.

### Board Status Window

The status page shows useful troubleshooting information such as:

```text
Board information
Current horizontal frequency
DIP value
HSync active state
Read EDID counter
```

### EDID Configuration Window

The EDID page allows you to select predefined modes or use custom modelines.

For a normal Batocera CRT Script setup, you can leave the VideoAmp EDID disabled and let Batocera provide its own EDID binary on the output connector.

If you want early boot text/log visibility, you can optionally write a very small EDID with only one safe resolution.

A custom EDID can be built by importing modelines from a text file or from tools such as VMMaker.

### Frequency Filter Window

The filter page allows the four filter banks to be configured manually.

The filters can be selected by DIP1/DIP2 or forced active using the companion app's **Always On** option.

This is useful for multi-sync/tri-sync monitors where several scan-rate ranges should be accepted at the same time.

### Optional Lowpass Video Filter (V5.2+)

The companion app also includes an optional **Lowpass video filter** setting.

According to **njz3**, this option enables the lowpass filter inside the **THS7375** video amplifier. This limits the video bandwidth to roughly **6 MHz**, giving a filtering effect similar to what a **JammaSD** can provide.

This was added for difficult noise cases, such as a setup with an **Astro City** cabinet and **JammaMia** where visible EMC-style noise appeared in the video signal. In that case, the underlying cause was eventually traced back to the power supply and bad capacitors, not the VideoAmp itself.

Important points:

```text
Lowpass video filter: disabled by default
Available on boards since V5.2
Useful for troubleshooting noisy video / EMC-style interference
Not required for normal clean setups
```

Use this option only when needed. It can help hide or reduce high-frequency noise, but because it lowers video bandwidth, it may also slightly soften the picture.

If enabling the lowpass filter improves the image, also check the rest of the setup:

```text
Power supply condition
Bad or aging capacitors
Grounding
Cable shielding
Cabinet wiring
Nearby EMI / EMC noise sources
```

The lowpass filter should be treated as a troubleshooting and compatibility option, not as a replacement for fixing a noisy power supply or poor grounding.

---

## Modelines and EDID Limits

VideoAmp can import modelines in normal modeline text format.

Example:

```text
Modeline "640x240p59.93Hz (15.7kHz)" 12.31 640 662 719 784 240 244 247 262 -hsync -vsync
```

The word `Modeline` is optional in the VideoAmp readme example.

Older V1/V2 boards can store a more limited number of modelines. V3 and newer boards can store more. The practical number of modes that the OS/GPU actually reads also depends on the GPU driver and EDID limits.

For setups where VideoAmp is intentionally used as the main EDID provider, a carefully selected set of super resolutions can be better than trying to store every possible native resolution in the VideoAmp EDID.

For **Batocera CRT Script**, this section is mostly optional because Batocera can generate and apply its own EDID binary file on the output connector. In that case, keep the VideoAmp EDID simple or disabled and let Batocera manage the available modes.

For **Windows CRT Emudriver**, do not treat VideoAmp EDID modeline storage as a replacement for VMMaker. VMMaker already handles EDID emulation and modelist generation at the software/driver level.

---

## Super Resolutions

Modern GPUs often have a minimum pixel clock limit. Very low native resolutions such as 320x240 can be difficult or impossible for some GPUs to output directly.

The usual workaround is to use super resolutions.

Examples:

```text
1280x240p
1920x240p
2560x240p
2560x256p
2560x264p
2560x288p
```

These keep the correct vertical resolution and scan rate, but increase the horizontal pixel count so the pixel clock is high enough for the GPU.

The emulator then stretches the image horizontally.

> Super resolutions are not 4:3 modes by themselves.  
> The emulator must stretch the picture horizontally to restore the correct aspect ratio.

Avoid vertical stretching if you want sharp pixels and correct CRT-style output.

### Linux / X11 / Frontend Caveat - Super Resolutions Are Not a Universal Workaround

Super resolutions are very useful, but they are not a complete replacement for proper low-resolution and interlaced output in a full Linux CRT setup.

This limitation is **not Batocera-only**. It also applies to GroovyArcade and to other Linux CRT setups using **X11/Xorg** or **KMS/X11**, even when the AMD 15 kHz / interlaced kernel patches are present.

The AMD kernel patches make proper low-resolution, 15 kHz, and interlaced timings possible on supported AMD hardware. They do **not** make every frontend, standalone emulator, port, or desktop application understand how to present a `2560x240`, `1280x240`, or similar super-resolution desktop correctly.

Super resolutions work best in software that knows how to handle them correctly, especially workflows around:

```text
MAME / GroovyMAME
RetroArch
```

Those programs can render the game at the correct internal size and stretch the picture horizontally to restore the correct aspect ratio.

Everything in between still matters, including:

```text
EmulationStation
Attract-Mode Plus frontend layouts
standalone emulators
ports
native Linux games
Wine / Windows games
Flatpak applications
```

GroovyArcade uses [Attract-Mode Plus](https://github.com/oomek/attractplus) as its frontend. That does not change the general limitation: if the frontend or application is not super-resolution-aware, it may simply see the super resolution as the real desktop resolution.

You can sometimes make a frontend fit with XRandR scaling, but that normally introduces bilinear filtering. For clean CRT output, that is not a good replacement for a proper AMD Linux interlaced / low-resolution capable output path.

On Windows, some NVIDIA dGPU setups can partly work around this with GPU scaling. That is useful in some cases, but it should be treated as a separate GPU-scaling workaround, not as the same thing as proper low-resolution and interlaced CRT output on supported AMD Linux hardware.

---

## Recommended Resolution Examples

These examples come from the VideoAmp documentation and common CRT workflows. Resolution names alone do not establish the horizontal scan rate: refresh rate, interlace and total timing parameters also matter. Verify the actual modeline and the CRT's supported range before use.

| Scan rate | Example mode | Typical use |
|---|---|---|
| 15 kHz | `1280x240p` | 16:3 super-wide picture for MAME, Model 2, Supermodel, Flycast |
| 24 kHz | `1024x384p` | 8:3 stretched picture, Model 2, Supermodel, Flycast, some TeknoParrot games |
| 24 kHz | `1024x768i` | 4:3 interlaced medium-resolution picture |
| 24 kHz | `1024x768i MS9` | Similar to above, mainly for Nanao MS9-29 medium-res use |
| 31 kHz | `640x480p` | 4:3 progressive picture for Naomi / Lindbergh style use |
| 31 kHz | `1280x480i` | 4:3 interlaced picture for high-res PC/arcade use |
| 31 kHz | `320x240p@120Hz` | 4:3 low-res style output for standard PC CRT monitors |

---

## Using VideoAmp with Batocera CRT Script

For Batocera CRT Script users, VideoAmp should be treated primarily as an advanced analog CRT interface with sync protection.

In a normal Batocera setup, you should usually let **Batocera CRT Script** handle:

```text
EDID binary generation
Output connector EDID assignment
Modelines
Monitor profile
Switchres integration
Interlaced mode support on patched AMD kernels
```

And let **VideoAmp** handle:

```text
RGB video amplification
H/V sync to combined sync output
Sync polarity selection
15 / 24 / 31 kHz frequency protection
SCART RGB / RGBS arcade monitor output
```

A good Batocera setup order is:

```text
1. Identify your CRT type: 15 kHz, 24 kHz, 31 kHz, or tri-sync.
2. Use native VGA / DVI-I analog where available, or a supported DisplayPort-to-VGA DAC (preferably njz3 DP2VGA) on supported AMD hardware.
3. Configure the VideoAmp frequency filters to match the CRT.
4. Decide whether to disable VideoAmp EDID or flash only one safe boot/log resolution.
5. Configure Batocera CRT Script to generate/apply the EDID binary on the output connector.
6. Configure the correct Batocera/Switchres monitor profile.
7. Connect the PC/GPU to VideoAmp.
8. Test safe known modes before relying on dynamic switching.
```

For supported AMD dGPU/APU Linux setups with the interlaced kernel patches, do **not** use HDMI as the CRT output path. Use native analog output where available, or a supported DisplayPort-to-VGA DAC as documented in the Batocera CRT Script DAC page.

For details on the preferred DAC and supported alternatives, see [Digital to Analog (DAC)](Digital-to-Analog-(DAC)).

> VideoAmp can provide a minimal safe hardware EDID for early boot while Batocera applies its own EDID for normal operation. Avoid maintaining two independent full modelists unless there is a specific reason. Always use the appropriate CRT monitor profile and follow the [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).

### 15 kHz Arcade Monitor / RGB SCART TV

Use only 15 kHz modes.

Examples:

```text
1280x240p
2560x240p
2560x256p
2560x264p
2560x288p
640x480i
```

Recommended filter:

```text
Filter 1 / 15 kHz
```

For Batocera, these modes should normally come from the Batocera-generated EDID and Switchres configuration, not from the VideoAmp EDID memory.

### 24 kHz Medium-Resolution Arcade Monitor

Use 24 kHz modes only if your monitor/chassis supports them.

Examples:

```text
1024x384p
1024x768i
```

Recommended filter:

```text
Filter 2 / 24 kHz
```

### 31 kHz Arcade Monitor / PC CRT

Use 31 kHz modes.

Examples:

```text
640x480p
1280x480i
320x240p@120Hz
```

Recommended filter:

```text
Filter 3 / 31 kHz
```

### Tri-Sync Monitor

For tri-sync monitors, allow only modes the monitor can safely handle.

Typical scan rates:

```text
15 kHz
24 kHz
31 kHz
```

You can either select the matching filter with DIP switches or configure multiple filters in the companion app, depending on how you want to use the monitor.

For Batocera CRT Script, the actual mode list should normally be controlled by the Batocera-generated EDID and monitor profile.

---

## VideoAmp and Switchres

VideoAmp and Switchres solve different parts of the CRT output problem.

VideoAmp:

```text
Optionally stores/reports EDID modes if you choose to use that feature
Amplifies RGB
Combines sync
Filters unsafe horizontal frequencies
Provides useful hardware connection options
```

Switchres:

```text
Chooses the best video mode for each game/emulator
Generates/selects modelines
Handles refresh rate logic
Switches display modes
```

VideoAmp does not know which game is running. It does not know whether Batocera launched RetroArch, GroovyMAME, Flycast, Supermodel, Model 2, or anything else.

Game-specific mode selection must be handled by Batocera, Switchres, GroovyMAME, RetroArch, or emulator-specific scripts.

---

## GroovyMAME Notes

For GroovyMAME, VideoAmp and Switchres still solve different parts of the CRT output problem.

On **Windows with a supported AMD dGPU + CRT Emudriver**, the ideal path is normally:

```text
Use VMMaker / CRT Emudriver for EDID emulation, modelist generation, and mode installation
Use GroovyMAME / Switchres for game-specific mode selection
Use VideoAmp for analog RGB output, amplification, combined sync, protection, and connector convenience
```

In this setup, VideoAmp EDID is optional rather than a replacement for VMMaker. VMMaker already handles the EDID/modelist work at the OS/software level.

If a user intentionally wants to use VideoAmp as the main EDID provider anyway, that is possible, but it is an optional alternative workflow rather than the normal recommended CRT Emudriver path.

In a **Batocera** or **GroovyArcade** setup, you normally do **not** need the VideoAmp EDID emulator to provide all available modes. Both distributions already include the AMD kernel patches needed for interlaced mode support, and the system can use its own EDID/modeline workflow.

Recommended approach for Batocera / GroovyArcade:

```text
Use the distribution's EDID/modeline/Switchres setup for video modes
Use VideoAmp for analog RGB output, combined sync, gain, and protection
```

Important points:

- Enable Switchres where appropriate.
- Use a correct monitor profile.
- Use super resolutions where they make sense.
- Use horizontal stretching, not vertical stretching.
- Keep VideoAmp frequency filters matched to the CRT scan-rate limits.
- Avoid having VideoAmp EDID, VMMaker, GroovyArcade, Batocera-generated EDID, or other EDID/mode systems all trying to manage the same display path unless you know exactly why you need that.

If you are using VideoAmp as the main EDID provider outside the normal Batocera/GroovyArcade/VMMaker workflow, then you can load a useful set of EDID modes into the board and allow Switchres to choose between those system modes.

Example 15 kHz EDID set idea for that optional workflow:

```text
2560x224@60
2560x240@60
2560x256@59
2560x264@58
2560x264@57
2560x288@50
640x480i@60
```

The exact list depends on your games, CRT, GPU, driver, and emulator setup.

---

## RetroArch Notes

For RetroArch, VideoAmp can be used with fixed CRT modes or with CRT SwitchRes workflows, depending on your Batocera setup.

Common super-resolution examples:

```text
1280x240p
1920x240p
2560x240p
```

Make sure RetroArch scaling is configured so the image is stretched horizontally to the correct aspect ratio.

---

## SCART TV Usage

For a normal RGB SCART CRT TV:

```text
PC VGA output -> VideoAmp VGA IN -> VideoAmp SCART OUT -> CRT TV RGB SCART input
```

Recommended rules:

- Treat normal SCART TVs as 15 kHz only.
- Use the 15 kHz filter.
- Use only 15 kHz modes.
- Connect PC audio to the VideoAmp audio input if you want sound over SCART.
- Make sure the TV is in RGB/AV mode.

Do not feed 24 kHz or 31 kHz to a normal 15 kHz SCART CRT TV.

---

## Using VideoAmp Before External Transcoders / Encoders

VideoAmp is not a transcoder or encoder by itself, but it can be useful as the RGB/sync stage before another compatible analog device.

Possible examples:

```text
VideoAmp SCART OUT -> SCART RGB input on a Component video transcoder
VideoAmp SCART OUT -> SCART RGB input on an RGB to S-Video/Composite encoder
VideoAmp VGA OUT as RGBHV -> VGA input on a compatible transcoder
VideoAmp VGA OUT as RGB + CSync -> HD15/RGBS input on compatible hardware
```

This can make VideoAmp useful in more setups than only direct arcade monitor or direct RGB SCART TV connections.

Important checks:

- The external device must accept the signal format you are feeding it: SCART RGB, RGBS, or VGA/RGBHV.
- The external device must support the scan rate: 15 kHz, 24 kHz, 31 kHz, or whatever mode you are using.
- Sync format and polarity still matter.
- VideoAmp does not convert the signal to Component, S-Video, or Composite by itself. The downstream device performs that conversion.
- If using a 15 kHz-only CRT or encoder/transcoder, keep VideoAmp frequency protection configured accordingly.

For examples of compatible adapter categories and related hardware, see: [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders).

### Using the njz3 AD723 Encoder

The [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) is the preferred S-Video and Composite (CVBS) encoder for new CRT setups. It accepts native 15 kHz analog RGB with RGBHV or appropriately configured RGBS sync. VideoAmp can be placed before it when VideoAmp's analog interface or output options are needed.

```text
Native VGA / DVI-I analog or DP2VGA
        |
    VideoAmp VGA IN
        |
    VideoAmp VGA OUT (RGBHV)
        |
    njz3 AD723 encoder <--- VGA pin 9 or separate 5 V USB-C power
        |
    S-Video or Composite (CVBS)
        |
    Compatible CRT TV
```

- Use a native 15 kHz source and a PAL/NTSC selection matching the actual source timings and CRT capabilities.
- For RGBHV, select original HSync at VideoAmp VGA OUT and keep the encoder in its normal separate-sync configuration. If using RGBS instead, follow the encoder's `J_VSYNC` instructions and confirm compatible sync levels.
- Use suitable VGA-level RGB and correct termination. Do not feed amplified arcade-level RGB directly into the encoder. A passive connector adapter does not correct incompatible RGB or sync levels.
- Close `JVGA_VCC` when powering the encoder through the VideoAmp VGA pass-through port with a suitable 5 V source. Leave `JVGA_VCC` open when using the encoder's own USB-C power input. See [Powering VideoAmp and Connected Devices](#powering-videoamp-and-connected-devices).
- On the regular V5.2, leave SCART OUT disconnected when using VGA pass-through. For simultaneous SCART and VGA output, request the Pro model when ordering.
- Enable VideoAmp frequency protection in firmware or through the onboard jumpers and select the correct 15 kHz range. Protection covers VGA pass-through in both sync configurations, as well as the other video outputs. Always ensure the GPU itself is producing safe 15 kHz timings.

VideoAmp is not required if the source already provides suitable RGBHV. The DP2VGA can connect directly to the AD723 encoder and, in that direct arrangement, can also supply the encoder's power through VGA pin 9 when configured as documented in the respective pages.

### Wireless RF Broadcasting

The AD723 encoder can also supply Composite video to a compatible analog RF modulator or transmitter. This allows a native CRT-compatible signal to be received by a television through its RF/antenna input where suitable.

```text
Native 15 kHz RGB -> AD723 encoder -> CVBS -> RF modulator / transmitter -> CRT TV
```

VideoAmp is optional in this signal path. Select an appropriate TV colour standard and RF system; the encoder and RF equipment do not make an incompatible source scan rate safe. Connect audio separately to the RF equipment if required. See [Wireless RF Broadcasting](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF) for connection options and equipment details.

---

## Arcade Monitor Usage

For an arcade monitor:

```text
PC VGA output -> VideoAmp VGA IN -> RGBS OUT -> arcade monitor/chassis
```

Recommended rules:

- Identify the monitor/chassis first.
- Confirm whether it is 15 kHz, 24 kHz, 31 kHz, or tri-sync.
- Configure filters before connecting valuable CRT hardware.
- Use the RGB gain pots carefully.
- Verify sync polarity.
- Do not guess the chassis pinout.

---

## PC CRT / 31 kHz Usage

VideoAmp can also be useful with VGA CRT monitors and 31 kHz workflows.

Possible examples:

```text
640x480p@60
1280x480i
320x240p@120Hz
```

The `320x240p@120Hz` mode is especially interesting for PC CRT users because it can provide a low-resolution progressive look while staying in a 31 kHz-compatible range.

---

## Adapter Compatibility

Adapter compatibility depends on what you are trying to use VideoAmp for.

There are two different situations that should not be mixed together:

```text
1. General VideoAmp EDID passthrough / non-Batocera use
2. Batocera / GroovyArcade CRT output on supported AMD hardware
```

### General VideoAmp EDID Passthrough

Native VGA is the simplest and cleanest path because it carries analog RGBHV and VGA DDC/EDID lines directly.

For systems without native VGA, the adapter must pass EDID correctly if you want to use the VideoAmp EDID emulator.

Possible general paths:

```text
Native VGA -> VideoAmp
DVI-I to VGA -> VideoAmp
njz3 DP2VGA (DisplayPort to VGA with EDID passthrough) -> VideoAmp
HDMI to VGA with proper EDID passthrough -> VideoAmp
```

Important warnings for the general EDID workflow:

- Many DisplayPort/HDMI to VGA adapters do not pass EDID correctly.
- Some adapters only pass a small EDID block.
- Some adapters advertise EDID support but still fail with larger/custom EDID data.
- Some DisplayPort adapters may limit how many detailed timings can be read.
- HDMI-to-VGA EDID passthrough may be possible with specific adapters or modifications, but this is not the recommended Batocera AMD Linux path.

### Batocera / GroovyArcade AMD Linux Output Path

For supported AMD dGPU/APU setups using the Linux AMD 15 kHz / interlaced kernel patches, the recommended digital output path is:

```text
AMD DisplayPort output -> njz3 DP2VGA -> VideoAmp VGA IN -> compatible CRT output
```

Do **not** use HDMI as the CRT output path for this workflow.

HDMI is poorly suited for proper low-resolution analog CRT output on PC because of its pixel-clock and timing limitations. Even if a HDMI-based workaround appears to output something, it usually pushes the setup toward super resolutions and non-interlaced modes, which only a limited set of emulators handle cleanly.

For Batocera CRT Script on supported AMD hardware, the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is the preferred DAC. CableDeconn, Cable Matters and biaze remain supported alternatives in their documented configurations. See [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for the supported models and differences in VGA pin 9 power delivery and EDID capabilities.

The USB-C connector on the DP2VGA is for 5 V power, not video input. A handheld with USB-C DisplayPort Alt Mode needs a compatible DisplayPort output adapter or dock before the DP2VGA.

---

## Linux / Batocera Notes

VideoAmp EDID support is not Windows-only, but for Batocera CRT Script it is normally not required.

Batocera CRT Script can generate an EDID binary file and apply it directly to the selected output connector. Batocera and GroovyArcade also already include the AMD 15 kHz / interlaced kernel patches for supported AMD dGPUs/APUs.

So for a normal supported AMD-based Batocera or GroovyArcade CRT setup:

```text
VideoAmp EDID: optional / can be disabled
Batocera or GroovyArcade: handles EDID, modelines, Switchres, and interlace support
VideoAmp hardware: handles analog RGB, sync, gain, and frequency protection
Output path: native analog or supported DisplayPort-to-VGA DAC, not HDMI
```

The AMD Linux interlaced kernel patch workflow can be seen as the modern open-source Linux evolution of the old Windows CRT Emudriver idea: the driver/kernel side makes low-resolution, 15 kHz, and interlaced timings usable, while Switchres and the frontend/emulators choose the correct modes.

Things to watch for:

- The GPU still needs a proper driver.
- Generic fallback drivers may only expose generic VESA modes.
- Some modern GPUs/drivers may still filter interlaced modes.
- Recent NVIDIA drivers may reject or hide some interlaced modes.
- Linux may interpret interlaced vertical timings differently than Windows/macOS.
- EDID changes may require a hotplug/re-detect event.
- On some setups, unplugging/replugging VGA or restarting the graphics stack may be required.
- DisplayPort/HDMI-to-VGA adapters may not pass EDID correctly if you choose to use the VideoAmp EDID function.
- HDMI is not the recommended or supported CRT output path for the Batocera/GroovyArcade supported AMD Linux workflow.

For Linux interlaced modes written into the VideoAmp EDID, the VideoAmp documentation mentions using the **2x VField** option. This is mainly relevant when you are intentionally using the VideoAmp EDID as the mode source.

---

## BIOS / Boot Screen Behavior

Whether the BIOS/UEFI screen appears correctly depends on the GPU, firmware, adapter, and the EDID modes available at that moment.

For Batocera CRT Script, the main EDID is normally generated and applied by Batocera after the system has started. That means very early firmware/BIOS behavior is still hardware-dependent.

One optional use for the VideoAmp EDID emulator is to flash only **one safe resolution**. This may help show text output, errors, or logs after BIOS POST and during early boot before the normal Batocera CRT setup is fully active.

Examples:

```text
15 kHz-only CRT: flash one safe 15 kHz mode
31 kHz CRT: flash one safe 31 kHz mode
```

This is a convenience feature, not a requirement.

Do not assume every PC will show a CRT-safe BIOS screen. For 15 kHz-only CRTs, keep normal CRT safety precautions in place.

---

## DOS and Very Old OS Limitations

VideoAmp relies on EDID / plug-and-play behavior.

Very old DOS-era software and hardware may not use EDID in the same way modern operating systems and GPU drivers do.

For DOS-heavy builds, VideoAmp should not automatically be treated as a replacement for ArcadeVGA or ATOM-15 style firmware approaches.

---

## Troubleshooting

### No image on the CRT

Check:

- Is VideoAmp powered?
- Is the PC outputting the expected mode?
- Is the selected filter correct?
- Is the horizontal frequency inside the selected range?
- Is the **SYNC OK** LED lit?
- Is the sync polarity correct?
- Is the CRT connected to the correct output?
- Is the arcade monitor wired correctly?

### The mode does not appear in Batocera / Linux

If you are using **Batocera CRT Script**, first check the Batocera side:

- Was the EDID binary generated correctly?
- Was it applied to the correct output connector?
- Is the correct monitor profile selected?
- Does `xrandr` show the expected modes?
- Is Batocera using the expected GPU/output?
- Are you using a GPU/driver that supports the requested modes?

Only check the VideoAmp EDID contents if you intentionally chose to use the VideoAmp EDID function.

If you are using a supported AMD dGPU/APU with Batocera or GroovyArcade, also confirm that you are using a supported output path. For modern AMD digital outputs, that normally means DisplayPort through a known-good DP-to-VGA DAC, not HDMI.

### VideoAmp EDID is enabled but Batocera modes look wrong

In a Batocera CRT Script setup, avoid having two different EDID systems fighting each other.

Recommended fix:

```text
Disable VideoAmp EDID
or
Flash only one safe boot/log resolution to VideoAmp
then
Let Batocera CRT Script manage the real EDID/modes on the output connector
```

### Interlaced modes do not appear

Possible causes:

- GPU driver filters interlaced modes.
- Modern GPU does not support interlace.
- NVIDIA driver rejects interlaced modes.
- Linux timing interpretation differs from Windows/macOS.
- The modeline may need to be written using the correct Linux/interlace option if using VideoAmp EDID.

For Batocera and GroovyArcade on AMD hardware, interlaced mode support should normally be provided by the included AMD kernel patches.

### Visible video noise / EMC-style interference

If the image has visible noise, shimmer, interference, or EMC-style artifacts, check the physical setup first:

```text
Power supply condition
Bad or aging capacitors
Grounding
Cable shielding
Cabinet wiring
Nearby EMI / EMC noise sources
```

On VideoAmp V5.2 and newer boards, you can also try the companion app's **Lowpass video filter** option.

This enables the lowpass filter inside the THS7375 video amplifier and limits video bandwidth to roughly 6 MHz. It can reduce certain types of high-frequency noise, but it may also slightly soften the picture.

If the lowpass filter helps, treat that as a useful clue. The real cause may still be outside the VideoAmp, such as a noisy power supply or bad capacitors.

### Image is horizontally squeezed or has borders

This is common with super resolutions.

Fix it in the emulator or GPU scaling settings:

- Enable horizontal stretch in the emulator.
- Use correct aspect ratio options.
- Do not vertically stretch the image.
- Adjust CRT geometry only after the video mode is correct.

### EDID works over native VGA but not through an adapter

The adapter probably does not pass EDID correctly or only exposes a limited EDID block.

This matters mainly if you are using the VideoAmp EDID function.

Try:

- Native VGA
- The njz3 DP2VGA, which supports downstream EDID passthrough; check the VGA cable carries the DDC lines
- A smaller EDID with fewer modelines
- Another GPU/output

If the VideoAmp hardware EDID is enabled but not detected through the DP2VGA, also confirm that both boards are powered, the DisplayPort and VGA cables are seated, and the DP2VGA's HPD and power LEDs indicate the expected state. A lit HPD LED does not guarantee that every EDID read or link operation has succeeded.

When using a Batocera-supplied EDID, the displayed EDID in the OS may be the software override rather than the EDID stored in VideoAmp. Check which EDID is actually in use before diagnosing passthrough.

### No picture or power on a downstream AD723 encoder

- Confirm the encoder is receiving suitable 5 V power. If using VGA pin 9 power, connect it through VideoAmp's VGA pass-through port and close `JVGA_VCC`. If using a separate USB-C supply for the encoder, leave `JVGA_VCC` open. Check the source and power jumper configuration.
- Confirm a 15 kHz source timing and the correct PAL/NTSC selection.
- Check VideoAmp VGA OUT is configured for RGBHV, or confirm the encoder's `J_VSYNC` configuration if using RGBS.
- Confirm appropriate RGB levels, input termination and sync levels. Do not use an unattenuated arcade-level RGB output.
- If a regular V5.2 has both SCART and VGA pass-through connected, disconnect SCART OUT to rule out signal loading. Use the Pro model if both ports are required simultaneously.
- Check that frequency protection is enabled and configured for the intended 15 kHz signal.

---

## Pros

- Very flexible PC-to-CRT interface
- RGB amplification for arcade monitor levels
- Combined sync output
- Selectable sync polarity
- Configurable 15/24/31 kHz protection filters covering all video outputs when enabled
- 5 V supplied by VideoAmp on VGA pin 9 of the VGA OUT port
- Simultaneous SCART and VGA pass-through output with the V5.2 Pro model
- Optional lowpass video filter for difficult/noisy setups
- RGB SCART output
- RGBS arcade monitor output
- Can feed compatible downstream transcoders / encoders that accept SCART RGB, RGBS, or VGA/RGBHV input
- Optional EDID / monitor-detection feature for workflows that intentionally need it, or for early boot/log visibility
- Useful with Intel, AMD, and NVIDIA when the GPU/driver accepts the modes
- Pairs well with Batocera/GroovyArcade on supported AMD hardware using native analog or the preferred njz3 DP2VGA; other supported DACs remain options
- Works with Batocera, GroovyMAME, RetroArch, Switchres, and other CRT workflows
- No frame-buffer/scaler latency
- Can import modelines when intentionally using VideoAmp as an EDID provider
- Optional keyboard helper inputs
- GunCon / GunCon2 sync support
- JammaMia / MegaAdapter extension support

---

## Cons / Limitations

- Not a scaler or downscaler
- Not a transcoder; external hardware is required for Component, S-Video, or Composite conversion
- Does not magically make every GPU output every mode
- Requires correct CRT-safe modelines
- Requires a GPU/driver that accepts the requested modes
- VideoAmp EDID is normally not needed as the primary EDID provider in a Batocera CRT Script setup
- In CRT Emudriver + VMMaker setups, VideoAmp EDID is optional because VMMaker already handles EDID emulation and modelist generation
- Adapter EDID passthrough depends on the DAC and cabling if you choose to use the VideoAmp EDID function; the njz3 DP2VGA supports this feature
- 5 V power output on VGA pin 9 is available only through the VGA pass-through port; adequate supply current and correct power jumper configuration are required
- Frequency protection must be enabled and set to a suitable range
- Simultaneous SCART and VGA pass-through use is not recommended on the regular V5.2; explicitly request the Pro model when ordering
- Lowpass video filtering can slightly soften the image and should be used only when needed
- Interlaced modes may be limited on some modern GPUs/drivers, especially NVIDIA
- BIOS/boot behavior is hardware-dependent
- Normal SCART TV use should be treated as 15 kHz only
- HDMI is not the recommended/supported output path for supported AMD Batocera/GroovyArcade CRT setups
- Super resolutions are not a universal workaround for a full Linux X11/Xorg or KMS/X11 frontend/application stack
- Not a replacement for a full arcade input encoder
- Not a replacement for proper Batocera/Switchres monitor profiles

---

## Image Gallery

![VideoAmp V5.2 angled view - SCART, RGBS, DIP and gain side](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-angled-scart-rgbs-dip-side.png?raw=1)

![VideoAmp V5.2 angled view - VGA input, GunCon and SCART side](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-angled-vga-in-guncon-scart-side.png?raw=1)

![VideoAmp V5.2 angled view - power and VGA pass-through side](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-angled-power-vga-passthrough-side.png?raw=1)

![VideoAmp V5.2 side view - audio input and RGBS output](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-side-audio-rgbs-output.png?raw=1)

![VideoAmp V5.2 side view - GunCon, SCART and JammaMia/MegaAdapter connector](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-side-guncon-scart-jammamia-adapter.png?raw=1)

![VideoAmp V5.2 side view - VGA input and keyboard emulation header](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/VideoAMP_images/videoamp-v5.2-side-vga-input-keyboard-emu.png?raw=1)

---

## Quick FAQ

### Does VideoAmp add lag?

No video frame processing is performed, so it should not add scaler/frame-buffer latency.

### Can VideoAmp convert 31 kHz to 15 kHz?

No. It can block unsafe sync, but it does not convert scan rates.

### Should I use the VideoAmp EDID function with Batocera CRT Script?

Usually, no.

Batocera CRT Script already generates an EDID binary file and applies it to the selected output connector. In that setup, VideoAmp EDID can be disabled, and VideoAmp can simply handle the analog RGB output, sync, gain, and protection.

### When would VideoAmp EDID still be useful with Batocera?

One useful optional case is flashing only one safe resolution to the VideoAmp EDID emulator so early boot text, errors, or logs may be visible after BIOS POST and before Batocera has fully applied its normal CRT setup.

### Can VideoAmp replace CRT Emudriver / VMMaker?

No.

VideoAmp can optionally provide EDID / monitor-detection data, but **CRT Emudriver + VMMaker** already handles EDID emulation, modelist generation, and CRT-safe mode installation at the OS/software level.

For CRT Emudriver users, VideoAmp should be understood mainly as hardware that adds:

```text
RGB video amplification
Combined sync handling
Frequency protection
SCART RGB / RGBS / VGA output options
GunCon / GunCon2 sync support
Other hardware convenience features
```

You can still use the VideoAmp EDID feature if you deliberately want that workflow, but it is optional and not a required upgrade over VMMaker.

For Batocera and GroovyArcade, this is also normally less relevant because AMD interlaced mode support is already handled by the included kernel patches and their own EDID/modeline workflow.

### Can VideoAmp work with NVIDIA?

Yes, but some NVIDIA drivers may filter or reject interlaced modes. Test your exact GPU/driver.

### Can VideoAmp work with Batocera?

Yes. In Batocera, VideoAmp is best used for analog RGB output, sync handling, RGB amplification, and frequency protection.

The VideoAmp EDID function is optional and normally not required because Batocera CRT Script can generate and apply its own EDID binary.

### Can I use it with DisplayPort or HDMI?

VideoAmp accepts analog VGA, not digital video directly. For **Batocera / GroovyArcade with supported AMD dGPUs/APUs**, use native analog output if available, or the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) and other supported DisplayPort-to-VGA DACs. Do **not** use HDMI as the CRT output path in this workflow.

The DP2VGA supports EDID passthrough if you choose to use VideoAmp's optional hardware EDID. Batocera CRT Script can still apply its own EDID for normal operation.

### Should I flash resolutions to VideoAmp for Windows CRT Emudriver?

Usually, you should let **VMMaker** handle EDID and modelist generation for CRT Emudriver.

If you intentionally choose to use the VideoAmp EDID feature anyway, avoid presenting it as mandatory or better than VMMaker. A minimal VideoAmp EDID, such as one safe/default desktop resolution, may be useful for a specific personal workflow or default display state, but VMMaker remains the normal recommended path for CRT Emudriver users.

### Why avoid HDMI for supported AMD Batocera/GroovyArcade CRT output?

HDMI is not a good fit for proper low-resolution analog CRT output on PC. It is commonly limited by pixel-clock and timing restrictions, and it tends to push the setup toward super-resolution/non-interlaced workarounds.

Those workarounds do not cover a full Linux CRT frontend/application stack. They can work well in software that understands them, such as MAME / GroovyMAME and RetroArch, but they do not automatically fix everything else, such as EmulationStation, Attract-Mode Plus frontend layouts, standalone emulators, ports, native Linux games, Wine, and Flatpak apps.

For supported AMD hardware, the better path is DisplayPort through a known-good DP-to-VGA DAC, or native analog output where available.

### Can I connect it to a normal RGB SCART CRT TV?

Yes, but treat it as a 15 kHz-only setup unless the TV is known to support other scan rates.

### Can VideoAmp be used with Component / S-Video / Composite transcoders or encoders?

Yes, if the external device accepts the signal VideoAmp is sending.

VideoAmp can provide SCART RGB, RGBS, or VGA/RGBHV-style output depending on the connector and jumper setup. That can be useful before a compatible Component video transcoder or S-Video/Composite encoder.

VideoAmp itself does not perform the Component, S-Video, or Composite conversion. The external transcoder/encoder does that part.

For S-Video and Composite, see [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29). Use a suitable VGA-level RGB signal, compatible sync and native 15 kHz timings. When frequency protection is enabled and configured for 15 kHz, it applies to all video outputs, including VGA pass-through with original HSync selected.

### Can I power VideoAmp and the AD723 encoder from the DP2VGA?

The DP2VGA supplies 5 V on VGA pin 9 in its normal USB-powered configuration. Where the source and jumper configuration support powering VideoAmp from VGA, VideoAmp can in turn supply 5 V to the AD723 encoder through its VGA pass-through port, with `JVGA_VCC` closed on the encoder. VideoAmp can also supply that output power from its own USB or DC IN supply; it does not depend on incoming VGA pin 9 power. The source and power path must support the total load. Do not tie independent supplies together via VGA. See [Powering VideoAmp and Connected Devices](#powering-videoamp-and-connected-devices).

### Can I use SCART and VGA pass-through simultaneously?

Use the V5.2 Pro for this configuration. Only the Pro has the additional amplification intended to drive both ports at once. On the regular V5.2, it is highly recommended to leave SCART OUT disconnected when using VGA pass-through. Explicitly request the Pro model when ordering.

### Does frequency protection also apply to VGA pass-through?

Yes. When enabled in firmware or through the onboard jumpers, frequency protection applies to all video outputs, including SCART OUT, RGBS and VGA pass-through, even when original HSync is selected. Select a range suitable for the connected CRT.

### What does the Lowpass video filter option do?

On VideoAmp V5.2 and newer boards, the companion app includes an optional **Lowpass video filter** setting.

According to **njz3**, this enables the lowpass filter inside the **THS7375** video amplifier, limiting video bandwidth to roughly **6 MHz**. It can help reduce certain types of high-frequency video noise or EMC-style interference.

The option is **disabled by default** and is not needed for normal clean setups. Use it only if you have visible noise issues. If it helps, also check the power supply, capacitors, grounding, cable shielding, and cabinet wiring, because the filter may be hiding a problem elsewhere in the setup.

### Should I still use the Batocera CRT Script safety warnings?

Yes. VideoAmp improves safety, but it does not replace correct setup and CRT-safe monitor profiles.

---

## External Links / Sources

### VideoAmp Project / Documentation

- [VideoAmp thread on Gamoover](https://www.gamoover.net/Forums/index.php?topic=44224.0)
- [VideoAmp thread on Arcade-Projects](https://www.arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/)
- [VideoAmp internal EDID emulator explanation](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp's-internal-EDID-emulator-usage)
- [VideoAmp / JammaMia GitHub releases](https://github.com/njz3/jammamia/releases)

### Windows / CRT Emudriver / Switchres Guides

- [VideoAmp Wiki Home](https://github.com/Redemp/VideoAmp_wiki/wiki)
- [CRT Emudrivers Installation](https://github.com/Redemp/VideoAmp_wiki/wiki/%E2%80%90-1--CRT-Emudrivers-Installation)
- [How to setup the Switchres Tool](https://github.com/Redemp/VideoAmp_wiki/wiki/%E2%80%90-2-How-to-setup-the-Switchres-Tool)
- [How to setup RetroArch](https://github.com/Redemp/VideoAmp_wiki/wiki/%E2%80%90-3-How-to-setup-Retroarch)
- [How to setup GroovyMAME](https://github.com/Redemp/VideoAmp_wiki/wiki/%E2%80%90-4-How-to-setup-GroovyMame)
- [How to use Switchres to launch games](https://github.com/Redemp/VideoAmp_wiki/wiki/%E2%80%90-5-How-to-use-switchres-to-launch-games)

### Batocera CRT Script

- [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- [Batocera CRT Script recommended VideoAmp section](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-recommended-videoamp--videoamp)
- [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3))
- [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- [Wireless RF Broadcasting](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF)
- [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)
- [Batocera CRT Script GPU compatibility section](https://github.com/ZFEbHVUE/Batocera-CRT-Script#-gpu-compatibility-for-crt-output-15khz)

### Related Linux Frontends

- [Attract-Mode Plus](https://github.com/oomek/attractplus)

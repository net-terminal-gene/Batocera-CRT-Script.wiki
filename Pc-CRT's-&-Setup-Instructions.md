# 🖥️ Batocera CRT Script — PC CRT Displays (31 kHz VGA)

> This page explains how to use **PC CRT monitors** (VGA/SVGA, ~31 kHz and up) with Batocera using the **Batocera-CRT-Script** *lite flow*.  
>
> Most PC CRT monitors already expose correct EDID and are designed for **31 kHz and higher horizontal scan rates**. Because of that, they usually do **not** support standard **15 kHz TV/arcade modes** such as 240p or normal 480i.
>
> Important clarification: **15 kHz and interlace are not the same thing.**
>
> Interlace is a scan method. A PC CRT is not automatically limited to progressive scan only. Some PC CRTs can display interlaced modes if the timing stays inside the monitor’s supported horizontal and vertical scan range.
>
> For the normal PC CRT setup, the safe recommendation is still:
>
> 1) Keep timings within the monitor’s actual horizontal and vertical scan ranges (typically around **31 kHz and higher**),  
> 2) Use **progressive modes by default**,  
> 3) Use the monitor’s EDID where available and verify its specifications,  
> 4) Set a few global Batocera/Switchres options.

<details>
<summary>📑 Table of Contents (click to expand)</summary>

- [🖥️ Batocera CRT Script — PC CRT Displays (31 kHz VGA)](#-batocera-crt-script--pc-crt-displays-31-khz-vga)
  - [✅ What this page covers](#-what-this-page-covers)
  - [🧠 Key points (PC CRT vs TV/Arcade CRT)](#-key-points-pc-crt-vs-tvarcade-crt)
  - [🧩 Interlace vs 15 kHz](#-interlace-vs-15-khz)
  - [🔌 Connections & GPU notes](#-connections--gpu-notes)
    - [DisplayPort-to-VGA DACs for PC CRTs](#displayport-to-vga-dacs-for-pc-crts)
    - [Optional VideoAmp frequency protection](#optional-videoamp-frequency-protection)
    - [Reducing video and audio interference](#reducing-video-and-audio-interference)
  - [🚀 Quick setup (PC CRT, 31 kHz+ progressive default)](#-quick-setup-pc-crt-31-khz-progressive-default)
    - [1) Edit `batocera.conf`](#1-edit-userdatasystembatoceraconf)
    - [Why these matter (PC CRT context)](#why-these-matter-pc-crt-context)
    - [2) Set Switchres to a PC 31 kHz profile](#2-set-switchres-to-a-pc-31-khz-profile)
    - [📊 Common VESA & PC Monitor Profiles](#-common-vesa--pc-monitor-profiles)
    - [3) Let EDID handle resolution support](#3-let-edid-handle-resolution-support)
    - [120 Hz and minimum pixel clock](#120-hz-and-minimum-pixel-clock)
  - [🔧 R9 380 / R9 380X analog output](#-r9-380--r9-380x-analog-output)
  - [❓ FAQ](#-faq)

</details>


---

## ✅ What this page covers

- PC CRTs and other 17–21″ VGA/SVGA tubes.
- Recommended **31 kHz+ progressive** operation for normal PC CRT use, within the monitor’s specified limits.
- Why standard **15 kHz TV/arcade modes** such as 240p and normal 480i should not be used on typical PC CRTs.
- The difference between **interlace** and **15 kHz**.
- Minimal **`batocera.conf`** tweaks for RetroArch/MAME on a PC CRT.
- A small **`/etc/switchres.ini`** adjustment using a progressive VGA/PC CRT profile.
- A note about **R9 380/380X** analog output.

---

## 🧠 Key points (PC CRT vs TV/Arcade CRT)

- **Horizontal scan**: Typical PC CRTs start around **30–31.5 kHz** horizontal scan, for example VGA 640×480@60.
- **15 kHz modes**: Standard TV/arcade modes such as **240p** and normal **480i** are usually **not supported** by typical VGA/SVGA PC CRT monitors.
- **Interlace**: Interlace itself is not the same thing as 15 kHz. Some PC CRTs can display interlaced timings if the generated mode is inside the monitor’s supported scan range.
- **Safe default**: Start with a supported progressive VGA timing (e.g. 640×480 at 60 Hz, if supported by your monitor). Do not assume that every timing above 31 kHz is safe.
- **EDID**: Present on many PC CRTs. Use the advertised modes where appropriate, but verify the monitor’s actual horizontal and vertical scan ranges. EDID is not a hardware protection mechanism.
- **Switchres**: Use a **PC 31 kHz compatible monitor profile**.

---

## 🧩 Interlace vs 15 kHz

The important distinction is:

```text
Interlace = a scan method
15 kHz    = a horizontal scan frequency used by TV/arcade modes like 240p and normal 480i
```

A PC CRT is not automatically progressive-only. Some PC CRT monitors can display interlaced modes, as long as the generated timing stays within the monitor’s supported horizontal and vertical sync range.

The real limitation for most VGA/SVGA PC CRTs is **15 kHz**.

Typical PC CRT monitors start around **31 kHz**, so they normally cannot sync to standard 15 kHz TV/arcade modes such as:

```text
240p
480i
```

So the safe rule is:

```text
Do not send 15 kHz modes to a normal VGA PC CRT.
Use modes within the monitor’s specified scan ranges (typically 31 kHz and above).
Use progressive modes by default.
Use interlaced PC timings as advanced settings.
```

It does **not** mean that every PC CRT is physically incapable of displaying interlaced timings.

---

## 🔌 Connections & GPU notes

- Use native analog **VGA** (DE-15) or **DVI-I** output directly from your GPU, if available. A passive DVI-I-to-VGA adapter can carry the existing analog signal; DVI-D cannot.
- For compatible AMD dGPUs and APUs without native analog output, use a supported active DisplayPort-to-VGA DAC.
- Check the [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs) page for GPU and driver compatibility.
- On the **R9 380 / 380X (Tonga, GCN 3.x)**, native analog output may require disabling AMD Display Core (DC) on Batocera. See [Re-enabling analog output](#-r9-380--r9-380x-analog-output) below.

### DisplayPort-to-VGA DACs for PC CRTs

The preferred general DAC recommendation for the Batocera CRT Script is the **[njz3 DP2VGA (RTD2166-CG)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)**. It provides analog RGBHV, external 5 V USB-C power, downstream EDID passthrough and support for low pixel clocks and interlaced modes with compatible source timings.

The following commercial adapters remain supported alternatives in the documented configurations:

- CableDeconn (RTD2166/2168)
- Cable Matters model 102026 (RTD2166/2168)
- biaze model ZH277 (RTD2166)

See the [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) page for the exact recommended models and their differences. For high-resolution or high-refresh-rate PC CRT usage, select a DAC that supports the required pixel clock and timings. The full upper pixel clock and scan-frequency limits of the njz3 DP2VGA have not yet been established; its low-frequency test results should not be interpreted as validation of every PC CRT mode.

```text
Native analog GPU output -> VGA PC CRT

Supported AMD DisplayPort output -> DP2VGA -> VGA PC CRT
                                      |
                                 USB-C 5 V power
```

The DP2VGA USB-C port is for power only. The video input is DisplayPort. A DAC does not scale or convert scan rates: the GPU must generate timings that the monitor supports. Resolution switching may take longer through a DAC than through native analog output; the complete GPU, driver, DAC and monitor chain determines the actual switching time.

### Optional VideoAmp frequency protection

A PC CRT with a compatible VGA input can normally connect directly to native analog output or a supported DAC. [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) is optional if configurable horizontal frequency protection or other analog interface features are needed.

```text
Native VGA / compatible DAC -> VideoAmp VGA IN
                             -> VGA pass-through (RGBHV) -> PC CRT
```

- Configure the VGA pass-through for separate HSync and VSync (RGBHV) for a normal PC VGA input.
- Frequency protection applies to all VideoAmp outputs when enabled through firmware or onboard jumpers, including VGA pass-through with original HSync selected.
- Select a filter matching the monitor’s actual supported horizontal range. The default 31 kHz filter (28.5–32 kHz in the documented configuration) will block legitimate higher-frequency PC CRT modes. For multisync use, configure a suitable range if needed; a wide/no-limit setting is not a substitute for protection.
- VideoAmp supplies 5 V on pin 9 of its VGA pass-through port from its own power supply. This is not required for a normal externally powered VGA CRT. Use appropriate power configuration and avoid backfeeding other equipment.
- Do not use SCART OUT and VGA pass-through simultaneously on the regular V5.2; explicitly request the Pro model when ordering if both outputs are required at once.

Neither VideoAmp nor the DAC makes unsupported timings safe. Horizontal frequency protection alone does not verify vertical refresh or every other timing parameter. See [Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).



### Reducing video and audio interference

VGA carries video only from the PC. If external speakers or an amplifier are used, connect audio separately. Noise in either signal can originate from cabling, shared grounds, GPU activity or switching power supplies.

- Start by checking cable connections, shielding and routing. Keep sensitive analog cables away from noisy power supplies where practical.
- Clip-on ferrite cores fitted around the complete VGA, USB power or audio cable can help suppress high-frequency common-mode interference. They normally preserve the intended audio signal level and frequency response and are a useful first option for suspected EMI/RFI.
- Inexpensive inline analog audio ground-loop isolators can reduce output level and affect bass, treble and distortion. They are not recommended as a default noise filter.
- Ferrite cores cannot break electrical ground loops and generally do not remove fundamental 50/60 Hz ground-loop hum. If the audio connection creates a confirmed ground loop, consider a suitable, well-specified line-level isolator instead.

Never disconnect protective earth or modify mains wiring to eliminate noise.

See the [Glossary: CRT Signals & Hardware Explained](Glossary:-CRT-Signals-&-Hardware-Explained#ferrite-cores-vs-ground-loop-isolators) for the detailed comparison, ferrite fitting advice and troubleshooting order.


---

## 🚀 Quick setup (PC CRT, 31 kHz+ progressive default)

### 1) Edit `userdata/system/batocera.conf`

Back up `/userdata/system/batocera.conf` first. Add or update the following settings (avoid conflicting duplicate entries):

<details>
<summary>📄 Click to expand CRT config for `batocera.conf`</summary>

```ini
###################################################
#	CRT CONFIG RETROARCH
###################################################
global.retroarch.menu_driver=rgui
global.retroarch.menu_show_advanced_settings=true
global.retroarch.menu_enable_widgets=false
global.retroarch.crt_switch_resolution = "4"
global.retroarch.crt_switch_resolution_super = "0"
global.retroarch.crt_switch_hires_menu = "true"
###################################################
#	DISABLE DEFAULT SHADER, BILINEAR FILTERING & VRR
###################################################
global.shaderset=none
global.smooth=0
global.retroarch.vrr_runloop_enable=0
###################################################
#	DISABLE GLOBAL NOTIFICATIONS IN RETROARCH
###################################################
##  Disable Retroarch Notifications for setting refresh rate
global.retroarch.notification_show_refresh_rate = "false"
## Change Notifications Size. Default is 32 (way to big) but 10 looks better on a CRT 
global.retroarch.video_font_size = 10
### Disable Everything with notifications
global.retroarch.settings_show_onscreen_display = "false"
## global notifications can be avoid with replacing "true" by "false"
global.retroarch.notification_show_autoconfig = "true"
global.retroarch.notification_show_cheats_applied = "true"
global.retroarch.notification_show_config_override_load = "true"
global.retroarch.notification_show_fast_forward = "true"
global.retroarch.notification_show_netplay_extra = "true"
global.retroarch.notification_show_patch_applied = "true"
global.retroarch.notification_show_remap_load = "true"
global.retroarch.notification_show_screenshot = "true"
global.retroarch.notification_show_set_initial_disk = "true"
###################################################
##  GUNCON2 SHADER SAVE FIX
###################################################
global.retroarch.video_shader_preset_save_reference_enable = "true"
global.retroarch.video_shader_enable = "true"
###################################################
##  GLOBAL EMULATOR SETTINGS
###################################################
global.bezel=none
global.bezel.resize_tattoo=0
global.bezel.tattoo=0
global.bezel_stretch=0
global.hud=none
###################################################
```
</details> 

### Why these matter (PC CRT context)

| Setting | What it does |
|---|---|
| `global.retroarch.menu_driver=rgui` | Uses RetroArch’s lightweight **rgui** menu. |
| `global.retroarch.menu_show_advanced_settings=true` | Shows expert/advanced options in the menu. |
| `global.retroarch.menu_enable_widgets=false` | Disables on-screen widget popups/animations. |
| `global.retroarch.crt_switch_resolution="4"` | Enables RetroArch ⇄ Switchres integration and dynamic mode picks. |
| `global.retroarch.crt_switch_resolution_super="0"` | Disables super-resolution output. |
| `global.retroarch.crt_switch_hires_menu="true"` | Keeps the RA menu in a higher-res “UI-friendly” mode. |
| `global.shaderset=none`, `global.smooth=0` | No shader set; bilinear filtering off. |
| `global.retroarch.vrr_runloop_enable=0` | Disables RA’s VRR runloop. |


---

### 2) Set Switchres to a **PC 31 kHz profile**

Edit **`/etc/switchres.ini`**. Back up the original file and modify the existing settings.

The example below retains the conservative `arcade_31` profile for a compatible 31 kHz monitor and disables interlaced mode generation. It is not a universal PC CRT profile. For a multisync monitor, select a suitable profile from the table below after checking its supported scan ranges:

<details>
<summary>📄 Click to expand CRT config for `/etc/switchres.ini`</summary>

```ini
# Select monitor preset
# Monitor preset. Sets typical monitor operational ranges:
#
# generic_15, ntsc, pal                    Generic CRT standards
# arcade_15, arcade_15ex                   Arcade fixed frequency
# arcade_25, arcade_31                     Arcade fixed frequency
# arcade_15_25, arcade_15_25_31            Arcade multisync
# vesa_480, vesa_600, vesa_768, vesa_1024  VESA GTF
# pc_31_120, pc_70_120                     PC monitor 120 Hz
# h9110, polo, pstar                       Hantarex
# k7000, k7131, d9200, d9800, d9400        Wells Gardner
# m2929                                    Makvision
# m3129                                    Wei-Ya
# ms2930, ms929                            Nanao
# r666b                                    Rodotron
#
# Special presets:
# custom   Defines a custom preset. Use in combination with crt_range0-9 options below.
# lcd      Will keep desktop's resolution but attempt variable refresh, use in combination with lcd_range
#
	monitor                   arcade_31


# Enable on-the-fly generation of video modes

# Enable on-the-fly generation of video modes
	modeline_generation       1

# Keep the normal PC CRT workflow progressive.
#
# Disable interlaced mode generation/selection by Switchres.
#
# This does NOT mean PC CRTs are physically incapable of interlace.
# It is only a conservative default for normal 31 kHz+ PC CRT use.
#
# Allow interlaced modes (existing or generated)
	interlace                 0

```
</details> 

Remember to run `batocera-save-overlay` if you want your changes to **switchres.ini** to persist after a shutdown or reboot.  

When experimenting with different monitor profiles, you can skip saving the overlay until you’ve settled on the one you want to keep. Verify the generated timings against the monitor specifications before applying them, and only persist a known working configuration.


---

### 📊 Common VESA & PC Monitor Profiles

The numbers in the `pc_31_120` and `pc_70_120` preset names refer to horizontal frequency (kHz) and vertical refresh (Hz), not a single horizontal frequency range.

| Profile | Horizontal range | Vertical range | Notes |
|---|---|---|---|
| `arcade_31` | 31.4–31.5 kHz | 49.5–65 Hz | Narrow 31 kHz range; suitable for compatible fixed-frequency monitors and as a conservative starting point. |
| `pc_31_120` | 31.4–31.6 kHz | 50–65 Hz or 100–130 Hz | PC CRT profile with low-resolution high-refresh modes; use only if the monitor supports the relevant vertical range. |
| `pc_70_120` | 30–70 kHz | 50–65 Hz or 100–130 Hz | Wider multisync PC CRT profile; verify both scan ranges before use. |
| `vesa_480` | GTF-derived | 50–65 Hz | VESA GTF ranges up to 480 active lines. |
| `vesa_600` | GTF-derived | 50–65 Hz | VESA GTF ranges up to 600 active lines. |
| `vesa_768` | GTF-derived | 50–65 Hz | VESA GTF ranges up to 768 active lines. |
| `vesa_1024` | GTF-derived | 50–65 Hz | VESA GTF ranges up to 1024 active lines. |

These are preset definitions, not the monitor’s actual supported ranges. VESA GTF presets contain calculated horizontal bands rather than a continuous range; the upper suffix denotes active vertical lines, not horizontal resolution. The available mode also depends on the line limits and other parameters of the selected preset.

Source: upstream Switchres [monitor.cpp](https://github.com/antonioginer/switchres/blob/master/monitor.cpp) and [modeline.cpp](https://github.com/antonioginer/switchres/blob/master/modeline.cpp). Check the definitions in the Switchres version included with your Batocera release if they differ from upstream.

> **Important:** Do not choose a profile merely because its name sounds appropriate. Its generated timings must fit the monitor’s documented limits. If no preset fits, use a correctly defined custom profile rather than widening the range blindly.

📖 Full list and technical breakdown:  
👉 [🖥️ VESA & PC Monitor Profiles](https://github.com/ZFEbHVUE/Batocera-CRT-Script#%EF%B8%8F-vesa--pc-monitor-profiles)


---

### 3) Let EDID handle resolution support

Many PC CRT monitors provide **EDID** with supported resolutions and refresh rates. Native VGA/DVI-I can expose this data directly, and the [njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29) supports passthrough of compatible downstream VGA EDID to the GPU. Other DACs may expose their own EDID instead.

For the PC CRT lite workflow, retain the monitor’s EDID where it is correctly detected. Do not apply a 15 kHz EDID to a normal PC CRT. If the EDID is absent, incomplete or incorrect, consult the monitor manual and use an appropriate supported configuration rather than assuming the adapter’s advertised modes are safe.

Use suitable EDID-defined modes when running standalone emulators that do not support the Switchres API. RetroArch and GroovyMAME can also generate modes using the configured Switchres monitor profile; EDID does not independently constrain all generated timings. Make sure both the desktop and generated modes are appropriate for the display.

📖 For details on how to configure emulators correctly, see:  
- [🎮 Recommended Emulator Settings — General Guidelines](Recommended-Emulator-Settings#-general-guidelines)  
- [🕹️ Recommended Emulator Settings — Libretro/RetroArch Systems](Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)


### 120 Hz and minimum pixel clock

On compatible PC CRTs, low-resolution progressive modes at approximately 120 Hz can be used for refresh-rate doubling. For example, a 240-line mode at 120 Hz with a suitable total line count can operate around 31 kHz, unlike ordinary 240p at approximately 60 Hz on a 15 kHz CRT.

Use this only when the monitor supports the resulting horizontal and vertical scan rates. The original progressive configuration does not require 120 Hz operation.

Low-resolution high-refresh modes may encounter a minimum pixel clock restriction in the GPU, driver or DAC. In Switchres, `dotclock_min` can be used to increase the horizontal pixel count where appropriate while retaining the intended scan timing. There is no universal setting for the DP2VGA or other DACs. See [High Refresh Rates and Minimum Pixel Clock](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29#high-refresh-rates-and-minimum-pixel-clock).

If a mode fails, check the monitor profile, calculated modeline and output path first. Do not increase the monitor’s frequency limits to compensate for a pixel clock restriction.

---

## 🔧 R9 380 / R9 380X analog output

On Batocera, the **R9 380 / 380X (Tonga, GCN 3.x)** may require a kernel parameter to re-enable native analog output when AMD Display Core is in use. This applies to native analog output on these cards, not a general requirement for DisplayPort-to-VGA DACs or other AMD GPUs.

1. Make the boot partition writable 
```
mount -o remount,rw /boot
```
2. Identify the active `syslinux.cfg` for your boot configuration and back it up before editing. Possible locations include:

```
/boot/boot/syslinux.cfg
/boot/boot/syslinux/syslinux.cfg
/boot/EFI/syslinux.cfg
/boot/EFI/batocera/syslinux.cfg
/boot/EFI/BOOT/syslinux.cfg
```

3. Add the following boot parameter to the existing APPEND line for your Batocera boot entry to disable DC (Display Core) and restore analog output:
```
amdgpu.dc=0
```
Example (retain your own existing boot arguments and paths):

```
LABEL batocera
	MENU LABEL Batocera.linux (^normal)
	MENU DEFAULT
	LINUX /boot/linux
	APPEND label=BATOCERA console=tty3 quiet loglevel=0 vt.global_cursor_default=0 mitigations=off amdgpu.dc=0
	INITRD /boot/initrd.gz

```
4. Save the edited boot configuration. If you have also changed `/etc/switchres.ini`, save the overlay to persist those changes. Boot partition edits are stored separately from the overlay. Reboot after verifying the saved configuration.
```
batocera-save-overlay
reboot
```

---

## ❓ FAQ

**Q: Can I force 240p/480i (15 kHz) on a PC CRT?**  
A: Usually, no. Typical VGA/SVGA PC CRTs start around 31 kHz horizontal scan and normally will not sync to standard 15 kHz TV/arcade modes such as 240p or normal 480i.

**Q: Does that mean PC CRTs cannot display interlace?**  
A: No. Interlace and 15 kHz are not the same thing.

Some PC CRTs can display interlaced timings if the mode stays inside the monitor’s supported horizontal and vertical sync range, and if the GPU, driver, modeline and DAC (when used) support proper interlaced output.

**Q: Is a DAC required for a PC CRT?**  
A: No. Native analog VGA or DVI-I remains a good choice when available. Use a supported DisplayPort-to-VGA DAC when native analog output is unavailable.

**Q: Does EDID passthrough guarantee safe timings?**  
A: No. It communicates display information. Check the actual monitor specifications and selected Switchres profile, including the maximum scan rates.

**Q: Why does a higher-resolution PC CRT mode disappear when using VideoAmp?**  
A: Check the enabled frequency filter and the actual modeline. A narrow 31 kHz filter intentionally rejects higher horizontal frequencies. Configure a suitable filter only within the monitor’s supported range.

---



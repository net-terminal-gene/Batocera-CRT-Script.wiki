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
> 1) Keep everything **31 kHz or higher**,  
> 2) Use **progressive modes by default**,  
> 3) Let the monitor EDID expose the modes the monitor supports,  
> 4) Set a few global Batocera/Switchres options.

<details>
<summary>📑 Table of Contents (click to expand)</summary>

- [🖥️ Batocera CRT Script — PC CRT Displays (31 kHz VGA)](#-batocera-crt-script--pc-crt-displays-31-khz-vga)
  - [✅ What this page covers](#-what-this-page-covers)
  - [🧠 Key points (PC CRT vs TV/Arcade CRT)](#-key-points-pc-crt-vs-tvarcade-crt)
  - [🧩 Interlace vs 15 kHz](#-interlace-vs-15-khz)
  - [🔌 Connections & GPU notes](#-connections--gpu-notes)
  - [🚀 Quick setup (PC CRT, 31 kHz+ progressive default)](#-quick-setup-pc-crt-31-khz-progressive-default)
    - [1) Edit `batocera.conf`](#1-edit-batoceraconf)
    - [Why these matter (PC CRT context)](#why-these-matter-pc-crt-context)
    - [2) Set Switchres to a PC 31 kHz profile](#2-set-switchres-to-a-pc-31-khz-profile)
    - [📊 Common VESA & PC Monitor Profiles](#-common-vesa--pc-monitor-profiles)
    - [3) Let EDID handle resolution support](#3-let-edid-handle-resolution-support)
  - [🔧 R9 380 / R9 380X analog output](#-r9-380--r9-380x-analog-output)
  - [❓ FAQ](#-faq)

</details>


---

## ✅ What this page covers

- PC CRTs and other 17–21″ VGA/SVGA tubes.
- Recommended **31 kHz+ progressive** operation for normal PC CRT use.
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
- **Safe default**: For normal Batocera PC CRT use, stick to **progressive 31 kHz+ modes**.
- **EDID**: Present on many newer PC CRTs. Let EDID advertise safe resolutions and refresh rates.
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
Use 31 kHz+ modes.
Use progressive modes by default.
Use interlaced PC timings as advanced settings.
```

It does **not** mean that every PC CRT is physically incapable of displaying interlaced timings.

---

## 🔌 Connections & GPU notes

- Use **VGA** (DE-15) or **DVI-I** output directly from your GPU, if available.  
- For more modern dGPUs and APUs without native analog, you can use a **CableDeconn DP→VGA adapter** based on the **Realtek RTD2166/2168 DAC**.  
  - 📖 See [Analog-to-digital (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Analog-to-digital-(DAC)) for details.  
- For AMD GCN 1.x cards (such as the **R9 380 / 380X**), analog output is disabled by default in modern kernels.  
  - To restore VGA functionality, you must add a boot parameter in `syslinux.cfg`.  
  - 📖 See the full instructions here: [🔧 R9 380 / R9 380X — Re-enabling analog output](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Pc-CRT%27s-%26-Setup-Instructions#-r9-380--r9-380x-analog-output)



---

## 🚀 Quick setup (PC CRT, 31 kHz+ progressive default)

### 1) Edit `userdata/system/batocera.conf`

Append these lines **at the bottom** (exactly as shown):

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

Edit **`/etc/switchres.ini`** 

Minimal, safe example for PC CRTs:

<details>
<summary>📄 Click to expand CRT config for `/etc/switchres.ini`</summary>

```ini
Select monitor preset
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


Enable on-the-fly generation of video modes

# Enable on-the-fly generation of video modes
	modeline_generation       1

# Keep the normal PC CRT workflow progressive.
#
# This prevents Switchres from automatically generating or selecting
# interlaced modes.
#
# This does NOT mean PC CRTs are physically incapable of interlace.
# It is only a conservative default for normal 31 kHz+ PC CRT use.
#
# Allow interlaced modes (existing or generated)
	interlace                 0

```
</details> 

Remember to run `batocera-save-overlay` if you want your changes to **switchres.ini** to persist after a shutdown or reboot.  

When experimenting with different monitor profiles, you can skip saving the overlay until you’ve settled on the one you want to keep.


---

### 📊 Common VESA & PC Monitor Profiles

| Profile       | Use case                                    | H freq range    | Notes                                   |
|---------------|---------------------------------------------|-----------------|-----------------------------------------|
| `pc_31_120`   | PC CRTs, VGA/SVGA                           | 31–120 kHz      | Default safe choice for most PC CRTs.   |
| `pc_70_120`   | Newer PC CRTs (SVGA+ with higher scan)      | 70–120 kHz      | For tubes that don’t sync below 70 kHz. |
| `arcade_31`   | High-res arcade CRTs (e.g. Sega NAOMI)      | 31 kHz          | For dedicated arcade VGA monitors.      |
| `vesa_480`    | VESA 640×480 @ 60–85 Hz                     | ~31 kHz         | Legacy VGA baseline mode.               |
| `vesa_800`    | VESA 800×600 @ 56–85 Hz                     | 35–53 kHz       | Safer mid-res setting.                  |
| `vesa_1024`   | VESA 1024×768 @ 60–85 Hz                    | 48–68 kHz       | Sweet spot for sharper PC CRTs.         |
| `vesa_1280`   | VESA 1280×1024 @ 60 Hz                      | ~64 kHz         | Upper end for 17″/19″ PC CRTs.          |

📖 Full list and technical breakdown:  
👉 [🖥️ VESA & PC Monitor Profiles](https://github.com/ZFEbHVUE/Batocera-CRT-Script#%EF%B8%8F-vesa--pc-monitor-profiles)


---

### 3) Let EDID handle resolution support

Your PC CRT monitor’s **EDID** already reports which resolutions and refresh rates it supports.  
These EDID-defined modes should be used when running **standalone emulators that don’t support the Switchres API** (basically everything except RetroArch and GroovyMAME).

📖 For details on how to configure emulators correctly, see:  
- [🎮 Recommended Emulator Settings — General Guidelines](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings#-general-guidelines)  
- [🕹️ Recommended Emulator Settings — Libretro/RetroArch Systems](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Recommended-Emulator-Settings#%EF%B8%8F-libretro-retroarch-systems)


---

## 🔧 R9 380 / R9 380X analog output

On Batocera, the **R9 380 / 380X (GCN Tonga)** requires a kernel parameter to re-enable the analog output.

1. Make the boot partition writable 
```
mount -o remount,rw /boot
```
2. Edit the following `syslinux.cfg`.

```
/boot/boot/syslinux.cfg
/boot/boot/syslinux/syslinux.cfg
/boot/EFI/syslinux.cfg
/boot/EFI/batocera/syslinux.cfg
/boot/EFI/BOOT/syslinux.cfg
```

3. Add the following boot parameter to the APPEND line to disable DC (Display Core) and restore analog output:
```
amdgpu.dc=0
```
Example:

```
LABEL batocera
	MENU LABEL Batocera.linux (^normal)
	MENU DEFAULT
	LINUX /boot/linux
	APPEND label=BATOCERA console=tty3 quiet loglevel=0 vt.global_cursor_default=0 mitigations=off amdgpu.dc=0
	INITRD /boot/initrd.gz

```
4. Save the overlay and reboot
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

PC CRTs can display interlaced timings if the mode stays inside the monitor’s supported horizontal and vertical sync range, and if the GPU, driver, modeline, and DAC support proper interlaced output.

---



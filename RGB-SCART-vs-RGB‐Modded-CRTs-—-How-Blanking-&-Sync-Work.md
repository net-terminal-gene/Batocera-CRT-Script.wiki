# 📺 RGB SCART vs RGB-Modded CRTs — Understanding Sync & Blanking

Many retro gamers today are **RGB-modding composite-only CRTs**, particularly in North America where RGB SCART televisions were uncommon.
This guide explains the **key difference** between factory SCART TVs and RGB-modded CRTs, so you can pick the **right VGA to SCART adapter** and avoid a blank or composite-only picture.

The presence of a SCART connector alone does not establish RGB compatibility. Check the TV's input specifications or the documentation for the specific RGB mod.

---

## ✅ 1️⃣ Factory SCART TVs

An RGB-capable SCART input requires the correct RGB signal, synchronization, and RGB selection (blanking). The input selection and aspect ratio control are separate functions.

| SCART pin (TV input) | Function | Typical signal / level |
|---|---|---|
| 15 / 11 / 7 | Red / Green / Blue | 0.7 V peak-to-peak per channel into 75 Ω |
| 13 / 9 / 5 | Red / Green / Blue grounds | Signal returns |
| 20 | Composite video input / sync for RGB | Composite video at nominal 1 V peak-to-peak including sync, or compatible video-level composite sync |
| 17 | Composite video / sync ground | Signal return |
| 16 | Fast blanking / RGB selection | 1–3 V for RGB; 0–0.4 V for composite (75 Ω input) |
| 18 | Blanking ground | Signal return |
| 8 | Slow switching / AV selection and aspect ratio | 0–2 V: inactive; 4.5–7 V: 16:9; 9.5–12 V: 4:3 |

<a href="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/SCART-Pin-8-and-16-Voltage-Ranges.png"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/SCART-Pin-8-and-16-Voltage-Ranges.png" width="1000" alt="SCART pin 8 and pin 16 specified voltage ranges"/></a>

*Click the illustration to view it at full resolution. The shaded gaps are outside the specified switching ranges.*

The voltages in the table refer to the receiving input under its specified load. SCART pin 19 is the composite video **output** at the television, not its input.

📌 If your TV requires blanking and pin 16 does not receive the appropriate voltage, the TV may remain in composite mode even when RGB is present. With a sync-only source this can result in a blank picture rather than a composite picture. Some TVs also allow manual input or RGB selection. Pin 8 is normally optional if AV can be selected manually; it does not replace pin 16.

### Sync is not blanking

- **RGBHV:** Separate horizontal and vertical sync, as normally provided by PC VGA and supported DisplayPort-to-VGA DACs.
- **RGBS:** RGB with combined horizontal and vertical sync (CSYNC). CSYNC carries timing information, not the picture.
- **CVBS:** Composite video containing picture and sync information. A compatible SCART TV can extract synchronization from CVBS on pin 20 while displaying RGB.

A suitable sync combiner converts RGBHV into RGBS and must provide sync at a level and polarity compatible with the display. Do not short HSync and VSync together or connect unattenuated TTL-level sync to a consumer SCART video input. A passive cable alone is not a sync combiner.

---

## ✅ 2️⃣ RGB-Modded Composite-Only CRTs (US)

- RGB mods inject **R, G, B** into appropriate analog RGB inputs, often on the jungle IC. Sync is commonly fed into an existing video/sync input path, depending on the chassis.
- A **blanking signal** (often called YS or BLANK) selects external RGB instead of the normal video path.
- Some MUX mods use an internal blanking circuit or a manual RGB switch. They do not rely on the source adapter to provide SCART pin 16 voltage.
- Others use **SCART pin 16** to activate the mod automatically. The external input voltage and the jungle IC's internal blanking threshold are not necessarily the same; the mod must provide suitable conditioning.

📌 If your mod relies on SCART pin 16 but your adapter doesn't supply the expected blanking signal, you may see composite video or no picture. If the mod uses its own internal RGB selection, an adapter without SCART blanking can be suitable.

⚠️ Do not assume that every jungle IC accepts 5 V directly on its blanking pin, or that every RGB-modified SCART socket follows the factory SCART electrical specification. Follow the specific chassis/mod documentation. CRTs can retain dangerous high voltages after being disconnected from power; this guide is about external connection choices, not internal CRT modification or live servicing.

---

## 🔌 **How It Looks — Simple Diagrams**

<a href="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/RGB-SCART-vs-RGB-MUX-Connection-Paths.png"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/RGB-SCART-vs-RGB-MUX-Connection-Paths.png" width="1000" alt="Comparison of factory RGB SCART and RGB-modded CRT signal paths"/></a>

*Conceptual connection paths only. Follow the specific CRT or RGB mod documentation for electrical requirements.*

### ✅ Factory SCART TV (Europe)

➡️ **Needs:** Compatible RGB and sync levels, RGB selection (usually pin 16), and the correct CRT timings.

---

### ✅ RGB-Modded CRT (RGB MUX)

➡️ **Needs:**
- If RGB selection is **internal**: a suitable RGB/sync interface is sufficient; external blanking is unnecessary.
- If RGB selection relies on **pin 16**: use an adapter supplying the blanking voltage expected by that mod. For a standard SCART-compliant input, this is 1–3 V.

---
**RGB MUX Chart (additional reference)**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/rgbmux_chart.png" width="600"/>

🗂️ **Diagram:** Left = Factory SCART TV • Right = RGB-MUX modded CRT. This is a conceptual illustration; actual blanking and signal conditioning depend on the chassis and mod design.

---

## 🛠️ How to Check Your Mod

✅ Does your RGB mod diagram:
- Show SCART pin 16 connected to a suitable blanking circuit?
- Or is RGB selection controlled internally by a switch or dedicated circuit?
- Specify the required RGB and sync levels, termination and sync input type?

Check the mod documentation before choosing an adapter. If the mod's wiring is unknown, ask the installer or a qualified CRT technician rather than applying voltage to unknown pins.

---

## ✅ Which Adapter Do I Need?

| Scenario | Recommended Adapter | Combines Sync | Provides Blanking |
|---|---|---|---|
| **Factory RGB SCART TV** | [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID), [ArcadeForge - UMSA](https://arcadeforge.net/UMSA:::15.html), or [Retro Upgrades - VGA2SCART](https://www.retroupgrades.co.uk/product/vga2scart/) | ✅ | ✅ With appropriate power/configuration |
| **RGB-Modded CRT with internal RGB selection** | [HD15-2-SCART](https://rondoproducts.com/products/rondo-products-hd15-2-scart) or a suitable VideoAmp / other RGB interface | ✅ | HD15-2-SCART: ❌ |
| **RGB-Modded CRT relying on standard pin 16 blanking** | VideoAmp, UMSA or Retro Upgrades VGA2SCART | ✅ | ✅ With appropriate power/configuration |

**ℹ️ For factory RGB SCART TVs, recommended options are listed in order:**
1️⃣ [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) (preferred choice)
2️⃣ **UMSA (Ultimate SCART Adapter)** from ArcadeForge
3️⃣ **VGA2SCART Sync Converter** from Retro Upgrades

All these options require compatible source timings and suitable signal levels. None is a scan-rate converter. Do not send 31 kHz VGA to a standard 15 kHz SCART TV.

### Using the DP2VGA and VideoAmp together

For supported AMD systems without native analog output, the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is our preferred DAC. It converts DisplayPort to analog RGBHV; it does not combine sync, generate SCART blanking or change the scan rate.

<a href="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/DP2VGA-VideoAmp-RGB-SCART-Signal-Path.png"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/DP2VGA-VideoAmp-RGB-SCART-Signal-Path.png" width="1000" alt="DP2VGA and VideoAmp signal and power path to RGB SCART CRT"/></a>

With optional VideoAmp hardware EDID enabled, the DP2VGA can pass that EDID back to the source GPU. Batocera CRT Script still configures the appropriate software EDID and CRT timings.

- VideoAmp offers configurable horizontal frequency protection on **all video outputs**, including SCART, RGBS and VGA pass-through, when enabled in firmware or through the onboard jumpers. This also applies when original HSync is selected on VGA pass-through. Select the protection range appropriate for the CRT.
- VideoAmp itself supplies **5 V on VGA pin 9 of the VGA pass-through port** when correctly powered. This is independent of the source DAC's pin 9 voltage. It is not the SCART pin 16 blanking voltage.
- When using VGA pass-through on the regular VideoAmp V5.2, it is highly recommended to leave SCART OUT disconnected. Only the **V5.2 Pro** has the extra amplification intended for simultaneous SCART and VGA output. Specifically request the Pro model when ordering if both outputs are required.
- Use SCART-level RGB and sync for consumer TVs, not amplified arcade-level RGB.

If the CRT has only S-Video or Composite input, see the [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) instead. It is an analog video encoder, not an RGB SCART blanking solution.

---

## 🧪 VGA Pin 9 Power and SCART Blanking

VGA pin 9 is a **power supply pin**, not a blanking signal. Some VGA-to-SCART adapters use that supply to generate the required RGB selection voltage on SCART pin 16 through their own circuitry. Other adapters use an external power input instead.

### ✅ DVI-I to VGA (Native Radeon Output)

A documented measurement using a DVI-I to VGA adapter on a Radeon R7 250 showed approximately **4.93 V** on VGA pin 9.

This may be used as a power source by a compatible VGA-to-SCART adapter designed for it, provided sufficient current is available. It is not a measurement of SCART pin 16, and other GPU models or cables may behave differently.

### DisplayPort to VGA DACs and VideoAmp

| VGA source / output | VGA pin 9 voltage | Implication |
|---|---|---|
| njz3 DP2VGA | 5 V in normal USB-powered configuration | Can supply compatible downstream equipment within its electrical limits |
| VideoAmp VGA pass-through | 5 V supplied by VideoAmp | Does not depend on incoming VGA pin 9 voltage when VideoAmp is independently powered |
| CableDeconn RTD2166/2168 | ~5.0 V measured | Check adapter power requirements |
| Cable Matters 102026 | ~3.2 V measured | Not a suitable substitute for a required 5 V power rail |
| biaze ZH277 | ~3.19 V measured | Not a suitable substitute for a required 5 V power rail |
| Other native VGA / DVI-I sources | Varies | Check pin 9 voltage, cable continuity and source rating |

See [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for the documented adapters. These voltage readings do not establish maximum output current or the voltage on SCART pin 16 under load.

### VGA power is not SCART blanking

- Do not wire raw VGA pin 9 (5 V) or USB 5 V directly to a standard SCART pin 16 input. A suitable blanking circuit is required to deliver the specified 1–3 V under load.
- SCART pin 8 is a different input with different voltage thresholds. A 5 V source is not a valid 12 V/4:3 switching supply.
- Use a properly designed external-power adapter if the VGA source cannot provide its required power. Do not connect independent supplies together or feed voltage back into a GPU or DAC.
- Use a fully wired VGA cable when pin 9 power is required. Not all VGA cables carry that pin.

### ❌ HDMI to VGA DACs (unsupported output path)

Two previously documented HDMI-to-VGA adapters measured 0.00 V on VGA pin 9. That historical observation is not a specification for all HDMI adapters. HDMI-based CRT output is not a supported Batocera CRT Script workflow; adding blanking voltage does not make it a supported output path.

For a compatible analog RGB SCART source that lacks blanking, a purpose-built [SCART Sense Injector from ZedLabz](https://www.zedlabz.com/products/scart-sense-injector-usb-c-powered-for-pal-crt-televisions-tv-adapter-retroverse) or equivalent may be an option. Verify the injector's output and the receiving input's requirements. It does not generate RGB, combine sync or convert scan rates.

---

### 📦 Adapter Wiring: Mike Chi VGA2SCART vs HD15-2-SCART

#### 🟢 Mike Chi’s VGA2SCART design and Retro Upgrades version

- Mike Chi's RetroTINK design is a sync conversion design, not just a passive wiring cable. The original design and later derivatives should not be assumed to have identical blanking circuitry.
- The [Retro Upgrades VGA2SCART](https://www.retroupgrades.co.uk/product/vga2scart/) is a modified implementation. Its manufacturer specifies 75 Ω-level output sync, a jumper selecting VGA pin 9 or Micro USB power, and USB-powered RGB blanking for European SCART TVs.
- For a TV requiring blanking, use the manufacturer's documented power configuration. When the VGA source lacks suitable 5 V power, select Micro USB on the onboard power jumper and connect the required supply.
- Check the exact PCB revision and its documentation before assuming pin 16 blanking is present or powered from VGA pin 9. Disconnect power before changing jumpers.

#### 🔴 HD15-2-SCART

- Combines H/V sync or passes compatible composite sync according to its switch setting.
- Does not provide the RGB blanking voltage required by many factory SCART televisions.
- Suitable for compatible RGB-modified CRTs that select RGB internally, or RGBS equipment that does not require SCART blanking.
- The presence of voltage on VGA pin 9 does not automatically mean the adapter delivers blanking to SCART pin 16.

### 🧵 Additional community reference

The earlier [r/crtgaming discussion](https://www.reddit.com/r/crtgaming/s/I2xuH8WYjV) describes differences in blanking between VGA2SCART derivatives and HD15-2-SCART. Treat these as revision-specific observations, not a substitute for the manufacturer's documentation.

### 🧠 Summary: Adapter vs Blanking Behavior

| Adapter | SCART RGB blanking | Sync combining | Notes |
|---|---|---|---|
| **VideoAmp** | ✅ | ✅ | Preferred; correct power and configuration required |
| **UMSA** | ✅ | ✅ | Regulated 5 V supply required |
| **Retro Upgrades VGA2SCART** | ✅ USB-powered blanking documented | ✅ | Check onboard power jumper and revision |
| **Mike Chi original / other VGA2SCART derivatives** | Verify revision | ✅ for documented sync-combiner design | Do not assume identical wiring across versions |
| **HD15-2-SCART** | ❌ | ✅ Switchable | Suitable for internal blanking or compatible RGBS equipment |
| **DP2VGA alone** | ❌ | ❌ | Digital-to-analog converter providing RGBHV and VGA pin 9 power |

---

## 📚 Proven Sources

This guide is based on practical modding references, published hardware documentation and SCART signal specifications:

- 🔗 [CRTDatabase: RGB MUX Modding](https://crtdatabase.com/modding/rgb-via-mux)
- 🔗 [Sector Guide: RGB MUX Boards & Theory](https://sector.sunthar.com/guides/crt-rgb-mod/)
- 🔗 [SCART RGB interfacing and pin definitions](https://www.epanorama.net/faq/vga2rgb/scart.html)
- 🔗 [SCART signal levels and pinout](https://pinoutguide.com/Audio-Video-Hardware/SCART_pinout.shtml)
- 🔗 [Analog Devices: Analog Video Interfaces, chapter 5](https://ez.analog.com/cfs-filesystemfile/__key/communityserver-discussions-components-files/331/video_2D00_demy5.pdf?_=636958587471464765)
- 🔗 [Mike Chi / RetroTINK board designs](https://oshpark.com/profiles/retrotink2)
- 🔗 [Retro Upgrades: VGA2SCART](https://www.retroupgrades.co.uk/product/vga2scart/)
- 🔗 [ArcadeForge: UMSA](https://arcadeforge.net/UMSA:::15.html)
- 🔗 [Rondo Products: HD15-2-SCART](https://rondoproducts.com/products/rondo-products-hd15-2-scart)
- 🔗 [RetroRGB: HD15-2-SCART Adapter](https://retrorgb.com/hd15-2-scart-adapter.html)
- 🔗 [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

## 🧩 Key Takeaways

✅ For factory RGB SCART TVs: provide compatible RGB, sync and RGB selection (normally pin 16).  
✅ For RGB-modded CRTs: if RGB selection is internal, a suitable sync combiner can be enough.  
✅ If your mod uses standard SCART pin 16 blanking, supply the correct 1–3 V at that input, not raw 5 V.  
✅ VGA pin 9 power, SCART pin 16 blanking and SCART pin 8 AV/aspect switching are separate functions.  
✅ Use native CRT timings and appropriate signal levels throughout the entire connection chain.

---

## ❓ FAQ

### Why does my modded CRT still show composite instead of RGB?
Check if your MUX board relies on SCART pin 16 for blanking. If the correct voltage is missing, the TV may stay in composite mode or show no picture. Also verify the selected input, the sync signal and the wiring of the RGB mod.

### Do I always need a sync combiner?
For normal PC RGBHV output connected to a SCART RGB input, use a suitable sync combiner. If a source already supplies compatible RGBS, combining is unnecessary; correct sync attenuation, wiring and blanking may still be required. Do not assume that an EDID requesting composite sync changes the actual output format.

### Can I add blanking voltage myself?
Use a purpose-built blanking adapter or a verified circuit designed for the receiving input. A standard SCART pin 16 needs 1–3 V under its specified load, not a direct connection to a 5 V supply. Do not inject voltage into VGA pin 9 without suitable isolation from other power sources. Internal blanking modifications are chassis-specific and should only be handled by qualified personnel.

### What if my mod always forces RGB mode?
You do not need the adapter to supply blanking if the mod already selects RGB correctly. A suitable sync combiner such as the HD15-2-SCART can be used as long as the signal levels, sync format and CRT timings are compatible.

### Does a 3.2 V reading on VGA pin 9 mean RGB SCART cannot work?
No. It means that the output should not be relied upon as a 5 V supply. A correctly powered VGA-to-SCART adapter with its own blanking circuit can still work with the RGB signal. VideoAmp or the externally powered Retro Upgrades VGA2SCART are examples.

### Does VideoAmp supply 5 V on VGA pin 9 or on SCART pin 16?
VideoAmp supplies 5 V on pin 9 of its VGA pass-through port for compatible downstream equipment. SCART RGB blanking is a separate low-voltage control function. When using VGA pass-through, leave SCART OUT disconnected on the regular V5.2; request the Pro model for simultaneous use. Frequency protection, when enabled, covers both ports and the other video outputs.

### Will a sync combiner or DP2VGA make 31 kHz safe for my 15 kHz TV?
No. The GPU must generate suitable 15 kHz timings before the CRT receives the signal. VideoAmp can provide additional horizontal frequency protection when configured correctly, but it does not convert scan rates. See the CRT hardware safety page below.

---

## ✅ Related

- 👉 [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- 👉 [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- 👉 [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3))
- 👉 [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- 👉 [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- 👉 [Glossary: CRT Signals & Hardware Explained](Glossary:-CRT-Signals-&-Hardware-Explained)
- ⚠️ [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

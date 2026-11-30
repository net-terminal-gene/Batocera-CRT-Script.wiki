# 🔌 Recommended Adapters, Sync Solutions & Transcoders
 
There are many VGA-to-SCART adapters and sync solutions available, each with their own pros and cons. This page outlines various popular devices, with commentary based on testing and community feedback (primarily from the GroovyArcade and Batocera CRT communities).

---
<details>
<summary><strong>📚 Table of Contents (click to expand)</strong></summary>

- [Choosing the source DAC](#choosing-the-source-dac)
- [🧠 Types of VGA to SCART Solutions](#-types-of-vga-to-scart-solutions)
  - [1. VGA to SCART Cable (Passive)](#1-vga-to-scart-cable-passive)
  - [SCART switching and VGA pin 9 power](#scart-switching-and-vga-pin-9-power)
  - [💬 Notes on Low-Quality Prebuilt Cables](#-notes-on-low-quality-prebuilt-cables)
  - [Audio and video interference](#audio-and-video-interference)
  - [❌ MiSTer VGA to SCART Cables (MiSTer-only, not PC)](#-mister-vga-to-scart-cables-mister-only-not-pc)
  - [2. Sync Combiner / SCART Adapter (Active)](#2-sync-combiner--scart-adapter-active)
    - [Retro Upgrades VGA2SCART power selection](#retro-upgrades-vga2scart-power-selection)
  - [3. 🔄 Transcoders](#3--transcoders)

- [⚙️ Summary of Scart Devices](#-summary-of-scart-devices)

- [🔄 Transcoders (RGB → Component, S-Video, Composite)](#-transcoders-rgb--component-s-video-composite)
  - [🎯 Component (YPbPr) Transcoders](#-component-ypbpr-transcoders)
  - [📺 Composite / S-Video Transcoders](#-composite--s-video-transcoders)
    - [Preferred encoder: njz3 AD723](#preferred-encoder-njz3-ad723)
    - [Antonio Villena VGA to Composite / S-Video: No Longer Recommended](#antonio-villena-vga-to-composite--s-video-no-longer-recommended)

- [📝 Encoder Chip Comparison](#-encoder-chip-comparison)

- [❌ Known Issues with Certain Adapters](#-known-issues-with-certain-adapters)
  - [🧱 Tim Worthington’s Sync Blocking Behavior](#-tim-worthingtons-sync-blocking-behavior)
    - [Sync blocking and input selection](#sync-blocking-and-input-selection)
- [⚡ Sync Filtering Problems with Microcontroller-Based Devices](#-sync-filtering-problems-with-microcontroller-based-devices)

- [🧠 Commercial Sync Combiners (e.g., Extron Interfaces)](#-commercial-sync-combiners-eg-extron-interfaces)
- [🧠 Recommended: VideoAmp / VideoAMP](#-recommended-videoamp--videoamp)

- [✅ Conclusion](#-conclusion)
  - [🏆 Recommended SCART Devices (in order of robustness)](#-recommended-scart-devices-in-order-of-robustness)
  - [🏆 Recommended Component (YPbPr) Transcoders](#-recommended-component-ypbpr-transcoders)
  - [🟢 GreenAntz RGB to Component Transcoder](#-greenantz-rgb-to-component-transcoder)
  - [🧠 Developer Insight – GreenAntz vs Bitfunx](#-developer-insight--greenantz-vs-bitfunx-from-andrew-zebidee)
  - [🏆 Recommended Composite / S-Video Transcoders](#-recommended-composite--s-video-transcoders)

- [🔍 AD723 vs. CXA2075 – Why the AD723 *Can* Look Better for VGA → Composite/S-Video](#-ad723-vs-cxa2075--why-the-ad723-can-look-better-for-vga--composites-video)

</details>

---

## Choosing the source DAC

For supported AMD systems without native VGA or DVI-I, the [njz3 DP2VGA (RTD2166-CG)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is the preferred DisplayPort-to-VGA DAC. It provides analog RGBHV, EDID passthrough and 5 V on VGA pin 9 in its normal USB-powered configuration. CableDeconn, Cable Matters 102026 and biaze ZH277 remain supported alternatives; see [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for specific models and power differences.

The DAC is upstream of the sync combiner, analog interface, transcoder or encoder described on this page. It does not provide SCART blanking, combine sync as a dedicated hardware feature, or change the scan rate. HDMI is not a supported PC CRT output path for this workflow.

---

## 🧠 Types of VGA to SCART Solutions

Before looking at specific products, it’s important to clarify the categories:

### 1. VGA to SCART Cable (Passive)

A passive cable routes existing RGB and sync signals between connectors. It is only suitable when the source already provides compatible RGBS (combined sync), correct electrical levels and safe CRT timings. PC VGA normally provides separate HSync and VSync (RGBHV), which requires a suitable sync combiner for RGBS displays. HSync alone is not composite sync; do not short the two sync outputs together.

Some cables include USB or other power connections for a properly designed blanking/switching circuit, and a 3.5 mm audio plug to route separate PC audio into SCART. A power connection alone does not provide correct blanking levels or safe sync. Check the specific wiring and use purpose-built PC-compatible hardware.

### SCART switching and VGA pin 9 power

| SCART pin (TV input) | Function | Specified level |
|---|---|---|
| 15 / 11 / 7 | RGB | 0.7 Vpp per channel into 75 Ω |
| 20 | Composite video input / RGB synchronization | Nominal 1 Vpp CVBS including sync, or compatible video-level composite sync |
| 16 | RGB selection / fast blanking | 0–0.4 V composite; 1–3 V RGB into 75 Ω |
| 8 | AV selection / aspect ratio (slow switching) | 0–2 V inactive; 4.5–7 V 16:9; 9.5–12 V 4:3 |

VGA pin 9 is a power connection, not a SCART blanking or switching signal. Use an appropriate circuit to generate the specified voltages under load. **Do not connect raw 5 V or 12 V directly to SCART pin 16.** A resistor alone cannot raise a 5 V supply to the 4:3 switching range on pin 8. Some TVs allow AV selection manually; pin 8 does not replace pin 16.

| VGA source | Pin 9 voltage |
|---|---|
| njz3 DP2VGA (normal USB-powered configuration) | 5 V |
| VideoAmp VGA pass-through (when powered) | 5 V supplied by VideoAmp itself |
| CableDeconn | ~5.0 V |
| Cable Matters 102026 | ~3.2 V |
| biaze ZH277 | ~3.19 V |
| Native VGA / DVI-I | Varies by hardware |

These are documented voltage values, not guaranteed current ratings. Use a fully wired cable and a suitable supply, and avoid backfeeding or joining independent power sources. The lower-voltage DACs can still supply RGBHV to independently powered adapters.

See [RGB SCART vs RGB-Modded CRTs - How Blanking & Sync Work](RGB-SCART-vs-RGB%E2%80%90Modded-CRTs-%E2%80%94-How-Blanking-&-Sync-Work) for the detailed explanation and voltage illustration, and [SCART pinout reference](https://pinoutguide.com/Audio-Video-Hardware/SCART_pinout.shtml) for electrical specifications.

---

### 💬 Notes on Low-Quality Prebuilt Cables

However, despite appearing feature-rich, many are:

- **Unshielded** or poorly grounded
- Lacking proper **sync attenuation** or filtering
- Prone to **interference and noise** (both visual and audible)

⚠️ These cables can work, but are often not recommended for high-quality CRT setups.

---

### Audio and video interference

- Check cable seating, shielding, grounding and routing before adding filters. Keep analog video and audio away from noisy power supplies when practical.
- For suspected high-frequency EMI/RFI, try appropriately sized clip-on ferrite cores around the **complete cable**. They add common-mode impedance without inserting a transformer directly in the audio path; the intended audio level and frequency response are normally preserved. Effectiveness depends on ferrite material and frequency, not just diameter.
- Ferrite cores **do not break an electrical ground loop** and generally do not remove fundamental 50/60 Hz ground-loop hum. If the analog audio connection is confirmed to be the cause, consider a suitable, well-specified line-level isolation transformer. Cheap isolators can reduce volume, alter bass or treble and introduce distortion. Compare at matched listening levels.
- A true digital USB isolator is a different device. Check USB speed, power and audio device compatibility before using one. Never disconnect protective earth to remove noise.

See [Glossary - Ferrite cores vs ground loop isolators](Glossary:-CRT-Signals-&-Hardware-Explained#ferrite-cores-vs-ground-loop-isolators) for more information.

---

### ❌ MiSTer VGA to SCART Cables (MiSTer-only, not PC)

MiSTer “VGA to SCART” cables can be wired specifically for the MiSTer analog I/O board and its configured sync output. The DE-15 connector alone does not establish PC compatibility. Some harnesses repurpose sync or other pins for SCART blanking.

<details>
<summary>📄 Click for more technical details (MiSTer vs PC VGA pinout)</summary>

A conventional PC VGA output normally uses pin 13 for HSync (or composite sync if supported and configured), pin 14 for VSync, pin 9 for a DDC/EDID power supply if present, and pins 12/15 for DDC data/clock. Pin 9 voltage and available current vary by device; it is not a universal high-current 5 V supply.

As an example of different wiring, the [Retro Upgrades MiSTer VGA to SCART cable](https://www.retroupgrades.co.uk/product/vga-to-scart-mister-cable/) uses VGA pin 14 for SCART blanking and leaves pin 9 unconnected. This is not appropriate for a normal PC RGBHV output, where pin 14 carries VSync. Other MiSTer-specific cables may use different wiring; never infer their wiring from the connector alone.

Use dedicated PC-compatible RGBHV-to-RGBS hardware and the correct blanking circuitry. Do not repurpose DDC or sync lines as power rails. Incorrect wiring may cause unstable video or electrical stress.

> 🔒 Treat MiSTer-specific SCART cables as MiSTer-only harnesses unless the exact wiring is independently confirmed suitable for the source and display.

</details>

---

### 2. Sync Combiner / SCART Adapter (Active)

🔹 These devices **combine Horizontal + Vertical sync** into Composite Sync (CSync), and may:
- Supply blanking voltage to **SCART pin 16** (forces RGB mode)
- Include basic signal filtering or line drivers

🧠 These are **not full converters**, but they make VGA output more compatible with TVs and SCART equipment.  
Examples: **UMSA**, **Retro Upgrades VGA2SCART**, and **Mike Chi’s open-source VGA2SCART design**. Blanking capability depends on the implementation.

#### Retro Upgrades VGA2SCART power selection

The [Retro Upgrades VGA2SCART Sync Converter](https://www.retroupgrades.co.uk/product/vga2scart/) includes an onboard jumper selecting VGA pin 9 or Micro USB as its power source. Its product documentation specifies low-voltage RGB blanking through Micro USB. Select Micro USB and use a suitable 5 V supply when the source DAC cannot provide adequate VGA power (for example, Cable Matters or biaze). For VGA-powered operation, verify the available voltage/current and the exact hardware revision's blanking behavior before relying on it. Disconnect power before moving the jumper.

Do not assume the original Mike Chi design or other commercial derivatives include the same blanking circuit. The adapter combines sync; it does not change scan rates.

---

### 3. 🔄 Transcoders

🔹 These are **active devices** that **translate one analog signal format to another**, such as:

- **VGA (RGBHV) → Component (YPbPr)**
- **SCART (RGBS) → Component (YPbPr)**
- **Compatible 15 kHz RGB → S-Video / Composite (CVBS)** (analog video encoding)

🧠 These units convert analog signal formats. RGBHV to RGBS is sync combining, not color-space transcoding; composite sync is not Composite video. None of these functions inherently changes scan rates. The source must already produce timings compatible with the receiving device.

⚠️ **Digital formats like HDMI are not used here.** These tools work strictly with **analog RGB/YPbPr signals**.


---

## ⚙️ Summary of Scart Devices

| Device | Vendor / Creator | Notes |
|--------|------------------|-------|
| **VideoAmp / VideoAMP** | njz3 & Bandicoot | Advanced VGA / analog RGB interface with RGB amplification, active sync protection, SCART RGB output, RGBS output, VGA pass-through with its own 5 V pin 9 output, optional EDID emulation, audio routing, and GunCon / GunCon2 sync support. Frequency protection covers all video outputs when enabled. Can also feed compatible downstream transcoders / encoders that accept SCART RGB, RGBS, or VGA/RGBHV input. See the [dedicated VideoAmp wiki page](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) for full details. |
| **HD15-2-SCART** | Rondo Products | The HD15-2-SCART is an excellent sync-combiner and VGA-to-SCART adapter for RetroTINKs, PVMs, Extron equipment and RGB-modded CRTs. However, it is generally not recommended as a universal solution for factory SCART televisions because it does not generate the SCART RGB blanking voltage required by many consumer TVs to enter RGB mode automatically. |
| **UMSA (Ultimate SCART Adapter)** | ArcadeForge | Combines RGBHV sync for suitable 15 kHz RGB SCART inputs; requires a regulated external 5 V supply. [Manufacturer documentation](https://arcadeforge.net/UMSA/UMSA-Ultimate-SCART-Adapter::57.html). |
| **VGA2SCART Sync Converter** | Retro Upgrades | Modified Mike Chi design; onboard VGA pin 9 / Micro USB power selector. Micro USB RGB blanking documented by the manufacturer. |
| **RetroTINK VGA to SCART** | Mike Chi (Open Source) | Lacks pin 16 voltage; RGB mode must be forced manually. |
| **The Ultimate VGA to SCART Adapter** | Scart Vader ([Hackaday](https://hackaday.io/project/165634-the-ultimate-vga-to-scart-adapter)) | Uses PIC microcontroller for sync filtering. Has issues with **slow sync recovery**. DIY build available. |
| **VGA to SCART Adapter** | Tim Worthington | Has sync protection; loss of sync or switching voltage can cause some TVs to change inputs. |
| **The Ultimate VGA to SCART Adapter - Arcade Express Version** | Arcade Express | Known grounding issues; reported **ground loop noise** in picture/audio. |
| **VGA-SCART CONVERTER F-15** | sirMagb ([Hackaday](https://hackaday.io/project/182801-vga-to-scart-box)) | Enhanced take on the Scart Vader design with improved sync handling. **DIY only**. |
| **MonochromeRGB** | Aitor Gómez García ([Hackaday](https://hackaday.io/project/176201-monochromergb)) | VGA to SCART adapter for monochrome displays. **DIY only**. |
| **MonochromeVGA** | Aitor Gómez García ([Hackaday](https://hackaday.io/project/166041-monochromevga)) | VGA to monochrome VGA adapter. **DIY only**. |
| **Low-Quality Prebuilt VGA to SCART Cables** | Various (RetroCables ES, Arcade Express, etc.) | May include power for blanking/switching circuitry, but can suffer from **poor shielding**, **weak sync integrity**, and **audio interference**. |

---

## 🔄 Transcoders (RGB → Component, S-Video, Composite)

Transcoders convert **RGB signals (like VGA or SCART)** into **other analog formats**, such as **YPbPr (Component)**, **Composite**, or **S-Video**.  
These are useful when your CRT or capture device only supports one of those inputs.

> **VideoAmp note:** VideoAmp can precede a compatible analog transcoder or encoder. Select the correct output, sync configuration and RGB signal levels for the downstream device; do not feed amplified arcade-level RGB into a VGA-level encoder. VideoAmp does not convert scan rates. Its configurable horizontal frequency protection covers all outputs when enabled, but does not validate every timing parameter.

---

### 🎯 Component (YPbPr) Transcoders

| Device | Signal | Notes |
|--------|--------|-------|
| **GreenAntz RGB to Component Transcoder** | SCART/VGA → Component | Open-source build with active sync filtering. See [ArcadeControls thread](http://forum.arcadecontrols.com/index.php/topic,164245.0.html) and [Facebook post](https://www.facebook.com/groups/444560212348840/permalink/1992573517547494/?mibextid=rS40aB7S9Ucbxw6v). |
| **RGB VGA to YPbPr Component**<br>by linuxbot3000 | VGA → Component | Available via [eBay](https://www.ebay.com/itm/174166352619). Simple and reliable transcoder for 15kHz/31kHz signals. |
| **RetroTINK RGB2COMP** | SCART → Component | [Official site](https://www.retrotink.com/product-page/rgb2comp). Premium transcoder with built-in sync and color level handling. |
| **Bitfunx RGBS VGA/SCART to YPBPR/YCBCR** | SCART/VGA → Component | See [AliExpress listing](https://www.aliexpress.com/item/502689543.html). Known working, but color wiring is non-standard:<br>• Green → Pb<br>• Red → Y<br>• Blue → Pr |
| **SCART RGBS to YPbPr Transcoder**<br>(AliExpress) | SCART → Component | [AliExpress listing](https://www.aliexpress.com/item/502689543.html). Known working, but color wiring is non-standard:<br>• Green → Pb<br>• Red → Y<br>• Blue → Pr |
| **Arcade Express SCART to YPbPr Converter** | SCART → Component + S-Video | [Product link](https://www.arcadexpress.com/en/video-converters/615-convertidor-de-video-rgbs-scart-a-ycbcr-ypbpr-.html?mot_tcid=75c33dde-5be2-4fc6-ba75-933c02460a9b). Can also be found by searching AliExpress for “SCART RGBS to YUV YCBCR Video Converter”. |

---

### 📺 Composite / S-Video Transcoders

| Device | Signal | Notes |
|--------|--------|-------|
| **VGA to S-Video / CVBS Encoder**<br>by **njz3** | VGA (RGBHV or RGBS) → S-Video / Composite | 🟢 **Preferred recommendation.** AD723-based encoder with a proper Composite Luma Trap, separate PAL and NTSC frequency tuning capacitors, configurable sync and input termination. See the dedicated [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) Wiki page. |
| **RGB VGA to NTSC S-Video / Composite**<br>by **linuxbot3000** | VGA (RGBHV) → Composite / S-Video | Available via [eBay](https://www.ebay.com/itm/174151197805). Uses the **CXA2075** encoder. An alternative for compatible NTSC setups. |
| **AxunWorks RGB to Composite & S-Video v2.0** | SCART (RGBS) → Composite / S-Video | [Product page](https://www.axunworks.com/product-p341706.html). Accepts SCART RGBS. Check the input sync and colour standard for your setup. |
| **VGA to Composite / S-Video**<br>by **Antonio Villena** | VGA (RGBHV with sync-combiner version) → Composite / S-Video | ❌ **No longer recommended for new purchases.** Retained here for reference and existing owners. See the reliability notes below. |

#### Preferred encoder: njz3 AD723

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Front.jpg" alt="njz3 AD723 VGA to S-Video and CVBS encoder" width="500" />
</p>

Developed with PC-based CRT gaming in mind, this encoder accepts native 15 kHz analog RGB and provides S-Video and Composite without digital scaling or frame buffering. The Composite Luma Trap reduces cross-colour artifacts, while separate PAL and NTSC frequency tuning capacitors allow fine adjustment of visible dot crawl. RGBHV and RGBS are supported with the appropriate configuration.

The encoder can be powered by a suitable 5 V supply on VGA pin 9 (`JVGA_VCC` closed), such as the USB-powered DP2VGA or the powered VideoAmp VGA pass-through. With Cable Matters or biaze connected directly, use the encoder's own USB-C supply with `JVGA_VCC` open. VideoAmp supplies its own 5 V on pin 9 of its pass-through, so the incoming DAC's pin 9 voltage need not be the source of that power. Do not connect both power sources or assume unlimited current availability.

For specifications, power options, jumpers, PAL/NTSC timing requirements, tuning instructions and availability, see the dedicated Wiki page:

➡️ [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)

#### Antonio Villena VGA to Composite / S-Video: No Longer Recommended

> [!WARNING]
> This encoder was previously recommended for its AD723-based video output. Due to recurring reports of defective units and inconsistent operation from CRT community members, it is no longer recommended for new Batocera CRT setups. The njz3 AD723 encoder is now the preferred solution.

Community reports from June to November 2026 include:

- Units reportedly arriving non-functional or requiring replacement.
- Colour flickering or chroma instability, particularly near the top of the picture, including reports involving replacement units.
- Vertical picture instability or jumping in some setups.
- An intermittent S-Video connection that temporarily improved when pressure was applied near the connector solder joints, suggesting a possible assembly or connection issue.

Some customers reported receiving replacement units or troubleshooting assistance from the seller. A functioning unit can still produce a good picture, but the recurring reports raise concerns about consistency and quality control. The cause of every reported fault has not been established, and these reports do not establish a defect rate across all units.

If you already own a working unit, there is no need to replace it solely because the recommendation has changed. If you experience problems, verify the source timings, sync, power supply, cables and television input, and contact the seller if a hardware fault is suspected. Do not apply pressure to a powered PCB or modify the board as a troubleshooting shortcut.

---

## 📝 Encoder Chip Comparison

- **AD723 (njz3):** A well-suited RGB-to-TV encoder for native 15 kHz PC output. The njz3 implementation includes a Composite Luma Trap and adjustable PAL/NTSC oscillator tuning.
- **CXA2075 (linuxbot3000):** A Sony analog video encoder used in alternative designs. Image quality depends on the implementation, sync conditioning, filtering, source timings and television decoder.

The encoder IC alone does not determine picture quality or reliability. The surrounding circuit, assembly quality, power and timing compatibility also matter.

⚠️ If converting from **VGA (RGBHV)** to Composite/S-Video, choose hardware that explicitly accepts separate HSync and VSync or use a compatible sync solution when required. An RGBS-only encoder requires suitable combined sync and electrical levels.

---

📝 Note:  
These analog encoders do not upscale or digitize the signal. They preserve compatible input timings, including native 15 kHz progressive and interlaced modes. Be mindful of sync levels, colour standards and source timing requirements.

---

## ❌ Known Issues with Certain Adapters

### 🧱 Tim Worthington’s Sync Blocking Behavior

When protection blocks out-of-range sync, some TVs may mute the image or return to another input. Behavior depends on how the TV detects sync and SCART switching voltages.

#### Sync blocking and input selection

Loss of sync and loss of SCART input-selection voltage are separate events. An adapter's circuit may link those functions, so the TV can change inputs during mode transitions. Do not bypass frequency protection as a general troubleshooting step or modify the blanking circuitry using an unverified wiring recipe. The safety of the CRT takes priority over uninterrupted input selection. Consult the exact adapter revision's documentation for supported configuration options.

---

## ⚡ Sync Filtering Problems with Microcontroller-Based Devices

The Scart Vader–style adapters (e.g. from Hackaday or Arcade Express) often use a **PIC16F18313** to:
- Filter sync
- Generate 12V from 9V
- Prevent invalid signals from reaching the display

Unfortunately:
- Some implementations can take longer to recover sync during game resolution switches
- Check the hardware revision and available firmware; recovery behavior may differ
- Some Arcade Express units have been reported to exhibit grounding or assembly issues

---

### 🧠 Commercial Sync Combiners (e.g., Extron Interfaces)

Some retro CRT enthusiasts use **Extron RGB Interfaces** or similar professional gear to convert **RGBHV (VGA)** to **RGBS (SCART-compatible)**.

These devices are originally designed for **professional AV** and **presentation systems**, and can serve as **sync combiners**, **signal buffers**, and **level shifters**.

---

🛠️ **Example Models**

- **Extron RGB 109xi** – Compact VGA/RGB interface with buffered sync  
- **Extron RGB 203Rxi** – With adjustable horizontal & vertical sync outputs  
- **Extron RGB 190** – Commonly used in retro setups; sync combine supported  
- **Extron RGB 580xi** – Rack-mountable with advanced signal processing  

---

⚠️ **Important: Sync Voltage Safety**

Many Extron RGB interfaces provide TTL-level sync, which may be too high for consumer SCART inputs. A suitable video-level sync signal is required; nominal CVBS is 1 Vpp including approximately 0.3 V sync amplitude into 75 Ω.

Use a verified sync attenuator or interface designed for the specific output amplitude, source impedance and receiving termination. A 470 Ω series resistor is not a universal solution. Check the exact model's manual and supported output settings. Do not feed unattenuated TTL sync to a consumer SCART video input.

---

⚠️ **SCART Blanking Voltage Warning**

> Extron interfaces do **not** supply the **+1V to +3V blanking voltage** on **SCART pin 16**, required for enabling RGB mode on consumer TVs.

This means:

- ❌ Most **consumer CRT TVs** will not switch into RGB mode without external voltage on pin 16  
- ✅ RGB may work with a compatible SCART switch or adapter that explicitly generates appropriate RGB blanking; verify the model and revision  
- ✅ Not an issue if you're connecting to **professional monitors (PVM/BVM)**, which don’t use SCART blanking logic

---

## 🧠 Recommended: VideoAmp / VideoAMP

For users who want more than a simple VGA-to-SCART cable or basic sync combiner, **VideoAmp** is one of the most complete analog RGB interface solutions available for CRT use.

It is especially useful because it combines several CRT-friendly functions in one board:

- RGB video amplification for arcade monitor input levels
- VGA RGBHV input
- Combined sync output for arcade / SCART use
- Selectable sync polarity
- Configurable horizontal frequency protection on all video outputs when enabled in firmware or through the onboard jumpers
- RGB SCART output for consumer CRT TVs and compatible SCART RGB devices
- RGBS output for arcade monitors and compatible RGBS devices
- VGA pass-through / EDID output with RGBHV or RGB + combined sync options, and 5 V supplied by VideoAmp itself on VGA pin 9
- Optional EDID emulation
- Audio input routed to SCART
- GunCon / GunCon2 sync support
- Optional keyboard emulation
- Optional JammaMia / MegaAdapter extension support

VideoAmp can also be used before compatible external transcoders or encoders, including the [njz3 AD723 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29). When correctly powered, VideoAmp supplies 5 V from its own supply on VGA pass-through pin 9, independent of the source DAC's pin 9 voltage. Frequency protection covers SCART, VGA pass-through (including original HSync or combined CSync) and the other RGBS video outputs when enabled and set to the appropriate horizontal frequency range. It does not validate vertical refresh or every other timing parameter.

On the regular V5.2, it is highly recommended to leave SCART OUT disconnected when using the VGA pass-through port. **Explicitly request the V5.2 Pro when ordering if both outputs will be used simultaneously.** Only the Pro model has the extra amplification for that purpose; it is not a firmware option.

The [DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) can pass VideoAmp's optional hardware EDID back to the GPU. This can complement Batocera's software EDID setup; neither EDID method is a hardware safety filter.

> **Important:** VideoAmp is not a scaler, downscaler, or transcoder.  
> The PC/GPU must still output the correct CRT-compatible mode, and any Component, S-Video, or Composite conversion must be handled by a separate downstream transcoder/encoder.

For the full explanation, connector overview, Batocera-specific EDID notes, VideoAmp V5.2 / V5.2 Pro details, and usage examples, see:

➡️ [Dedicated VideoAmp wiki page](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)

Original project / discussion links:

- [VideoAmp thread on Arcade-Projects](https://www.arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/)
- [VideoAmp thread on Gamoover](https://www.gamoover.net/Forums/index.php?topic=44224.0)

---
## ✅ Conclusion

When choosing an adapter, sync combiner, or transcoder:

- 🧠 Choose suitable frequency protection where available; check its configuration and expected behavior during mode changes. Never sacrifice CRT safety to avoid input switching.  
- 🛡️ Always choose devices with **proper shielding** and **solid grounding**  
- 🔌 Look for adapters that supply **blanking voltage** on SCART pin 16 when needed  
- ⚠️ Be cautious of poorly shielded cables and noisy sync lines. Try ferrite cores for suspected EMI/RFI before inserting analog audio isolators; use electrical isolation for confirmed ground loops.  

---

### 🏆 Recommended SCART Devices (in order of robustness):

1. **VideoAmp / VideoAMP** — Full-featured VGA / analog RGB interface with RGB amplification, sync protection, SCART RGB, RGBS, VGA pass-through, optional EDID, audio routing, and GunCon / GunCon2 sync support. See the [dedicated VideoAmp page](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID).  
2. **sirMagb’s F-15** — Reliable, improved version of the Scart Vader with better sync handling  
3. **UMSA (Ultimate SCART Adapter)** — Classic and trusted
4. **VGA2SCART Sync Converter (Retro Upgrades)** - Selectable VGA pin 9 or Micro USB power, with documented Micro USB RGB blanking  

---

These are the project’s existing recommendations for compatible configurations. Match the exact hardware revision, sync levels, blanking and scan rates to the display.

---

### 🏆 Recommended Component (YPbPr) Transcoders

1. **GreenAntz RGB to Component Transcoder**  
   Offers the **best video quality** in this category, with robust signal handling and accurate colors.  
   🔗 [Forum thread detailing the latest PCB revisions](https://forum.arcadecontrols.com/index.php/topic,164245.0/all.html)

2. **RGB VGA to YPbPr Component**  
   by **linuxbot3000** (Available on eBay)  
   A reliable transcoder with solid community feedback.

3. **Bitfunx RGBS VGA/SCART to YPBPR/YCBCR**  
   Affordable and accessible SCART/VGA to component transcoder sold via AliExpress and resellers.  
   Note: Color channel labeling differs slightly (e.g. Green = Pb, Red = Y, Blue = Pr)

---

These options are documented in the CRT community. Compatibility and image quality depend on the specific adapter revision, source timing, signal levels and display.

---

### 🟢 GreenAntz RGB to Component Transcoder  
[ArcadeControls Forum Thread](https://forum.arcadecontrols.com/index.php/topic,164245.0/all.html)  

The **GreenAntz RGB → Component transcoder** is one of the most highly recommended options for converting RGB (SCART or VGA) to YPbPr component video. It offers a clean analog signal path, zero lag, and precise control over video output characteristics.  

#### 🔧 Key Features:
- Accepts both **RGBS and RGBHV** inputs
- Built-in **sync combiner** with superior sync-tip filtering
- Outputs **YPbPr component video** with excellent signal integrity
- **Adjustable potentiometers** for fine-tuning Pr and Y levels
- Powered by **USB-C** (convenient for modern setups)
- Compact, high-quality PCB with clear labeling
- No digital processing or scaling — **zero input lag**

#### 💡 Why It's Better:
- Sync integration is cleaner than most BA7230-based units
- Produces **brighter, clearer images** with more vibrant colors
- Several users note it's visually indistinguishable from native RGB on 15kHz CRTs
- Particularly well-suited for use with **consumer CRTs** that only accept component input

#### 🗣️ Community Feedback:
> “I’d struggle to tell the difference between RGB and YPbPr.”  
> “GreenAntz sync integration with luma has tighter sync‑tip filtering… image is brighter, clearer and has stronger colours.”

---

➡️ If you need the **best quality RGB → Component output** for CRT use, GreenAntz is a top-tier analog transcoder solution.

---

### 🧠 Developer Insight – GreenAntz vs Bitfunx (from Andrew "Zebidee")

According to Andrew (“Zebidee”), the creator of the GreenAntz RGB to Component Transcoder:

> The Bitfunx unit is a **direct clone** of an older, pre-GreenAntz design that we originally shared as a **hobby project** on AussieArcade.com and GitHub back in 2018. Bitfunx added a basic sync circuit — based on the well-known "Tom Engdahl composite sync" design from the 1990s — but otherwise made no meaningful technical improvements.

🛠️ **Key Differences and Issues with Bitfunx:**

- **No voltage regulation:** Bitfunx lacks proper regulation circuitry, which results in **inconsistent signal levels**.
- **Poor color saturation and "flickeriness":** This is especially noticeable on games with large uniform color areas (*Time Pilot*, *Alex Kidd*, *Wonder Boy*, etc.).
- **Outdated sync logic:** The composite sync is generated using an older logic IC, which may **not be compatible with some GPUs** (especially those outputting TTL-level sync signals).
- **No sync-tip clamping:** The sync circuit used by Bitfunx **does not inject properly clamped sync** into the Y (luma) signal. This can lead to **wandering sync** and fluctuating Y levels, reducing image stability and quality.
- **Visual artifacts:** While the difference can be subtle, color reproduction on Bitfunx units may appear **washed out** — described as *“butter scraped over too much bread”*. Once noticed, the issue becomes difficult to ignore.

📚 *Note from Andrew:*  
> “The reason Bitfunx handles sync differently is because we hadn’t sorted sync out properly yet in 2018 — the older schematics didn’t cover that part. I worked it out later after a lot of testing. Learned a lot with this project!”

Despite its flaws, the Bitfunx unit remains widely available and budget-friendly, which explains its popularity. However, users who compare it side-by-side with GreenAntz often **notice a significant quality difference** and end up upgrading.

> “Some people DO notice — and they come to me for GreenAntz.”  
> — Andrew (“Zebidee”)

---


### 🏆 Recommended Composite / S-Video Transcoders

1. **VGA to S-Video / CVBS Encoder**  
   by **njz3**  
   **Preferred recommendation** for Batocera CRT setups requiring S-Video or Composite. Based on the AD723 with a proper Luma Trap, separate PAL/NTSC frequency tuning capacitors and support for appropriately configured RGBHV or RGBS input.  
   🔗 [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)

2. **RGB VGA to NTSC S-Video / Composite**  
   by **linuxbot3000**  
   Based on the **CXA2075** encoder chip. An alternative for compatible NTSC setups.  
   🔗 [eBay listing](https://www.ebay.com/itm/174151197805) *(availability may vary)*

3. **RGB to Composite & S-Video Ver2.0**  
   by **AxunWorks**  
   An alternative for compatible RGBS sources, rather than a direct replacement for every RGBHV setup.  
   🔗 [AxunWorks product page](https://www.axunworks.com/product-p341706.html)

> [!NOTE]
> Antonio Villena's VGA to Composite / S-Video encoder has been removed from the recommended list due to recurring community reports of reliability issues. See the [No Longer Recommended section](#antonio-villena-vga-to-composite--s-video-no-longer-recommended) above.

---

These are useful when converting 15kHz RGBHV or RGBS into **legacy display formats** such as Composite or S-Video, for use with older consumer CRTs, VHS capture devices, or TVs without SCART/component inputs.

---
## 🔍 AD723 vs. CXA2075 – Why the AD723 *Can* Look Better for VGA → Composite/S-Video

| Feature | **AD723 (njz3)** | **CXA2075 (linuxbot3000)** |
| --- | --- | --- |
| Input on the referenced device | VGA RGBHV or RGBS with appropriate configuration | Compatible VGA/RGB source as specified by the adapter |
| Colour standards on the referenced device | Selectable PAL / NTSC | NTSC |
| Composite filtering | External Luma Trap implemented using the AD723 YTRAP connection | Depends on the encoder circuit implementation |
| Frequency tuning | Separate PAL and NTSC trimmer capacitors | No equivalent tuning feature documented on this page |
| Video output | S-Video and Composite | S-Video and Composite |
| Input timing | Native compatible 15 kHz modes | Compatible NTSC-family 15 kHz modes |

---

### 🧠 Why AD723 Looks Better in Practice

For PC-based CRT setups, the AD723 implementation by njz3 is particularly attractive because it combines a proper Composite Luma Trap with adjustable colour subcarrier frequency and configurable input sync. The Luma Trap reduces false colours by attenuating luminance detail near the colour subcarrier. Frequency tuning can help reduce the visibility of dot crawl. These are distinct functions.

The CXA2075 remains a viable alternative in a suitable circuit. Neither chip alone guarantees better image quality, timing compatibility or reliability. The television's decoder and the surrounding encoder circuit are also important.

➡️ For native 15 kHz RGB to S-Video or Composite, the preferred choice is the dedicated [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29).

For RF-only televisions, see [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF).

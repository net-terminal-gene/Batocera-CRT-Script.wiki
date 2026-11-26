# 🔌 Recommended Adapters, Sync Solutions & Transcoders
 
There are many VGA-to-SCART adapters and sync solutions available, each with their own pros and cons. This page outlines various popular devices, with commentary based on testing and community feedback (primarily from the GroovyArcade and Batocera CRT communities).

---
<details>
<summary><strong>📚 Table of Contents (click to expand)</strong></summary>

- [🧠 Types of VGA to SCART Solutions](#-types-of-vga-to-scart-solutions)
  - [1. VGA to SCART Cable (Passive)](#1-vga-to-scart-cable-passive)
  - [💬 Notes on Low-Quality Prebuilt Cables](#-notes-on-low-quality-prebuilt-cables)
  - [❌ MiSTer VGA to SCART Cables (MiSTer-only, not PC)](#-mister-vga-to-scart-cables-mister-only-not-pc)
  - [2. Sync Combiner / SCART Adapter (Active)](#2-sync-combiner--scart-adapter-active)
  - [3. 🔄 Transcoders](#3--transcoders)

- [⚙️ Summary of Scart Devices](#-summary-of-scart-devices)

- [🔄 Transcoders (RGB → Component, S-Video, Composite)](#-transcoders-rgb--component-s-video-composite)
  - [🎯 Component (YPbPr) Transcoders](#-component-ypbpr-transcoders)
    - [🟢 GreenAntz RGB to Component Transcoder](#-greenantz-rgb-to-component-transcoder)
  - [📺 Composite / S-Video Transcoders](#-composite--s-video-transcoders)
    - [Preferred encoder: njz3 AD723](#preferred-encoder-njz3-ad723)
    - [Antonio Villena VGA to Composite / S-Video: No Longer Recommended](#antonio-villena-vga-to-composite--s-video-no-longer-recommended)

- [📝 Encoder Chip Comparison](#-encoder-chip-comparison)

- [❌ Known Issues with Certain Adapters](#-known-issues-with-certain-adapters)
  - [🧱 Tim Worthington’s Sync Blocking Behavior](#-tim-worthingtons-sync-blocking-behavior)
  - [⚡ Sync Filtering Problems with Microcontroller-Based Devices](#-sync-filtering-problems-with-microcontroller-based-devices)

- [🧠 Commercial Sync Combiners (e.g., Extron Interfaces)](#-commercial-sync-combiners-eg-extron-interfaces)
- [🧠 Recommended: VideoAmp / VideoAMP](#-recommended-videoamp--videoamp)

- [✅ Conclusion](#-conclusion)
  - [🏆 Recommended SCART Devices (in order of robustness)](#-recommended-scart-devices-in-order-of-robustness)
  - [🏆 Recommended Component (YPbPr) Transcoders](#-recommended-component-ypbpr-transcoders)
  - [🏆 Recommended Composite / S-Video Transcoders](#-recommended-composite--s-video-transcoders)

- [🔍 AD723 vs. CXA2075 – Why the AD723 *Can* Look Better for VGA → Composite/S-Video](#-ad723-vs-cxa2075--why-the-ad723-can-look-better-for-vga--composites-video)

</details>

---

## 🧠 Types of VGA to SCART Solutions

Before looking at specific products, it’s important to clarify the categories:

### 1. VGA to SCART Cable (Passive)

🔹 Not a converter — just a direct **pin-to-pin cable** that connects RGBHV (VGA) to RGBS (SCART), assuming the GPU is outputting a compatible 15kHz signal.  
🧩 Requires correct timings (e.g., 320x240p or 640x480i) and sync polarity for the display to work.  
🔌 Some of these cables include:

- A **USB cable** for supplying 5V to SCART pin 16 (RGB mode) and pin 8 (AV switch)
- A **Molex connector** for providing 5V and/or 12V
- A **3.5mm audio male connector** to route audio into SCART


⚠️ These cables **do not modify the video signal** — there is **no true sync combining, filtering, or amplification**.  
They rely entirely on your GPU outputting a clean, compatible 15kHz signal (RGBHV, with HSync used directly as CSync).


---

### 💬 Notes on Low-Quality Prebuilt Cables

However, despite appearing feature-rich, many are:

- **Unshielded** or poorly grounded
- Lacking proper **sync attenuation** or filtering
- Prone to **interference and noise** (both visual and audible)

⚠️ These cables can work, but are often not recommended for high-quality CRT setups.

---

### ❌ MiSTer VGA to SCART Cables (MiSTer-only, not PC)

MiSTer “VGA to SCART” cables are wired specifically for the **MiSTer analogue I/O board**, not for a PC GPU.

- MiSTer can drive **3.3–5 V on specific VGA pins** (e.g. pin 9) to feed SCART pins 8/16 for AV + RGB switching. A PC follows the standard VGA pinout: pin 9 is only a weak EDID supply, and the DDC pins are **not** meant to be used for blanking or switching.
- These cables expect **TTL composite sync on a single pin** from MiSTer, while a PC outputs separate **H/V sync**. With a PC, sync and blanking voltages end up on the wrong SCART pins, so you usually get **no picture or very unstable sync**, and in the worst case you’re stressing the GPU’s DDC/sync lines.

👉 Treat MiSTer SCART cables as **MiSTer-only harnesses**. For PC + Batocera-CRT-Script, use **PC-standard VGA→SCART cables, VideoAMP, HD15-2-SCART**, or other devices listed on this page.

<details>
<summary>📄 Click for more technical details (MiSTer vs PC VGA pinout)</summary>

On the **MiSTer analogue I/O board**, the DE-15 “VGA” connector is a *multi-purpose analog port*, not a strict PC VGA output:

- **Pin 9** can supply **3.3–5 V** continuously to power adapters and drive SCART pins 8 (AV select) and 16 (RGB blanking).
- **Pin 13** typically carries **TTL-level composite sync** (H+V combined in MiSTer’s video pipeline).
- Some MiSTer-specific cables repurpose other pins or tie grounds in ways that assume MiSTer’s exact behaviour.

A **typical MiSTer VGA → SCART cable** often does something like:

- VGA **pins 1/2/3 → SCART 15/11/7** (R/G/B)
- VGA **pin 13 (TTL CSync) → SCART 20** (sync), sometimes through a resistor (≈470 Ω) to bring the level down
- VGA **pin 9 (5 V) → SCART 8 and 16**, with resistors to hit the right voltage ranges:
  - ~12 V on SCART **pin 8** (select AV / widescreen)
  - ~1–3 V on SCART **pin 16** (force RGB mode)

By contrast, a **PC GPU’s VGA output** is designed around the VESA standard:

- **Pin 13** = H-Sync (or composite sync in some cases)  
- **Pin 14** = V-Sync  
- **Pin 9** = weak **+5 V for EDID only** (not for driving loads like SCART 8/16)  
- **Pins 12 & 15** = DDC/ID data/clock  
- Sync outputs are designed to drive a **monitor input**, not to be re-routed through resistive ladders and SCART logic.

If you plug a MiSTer-only cable into a PC:

- The cable may try to use **PC pin 9 (EDID 5 V)** as if it were a robust 5 V rail for SCART switching → this can be **under-powered or out of spec**.
- The SCART blanking/switching voltages can be missing or unstable, causing:
  - TV staying on **composite/TV mode**
  - Wrong aspect ratio
  - Occasional black screen or input hopping
- Depending on the exact wiring, **DDC or V-Sync pins can be misused** (e.g. feeding pulses where the cable expects DC), which may create flicker, tearing, or very flaky sync.

None of this is catastrophic in most cases, but it’s **outside what PC GPUs and DDC lines are designed for**.  
That’s why the safe rule is:

> 🔒 **MiSTer SCART cables are for MiSTer only.**  
> Use dedicated **PC VGA → SCART** hardware (cables, VideoAMP, HD15-2-SCART, etc.) when driving a CRT from a PC.

</details>

---

### 2. Sync Combiner / SCART Adapter (Active)

🔹 These devices **combine Horizontal + Vertical sync** into Composite Sync (CSync), and may:
- Supply blanking voltage to **SCART pin 16** (forces RGB mode)
- Include basic signal filtering or line drivers

🧠 These are **not full converters**, but they make VGA output more compatible with TVs and SCART equipment.  
Examples: **UMSA**, **RetroTINK VGA2SCART**, **Mike Chi’s open source design**

---

### 3. 🔄 Transcoders

🔹 These are **active devices** that **translate one analog signal format to another**, such as:

- **VGA (RGBHV) → Component (YPbPr)**
- **SCART (RGBS) → Component (YPbPr)**
- **VGA (RGBHV) → RGBS**
- **RGBS → Composite Sync (CSync)** (in some niche tools)

🧠 These units go beyond passive adapters or sync combiners — they **convert** signal formats to ensure compatibility with consumer CRTs or PVMs.

⚠️ **Digital formats like HDMI are not used here.** These tools work strictly with **analog RGB/YPbPr signals**.


---

## ⚙️ Summary of Scart Devices

| Device | Vendor / Creator | Notes |
|--------|------------------|-------|
| **VideoAmp / VideoAMP** | njz3 & Bandicoot | Advanced VGA / analog RGB interface with RGB amplification, active sync protection, SCART RGB output, RGBS output, VGA pass-through, optional EDID emulation, audio routing, and GunCon / GunCon2 sync support. Can also feed compatible downstream transcoders / encoders that accept SCART RGB, RGBS, or VGA/RGBHV input. See the [dedicated VideoAmp wiki page](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) for full details. |
| **HD15-2-SCART** | Rondo Products | The HD15-2-SCART is an excellent sync-combiner and VGA-to-SCART adapter for RetroTINKs, PVMs, Extron equipment and RGB-modded CRTs. However, it is generally not recommended as a universal solution for factory SCART televisions because it does not generate the SCART RGB blanking voltage required by many consumer TVs to enter RGB mode automatically. | Arcade Forge | Classic design; limited stock; lacks advanced sync protection. |
| **VGA2SCART Sync Converter** | Retro Upgrades | Based on Mike Chi’s open-source design. Includes USB-powered **SCART pin 16 blanking voltage**. |
| **RetroTINK VGA to SCART** | Mike Chi (Open Source) | Lacks pin 16 voltage; RGB mode must be forced manually. |
| **The Ultimate VGA to SCART Adapter** | Scart Vader ([Hackaday](https://hackaday.io/project/165634-the-ultimate-vga-to-scart-adapter)) | Uses PIC microcontroller for sync filtering. Has issues with **slow sync recovery**. DIY build available. |
| **VGA to SCART Adapter** | Tim Worthington | Has sync protection that blocks out-of-range signals, **causing TVs to switch inputs**. |
| **The Ultimate VGA to SCART Adapter - Arcade Express Version** | Arcade Express | Known grounding issues; reported **ground loop noise** in picture/audio. |
| **VGA-SCART CONVERTER F-15** | sirMagb ([Hackaday](https://hackaday.io/project/182801-vga-to-scart-box)) | Enhanced take on the Scart Vader design with improved sync handling. **DIY only**. |
| **MonochromeRGB** | Aitor Gómez García ([Hackaday](https://hackaday.io/project/176201-monochromergb)) | VGA to SCART adapter for monochrome displays. **DIY only**. |
| **MonochromeVGA** | Aitor Gómez García ([Hackaday](https://hackaday.io/project/166041-monochromevga)) | VGA to monochrome VGA adapter. **DIY only**. |
| **Low-Quality Prebuilt VGA to SCART Cables** | Various (RetroCables ES, Arcade Express, etc.) | Often include 5V (USB or Molex) for SCART pins 8 and 16, but suffer from **poor shielding**, **weak sync integrity**, and **audio interference**. |

---

## 🔄 Transcoders (RGB → Component, S-Video, Composite)

Transcoders convert **RGB signals (like VGA or SCART)** into **other analog formats**, such as **YPbPr (Component)**, **Composite**, or **S-Video**.  
These are useful when your CRT or capture device only supports one of those inputs.

> **VideoAmp note:** VideoAmp is not a transcoder by itself, but it can be used before a compatible transcoder or encoder. For example, VideoAmp can output SCART RGB, RGBS, or VGA/RGBHV depending on the connector and jumper setup, and that signal can then be fed into a compatible Component, S-Video, or Composite transcoder/encoder. The downstream device performs the actual conversion.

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

When out-of-range sync is detected, the adapter **blocks the signal** entirely. This may cause some TVs to:
- Switch back to a TV channel
- Mute video until sync resumes

> *"The thing about cutting the video signal in the absence of a sync signal is apparently not a universal thing — only 1 of my 5 CRTs does that. This mod is useless it turns out."*

#### 📩 Comment from Tim Worthington (by email):

> *"Hi Rion,  
You want to look at an out-of-sync picture instead? I don't think you'll like that either, but it can be easily accomplished by closing solder jumper JP1 to disable the protection circuit.*  
>
> *What I think you actually want to do is blank the screen when the signal is out of sync. The current hardware cannot do this as the circuits to drive SCART pins 8 and 16 are tied together.  
To blank the screen you must drive pin 16 without driving pin 8. What you can do is open JP2 (this disconnects SCART pin 16) and drive SCART pin 16 with a 12V supply (it's best to put in a 1k resistor in series for safety). This way the TV will remain in AV mode always."*

---

## ⚡ Sync Filtering Problems with Microcontroller-Based Devices

The Scart Vader–style adapters (e.g. from Hackaday or Arcade Express) often use a **PIC16F18313** to:
- Filter sync
- Generate 12V from 9V
- Prevent invalid signals from reaching the display

Unfortunately:
- These filters are **too slow**, cutting sync during game resolution switches
- **No updated firmware** was released to fix these issues
- Arcade Express units had **soldering defects** causing noise due to missing ground wires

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

Most Extron devices output **TTL-level sync (~5V)**, which is **too high for consumer SCART TVs**.  
SCART expects a **composite sync voltage of ~0.3V to 1V**.

✅ **To safely use these devices with SCART:**

- Insert a **470Ω inline resistor** on the sync line (usually **pin 20** on the SCART connector).
- Optionally, use a **voltage divider circuit** or **dedicated sync attenuator**.
- 💡 Many Extron units include **DIP switches** to configure sync output and disable unused channels — refer to your unit's manual.

---

⚠️ **SCART Blanking Voltage Warning**

> Extron interfaces do **not** supply the **+1V to +3V blanking voltage** on **SCART pin 16**, required for enabling RGB mode on consumer TVs.

This means:

- ❌ Most **consumer CRT TVs** will not switch into RGB mode without external voltage on pin 16  
- ✅ RGB may still work if you use an **auto-switching SCART device** like a **gscartsw**, which injects blanking automatically  
- ✅ Not an issue if you're connecting to **professional monitors (PVM/BVM)**, which don’t use SCART blanking logic

---

## 🧠 Recommended: VideoAmp / VideoAMP

For users who want more than a simple VGA-to-SCART cable or basic sync combiner, **VideoAmp** is one of the most complete analog RGB interface solutions available for CRT use.

It is especially useful because it combines several CRT-friendly functions in one board:

- RGB video amplification for arcade monitor input levels
- VGA RGBHV input
- Combined sync output for arcade / SCART use
- Selectable sync polarity
- Horizontal frequency protection filters
- RGB SCART output for consumer CRT TVs and compatible SCART RGB devices
- RGBS output for arcade monitors and compatible RGBS devices
- VGA pass-through / EDID output with RGBHV or RGB + combined sync options
- Optional EDID emulation
- Audio input routed to SCART
- GunCon / GunCon2 sync support
- Optional keyboard emulation
- Optional JammaMia / MegaAdapter extension support

VideoAmp can also be used as a clean RGB/sync stage before compatible external transcoders or encoders, such as SCART RGB to Component, RGBS to Component, or RGB to S-Video/Composite devices.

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

- 🧠 Avoid **sync-blocking designs** unless you fully understand your CRT’s behavior  
- 🛡️ Always choose devices with **proper shielding** and **solid grounding**  
- 🔌 Look for adapters that supply **blanking voltage** on SCART pin 16 when needed  
- ⚠️ Be cautious of cheap cables with poor shielding or noisy sync lines  

---

### 🏆 Recommended SCART Devices (in order of robustness):

1. **VideoAmp / VideoAMP** — Full-featured VGA / analog RGB interface with RGB amplification, sync protection, SCART RGB, RGBS, VGA pass-through, optional EDID, audio routing, and GunCon / GunCon2 sync support. See the [dedicated VideoAmp page](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID).  
2. **sirMagb’s F-15** — Reliable, improved version of the Scart Vader with better sync handling  
3. **UMSA (Ultimate SCART Adapter)** — Classic and trusted
4. **VGA2SCART Sync Converter (Retro Upgrades)** — USB-powered design with good voltage handling  

---

Each of these has been tested by the community and offers a stable signal path for CRT use with minimal fuss.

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

Each of these options has been tested or vetted by retro gaming communities such as **GroovyArcade**, **Batocera**, and **ArcadeControls**, ensuring reliability for CRT setups.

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

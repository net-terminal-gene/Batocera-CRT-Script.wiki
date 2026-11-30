# 📖 Glossary: CRT Signals & Hardware Explained

Understanding analog video signals, port types, and terminology is essential when working with CRTs and the Batocera CRT Script. This section defines commonly misunderstood or ambiguous terms used throughout the guide.

Feel free to return to this page at any time for reference.

---
<details>
<summary>📚 <strong>Table of Contents (click to expand)</strong></summary>

- [🔌 Active Converter](#-active-converter)
- [🔌 Digital-to-Analog Converter (DAC)](#-digital-to-analog-converter-dac)
- [🔀 Sync Combiner](#-sync-combiner)
- [🔊 Analog RGB Interface / Video Amplifier](#-analog-rgb-interface--video-amplifier)
- [📐 Scaler / Scan Converter](#-scaler--scan-converter)
- [🎮 SCART](#-scart)
  - [🌍 European SCART](#-european-scart)
  - [🇯🇵 Japanese SCART (JP-21)](#-japanese-scart-jp-21)
- [📺 BNC Cables](#-bnc-cables)
- [🎨 Component Video (YPbPr)](#-component-video-ypbpr)
- [🟢 YPbPr](#-ypbpr)
- [🎞️ S-Video](#-s-video)
- [📼 Composite Video](#-composite-video)
- [🎛️ Luma Trap and Dot Crawl](#-luma-trap-and-dot-crawl)
- [📡 RF Modulator](#-rf-modulator)
- [🧃 DisplayPort](#-displayport)
- [🧯 Passive Adapters](#-passive-adapters)
- [🧰 Transcoder](#-transcoder)
- [🎛️ Analog Video Encoder](#-analog-video-encoder)
- [🔠 DVI-I Port](#-dvi-i-port)
  - [✅ DVI-I (Analog + Digital)](#-dvi-i-analog--digital)
  - [❌ DVI-D (Digital Only)](#-dvi-d-digital-only)
- [🔵 VGA Port / DSUB-15 / HD-15](#-vga-port--dsub-15--hd-15)
  - [VGA Pin 9 and Power Delivery](#vga-pin-9-and-power-delivery)
- [🧩 VGA Signal](#-vga-signal)
- [🔺 RGB Video Signal](#-rgb-video-signal)
  - [RGBHV, RGBS and RGsB](#rgbhv-rgbs-and-rgsb)
- [🕳️ Horizontal Scan Rate](#-horizontal-scan-rate)
- [🔄 Vertical Refresh Rate](#-vertical-refresh-rate)
- [⏱️ Pixel Clock (Dot Clock)](#-pixel-clock-dot-clock)
- [🧠 EDID (Extended Display Identification Data)](#-edid-extended-display-identification-data)
  - [EDID Passthrough and Emulation](#edid-passthrough-and-emulation)
- [🔇 Ground Loop Noise Isolator](#-ground-loop-noise-isolator)
- [🧲 Ferrite Cores (Ferrite Beads)](#-ferrite-cores-ferrite-beads)
  - [Choosing and fitting clip-on ferrite cores](#choosing-and-fitting-clip-on-ferrite-cores)
- [Ferrite cores vs ground loop isolators](#ferrite-cores-vs-ground-loop-isolators)
- [✅ Related Wiki Pages](#-related-wiki-pages)

</details>

---

### 🔌 **Active Converter**
An active converter uses powered electronics to change a signal from one form to another. **Active does not automatically mean digital scaling, frame buffering or input lag.** A DisplayPort-to-VGA DAC, an analog sync combiner and an analog transcoder all use active circuitry, but serve different purposes.

🧠 **Conversion vs Scaling:**
- ✅ A compatible **DisplayPort-to-VGA DAC** converts digital video into analog RGB while retaining the source's CRT-compatible scan timings.
- ✅ A **sync combiner**, **analog RGB interface**, **transcoder** or **video encoder** changes or conditions the appropriate analog signals without requiring frame-based scaling.
- ❌ Generic video scalers and converters with fixed output resolutions or unsupported timings should be avoided for native Batocera CRT output. They may introduce buffering, scaling artifacts or loss of resolution control.

| Device | Function | Example |
| --- | --- | --- |
| Digital-to-analog converter | Digital DisplayPort to analog RGBHV | [njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29) |
| Sync combiner | Separate H/V sync to composite sync | VGA2SCART |
| Analog RGB interface | RGB amplification, sync handling and frequency protection | [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) |
| Analog transcoder | Analog RGB to YPbPr | GreenAntz |
| Analog video encoder | Analog RGB to S-Video / Composite | [njz3 AD723 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) |
| RF modulator / transmitter | Composite video to analog RF | TV100 / TV-TX200 |
| Scaler / scan converter | Changes resolution or scan timing | Not the native CRT output path |

⚠️ Use the compatible hardware listed in the Wiki. None of the recommended DACs or analog encoders automatically makes an unsupported CRT timing safe.

- ➡️ [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

### 🔌 **Digital-to-Analog Converter (DAC)**

A DAC converts a digital video signal into analog video. In Batocera CRT setups, this means a compatible DisplayPort-to-VGA DAC providing analog RGBHV from supported AMD GPUs and APUs without native analog output.

The preferred recommendation is the **[njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29) (Realtek RTD2166-CG)**. Known compatible CableDeconn, Cable Matters and biaze models remain supported alternatives.

The DP2VGA supports downstream EDID passthrough, low pixel clocks, progressive and interlaced video, separate USB-C power and 5 V on VGA pin 9 in its normal USB-powered configuration. The USB-C connector on the DAC itself is for power, not video input.

A DAC does not generate safe CRT scan timings, combine sync for every destination, or convert RGB to Component, S-Video or Composite. Additional compatible analog hardware may be required. VGA video does not carry audio from the PC; connect audio separately.

- ➡️ [Digital to Analog (DAC)](Digital-to-Analog-(DAC))

---

### 🔀 **Sync Combiner**

Combines separate horizontal and vertical sync (RGBHV) into composite sync (RGBS), while retaining the separate analog red, green and blue channels.

A compatible VGA-to-SCART sync solution must also provide suitable sync levels and, where required, SCART switching and RGB blanking. A passive cable alone does not combine H and V sync. Do not assume that an EDID advertising composite sync makes the GPU output RGBS.

- ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- ➡️ [RGB SCART vs RGB-Modded CRTs](RGB-SCART-vs-RGB%E2%80%90Modded-CRTs-%E2%80%94-How-Blanking-&-Sync-Work)

---

### 🔊 **Analog RGB Interface / Video Amplifier**

An analog RGB interface conditions analog RGB video and sync. Depending on the design, it may offer amplification, sync combining, selectable sync polarity, output level adjustment or frequency protection.

**[VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)** also offers optional EDID emulation and selectable horizontal frequency protection. It is not a DAC, scaler or RGB-to-Component/S-Video/Composite converter. The PC must still generate the correct CRT timings.

---

### 📐 **Scaler / Scan Converter**

A scaler changes the spatial resolution of a video signal. A scan converter changes its scan timing or scanning format. Some devices combine both functions, and may buffer video or introduce latency.

The Batocera CRT Script uses the GPU and Switchres to generate native CRT-compatible modelines. A DAC, sync combiner, VideoAmp, analog transcoder or AD723 encoder is not a substitute for that timing configuration.

- ➡️ [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

### 🎮 **SCART**
A 21-pin analog connector widely used in **Europe** and **Japan**, but with key differences.

Supports:
- ✅ **RGBS** (RGB + Sync)
- ✅ **Composite video (CVBS) and separate analog audio**
- ⚠️ **S-Video** on compatible SCART inputs
- ⚠️ **Component (YPbPr)** on some non-standard implementations only

Not every SCART input supports RGB or S-Video. Check the television documentation and input selection.

👉 Commonly used for connecting retro consoles and computers to consumer CRT TVs using **RGB video**.
👉 Ideal for RGB setups on consumer CRTs.

---

#### 🌍 **European SCART**
- Pinout is standardized for **RGBS**
- RGB sync is carried on the composite video input pin (composite video or appropriately conditioned composite sync)
- Requires suitable sync levels and RGB blanking where applicable; a passive cable only works when the source already provides the required signals
- Often labeled **"AV"** or **"EXT"** on TVs

#### 🇯🇵 **Japanese SCART (JP-21)**
- Physically identical connector, **different pinout**
- Incompatible with Euro SCART wiring — **never use directly**
- Requires proper adapter to avoid damage or no signal
- Commonly found on Japanese TVs and Framemeister

---

⚠️ **Warning:** Mixing Euro SCART and JP-21 cables or devices without proper adapters can cause signal issues or even damage ports.

🔗 Related:
- ➡️ [SCART on Wikipedia](https://en.wikipedia.org/wiki/SCART)
- ➡️ [Recommended SCART Adapters](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-types-of-vga-to-scart-solutions)

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/SCART_transparent.png" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/SCART_Connector_Pinout_Color.png" width="200"/>

---

### 📺 **BNC Cables**

Professional-grade coaxial cables used with broadcast monitors such as **Sony PVM/BVM** units.  
Typically used to carry **RGB** (Red, Green, Blue) signals — often in **3–5 cable sets** depending on sync requirements.

👉 A **passive VGA-to-BNC cable** can route compatible analog RGB and sync from VGA to a BNC-equipped monitor. It does not change sync format or signal levels.

🧠 **Note:** Some monitors **do not support separate Horizontal and Vertical sync (RGBHV)** and instead require **composite sync (RGBS)** on the sync input.  
In these cases, a **sync combiner** may be needed to merge H+V sync into a single C-Sync line.

For details on sync methods and adapters, see:  
- ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- ➡️ [BNC connector Wikipedia](https://en.wikipedia.org/wiki/BNC_connector)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/VGA-5BNC.png" width="200"/>

---

### 🎨 **Component Video (YPbPr)**
Three-cable analog video format often color-coded red, green, and blue. Not to be confused with RGB. Used in consoles like the PS2 and DVD players.
- ➡️ [Component video Wikipedia](https://en.wikipedia.org/wiki/Component_video)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Component-cables.png" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Component-pinnout.png" width="200"/>

---

### 🟢 **YPbPr**
Analog component format where Y = luma, Pb = blue minus luma, and Pr = red minus luma. Common in TVs but not directly compatible with RGB equipment.
- ➡️ [YPbPr Wikipedia](https://en.wikipedia.org/wiki/YPbPr)

---

### 🎞️ **S-Video**
Analog format that separates luma (brightness, including sync) and chroma (color) into two signals (Y/C), reducing the interference associated with combining them in Composite video.  
👉 A useful option when RGB is not available. The preferred RGB-to-S-Video encoder is the [njz3 AD723 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29).
- ➡️ [S-Video Wikipedia](https://en.wikipedia.org/wiki/S-Video)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/S-Video_Cable.png" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/S-Video_pinnout.png" width="200"/>

---

### 📼 **Composite Video**
Composite video (CVBS) combines luma, chroma, blanking and sync into a single analog video signal, commonly carried by a yellow RCA connector. Audio is separate.  
👉 Widely used in retro hardware. Luma/chroma interference can produce cross-color and dot crawl; the characteristic blending can also be desirable for some retro graphics. See the [njz3 AD723 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) for native 15 kHz RGB-to-Composite output.
- ➡️ [Composite video Wikipedia](https://en.wikipedia.org/wiki/Composite_video)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Composite_Connection.png" width="200"/>


---

### 🎛️ **Luma Trap and Dot Crawl**

A **Luma Trap (Y-Trap)** attenuates luminance detail near the color subcarrier before Composite encoding, reducing false color caused by luma being interpreted as chroma. A trade-off is reduced luminance detail in that frequency range.

**Dot crawl** is a visible moving or checkerboard-like pattern, often near strong color transitions, caused by imperfect separation of luminance and chrominance in Composite video. Its appearance depends on the encoder, source timing and the CRT's decoder.

The njz3 AD723 encoder includes a dedicated Composite Luma Trap and separate PAL and NTSC trimmer capacitors for fine adjustment of the color subcarrier. These are distinct functions; neither guarantees complete removal of all Composite artifacts. S-Video carries Y and C separately and avoids much of this interference.

Shader-based pseudo-transparency / blending approximations on RGB and Component displays are not the same as actual Composite encoding or an analog Luma Trap.

- ➡️ [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- ➡️ [Pseudo-Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader)
- ➡️ [AD723 product information (Analog Devices)](https://www.analog.com/en/products/ad723.html)

---

### 📡 **RF Modulator**
Modulates analog video (typically Composite, with separate audio where supported) onto an RF television channel for reception by a compatible analog TV tuner.  
👉 Found in old VCRs, early gaming consoles and standalone RF modulators. Wireless RF transmitters broadcast the modulated signal rather than requiring a direct RF cable.
- ➡️ [Wireless RF Broadcasting](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF) (TV100 and TV-TX200)
- ➡️ [RF modulator Wikipedia](https://en.wikipedia.org/wiki/RF_modulator)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RF_Plug.png" width="200"/>

---

### 🧃 **DisplayPort**

Modern digital output found on most current GPUs.  
**Cannot output analog natively**, but can be used with a DAC (DisplayPort to VGA adapter) for CRT use on **supported AMD GPUs and APUs**.

🔌 The **preferred DAC** is the [njz3 DP2VGA (Realtek RTD2166-CG)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29). The documented CableDeconn, Cable Matters and biaze models remain supported alternatives; see [Digital to Analog (DAC)](Digital-to-Analog-(DAC)).

⚠️ **Note:** For the Batocera CRT Script, the supported DisplayPort-to-VGA path requires compatible AMD hardware. NVIDIA DisplayPort DAC output and HDMI-only systems are not supported by this CRT setup.

- ➡️ [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs)
- ➡️ [DisplayPort Wikipedia](https://en.wikipedia.org/wiki/DisplayPort)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DisplayPort_Cable.png" width="200"/>

---

### 🧯 **Passive Adapters**
Simple cable or plug adapters that route an already compatible signal without powered conversion circuitry.  
👉 They cannot convert digital DisplayPort into analog VGA, generate missing sync, or change the scan rate.

---

### 🧰 **Transcoder**
Converts one analog video format into another, for example RGB to Component (YPbPr). A suitable analog transcoder uses active circuitry but does not require digital scaling or frame buffering. It retains the source scan timing.  
👉 RGB-to-S-Video/Composite devices are more specifically described as analog video encoders; they are often grouped with transcoders in hardware recommendation lists.

For details on Recommended Transcoders, see:  
- ➡️ [Recommended Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-transcoders-rgb--component-s-video-composite)
---

### 🎛️ **Analog Video Encoder**

An analog video encoder converts RGB into television video formats such as S-Video (Y/C) and Composite (CVBS), encoding color according to the selected television standard.

The **[njz3 AD723 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)** is the preferred recommendation for Batocera CRT setups requiring S-Video or Composite. It accepts compatible native 15 kHz RGBHV or RGBS, with appropriate sync, termination and PAL/NTSC configuration. It does not downscale 31 kHz video to 15 kHz.

It may receive 5 V from USB-C or from a suitable VGA pin 9 supply, such as the njz3 DP2VGA in its normal USB-powered configuration. Follow the power jumper instructions on the dedicated pages.

- ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

### 🔠 **DVI-I Port**
DVI-I supports both digital and analog signals. Look for the four extra analog pins around the flat blade.  
👉 Ideal for **passive VGA adapters** and CRT output on supported hardware with a functioning analog output.

This port can be used with **VGA-to-SCART cables and sync combiners**, just like a VGA port.  
- ➡️ [Recommended VGA to SCART Adapters](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-types-of-vga-to-scart-solutions)
- ➡️ [Digital Visual Interface Wikipedia](https://en.wikipedia.org/wiki/Digital_Visual_Interface)

#### ✅ DVI-I (Analog + Digital)
<sub>Compatible with CRT output via passive VGA adapters</sub>  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DVI_ANALOG.png" width="200"/>

---

#### ❌ DVI-D (Digital Only)
<sub>❗ **Not compatible with CRT output** — no analog signal present</sub>  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DVI_DIGITAL.png" width="200"/>

---

### 🔵 **VGA Port / DSUB-15 / HD-15**

The **VGA port** (also known as **DSUB-15** or **DE-15**) is a 15-pin analog connector commonly found on older PCs, CRT monitors, and projectors.

👉 **Do not confuse the VGA port (physical connector)** with the **VGA signal (format)**.

- In this Wiki, **VGA signal** refers to analog RGBHV (separate Red, Green, Blue, Horizontal Sync, and Vertical Sync), not a fixed 640×480 resolution or scan rate.
- The **DSUB-15 connector**, however, is just a port — it can be wired to carry other analog signals such as:
  - **RGBS** (used in arcade and SCART devices)
  - **RGsB** (sync-on-green)
  - **YPbPr** (component video on some devices)
- This means not all devices with a VGA/DSUB-15 port output a true VGA signal.

🧠 **Example:** Some consoles or scalers use a DSUB-15 output, but internally they output **RGBS**, not VGA — which requires a compatible connection and, where needed, appropriate sync or level conditioning.

✅ **In Batocera CRT setups**, we typically use the VGA port to output:
- **RGBHV (VGA signal)** directly to PC CRT monitors
- Or via **compatible VGA-to-SCART interfaces** to supply RGBS, suitable sync levels and RGB blanking where required
- Or via **VGA-to-BNC adapters** for use with PVM/BVM monitors (add a **sync combiner** if your monitor doesn't accept separate sync)
- Or into **transcoders / analog video encoders** to convert VGA into:
  - **Component (YPbPr)**
  - **S-Video**
  - **Composite**, which can then be fed into an **RF modulator** (e.g. VCR or standalone unit) for use with RF-only TVs

For more info, see:  
- ➡️ [Types of VGA to SCART Solutions](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-types-of-vga-to-scart-solutions)
- ➡️ [VGA connector Wikipedia](https://en.wikipedia.org/wiki/VGA_connector)
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/VGA_Cable.png" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/VGA_pinout.png" width="200"/>

#### VGA Pin 9 and Power Delivery

VGA pin 9 may provide a voltage for DDC/EDID or for compatible downstream hardware, depending on the device. Do not assume that every VGA output supplies 5 V or enough current to power an encoder.

The njz3 DP2VGA provides 5 V on VGA pin 9 in its normal USB-powered configuration. It can power the njz3 AD723 encoder when the encoder's `JVGA_VCC` jumper is closed and the VGA connection carries pin 9. Cable Matters 102026 and biaze ZH277 have documented pin 9 voltages of approximately 3.2 V, so use the encoder's independent USB-C power input with `JVGA_VCC` open instead.

⚠️ Disconnect power before changing jumpers. Do not connect a separate USB supply to the encoder while its VGA power jumper is closed. Avoid feeding external voltage back into a DAC. VGA pin 9 power is not the same as the SCART RGB blanking signal and must not be wired directly to that input without appropriate conditioning.

- ➡️ [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) (power compatibility and legacy workarounds)
- ➡️ [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)

---

### 🧩 **VGA Signal**
Analog RGBHV video is commonly carried through the VGA connector. DDC/EDID may be available on separate pins but is not part of the RGBHV video signal itself. RGBHV can carry many resolutions and scan rates.  
👉 SCART RGB generally requires appropriate combined sync, signal levels and blanking. Component (YPbPr) requires color format conversion, not merely sync combining.

🔗 For SCART setups, VGA is typically converted to **RGBS** using a **sync combiner** circuit. See:
- ➡️ [Types of VGA to SCART Solutions](Recommended-Adapters,-Sync-Solutions-&-Transcoders#-types-of-vga-to-scart-solutions)

---

### 🔺 **RGB Video Signal**
Analog video with independent Red, Green and Blue channels. VGA RGBHV is one form of RGB; YPbPr is a different color representation.

#### RGBHV, RGBS and RGsB

| Format | Sync arrangement |
| --- | --- |
| **RGBHV** | Separate horizontal and vertical sync |
| **RGBS** | Combined horizontal and vertical sync on one separate line (composite sync) |
| **RGsB** | Sync embedded in the green channel (sync-on-green) |

The display must accept the actual sync format, signal levels and scan timings. Composite sync (CSYNC) is not the same as Composite video (CVBS), which also carries picture information. See [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders).

---

### 🕳️ **Horizontal Scan Rate**
Measured in kHz, the number of horizontal scan lines per second (including blanking lines). Typical standard-definition television timings are approximately 15.625 kHz (PAL 625-line) and 15.734 kHz (NTSC 525-line). Other CRTs may support different or multiple scan-rate ranges.

⚠️ Always match the connected CRT and its monitor profile. See [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).

---

### 🔄 **Vertical Refresh Rate**
Measured in Hz. For progressive modes this is the frame refresh rate; for interlaced modes the vertical rate counts fields, with two fields forming a complete frame. For example, standard 480i at approximately 59.94 fields per second has approximately 29.97 complete frames per second. Standard 576i at 50 fields per second has 25 complete frames per second.

---

### ⏱️ **Pixel Clock (Dot Clock)**

The pixel clock is the rate at which pixel periods are transmitted, including horizontal blanking. It is usually expressed in MHz. For a given horizontal scan rate, a lower total horizontal pixel count requires a lower pixel clock.

Low pixel clock support matters for native low-resolution CRT modes. The njz3 DP2VGA has demonstrated operation down to 4 MHz at 15 kHz, but this is not a guaranteed minimum for every mode or GPU. Switchres can use `dotclock_min` and, where appropriate, wider horizontal resolutions to accommodate minimum pixel clock restrictions. See [DP2VGA - Low Pixel Clocks and CRT Timings](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29).

---

### 🧠 **EDID (Extended Display Identification Data)**
Display identification data describing capabilities such as supported timings and preferred display mode. Older analog CRT monitors may lack DDC/EDID, and consumer CRT televisions connected via analog video typically do not provide it.

#### EDID Passthrough and Emulation

- **EDID passthrough:** A compatible DAC such as njz3 DP2VGA allows the GPU to read EDID from compatible downstream VGA equipment.
- **EDID emulation:** An interface such as VideoAmp can optionally provide its own EDID, including a safe boot mode when configured for the intended CRT.
- **Software-supplied EDID:** Batocera CRT Script can generate and apply an EDID to the selected output connector. This remains relevant even with downstream EDID passthrough or emulation.

EDID describes capabilities; it does not itself enforce safe scan rates or convert incompatible video modes. The correct monitor profile and GPU/driver support remain essential.

- ➡️ [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)
- ➡️ [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- ➡️ [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

---

### 🔇 **Ground Loop Noise Isolator**

A **ground loop noise isolator** can reduce hum or buzz caused by electrical ground loops when connecting your PC’s audio output to other analog devices — common in CRT setups.

An electrical ground loop occurs when connected equipment has more than one conductive ground path. For example, a PC and CRT television may be linked through both their analog video and audio connections. Current flowing through shared ground paths can introduce audible noise. Mains-related hum is often around 50 Hz or 60 Hz, sometimes with harmonics. Not every audible buzz is caused by a ground loop.

These analog audio devices typically contain isolation transformers that interrupt a direct ground connection while passing the audio signal. They do not process video.

⚠️ **Audio quality considerations:** Inexpensive inline 3.5 mm or RCA transformer isolators can introduce audible changes to the original sound, including:

- Lower audio output level (insertion loss).
- Reduced bass or treble response.
- Phase shifts and harmonic distortion, especially at low frequencies or excessive signal levels.
- Reduced clarity or detail.

The extent of these effects depends on the transformer, source and load impedances, and signal level. Turning up the volume can compensate for level loss if sufficient headroom is available, but cannot restore altered frequency response or remove distortion. Well-designed line-level isolation transformers can provide very good audio fidelity; inexpensive units should not be assumed transparent.

Do not confuse an analog 3.5 mm/RCA audio isolator with a true digital USB isolator. A compatible USB isolator separates USB ground/data domains and may help with USB-related ground loops; it does not inherently attenuate digital bass or treble. USB speed, audio device support, isolated power and other ground paths must still be considered.

✅ **Typical use cases:**
- Connecting a PC’s **3.5mm headphone/line-out jack** → **VGA to SCART cable** audio input
- Connecting a PC’s **3.5mm headphone/line-out jack** → **VideoAMP** audio input
- Connecting a PC’s **3.5mm headphone/line-out jack** → **UMSA (Ultimate SCART Adapter)** 2x RCA input
- Connecting a PC’s **3.5mm headphone/line-out jack** → **arcade cabinet amplifier**
- Connecting a PC’s **3.5mm headphone/line-out jack** → **external shielded speakers**
- Or any other adapter, sync solution, or transcoder listed here:  
  ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)

---

🛠️ **Example Types:**

**🔌 3.5mm AUX In-Line Isolator**  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Ground Loop Noice Isolator 3.5mm AUX.png" width="200"/> 
Used when you run **3.5mm male-to-male** cables between devices.

**🔌 RCA In-Line Isolator**  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Ground Loop Noice Isolator RCA.png" width="200"/>
Used when your cable terminates in **2x RCA**.

---

💡 **Tip:** Do not install an analog ground-loop isolator by default. First identify the noise source, check the cabling and try clip-on ferrite cores if high-frequency interference is suspected. If a genuine ground loop persists, use a suitable, well-specified line-level isolator and compare audio quality before and after installation. Never disconnect protective earth or modify mains wiring to remove noise.

---

### 🧲 **Ferrite Cores (Ferrite Beads)**

A **ferrite core**, often seen as a clip-on cylinder on power or signal cables, is a passive electronic component used to **suppress high-frequency electromagnetic interference (EMI)** and radio frequency interference (RFI).

**How it works:**  
- A clip-on ferrite around a complete cable adds frequency-dependent impedance to common-mode currents, helping attenuate unwanted high-frequency interference. Its effectiveness depends on the material, frequency and installation; it is not a filter that simply removes all high-frequency content from an analog video signal.  
- They help reduce interference **both emitted by the cable** (which might radiate noise into nearby devices) and **picked up by the cable** (which might inject noise into your equipment).

**Where you’ll find them:**  
- Commonly clipped onto **power cables**, **USB cables**, **video cables** (like VGA or DVI-I), and **audio cables**.  
- Especially important in setups with sensitive analog signals — like CRT displays — where EMI can cause visible screen artifacts, high-frequency audio noise or signal dropouts.

---

💡 **Tip:** 
If you’re experiencing strange video noise, high-pitched whine or buzzing audio that changes with GPU load, USB activity or switching power supplies, clip-on ferrite cores are a useful non-invasive troubleshooting option. They are fitted around the complete cable, not inserted in series with the audio or video conductors. This normally preserves the intended audio signal level and frequency response.

Ferrite cores do not electrically isolate equipment or break a ground loop. They are generally ineffective against fundamental 50/60 Hz ground-loop hum, though they may reduce higher-frequency interference carried by the same cable.

---

🛠️ **Example Type:**

**🔌 Clip-On Ferrite Core**  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Ferrite Core.png" width="200"/> 

---

### Choosing and fitting clip-on ferrite cores

- Choose a split core with an internal diameter suitable for the outside diameter of the complete cable. Typical sizes include 3.5, 5, 7, 9, 11, 13 and 15 mm. The diameter alone does not determine filtering performance; ferrite material and impedance versus frequency also matter.
- Start with the ferrite close to the suspected interference source or the affected equipment's cable entry. Try different positions and compare the result.
- Fit the core around the complete insulated cable, including the signal and return paths. Do not clamp individual wires inside a cable or modify its shielding.
- Where the core and cable permit it, additional turns through the core may improve suppression at some frequencies. Respect the cable's bend radius and avoid strain on connectors.
- Test one change at a time on VGA, USB power, audio or other relevant cables. Keep analog cables away from noisy power supplies where practical.

No specific ferrite material or inexpensive generic product is guaranteed to solve every noise problem.

---

### Ferrite cores vs ground loop isolators

| Feature | Clip-on ferrite core | Analog audio ground-loop isolator |
|---|---|---|
| Main purpose | Suppress high-frequency common-mode EMI/RFI | Interrupt a conductive audio ground path |
| 50/60 Hz ground-loop hum | Generally ineffective | Can help if the isolated connection causes the loop |
| Audio signal path | No inline audio components | Audio passes through transformers |
| Audio level and frequency response | Normally preserved when fitted around the complete cable | May change, depending on design and loading |
| Typical applications | Audio, VGA, USB and insulated power cables | Compatible analog line-level audio connections |

**Recommended troubleshooting order:**

1. Check cable seating, shielding and routing. Use short, appropriate cables, and a properly grounded, correctly rated common power strip where appropriate. This can reduce some ground-potential differences but does not guarantee elimination of a ground loop.
2. If noise varies with GPU load or other digital activity, investigate EMI and try suitable clip-on ferrite cores first. High-frequency noise can also travel through shared ground paths, so this observation alone does not establish the cause.
3. If mains-frequency hum persists, identify the conductive paths between devices. Test by disconnecting one external signal connection at a time with equipment switched off before changing connections; never remove a protective-earth connection.
4. If the audio connection is the source of a confirmed ground loop, consider a properly specified stereo line-level isolation transformer or another compatible galvanically isolated audio path.
5. Compare audio at matched listening levels, using the same source and input. If possible, check frequency response and distortion as well as noise reduction. Lower output level alone is not proof that the audio frequency response has changed.

**Recommendation:** For suspected EMI/RFI, prefer clip-on ferrite cores as a low-cost, non-invasive first step that normally preserves audio fidelity. Use analog ground-loop isolation when the problem actually requires it, rather than as a universal noise filter.

**Technical references:**

- [Fair-Rite - EMI suppression technical papers](https://fair-rite.com/technical-papers-and-presentations/?tp_topic=emi-suppression)
- [Rane - Sound System Interconnection (ground loops and safety grounding)](https://www.ranecommercial.com/legacy/note110.html)
- [Jensen Transformers - Insertion loss and loading](https://www.jensen-transformers.com/faqs/is-insertion-loss-or-loading-a-problem-when-driving-the-input-with-an-active-source/)
- [Jensen Transformers - Example of specified stereo line-level isolation transformer performance](https://www.jensen-transformers.com/product/ci-2rr/)

---

### ✅ Related Wiki Pages
- ➡️ [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- ➡️ [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)
- ➡️ [VideoAmp - VGA / Analog RGB CRT Interface](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- ➡️ [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- ➡️ [Wireless RF Broadcasting](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF)
- ➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- ➡️ [RGB SCART vs RGB-Modded CRTs](RGB-SCART-vs-RGB%E2%80%90Modded-CRTs-%E2%80%94-How-Blanking-&-Sync-Work)
- ➡️ [Pseudo-Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader)
- ➡️ [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

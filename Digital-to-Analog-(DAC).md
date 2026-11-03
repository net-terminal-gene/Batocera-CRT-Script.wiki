## 🔌 What is a DAC?

A **DAC** (Digital-to-Analog Converter) is a device that converts **digital video signals** (such as those from DisplayPort) into **analog signals** suitable for CRT displays. These are often used to connect modern GPUs that no longer feature native analog outputs to CRTs via **VGA**, **SCART**, **component**, **RGBS** [et cetera](https://dictionary.cambridge.org/dictionary/english/et-cetera).

One commonly recommended DAC is the **CableDeconn DP to VGA adapter**, known to work reliably with AMD GPUs and APUs.

⚠️ **Note:** Resolution switching is slightly slower than native VGA or DVI-I analog output.

---

# 🧠 Recommended DACs for CRT Output

This page documents known good-quality **DisplayPort to VGA DACs** suitable for CRT usage with Batocera.

---

## 🟢 DisplayPort to VGA DAC – CableDeconn (RTD2168/2166)

One of the most reliable DACs for CRT use is the **CableDeconn DisplayPort to VGA adapter**, which uses the **Realtek RTD2168/2166** chip — originally an audio DAC repurposed for video.

### ✅ Key Features

- **Realtek RTD2168/2166-based**: Provides clean, lag-free VGA output
- **Bit-perfect output**: The video signal is passed through without processing
- **Zero input lag**: No frame buffering or upscaling
- **Dot clock unlocked**: Works with low resolutions (e.g., 240p)
- **DisplayPort only**: Must be connected to a DisplayPort output — not HDMI
- **Compatible with AMD APUs/dGPUs**: Works with supported modern AMD devices
- **Triple 8-bit DAC (24-bit color)**: Supports pixel clocks from as low as ~8 MHz up to 210 MHz
- **Fully supports 15 kHz CRT timings**: Accurate sync, correct IRE levels, and analog fidelity confirmed by datasheet  
  > 📄 *[RTD2166 datasheet](https://www.scribd.com/document/781491176/Realtek-Semicon-RTD2166-CG-C2891522)* confirms proper analog behavior and low-frequency timing support

⚠️ **Note:** Resolution switching is slightly slower than native VGA or DVI-I analog output.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga_closeup.jpg" width="400"/>

---

## 🟢 DisplayPort to VGA DAC – Cable Matters (RTD2168/2166) **Model: 102026**

Another supported DAC for CRT use is the **Cable Matters DisplayPort to VGA adapter**, which also uses the same **Realtek RTD2168/2166**.

### ✅ Key Features
- **Realtek RTD2168/2166**
- **Smaller footprint then the CableDeconn listed above**
- **Exactly the same features as listed above**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_DAC.jpg" width="200" alt="Cable Matters DAC"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga.jpg" width="200" alt="Cable Matters DP to VGA"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga_closeup.jpg" width="400" alt="Cable Matters DP to VGA closeup"/>

## 🟢 DisplayPort to VGA DAC – biaze (RTD2166) **Model: ZH277**

Another supported DAC for CRT use is the **biaze DisplayPort to VGA adapter**, which also uses the same **Realtek RTD2166**.

### ✅ Key Features
- **Realtek RTD2166**
- **Smaller footprint then the CableDeconn**
- **Exactly the same features as the Cable Matters listed above**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_1.jpg" width="200" alt="Cable Matters DAC"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_2.jpg" width="200" alt="Cable Matters DP to VGA"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_3.jpg" width="400" alt="Cable Matters DP to VGA closeup"/>


---


⚠️ **Important – DP to VGA DAC Compatibility Warning**

The **Cable Matters DisplayPort to VGA adapter (model 102026)** & **DisplayPort to VGA DAC – biaze (RTD2166) Model: ZH277** are **not compatible out of the box**
with VGA devices that rely on **VGA Pin 9 for power**.

Measured output on VGA Pin 9:

- Cable Matters DP→VGA: ~3.2 V
- biaze DP→VGA: ~3.19 V
- CableDeConn DP→VGA: ~5.0 V

The **Antonio Villena VGA → Composite / S-Video transcoder**
has **no external power input** and relies entirely on VGA Pin 9
to power its AD723 encoder with 5 V.

As a result:

- CableDeConn works correctly
- Cable Matters/biaze causes unstable video, incorrect colors, or no composite/S-Video output

#### Workaround: inject 5 V on Pin 9

If you want to keep using the Cable Matters DP→VGA adapter with a Pin-9-powered transcoder, you can **work around** the low Pin 9 voltage by **feeding 5 V to Pin 9 through a VGA breakout board** (or similar passthrough/breakout that lets you wire Pin 9 separately from the rest of the VGA path). We will provide 2 ways to easily go about this.

### #1 VGA HDB15 Male to Female Breakout Board w/ USB-C wiring

Requires a pin to be removed directly on the breakout board.

- [VGA HDB15 3 Row Male to Female Breakout Board](https://www.amazon.com/dp/B0DPF3ZQNY)
- [USB C to 2 Pin Bare Wire](https://www.amazon.com/dp/B0DLKR2KHQ)(9 Red, 10 Black)

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-cable-matters-antonio.jpg" width="600" alt="Cable Matters and Antonio setup with Pin 9 workaround"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-breakout-board.jpg" width="600" alt="VGA breakout board for 5 V on Pin 9"/>

⚠️ **WARNING:** 5 volts will pass on both ends of the breakout board. **DO NOT SEND 5 V BACK TO YOUR DEVICE!!!** Breakout board Pin 9 must be removed on the side that's connected to the Cable Matters DP→VGA adapter. 5 V should only be passing to your transcoder.

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-removed.jpg" width="400" alt="Pin 9 wiring detail"/>

### #2 VGA HDB15 to Bare Wire End w/ DB15 Female Jack Port to Terminal Breakout Board

Requires you to wire each VGA wire into the breakout board. Does not need a pin removed.

- [VGA HDB15 to Bare Wire End w/ DB15 Female Jack Port](https://www.amazon.com/Willwewon-Female-Serial-Extension-Connector/dp/B0DBXXV2BR)
- [TwinkleBay D-SUB DB15 Female 15Pin Jack Port to Terminal Breakout Board Connector](https://www.amazon.com/dp/B07F9QFMKN?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [USB C to 2 Pin Bare Wire](https://www.amazon.com/dp/B0DLKR2KHQ)

**You will not connect 9 Green & 10 blue from the VGA cable to the breakout board. Instead connect USB C to 2 Pin Bare Wire 9(hot/red), 10(ground/black)**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-bare-wire.jpg" width="600" alt="Pin 9 bare wire detail"/>

---

## ❓ When to Use (or NOT Use) These DACs

This DACs is **only intended for use with supported AMD systems that lack native analog outputs.**

### ✅ Use These DACs if:
- You are using a **supported AMD APU or dGPU** with **DisplayPort output**
- Your hardware is listed here:  
  ➡️ [Supported dGPUs & APUs](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Supported-dGPUs-&-APUs)

### ❌ Do NOT use These DACs if:
- ❌ You are using **NVIDIA GPUs** (Maxwell 1.0/2.0) — analog output via DisplayPort is **not supported** in Linux
  ➡️ [Supported NVIDIA Maxwell Cards (Proprietary Driver)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver))
- ❌ You are using an **unsupported AMD GPU** or **only have HDMI outputs**
- ❌ You assume passive DisplayPort-to-VGA adapters will work with Nvidia — they won't!

For more background, see:  
➡️ [Digital to Analog (DAC)](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Digital-to-Analog-(DAC))

---

## ❌ Unsupported CableDeconn Models

Not all CableDeconn DACs are compatible with CRT output. The following models **should be avoided**:

### ❌ CableDeconn DP to VGA with 3.5mm Audio Out  
This version adds an audio DAC internally, which interferes with proper analog video output.  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_audio_out.png" width="200"/>

---

### ❌ CableDeconn 4K DP to VGA  
This model uses a different chipset optimized for high-resolution displays. It **does not support low dot clocks** (e.g., 240p) required for CRT output.  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_4K.png" width="200"/>

---

📌 If in doubt, only buy the **known good RTD2166/2168 versions** — ideally the **non-4K, audio-less** model shown earlier in this guide.

---

## 🛠️ Fixing the Flimsy VGA Connection on the CableDeconn (RTD2168/2166)

Some CableDeconn DACs have a loose VGA port. To secure the connection, you'll need:

- **VGA Gender Changer (Male to Female)**  
  ![DB9/DB15 MINI Gender](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DB9_DB15_MINI_Gender.png)

- **4-40 Hex Screws (10mm or 12mm)**  
  ![4-40 Hex Screw](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/4-40_Hex_Screw.png)

> 🔧 **Recommendation**: Use 10mm screws to avoid bottoming out the threads.  
> 12mm is the absolute maximum.

![DP2VGA with DB9/DB15 MINI Gender Changer](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DP2VGA_DB9_DB15_MINI.png)

---

📌 For more CRT hardware recommendations, visit the full wiki index:  
➡️ [Batocera-CRT-Script Wiki](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki)

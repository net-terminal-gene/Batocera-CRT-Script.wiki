## 🔌 What is a DAC?

A **DAC** (Digital-to-Analog Converter) converts a digital video signal from DisplayPort into analog RGB. It allows supported modern GPUs and APUs without native analog outputs to connect to CRT displays and analog video equipment.

A DisplayPort-to-VGA DAC outputs analog RGB through VGA (RGBHV). RGB SCART, RGBS, Component (YPbPr), S-Video, Composite (CVBS) and RF may require additional compatible sync solutions, transcoders, encoders or modulators.

A DAC is **not a scaler or scan converter**. The GPU must generate the correct CRT-compatible resolutions, refresh rates and scan timings using the Batocera CRT Script and Switchres.

The **njz3 DP2VGA (Realtek RTD2166-CG)** is now the preferred recommendation. The known compatible CableDeconn, Cable Matters and biaze models remain supported alternatives.

⚠️ **Note:** Resolution switching through a DAC can be slower than native VGA or DVI-I analog output. The actual switching time depends on the GPU, driver, DAC firmware and CRT.

---

# 🧠 Recommended DACs for CRT Output

This page documents known compatible **DisplayPort to VGA DACs** suitable for CRT usage with Batocera.

| DAC | Chipset in documented versions | Power on VGA pin 9 | Recommendation |
| --- | --- | --- | --- |
| [njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29) | RTD2166-CG | 5 V in normal USB-powered configuration | **Preferred** |
| CableDeconn (non-4K, without audio) | RTD2166/2168 | ~5.0 V measured | Supported alternative |
| Cable Matters 102026 | RTD2166/2168 | ~3.2 V measured | Supported alternative |
| biaze ZH277 | RTD2166 | ~3.19 V measured | Supported alternative |

The voltage readings refer to the previously measured adapters; they are not current ratings or guarantees for every hardware revision. Commercial adapters may change components or firmware without changing their product names.

---

## 🟢 DP2VGA - DisplayPort to VGA DAC (njz3)

The DP2VGA developed by njz3 uses the **Realtek RTD2166-CG** and is designed specifically with native CRT gaming in mind.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-PCB-Front.jpg" width="600" alt="njz3 DP2VGA RTD2166-CG adapter PCB"/>
  <br/><b>njz3 DP2VGA - DisplayPort to VGA DAC</b>
</p>

### ✅ Key Features

- Native 15 kHz progressive and interlaced video with compatible source timings.
- Demonstrated operation at a pixel clock of 4 MHz and vertical refresh rates from 43 to 67 Hz at 15 kHz. These are tested values, not absolute operating limits.
- EDID passthrough from compatible downstream VGA equipment, including VideoAmp with optional EDID emulation.
- Separate 5 V USB-C power input and 5 V available on VGA pin 9 in the normal USB-powered configuration.
- External SPI flash and dedicated firmware programming interface.
- 5 V, 3.3 V and Hot Plug Detect (HPD) diagnostic LEDs.
- Individually programmed and tested before distribution.
- Dedicated 3D-printable enclosure design.

The separate power supply and VGA pin 9 power delivery are particularly useful when connecting the DP2VGA to the [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29). Both devices can operate from a single USB power supply when configured correctly.

EDID passthrough does not replace the CRT Script's EDID and monitor profile configuration, and does not protect a CRT from unsupported scan timings.

**Price for EU customers:** €20. For ordering, power configuration, firmware information and further technical details, see the dedicated Wiki page:

➡️ **[DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)**

---

## 🟢 DisplayPort to VGA DAC – CableDeconn (RTD2168/2166)

The **CableDeconn DisplayPort to VGA adapter** remains a supported commercial alternative in its known compatible **Realtek RTD2168/2166** versions.

### ✅ Key Features

- **Realtek RTD2168/2166-based**: Provides clean, lag-free VGA output
- **Native-resolution output**: No digital scaling or frame buffering required for the documented CRT use.
- **Low pixel clock support**: Works with compatible low-resolution modes (e.g., 240p).
- **DisplayPort only**: Must be connected to DisplayPort, not HDMI.
- **Compatible with AMD APUs/dGPUs**: Works with supported modern AMD devices.
- **15 kHz CRT timings**: Supports compatible progressive and interlaced modes.
- **VGA pin 9**: Approximately 5 V measured on the documented adapter.

The [RTD2166 datasheet](https://www.scribd.com/document/781491176/Realtek-Semicon-RTD2166-CG-C2891522) provides chipset-level information. Chipset specifications alone do not establish the minimum or maximum usable pixel clock of every finished adapter; firmware, GPU and driver restrictions also matter.

⚠️ **Note:** Resolution switching can be slower than native VGA or DVI-I analog output.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga_closeup.jpg" width="400"/>

---

## 🟢 DisplayPort to VGA DAC – Cable Matters (RTD2168/2166) **Model: 102026**

Another supported DAC for CRT use is the **Cable Matters DisplayPort to VGA adapter**, which also uses the same **Realtek RTD2168/2166**.

### ✅ Key Features
- **Realtek RTD2168/2166**
- **Smaller footprint than the CableDeconn listed above**
- **Compatible low-resolution CRT output in the documented version**
- **VGA pin 9: approximately 3.2 V measured** (not suitable as a 5 V supply for a downstream encoder)

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_DAC.jpg" width="200" alt="Cable Matters DAC"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga.jpg" width="200" alt="Cable Matters DP to VGA"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga_closeup.jpg" width="400" alt="Cable Matters DP to VGA closeup"/>

## 🟢 DisplayPort to VGA DAC – biaze (RTD2166) **Model: ZH277**

Another supported DAC for CRT use is the **biaze DisplayPort to VGA adapter**, which also uses the same **Realtek RTD2166**.

### ✅ Key Features
- **Realtek RTD2166**
- **Smaller footprint than the CableDeconn**
- **Compatible low-resolution CRT output in the documented version**
- **VGA pin 9: approximately 3.19 V measured** (not suitable as a 5 V supply for a downstream encoder)

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_1.jpg" width="200" alt="biaze ZH277 DAC"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_2.jpg" width="200" alt="biaze ZH277 DP to VGA"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_3.jpg" width="400" alt="biaze ZH277 PCB closeup"/>


---


## ⚠️ Important - DP to VGA DAC Compatibility Warning

The **Cable Matters 102026** and **biaze ZH277** adapters can work for analog RGB video but do not provide the required 5 V on VGA pin 9 for devices that depend on that supply.

Previously measured VGA pin 9 voltages:

| Adapter | Voltage |
| --- | ---: |
| Cable Matters DP to VGA | ~3.2 V |
| biaze DP to VGA | ~3.19 V |
| CableDeconn DP to VGA | ~5.0 V |
| njz3 DP2VGA (USB-powered configuration) | 5 V design output |

An adequate voltage reading alone does not establish how much current an adapter can safely supply.

### Recommended setup with the njz3 AD723 encoder

The [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29) can receive 5 V through either USB-C or VGA pin 9.

- **With njz3 DP2VGA:** Use its normal USB-powered configuration and enable the encoder's `JVGA_VCC` jumper to supply the encoder through VGA pin 9. Use a VGA connection that carries pin 9.
- **With CableDeconn:** VGA power may be used if the specific adapter supplies adequate voltage and current for the encoder.
- **With Cable Matters or biaze:** Leave the encoder's `JVGA_VCC` jumper open and use a separate 5 V USB-C power supply for the encoder. No VGA pin 9 modification is required.

```text
Batocera PC / GPU
        |
   DisplayPort
        |
  njz3 DP2VGA <--- USB-C 5 V
        |
  VGA (RGBHV + 5 V on pin 9)
        |
  njz3 AD723 encoder (JVGA_VCC enabled)
        |
  S-Video or Composite (CVBS)
        |
       CRT
```

> [!WARNING]
> Do not connect a second USB power supply to the encoder while its VGA power jumper is closed. Disconnect power before changing jumpers. Confirm the correct power configuration for each board revision and the permitted current before powering other downstream devices.

For the full power configuration, see [DP2VGA - Power Supply](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29#power-supply) and [AD723 Encoder - Power and Jumper Configuration](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29#power-and-jumper-configuration).

### Legacy devices that require 5 V on VGA pin 9

The older Antonio Villena VGA to Composite / S-Video encoder relies on VGA pin 9 for power in the documented version. It is **no longer recommended for new setups** due to recurring reports of defective units and inconsistent operation. Existing owners may still find the following workarounds useful.

Insufficient supply voltage can cause incorrect colours, unstable video or no output. This is a separate issue from the reported reliability concerns with that encoder.

See [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders) for the current encoder recommendations.

#### Workaround: inject 5 V on Pin 9

These existing workarounds are retained for devices that require 5 V on VGA pin 9 and lack a separate power input. They are generally unnecessary with the new njz3 AD723 encoder.

> [!WARNING]
> Disconnect all equipment from power before modifying any wiring. Isolate the DAC-side pin 9 from the injected 5 V supply. Use a regulated 5 V source, verify the pin numbering, polarity, common ground and continuity with a multimeter, and ensure that 5 V cannot feed back into the DAC. Do not rely on wire colours alone.

### #1 VGA HDB15 Male to Female Breakout Board w/ USB-C wiring

Requires a pin to be removed directly on the breakout board.

- [VGA HDB15 3 Row Male to Female Breakout Board](https://www.amazon.com/dp/B0DPF3ZQNY)
- [USB C to 2 Pin Bare Wire](https://www.amazon.com/dp/B0DLKR2KHQ) (verify polarity and pin connections before use)

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-cable-matters-antonio.jpg" width="600" alt="Cable Matters and Antonio setup with Pin 9 workaround"/>

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-breakout-board.jpg" width="600" alt="VGA breakout board for 5 V on Pin 9"/>

⚠️ **WARNING:** An unmodified passthrough breakout can send injected 5 V in both directions. **DO NOT SEND 5 V BACK TO THE DAC.** Isolate pin 9 on the DAC-facing side, verify isolation with a multimeter, and feed 5 V only toward the downstream device. Maintain the required ground connections.

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-removed.jpg" width="400" alt="Pin 9 wiring detail"/>

### #2 VGA HDB15 to Bare Wire End w/ DB15 Female Jack Port to Terminal Breakout Board

Requires you to wire each VGA wire into the breakout board. Does not need a pin removed.

- [VGA HDB15 to Bare Wire End w/ DB15 Female Jack Port](https://www.amazon.com/Willwewon-Female-Serial-Extension-Connector/dp/B0DBXXV2BR)
- [TwinkleBay D-SUB DB15 Female 15Pin Jack Port to Terminal Breakout Board Connector](https://www.amazon.com/dp/B07F9QFMKN?ref=ppx_yo2ov_dt_b_fed_asin_title)
- [USB C to 2 Pin Bare Wire](https://www.amazon.com/dp/B0DLKR2KHQ)

In the pictured wiring example, the separate USB supply feeds +5 V to the downstream pin 9 and ground to pin 10. Leave the DAC-side pin 9 disconnected, and maintain the common ground and all required signal ground connections. Verify the actual wire-to-pin mapping with a multimeter instead of assuming the pictured wire colours are universal.

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/5v-pin9-bare-wire.jpg" width="600" alt="Pin 9 bare wire detail"/>

---

## ❓ When to Use (or NOT Use) These DACs

For Batocera CRT Script use, these recommendations apply to **supported AMD systems with DisplayPort output**, particularly those without native VGA or DVI-I analog output.

### ✅ Use These DACs if:
- You are using a **supported AMD APU or dGPU** with **DisplayPort output**
- Your hardware is listed here:  
  ➡️ [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs)

### ❌ Do NOT use These DACs if:
- ❌ You are using **NVIDIA GPUs** (Maxwell 1.0/2.0) for DisplayPort-based CRT output with this script; this is not a supported configuration.
  ➡️ [Supported NVIDIA Maxwell Cards (Proprietary Driver)](Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver))
- ❌ You are using an **unsupported AMD GPU** or **only have HDMI outputs**
- ❌ You are expecting a passive cable to convert digital DisplayPort to analog VGA. An active DAC is required.

For downstream RGB SCART, RGBS, Component, S-Video and Composite connections, see:

➡️ [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders)

---

## ❌ Unsupported CableDeconn Models

Not all CableDeconn DACs are compatible with CRT output. The following models **should be avoided**:

### ❌ CableDeconn DP to VGA with 3.5mm Audio Out  
This version includes a 3.5 mm audio output and is not recommended for native CRT output with the script. Do not assume it uses the same supported video hardware or firmware as the audio-less model.  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_audio_out.png" width="200"/>

---

### ❌ CableDeconn 4K DP to VGA  
This model uses a different chipset optimized for high-resolution displays. It **does not support low dot clocks** (e.g., 240p) required for CRT output.  
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_4K.png" width="200"/>

---

📌 If in doubt, choose the **njz3 DP2VGA** or one of the known compatible commercial models listed above. For CableDeconn, choose the documented **non-4K, audio-less** version.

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

## Related Wiki Pages

- [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)
- [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- [VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders)
- [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF)
- [Batocera CRT Script Wiki](Home)

**No CRT Left Behind.**

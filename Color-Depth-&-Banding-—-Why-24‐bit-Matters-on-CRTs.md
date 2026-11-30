# **Work in progress!!**

# 🖼️ Color Depth & Banding — Why 24-bit Matters on CRTs

## 🎯 Overview

This page explains the visual impact of different RGB color depths (24-bit, 18-bit and 16-bit) when outputting to a CRT, using simulated gradient bars and a proposed PlayStation 1 FMV comparison (*Castlevania: Symphony of the Night* intro).

These differences are especially relevant when choosing between:

- Native PC VGA / DVI-I
- DisplayPort DACs such as the preferred [njz3 DP2VGA (RTD2166-CG)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) and supported CableDeconn, Cable Matters and biaze alternatives
- GPIO-based DACs (Recalbox RGB Dual, RGB Dual 2, VGA666, RGB-Pi)
- Lo-tech 24-bit VGA DAC
- MiSTer IO Analog Pro (24-bit)
- MiSTer IO Analog DIY (18-bit)

---

## 🎨 Color Depth Comparison

| RGB Color Depth | Bits per Channel (R:G:B) | Levels per Channel (R:G:B) | Possible RGB Combinations | Typical Examples |
|---|---|---|---:|---|
| **24-bit (RGB888)** | 8:8:8 | 256:256:256 | 16,777,216 | Native PC VGA/DVI-I with 8-bit or better RGB output, njz3 DP2VGA (RTD2166-CG), supported RTD2166/2168-based DACs, Lo-tech RPi VGA Board, MiSTer IO Analog Pro |
| **18-bit (RGB666)** | 6:6:6 | 64:64:64 | 262,144 | Gert VGA666, original Recalbox RGB Dual, original RGB-Pi SCART, conventional MiSTer 18-bit Analog IO board |
| **16-bit (RGB565)** | 5:6:5 | 32:64:32 | 65,536 | Embedded RGB565 output paths |

The original VGA666 uses six bits per color channel, making it an **18-bit DAC**, not a 16-bit DAC. RGB565 is a different format, with five bits each for red and blue and six for green.

The RGB Dual 2 is retained as a device of interest, but its video color depth has not been confirmed from the available product specifications. Its advertised 32-bit audio DAC specification does not establish its video color depth.

These figures describe the nominal number of RGB code combinations, not a measurement of the number of distinguishable colors on a CRT. A CRT receives continuously varying analog RGB voltages; the digital source and DAC determine the available discrete input levels. Analog accuracy, noise, calibration and display characteristics also affect the visible result.

### Why 24-bit Output Matters for Batocera

The Realtek RTD2166-CG contains three 8-bit video DACs, one for each RGB channel. The njz3 DP2VGA therefore has the hardware capability for 24-bit RGB output. It is our preferred DisplayPort-to-VGA DAC for compatible AMD CRT setups. The supported commercial alternatives remain listed in the [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) guide.

To preserve the available color information, the complete signal path matters:

```text
Game / video source
        ↓
Emulator / player and rendering output
        ↓
GPU output (RGB, 8 bits per channel where supported)
        ↓
Native analog output or DisplayPort-to-VGA DAC
        ↓
Analog RGB CRT
```

An 8-bit-per-channel DAC cannot restore color information already lost to a lower-bit-depth source, framebuffer, video compression or earlier processing. Conversely, a lower-bit-depth output can introduce additional quantization even when the source contains more color information. A 32-bit XRGB8888 or ARGB8888 pixel format normally stores 24 bits of RGB color plus eight unused or alpha bits, not 32 bits of displayed RGB color.

The RTD2166 chip specification is not a guarantee of 24-bit output at every pixel clock or resolution. The selected GPU output format, link configuration and adapter firmware also matter. This page does not establish the upper pixel clock or full operating range of any complete adapter.

GPIO and MiSTer devices are included for color-depth comparison only, not as Batocera CRT Script hardware recommendations.

---

## 🔬 Simulated Gradient Comparison

The following comparison uses four identical input ramps quantized independently to RGB888 (24-bit), RGB666 (18-bit) and RGB565 (16-bit), without dithering.

[![Mathematically simulated RGB888, RGB666 and RGB565 gradient comparison](https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/24-18-16-bit_DAC_Gradient_Comparison.png)](https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/24-18-16-bit_DAC_Gradient_Comparison.png)

_Click the image to view the full-size, lossless PNG. This is a numerical simulation, not a photograph of a CRT or a measurement of three DACs._

| Gradient | RGB888 (24-bit) | RGB666 (18-bit) | RGB565 (16-bit) |
|---|---|---|---|
| Black to white | 256 levels per channel | 64 levels per channel | 32 red, 64 green, 32 blue levels |
| Black to red | 256 red levels | 64 red levels | 32 red levels |
| Black to blue | 256 blue levels | 64 blue levels | 32 blue levels |
| Blue to cyan | 256 green levels | 64 green levels | 64 green levels |

### Why Multiple Gradients Are Important

- **24-bit (RGB888)**: Finer quantization steps across all three color channels reduce additional visible banding.
- **18-bit (RGB666)**: All three channels have six bits of precision. Coarser steps may become visible in gradual color transitions.
- **16-bit (RGB565)**: Red and blue have only five bits of precision, while green retains six. Red and blue gradients therefore have half as many levels as RGB666. Independent channel quantization can also introduce small color shifts in an otherwise neutral grayscale ramp.

In the blue-to-cyan ramp, red remains zero and blue remains at its maximum value. Only green changes. Since RGB666 and RGB565 both have six green bits, their simulated blue-to-cyan ramps are pixel-for-pixel identical. This is why a single blue-to-cyan gradient cannot demonstrate the difference between these two formats.

### How the Comparison Was Generated

Each input channel is sampled over its normalized range and rounded to the nearest representable level for the selected bit depth. For a channel with `b` bits, the normalized quantized value is `round(x * (2^b - 1)) / (2^b - 1)`, where `x` is the normalized input value. The results are mapped to 8-bit RGB for storage in a lossless PNG, with no dithering applied.

Display scaling, browser interpolation, display calibration and the viewer's own output color depth may affect the visible appearance. View the original PNG at 100% zoom when comparing the individual steps. The simulation illustrates ideal digital quantization, not analog accuracy, noise or the behavior of any particular DAC or CRT.

A 24-bit DAC reduces additional quantization but does not guarantee a banding-free image. Dithering can make quantization steps less apparent by distributing the error spatially or temporally; it does not increase the DAC's native bit depth. For the separate topic of reproducing original console dithering and composite blending, see [Pseudo-Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader).

---

## 🎞️ Real-World Impact: PS1 FMV

FMVs from PlayStation games often include moody gradients, dark fog, and cinematic lighting. Lower bit-depth output can introduce additional **visible color banding** during these scenes.

The PlayStation GPU normally renders into a 15-bit RGB555 framebuffer (32,768 colors, plus a separate mask bit in storage), but it also supports a 24-bit display mode used for decoded video. A 24-bit PC output path can preserve the available RGB information from compatible emulators and FMVs without imposing an additional RGB666 or RGB565 quantization stage. It cannot remove banding or compression artifacts already present in the source.

### 🔹 Scene: *Castlevania - Symphony of the Night* Intro

_Planned comparison: the original page does not yet contain the corresponding FMV images. No side-by-side hardware result is claimed here._

#### 24-bit DAC (e.g., njz3 DP2VGA, MiSTer IO Analog Pro, Lo-tech, PC VGA)

#### 18-bit DAC (e.g., MiSTer IO Analog DIY, VGA666)

#### 16-bit RGB565 output (e.g., embedded RGB565 paths)


> 💡 CRTs naturally soften transitions, so banding may be less obvious — but it can still be seen in slow fades or dark backgrounds.

---

## 🧠 Summary

| Use Case | 24-bit (RGB888) | 18-bit (RGB666) | 16-bit (RGB565) |
|---|---|---|---|
| Retro pixel art | Preserves available source colors | Often sufficient for limited palettes | Often sufficient for limited palettes |
| FMVs / PS1 / PS2 movies | Minimizes additional output quantization | Additional banding may be visible | Additional banding may be more visible |
| Kodi / Video Playback | Preferred for smooth gradients | Some gradients may show banding | Greater risk of visible quantization |

For Batocera, use a compatible native analog output or a supported DisplayPort-to-VGA DAC capable of 24-bit RGB wherever practical. Lower bit depth does not automatically make an image unsuitable for retro gaming; the benefit depends on the source and the display.

---

## 📚 Related Pages

- [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3))
- [Glossary: CRT Signals & Hardware Explained](Glossary:-CRT-Signals-&-Hardware-Explained)
- [Pseudo-Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader)
- [Supported dGPUs & APUs](Supported-AMD-dGPUs-&-APUs)

---

## 📖 Technical References

- [Realtek RTD2166-CG specifications](https://www.lcsc.com/product-detail/microcontrollers-mcu-mpu-soc_realtek-semicon-rtd2166-cg_C2891522.html) (triple 8-bit video DAC).
- [Raspberry Pi hardware documentation](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html) (RGB888, RGB666 and RGB565 formats).
- [Gert VGA666 design](https://github.com/fenlogic/vga666).
- [Original Recalbox RGB Dual specifications](https://www.recalbox.com/recalbox-rgb-dual/order/) and [RGB Dual 2 specifications](https://www.recalbox.com/recalbox-rgb-dual-2) (video bit depth not specified for the latter).
- [RGB-Pi original product documentation](https://github.com/mortaca/RGB-Pi/blob/master/index.html).
- [Lo-tech RPi VGA Adapter](https://www.lo-tech.co.uk/wiki/Lo-tech_RPi_VGA_Adapter) (8 bits per color channel).
- [MiSTer IO Analog Pro specifications](https://misteraddons.com/collections/exclusive-products/products/mister-fpga-io-analog-pro) and [MiSTer documentation on color depth](https://github.com/MiSTer-devel/MkDocs_MiSTer/blob/main/docs/advanced/directvideo.md) (reference for conventional 18-bit IO board).
- [PlayStation GPU display buffer formats](https://psx-spx.consoledev.net/dev/ps1/gpu/video-memory-vram/).

---

## 🛠️ To Do

- [ ] Upload and link full-size images for the FMV comparison.
- [x] Regenerate the simulated gradients using ramps that vary red or blue as well as green.
- [ ] Confirm the RGB Dual 2 video output bit depth from design documentation.
- [ ] Capture comparable CRT images using the same source frame, output timing, display settings and camera exposure.



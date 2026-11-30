# VGA to S-Video and CVBS Encoder (njz3)

The VGA to S-Video and Composite (CVBS) encoder developed by njz3 is based on the Analog Devices AD723. It is designed for native 15 kHz analog RGB sources, including PCs running Batocera with the CRT Script and Switchres.

The encoder is intended for CRT televisions without RGB SCART, Component (YPbPr) or VGA inputs, as well as users who prefer the visual characteristics of S-Video or Composite.

Unlike a scan converter, it encodes an already compatible RGB signal without digital scaling or frame buffering. It does not convert standard 31 kHz PC video modes into 15 kHz CRT modes.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Front.jpg" alt="Assembled njz3 AD723 encoder" width="650" />
  <br/><b>njz3 VGA to S-Video / CVBS Encoder</b>
</p>

> [!TIP]
> This is the preferred encoder for Batocera users requiring S-Video or Composite output, superseding the previous recommendation of the Antonio Villena encoder. Its improvements are particularly relevant to Composite and RF setups.

---

<details>
<summary>📚 Table of Contents (click to expand)</summary>

- [Why This Encoder Was Developed](#why-this-encoder-was-developed)
- [Features and Specifications](#features-and-specifications)
- [PCB Overview](#pcb-overview)
- [Supported RGB Sources](#supported-rgb-sources)
- [S-Video vs. Composite](#s-video-vs-composite)
- [Luma Trap and Dot Crawl Reduction](#luma-trap-and-dot-crawl-reduction)
- [AD723 vs. AD725](#ad723-vs-ad725)
- [PAL and NTSC Compatibility](#pal-and-ntsc-compatibility)
  - [Reference oscillator frequencies](#reference-oscillator-frequencies)
  - [Why PAL timing is particularly important](#why-pal-timing-is-particularly-important)
- [Power and Jumper Configuration](#power-and-jumper-configuration)
  - [Powering the encoder](#powering-the-encoder)
  - [VGA pin 9 compatibility](#vga-pin-9-compatibility)
  - [Sync and termination options](#sync-and-termination-options)
  - [RGBHV and RGBS (combined sync)](#rgbhv-and-rgbs-combined-sync)
- [Connecting the Encoder to Batocera](#connecting-the-encoder-to-batocera)
  - [Native analog RGB output](#native-analog-rgb-output)
  - [Using the encoder with the DP2VGA](#using-the-encoder-with-the-dp2vga)
  - [Using the encoder with VideoAmp](#using-the-encoder-with-videoamp)
  - [Basic setup](#basic-setup)
  - [Audio](#audio)
  - [Multiple analog video connections](#multiple-analog-video-connections)
- [Adjusting the Frequency Tuning](#adjusting-the-frequency-tuning)
  - [Recommended tuning tools](#recommended-tuning-tools)
  - [Dot crawl varies between CRTs](#dot-crawl-varies-between-crts)
- [Testing and Adjusting Image Quality](#testing-and-adjusting-image-quality)
- [Optimizing Switchres Modelines](#optimizing-switchres-modelines)
- [Resolution Switching and Latency](#resolution-switching-and-latency)
- [Using the Encoder with Analog RF](#using-the-encoder-with-analog-rf)
- [Enclosure and Production](#enclosure-and-production)
  - [3D-printable enclosure](#3d-printable-enclosure)
- [Troubleshooting](#troubleshooting)
  - [S-Video through SCART](#s-video-through-scart)
- [Availability and Ordering](#availability-and-ordering)
- [Related Wiki Pages and Technical References](#related-wiki-pages-and-technical-references)

</details>

---

## Why This Encoder Was Developed

The project was initiated to address limitations in existing PC-focused VGA to S-Video and Composite encoders, particularly the need for a properly implemented Luma Trap and a practical way to fine-tune the colour subcarrier frequency to reduce visible dot crawl.

The objective was to obtain the cleanest possible Composite signal from a PC while retaining native CRT resolutions and low-latency analog video output.

njz3 developed the encoder with these requirements in mind. It provides separate PAL and NTSC frequency tuning controls, selectable colour standards and configurable input termination and sync options.

The intention is not to replace RGB or Component where these are preferred, but to provide a high-quality solution for S-Video, Composite and RF televisions.

## Features and Specifications

| Feature | Description |
| --- | --- |
| Encoder IC | Analog Devices AD723 (AD723ARU on the pictured board) |
| Input | Analog RGB via 15-pin VGA (DE-15) |
| Sync | RGBHV or RGBS, with appropriate configuration |
| Video output | S-Video (Y/C) and Composite (CVBS) |
| Connectors | 4-pin mini-DIN and RCA |
| Colour standard | Selectable PAL or NTSC |
| Input timing | Native standard-definition 15 kHz RGB |
| Typical modes | 240p / 480i or 288p / 576i, with compatible timings |
| Composite filtering | Luma Trap (Y-Trap) |
| Frequency tuning | Separate PAL and NTSC adjustable trimmer capacitors |
| Tuning component | STC3ME30-T1 (confirmed for the June 2026 revision) |
| NTSC reference oscillator | 14.31818 MHz quartz, specified 10 ppm frequency tolerance |
| Power | 5 V via USB-C or a suitable VGA pin 9 supply, including DP2VGA or VideoAmp VGA pass-through |
| RGB termination | Configurable 75-ohm input termination |
| Processing | Analog encoding without scaling or frame buffering |
| Audio | Video-only encoder |

The PCB revision shown in the photographs is marked `AD723 2026-05-05 by njz3`.

## PCB Overview

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Render.png" alt="PCB design render showing connectors and configuration controls" width="750" />
  <br/><b>PCB design render</b>
</p>

| PCB marking | Function |
| --- | --- |
| VGA_IN | Analog RGB and sync input |
| USB5V | External 5 V power input |
| JVGA_VCC | Enables power from VGA pin 9 when available |
| VIDEO_SEL | PAL / NTSC selection switch |
| FREQUENCY TUNING - PAL | Fine adjustment for PAL |
| FREQUENCY TUNING - NTSC | Fine adjustment for NTSC |
| SVIDEO_OUT | S-Video output (Y/C) |
| AV_OUT | Composite output (CVBS) |
| J_VSYNC | Configuration for combined sync input |
| J_TERM | Input termination configuration |
| J_SA | Option for South American PAL variants |

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Back.jpg" alt="Rear PCB with configuration instructions" width="300" /><br/><b>Rear PCB and instructions</b></td>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Chip-Closeup.jpg" alt="AD723 chip and configuration components" width="300" /><br/><b>AD723 and configuration components</b></td>
</tr>
</table>

---

## Supported RGB Sources

Although the encoder was developed with PC-based CRT gaming in mind, its input is not specific to Batocera or any particular operating system.

| Source | Requirements |
| --- | --- |
| Batocera / GroovyArcade | Compatible native 15 kHz analog RGB output |
| Windows with CRT Emudriver | Compatible GPU, driver and native 15 kHz RGB modes |
| MiSTer FPGA | Compatible analog RGB output and appropriate sync configuration |
| Original consoles with RGB SCART | Correctly wired SCART-to-VGA adapter, compatible RGB and sync levels |
| Arcade superguns, such as the HAS Supergun | Suitable 15 kHz RGB output, correctly attenuated RGB and compatible sync levels |

The AD723 supports both separate horizontal and vertical sync (RGBHV) and combined sync (RGBS). When using RGBS, see the [Power and Jumper Configuration](#power-and-jumper-configuration) section for the purpose of `J_VSYNC`.

A suitable adapter, such as the [Retro Upgrades SCART to VGA Adapter](https://www.retroupgrades.co.uk/product/scart-to-vga-adapter/), can be used to route compatible RGB signals from original hardware to the VGA input. Verify that the source uses suitable RGB and sync levels; a connector adapter alone does not convert sync formats or voltage levels.

These are possible applications based on the encoder's input capabilities, not a compatibility list of individually verified devices. Raw arcade RGB or unsuitable sync signals must not be connected directly without appropriate conditioning.

> [!IMPORTANT]
> The encoder is unidirectional. It converts analog RGB to S-Video and Composite, not S-Video or Composite back to RGB. It does not perform scan-rate conversion.

---

## S-Video vs. Composite

S-Video keeps the brightness (luma) and colour (chroma) information separate. Composite combines them into one video signal, making the result more dependent on the television's video decoder.

| Feature | S-Video | Composite |
| --- | --- | --- |
| Luma and chroma | Separate | Combined |
| Fine details | Generally sharper | Depends on filtering and TV decoder |
| Dot crawl and cross-colour | Greatly reduced | Can be visible |
| Dithering blending | Generally less pronounced | Often more pronounced |
| Conventional analog RF modulator | Requires Composite encoding | Compatible with suitable AV inputs |

S-Video is an excellent alternative for CRTs without RGB or Component. Composite is particularly useful for older televisions, RF modulators and games that benefit from analog dithering blending.

A cleaner Composite signal does not necessarily remove the blending that retro games use for pseudo transparency. Effects such as the waterfalls in Sonic the Hedgehog and Sonic the Hedgehog 2 can still benefit from the limited bandwidth of Composite video. The degree of blending depends on the source, encoder and television's decoder.

For RGB or Component users who want to recreate this effect without using a Composite connection, see [Pseudo Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader).

## Luma Trap and Dot Crawl Reduction

### What is a Luma Trap?

Fine luminance detail near the Composite colour subcarrier can be misinterpreted as colour by the television, producing false colours and rainbow patterns. The AD723 provides a YTRAP connection for an external notch filter that attenuates these luminance frequencies before the Composite signal is formed.

| Standard | Nominal colour subcarrier frequency |
| --- | ---: |
| NTSC (conventional) | 3.579545 MHz |
| PAL (conventional) | 4.433619 MHz |

The Luma Trap reduces cross-colour artifacts at the expense of some luminance detail around the notch. It affects the Composite output, not the separate S-Video luma output.

### Separate PAL and NTSC frequency tuning

The two frequency tuning trimmer capacitors allow fine adjustment of the colour subcarrier oscillator for the selected standard. Small differences in the relationship between source line timing and the colour subcarrier can affect the appearance and motion of Composite artifacts. Fine-tuning can help reduce visible dot crawl or shimmering.

These are two distinct improvements: the Luma Trap filters luminance near the subcarrier, while the tuning controls adjust the oscillator frequency. Neither guarantees complete removal of artifacts on every television.

For the underlying circuit theory, see the [AD723 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad723.pdf), printed pages 17-18.

---

## AD723 vs. AD725

Both the Analog Devices AD723 and AD725 were evaluated during development. Both can encode RGB to S-Video and Composite and support Luma Trap filtering when implemented correctly.

| Feature | AD723 | AD725 |
| --- | --- | --- |
| S-Video output | Very similar visual quality in the evaluated designs | Very similar visual quality in the evaluated designs |
| Composite output | Slightly less visible dot crawl in one side-by-side comparison | Comparable, with slightly more visible dot crawl in that comparison |
| Luma Trap support | Yes | Yes |
| Output circuit | Does not require the same external AC-coupling capacitors as the evaluated AD725 design | Additional output AC-coupling capacitors were required in the evaluated design |
| Production encoder | Selected | Evaluated during development |

Some early AD725 samples exhibited problems with the Luma Trap. A later AD725 sourced from an authorised distributor demonstrated normal Luma Trap operation and similar dot crawl behaviour to the AD723. The earlier results should therefore not be interpreted as an inherent limitation of the AD725.

The AD723 was chosen for the production design based on the overall picture quality, circuit implementation and component requirements. This does not mean that a correctly implemented AD725 encoder is inherently inferior. The external circuitry and the television's decoder also influence the result.

---

## PAL and NTSC Compatibility

The `VIDEO_SEL` switch selects the encoder's colour standard. The source must already produce suitable timings for that standard and the connected CRT.

| Typical mode | Timing family | Horizontal frequency (approx.) | Vertical rate (approx.) |
| --- | --- | ---: | ---: |
| 240p | NTSC | 15.7 kHz | 60 Hz |
| 480i | NTSC | 15.734 kHz | 59.94 fields/s |
| 288p | PAL | 15.6 kHz | 50 Hz |
| 576i | PAL | 15.625 kHz | 50 fields/s |

These are timing families, not fixed pixel widths or a guarantee of compatibility with every modeline.

### Reference oscillator frequencies

The AD723 uses a reference clock at four times the colour subcarrier frequency for conventional PAL and NTSC encoding.

| Standard | Nominal colour subcarrier | Nominal 4× reference clock |
| --- | ---: | ---: |
| NTSC | 3.579545 MHz | 14.31818 MHz |
| PAL | 4.43361875 MHz | 17.734475 MHz |

The NTSC quartz crystal used in the design is specified at 10 ppm frequency tolerance. The AD723's clock-related Luma Trap circuitry uses the same reference clock as the colour encoding circuitry, while the external filter components remain important for correct operation. The separate PAL and NTSC trimmer capacitors allow small adjustments around their respective nominal frequencies.

### Why PAL timing is particularly important

PAL colour encoding depends on the relationship between the colour subcarrier, horizontal line timing and the PAL phase-alternation sequence. A modeline that produces a stable 50 Hz image in RGB is not necessarily a suitable PAL Composite or S-Video source.

During development, colour banding was encountered with certain 50 Hz progressive source timings on both the AD723 and AD725 designs. A programmable oscillator was used during development to investigate frequency accuracy; it resolved the problem in one test, but later results also indicated that source timings were a factor. The production design uses quartz oscillators and frequency tuning controls, not the experimental programmable oscillator.

If PAL colour is unstable, first verify horizontal timing and the selected video standard. A conventional 576i/50 mode at approximately 15.625 kHz provides a useful baseline on a compatible CRT. A correct interlaced baseline does not guarantee that every progressive or non-standard arcade timing will behave identically.

> [!IMPORTANT]
> The rear PCB specifically notes that PAL timings are particularly strict with respect to HSync. Confirm the actual source timing and selected colour standard before attempting frequency adjustments.

The PAL / NTSC switch does not convert 50 Hz into 60 Hz or vice versa. The connected CRT must also support the selected colour standard. `J_SA` provides an option for South American PAL standards, which can require different clock frequencies and video timings.

---

## Power and Jumper Configuration

### Powering the encoder

The encoder requires a 5 V supply. The rear PCB specifies two options:

- **USB-C:** Use a suitable external 5 V USB power supply with the VGA power jumper open.
- **VGA pin 9:** If a suitable 5 V supply is available on pin 9, close `JVGA_VCC` to power the encoder from VGA.

Not every VGA output or DisplayPort-to-VGA DAC provides suitable power on pin 9. Use external USB power with `JVGA_VCC` open if this is unknown. The encoder is a video-only device; its USB-C connector is for power, not video or audio input.

> [!WARNING]
> Disconnect power before changing jumpers. Do not connect the encoder's USB-C power supply while `JVGA_VCC` is closed and VGA pin 9 is supplying power. Do not tie independent power supplies together or backfeed the source equipment. Use a cable or adapter that carries pin 9 when relying on VGA power.

### VGA pin 9 compatibility

| RGB source or interface | VGA pin 9 supply | Recommended encoder power configuration |
| --- | --- | --- |
| njz3 DP2VGA (RTD2166-CG) | 5 V in its normal USB-powered configuration | `JVGA_VCC` closed; no separate encoder USB-C supply |
| CableDeconn (documented RTD2166/2168 version) | Approximately 5.0 V | VGA power if the source and cable can supply the required current; otherwise USB-C with `JVGA_VCC` open |
| Cable Matters 102026 | Approximately 3.2 V | Separate 5 V USB-C supply; `JVGA_VCC` open |
| biaze ZH277 | Approximately 3.19 V | Separate 5 V USB-C supply; `JVGA_VCC` open |
| VideoAmp VGA pass-through | 5 V supplied by VideoAmp itself | `JVGA_VCC` closed; no separate encoder USB-C supply |
| Native VGA / DVI-I to VGA or other sources | Depends on the source and cable | USB-C with `JVGA_VCC` open unless suitable VGA power is confirmed |

The voltage measurements for the commercial DACs refer to the documented versions, not every hardware revision. A 5 V measurement alone does not establish the available current. See [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for the supported DACs and additional power information.

Unlike older encoders that depend entirely on VGA pin 9, the njz3 encoder can be powered independently through USB-C. A 5 V injection breakout board or cable modification is therefore not required when using Cable Matters or biaze with this encoder.

### Sync and termination options

| Jumper | Purpose |
| --- | --- |
| J_VSYNC | Configure for combined sync supplied on HSync instead of separate HSync and VSync |
| J_TERM | Remove the encoder's 75-ohm RGB input termination when required |
| J_SA | Configure the South American PAL option |

For a normal point-to-point RGBHV connection, retain the appropriate separate-sync configuration and input termination. Passively splitting RGB into two terminated inputs can reduce signal levels. Use a powered VGA distribution amplifier instead of removing termination arbitrarily.

These configuration pads may require soldering. Leave their original configuration unchanged unless required by your source. Refer to the instructions for your board revision for exact pad positions, solder settings and supported electrical sync levels.

### RGBHV and RGBS (combined sync)

The AD723 can accept separate HSync and VSync, or combined sync on its HSync input. When combined sync is used, the encoder's VSync input must be held constant in accordance with its circuit configuration.

| Source | VGA HSync (pin 13) | VGA VSync (pin 14) |
| --- | --- | --- |
| RGBHV | Horizontal sync | Vertical sync |
| RGBS | Combined sync | Disconnected from the encoder's VSync input using the appropriate `J_VSYNC` configuration |

Some RGBS sources continue to output vertical sync pulses on VGA pin 14 even when combined sync is present on pin 13. This can interfere with the encoder. The `J_VSYNC` solder configuration was included specifically to disconnect the incoming VSync signal when necessary.

Do not short sync outputs together. A source carrying sync-on-composite-video or sync-on-luma may require a suitable sync separator or conditioner before connection. Exact solder pad settings and supported input sync levels depend on the board revision and should be confirmed with the developer before changing them.

---

## Connecting the Encoder to Batocera

### Native analog RGB output

Use a compatible native 15 kHz analog RGB signal from one of the following:

- Native VGA output from a compatible GPU.
- Analog DVI-I output using a suitable DVI-I to VGA adapter.
- DisplayPort output using a supported DisplayPort-to-VGA DAC.

For compatible DisplayPort-based setups, the [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) is the preferred DAC. CableDeconn, Cable Matters and biaze remain supported alternatives in their documented configurations. See [Digital to Analog (DAC)](Digital-to-Analog-(DAC)) for supported output paths and DAC recommendations.

The GPU and driver must generate the appropriate native 15 kHz modeline. Neither a DisplayPort-to-VGA DAC nor the AD723 encoder performs scan-rate conversion.

<pre>
Batocera PC (native 15 kHz RGB)
        |
        | VGA / DVI-I to VGA / DisplayPort-to-VGA DAC
        v
njz3 AD723 VGA to S-Video / CVBS Encoder
        |
        +---- S-Video (Y/C) ----> CRT S-Video input
        |
        +---- Composite (CVBS) -> CRT Composite input
</pre>

### Using the encoder with the DP2VGA

The DP2VGA and AD723 encoder can be connected directly to each other. In its normal USB-powered configuration, the DP2VGA supplies 5 V on VGA pin 9, allowing both devices to operate from a single suitable USB power supply.

<pre>
Supported AMD GPU / APU
        |
        | DisplayPort (native 15 kHz timings)
        v
njz3 DP2VGA &lt;--- 5 V USB-C power
        |
        | VGA RGBHV + 5 V on pin 9
        v
njz3 AD723 encoder (JVGA_VCC closed)
        |
        +---- S-Video (Y/C) ----> CRT S-Video input
        |
        +---- Composite (CVBS) -> CRT Composite input
</pre>

- Use the DP2VGA's normal USB-powered configuration, not its alternate VGA-side power input configuration (`J_POWER`). Follow the board instructions for the exact revision.
- Use a VGA connection that carries pin 9, with suitable RGB levels and separate HSync and VSync.
- Close `JVGA_VCC` on the encoder and leave its USB-C power input disconnected.
- Select PAL or NTSC to match the source timing and television.

The DP2VGA supports EDID passthrough, but this does not establish that an encoder or television connected through S-Video or Composite provides EDID. Configure the output using the normal Batocera CRT Script workflow. The USB-C port on the DP2VGA is for power only; its video input is the separate DisplayPort connector.

See the [dedicated DP2VGA page](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) for its power options, EDID passthrough and timing compatibility. The maximum safe current available on VGA pin 9 is not specified here.

### Using the encoder with VideoAmp

[VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) is an optional analog RGB interface that provides sync handling, amplification, configurable horizontal frequency protection and optional hardware EDID. It is not required for a direct connection from a suitable RGBHV source, but can be useful for additional protection and flexible analog output connections.

VideoAmp itself supplies 5 V on pin 9 of its **VGA OUT / Pass-through port**, including when powered from its own USB or DC IN supply. It does not depend on the incoming VGA connection providing 5 V. This means it can power the AD723 encoder even when the source DAC is a Cable Matters or biaze model that supplies only approximately 3.2 V on pin 9.

<pre>
Compatible native 15 kHz RGBHV source
        |
        v
VideoAmp VGA IN
        |
VideoAmp &lt;--- Suitable 5 V USB or DC IN supply
        |
        | VGA pass-through (original HSync, RGBHV)
        | 5 V on pin 9 supplied by VideoAmp
        v
njz3 AD723 encoder (JVGA_VCC closed)
        |
        +---- S-Video (Y/C) ----> CRT S-Video input
        |
        +---- Composite (CVBS) -> CRT Composite input
</pre>

- Configure VideoAmp for VGA-level RGB and original HSync (RGBHV) for a normal separate-sync encoder connection. If using combined sync instead, configure the encoder for RGBS as described in [RGBHV and RGBS (combined sync)](#rgbhv-and-rgbs-combined-sync).
- Enable frequency protection in firmware or through the onboard jumpers and select the correct range for the 15 kHz encoder and CRT. When enabled, protection applies to all VideoAmp video outputs, including the VGA pass-through port with original HSync or combined CSync selected.
- The VGA pass-through port is the output that provides 5 V on VGA pin 9. Close `JVGA_VCC` on the encoder if using this supply, or leave it open when powering the encoder separately through USB-C.
- Verify the VideoAmp power input and jumper configuration before connecting equipment with independent supplies. Do not tie independent 5 V supplies together through VGA. Ensure the supply and power path can support the total load; no maximum downstream current rating is established here.

> [!IMPORTANT]
> When using the VGA pass-through port on the regular VideoAmp V5.2, it is highly recommended to leave SCART OUT disconnected. If both outputs are needed simultaneously, explicitly request the **VideoAmp V5.2 Pro when ordering**. Only the Pro model has the additional amplification intended for simultaneous SCART and VGA output. Both outputs carry the same source timing, not independent video modes.

VideoAmp's optional hardware EDID can be read through the DP2VGA's EDID passthrough. This can complement the Batocera CRT Script's software EDID configuration. VideoAmp does not convert an unsafe scan rate to a safe one. Configure the source for compatible timings even when hardware frequency protection is enabled.

For connector settings, frequency filters and power arrangements, see the [VideoAmp documentation](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID).

### Basic setup

1. Configure Batocera with the CRT Script for a suitable 15 kHz display and output. Confirm safe source timings before connecting the encoder and CRT. Do not send standard 31 kHz PC modes to a 15 kHz CRT. See [CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).
2. Connect the native analog RGB output to the encoder's VGA input.
3. Select PAL or NTSC to match the source mode and television.
4. Connect S-Video or Composite to the corresponding television input.
5. Power the encoder using one of the supported 5 V power options, with `JVGA_VCC` configured accordingly. Do not connect both power sources with the jumper closed.
6. Select the corresponding AV input on the CRT.

### Audio

The VGA connection from a PC does not carry audio. Connect the PC's audio output separately to the CRT, external speakers or the audio inputs of an RF modulator/transmitter.

If the setup exhibits high-frequency EMI/RFI interference, first check cable routing, shielding and connections. Clip-on ferrite cores around the complete cable are a non-invasive option that normally avoids altering the analog audio signal. They do not break an electrical ground loop. A genuine ground-loop hum may require suitable audio isolation; inexpensive inline analog isolators can reduce volume or affect frequency response and distortion. Never disconnect protective earth to eliminate interference. See the [CRT Glossary](Glossary:-CRT-Signals-&-Hardware-Explained) for more information.

### Multiple analog video connections

A powered VGA splitter can distribute the same native RGB signal to multiple devices. One branch can feed an RGB SCART interface, another a Component transcoder and another the AD723 encoder.

Where both encoder outputs are needed, use appropriate terminated connections. To feed multiple Composite devices, use a proper 75-ohm video distribution amplifier rather than a passive Y-splitter.

This allows a CRT with multiple suitable inputs to switch between different analog video connections without changing the PC's video mode. If using VideoAmp for simultaneous SCART and VGA pass-through instead of a separate powered splitter, use the V5.2 Pro as described above.

---

## Adjusting the Frequency Tuning

The separate PAL and NTSC trimmer capacitors are fine frequency adjustments, not brightness or sharpness controls. If the picture is already stable and looks good, there is no need to adjust them.

If tuning is needed:

1. Confirm the correct native 15 kHz source timing and PAL/NTSC selection.
2. Use a direct Composite connection to the CRT before introducing RF equipment.
3. Display a test pattern with fine vertical lines or contrasting colour edges, for example using the 240p Test Suite.
4. Note the original trimmer position. Use a suitable non-conductive trimming tool to adjust only the control for the selected standard in very small increments.
5. Remove the tuning tool after each small adjustment and check for stable colour and reduced visible dot crawl. If colour lock worsens, return to the original setting.
6. Check other compatible modes and games before settling on an adjustment.

Avoid forcing the trimmer or touching surrounding components. Do not adjust anything inside the CRT television.

### Recommended tuning tools

For the June 2026 board revision, the developer identified the trimmer capacitor as **STC3ME30-T1**, LCSC part number `C22468123`.

- Use a small non-conductive plastic or suitable ceramic trimming tool, such as those used for oscilloscope probe adjustment.
- The recommended flat-blade width is approximately **1.8 mm**. A 2 mm blade does not fit the opening of the specified trimmer.
- Check the actual component fitted to your board, as later revisions may differ.

Component references: [STC3ME30-T1 product information](https://www.lcsc.com/product-detail/C22468123.html) and [component datasheet](https://item.szlcsc.com/datasheet/STC3ME30-T1/24174643.html).

> [!IMPORTANT]
> A metal screwdriver can alter the oscillator frequency while it is inserted, even if its handle is insulated. Dot crawl may become almost invisible during adjustment and return when the screwdriver is removed. A likely explanation is parasitic capacitance introduced by the tool and the user's hand. Use a non-conductive tool and always judge the final picture with the tool removed.

### Dot crawl varies between CRTs

The best frequency adjustment is not necessarily the same on every CRT. Different Composite decoders, chassis designs and source timings can change the visibility of the same artifact. An adjustment that looks excellent on one CRT may need refinement on another.

Some viewers prefer slowly moving or nearly stationary dot crawl, while others find rapidly moving artifacts less noticeable. Neither approach necessarily removes the underlying luma/chroma interference. Prioritise stable colour and the least distracting appearance on the intended display, and check several games and resolutions before settling on a setting.

If the picture is already stable and clean, leave the trimmer alone. Frequency tuning is not a substitute for correct modeline timing or proper signal termination.

---

## Testing and Adjusting Image Quality

A few suitable test patterns and games make it easier to distinguish genuine improvements from changes in sharpness or colour lock.

| Test pattern or game | What to look for |
| --- | --- |
| White text on a black background | False colours around fine white details; useful for evaluating the Luma Trap |
| Fine vertical lines or alternating light/dark bands | Cross-colour, rainbow patterns and fine detail |
| Sonic the Hedgehog or Sonic the Hedgehog 2 waterfalls | Natural dithering blending and pseudo transparency |
| High-contrast coloured edges | Moving dot crawl and colour fringes |
| Colour bars (e.g. 240p Test Suite) | Stable colour reproduction and correct PAL/NTSC selection |

Start with a direct Composite connection. If possible, use the same CRT, source mode and scene when comparing S-Video, Composite or different tuning positions. A powered VGA splitter can help with comparisons between RGB and encoded outputs.

The goal is not to make Composite indistinguishable from RGB, but to retain the natural characteristics of Composite while reducing distracting artifacts.

---

## Optimizing Switchres Modelines

Switchres generates modelines appropriate to a selected monitor profile. When an RGB signal is fed into an analog colour encoder, the timing must also be suitable for the chosen PAL or NTSC standard.

The horizontal scanning frequency depends on the actual pixel clock and total pixels per line, including blanking. The active resolution alone does not determine whether a mode is suitable for colour encoding. This also applies to super resolutions.

- Start with the existing compatible monitor profile and a conventional mode appropriate to the selected colour standard.
- Check actual horizontal and vertical timing rather than relying only on the resolution label or nominal refresh rate.
- Establish stable colour before adjusting the encoder's frequency tuning.
- Check progressive/interlaced transitions and several games, particularly those using unusual arcade refresh rates.
- Do not force a CRT or encoder beyond its supported timing ranges in an attempt to reduce dot crawl.

Custom Switchres CRT ranges may help improve colour stability or the appearance of dot crawl in some configurations. No dedicated, validated CRT range for this encoder is currently provided here. Such profiles should only be published after testing across representative modes and CRTs.

---

## Resolution Switching and Latency

The encoder processes the incoming analog video without digital frame buffering, scaling or deinterlacing. This makes it suitable for Batocera's native-resolution approach and Switchres, including progressive and interlaced SD modes within the timing limits of the selected colour standard.

The encoder does not automatically change its physical PAL/NTSC selection when the source changes modes. The CRT may also need time to lock to the new signal. Compatibility with unusual arcade refresh rates and super resolutions depends on the complete video chain.


---

## Using the Encoder with Analog RF

The Composite output can also be connected to a conventional wired analog RF modulator or compatible wireless analog RF transmitter. This is particularly useful for older CRT televisions with only an analog antenna input.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV100%20Transmitter-Gun.Smoke-NES.jpg" alt="Gun.Smoke on NES displayed on a CRT through the njz3 AD723 encoder and TV100 wireless analog RF transmitter" width="600" />
  <br/><b>Gun.Smoke (NES) running on Batocera through wireless analog RF</b>
  <br/>Native analog RGB → njz3 AD723 encoder → TV100 wireless RF transmitter → CRT television
</p>

The photograph shows the CRT receiving RF, rather than a direct RGB, S-Video or Composite connection. The quality of the original Composite signal is an important part of the result, along with the transmitter, reception conditions and television tuner.

Wireless RF is optional. A compatible wired RF modulator is also suitable for RF-only televisions. Follow applicable local regulations when using wireless RF equipment.

See [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF) for more information.

---

## Enclosure and Production

<table>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Production-Batch.jpg" alt="Batch of assembled njz3 encoder boards" width="420" /><br/><b>Assembled encoder boards</b></td>
<td align="center"><img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-Enclosure-Render.png" alt="3D enclosure design render" width="420" /><br/><b>Enclosure design render</b></td>
</tr>
</table>

The enclosure design is intended to protect the PCB during regular use. The image is a design render, not a photograph of a finished retail unit.

### 3D-printable enclosure

The enclosure-compatible PCB design includes two M3 mounting holes. Two M3 screws are installed from the underside into the plastic of the top case. The case provides access to the VGA input, S-Video and Composite outputs and side-mounted USB-C power connector.

The developer has prepared 3D-printable enclosure files for the VGA-to-S-Video/CVBS encoder. Confirm that the enclosure matches your PCB revision before printing, and use appropriate screw lengths to avoid damaging the PCB or case.

**STL downloads:** Coming soon. The encoder enclosure files will be made available here once they have been prepared for publication.

---

## Troubleshooting

| Symptom | Things to check |
| --- | --- |
| No picture | 5 V power, CRT input, native 15 kHz output, cable and sync configuration; if using VideoAmp, check the enabled frequency filter and selected range |
| Encoder does not power on through VGA | Check that the source provides suitable 5 V, the VGA connection carries pin 9, and `JVGA_VCC` is closed; if using VideoAmp, connect to its VGA pass-through port |
| Unstable colour or no output with Cable Matters / biaze | Use the encoder's own 5 V USB-C supply with `JVGA_VCC` open, or a correctly powered VideoAmp VGA pass-through connection |
| Image becomes dim or unstable with SCART and VGA pass-through connected | On regular VideoAmp V5.2, disconnect SCART OUT; use the Pro model for simultaneous output |
| Black-and-white picture | PAL/NTSC mismatch, incorrect HSync timing, CRT colour support or oscillator tuning |
| Rolling or unstable picture | Source modeline, sync format, polarity and colour standard |
| Dim or excessively bright image | RGB termination, incorrect levels or passive splitting |
| Dot crawl or rainbow patterns | Composite decoder, Luma Trap, source timing and frequency tuning |
| S-Video is monochrome | Enable S-Video mode on the CRT, check Y/C wiring, missing chroma or unsupported input |
| Composite is blurry after using S-Video | Disable the TV's S-Video mode and select the correct Composite input |
| Dot crawl returns when the tuning tool is removed | Use a non-conductive tuning tool; check the picture with the tool removed |
| PAL has colour bands or unstable colour | Check HSync timing, PAL selection and colour lock using a conventional compatible PAL mode |
| Temporary loss of picture when switching modes | CRT sync/colour lock, timing compatibility and selected standard |
| No sound | Connect PC audio separately; the AD723 encoder carries video only |
| Audio hum or interference | Check audio wiring, shielding and grounding; try ferrite cores for EMI/RFI, and suitable isolation for confirmed ground loops |

If using an RF transmitter, try a direct S-Video or Composite connection first to isolate encoder issues from RF reception problems.

### S-Video through SCART

Some European CRT televisions support S-Video only on a specific SCART input (often AV2). A SCART adapter with an S-Video socket does not guarantee that the television supports Y/C on that input.

Check the television's input settings or AV menu and select S-Video when using Y/C. If a Composite connection is selected instead, disable S-Video mode so the TV decodes the incoming signal correctly. An incorrect input mode can produce a monochrome S-Video image or a degraded Composite image even when the encoder and cable are working correctly.

Some television-specific SCART adapters or input-detection arrangements may require additional configuration. Consult the television's documentation before attempting workarounds.

---

## Availability and Ordering

The encoder is produced in small batches by njz3.

**Price for EU customers:** €30

### How to Order

Contact njz3 directly through either of the following:

- **Discord:** `njz3` (Private Message)
- **Email:** `videoamp dot info at gmail.com`

Please contact njz3 to confirm current stock, shipping costs and ordering arrangements.

Pricing outside the EU may be higher due to international shipping, customs duties and import fees.

---

## Related Wiki Pages and Technical References

- [Batocera CRT Script Wiki]()
- [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3))
- [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
- [Glossary: CRT Signals & Hardware Explained](Glossary:-CRT-Signals-&-Hardware-Explained)
- [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)
- [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)
- [Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF)
- [Pseudo Transparency (Composite Blending) Shader](Pseudo-Transparency-(Composite-Blending)-Shader)
- [Analog Devices AD723 product information](https://www.analog.com/en/products/ad723.html)
- [Analog Devices AD723 datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/ad723.pdf)

Special thanks to njz3 for developing the encoder and implementing the improvements requested for PC-based CRT gaming.

**No CRT Left Behind.**

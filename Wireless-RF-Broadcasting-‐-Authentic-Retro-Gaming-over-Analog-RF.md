# Wireless RF Broadcasting - Authentic Retro Gaming over Analog RF

Retro gaming isn't always about achieving the sharpest picture or the cleanest possible video signal. Sometimes it's about recreating the experience we remember.

Wireless analog RF broadcasting offers a unique way to experience Batocera on CRT televisions, whether out of necessity, nostalgia, curiosity or simply for the joy of experimenting with vintage technology.

From antenna-only portable televisions to high-end RGB SCART and Component-equipped CRTs with analog RF tuners, wireless RF broadcasting provides another way to enjoy authentic retro gaming with its characteristic analog imperfections.

Both the TV100 and TV-TX200 work with Batocera CRT setups using a compatible Composite video signal.

---

<details>
<summary>📚 Table of Contents (click to expand)</summary>

- [Why Use Wireless RF?](#why-use-wireless-rf)
- [The Nostalgic RF Experience](#the-nostalgic-rf-experience)
- [Compatible CRT Televisions](#compatible-crt-televisions)
- [Wireless RF Transmitters](#wireless-rf-transmitters)
  - [TV100 - Compact Analog TV Transmitter](#tv100---compact-analog-tv-transmitter)
  - [TV-TX200 - VHF/UHF Analog TV Transmitter](#tv-tx200---vhfuhf-analog-tv-transmitter)
- [Real-world Example: Wireless Analog RF Image Quality](#real-world-example-wireless-analog-rf-image-quality)
- [Composite vs. HDMI Input](#composite-vs-hdmi-input)
- [240p, 480i and Resolution Switching](#240p-480i-and-resolution-switching)
- [Connecting Batocera to a Wireless RF Transmitter](#connecting-batocera-to-a-wireless-rf-transmitter)
  - [Recommended VGA to S-Video / Composite (CVBS) Encoder](#recommended-vga-to-s-video--composite-cvbs-encoder)
  - [Multiple Analog Video Connections from a Single Batocera PC](#multiple-analog-video-connections-from-a-single-batocera-pc)
- [PAL and NTSC Compatibility](#pal-and-ntsc-compatibility)
- [Broadcasting to Multiple CRT Televisions](#broadcasting-to-multiple-crt-televisions)
- [Limitations and Considerations](#limitations-and-considerations)
- [RF Broadcasting Regulations](#rf-broadcasting-regulations)
- [Product Links and Video References](#product-links-and-video-references)
- [Community Feedback](#community-feedback)
- [No CRT Left Behind](#no-crt-left-behind)

</details>

---

## Why Use Wireless RF?

Many older CRT televisions, particularly portable and early consumer models, were designed to receive analog television broadcasts through an antenna. Some do not even have an external RF input connector, let alone Composite, S-Video, Component or RGB SCART.

An analog RF transmitter takes a video signal, modulates it onto an analog television RF carrier and broadcasts it to a television's antenna. The CRT receives it much like an old analog television station. No separate wireless video receiver is required if the television already has a compatible analog tuner.

This opens up a number of interesting possibilities:

- Giving vintage antenna-only CRT televisions a new lease of life without modifying them.
- Playing games on portable black-and-white or colour CRT televisions.
- Recreating the RF experience of early home video game consoles.
- Deliberately using RF on a CRT that also supports RGB SCART, Component or S-Video, simply for the fun of it.
- Displaying the same Batocera game on several compatible CRTs at once, where permitted.
- Experimenting with vintage television technology and creating nostalgic retro gaming setups.

## The Nostalgic RF Experience

Although RGB SCART, Component and S-Video generally provide a cleaner picture, that does not necessarily make them the preferred connection for every situation.

Many of us grew up playing consoles through RF. The softer picture, colour bleeding, composite artifacts, occasional analog noise and the experience of tuning a television to a game channel are all part of that nostalgia.

Composite encoding can also blend some of the dithering patterns used by classic games for pseudo-transparency and additional shades of colour. RF adds another layer of analog modulation and demodulation, which can further change the appearance depending on the equipment and reception conditions.

Wireless RF is not intended to replace higher-quality connections. It is another way to enjoy the same games, even if your television already supports RGB SCART, Component or S-Video.

**Sometimes the imperfections are exactly what we are looking for.**

## Compatible CRT Televisions

| CRT television or monitor type | Wireless analog RF compatibility |
| --- | --- |
| Portable CRT with built-in antenna and analog tuner | Yes, if the broadcast standard and frequency are supported |
| Vintage CRT with external antenna or wired RF input | Yes, with a suitable receiving antenna and any necessary antenna adapter |
| Composite-equipped CRT television | Yes, if it also has a compatible analog RF tuner |
| S-Video-equipped CRT television | Yes, if it also has a compatible analog RF tuner |
| RGB SCART-equipped CRT television | Yes, if it also has a compatible analog RF tuner |
| Component-equipped CRT television | Yes, if it also has a compatible analog RF tuner |
| Professional video monitor (PVM/BVM) without a tuner | Requires an external compatible analog RF receiver/demodulator and a suitable video input |
| PC VGA CRT monitor without a tuner | Not directly compatible; additional reception and scan-rate conversion hardware may be required |
| Television with a digital-only tuner | Not directly compatible with analog RF |

Having a Composite video input does not by itself mean a television can receive wireless RF. An analog RF tuner is needed to demodulate the broadcast. Likewise, the presence of an antenna socket does not guarantee analog tuner support.

---

## Wireless RF Transmitters

Bob from RetroRGB tested two readily identifiable analog television transmitters with both Composite (AV) and HDMI inputs. The key finding was that their Composite input paths behaved very differently from their HDMI input paths.

### TV100 - Compact Analog TV Transmitter

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV100%20Transmitter.JPG" alt="TV100 compact analog TV transmitter with antenna and USB power cable" width="500">

The TV100 is a compact analog RF transmitter with an exposed-board design, an antenna connector, a small display, HDMI and switchable AV connections.

**Features and observations:**

- Composite (CVBS) video and analog audio input when configured for AV input.
- HDMI input with a separate processing path.
- Selectable analog television transmission settings.
- USB power connection, as shown in the product image.
- Correct 240p and 480i operation through Composite in RetroRGB's testing.
- No measurable added latency or visible dropout when switching between the two tested video modes.
- Quicker signal acquisition and more stable reception than the original TV-TX200 sample, which Bob subsequently confirmed was defective.
- Bob still recommends the smaller transmitter for general use after testing a second TV-TX200.

For the Composite input path, Bob disconnected the HDMI source and moved both AV signal-selection switches to their input positions. Check the markings and instructions for your particular hardware revision.

> [!IMPORTANT]
> Bob also observed that connecting a display to the TV100's Composite output made the image dim while RF transmission was active. He suspected that the internal and external video loads were affecting the signal. The cause was not independently confirmed. Do not rely on the AV output as a buffered video splitter; use a proper video distribution amplifier if you need to feed both a transmitter and a wired display.

[TV100 Composite input test - 01:36](https://youtu.be/cx544qSMpB4?t=96)

### TV-TX200 - VHF/UHF Analog TV Transmitter

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV-TX200%20VHF-UHF%20Analog%20TV%20Transmitter.JPG" alt="TV-TX200 analog television transmitter and supplied accessories" width="500">

The TV-TX200 is a larger transmitter with a metal enclosure and front-panel controls for selecting input and transmission settings. Its front panel is marked **1-4 W**, an advertised power range rather than an independently verified measurement.

**Front panel**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV-TX200%20VHF-UHF%20Analog%20TV%20Transmitter-Front.JPG" alt="TV-TX200 front panel with display, input selector and power adjustment controls" width="500">

**Rear panel**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV-TX200%20VHF-UHF%20Analog%20TV%20Transmitter-Back.JPG" alt="TV-TX200 rear panel with AV, HDMI, DC power and TX-ANT connections" width="500">

The rear panel has yellow Composite video input (AV), red and white audio inputs (R/L), HDMI input, a separate AVOUT jack, a DC power connector and a transmitting antenna connector (TX-ANT).

For Batocera CRT setups, select AV input mode using the front-panel HDMI/AV button. The LEDs indicate the active input.

#### Original review - defective sample

During the original review, Bob encountered several issues with his TV-TX200 sample:

| Observation | Original video |
| --- | --- |
| Slower picture acquisition than the TV100, followed by intermittent signal loss | [03:16](https://youtu.be/cx544qSMpB4?t=196) |
| Reception appeared to improve after a warm-up period | [03:24](https://youtu.be/cx544qSMpB4?t=204) |
| Touching the metal enclosure could introduce or remove interference | [03:35](https://youtu.be/cx544qSMpB4?t=215) |
| Changing the displayed power setting did not visibly improve reception | [03:45](https://youtu.be/cx544qSMpB4?t=225) |
| Visual inspection found no obvious physical damage or loose connection | [04:05](https://youtu.be/cx544qSMpB4?t=245) |
| Reception appeared more stable with the enclosure removed | [04:18](https://youtu.be/cx544qSMpB4?t=258) |
| The internal heatsink became very hot | [04:28](https://youtu.be/cx544qSMpB4?t=268) |

> [!NOTE]
> These observations relate to the first unit, which Bob subsequently confirmed was defective. A possible grounding issue was suggested in the original review, but the underlying cause has not been established from the sources reviewed. Neither the RF output power nor the effectiveness of its adjustment controls was verified by RF measurements in that review.
>
> Do not treat removing the enclosure as a recommended fix. If a transmitter is unstable, overheats or appears defective, discontinue use and contact the seller or a qualified technician. Keep the enclosure in place during normal use and follow the manufacturer's power, antenna and ventilation requirements.

Despite these concerns, the TV-TX200 correctly handled both 240p and 480i through its Composite input and produced the same zero-millisecond latency readings as the TV100 when reception was stable.

#### Follow-up testing - December 30, 2025

[![RetroRGB - TV-TX200 - Wireless RF Transmitter Testing](https://img.youtube.com/vi/KeRhAmKWdQA/hqdefault.jpg)](https://www.youtube.com/watch?v=KeRhAmKWdQA)

In the published description of his [follow-up video](https://www.youtube.com/watch?v=KeRhAmKWdQA), Bob reports that he tested a second TV-TX200 and confirmed that the original unit was defective. He continues to favour the smaller transmitter for general use, while noting that the larger transmitter may be useful where a longer range is needed and legally permitted.

The original problems should therefore be understood as observations from a defective sample, not established characteristics of every TV-TX200. The detailed follow-up measurements, exact operating range, effectiveness of the power controls and cause of the original fault have not yet been verified for this page.

#### Independent community experiences

Reports from CRT enthusiasts provide additional context, although they are not controlled laboratory tests:

- [October 2025 - r/crt](https://www.reddit.com/r/crt/comments/1odudf1/): An owner reported good reception on a small black-and-white CRT and noticeable heat during operation.
- [June 2026 - r/crt](https://www.reddit.com/r/crt/comments/1uhchm5/): Owners described different reception experiences with the compact and larger transmitters, suggesting that real-world reception can vary substantially between setups.
- [July 2026 - r/crt](https://www.reddit.com/r/crt/comments/1v8hxy9/): An owner reported distorted audio after extended use. The cause was not established.

These are individual user experiences. They do not establish a guaranteed range, failure rate or regulatory compliance.

---

## Real-world Example: Wireless Analog RF Image Quality

RF is often associated with a blurry picture, noise, colour bleeding and interference. However, the quality of the original analog RGB signal, the Composite encoder, the RF transmitter and the television's tuner all contribute to the final picture, along with antenna placement and local interference.

With a properly implemented analog signal chain, wireless RF can produce a surprisingly clean and sharp picture.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/TV100%20Transmitter-Gun.Smoke-NES.jpg" alt="Gun.Smoke for NES running on a CRT television via the TV100 wireless analog RF transmitter" width="600" />
  <br/>
  <b>Gun.Smoke (NES) running on Batocera through wireless analog RF</b>
  <br/>
  Native analog RGB → njz3 AD723 Composite encoder → TV100 wireless RF transmitter → CRT television
</p>

The photograph above shows a real CRT receiving an analog RF broadcast through its built-in tuner, rather than a direct RGB, Component, S-Video or Composite connection. Batocera supplies the native 15 kHz analog RGB signal, which is encoded to Composite by the njz3 AD723-based encoder and then transmitted wirelessly by the TV100.

This demonstrates how good RF can look when the complete analog signal chain is properly implemented. The result will naturally vary with the equipment and reception conditions.

---

## Composite vs. HDMI Input

The most important consideration when using either transmitter for CRT gaming is **which input you use**.

| Feature | Composite (AV) input | HDMI input |
| --- | --- | --- |
| Video path | Behaves like direct analog RF modulation | Processes and scales digital video |
| Native 240p | Correctly preserved in the review | Not a suitable native 240p path |
| Native 480i | Correctly preserved in the review | Output is processed; higher latency reported with 480i input |
| Added latency | No measurable added latency in the review | Approximately 1-2 frames, varying with input mode; 480i can be worse |
| Input to use with Batocera CRT setups | Composite (AV) | Do not use |

The Composite results are consistent with an analog signal path that does not require frame buffering or scaling. The tests did not establish the complete internal circuit design.

At 60 Hz, one to two frames correspond to approximately 17-33 ms. The HDMI path can therefore introduce a noticeable delay compared with the Composite input.

> [!TIP]
> Always use the Composite (AV) input for Batocera CRT setups. Use native analog VGA or DVI-I output, or a supported DisplayPort-to-VGA DAC, followed by a suitable RGB-to-Composite encoder. For supported video outputs and adapters, see the [Digital to Analog (DAC)](Digital-to-Analog-%28DAC%29) Wiki page.

[RetroRGB HDMI latency comparison - 06:35](https://youtu.be/cx544qSMpB4?t=395)

## 240p, 480i and Resolution Switching

RetroRGB tested both transmitters using the 240p Test Suite and a Time Sleuth latency tester. The latency measurement used an HDMI-to-Component converter followed by the Component Y (luma/sync) output into the transmitter's Composite input, producing a monochrome test image.

Both transmitters showed zero added latency at the millisecond level and correctly displayed the tested progressive and interlaced signals. No visible switching delay or signal dropout was reported during the demonstrated 240p/480i transitions with stable reception.

This does not mean the entire Batocera system has zero input latency. Emulator, controller, rendering, GPU, encoder and television behaviour can all contribute to the end-to-end result. Nor does a zero-millisecond reading establish literally zero propagation or circuit delay.

[RetroRGB latency and resolution switching tests - 05:20](https://youtu.be/cx544qSMpB4?t=320)

| Video mode or feature | TV100 | TV-TX200 |
| --- | --- | --- |
| 240p (NTSC-family timing) | Demonstrated | Demonstrated |
| 480i (NTSC-family timing) | Demonstrated | Demonstrated |
| 240p ↔ 480i switching | Demonstrated | Demonstrated |
| No measurable added Composite latency | Demonstrated | Demonstrated |
| 288p (PAL-family timing) | Not covered in the original RetroRGB review | Not covered in the original RetroRGB review |
| 576i (PAL-family timing) | Not covered in the original RetroRGB review | Not covered in the original RetroRGB review |
| Batocera CRT compatibility (Composite input) | Supported | Supported |
| Maximum wireless range and actual RF output power | Not established | Not established |

The ability to switch between 240p and 480i is particularly useful for Batocera CRT Script users running RetroArch or GroovyMAME with Switchres, as games may switch between progressive and interlaced modes during play. The complete range of supported modelines will also depend on the Composite encoder and television.

---

## Connecting Batocera to a Wireless RF Transmitter

### Typical 15 kHz setup

For a standard-definition CRT setup, the PC must produce a suitable 15 kHz video mode before the signal reaches the Composite encoder. Use native analog VGA or DVI-I, or DisplayPort with a supported DP-to-VGA DAC. The transmitter is not a substitute for the Batocera CRT Script, Switchres or a proper analog video encoder.

```text
Batocera + Batocera CRT Script / Switchres
                    |
          GPU (CRT-compatible timings)
                    |
         Native VGA / DVI-I (analog)
         or DisplayPort + supported DP-to-VGA DAC
                    |
              15 kHz analog RGB
                    |
           RGB-to-Composite encoder
                    |
              Composite (CVBS)    Analog audio from PC
                    |                       |
                    +-----------+-----------+
                                |
                    Wireless RF transmitter
                         (AV input mode)
                                |
                     Analog RF transmission
                                |
                    CRT antenna + analog tuner
```

VGA carries video only and does not provide audio. Connect the Batocera PC's analog audio output separately to the transmitter's left and right (L/R) audio inputs, typically using a 3.5 mm stereo-to-dual-RCA cable. If necessary, use a compatible USB audio adapter and select the appropriate audio output in Batocera.

### Recommended VGA to S-Video / Composite (CVBS) Encoder

For the best possible picture quality through Composite or analog RF, the quality of the RGB-to-Composite encoder is particularly important.

An improved VGA to S-Video / Composite (CVBS) encoder based on the Analog Devices AD723 has been developed by njz3 with PC-based CRT gaming in mind. It accepts analog RGB through VGA (RGBHV or RGBS) and provides S-Video and Composite output.

Its key features include:

- RGBHV and RGBS input through VGA.
- S-Video and Composite (CVBS) output.
- Support for native 15 kHz progressive and interlaced video timings.
- Proper Luma Trap implementation for Composite video.
- Separate PAL and NTSC trimmer capacitors to fine-tune the colour subcarrier frequency and reduce visible dot crawl.
- Analog video encoding without digital scaling or frame buffering.

The Luma Trap reduces unwanted luminance energy around the colour subcarrier, helping to reduce interference between luma and chroma. The adjustable dot crawl reduction allows the Composite picture to be fine-tuned further.

**The njz3 AD723 encoder is the preferred recommendation for Batocera CRT setups requiring S-Video or Composite**, including direct Composite connections and RF modulation.

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Front.jpg" alt="njz3 AD723 VGA to S-Video and CVBS encoder" width="500" />
</p>

For full specifications, setup, PAL/NTSC timing requirements, frequency tuning, jumper configuration and availability, see:

➡️ [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)

The previously recommended Antonio Villena encoder is no longer recommended for new purchases due to recurring community reports of unreliable or defective units. See the [known reliability issues](Recommended-Adapters,-Sync-Solutions-%26-Transcoders#antonio-villena-vga-to-composite--s-video-no-longer-recommended) in the Recommended Adapters Wiki page for further context.

### Other RGB-to-Composite encoders

Other options already documented in the Batocera CRT Script Wiki include:

| Encoder | Input signal | Considerations |
| --- | --- | --- |
| linuxbot3000 RGB VGA to NTSC S-Video / Composite | Compatible VGA/RGB signals | CXA2075-based encoder; check supported sync format and NTSC timing |
| AxunWorks RGB to Composite & S-Video v2.0 | RGBS | Suitable for a compatible RGBS source; check supported colour standard |

See the existing [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders) Wiki page for more information.

A VideoAmp or VGA-to-SCART sync combiner can optionally be used before an encoder that requires RGBS. It does not itself encode Composite video. A passive VGA-to-RCA cable or a composite-sync signal alone is also not a Composite video encoder.

### If your CRT setup already provides Composite video

```text
Existing Batocera Composite video chain
                |
       Composite video + audio
                |
       Analog RF transmitter
                |
        CRT antenna + tuner
```

If your existing Batocera CRT setup already provides a compatible Composite signal through its analog video chain, connect that signal to the transmitter's AV input. There is no need to add another encoder.

### Multiple Analog Video Connections from a Single Batocera PC

A powered VGA distribution amplifier (active VGA splitter) can distribute the same native analog RGB signal to multiple devices simultaneously. This makes it possible to keep RGB SCART, Component (with a suitable transcoder), S-Video, Composite and RF connections available from a single Batocera PC.

```text
Batocera PC (native 15 kHz analog RGB)
                 |
        Powered VGA splitter
                 |
                 +--> RGB SCART (suitable sync solution)
                 |
                 +--> RGB-to-YPbPr transcoder --> Component
                 |
                 +--> njz3 AD723 encoder
                            |
                            +--> S-Video
                            |
                            +--> Composite (CVBS)
                                       |
                                       +--> Direct Composite input
                                       |
                                       +--> TV100 / TV-TX200 --> Wireless RF
                                       |
                                       +--> Wired RF modulator --> Wired RF
```

The branches illustrate possible connections, not a requirement to use all of them. If a Composite output needs to feed several devices at once, use a suitable 75-ohm video distribution amplifier rather than a passive splitter. Connect analog audio from the PC separately as required.

On a CRT with several compatible inputs, this setup allows switching between the different analog video connections without changing Batocera's video configuration, making it easy to compare the picture from the same game at the same resolution and refresh rate. Wireless RF is also useful for antenna-only televisions, while a conventional wired RF modulator remains an alternative for sets with a compatible RF input.

### Basic setup considerations

1. Confirm that the intended RF use is permitted in your location **before powering the transmitter for radiated operation**.
2. Identify the CRT's supported analog television system and the encoder's supported video timings and colour standard.
3. With the equipment powered off, connect Composite video and line-level audio to the transmitter's AV inputs. Follow its instructions for connecting a suitable antenna or specified RF load before power-up.
4. Select AV input mode and a locally authorised transmission configuration compatible with the television. Tune the TV using its analog tuner.
5. Verify picture, sound, colour, geometry and stable operation with a known-compatible source and test patterns before testing games or dynamic Switchres modes.

Do not connect the transmitter's transmitting antenna output directly to a TV's RF input, communal antenna network or cable-TV installation. The RF output level may be far too high for a tuner input. A purpose-built wired Composite-to-RF modulator is a better alternative for a direct cable connection.

## PAL and NTSC Compatibility

Analog television reception requires more than matching the picture resolution. The source's video timing and colour encoding must be compatible with the transmitter and television, and the RF channel plan and sound carrier standard must also match the tuner.

| Common system | Typical SD timing | Colour system | Typical vision-to-sound carrier spacing |
| --- | --- | --- | --- |
| NTSC-M | 240p / 480i, approximately 60 Hz | NTSC | 4.5 MHz |
| PAL-B/G | 288p / 576i, 50 Hz | PAL | 5.5 MHz |
| PAL-I | 288p / 576i, 50 Hz | PAL | 6.0 MHz |
| PAL-D/K | 288p / 576i, 50 Hz | PAL | 6.5 MHz |

These are examples of television standards, not a list of authorised transmission settings or confirmed transmitter capabilities. Other standards exist, and the precise frequency plan varies by region.

Bob demonstrated NTSC-family video and a 4.5 MHz sound carrier spacing. Product markings show selectable transmission settings, but that does not establish support for every combination of PAL/NTSC colour encoding, RF standard or non-standard arcade timing.

For European users, select a Composite encoder and analog television standard that match the intended 50 Hz or 60 Hz setup. Simply selecting PAL on a transmitter cannot be assumed to convert an NTSC Composite source into a proper PAL signal in the low-latency AV path.

## Broadcasting to Multiple CRT Televisions

One of the fun aspects of analog RF is that multiple compatible televisions can receive the same signal without a dedicated video cable running to each one.

```text
                           +--> Portable CRT
                           |
Composite --> RF transmitter +--> RGB SCART CRT (in RF mode)
                           |
                           +--> Component CRT (in RF mode)
```

Each television must have a compatible analog tuner, adequate reception and support for the transmitted video/audio system. All receive the same game and audio; this is not an independent multi-display or multiplayer output system.

Such operation must comply with local regulations. For a multi-CRT setup that does not rely on over-the-air broadcasting, consider a proper wired RF modulator and suitable 75-ohm distribution equipment instead.

---

## Limitations and Considerations

- **Picture quality:** RF is generally softer and more susceptible to noise than direct RGB, Component or S-Video. That can be desirable for nostalgia, but reception should remain stable enough for enjoyable play.
- **Black levels:** The original review raised the possibility of an NTSC 7.5 IRE setup mismatch causing crushed shadow detail. This was a caution, not a confirmed fault. Use a PLUGE/black-level test pattern to check the complete chain.
- **Video timing:** Compatibility with unusual arcade refresh rates, non-standard modelines and super-resolution modes depends on the complete video chain, including the Composite encoder and tuner.
- **Signal stability:** Reception depends on the complete setup and local interference. No guaranteed operating range has been established here.
- **Audio:** Ensure the sound carrier standard matches the TV. Left/right audio inputs do not necessarily imply that the broadcast preserves stereo sound.
- **Heat and hardware:** Follow the unit's instructions, provide ventilation and use the specified power supply. The first TV-TX200 sample (later confirmed defective) had a hot heatsink and intermittent reception; heat has also been reported independently by another owner.
- **No privacy:** Analog over-the-air transmissions are not encrypted. Other compatible receivers within range may pick up the same content.
- **Light guns:** RetroRGB subsequently demonstrated a light gun working with wireless RF. This is another interesting use case for CRT enthusiasts.

## RF Broadcasting Regulations

> [!CAUTION]
> Analog TV transmitters are radio transmitters. Being available for sale online, operating indoors, selecting a seemingly unused channel or having a low power setting does not automatically make their use legal.
>
> The TV-TX200 is marked 1-4 W, and neither its actual radiated power nor its emissions compliance has been established in the original review. A transmitter can interfere with licensed services even if no local analog television channels are visible on a CRT.
>
> Check the applicable frequency authorisation, permitted radiated power, equipment conformity and other technical conditions with your national communications regulator before transmitting. If you cannot establish that your intended use is authorised, do not broadcast over the air. Use a compliant wired RF modulator instead, or consult a qualified RF technician about a properly shielded test setup.

For example, in Norway, Nkom explains that radio frequency use requires an applicable general or individual authorisation. See [Nkom - Permission to use frequencies](https://nkom.no/frekvenser-og-elektronisk-utstyr/tillatelse-til-a-bruke-frekvenser) and [Nkom - Frequency authorisations](https://nkom.no/frekvenser-og-elektronisk-utstyr/tillatelse-til-a-bruke-frekvenser/frekvenstillatelser).

No particular VHF/UHF channel or power setting is recommended on this page for over-the-air use.

---

## Product Links and Video References

### Where to Find the Transmitters

These generic transmitters may be found on online marketplaces such as **AliExpress, eBay and Amazon**. They are often sold under different seller names, with varying hardware revisions, antenna bundles and power supplies.

Use the model names below to search rather than relying on a particular seller's listing or a shortened product link.

| Model / search term | Amazon | eBay |
| --- | --- | --- |
| TV100 Transmitter | [Search Amazon](https://www.amazon.com/s?k=TV100+Transmitter) | [Search eBay](https://www.ebay.com/sch/i.html?_nkw=TV100+Transmitter) |
| TV-TX200 | [Search Amazon](https://www.amazon.com/s?k=TV-TX200) | [Search eBay](https://www.ebay.com/sch/i.html?_nkw=TV-TX200) |

On [AliExpress](https://www.aliexpress.com/), search for **TV100 Transmitter** or **TV-TX200 Analog TV Transmitter**.

These are general, non-affiliate marketplace links, not endorsements of particular sellers or guarantees of availability. Compare product images, input connections, supported analog TV standards and hardware revisions before ordering. Check equipment conformity and local RF authorisation requirements before purchasing for over-the-air use.

### RetroRGB - Original review

[![RetroRGB - ZERO LAG, Wireless Composite Video](https://img.youtube.com/vi/cx544qSMpB4/hqdefault.jpg)](https://www.youtube.com/watch?v=cx544qSMpB4)

**[ZERO LAG, Wireless Composite Video](https://www.youtube.com/watch?v=cx544qSMpB4)**

- [01:36 - TV100 Composite input testing](https://youtu.be/cx544qSMpB4?t=96)
- [02:30 - TV-TX200 overview and reliability testing](https://youtu.be/cx544qSMpB4?t=150)
- [05:20 - Latency testing and 240p/480i switching](https://youtu.be/cx544qSMpB4?t=320)
- [06:35 - HDMI input latency testing](https://youtu.be/cx544qSMpB4?t=395)

Additional references:

- [RetroRGB - ZERO LAG, Wireless Composite Video (article)](https://retrorgb.com/zero-lag-wireless-composite-video.html), including model-specific purchase links and a light gun demonstration.
- [RetroRGB - TV-TX200 - Wireless RF Transmitter Testing (follow-up video)](https://www.youtube.com/watch?v=KeRhAmKWdQA). Published December 30, 2025; the video description confirms the first TV-TX200 sample was defective. The full video transcript and comments have not yet been reviewed.
- [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29).
- [Batocera CRT Script Wiki - Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders).
- [Batocera CRT Script Wiki](Home).

Special thanks to Bob from RetroRGB for demonstrating and testing these devices, especially the difference between their analog Composite and HDMI input paths.

## Community Feedback

If you use either model, feel free to share your experiences, favourite CRT setups and any useful tips with the community.

When sharing technical findings, including the transmitter model/revision, Batocera version, GPU, DAC (if used), encoder, CRT model and video mode can help other enthusiasts reproduce your setup.

Community feedback can be shared through the [Batocera CRT Script project](https://github.com/ZFEbHVUE/Batocera-CRT-Script) and its community channels.

---

## No CRT Left Behind

While RGB, Component and S-Video generally provide a cleaner picture, many older CRT televisions offer only Composite or an analog RF antenna input. These televisions can still be used for authentic retro gaming without replacing or modifying them, provided the complete signal chain is compatible.

By combining Batocera's native CRT output with a properly designed analog encoder and, where needed, a compatible wired RF modulator or authorised wireless RF transmitter, even RF-only televisions can be brought back into use.

Whether using RGB, Component, S-Video, Composite, wired RF or wireless RF, the objective remains the same:

**Native CRT resolutions, authentic analog video and no CRT left behind.**

**Retro gaming doesn't always have to be about achieving the best possible picture quality. Sometimes it's simply about recreating the experience, experimenting with old technology and having fun.**

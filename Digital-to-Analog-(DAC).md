# DisplayPort to VGA DACs

A DAC turns **DisplayPort** into the analog **VGA** signal a CRT needs. You only need one if your graphics card has no VGA or DVI-I. It does not scale or convert: the card and the CRT Script create the CRT signal.

For **AMD** cards and APUs only. **DACs do not work for CRT on [NVIDIA](Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver))**, and HDMI adapters are [not supported](Why-HDMI-Is-Not-Used-for-CRT-Output).

## Which one to buy

| | DAC | Chip | Powers VGA pin 9? |
|---|---|---|---|
| ⭐ **Preferred** | **[njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)** (€20 for EU customers) | RTD2166-CG | Yes, 5 V (with its USB power) |
| ✅ | CableDeconn, **without audio, not the 4K one** | RTD2166/2168 | Yes, about 5 V |
| ✅ | Cable Matters 102026 | RTD2166/2168 | No, about 3.2 V |
| ✅ | biaze ZH277 | RTD2166 | No, about 3.19 V |

**Pin 9 only matters if the next device takes its power from the VGA plug**, such as some encoders and SCART adapters. If yours does, read [VGA Pin 9 Power](VGA-Pin-9-Power-for-DACs) before you buy.

Switching resolution through a DAC can be a little slower than a real VGA or DVI-I port. Commercial DACs can change inside without changing their name.

## Do not buy

| | Why |
|---|---|
| ❌ CableDeconn with 3.5 mm audio output | Not recommended for CRT output |
| ❌ CableDeconn 4K | Different chip, cannot output low resolutions such as 240p |
| ❌ Passive DisplayPort to VGA cables | An active DAC is required |

<details>
<summary><strong>Photos</strong></summary>

**njz3 DP2VGA (preferred)**

<p align="center">
  <img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-DP2VGA-PCB-Front.jpg" width="600" alt="njz3 DP2VGA RTD2166-CG adapter PCB"/>
  <br/><b>njz3 DP2VGA - DisplayPort to VGA DAC</b>
</p>

**CableDeconn (the supported one)**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga.jpg" width="200"/>
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/cabledeconn_dp_to_vga_closeup.jpg" width="400"/>

**Cable Matters 102026**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_DAC.jpg" width="200" alt="Cable Matters DAC"/>
<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga.jpg" width="200" alt="Cable Matters DP to VGA"/>
<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/Cable_Matters_dp_to_vga_closeup.jpg" width="400" alt="Cable Matters DP to VGA closeup"/>

**biaze ZH277**

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_1.jpg" width="200" alt="biaze ZH277 DAC"/>
<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_2.jpg" width="200" alt="biaze ZH277 DP to VGA"/>
<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/biaze_Realtek_RTD2166_DAC_3.jpg" width="400" alt="biaze ZH277 PCB closeup"/>

**Do not buy: CableDeconn with audio**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_audio_out.png" width="200"/>

**Do not buy: CableDeconn 4K**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn_4K.png" width="200"/>

</details>

<details>
<summary><strong>Loose VGA plug on a CableDeconn? How to fix it</strong></summary>

Some CableDeconn DACs have a loose VGA port. To secure the connection, you'll need:

- **VGA Gender Changer (Male to Female)**  
  ![DB9/DB15 MINI Gender](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DB9_DB15_MINI_Gender.png)

- **4-40 Hex Screws (10mm or 12mm)**  
  ![4-40 Hex Screw](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/4-40_Hex_Screw.png)

> 🔧 **Recommendation**: Use 10mm screws to avoid bottoming out the threads.  
> 12mm is the absolute maximum.

![DP2VGA with DB9/DB15 MINI Gender Changer](https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/DP2VGA_DB9_DB15_MINI.png)

</details>

## Related pages

- [njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)
- [VGA Pin 9 Power](VGA-Pin-9-Power-for-DACs)
- [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders): for SCART, Component, S-Video and Composite
- [Supported AMD Graphics Cards and APUs](Supported-AMD-dGPUs-&-APUs)
- [RTD2166 chip datasheet](https://www.scribd.com/document/781491176/Realtek-Semicon-RTD2166-CG-C2891522)
- [Quick Start](Home)

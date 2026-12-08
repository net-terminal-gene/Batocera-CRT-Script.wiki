# Supported NVIDIA Cards

Only **Maxwell** cards work (GTX 750 to GTX 980 Ti and related), and only with the **NVIDIA proprietary driver**. AMD is the better choice: see [Supported AMD Graphics Cards and APUs](Supported-AMD-dGPUs-&-APUs).

| Symbol | Meaning |
|---|---|
| ✅ | Works, or expected to |
| ⚠️ | Depends on the exact board or laptop: check it has the port |
| ❌ | Not supported |

You need **VGA** or **DVI-I** on the card. DVI-I takes a simple adapter to VGA. DVI-D looks similar but is digital only. **DisplayPort adapters do not work for CRT on NVIDIA**, and [neither does HDMI](Why-HDMI-Is-Not-Used-for-CRT-Output).

---

## Desktop cards

| | Cards | Outputs |
|---|---|---|
| ✅ | GTX 970, 980, 980 Ti, TITAN X | DVI-I, HDMI, DP |
| ✅ | GTX 950, 960 | DVI-I, HDMI, DP |
| ✅ | GTX 750, 750 Ti | DVI-I, HDMI, VGA |
| ✅ | GTX 745 (OEM) | DVI-I, HDMI, VGA |
| ✅ | GTX 760 Ti (OEM) | DVI-I, HDMI |
| ✅ | Quadro K620, K2200 | DVI-I, DP |
| ✅ | Quadro K2200D | DVI-I, DVI-D |
| ⚠️ | GTX 750 Ti Black Edition | DVI-I, HDMI (check the board revision) |
| ⚠️ | GTX 950 Low Power, 950 OEM, 960 OEM | Varies: look for DVI-I or VGA |
| ⚠️ | Quadro M3000 SE | Varies |
| ❌ | Quadro M2000, M4000, M5000, M6000, M6000 24 GB | DisplayPort only |
| ❌ | Quadro K1200, NVS 810, Tesla M10, Tesla M40, GRID M3-3020, GRID M10-8Q, GRID M40 | No analog output |

Smaller and single-slot versions of some GTX cards have DVI-D only, so look at the card before you buy.

---

## Laptops

A laptop card only works if the **laptop itself** has a VGA or DVI-I port, and results vary.

| | Cards |
|---|---|
| ⚠️ | GTX 860M, 870M, 880M, 950A, 960A, 965M, 970M, 980M, 980MX, 980 Mobile |
| ⚠️ | Quadro K620M, K2200M, M500M, M600M, M1000M, M2000M, M3000M, M4000M, M5000M, M5500 |
| ❌ | Quadro M2200 Mobile |

---

## Other NVIDIA generations

| | Cards |
|---|---|
| ❌ | Pascal (GTX 10 series), Turing (GTX 16 and RTX 20 series), Ampere (RTX 30 series) and newer |
| ❌ | Kepler and older (GTX 600 and most of the 700 series): results are inconsistent, so avoid them |

---

## Good to know

- When the script asks for the driver, pick **Nvidia_Drivers**, then **true**. **NOUVEAU**, the open driver, does not work for 15 kHz.
- On a consumer CRT, start with the **`arcade_15`** or **`generic_15`** monitor profile.
- NVIDIA support for these older cards can be dropped at any time. They are a fine choice if you already own one.

## Related pages

- [Supported AMD Graphics Cards and APUs](Supported-AMD-dGPUs-&-APUs)
- [What Each Script Step Means](How-to-CRT-Script-Configuration)
- [Quick Start](Home)

# Supported AMD Graphics Cards and APUs

Find your card or chip in the tables. AMD is the recommended choice for CRT.

| Symbol | Meaning |
|---|---|
| ✅ | Supported |
| 🔁 | Works only with the older `radeon` driver |
| ⚠️ | Not confirmed yet |
| ❌ | Not supported |

You also need an output that can drive a CRT: **VGA**, **DVI-I**, or **DisplayPort** with a DAC. The preferred DAC is the **[njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)**; [other supported DACs](Digital-to-Analog-(DAC)). [Not HDMI](Why-HDMI-Is-Not-Used-for-CRT-Output).

---

## Graphics cards

| | Family | Cards |
|---|---|---|
| ✅ | RDNA 4 (expected, Batocera v44 and newer) | RX 9060, 9060 XT, 9070 GRE, 9070, 9070 XT |
| ✅ | RDNA 3 | RX 7600, 7700 XT, 7800 XT, 7900 XT, 7900 XTX |
| ✅ | RDNA 2 | RX 6400, 6500 XT, 6600, 6600 XT, 6650 XT, 6700, 6700 XT, 6750 XT, 6800, 6800 XT, 6900 XT |
| ✅ | RDNA 1 | RX 5300, 5300 XT, 5500, 5500 XT, 5600 XT, 5700, 5700 XT |
| ✅ | Vega | RX Vega 56, Vega 64, Radeon VII |
| ⚠️ | Polaris (31 kHz is generally fine, 15 kHz reports are mixed) | RX 460, 470, 480, 540, 540X, 550, 550X, 560, 570, 580, 590, Radeon 520, 530, 535 (Polaris versions) |
| ✅ | Volcanic Islands | R9 285, R9 380, R9 380X, R9 Fury, Fury X, Nano, Pro Duo (2016) |
| 🔁 | Sea Islands ([why, and how to switch](Sea-Islands-(GCN-2.x---DCE-8.x):-Interlace-Unsupported-on-%60amdgpu%60-%E2%80%94-Use-%60radeon%60)) | HD 7790, HD 8770 OEM, R7 260, R7 260X, R7 360, R9 360 OEM, R9 290, R9 290X, R9 295X2, R9 390, R9 390X |
| ✅ | Southern Islands | HD 7730, 7750, 7770, 7850, 7870, 7950, 7970, 7990, R7 240, 250, 250X, 265, 340, 350, 350X, 370, 430, 435, 450, R9 270, 270X, 280, 280X, 370, 370X, R5 240, 340, 430, 435, Radeon 520 (Oland) |
| ✅ | Older Radeon (uses `radeon`, no Vulkan) | HD 5000 and 6000 series, such as HD 5450 and HD 6450 |

<details>
<summary><strong>Workstation, server, mobile and embedded cards</strong></summary>

| | Family | Cards |
|---|---|---|
| ✅ | RDNA 3 | Radeon Pro W7500, W7600, W7800, W7900 |
| ✅ | RDNA 2 | Radeon Pro W6400, W6600, W6800, V620, Apple Radeon Pro W6900X Duo |
| ✅ | RDNA 1 | Radeon Pro V3400, W5500, W5700, Apple Radeon Pro W5700X |
| ✅ | Vega | Vega Frontier Edition, Radeon Pro WX 8200, WX 9100, V340, Vega Mobile GL and XT |
| ⚠️ | Polaris | Radeon Pro WX 3100, 3200, 4100, 5100, 7100, Embedded E9170, E9174, E9260, E9550, E9560 |
| ✅ | Volcanic Islands | FirePro W7100, S7100X, S7150, S7150 X2, Embedded E8950 |
| 🔁 | Sea Islands | FirePro W5100, W8100, W9100, S9100, S9150, S9170 |
| ✅ | Southern Islands | FirePro D300, D500, D700, W600, W5000, W7000, W8000, W9000, S4000X, S7000, S9000, S10000, Embedded E8860 |

</details>

---

## Handhelds

All use USB-C: see [Handheld & Portable Device Support](Handheld-&-Portable-Device-Support) for the adapters.

| | Device |
|---|---|
| ✅ | Steam Deck LCD and OLED |
| ✅ | ASUS ROG Ally and Ally X |
| ✅ | ASUS ROG Xbox Ally X (Ryzen AI Z2 Extreme) |
| ✅ | Lenovo Legion Go, and Legion Go S with Z1 Extreme |
| ✅ | MSI Claw A8 (Ryzen Z2 Extreme) |
| ⚠️ | ASUS ROG Xbox Ally (Ryzen Z2 A) |
| ⚠️ | Lenovo Legion Go S with Ryzen Z2 Go |

The Steam Deck is confirmed on real hardware. The other ✅ handhelds are supported because their chip family is.

---

## APUs (processors with built-in graphics)

| | Family | Processors |
|---|---|---|
| ✅ | Strix Point (Ryzen AI 300 series) | Ryzen AI 7 360, AI 9 365, AI 9 HX 370 |
| ✅ | Phoenix and Hawk Point (7040 and 8040 series, Radeon 760M and 780M) | Ryzen 5 7540U, 7640U, 8540U, Ryzen 7 7840U, 7840H, 7840HS, 8640U, 8845HS, Ryzen 9 7940H, 7940HS, 8945HS, Z1, Z1 Extreme, PRO 7540U, 7640U, 7840U, 8640U, 8845HS |
| ✅ | Cezanne (5000 series) | Ryzen 3 5300G, 5300GE, 5350G, 5350GE, 5400U, Ryzen 5 5600G, 5600GE, 5650G, 5650GE, 5600U, 5600H, 5625U, Ryzen 7 5700G, 5700GE, 5750G, 5750GE, 5800U, 5800H, 5825U, Ryzen 9 5900HX, 5980HX, 5980HS, 5980U, PRO 5650U, 5850U |
| ✅ | Lucienne (5000U series) | Ryzen 3 5300U, Ryzen 5 5500U, Ryzen 7 5700U, PRO 5340U, 5540U, 5740U |
| ✅ | Renoir (4000 series) | Ryzen 3 4300G, 4300GE, 4350G, 4350GE, 4300U, Ryzen 5 4600G, 4600GE, 4650G, 4650GE, 4400H, 4500U, 4600U, 4600H, Ryzen 7 4700G, 4700GE, 4750G, 4750GE, 4700U, 4800U, 4800H, 4800HS, Ryzen 9 4900H, 4900HS |
| ✅ | Picasso | Ryzen 3 3200G, 3200GE, 3200U, 3300U, Ryzen 5 3400G, 3400GE, 3500U, 3550H, Ryzen 7 3700U, 3750H, PRO 3300U, 3500U, 3700U, Athlon 3000G, 300U, Gold 3150G, 3150GE, Silver 3050GE |
| ✅ | Raven Ridge | Ryzen 3 2200G, 2200GE, 2200U, 2300U, Ryzen 5 2400G, 2400GE, 2500U, 2600U, Ryzen 7 2700U, 2800H, PRO 2300U, 2500U, 2700U, Athlon 200GE, 220GE, 240GE, Embedded V1202B, V1605B |
| ✅ | Carrizo, Stoney, Wani | A12-9800, 9800E, 9700P, 9730P, PRO A12-9800B, A10-9700, 9700E, 9600P, 9630P, PRO A10-9700B, A9-9410, 9430, A8-9600, A6-9210, 9400, 9500, 9500E, 9550, FX-9800P, 9830P, A4-9120, 9125, E2-9000 |
| ⚠️ | Not confirmed | Bristol Ridge, Mendocino, Rembrandt (Steam Deck's Van Gogh is ✅, other Van Gogh devices are not confirmed) |
| ❌ | Not supported | Llano, Trinity, Richland, Kabini, Temash, Kaveri, Godavari, Mullins, Beema, Carrizo-L |

---

Keep your CRT off during boot: a supported card does not make every signal safe. See [CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety).

## Related pages

- [AMD CRT Technical Notes](AMD-CRT-Technical-Notes): how support is judged, Polaris testing, how to report a result
- [Supported NVIDIA Maxwell Cards](Supported-NVIDIA-Maxwell-Cards-(Proprietary-Driver))
- [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- [Quick Start](Home)

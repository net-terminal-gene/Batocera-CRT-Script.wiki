# Handheld & Portable Devices

Steam Deck, ASUS ROG Ally and other handhelds can drive a CRT through their **USB-C** port, if it supports **DisplayPort Alt Mode**. Check your device: [supported handhelds](Supported-AMD-dGPUs-&-APUs#handhelds).

## What you need, in this order

```
Handheld USB-C
  → 1. USB-C to DisplayPort adapter
  → 2. DisplayPort to VGA DAC
  → 3. Your CRT's cable or adapter
  → CRT
```

> [!IMPORTANT]
> A single USB-C to VGA adapter will **not** work. You need steps 1 and 2 as separate devices.

## 1. USB-C to DisplayPort adapter

Every adapter we recommend **charges the handheld while you play**.

| | Adapter | Extra ports |
|---|---|---|
| ✅ | [StarTech CDP2DP14UCPB](https://www.amazon.com/dp/B084DW7MJ2) | None (use Bluetooth and Wi-Fi) |
| ✅ | [BolAAzuL Multiport Dock](https://www.amazon.com/dp/B0DK11DPCH) | USB 2.0 |
| ✅ | [Cable Matters USB-C Multiport](https://www.amazon.com/dp/B06Y5N3YCD) | 2× USB 2.0, Ethernet |
| ✅ | [Cable Matters 8-in-1 Dock](https://www.amazon.com/dp/B0BNW5GT6K) | USB, Ethernet, SD cards |
| ❌ | Docks with two video outputs, such as the [Steam Deck Dock](https://store.steampowered.com/steamdeckdock) or [M.2 Steam Deck Dock](https://www.amazon.com/dp/B0C2342FBB) | |

Other USB-C hubs may not pass the low-resolution signal a CRT needs. The charging port on these adapters is for power only, not USB data.

## 2. DisplayPort to VGA DAC

| | DAC |
|---|---|
| ⭐ **Preferred**, tested on Steam Deck | **[njz3 DP2VGA](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-%28njz3%29)** |
| ✅ Tested on handhelds | [Cable Matters 102026](https://www.amazon.com/dp/B005H3Q56I) (does not power [VGA pin 9](VGA-Pin-9-Power-for-DACs)) |
| ✅ Tested on handhelds | [CableDeconn](https://www.amazon.com/dp/B0192Y9XSE), without audio, not the 4K one |

More detail: [DisplayPort to VGA DACs](Digital-to-Analog-(DAC)).

## 3. Your CRT's input

A VGA CRT needs only a VGA cable. For SCART, Component, S-Video or Composite, see [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders).

<details>
<summary><strong>Photos of the adapters</strong></summary>

**StarTech CDP2DP14UCPB**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/startech_usbc_dp.jpg" width="400"/>

**BolAAzuL**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/BolAAzuL.jpg" width="400"/>

**Cable Matters USB-C Multiport**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub_Lite.png" width="400"/>

**Cable Matters 8-in-1 Dock**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub.jpg" width="400"/>

**Cable Matters DAC**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_DAC.jpg" width="400"/>

**CableDeconn DAC**

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="400"/>

</details>

---

## Setting up

> [!CAUTION]
> **Keep the CRT output unplugged** until you have done the display setup in [Quick Start step 5](Home#5-turn-the-pc-on), including the two Steam Deck commands. Plugging it in earlier turns the built-in screen off.

| Output name | What it is |
|---|---|
| `eDP-1` | The built-in screen (HD Mode). Never pick it for the CRT |
| `DP-1` | The USB-C output (CRT Mode). It only appears when a display is plugged in |

---

## Troubleshooting

**No picture on the CRT**
- Check that every adapter is firmly connected, and that your CRT is on the right input
- Try another USB-C port, cable or adapter. Not every USB-C cable carries DisplayPort
- On a dual-boot device, make sure you are booted in CRT Mode (X11)

**Signal drops now and then**
- Try a USB-C adapter from the list above

**A short pause when the resolution changes** is normal with a DAC. Tekken 3 changes resolution often and is a good test.

## Related pages

- [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11))
- [DisplayPort to VGA DACs](Digital-to-Analog-(DAC))
- [Quick Start](Home)

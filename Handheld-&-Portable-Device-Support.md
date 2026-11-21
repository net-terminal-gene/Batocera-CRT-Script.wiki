> [!IMPORTANT]
> This guide covers handheld and portable devices (Steam Deck, ROG Ally, etc.) and their specific adapter chains for CRT output.

---

## Supported Handheld Devices

Modern handheld gaming devices support **DisplayPort Alt Mode** over USB-C, which allows CRT output via an appropriate adapter chain.

### Devices with Confirmed Support

- **Steam Deck** (all revisions)
- **ASUS ROG Ally** (and Ally X)
- **Other DP Alt Mode USB-C devices** (may work—report results to Discord)

---

## Adapter Chain Requirements

All handheld devices require a **two-step adapter chain** for CRT output:

1. **USB-C → DisplayPort adapter** (required—provides DP Alt Mode)
2. **DisplayPort → VGA DAC** (required—converts to analog 15kHz signal)
3. **VGA → CRT input adapter** (optional—depends on your CRT's input type)

> **⚠️ Important:** A single USB-C → VGA adapter will **NOT** work. You must use both adapters in sequence. DisplayPort Alt Mode must be the first step.

---

## USB-C → DisplayPort Adapters

Choose an adapter that supports **DisplayPort Alt Mode** and ideally includes a USB-C Pass-Through port for charging while using CRT output.

> [!CAUTION]
> While USB-C to DisplayPort adapters support DP Alt Mode and work well for CRT output, some USB-C hubs with DP Alt Mode may have issues passing stable low dot-clock paths required for CRT timings.
>
> Docks with dual video outputs have been unsuccessful (such as [Steam Deck Docking Station](https://store.steampowered.com/steamdeckdock) & [M.2 Steam Deck Dock](https://www.amazon.com/dp/B0C2342FBB)). Additionally, USB-C Pass-Through ports cannot be used to transfer USB data, however a non-Pass-Through port can be used with another USB hub to expand I/O ports.
>
> **For best results, use the recommended adapters listed below.**

### Tested & Recommended USB-C to DisplayPort Adapters

- **[StarTech.com - CDP2DP14UCPB](https://www.amazon.com/dp/B084DW7MJ2)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/startech_usbc_dp.jpg" width="400"/>
  - DisplayPort Alt Mode compatible
  - No additional USB/Ethernet ports
  - Note: You'll need Bluetooth controllers and rely on WiFi for connectivity

- **[BolAAzuL Multiport Adapter Dock](https://www.amazon.com/dp/B0DK11DPCH)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/BolAAzuL.jpg" width="400"/>
  - DisplayPort Alt Mode compatible
  - USB 2.0 port (expandable with additional hub)
  - USB-C Pass-Through for charging

- **[Cable Matters USB-C Multiport](https://www.amazon.com/dp/B06Y5N3YCD)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub_Lite.png" width="400"/>
  - DisplayPort Alt Mode compatible
  - USB 2.0 × 2
  - 1 GB Ethernet
  - USB-C Pass-Through for charging

- **[Cable Matters 8-in-1 Dock](https://www.amazon.com/dp/B0BNW5GT6K)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_USB_Hub.jpg" width="400"/>
  - DisplayPort Alt Mode compatible
  - USB 3.2
  - USB 2.0
  - USB-C 3.2
  - 1 GB Ethernet
  - microSD card reader
  - SD card reader
  - USB-C Pass-Through for charging

---

## DisplayPort → VGA DACs

The DAC converts the digital DisplayPort signal to analog VGA suitable for 15kHz CRT displays.

### Requirements

Must include **Realtek RTD2168** or **RTD2166** chip for proper 15kHz support.

### Tested & Recommended DP to VGA DACs

- **[Cable Matters DisplayPort to VGA](https://www.amazon.com/dp/B005H3Q56I)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cable_Matters_DAC.jpg" width="400"/>
  - Realtek RTD2168/2166 chipset
  - **⚠️ WARNING – DP to VGA DAC Compatibility:** Model 102026 is **NOT** compatible with VGA devices that rely on VGA Pin 9 for power. This may damage incompatible devices. [See more details](Digital-to-Analog-(DAC)#-displayport-to-vga-dac--cable-matters-rtd21682166-model-102026)

- **[CableDeconn DisplayPort to VGA](https://www.amazon.com/dp/B0192Y9XSE)**
  - <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Cabledeconn.jpg" width="400"/>
  - Realtek chipset
  - Generally compatible with CRT devices
  - Good alternative to Cable Matters

---

## Final Connection: VGA to CRT Input

The last adapter in your chain depends on your CRT monitor's input type.

### VGA Input (Direct Connection)

- **VGA input** → Direct VGA cable (no additional adapter needed)

### Legacy CRT Inputs

- **SCART input** → VGA to SCART adapter/cable
- **Component (YPbPr) input** → VGA to Component transcoder
- **S-Video or Composite input** → VGA to S-Video/Composite transcoder

📚 For detailed information on recommended adapters, sync solutions, and transcoders, see:  
**[Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-&-Transcoders)**

---

## Complete Adapter Chains

### Example 1: Steam Deck → VGA CRT (Direct)

```
Steam Deck USB-C
  → [StarTech CDP2DP14UCPB](https://www.amazon.com/dp/B084DW7MJ2) (USB-C to DisplayPort)
  → [Cable Matters DP to VGA](https://www.amazon.com/dp/B005H3Q56I) DAC
  → VGA cable
  → CRT (with VGA input)
```

**Status:** Works. Slight resolution-switch delay (typical of DP/USB-C DACs).

### Example 2: Steam Deck → SCART CRT

```
Steam Deck USB-C
  → [StarTech CDP2DP14UCPB](https://www.amazon.com/dp/B084DW7MJ2) (USB-C to DisplayPort)
  → [Cable Matters DP to VGA](https://www.amazon.com/dp/B005H3Q56I) DAC
  → VGA to SCART adapter
  → SCART cable
  → CRT (with SCART input)
```

### Example 3: ROG Ally → Component CRT

```
ROG Ally USB-C
  → [Cable Matters USB-C Multiport](https://www.amazon.com/dp/B06Y5N3YCD) (USB-C to DisplayPort)
  → [CableDeconn DP to VGA](https://www.amazon.com/dp/B0192Y9XSE) DAC
  → VGA to Component transcoder
  → Component cables
  → CRT (with Component input)
```

---

## Performance Notes

- **Mode-switch delay:** DisplayPort → VGA DAC chains typically have a small mode-switch delay compared to native VGA or DVI-I outputs
- **Resolution changes:** During in-game resolution switches, expect a brief pause while the DAC synchronizes
- **Typical behavior:** Similar to professional external DACs; not as immediate as direct analog outputs

### Sanity Check

If you want to verify your chain works, try a game with frequent resolution changes:
- **Tekken 3** (switches between different arcade resolutions during menu/gameplay)
- **MAME** (if available in your setup)

A slight delay during resolution changes is normal and expected.

---

## Steam Deck-Specific Information

### Video Output Names

- **eDP-1** = Steam Deck built-in display (Wayland HD Mode)
- **DP-1** = USB-C output via DisplayPort adapter (X11 CRT Mode)

### Do NOT Select

- **DO NOT** select eDP-1 for your CRT output during installation
- eDP-1 is always your built-in screen; it cannot be redirected to USB-C

### Two outputs at the same time

Leave the second output unplugged until both of these are done:

1. On a PC, set **MULTISCREENS > BACKGLASS > VIDEO OUTPUT** to **NONE** first. Exit all the way back to the EmulationStation main screen so that change is saved. Then go back into **SYSTEM SETTINGS** and set **VIDEO OUTPUT** to **eDP-1**. Do not set **VIDEO OUTPUT** before backglass is saved.
2. On a Steam Deck, in the SSH session you use to start the CRT script, run the commands below and wait until EmulationStation is back.

```bash
batocera-settings-set display.handheld.eDP-1 0
batocera-es-swissknife --restart
```

Setting **VIDEO OUTPUT** to **eDP-1** does not keep the built-in screen on. v44 still turns that screen off when the CRT adapter is connected. Plug the second output in only after EmulationStation has restarted. This applies to the LCD Deck (`Jupiter`) and the OLED Deck (`Galileo`). The full install order is in [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)).

---

## Troubleshooting

### No Video Output on CRT

1. Verify the USB-C → DisplayPort adapter is properly connected and recognized
2. Check that the DisplayPort → VGA DAC shows any indicator lights or signs of power
3. Try a different USB-C port on your handheld device
4. Confirm your CRT input type matches your final adapter

### Black Screen During Boot or Mode Switch

1. Ensure your CRT is **powered off** during the boot sequence
2. Wait 1 minute after boot before turning on the CRT
3. If using a dual-boot device (Steam Deck), verify you're in X11 mode (CRT), not Wayland

### Intermittent Signal Loss

- This may indicate a weak DP Alt Mode connection
- Try a different USB-C adapter that's known to support stable low-dot-clock output
- Some USB-C cables are not DP Alt Mode compatible—try a different cable if available

### Adapter Compatibility Issues

- If you don't see the DAC detected, verify your USB-C port is not faulty by trying a different port
- Make sure the USB-C cable supports DP Alt Mode (not all USB-C cables do)
- Try the adapters in a different order or on a PC to verify they work independently

---

## Purchase Links Summary

| Adapter Type | Product | Amazon Link |
|--------------|---------|------------|
| **USB-C → DP (Recommended)** | StarTech CDP2DP14UCPB | [Buy on Amazon](https://www.amazon.com/dp/B084DW7MJ2) |
| **USB-C → DP (Alternative)** | BolAAzuL Multiport | [Buy on Amazon](https://www.amazon.com/dp/B0DK11DPCH) |
| **USB-C → DP (With Ethernet)** | Cable Matters USB-C Multiport | [Buy on Amazon](https://www.amazon.com/dp/B06Y5N3YCD) |
| **USB-C → DP (Full Featured)** | Cable Matters 8-in-1 Dock | [Buy on Amazon](https://www.amazon.com/dp/B0BNW5GT6K) |
| **DP → VGA DAC (Recommended)** | Cable Matters DP to VGA | [Buy on Amazon](https://www.amazon.com/dp/B005H3Q56I) |
| **DP → VGA DAC (Alternative)** | CableDeconn DP to VGA | [Buy on Amazon](https://www.amazon.com/dp/B0192Y9XSE) |

---
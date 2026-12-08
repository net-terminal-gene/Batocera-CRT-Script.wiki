# VGA Pin 9 Power for DACs

Some devices take their power from pin 9 of the VGA plug. Not every [DAC](Digital-to-Analog-(DAC)) supplies it. If your device has its own power input, you can skip this page.

| Adapter | Voltage |
| --- | ---: |
| Cable Matters DP to VGA | ~3.2 V |
| biaze DP to VGA | ~3.19 V |
| CableDeconn DP to VGA | ~5.0 V |
| njz3 DP2VGA (USB-powered configuration) | 5 V design output |

An adequate voltage reading alone does not establish how much current an adapter can safely supply.

## Recommended setup with the njz3 AD723 encoder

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

## Legacy devices that require 5 V on VGA pin 9

The older Antonio Villena VGA to Composite / S-Video encoder relies on VGA pin 9 for power in the documented version. It is **no longer recommended for new setups** due to recurring reports of defective units and inconsistent operation. Existing owners may still find the following workarounds useful.

Insufficient supply voltage can cause incorrect colours, unstable video or no output. This is a separate issue from the reported reliability concerns with that encoder.

See [Recommended Adapters, Sync Solutions & Transcoders](Recommended-Adapters,-Sync-Solutions-%26-Transcoders) for the current encoder recommendations.

## Workaround: inject 5 V on Pin 9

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

## Related pages

- [DisplayPort to VGA DACs](Digital-to-Analog-(DAC))
- [VGA to S-Video and CVBS Encoder (njz3)](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)
- [Quick Start](Home)

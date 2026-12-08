# Recommended Adapters, Sync Solutions & Transcoders

Pick the section that matches your CRT's input. **A VGA CRT needs only a VGA cable**, so you can skip this page.

| Symbol | Meaning |
|---|---|
| ⭐ | Preferred |
| ✅ | Good |
| ⚠️ | Works with a catch |
| ❌ | Do not buy |

No VGA or DVI-I on your graphics card? You also need a [DAC](Digital-to-Analog-(DAC)) before any of these.

---

## SCART

| | Device | Good to know |
|---|---|---|
| ⭐ | **[VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)** (njz3 & Bandicoot) | Sync protection, amplification, SCART, RGBS and VGA pass-through. Order the **V5.2 Pro** to use SCART and VGA pass-through at once |
| ✅ | [F-15](https://hackaday.io/project/182801-vga-to-scart-box) (sirMagb) | Do it yourself only |
| ✅ | [UMSA](https://arcadeforge.net/UMSA/UMSA-Ultimate-SCART-Adapter::57.html) (ArcadeForge) | Needs its own 5 V supply |
| ✅ | [VGA2SCART Sync Converter](https://www.retroupgrades.co.uk/product/vga2scart/) (Retro Upgrades) | Power it by Micro USB if your DAC does not power [pin 9](VGA-Pin-9-Power-for-DACs) |
| ⚠️ | HD15-2-SCART (Rondo) | For PVMs and RGB-modded CRTs. No blanking voltage, so many TVs will not switch to RGB |
| ⚠️ | RetroTINK VGA to SCART | No blanking voltage: set the TV to RGB yourself |
| ⚠️ | VGA to SCART (Tim Worthington) | Its protection can make some TVs change inputs |
| ⚠️ | [Scart Vader](https://hackaday.io/project/165634-the-ultimate-vga-to-scart-adapter) | Slow to recover when the resolution changes. Do it yourself |
| ⚠️ | [MonochromeRGB](https://hackaday.io/project/176201-monochromergb), [MonochromeVGA](https://hackaday.io/project/166041-monochromevga) | Monochrome displays only. Do it yourself |
| ⚠️ | Cheap ready-made VGA to SCART cables | Often noisy and poorly shielded |
| ❌ | Arcade Express VGA to SCART adapter | Reported grounding noise |
| ❌ | MiSTer VGA to SCART cables | Wired for MiSTer, **not for a PC** |

> [!CAUTION]
> A PC sends separate horizontal and vertical sync, so a plain cable is not enough for SCART. Never wire 5 V or 12 V straight to SCART pin 16. Using an Extron interface? Read [the sync and blanking warnings](Adapter-and-Transcoder-Notes) first.

---

## Component (YPbPr)

| | Device | Input | Good to know |
|---|---|---|---|
| ⭐ | [GreenAntz Transcoder](https://forum.arcadecontrols.com/index.php/topic,164245.0/all.html) | VGA or SCART | Best picture. [Also on Facebook](https://www.facebook.com/groups/444560212348840/permalink/1992573517547494/?mibextid=rS40aB7S9Ucbxw6v) |
| ✅ | [RGB VGA to YPbPr](https://www.ebay.com/itm/174166352619) (linuxbot3000) | VGA | Simple and reliable |
| ✅ | [RetroTINK RGB2COMP](https://www.retrotink.com/product-page/rgb2comp) | SCART | |
| ✅ | [Arcade Express SCART to YPbPr](https://www.arcadexpress.com/en/video-converters/615-convertidor-de-video-rgbs-scart-a-ycbcr-ypbpr-.html?mot_tcid=75c33dde-5be2-4fc6-ba75-933c02460a9b) | SCART | Also has S-Video |
| ⚠️ | [Bitfunx and similar AliExpress units](https://www.aliexpress.com/item/502689543.html) | VGA or SCART | Budget. Colour plugs are swapped: Green is Pb, Red is Y, Blue is Pr. [Weaker picture](Adapter-and-Transcoder-Notes) |

---

## S-Video and Composite

| | Device | Input | Good to know |
|---|---|---|---|
| ⭐ | **[njz3 encoder](VGA-to-S%E2%80%90Video-and-CVBS-Encoder-%28njz3%29)** | VGA (separate or combined sync) | PAL and NTSC, best filtering |
| ✅ | [linuxbot3000](https://www.ebay.com/itm/174151197805) | VGA | NTSC only |
| ✅ | [AxunWorks v2.0](https://www.axunworks.com/product-p341706.html) | SCART | Needs combined sync |
| ❌ | Antonio Villena encoder | | [Reliability reports](Adapter-and-Transcoder-Notes#antonio-villena-vga-to-composite--s-video-no-longer-recommended). If yours works, keep it |

<img src="https://raw.githubusercontent.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/main/wiki_page/njz3-AD723-Encoder-PCB-Front.jpg" alt="njz3 AD723 VGA to S-Video and CVBS encoder" width="400" />

---

## RF (TV with only an aerial socket)

See [Wireless RF Broadcasting](Wireless-RF-Broadcasting-%E2%80%90-Authentic-Retro-Gaming-over-Analog-RF).

---

## Related pages

- [Adapter and Transcoder Notes](Adapter-and-Transcoder-Notes): how each type works, wiring warnings, comparisons
- [DisplayPort to VGA DACs](Digital-to-Analog-(DAC))
- [RGB SCART vs RGB-Modded CRTs](RGB-SCART-vs-RGB%E2%80%90Modded-CRTs-%E2%80%94-How-Blanking-&-Sync-Work)
- [Quick Start](Home)

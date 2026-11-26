# Pseudo Transparency (Composite Blending) Shaders

Many retro systems, most famously the Sega Genesis / Mega Drive, relied on dithering patterns to create the illusion of transparency, additional colors, shadows and other visual effects.

When using composite video, the limited bandwidth of the analog video signal can naturally blend these patterns together.

This is especially noticeable when switching from composite to a clean **RGB or Component (YPbPr)** connection, where dithering patterns may become visible as alternating vertical lines or checkerboards instead of blending together as originally intended.

Fortunately, RetroArch offers several shaders that can recreate aspects of this blending while retaining your RGB or Component connection.

These shaders can also be useful for other 8-bit, 16-bit and 32-bit systems, including the PlayStation.

---

## Available shaders

There are three particularly interesting shaders for this purpose:

- **SGENPT-MIX**
- **TVOut-Tweaks**
- **GTU v0.50**

Although all three can blend dithering patterns, they use fundamentally different methods to achieve the effect.

---

## What is Pseudo Transparency?

A classic example is the **Sonic the Hedgehog waterfall**, which displays alternating vertical lines on a clean RGB signal but can appear transparent over composite video.

Other examples include:

- Waterfalls
- Transparent water effects
- Shadows
- Smoke and fog
- Lighting effects
- Additional colors and gradients
- Transparent sprites and objects

These effects are not necessarily actual hardware transparency. Instead, developers used alternating pixels and dithering patterns that could visually blend together depending on the video connection and display.

---

## Option A: SGENPT-MIX

SGENPT-MIX (Sega Genesis Pseudo Transparency Mixer), developed by Hyllian, is a RetroArch shader specifically designed to blend dithering patterns.

Rather than reducing the horizontal bandwidth of the entire image, SGENPT-MIX analyzes neighboring pixels and selectively applies blending to patterns that resemble dithering.

This makes it particularly useful for users who want to retain the sharpness and clarity of RGB while still enjoying pseudo transparency effects.

### Advantages

- Selectively blends dithering patterns.
- Preserves much of the original RGB sharpness.
- Supports vertical line and checkerboard dithering.
- Does not introduce artificial scanlines.
- Does not introduce composite artifacts such as dot crawl or rainbow shimmering.
- Can be useful across multiple retro systems.
- Lightweight single-pass version available.

### Limitations

SGENPT-MIX is not a simulation of an actual composite video signal.

Since it identifies patterns based on surrounding pixels, it cannot always distinguish intentional dithering from ordinary pixel-art details.

For example, fine details such as blades of grass, textures and repeating decorative patterns may sometimes be blended unintentionally.

This can occasionally produce results that differ from how the same game would appear through an actual composite video connection.

### Where to find it

Both presets are located in the `dithering` folder:

- `dithering/sgenpt-mix.slangp`
- `dithering/sgenpt-mix-multipass.slangp`

The standard version uses a single shader pass, while the multipass version uses several processing stages.

### Recommended shader parameters

The following parameters are available in the single-pass SGENPT-MIX v10 shader.

| Parameter | Recommended starting value |
|---|---:|
| Blend Option | 1 |
| Blend Level | 0.85 |
| Adjust View | OFF |
| Use Linear Gamma | ON |

#### Blend Option

| Value | Description |
|---:|---|
| 0 | Disabled |
| 1 | Vertical Lines + Checkerboards |
| 2 | Vertical Lines only |
| 3 | Checkerboards only |

If you notice unwanted blending, try reducing the Blend Level or selecting only the type of dithering used by the game.

The **Adjust View** option can also be enabled temporarily to visualize which parts of the image are being modified by the shader.

---

## Option B: TVOut-Tweaks

TVOut-Tweaks, developed by aliaspider, was specifically designed for use with emulators running on real CRT televisions at 240p or 480i.

Unlike SGENPT-MIX, TVOut-Tweaks does not attempt to identify individual dithering patterns.

Instead, it applies horizontal filtering across the image to approximate the limited signal bandwidth of an analog video connection.

Reducing the horizontal signal bandwidth allows adjacent pixels to blend together, including the dithering patterns used to create pseudo transparency.

This produces a more consistent blending effect across the entire image and can provide a more natural composite-like appearance.

### Advantages

- Specifically designed for use on real CRT televisions.
- Adjustable horizontal signal bandwidth.
- Blends dithering without relying on pattern detection.
- Can produce a more natural analog-style image.
- Optional independent luma and chroma bandwidth simulation.
- Does not introduce artificial scanlines.
- Does not simulate dot crawl or rainbow shimmering.
- Single-pass shader.

### Limitations

Because TVOut-Tweaks applies horizontal filtering across the entire image, it also affects areas that do not contain dithering.

Text, sprites, backgrounds and other fine pixel-art details may become softer as the signal resolution is reduced.

Unlike SGENPT-MIX, it does not attempt to preserve sharp RGB detail selectively.

### Where to find it

The preset is located in the `crt` folder:

- `crt/tvout-tweaks.slangp`

### Recommended shader parameters

Navigate to:

**Quick Menu > Shaders > Shader Parameters**

Try the following settings as a starting point:

| Parameter | Recommended starting value |
|---|---:|
| TVOut Signal Resolution | 192 |
| TVOut Composite Enable | OFF |
| TVOut TV Color Levels Enable | OFF |

#### TVOut Signal Resolution

This parameter controls the simulated horizontal signal resolution and therefore the amount of horizontal blending.

| Value | Approximate visual effect |
|---:|---|
| 160 | Stronger horizontal blending |
| 192 | Moderate horizontal blending |
| 224 | Lighter horizontal blending |
| 256 | Sharper image / default setting |
| 320 and above | Progressively sharper image |

The values above are suggested starting points, not fixed recommendations for every system or CRT.

Try lowering the signal resolution to approximately **160-192** when playing Sega Genesis / Mega Drive games that rely heavily on dithering.

Adjust the value according to your personal preference, the game's native resolution and the characteristics of your CRT.

> **Note:** TVOut Signal Resolution does not change the actual output resolution, refresh rate or horizontal scanning frequency of your CRT. It only affects the shader's horizontal filtering.

### Optional: Composite bandwidth simulation

TVOut-Tweaks also allows you to simulate different bandwidths for luma and chroma.

To enable this functionality:

- Set **TVOut Composite Enable** to ON.

The following parameters are then used instead of the standard TVOut Signal Resolution parameter:

| Parameter | Default value |
|---|---:|
| TVOut Luma (Y) Resolution | 256 |
| TVOut Chroma (I) Resolution | 83.2 |
| TVOut Chroma (Q) Resolution | 25.6 |

Lowering these values can introduce additional luminance softening and color blending associated with limited composite video bandwidth.

However, this is only an approximation of composite bandwidth limitations and does not simulate the crosstalk responsible for artifacts such as dot crawl and rainbow shimmering.

If you only want horizontal dithering blending without additional color bleeding, leave TVOut Composite Enable disabled.

---

## Option C: GTU v0.50

GTU (GTU v0.50), also developed by aliaspider, provides adjustable horizontal and vertical filtering, optional composite bandwidth simulation and artificial scanlines.

Its horizontal filtering works on a similar principle to TVOut-Tweaks.

By reducing the simulated horizontal signal resolution, dithering patterns can blend naturally as part of the overall image.

GTU provides additional flexibility but requires more configuration when used on a real CRT.

### Advantages

- Adjustable horizontal signal bandwidth.
- Adjustable vertical filtering.
- Optional independent luma and chroma bandwidth simulation.
- Can blend vertical line and checkerboard dithering.
- Adjustable black level and contrast.
- Does not rely on dithering pattern detection.

### Limitations

- Softens the image rather than selectively targeting dithering.
- Uses three shader passes.
- Requires additional configuration for use on real CRTs.
- Artificial scanlines should normally be disabled when using a real CRT at native resolutions.

### Where to find it

The preset is located in the `crt` folder:

- `crt/gtu-v050.slangp`

### Recommended shader parameters for real CRTs

| Parameter | Recommended starting value |
|---|---:|
| Signal Resolution Y | 160-192 |
| Composite Connection Enable | OFF |
| No Scanlines | ON |
| TV Vertical Resolution | 1000 |
| Black Level | 0.00 |
| Contrast | 1.00 |

Setting TV Vertical Resolution to a high value helps minimize additional vertical softening.

Since a real CRT already produces its own scanline structure, additional simulated scanlines are generally unnecessary when using native 240p output.

If you only want horizontal signal bandwidth adjustment, TVOut-Tweaks is generally the simpler option.

---

## Shader comparison

| Feature | SGENPT-MIX | TVOut-Tweaks | GTU v0.50 |
|---|---|---|---|
| Selective dithering blending | Yes | No | No |
| Horizontal bandwidth adjustment | No | Yes | Yes |
| Vertical filtering adjustment | No | No | Yes |
| Preserves sharp RGB detail | Mostly | Adjustable | Adjustable |
| Can unintentionally blend fine details | Yes | Yes | Yes |
| Composite color bandwidth simulation | No | Optional | Optional |
| Artificial scanlines | No | No | Optional |
| Dot crawl | No | No | No |
| Rainbow artifacts | No | No | No |
| Shader passes | 1 or 6 | 1 | 3 |
| Suitable for real CRTs | Yes | Yes | Yes |

### Which shader should I use?

**SGENPT-MIX**

Recommended if you prefer a sharp RGB image and primarily want to blend dithering patterns without softening the entire image.

**TVOut-Tweaks**

Recommended if you prefer a more natural horizontal blending effect similar to the bandwidth limitations of an analog video connection, without introducing artificial scanlines or traditional composite video artifacts.

**GTU v0.50**

Recommended if you want additional control over horizontal and vertical filtering, color bandwidth, black level and contrast.

There is no universally correct choice.

Different CRTs, video connections, console resolutions and personal preferences will influence the final result.

---

## How to enable a shader in RetroArch

1. Start a game.
2. Open the RetroArch Quick Menu using [HOTKEY] + South button or Shift+F1.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu.png" width="256"/>

3. Go to **Shaders**.
4. Set **Video Shaders = ON**.
5. Select **Load Preset**.
6. Navigate to the desired shader preset:

   - `dithering/sgenpt-mix.slangp`
   - `dithering/sgenpt-mix-multipass.slangp`
   - `crt/tvout-tweaks.slangp`
   - `crt/gtu-v050.slangp`

7. Open **Shader Parameters**.
8. Adjust the available parameters to your preference.
9. Save the shader preset.

### Saving your shader configuration

RetroArch allows you to save shader configurations at different levels:

- **Save Game Preset:** Only applies to the current game.
- **Save Content Directory Preset:** Applies to content in the same directory.
- **Save Core Preset:** Applies to games using the same Libretro core.
- **Save Global Preset:** Applies globally.

Saving a Game Preset is particularly useful when different games require different amounts of blending.

> **Note:** The `.slangp` presets require a compatible RetroArch video driver, such as Vulkan or OpenGL Core (glcore). GLSL equivalents may also be available depending on the installed shader collection.

---

## Combining shaders and video filters

SGENPT-MIX can also be combined with other compatible shaders using RetroArch's shader preset functionality.

When combining shaders, SGENPT-MIX should generally be placed before scaling, horizontal filtering or other effects that modify the original pixel patterns.

Some Libretro cores also provide their own composite or NTSC video filters.

Be aware that combining multiple blending methods may result in excessive softening or unwanted visual changes.

For this reason, it is recommended to test each shader individually before combining them.

---

## For CRT RGB and Component users

When using RGB or Component (YPbPr) output to a consumer CRT, PVM or BVM, you do not necessarily need to simulate the appearance of a CRT itself.

Your CRT already provides its own:

- Natural scanline structure
- Phosphor characteristics
- Shadow mask or aperture grille
- Analog video characteristics
- Beam behavior and phosphor glow

Instead, these shaders can be used to modify the image before it reaches the CRT.

This allows you to retain your existing RGB or Component signal path while introducing some of the blending characteristics associated with composite video.

The main difference is whether you prefer:

- **Selective dithering blending with SGENPT-MIX**
- **Signal-wide horizontal blending with TVOut-Tweaks**
- **More advanced filtering and adjustment with GTU v0.50**

Experiment with different settings and find the balance between sharpness and blending that works best for your CRT.

---

## SGENPT-MIX comparison screenshots

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/rgb_no_blending.jpg?raw=1" width="420" /><br/>
      <b>RGB (no blending)</b><br/>
      Dithering is visible (no composite-style blend).
    </td>
    <td align="center">
      <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/rgb_blending_SGENPT-MIX.jpg?raw=1" width="420" /><br/>
      <b>RGB + SGENPT-MIX</b><br/>
      Dither patterns blend into pseudo transparency.
    </td>
  </tr>
</table>

---

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Sonic_The_Hedgehog_RGB_No_shader.jpg?raw=1" width="420" /><br/>
      <b>RGB (no blending)</b><br/>
      Dithering is visible (no composite-style blend).
    </td>
    <td align="center">
      <img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Sonic_The_Hedgehog_RGB_Shader.jpg?raw=1" width="420" /><br/>
      <b>RGB + SGENPT-MIX</b><br/>
      Dither patterns blend into pseudo transparency.
    </td>
  </tr>
</table>

---

### GIF comparisons (LCD capture)

These two GIFs demonstrate the difference SGENPT-MIX makes when simulating **Pseudo Transparency (Composite Blending)** on an RGB output.

> **Important:** These captures are **not from a CRT**. They are recorded from an **LCD** on purpose to demonstrate the effect more clearly.
>
> On a CRT, the end result will naturally look different due to scanlines, phosphor glow and analog blending.

<table>
<tr>
<td align="center">
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/Shinobi_III_comparison.gif?raw=1" width="420" /><br/>
<b>Shinobi III: Return Of The Ninja Master</b>
</td>
<td align="center">
<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/sonic2_comparison.gif?raw=1" width="420" /><br/>
<b>Sonic The Hedgehog 2</b>
</td>
</tr>
</table>

---

## Sources and additional information

- [Libretro CRT Shader Documentation](https://docs.libretro.com/shader/crt/)
- [Libretro Slang Shader Repository](https://github.com/libretro/slang-shaders)
- [SGENPT-MIX Source Code](https://github.com/libretro/slang-shaders/blob/master/dithering/shaders/sgenpt-mix.slang)
- [SGENPT-MIX Multipass Preset](https://github.com/libretro/slang-shaders/blob/master/dithering/sgenpt-mix-multipass.slangp)
- [TVOut-Tweaks Source Code](https://github.com/libretro/slang-shaders/blob/master/crt/shaders/tvout-tweaks.slang)
- [GTU v0.50 Source Code](https://github.com/libretro/slang-shaders/tree/master/crt/shaders/gtu-v050)

Special thanks to Hyllian and aliaspider for developing these shaders, and to the CRT community for sharing their experiences and recommended settings.
# **Work in progress!!**

# 🖼️ Color Depth & Banding — Why 24-bit Matters on CRTs

## 🎯 Overview

This page demonstrates the visual impact of different DAC color depths (24-bit, 18-bit, 16-bit) when outputting to a CRT — using simulated gradient bars and a PlayStation 1 FMV example (*Castlevania: Symphony of the Night* intro).

These differences are especially relevant when choosing between:

- Native PC VGA / DVI-I
- DisplayPort DACs like CableDeconn RTD2166/RTD2168
- GPIO-based DACs (RGB Dual 2, VGA666, RGB-Pi)
- Lo-tech 24-bit VGA DAC
- MiSTer IO Analog Pro (24-bit)
- MiSTer IO Analog DIY (18-bit)

---

## 🎨 Color Depth Comparison

| DAC Type                    | Bits per Channel | Total Colors    | Typical Examples                                 |
|----------------------------|------------------|-----------------|--------------------------------------------------|
| **24-bit (8:8:8)**         | 8                | ~16.7 million   | PC VGA/DVI-I, CableDeconn RTD2166/2168, Lo-tech VGA888, MiSTer IO Analog Pro |
| **18-bit (6:6:6)**         | 6                | ~262,000        | RGB Dual 2, MiSTer IO Analog (DIY), RGB-Pi   |
| **16-bit (5:6:5)**         | 5–6              | ~65,000         | VGA666 (Pi), some embedded boards                |

---

## 🔬 Simulated Gradient Comparison

_Example: Deep blue to cyan gradient on a CRT_

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/24-18-16-bit_DAC_Comparision.png" width="300"/>

- **24-bit DAC**: Smooth transitions, no banding
- **18-bit DAC**: Mild banding visible in dark-mid transitions
- **16-bit DAC**: Noticeable steps, especially in subtle gradients

---

## 🎞️ Real-World Impact: PS1 FMV

FMVs from PlayStation games often include moody gradients, dark fog, and cinematic lighting. Lower bit-depth DACs can exhibit **visible color banding** during these scenes.

### 🔹 Scene: *Castlevania - Symphony of the Night* Intro

#### 24-bit DAC (e.g., MiSTer IO Analog Pro, Lo-tech, PC VGA)


#### 18-bit DAC (e.g., MiSTer IO Analog DIY, RGB Dual 2)


#### 16-bit DAC (e.g., VGA666)


> 💡 CRTs naturally soften transitions, so banding may be less obvious — but it can still be seen in slow fades or dark backgrounds.

---

## 🧠 Summary

| Use Case                    | 24-bit DAC ✅                            | 18-bit DAC ⚠️                 | 16-bit DAC ❌          |
|----------------------------|------------------------------------------|-------------------------------|------------------------|
| Retro pixel art            | Excellent (true color)                   | Excellent                     | Good                   |
| FMVs / PS1 / PS2 movies    | Excellent (smooth gradients)            | Some banding visible          | Noticeable banding     |
| Kodi / Video Playback      | Excellent                                | Mild posterization            | Poor                   |

---

## 📚 Related Pages

- [Analog-to-digital (DAC) Comparison](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Analog-to-digital-(DAC))
- [Supported dGPUs & APUs](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Supported-dGPUs-&-APUs)

---

## 🛠️ To Do

- [ ] Upload and link full-size images



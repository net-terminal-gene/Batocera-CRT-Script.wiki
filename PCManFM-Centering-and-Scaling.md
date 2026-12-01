***
# 🗂️ PCManFM Centering & Scaling Tool

This tool centers and scales **PCManFM**, the Batocera file manager that opens when you press **F1** in EmulationStation, so the window fits on your CRT.

You adjust a real PCManFM window with a **live preview**, using a **keyboard or gamepad**.

---

<details>
<summary><strong>📚 Table of Contents (click to expand)</strong></summary>

- [✅ Before You Start](#-before-you-start)
- [🧭 Opening the Tool](#-opening-the-tool)
- [🛠️ Adjusting the Window](#️-adjusting-the-window)
- [🎮 Controls](#-controls)
- [💾 Saving Your Settings](#-saving-your-settings)
- [🔁 HD Mode, Restore and Updates](#-hd-mode-restore-and-updates)
- [🩺 Troubleshooting](#-troubleshooting)

</details>

***

## ✅ Before You Start

- The tool is part of **CRT Tools** and is installed by the **v44** CRT Script.
- You need to be in **CRT Mode** with **one active display**, at **256x192** or higher.
- **Close any open F1 file manager windows** before you start.

ℹ️ This tool changes only the PCManFM window. For EmulationStation itself, use the **ES Centering & Scaling Tool** in the [CRT Tools Guide](CRT-Tools-Guide).

***

## 🧭 Opening the Tool

In EmulationStation, open **CRT Tools** and select **PCManFM Centering & Scaling**.

The menu has three choices:

| Choice | What it does |
| --- | --- |
| **Start calibration** | Opens the live preview |
| **Help - Button Mapping** | Shows a gamepad diagram and a keyboard page |
| **Return to EmulationStation** | Closes the tool |

***

## 🛠️ Adjusting the Window

**Start calibration** opens a PCManFM window with sample folders and a green control panel. There are four values:

- **Horizontal position**
- **Vertical position**
- **Horizontal size**
- **Vertical size**

All values are pixel offsets from fullscreen.

### Recommended Order

1. **Shrink the size first** with **Horizontal size** and **Vertical size**.
2. Then move the window with **Horizontal position** and **Vertical position**.
3. Confirm to review your changes.

📌 A fullscreen window has no room to move, which is why you shrink it first. If you make the window bigger again, the position is adjusted to keep it on screen.

⚠️ The sample folders are only for the preview, but PCManFM is still a **real file manager**. Don't use the preview window to work with files.

***

## 🎮 Controls

| Gamepad (Xbox layout) | Keyboard | Action |
| --- | --- | --- |
| D-pad or left stick, up / down | Up / Down | Select a value or menu choice |
| D-pad or left stick, left / right | Left / Right | Adjust by 1 pixel |
| LB / RB | Page Down / Page Up | Adjust by -10 / +10 pixels |
| A (bottom button) | Enter | Review or confirm |
| B (right button) | Escape | Back, or discard the preview |
| X or Y | R | Reset the preview to fullscreen |
| Hold Back/Select + press Start | Ctrl+Q | Exit without saving |

***

## 💾 Saving Your Settings

Press **A / Enter** to review. You can choose:

| Choice | Result |
| --- | --- |
| **Discard changes** (selected by default) | Closes the tool without saving |
| **Apply and save** | Saves your size and position |
| **Back to calibration** | Returns to the live preview |

After saving, choose **Return to EmulationStation** or **Reboot now**.

- **No reboot is needed.** The saved settings apply the next time you press **F1**.
- Settings are saved **separately for each CRT output and mode**. Calibrate again for each one you use, and after changing your monitor.
- A **Reset** changes only the preview until you save it.

If there's no saved profile for the current mode, or it can't be applied, **F1 opens PCManFM without any adjustment**.

Your settings are stored in:

```bash
/userdata/system/pcmanfm.geometry.json
```

***

## 🔁 HD Mode, Restore and Updates

### HD Mode

The [HD/CRT Mode Switcher](HD-CRT-Mode-Switcher) hides this tool in **HD Mode**. Your CRT settings are not used there, and the saved settings file is left in place for CRT Mode.

### How F1 Is Connected

During installation, the CRT Script adds a small change to the F1 launcher at `/usr/bin/filemanagerlauncher`. It keeps a copy of the original here:

```bash
/userdata/system/pcmanfm-filemanagerlauncher.original
```

**Do not delete this file.** Restoring to stock needs it to put the original launcher back. If the restore can't confirm that step, it stops before removing any files.

### Batocera Updates

A Batocera update can replace the F1 launcher. Check [Upgrading Batocera](Upgrading-Batocera) and [Backup and Restore to Factory HD Mode](Backup-and-Restore-to-Factory-HD-Mode) before you update.

If the new launcher is different from your saved copy, a later CRT Script install stops with **"Backup differs; inspect manually"**. This protects the launcher from being overwritten.

***

## 🩺 Troubleshooting

| Problem | What to try |
| --- | --- |
| The tool won't start calibration | Close any open F1 file manager windows and check that you're in CRT Mode with one active display |
| A size or position change is refused | Try a smaller change. The window manager has minimum window sizes |
| The window won't move | Shrink the size first, then change the position |
| F1 ignores your settings | Make sure you chose **Apply and save** in the same CRT output and mode you're using now |

The tool writes its log here:

```bash
/userdata/system/logs/pcmanfm_tool.log
```

***

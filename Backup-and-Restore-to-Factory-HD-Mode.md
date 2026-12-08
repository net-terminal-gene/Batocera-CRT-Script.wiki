# Backup and Restore

Run the script over SSH:

```bash
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
```

Once the CRT Script is installed, it shows **A previous installation was found**:

| Press | Does | Shown |
|---|---|---|
| **1** or Enter | Run the installer again | Always |
| **2** | Restore to stock Batocera | Always |
| **3** | Back up your CRT settings | When there are CRT settings to save |
| **4** | Restore your settings from a backup | In CRT Mode, after a finished install, when a backup exists |

**Upgrading from v43.1?** v43.1 has no menu 3. Use the backup command on [Upgrading Batocera](Upgrading-Batocera#1-back-up-your-crt-settings).

---

## Back up (3)

Backups are saved in `/userdata/CRT-Settings-Backup`. Each one is numbered and named with its date, monitor and port, for example `0001_2026-12-07_ms929_DP-1`. Nothing is overwritten.

Flashing a new image erases this folder, so copy it to your computer (network share `\\BATOCERA\share` or `smb://batocera.local/share`).

> [!WARNING]
> The folder holds your `batocera.conf`, which includes your Wi-Fi password. Do not share it.

**Saved**

- Geometry from the Geometry tool, EmulationStation centering, GunCon calibration
- Per-system and per-game settings in `batocera.conf`, and video modes
- RetroArch settings, core options, remaps, overlays and `switchres.ini` overrides
- MAME settings and controls
- Your scripts, services, key files and PCManFM settings
- BIOS and save files, if you answer yes

**Not saved:** ROMs, themes, bezels, screenshots, EmulationStation controller setup, and the settings of standalone emulators other than MAME.

---

## Restore your settings from a backup (4)

1. Install the CRT Script first, with the **same monitor profile and CRT port** as the backup. **This is crucial:** both are in the backup folder name (`0001_2026-12-07_ms929_DP-1` means monitor `ms929`, port `DP-1`), and a different one means geometry and other settings are not restored
2. If you flashed, copy `CRT-Settings-Backup` back into the network share
3. In CRT Mode, run the script and press **4**
4. Pick a backup. **Red** means it was made with a different monitor or port. The script lists what it will leave out and lets you continue, go back, or run the installer again
5. Answer the geometry question, type **RESTORE**, and reboot

Your monitor profile, video output, video mode, rotation, Wi-Fi and hostname are not changed. Files that get replaced are kept in a `before-restore_` folder inside `CRT-Settings-Backup`. Restore adds and replaces files, and never removes your other ones.

> [!NOTE]
> **Geometry**
>
> - It is restored only on the same monitor and port. On some cards v44 renames a DVI port (for example `DVI-D-2` becomes `DVI-I-1`), and a v43 backup still counts as the same port.
> - From a v43 backup, the Geometry tool's H size, H shift and V shift are worked out again. If you edited `crt_range0` by hand, the picture is restored but the tool shows default values, and **Restore original calibration** there would drop your edit.

> [!NOTE]
> Folder-based `switchres.ini` overrides are named after a ROM folder (for example `psx/super_res`). ROMs are not in the backup, so give that folder the same name again.

---

## Restore to stock Batocera (2)

The script offers a backup first, then asks you to type **PARTIAL** or **ALL**. Anything else cancels.

| | PARTIAL | ALL |
|---|---|---|
| CRT Mode and CRT boot settings | Removed | Removed |
| CRT Script folder | Kept, so you can install again | Deleted |
| Script logs and downloaded X11 image | Kept | Deleted |
| Your own scripts and RetroArch configs | Kept | Kept |
| `CRT-Settings-Backup` | Kept | Kept |
| Games, saves, BIOS, Wi-Fi | Unchanged | Unchanged |

Changes you made to system files outside `/userdata` before installing can be removed along with CRT Mode.

**Dual-Boot:** restore runs from HD Mode. If you start it in CRT Mode, type **HD** when asked. The machine shuts down. Power it on, SSH in, run the same command, press **2**, then choose PARTIAL or ALL.

If a restore is interrupted, run the script again. It finishes the restore before doing anything else.

---

## Something went wrong?

This collects the logs into one file you can attach to a bug report:

```bash
bash /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE/crt_debug_collect.sh
```

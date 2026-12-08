# Upgrading Batocera

This page is for any Batocera older than v44. The same steps apply the next time you move to a newer image.

> [!CAUTION]
> Flash a new image. Leave **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS** alone.
>
> Never turn on **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS > ARCHITECTURE UPDATE (X86-64-V3)**, even if you are already on that Batocera version. That update enables Wayland, disables all CRT usage, and can cause problems reinstalling the CRT Script.

A flash erases the whole Batocera drive. Do these in order:

1. [Back up your CRT settings](#1-back-up-your-crt-settings)
2. [Save your games and files](#2-save-your-games-and-files)
3. [Flash v44](#3-flash-v44)
4. [Install the CRT Script and restore](#4-install-the-crt-script-and-restore)

---

## 1. Back up your CRT settings

### On v43.1

1. SSH into your system and close any running game:
   ```bash
   ssh root@batocera.local
   ```
   Default password: `linux`

2. Run the backup command. It works in HD Mode or CRT Mode, and it only reads your system.

   > [!CAUTION]
   > **Beta testing only.** This uses the `feat/v44-install-review` branch.

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/backup-v43-feat-v44-install-review.sh | sed 's/\r$//')
   ```

3. It asks whether to include your BIOS and save files. Press **Enter** for yes. ROMs are never included.

Your backup is now in a folder called `CRT-Settings-Backup`.

### On another version

| You are on | Do this |
|---|---|
| **v44 or newer** | Run the script that is already on the machine and choose **Back up your CRT settings**. The folder is also called `CRT-Settings-Backup` |
| **Older than v43.1** | The backup command has not been tested there. Copy `/etc/switchres.ini` and `/userdata/system/es.arg.override` by hand. If you edited `switchres.ini` yourself, run `batocera-save-overlay` first |

### Copy the backup off the Batocera drive

Copy the whole `CRT-Settings-Backup` folder (or the two files). Use any one of these:

| Way | How |
|---|---|
| **Network share** | Copy it to your computer: `\\BATOCERA\share` on Windows, `smb://batocera.local/share` on a Mac |
| **USB drive** | Press **F1**, then copy it onto the mounted drive |
| **Merged ROM drive** | Press **F1**, open the drive itself (under `/media`, by its name), and copy it to the top level, next to `roms`, not inside it |

Do not put it in `/userdata/roms`. With merged drives, that folder is a combined view, and your copy could land on the disk you are about to flash.

**Check that the copy is really there before you go on.** Note the monitor and port in the folder name (for example `0001_2026-12-07_ms929_DP-1`). You will need to pick the same ones in step 4 later on this page.

> [!WARNING]
> The backup folder holds your `batocera.conf`, which includes your Wi-Fi password. Do not post it or send it to anyone.

---

## 2. Save your games and files

Everything you want to keep has to be somewhere other than the Batocera drive:

- ROMs
- `/userdata/bios` and `/userdata/saves`, if you did not include them in the backup
- Themes and anything else of yours in `/userdata`

**With one drive**, copy all of it to your computer, then go to step 3.

**With a second drive** for your ROMs, you only have to do this once. Later flashes leave your games alone.

### Putting your ROMs on a second drive

v43 and v44 include [Batocera Storage Manager](https://wiki.batocera.org/storage_manager). It uses MergerFS to show every merged drive as one `/userdata/roms` library. It covers ROMs only. You can use a USB disk, SSD, or a second internal drive, formatted btrfs (preferred for larger file sizes), ext4 or exfat.

> [!CAUTION]
> **Batocera's own drive (`/userdata`) must be ext4 or btrfs for all CRT Tools to work.** On NTFS or exFAT, the **Geometry** tool and the **Overlays and Scaling** tool for portable systems will not work. If you never chose a format yourself, there is nothing to do. exFAT is only for a drive that holds ROMs.

1. Boot the Batocera system you have now. Plug in your second drive.
   - A blank disk: Batocera asks if you'd like to **Format & Merge**. That erases the disk you select. It creates a `roms` folder and the system folders. It does not copy your games.
   - A disk that does not need formatting: it must have this layout. `roms` sits at the top of the drive, and the folders inside use the same names as each game system.

```
roms
├── nes
├── snes
├── psx
└── ...
```

**Batocera must see that `roms` folder with at least one system that contains a ROM. Only then will it ask to merge the drive.**

2. Copy your games onto that drive. The second drive is always mounted under `/media`, using its label. Replace `YOUR_LABEL` below with the name you see there.

> [!TIP]
> On v43 or newer, copy a single ROM first and check that it shows up in your games list. Then copy the rest.

On v43 or newer, once the drive is merged, the games that were on the Batocera disk are in `/userdata/.roms_base` (in the F1 file manager, turn on `View` > `Show Hidden` to see it):

```bash
rsync -a /userdata/.roms_base/ /media/YOUR_LABEL/roms/
```

If you have not merged yet, or you are on a version before v43, they are in `/userdata/roms`:

```bash
rsync -a /userdata/roms/ /media/YOUR_LABEL/roms/
```

3. In EmulationStation, check that a game from the second drive launches.

---

## 3. Flash v44

1. Shut down.
2. **Unplug your other drives.** Flash only the Batocera drive. A flash writes the whole disk you point it at.
3. Flash the image from [Which Batocera image to download](Home#4-which-batocera-image-to-download).
4. Boot with the other drives still unplugged.

---

## 4. Install the CRT Script and restore

1. Install the CRT Script, following the [Quick Start](Home). **Pick the same monitor profile and CRT port as before.**

> [!IMPORTANT]
> **This is crucial. Your backup folder's name tells you what to pick.** Open `CRT-Settings-Backup` and read the name of the folder inside:
>
> ```
> 0001_2026-12-07_ms929_DP-1
>                 ^^^^^ ^^^^
>               monitor  port
> ```
>
> In this example, pick the monitor profile **ms929** and the CRT output **DP-1**.
>
> | If you pick | These are NOT restored |
> |---|---|
> | A different monitor profile | Video modes, screen geometry, EmulationStation centering, GunCon calibration, and game settings that use a missing video mode |
> | A different port | Screen geometry, EmulationStation centering and GunCon calibration |
>
> Some DVI ports have a new name on v44. If your backup says a DVI port such as `DVI-D-2`, pick the DVI port your CRT is plugged into, even if it is now called `DVI-I-1`.

2. **Wait until the install is finished and you have fully booted into CRT Mode.** Only then can you restore from your backup. Now plug your ROM or USB drive back in. For a ROM drive, accept the merge and your games show up again.
3. Copy `CRT-Settings-Backup` back to the top level of `/userdata`. The script can only restore your settings if the folder is there.
4. In CRT Mode, run the script and choose **Restore your settings from a backup**:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```
5. Copy back anything else that was not in the backup.

**Older than v43.1?** Instead of steps 3 and 4, copy your two files into `/userdata/system`, naming them `switchres.ini.backup` and `es.arg.override.backup`. Do this only after the CRT Script has finished, then run:

```bash
cp /userdata/system/switchres.ini.backup /etc/switchres.ini
batocera-save-overlay
cp /userdata/system/es.arg.override.backup /userdata/system/es.arg.override
reboot
```

> [!WARNING]
> CRT Tools can go missing when a merged drive is removed while the PC is powered off. See [Why don't I see my CRT Tools?](Troubleshooting-FAQ#why-dont-i-see-my-crt-tools) in the Troubleshooting FAQ to learn why it happens and how to avoid it.

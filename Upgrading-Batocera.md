# Upgrading Batocera

This page is for any Batocera older than v44. The same steps apply the next time you move to a newer image.

> [!CAUTION]
> Flash a new image. Leave **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS** alone.
>
> Never turn on **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS > ARCHITECTURE UPDATE (X86-64-V3)**, even if you are already on that Batocera version. That update enables Wayland, disables all CRT usage, and can cause problems reinstalling the CRT Script.

Since we do not recommend taking a pre-existing Batocera build and updating to a newer version, it is recommended to start keeping your ROMS on a second drive. v43 and v44 include [Batocera Storage Manager](https://wiki.batocera.org/storage_manager). It uses MergerFS to show every merged drive as one `/userdata/roms` library. Utilizing two drives will make it so that you can always flash the latest version of Batocera on your main drive while your ROMs are untouched on your secondary drive.

Plan on formatting that ROM drive as btrfs (preferred for larger file sizes), ext4 or exfat.

> [!CAUTION]
> **Batocera's drive (`/userdata`) must be ext4 or btrfs for all CRT Tools to work.** On NTFS or exFAT, the **Geometry** tool and the **Overlays and Scaling** tool for portable systems will not work, because those formats cannot keep Linux file permissions. If you never chose a format yourself, there is nothing to do. exFAT is only for a drive that holds ROMs.

Storage Manager covers ROMs only. Everything else on the Batocera drive is erased by a flash.

## Upgrading from v43.1: back up your CRT settings

Flashing erases your CRT settings. Save them before you flash.

1. SSH into your v43.1 system and close any running game:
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

4. Copy the whole `CRT-Settings-Backup` folder off the Batocera drive. Use any one of these:

   | Way | How |
   |---|---|
   | **Network share** | Copy it to your computer: `\\BATOCERA\share` on Windows, `smb://batocera.local/share` on a Mac |
   | **USB drive** | Press **F1**, then copy the folder onto the mounted drive |
   | **Merged ROM drive** | Press **F1**, open the drive itself (under `/media`, by its name), and copy the folder to its top level, next to `roms`, not inside it |

   Do not put it in `/userdata/roms`. With merged drives, that folder is a combined view, and your copy could land on the disk you are about to flash.

5. **Check that the copy is really on your computer or other drive.** Unplug that drive before you flash.

After you flash and install the CRT Script again, copy `CRT-Settings-Backup` back to the top level of `/userdata`. The script can only restore your settings if the folder is there.

> [!WARNING]
> The backup folder holds your `batocera.conf`, which includes your Wi-Fi password. Do not post it or send it to anyone.

Then follow **Two drives** or **One drive** below. What is saved, and what is not: [Backup and Restore](Backup-and-Restore-to-Factory-HD-Mode).

### Upgrading from another version

| You are on | Do this |
|---|---|
| **v44 or newer** | Run the script and press **3**, then copy `CRT-Settings-Backup` to your computer |
| **Older than v43.1** | The backup tool has not been tested there. Copy `/etc/switchres.ini` and `/userdata/system/es.arg.override` by hand. If you edited `switchres.ini` yourself, run `batocera-save-overlay` first |

## Two drives

Use this when you can plug in a USB disk, SSD, or a second internal drive.

### How to put the games on the other drive

1. Boot the Batocera system you have now. Plug in your secondary ROM drive.
   - If you are mounting a blank disk, it will detect and ask if you'd like to **Format & Merge**. That erases the disk you select. It creates a `roms` folder and the system folders. It does not copy your games.
   - If you mounted a drive that does not need formatting, it must have this layout. `roms` sits at the root of the drive and all nested folders must match the exact same naming convention for each game system.

```
roms
├── nes
├── snes
├── psx
└── ...
```

**Batocera must see a root `roms` folder with at least 1 single system that contains a rom. Only then will it ask to merge the drive.**

2. Now you can copy the games onto that drive.
   - If you are on v43 or newer, after the first merge, the games that were already on the Batocera disk live in `/userdata/.roms_base`. If you are using the F1 Batocera menu, within the Share folder you will need to go to `View` and check `Show Hidden` in order to see .roms_base. 
   - If you have not merged yet or on a version pre-v43, the internal games are still in `/userdata/roms`.
   - The second drive is always mounted under `/media`, using its label.

**Now you can copy your internal roms to the second drive**

> [!TIP]
> If you are on v43 or above, try copying only one single rom first to see if your drive
> can properly merge that into your games list. This will ensure no complications and
> confidence to copy all your roms over.

To copy everything you can run:

v43 or newer & drive is merged
```bash
rsync -a /userdata/.roms_base/ /media/YOUR_LABEL/roms/
```

or

```bash
rsync -a /userdata/roms/ /media/YOUR_LABEL/roms/
```

Replace `YOUR_LABEL` with the name you see under `/media`.

3. In EmulationStation, confirm a game from the second drive launches.

### Copy what the flash will erase

Onto the ROM drive (outside `roms`) or onto a computer:

- The `CRT-Settings-Backup` folder
- `/userdata/bios` and `/userdata/saves`, if they are not in your backup
- Themes and anything else of yours in `/userdata`

### Flash v44

1. Shut down.
2. Unplug the ROM drive. Flash only the Batocera drive. A flash writes the whole disk you point it at.
3. Use the v44 image from [Which Batocera image to download](Home#4-which-batocera-image-to-download).
4. Boot with the ROM drive still unplugged.
5. Install the CRT script again, following the [Quick Start](Home). Pick the same monitor profile and CRT port.
6. Copy `CRT-Settings-Backup` back into `/userdata`. In CRT Mode, run the script and press **4**:
   ```bash
   cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE && chmod 755 Batocera-CRT-Script-v44.sh && ./Batocera-CRT-Script-v44.sh
   ```
7. Copy back anything that was not in the backup.
8. Plug in the ROM drive and accept the merge. The games show up again.

> [!WARNING]
> CRT Tools can go missing when a merged drive is removed while the PC is powered off. See [Why don't I see my CRT Tools?](Troubleshooting-FAQ#why-dont-i-see-my-crt-tools) in the Troubleshooting FAQ to learn why it happens and how to avoid it.

## One drive

The flash erases that drive, including ROMs, BIOS files, saves, and the CRT script.

1. Make the CRT backup above. Copy `CRT-Settings-Backup`, `/userdata/roms`, and anything else you want to keep to a computer.
2. Shut down and flash the v44 image from [Which Batocera image to download](Home#4-which-batocera-image-to-download).
3. Boot and install the CRT script again, following the [Quick Start](Home). Pick the same monitor profile and CRT port.
4. Copy `CRT-Settings-Backup` and `roms` back into `/userdata`.
5. In CRT Mode, run the script and press **4**.

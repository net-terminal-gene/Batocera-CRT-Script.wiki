# Upgrading Batocera

> [!CAUTION]
> Flash a new image. Leave **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS** alone.
>
> Never turn on **EmulationStation > MAIN MENU > UPDATES & DOWNLOADS > ARCHITECTURE UPDATE (X86-64-V3)**, even if you are already on that Batocera version. That update enables Wayland, disables all CRT usage, and can cause problems reinstalling the CRT Script.

This page is for any Batocera older than v44. The same steps apply the next time you move to a newer image.

The easy way to keep your games is a second drive for ROMs. v43 and v44 include [Batocera Storage Manager](https://wiki.batocera.org/storage_manager). It uses MergerFS to show every merged drive as one `/userdata/roms` library. Flashing the Batocera drive does not touch the ROM drive. On a version older than v43, copy the ROM folders onto the second drive yourself. The merge prompt is there after v44 boots.

Storage Manager covers ROMs only. BIOS files, saves, themes, and `/userdata/system` stay on the Batocera drive. `/etc/switchres.ini` is on the system overlay, so a flash removes that too. Copy those aside before you flash.

## Two drives

Use this when you can plug in a USB disk, SSD, or a second internal drive.

### Put the games on the other drive

1. Boot the system you have now. Plug in the ROM drive.
2. A blank disk can be prepared with **Format & Merge**. That erases the disk you select. It creates a `roms` folder and the system folders. It does not copy your games.
3. A drive that already has files must have this layout. `roms` sits at the root of the drive:

```
Drive
└── roms
    ├── nes
    ├── snes
    └── psx
```

`Drive/Batocera/roms` is not picked up. When Batocera sees a root `roms` folder, it asks to merge the drive.

4. Copy the games onto that drive. After the first merge, the games that were already on the Batocera disk live in `/userdata/.roms_base`. The second drive is mounted under `/media`, using its label. Copy from the internal folder to the second drive:

```bash
rsync -a /userdata/.roms_base/ /media/YOUR_LABEL/roms/
```

Replace `YOUR_LABEL` with the name you see under `/media`. If you have not merged yet, the internal games are still in `/userdata/roms`. Copy that folder instead.

5. In EmulationStation, confirm a game from the second drive launches. Then the copies still sitting in `/userdata/.roms_base` can be removed. Those copies die with the flash.

Format & Merge and the merge prompt are documented on the [Storage Manager page](https://wiki.batocera.org/storage_manager).

### Copy what the flash will erase

Copy these off the Batocera disk, onto the ROM drive (outside `roms`) or onto a computer:

- `/userdata/bios`
- `/userdata/saves`
- `/etc/switchres.ini`
- `/userdata/system/es.arg.override`

Geometry details are on [Backup and Restore to Factory HD Mode](Backup-and-Restore-to-Factory-HD-Mode). If you edited `switchres.ini` by hand, run `batocera-save-overlay` before copying it.

### Flash v44

1. Shut down.
2. Unplug the ROM drive. Flash only the Batocera drive. A flash writes the whole disk you point it at.
3. Use the v44 image from [Which Batocera image to download](Home#4-which-batocera-image-to-download).
4. Boot with the ROM drive still unplugged.
5. Install the CRT script again. x86_64 uses [X11 Exclusive Installation](X11-Exclusive-Installation). Zen3 uses [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)).
6. Put `switchres.ini` and `es.arg.override` back only after the CRT script has finished. The script replaces both files during that run. Restore steps are on the [backup page](Backup-and-Restore-to-Factory-HD-Mode).
7. Copy `bios` and `saves` back to `/userdata/bios` and `/userdata/saves`.
8. Plug in the ROM drive and accept the merge. The games show up again.

## One drive

The flash erases that drive, including ROMs, BIOS files, saves, and the CRT script.

1. From the system you have now, copy these to a computer:
   - `/userdata/roms`
   - `/userdata/bios`
   - `/userdata/saves`
   - `/etc/switchres.ini`
   - `/userdata/system/es.arg.override`
2. Shut down and flash the v44 image from [Which Batocera image to download](Home#4-which-batocera-image-to-download).
3. Boot and install the CRT script again. x86_64 uses [X11 Exclusive Installation](X11-Exclusive-Installation). Zen3 uses [Dual-Boot Installation (Zen3 Wayland + X11)](Dual%E2%80%90Boot-Installation-(Zen3-Wayland---X11)).
4. Put the two geometry files back only after the CRT script has finished. The script replaces both files during that run. Steps are on [Backup and Restore to Factory HD Mode](Backup-and-Restore-to-Factory-HD-Mode).
5. Copy `roms`, `bios`, and `saves` back into `/userdata`.

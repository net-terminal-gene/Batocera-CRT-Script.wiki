# Backup and Restore to Factory HD Mode

The geometry tools write two files. Nothing in the docs told you to copy both of them before a Batocera update. This page is that.

## Back up your geometry

Switchres geometry is saved to:

`/etc/switchres.ini`

That file lives in the Batocera system overlay. A Batocera update replaces it. Copy it onto userdata first:

```bash
cp /etc/switchres.ini /userdata/system/switchres.ini.backup
```

If you edited `switchres.ini` yourself, run `batocera-save-overlay` before that copy. Otherwise the copy can be an older saved version.

EmulationStation geometry is saved to:

`/userdata/system/es.arg.override`

A normal Batocera update leaves userdata in place, so this file usually survives. Running the CRT script again deletes it. Copy it before you run the script again:

```bash
cp /userdata/system/es.arg.override /userdata/system/es.arg.override.backup
```

## Put the backups back

> [!CAUTION]
> Wait until the CRT script has finished. Copying these files back before that run does not stick. The script replaces `/etc/switchres.ini` and `/userdata/system/es.arg.override` while it installs.

Do this after the update, once the CRT script is installed again:

```bash
cp /userdata/system/switchres.ini.backup /etc/switchres.ini
batocera-save-overlay
cp /userdata/system/es.arg.override.backup /userdata/system/es.arg.override
reboot
```

## Restore to stock

This removes the CRT script. It is not how you keep geometry. Copy the two files above first if you might want them later.

From an SSH session, run the installer again:

> [!CAUTION]
> **Beta testing only.** This installs the `feat/v44-install-review` branch. It is not the release on `main`.

```bash
bash <(curl -Ls https://raw.githubusercontent.com/net-terminal-gene/Batocera-CRT-Script/feat/v44-install-review/scripts/install-feat-v44-install-review.sh | sed 's/\r$//')
```

If the script is already on the machine, you can run that copy instead:

```bash
cd /userdata/system/Batocera-CRT-Script/Batocera_ALLINONE
chmod 755 Batocera-CRT-Script-v44.sh
./Batocera-CRT-Script-v44.sh
```

When it says a backup was found:

- Press Enter or 1 to run the installer again.
- Press 2 for **Restore to stock Batocera**.

Press 2. The installer puts back the boot files it saved on the first install and removes the CRT script. Games and save files are not deleted. `es.arg.override` is deleted. Reboot when it asks.

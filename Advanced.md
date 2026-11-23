# Advanced

Quick Start gets the CRT signal on screen. The sidebar sections below are everything after that. Open [CRT Tools Guide](CRT-Tools-Guide) first if the picture is on but the size or position is off.

## Tools

Pages for the things you run from EmulationStation or the desktop after install.

- **[CRT Tools Guide](CRT-Tools-Guide)** covers the grid, geometry, and EmulationStation centering tools, and the order to use them.
- **[HD/CRT Mode Switcher](HD-CRT-Mode-Switcher)** switches between an HD display and the CRT.
- **Geometry and centering** pages are the manual versions of those CRT tools: [How to Adjust Geometry Manually](How-to-adjust-the-Geometry-manually) and [Emulation Station Scaling and Centering](Emulation-Station-scaling-and-centering).
- **GunCon2** pages calibrate that lightgun, then cover micro-calibration and the shader.
- **Handheld scaling** pages are for a built-in screen: the overlays tool, and the same setup done by hand.

## Mode switching

How a resolution gets chosen while a game is running. [How Mode Switching Works](How-Mode-Switching-Works-(Switchres,-RetroArch,-GroovyMAME)) is the overview. The interlace page is the amdgpu-specific limit.

## Emulators and settings

Per-system settings, run-ahead, RetroArch geometry, and the cases where mode switching should be turned off or overridden.

## Geometry and resolution

`videomodes.conf` entries, plus resolution notes for Wine, Steam, 3DS, and PSX. These are config pages. The on-screen tools live under Tools.

## Signal and display theory

Names for the signals, how SCART blanking and sync differ from an RGB-modded set, why 24-bit color matters, and the composite-blending shader. [Why HDMI is not used for CRT output](Why-HDMI-Is-Not-Used-for-CRT-Output) is the short version of why the CRT port is VGA, DVI-I, or DisplayPort.

## Extras

Optional: MAME INI overrides, Flatpak vsync, VNC, and multimedia keys.

## Troubleshooting

[Troubleshooting FAQ](Troubleshooting-FAQ) lists common problems with what you see, why it happens, and the fix. It starts with storage, such as CRT Tools disappearing when a merged drive is removed.

## Backup and Restore to Factory HD Mode

[Backup and Restore to Factory HD Mode](Backup-and-Restore-to-Factory-HD-Mode) is where the geometry files live, and how to copy them before a Batocera update. The same page explains how to remove the CRT script and restore stock Batocera.

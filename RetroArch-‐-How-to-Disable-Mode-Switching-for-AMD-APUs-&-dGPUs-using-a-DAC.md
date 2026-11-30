# RetroArch - How to Disable Mode Switching for AMD APUs & dGPUs using a DAC

This guide explains how to use a custom `switchres.ini` override to reduce or prevent unwanted in-game Switchres mode changes in RetroArch, by restricting the requested output mode for specific content.

This can be useful on some **AMD APUs and dGPUs when using a digital-to-analog converter (DAC)**, where changing modelines may cause screen flicker, sync loss, a temporary black screen, or other display issues.

**This is an optional troubleshooting workaround, not a requirement for using a DAC.** Keep normal dynamic CRTSwitchRes enabled on a working setup, including setups using the preferred [njz3 DP2VGA (RTD2166-CG)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3)) or the supported CableDeconn, Cable Matters 102026 and biaze ZH277 adapters.

Use the most specific override necessary. Forcing a fixed output trades some original timing accuracy for fewer transitions; games that normally change between progressive and interlaced modes or different refresh rates may no longer reproduce all of their original video modes.

For the full override system and priority order, see:

➡️ [Switchres.ini Overrides for RetroArch](Switchres.ini-Overrides-for-RetroArch)

---

## Concept

Normally, Switchres can generate or select a video mode based on the game being launched.

For most CRT setups, this is useful and should remain the default. The GPU and driver generate the CRT timings; a DisplayPort-to-VGA DAC converts the signal to analog RGB without performing scan-rate conversion. A delay during a mode change is not the same as input lag during stable gameplay.

For the complete switching process, including emulator, driver, DAC and CRT synchronization, see [How Mode Switching Works](How-Mode-Switching-Works-(Switchres,-RetroArch,-GroovyMAME)).

However, some AMD + DAC setups may behave better if a game or group of games is forced to use a fixed output mode instead of letting Switchres dynamically change to another mode.

The idea is simple:

1. Create a RetroArch override.
2. Create a matching `.switchres.ini` override file.
3. Add only the Switchres options needed to force the desired output mode.

The `.switchres.ini` file must be placed in the RetroArch config override folder, not inside the ROM folder.

Example RetroArch config folder:

```text
/userdata/system/configs/retroarch/config/<core_name>/
```

Example Switchres override file:

```text
/userdata/system/configs/retroarch/config/<core_name>/<override_name>.switchres.ini
```

---

## Before Applying an Override

- Confirm that your GPU, driver and DAC are supported. See [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs) and [Digital to Analog (DAC)](Digital-to-Analog-(DAC)).
- Check whether the problem occurs only during mode transitions, or also while a stable mode is active. Persistent loss of sync, incorrect timings, cable problems or unstable power should be investigated separately.
- Keep CRTSwitchRes enabled and retain the appropriate monitor profile. The examples below assume an already working CRT Script setup with support for game or directory Switchres overrides.
- Do not bypass monitor ranges or frequency protection to force a mode. Read [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety). [VideoAmp](VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID) can provide horizontal frequency protection on all outputs when enabled and configured, but does not convert unsupported timings into safe ones.
- If the issue is specifically a minimum pixel clock limitation, investigate a suitable super resolution or `dotclock_min` setting before forcing a fixed height. No single minimum pixel clock value is appropriate for every setup.

## Which Override Method Should You Use?

Use the method that matches what you want to control:

```text
One specific game        -> Save Game Overrides
Several games in a folder -> Save Content Directory Overrides
Whole RetroArch core      -> Core-wide Switchres override
All RetroArch cores       -> Global RetroArch Switchres override
```

For this guide, the two most useful methods are:

- **Per-game override** for one specific problem game.
- **Folder-based override** for several games that should share the same fixed mode.

---

## Full Copy vs Minimal Override Files

You can copy `/etc/switchres.ini` as a starting point, but this is not required.

A `.switchres.ini` override can be very small and only include the settings you want to change.

Example minimal override:

```ini
user_mode 2560x240
interlace 0
```

A complete baseline configuration is still required. In the normal Batocera CRT Script setup, the system defaults are provided by:

```text
/etc/switchres.ini
```

The specific override changes the options it contains. Other active settings still matter, including any applicable RetroArch or Switchres configuration. Refer to the linked override guide for precedence; do not assume that a higher-level override has been removed just because a game override exists.

This makes small game or folder overrides cleaner and easier to maintain.

### What These Settings Actually Do

| Setting | Effect |
|---|---|
| `user_mode 2560x240` | Requests a fixed horizontal width of 2560 and active height of 240. Refresh rate is not explicitly fixed. |
| `interlace 0` | Disallows interlaced modes. |
| `interlace 1` | Allows interlaced modes when supported; does not force interlace by itself. |
| `user_mode 2560x240@60` | Example of an explicit width, height and refresh request, only for a display and configuration that support that timing. |
| `modeline_generation 0` | Disables on-the-fly modeline generation, not all mode switching. Existing modes can still be selected. Not required for this workaround. |

Switchres accepts `user_mode` in the form `width x height @ refresh`, with unspecified components or zero used as wildcards. The two-line example fixes the requested dimensions and disallows interlace, but refresh-rate changes may still occur. If a game genuinely requires one fixed refresh rate as well, select an appropriate supported rate based on the game and CRT, then verify the actual modeline. Do not force 60 Hz for every game (particularly 50 Hz content).

The `2560` width is a super resolution: more horizontal samples, not extra source detail or a wider physical CRT picture. See the [super-resolution explanation](How-Mode-Switching-Works-(Switchres,-RetroArch,-GroovyMAME)) for the sampling-grid illustration.

Reference: [Upstream Switchres configuration](https://github.com/antonioginer/switchres/blob/master/switchres.ini).

---

# Recommended Method: Disable Mode Switching for One Game

Use this method if only one game needs a fixed Switchres output mode.

In this example, we use:

- **System:** PlayStation
- **Core:** `PCSX-ReARMed`
- **Game:** `Castlevania - Symphony of the Night (USA)`
- **Wanted output mode:** `2560x240`

---

## 1. Select the Correct Core in EmulationStation

In EmulationStation, make sure the game is using the correct RetroArch core.

For this example:

```text
PCSX-ReARMed
```

---

## 2. Start the Game

Launch the game from EmulationStation.

Example:

```text
Castlevania - Symphony of the Night (USA)
```

---

## 3. Open the RetroArch Quick Menu

While the game is running, open the RetroArch Quick Menu.

Usually this is done with:

```text
[HOTKEY] + South Button
```

or with a keyboard:

```text
Shift + F1
```

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu.png" width="256"/>

---

## 4. Save a Game Override

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu_Overrides.png" width="256"/>

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu_Overrides_Save_Game_Overrides.png" width="256"/>

Navigate to:

```text
Overrides -> Save Game Overrides
```

This creates or updates a game-specific RetroArch override file. If a game override already exists, back it up before saving or editing it; it may contain settings unrelated to Switchres.

For this example, RetroArch creates:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).cfg
```

---

## 5. Exit the Emulator

Exit the game and return to EmulationStation or terminal/SSH.

---

## 6. Create the Matching `.switchres.ini` File

Create a matching `.switchres.ini` file with the same base name as the `.cfg` file.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).switchres.ini
```

You can create it manually, or from SSH/terminal:

```bash
nano "/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).switchres.ini"
```

If a matching `.switchres.ini` already exists, back it up and edit only the relevant keys, retaining any existing geometry or other settings. Add the requested Switchres mode you want.

Example for a 240p super resolution:

```ini
user_mode 2560x240
interlace 0
```

---

## 7. Remove the RetroArch `.cfg` File if It Is Not Needed

If the `.cfg` file was newly created solely to identify the matching filename and contains no settings you need, you can remove it afterwards. Do not delete a pre-existing game override; keep it if you are unsure. The `.switchres.ini` is a separate file.

Example command:

```bash
rm "/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).cfg"
```

This keeps the game-specific `switchres.ini` override, but removes the unnecessary RetroArch settings override.

> If you also want RetroArch settings to apply to this game, keep the `.cfg` file and edit it instead of deleting it.

---

## Result

The game now has its own Switchres override requesting fixed output dimensions and progressive modes:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).switchres.ini
```

Only this game is targeted by this override. Relaunch it and verify the selected mode and the transitions that previously caused problems. A refresh-rate change or an initial mode change when launching or exiting can still occur.

---

# Optional Method: Disable Mode Switching for a Folder of Games

Use this method if several games should use the same fixed output mode.

This is useful if you want to group games by output height, for example:

```text
224_no_mode_switch
240_no_mode_switch
448_no_mode_switch
478_no_mode_switch
480_no_mode_switch
```

Example ROM folders:

```text
/userdata/roms/psx/240_no_mode_switch/YourGame.bin
/userdata/roms/psx/224_no_mode_switch/AnotherGame.bin
```

---

## 1. Create a ROM Sub-Folder

Create a folder under your ROM system folder.

Example:

```text
/userdata/roms/psx/240_no_mode_switch
```

---

## 2. Move the Games into the Folder

Place the games that should use the same output mode inside that folder. Keep multi-file games (such as `.cue` and associated `.bin` tracks) and playlists together and update relative paths if necessary. Back up any existing metadata or configuration before moving content. Per-game overrides are preferable if moving the content would disrupt an existing library.

Example:

```text
/userdata/roms/psx/240_no_mode_switch/Game1.bin
/userdata/roms/psx/240_no_mode_switch/Game2.bin
```

After moving games into new folders, refresh or re-scan your game list in EmulationStation if needed.

---

## 3. Start a Game from the Folder

Launch one game from:

```text
/userdata/roms/psx/240_no_mode_switch
```

---

## 4. Save a Content Directory Override

Open the RetroArch Quick Menu and navigate to:

```text
Overrides -> Save Content Directory Overrides
```

RetroArch will create or update a folder-based override file. Back up any existing `.cfg` or `.switchres.ini` for that folder first.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.cfg
```

The important part is the base filename:

```text
240_no_mode_switch
```

The matching Switchres override must use the same base filename:

```text
240_no_mode_switch.switchres.ini
```

---

## 5. Exit the Emulator

Exit the game and return to EmulationStation or terminal/SSH.

---

## 6. Create the Matching Folder `.switchres.ini`

Create this file:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.switchres.ini
```

Example command:

```bash
nano "/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.switchres.ini"
```

Example content for forcing a 240p super resolution:

```ini
user_mode 2560x240
interlace 0
```

---

## 7. Remove the Generated `.cfg` File if It Is Not Needed

If the `.cfg` file was newly created solely to identify the matching filename and contains no settings you need, you can remove it afterwards. Keep a pre-existing folder override or any override whose contents you are unsure about.

Example command:

```bash
rm "/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.cfg"
```

This keeps the folder-based Switchres override, but removes the unnecessary RetroArch settings override.

> If you also want RetroArch settings to apply to this folder, keep the `.cfg` file and edit it instead of deleting it.

---

## Result

All games launched from:

```text
/userdata/roms/psx/240_no_mode_switch
```

will use:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.switchres.ini
```

Games outside that folder will continue using the normal Switchres behavior, unless another more specific override exists.

---

# How to Find the Correct Resolution

Before creating a fixed override, it is useful to check what resolution Switchres normally selects for the game.

1. Launch the game normally.
2. Exit the game.
3. Check the logs:

```text
/userdata/system/logs/es_launch_stdout.log
/userdata/system/logs/es_launch_stderr.log
```

Look for Switchres messages similar to:

```text
Switchres: modeline generated for 320x240@60.000
```

Use the detected height when deciding which output mode to request. Check the reported refresh rate, scan type, horizontal frequency and the actual applied mode as well. The requested game resolution and the selected output modeline are not necessarily identical.

For games that switch modes during gameplay, inspect logs from a session that includes the problematic transitions rather than just startup. A successful modeline calculation is not proof that the display driver applied it or that the CRT synchronized.

Example:

```text
320x240 -> user_mode 2560x240
320x224 -> user_mode 2560x224
```

---

# Example Fixed Modes

These are example starting points for common 15 kHz output heights, not universal safe modelines. They assume a suitable 15 kHz monitor profile, supported hardware and a CRT that accepts the resulting scan timing. The examples do not fix the refresh rate. For 31 kHz PC CRTs or other displays, consult the applicable monitor profile and specifications instead of copying these 15 kHz examples blindly.

## 224p

```ini
user_mode 2560x224
interlace 0
```

## 240p

```ini
user_mode 2560x240
interlace 0
```

## 448i

```ini
user_mode 2560x448
interlace 1
```

## 478i

```ini
user_mode 2560x478
interlace 1
```

## 480i

```ini
user_mode 2560x480
interlace 1
```

> For progressive modes such as 224p and 240p, `interlace 0` is normally correct.
>
> For interlaced modes such as 448i, 478i, or 480i, do **not** use `interlace 0`, because that would prevent Switchres from using interlaced output.
>
> `interlace 1` permits interlace; the selected monitor profile, GPU, driver and mode selection determine whether an interlaced mode is actually used. Verify the selected scan type in the logs. These heights describe active image lines, not the total lines including blanking.

---

# Important Path Reminder

The `.switchres.ini` override file must be placed in the RetroArch config override folder:

```text
/userdata/system/configs/retroarch/config/<core_name>/
```

Do **not** place it inside the ROM folder.

Correct:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.switchres.ini
```

Incorrect:

```text
/userdata/roms/psx/240_no_mode_switch/240_no_mode_switch.switchres.ini
```

---

# Notes and Troubleshooting

## The Filename Must Match the RetroArch Override Name

If RetroArch creates:

```text
240_no_mode_switch.cfg
```

Then the Switchres override must be:

```text
240_no_mode_switch.switchres.ini
```

If RetroArch creates:

```text
Castlevania - Symphony of the Night (USA).cfg
```

Then the Switchres override must be:

```text
Castlevania - Symphony of the Night (USA).switchres.ini
```

The base filename must match exactly.

---

## The Core Folder Name Must Be Correct

The file must be placed inside the correct RetroArch core folder.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/
```

Other cores will use different folder names.

---

## Use Minimal Overrides When Possible

For this specific use case, a minimal override is often easier than copying the full `/etc/switchres.ini`.

Example:

```ini
user_mode 2560x240
interlace 0
```

This keeps the override easy to read and reduces the chance of accidentally changing unrelated Switchres options.

---

## Use Folder Overrides for Multiple Games

Do not create separate per-game overrides for many games if they all need the same fixed mode.

Instead, place them in a folder such as:

```text
/userdata/roms/psx/240_no_mode_switch
```

Then use one matching folder override:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/240_no_mode_switch.switchres.ini
```

---

## Verify the Override and Restore Normal Mode Switching

1. Exit and relaunch the game after editing its override file.
2. Confirm that the intended core and override filename match. Inspect the launch logs for the requested and selected modes, including refresh rate and interlace status.
3. Reproduce the original problem and check that gameplay, menus, geometry, aspect ratio and synchronization remain acceptable. Check that the frontend's original mode is restored when exiting.
4. If the override does not help, or introduces unwanted scaling or refresh compromises, revert it instead of applying it to more games.

To disable an override temporarily, exit RetroArch and rename only the relevant `.switchres.ini` file, keeping it as a backup. Example for the game above (choose a different backup filename if this one already exists):

```bash
mv -i "/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).switchres.ini" "/userdata/system/configs/retroarch/config/PCSX-ReARMed/Castlevania - Symphony of the Night (USA).switchres.ini.disabled"
```

Relaunch the game. The remaining applicable folder, core, global or system configuration will be used. If one of those also forces a mode, normal dynamic switching will not necessarily return until that override is addressed. Restore any original `.cfg` or `.switchres.ini` backup if you changed a pre-existing configuration. Do not delete unrelated overrides or modify `/etc/switchres.ini` globally just to fix one game.

## Trade-offs of Fixed Output

- A fixed progressive mode may require interlaced menus or high-resolution content to be scaled down or otherwise adapted by the emulator.
- A fixed interlaced mode can change the look of originally progressive gameplay and introduce visible interlace flicker.
- A forced refresh rate can compromise frame pacing or synchronization if it differs from the game's intended rate.
- A fixed width and height can reduce in-game mode changes but cannot guarantee seamless transitions, eliminate all blanking, or repair a hardware or driver fault.

# Final Result

You can now disable or reduce unwanted Switchres mode switching at the level you need:

```text
One problem game       -> game-specific .switchres.ini
Several similar games  -> folder-specific .switchres.ini
Whole core             -> core-wide .switchres.ini
All RetroArch cores    -> global RetroArch switchres.ini
```

This gives fine control over AMD APU and dGPU setups using a DAC, without forcing the same output mode globally for every RetroArch game. Keep dynamic mode switching as the normal workflow and apply a fixed-mode override only where it provides a practical benefit.

---

## Related Wiki Pages

- [Digital to Analog (DAC)](Digital-to-Analog-(DAC))
- [DP2VGA - DisplayPort to VGA DAC (njz3)](DP2VGA-%E2%80%90-DisplayPort-to-VGA-DAC-(njz3))
- [How Mode Switching Works (Switchres, RetroArch, GroovyMAME)](How-Mode-Switching-Works-(Switchres,-RetroArch,-GroovyMAME))
- [Switchres.ini Overrides for RetroArch](Switchres.ini-Overrides-for-RetroArch)
- [Supported AMD dGPUs & APUs](Supported-AMD-dGPUs-&-APUs)
- [Warning: Unsupported Scan Rates & CRT Hardware Safety](%E2%9A%A0%EF%B8%8F-Warning:-Unsupported-Scan-Rates-&-CRT-Hardware-Safety)

# RetroArch - CRT Switchres - Geometry Adjustments

This page explains how to make small CRT geometry adjustments directly from RetroArch using the **CRT SwitchRes** menu.

These adjustments can be useful when a game is slightly too wide, shifted too far left or right, or vertically off-center.

Common examples are some arcade ports on the Sony PlayStation, such as:

- `Street Fighter Alpha 2`
- `Street Fighter Alpha 3`

In some cases, important artwork, health bars, or HUD elements can be slightly over-scanned or cut off. Small geometry adjustments can help correct this without changing the main CRT setup for every game.

---

## Before You Begin

If your CRT has already been adjusted correctly using the main CRT tools, you usually do **not** need to change these settings.

Start here first:

➡️ [CRT Tools Guide](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/CRT-Tools-Guide)

Also read:

➡️ [CRT Tools Guide - Preserve CRT Range for In-Game Adjustments](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/CRT-Tools-Guide#-preserve-crt-range-for-in-game-adjustments)

If your CRT range has already been pushed too far, RetroArch / Switchres may not have enough room left to adjust the image further. In that case, you may reach a limit where the image cannot be moved or resized more in that direction.

---

## What Can Be Adjusted?

The RetroArch CRT SwitchRes menu can be used for small on-the-fly adjustments:

```text
Horizontal Size
Horizontal Centering
Vertical Centering
```

These correspond to the same kind of geometry options used by Switchres:

```ini
h_size
h_shift
v_shift
```

### Important Limitation

Vertical **centering** can be adjusted, but vertical **size** cannot be adjusted through these software options.

If the picture is too tall or too short, that normally needs to be corrected with your CRT service menu or hardware controls.

---

## Which Method Should You Use?

Use the method that matches what you want to adjust:

```text
One specific game         -> Save Game Overrides
Several games in a folder -> Save Content Directory Overrides
Manual Switchres file     -> Use a .switchres.ini override
```

For most users, the easiest method is:

```text
RetroArch CRT SwitchRes menu -> Adjust geometry -> Save Game Overrides
```

This stores the geometry changes inside the normal RetroArch `.cfg` override file.

---

## Important Difference Between `.cfg` and `.switchres.ini`

This page mainly covers **RetroArch menu-based geometry adjustments**.

When you adjust geometry from the RetroArch menu and save an override, the changes are stored in a RetroArch `.cfg` file.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Street Fighter Alpha 3 (USA).cfg
```

Do **not** delete this `.cfg` file if you want the RetroArch menu-based geometry changes to remain saved.

This is different from the workflow on the `switchres.ini` override page, where the `.cfg` file may only be used temporarily to discover the correct filename for a matching `.switchres.ini` file.

For more information about `.switchres.ini` override files, see:

➡️ [Switchres.ini Overrides for RetroArch](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Switchres.ini-Overrides-for-RetroArch)

---

# Recommended Method: Adjust Geometry for One Game

Use this method if only one game needs slightly different geometry.

In this example, we use:

- **System:** PlayStation
- **Core:** `PCSX-ReARMed`
- **Game:** `Street Fighter Alpha 3 (USA)`

---

## 1. Start the Game

Launch the game from EmulationStation.

Example:

```text
Street Fighter Alpha 3 (USA)
```

---

## 2. Open the RetroArch Quick Menu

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

## 3. Exit Back to the RetroArch Main Menu

From the Quick Menu, go back until you reach the main RetroArch menu.

---

## 4. Open the Video Settings

Navigate to:

```text
Settings -> Video
```

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_MAIN_MENU.png" width="256"/>

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Settings_Video.png" width="256"/>

---

## 5. Open the CRT SwitchRes Menu

Navigate to:

```text
Settings -> Video -> CRT SwitchRes
```

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Settings_Video_CRT_Switchres.png" width="256"/>

---

## 6. Leave the Main CRT SwitchRes Settings Alone

In this menu, do **not** change these settings unless you know exactly why you are changing them:

```text
CRT SwitchRes            -> INI
Use High Resolution Menu -> ON
Custom Refresh Rate      -> OFF
CRT Super Resolution     -> NATIVE
```

### What These Settings Do

| Setting | Recommended Value | Explanation |
| --- | --- | --- |
| **CRT SwitchRes** | `INI` | Uses Switchres with the settings from `/etc/switchres.ini` or a matching `.switchres.ini` override. |
| **Use High Resolution Menu** | `ON` | Keeps the RetroArch menu easier to read by using a more menu-friendly resolution. |
| **Custom Refresh Rate** | `OFF` | Not needed for this geometry workflow. Leave it off. |
| **CRT Super Resolution** | `NATIVE` | Lets Switchres use the normal configuration from `/etc/switchres.ini` or a matching override file. |

For this page, you only need the geometry controls lower in the CRT SwitchRes menu.

---

# On-the-Fly Geometry Adjustments

Adjust only one setting at a time and use small changes.

---

## Horizontal Size

Use this to make the image wider or narrower.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Settings_Video_CRT_Switchres_Horizontal_Size.png" width="256"/>

This is useful when the image is slightly too wide or too narrow.

Equivalent Switchres setting:

```ini
h_size
```

---

## Horizontal Centering

Use this to move the image left or right.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Settings_Video_CRT_Switchres_Horizontal_Centering.png" width="256"/>

Equivalent Switchres setting:

```ini
h_shift
```

---

## Vertical Centering

Use this to move the image up or down.

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Settings_Video_CRT_Switchres_Vertical_Centering.png" width="256"/>

Equivalent Switchres setting:

```ini
v_shift
```

---

## Example Adjustment Ranges for a 15 kHz Consumer CRT

These are typical small adjustment ranges:

```text
H-Size Positive: 1.0 -> 1.1 / 1.12
H-Size Negative: 1.0 -> 0.99 / 0.94
H-Shift Right:   0 -> 25
H-Shift Left:    0 -> -25
V-Shift Up:      0 -> -9
V-Shift Down:    0 -> 9
```

These are only starting points.

Values outside these ranges may not work correctly, depending on your CRT range, generated modeline, and display.

---

# Save the Geometry Changes for One Game

After the image looks correct, save the settings as a game override.

---

## 1. Go Back to the RetroArch Quick Menu

Return to the RetroArch Quick Menu.

---

## 2. Open the Overrides Menu

Navigate to:

```text
Overrides
```

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu_Overrides.png" width="256"/>

---

## 3. Save a Game Override

Select:

```text
Overrides -> Save Game Overrides
```

<img src="https://github.com/Redemp/Redemp-Batocera-CRT-Script-wiki-repository/blob/main/wiki_page/RetroArch_Quick_Menu_Overrides_Save_Game_Overrides.png" width="256"/>

This creates a game-specific RetroArch override file.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Street Fighter Alpha 3 (USA).cfg
```

Generic path:

```text
/userdata/system/configs/retroarch/config/<core_name>/<game_name>.cfg
```

---

## 4. Keep the `.cfg` File

Because this method saves RetroArch menu settings, you must keep the `.cfg` file.

Do **not** delete it unless you want to remove the saved geometry adjustment.

---

## Result

The geometry adjustment now applies only to that specific game.

Other games using the same core will continue using the normal geometry unless they also have their own override.

---

# Optional Method: Adjust Geometry for a Folder of Games

Use this method if several games need the same geometry adjustment.

This can be useful for groups of games that share similar overscan behavior.

Example:

```text
/userdata/roms/psx/capcom
```

Possible use cases:

- A `capcom` folder for Capcom arcade ports.
- A `fighting_games` folder for games with similar HUD placement.
- A `wide_adjust` folder for games that need a slightly smaller horizontal size.

---

## 1. Create a ROM Sub-Folder

Example:

```text
/userdata/roms/psx/capcom
```

---

## 2. Move the Games into the Folder

Example:

```text
/userdata/roms/psx/capcom/Street Fighter Alpha 2.bin
/userdata/roms/psx/capcom/Street Fighter Alpha 3.bin
```

After moving games into new folders, refresh or re-scan your game list in EmulationStation if needed.

---

## 3. Start a Game from the Folder

Launch one game from the folder.

Example:

```text
/userdata/roms/psx/capcom
```

---

## 4. Adjust the Geometry

Use the same RetroArch CRT SwitchRes geometry menu described above:

```text
Settings -> Video -> CRT SwitchRes
```

Adjust:

```text
Horizontal Size
Horizontal Centering
Vertical Centering
```

---

## 5. Save a Content Directory Override

After the image looks correct, go back to the RetroArch Quick Menu and select:

```text
Overrides -> Save Content Directory Overrides
```

RetroArch will create a folder-based override file using the ROM folder name.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/capcom.cfg
```

Generic path:

```text
/userdata/system/configs/retroarch/config/<core_name>/<folder_name>.cfg
```

---

## 6. Keep the Folder `.cfg` File

Because this method saves RetroArch menu settings, you must keep the folder `.cfg` file.

Do **not** delete it unless you want to remove the saved folder-wide geometry adjustment.

---

## Result

All games launched from:

```text
/userdata/roms/psx/capcom
```

will use the saved geometry adjustment from:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/capcom.cfg
```

Games outside that folder will continue using the normal geometry unless another more specific override exists.

---

# Optional Manual Method: Use a `.switchres.ini` Geometry Override

You can also adjust geometry manually using a `.switchres.ini` override file.

This is useful if you prefer editing files directly, or if you want a clean minimal override that only contains geometry settings.

Example minimal per-game geometry override:

```ini
h_size                    1.1
h_shift                   10
v_shift                   -3
```

Example per-game path:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/Street Fighter Alpha 3 (USA).switchres.ini
```

Example folder-based path:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/capcom.switchres.ini
```

For the full `.switchres.ini` override workflow, see:

➡️ [Switchres.ini Overrides for RetroArch](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/Switchres.ini-Overrides-for-RetroArch)

---

# Override Priority Reminder

If several override types exist, the most specific one wins.

```text
One game        -> game override
Several games   -> folder override
Whole core      -> core override
All RA cores    -> global override
System default  -> /etc/switchres.ini
```

A game-specific override will take priority over a folder override.

---

# Notes and Troubleshooting

## I Saved the Override but Nothing Changed

Make sure you saved the correct override type:

```text
One game only        -> Save Game Overrides
Several games/folder -> Save Content Directory Overrides
```

Also make sure the game is still using the same RetroArch core. Overrides are stored inside the core folder.

Example:

```text
/userdata/system/configs/retroarch/config/PCSX-ReARMed/
```

If you change core, the override path changes too.

---

## I Deleted the `.cfg` File and Lost My Geometry Changes

That is expected.

RetroArch menu-based geometry adjustments are saved inside the `.cfg` override file.

If you delete the `.cfg`, you delete the saved RetroArch settings.

This is different from a `.switchres.ini` override workflow, where a `.cfg` file may only be used temporarily to create the matching filename.

---

## I Cannot Move the Image Further

You may have reached the limit of your CRT range or modeline.

If this happens, go back to the main CRT geometry setup and check that you preserved enough range for in-game adjustments:

➡️ [CRT Tools Guide - Preserve CRT Range for In-Game Adjustments](https://github.com/ZFEbHVUE/Batocera-CRT-Script/wiki/CRT-Tools-Guide#-preserve-crt-range-for-in-game-adjustments)

---

## The Image Needs Vertical Size Adjustment

Vertical size is not available through these software options.

You can adjust vertical centering, but not vertical size.

If the picture is too tall or too short, use your CRT service menu or hardware controls.

---

## I Want the Same Geometry for Many Games

Do not create separate game overrides for every game if they all need the same adjustment.

Use a ROM sub-folder and save a content directory override instead.

Example:

```text
/userdata/roms/psx/capcom
```

Then save:

```text
Overrides -> Save Content Directory Overrides
```

---

# Final Result

You can now adjust CRT geometry at the level you need:

```text
One problem game       -> Game override .cfg
Several similar games  -> Folder override .cfg
Manual Switchres setup -> .switchres.ini override
```

This gives you a clean way to fine-tune games that need small geometry corrections without changing your main CRT setup globally.

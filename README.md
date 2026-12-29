# Scroll Wheel Movement Speed Control 1.3.1

Scroll up to speed up or down to slow down in GTA VI Story Mode. Ten steps take you from a slow walk through a brisk walk, jog and run to a full sprint. Hold your usual sprint key to sprint immediately where the game allows it. Release it to return to your chosen pace.

## What changed in 1.3.1

- Keep adjusting your pace in mission areas while you have normal control.
- Addressed a possible cause of getting stuck walking after combat, even with a full speed bar.
- Improved detection of the speed bar shortcut and fixed missed scroll adjustments when reversing direction at either end of the range.

## Rebindable speed bar • Default `]`

**Press `]` (right square bracket) to toggle the speed bar.** The bar appears for 1.2 seconds when you scroll. Press once to hide it, scroll to check, and press again to show it. Walking and driving have separate visibility settings.

**Want another key?** Open `truekeys.ini` in the game folder. Under the existing `[options]` heading, add or edit one line. For example, use `walk_meter_key = F8` or `walk_meter_key = P` if that key is free. To restore `]`, use `walk_meter_key = RBracket`.

## Indoor sprinting and missions

Sprint assistance is on by default. It covers interiors and outdoor areas such as safe-house decks. Set `unrestricted_movement = off` under `[options]` to turn it off.

During detected missions the mod uses normal movement inputs and releases its speed limits and indoor sprint assistance. On-foot adjustment pauses when aiming, entering vehicles or using detected scripted interactions. The game can still limit your speed during combat and story sequences. The bars show your selected pace. Actual sprint speed can vary by location.

## Optional vehicle throttle

Vehicle control is **off by default**. Add `scroll_vehicle = on` under `[options]` for cars, motorcycles, bicycles and boats. Scroll to select 10% to 100% throttle even while coasting. Hold W or your usual accelerator to apply it. Release to coast.

Throttle starts at full power each session. Aircraft and passenger controls are excluded. Brake, reverse and boost bindings stay unchanged.

During ordinary movement, scrolling replaces weapon cycling on foot and, if enabled, while driving. You don’t need to unbind scrolling. Use the weapon wheel (Tab by default in TrueKeys) to switch weapons. Aiming, phone, menus and radio keep their usual scroll functions.

## Compatibility and credits

For Windows x64, GTA VI 1.0.2.1 and TrueKeys 0.6.3 in FidelityFX stand-in mode. No VISE, ViceHook or Simple Indoor Sprint required. This modified TrueKeys runtime also scales the Trigger Pressure display to 67%.

Based on FiveNine’s TrueKeys 0.6.3 and inspired by Juliet G’s Scroll Wheel Movement Speed Control for Red Dead Redemption 2. Developed by yaaawg with AI assistance. Released under GPL-3.0-only. Each download includes the corresponding source in Source.zip and build instructions in BUILD.md inside it.

# Installation

1. Close GTA VI. Confirm game build 1.0.2.1 and a working TrueKeys 0.6.3 FidelityFX stand-in installation. Official release https://github.com/FiveNine/truekeys/releases/tag/v0.6.3
2. Open the game folder containing game_scarlett_master.exe. Check that amd_fidelityfx_loader_xbox_original.dll is present. If missing, complete the official TrueKeys installation first.
3. Back up amd_fidelityfx_loader_xbox.dll and truekeys.ini outside the game folder. When upgrading from an earlier version, keep your original backup too. Disable Simple Indoor Sprint or similar sprint overrides to avoid conflicts.
4. Extract Scroll-Wheel-Walk-1.3.1.zip. Copy ONLY amd_fidelityfx_loader_xbox.dll into the game folder, replacing the file of the same name. Leave the _original.dll and your existing configuration alone. Source.zip is for developers.
5. Launch Story Mode. Select Run in the game’s movement settings for the full pace range. Scroll while moving on foot. Press `]` to toggle the indicator. You can rebind it below.

**No need to unbind weapon scrolling.** While adjusting pace or throttle, the mod handles the wheel automatically. Use your weapon wheel (Tab by default) to switch weapons.

## Rebind the speed bar • Default `]`

**No edit is needed for `]` (right square bracket).** To change the shortcut for both walking and driving, close the game and open the game folder’s `truekeys.ini` in a text editor.

1. Find the existing `[options]` section. Keep your other settings.
2. Find `walk_meter_key` or add it below that heading. Use only one entry. For F8, your existing section should include the following line. Do not add a second [options] heading.

```ini
[options]
walk_meter_key = F8
```

3. Replace `F8` with another unused TrueKeys key name, such as `P`, if preferred. Save the file and launch the game.
4. Scroll to show the bar, press the new key once, then scroll again. The bar should stay hidden. Press again to bring it back.

To restore **`]`**, set `walk_meter_key = RBracket` or remove the line. To unbind the shortcut, leave the value empty with `walk_meter_key =`.

The bar starts enabled and fades after 1.2 seconds. Toggle it separately on foot and while driving with vehicle control enabled. Trigger Pressure has its own display.

## Other settings

No configuration edits are required to upgrade from 1.3.0 or earlier. To customise the mod, edit the existing [options] section of the game-folder truekeys.ini with the game closed. Change existing entries instead of duplicating them.

- unrestricted_movement = off disables sprint assistance while keeping scroll pacing. The default is on. Mission safeguards still apply.
- scroll_vehicle = on enables vehicle throttle control. The default is off. Scroll with or without W held, then hold your accelerator to apply the selected level.
- scroll_walk = off disables on-foot scroll control and sprint assistance independently of vehicle throttle.

## Rollback

Close the game and restore the DLL and INI you backed up together. If returning to 1.2.1 manually, remove unrestricted_movement from the INI. Re-enable any previous sprint mod only after removing this version. An official TrueKeys update can replace this custom DLL. Check compatibility before updating.

# What's New in 1.3.1

## New Features

- Added indoor sprinting, allowing you to walk, jog, run and sprint inside buildings.
- Expanded movement freedom in normally restricted areas, such as the player's home and surrounding property.
- Added optional unrestricted movement, enabled by default.
- Added safeguards to preserve intended movement restrictions during missions and scripted interactions.

## Bug Fixes & Improvements

- Fixed an issue where entering highlighted mission areas could disable scroll-controlled movement.
- Addressed a potential cause of getting stuck walking after entering combat.
- Fixed an issue preventing sprint assistance while unarmed.
- Improved movement recovery following temporary interruptions to character movement.
- Improved detection of the HUD toggle key across different keyboard layouts.
- Fixed missed scroll inputs when changing direction at minimum or maximum speed.
- Improved consistency and accuracy across all ten movement speeds.
- Improved transitions between walking, aiming, scripted interactions and vehicles.

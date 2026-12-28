Scroll Wheel Movement Speed Control

Choose your pace with the mouse wheel in GTA VI Story Mode. Scroll up to speed up or down to slow down. Ten steps take you from a very slow walk through a brisk walk, jog and run to a full sprint.

Hold your usual sprint key to sprint immediately from any pace. Release it to return to your selected speed.

Press ] (right square bracket) on foot to toggle the subtle speed bar. It appears for 1.2 seconds when you change pace.

During ordinary on-foot keyboard play, scrolling replaces weapon cycling. Use your weapon wheel to switch weapons. Aim, phone and menus keep their usual wheel functions.

Optional vehicle throttle in 1.2.1

Vehicle control is off by default. To enable it, add scroll_vehicle = on under [options] in truekeys.ini. – Recommended!

While driving, scroll down for less power or up for more, with or without holding the accelerator. Your usual accelerator or pedal key (normally W) applies the selected power. Ten levels range from 10% to 100%, with a short smooth transition between levels. Release the accelerator to coast. With vehicle control enabled, the wheel adjusts throttle during ordinary driving. Radio, aiming and menus retain their wheel controls. Press ] while driving to toggle the vehicle bar independently.

The setting starts at full power each session and is shared between supported vehicles. It scales your existing throttle input, including any Trigger Pressure adjustment. Actual speed still depends on gearing, terrain and momentum.

Designed for cars, motorcycles, bicycles and boats. Aircraft and passenger controls are unchanged. The walking and vehicle features, including adjusting throttle while coasting in 1.2.1, have been tested in game. Some specific vehicle types tested were not recorded. Pedal and rowing actions may behave like buttons on some vehicles.

Walking improvements since 1.0.0

– Fixed the jump from walking straight to sprinting when scrolling up. You can reach jog and run without sprinting first.
– Expanded the speed range from eight to ten steps. Changes between walking and running speeds ease over 140 ms in either direction.
– Start at step four, a walking pace. The last step uses the game’s sprint action.

Compatibility

Requires an existing TrueKeys 0.6.3 FidelityFX stand-in installation. The walking feature was play-tested in 1.1.0 on Windows x64 with GTA VI 1.0.2.1 and VODKA 0.9.2. Use only with this game build. Other runners are untested. VISE and ViceHook are optional.

This modified TrueKeys runtime also scales the Trigger Pressure display to 67%. It replaces any other custom version of the same DLL. The game’s movement settings and scripted restrictions may affect speed.

Based on FiveNine’s TrueKeys 0.6.3 and inspired by Juliet G’s Scroll Wheel Movement Speed Control for Red Dead Redemption 2.

------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Installation

1. Close GTA VI and confirm game version 1.0.2.1. Install or verify TrueKeys 0.6.3 using the official release at https://github.com/FiveNine/truekeys/releases/tag/v0.6.3.
2. Find the game folder containing game_scarlett_master.exe. Confirm that TrueKeys is already working and that amd_fidelityfx_loader_xbox_original.dll is present. If it is missing, stop and complete the official TrueKeys setup first.
3. Back up the current amd_fidelityfx_loader_xbox.dll somewhere outside the game and runner folders.
4. Copy the supplied amd_fidelityfx_loader_xbox.dll into the game folder and replace only the file with the same name. Keep the _original.dll and your current truekeys.ini.
5. Launch Story Mode as usual. The mod starts at step 4 of 10. Scroll while on foot to change it.

To restore your previous setup, close the game and remove any options added for this version and put back the DLL from step 3. An official TrueKeys update may replace this mod’s DLL. Only use a build made for your TrueKeys and game version.

Optional settings

Edit the existing [options] section in truekeys.ini. Add or change only the lines you need.

– scroll_vehicle = on enables vehicle throttle adjustment. Set it to off or omit it to keep the default vehicle controls.
– scroll_walk = off disables on-foot scroll control independently.
– walk_meter_key = RBracket sets the HUD toggle key for both modes. Leave the value empty to remove the shortcut.

With vehicle control enabled, scroll to select throttle

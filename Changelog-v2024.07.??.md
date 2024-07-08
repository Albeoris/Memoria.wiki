Updated 2024-06-30 19:42

Features
-
- Moddable texture for effects (fields, battles, worldmap) [#461](https://github.com/Albeoris/Memoria/pull/461)
- Quick return to main menu
  - "Pause + F8" or "L1 + R1 + L2 + R2 + select"
- Added cheats "manual trance" and "10000 cards" in Launcher

Bugfixes
-
- Includes the patches to [v2024.06.09](https://github.com/Albeoris/Memoria/releases/tag/v2024.06.09)
- Quitting is now instant and doesn't hang
- Fixed a scene where edges of a ship layer were visible
- Fixed combat back-and-forth animations in 60fps+
- Fixed Mognet bugged animation
- Restored never seen animation in Crystal World
- Fixed lights on 7 fields
- Fixed "Turbo Dialog" stopping in some cases
- Fixed ambient sounds not stopped when loading a save (Alt + F9)
- Fixed Desert palace library spoiled by widescreen
- Fixed delay/flash before some video backgrounds
- Fixed Alexandria NPCs holding glasses
- Fixed bugged Daguerreo NPC
- Widescreen fixes: 8
- Removed some 4 unwanted shadows
- Fixed some bugs with the AutoPotionOverhealLimit
- Improved jump rope animation

Launcher
-
- Option "Fix Steam Overlay" removed on other platforms than Windows
- Made "Check updates" ON by default
- Mod manager: warning if Memoria is too old for mod
- Removal of potential double options in Memoria.ini
- Restricted widescreen when screen is 4:3 or narrower
- Settings.ini is again compatible with the original launcher

Modding
- 
- Most model textures are now moddable as separate files
- Animated and field monsters textures can now be upscaled
- Model viewer:
  - Full UI/UX overhaul
  - Battle scene viewer
  - SFX viewer
  - Bones overlay
  - Attach weapons
  - Bugfixes
- Battle texture exportable (used parts only)
- Mix feature: bugfixes/improvements, compatible with throw
- Transe texture moddable when using the normal model (just add "_trance" to the png)
- Transe model changeable
- Character specific position/rotation for weapons
- Fixed a few unmoddable worldmap textures
- Some script fixes hardcoded
- ModCatalog.xml can be edited locally by setting it readOnly
- Script merging: makes mods compatible when changing the same script
- Added ModDB download links support
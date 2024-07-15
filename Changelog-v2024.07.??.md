Updated 2024-07-15 2AM

Features
-
- Moddable texture for effects (fields, battles, worldmap) [#461](https://github.com/Albeoris/Memoria/pull/461)
- Quick return to main menu
  - "Pause + F8" or "L1 + R1 + L2 + R2 + select"
- Added cheats "manual trance" and "10000 cards" in Launcher
- Visible stock for synth shops

Bugfixes
-
- Includes the patches to [v2024.06.09](https://github.com/Albeoris/Memoria/releases/tag/v2024.06.09)
- Quitting is now instant and doesn't hang
- Fixed Steiner magic sword attacks being way too long
- Removed wait when only one attack queued
- Fixed ViviAutoAttack not active in auto-battle
- Fixed ViviAutoAttack when Vivi can't use magic
- Fixed Clayra's waterfall in battle being black
- Fixed Clayra Trunk sand in battle being invisible
- Fixed Desert Palace dock's battle light displaying behind other textures
- Fixed a scene where edges of a ship layer were visible
- Fixed combat back-and-forth animations in 60fps+
- Fixed Mognet bugged animation
- Restored never seen animation in Crystal World
- Fixed lights on 8 fields
- Fixed "Turbo Dialog" stopping in some cases
- Fixed ambient sounds not stopped when loading a save (Alt + F9)
- Fixed Desert palace library spoiled by widescreen
- Fixed delay/flash before some video backgrounds
- Fixed Alexandria NPCs holding glasses
- Fixed bugged Daguerreo NPC
- Widescreen fixes: 10
- Removed some 4 unwanted shadows
- Fixed some bugs with the AutoPotionOverhealLimit
- Improved jump rope animation
- Minimap on/off stay between sessions

Launcher
-
- Option "Fix Steam Overlay" removed on other platforms than Windows
- Made "Check updates" ON by default
- Mod manager: warning if Memoria is too old for mod
- Removal of potential double options in Memoria.ini
- Restricted widescreen when screen is 4:3 or narrower
- Settings.ini is again compatible with the original launcher
- Battle speed displayed as multiplier instead of TPS
- FPS setting made a into a single dropdown menu
- If mod list is empty, mod manager open on catalog

Modding
- 
- Textures:
  - Most model textures are now moddable as separate files
  - Animated textures on monsters and NPC can now be upscaled
  - Animated battle backgrounds can now be upscaled
  - Field monsters textures can now be upscaled
  - Transe texture moddable when using the normal model (just add "_trance" to the png)
  - Fixed a few unmoddable worldmap textures
- Model viewer:
  - Full UI/UX overhaul
  - Battle scene viewer
  - SFX viewer
  - Bones overlay
  - Attach weapons
  - Bugfixes
- Export:
  - Battle texture exportable (useful regions only)
  - Field backgrounds exportable
  - Fixed error when exporting field scripts
  - Fixed battle export language problem
- Mix feature: bugfixes/improvements, compatible with throw
- Transe model changeable
- Character specific position/rotation for weapons
- Fixed custom monster animations
- Added ModDB download links support
- ModCatalog.xml can be edited locally by setting it readOnly
- Some script fixes are now hardcoded
- Script merging: makes mods compatible when changing the same script

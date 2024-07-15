Updated 2024-07-15 2AM

Modding
- 
- Textures:
  - Texture for special effects (fields, battles, worldmap) are now moddable [#461](https://github.com/Albeoris/Memoria/pull/461)
  - Most model textures are now moddable as separate files, outside of bundles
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

UI
-
- Visible stock for synth shops [#594](https://github.com/Albeoris/Memoria/issues/594)
- Quick return to main menu
  - Pause + F8
  - Start + Select + L1 + R1 + L2 + R2
- Minimap on/off stay between sessions

Bugfixes (Gameplay)
-
- Includes the patches to [v2024.06.09](https://github.com/Albeoris/Memoria/releases/tag/v2024.06.09)
- Quitting is now instant and doesn't hang
- Fixed Steiner magic sword attacks being way too long
- Removed wait when only one attack queued
- Fixed ViviAutoAttack not active in auto-battle
- Fixed ViviAutoAttack when Vivi can't use magic
- Fixed "Turbo Dialog" stopping in some cases
- Fixed ambient sounds not stopped when loading a save (Alt + F9)
- Fixed Desert palace library spoiled by widescreen
- Fixed bugged Daguerreo NPC
- Fixed some bugs with the AutoPotionOverhealLimit

Bugfixes (Visual)
-
- Fixed Mognet machine bugged animation
- Fixed Clayra battle black waterfall
- Fixed Clayra Trunk battle invisible sand
- Fixed Desert Palace docks battle texture half displaying behind other textures
- Restored never seen animation in Crystal World
- Fixed lights on 8 fields
- Fixed 10 Widescreen scenes/backgrounds
- Fixed delay/flash before some video backgrounds
- Fixed Alexandria NPCs holding glasses
- Fixed a scene where edges of a ship layer were visible
- Removed 4 unwanted shadows
- Improved jump rope animation
- Fixed combat back-and-forth animations in 60fps+

Launcher
-
- Added cheats "manual trance" and "10000 cards" in Launcher
- Mod manager: warning if Memoria is too old for mod
- Removal of potential double options in Memoria.ini
- Option "Fix Steam Overlay" removed on other platforms than Windows
- Made "Check updates" ON by default
- Restricted widescreen when screen is 4:3 or narrower
- Settings.ini is again compatible with the original launcher
- Battle speed displayed as multiplier instead of TPS
- FPS setting made a into a single dropdown menu
- If mod list is empty, mod manager open on catalog
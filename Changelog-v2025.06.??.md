Features
-
- Added Friendly and Ragtime only modes via `Ctrl + Shift + F4`
- Added `V-Sync` option, fixes frame pacing stutters (on by default)
- Added `Auto` option for FPS (matches monitor refresh rate with V-Sync, unlimited otherwise)
- Added new `WindowMode`: Borderless Window
- Added new option `WindowPosition` in `Settings.ini` [#1063](https://github.com/Albeoris/Memoria/pull/1063)

Launcher
-
- Auto-sort now functional
- Made update icon clickable
- Keyboard navigation in mod list now possible
- Added mod ordering via drag and drop
- Improved feedback when a mod is extracting
- Re-positioned mod options tool-tips to be less obstructive  
- Clicking on a mod description or release notes opens a bigger window for easier reading
- Changelog is no longer embedded but downloaded and generated from the github release page
- Priority is taken into account when a new mod gets added
- Fixed mod version check. Icon now only shows if the installed version is lesser
- Added failsafe if images don't load
- More robust start of the game process
- Added secret button for updating catalog priorities (only intended for maintainers)

Audio
-
- New audio back-end: SaXAudio
- Redesign of the Volume overlay (`Ctrl + Alt + Shift + M`)

![image](https://github.com/user-attachments/assets/76086982-9cef-4222-a3e9-1a250fe43b0b)
- Redesign of the Sound View (`Ctrl + Alt + Shift + S`)
- Audio Effect modding such as reverb (via Sound View) [#1086](https://github.com/Albeoris/Memoria/pull/1086)
- Reworked how voices are played with dialog choices for less accidental skipping

Backend
-
- Items can give status effects without needing to code custom C# effects
- Added battle voice scripting capabilities [#1060](https://github.com/Albeoris/Memoria/pull/1060)
- Cleaner script variables

Localization
-
- "Normal" of the Window Color configuration separated from other instances of "Normal"
- Added localization for manual trance help

Bugfixes
-
- Fixed achievements
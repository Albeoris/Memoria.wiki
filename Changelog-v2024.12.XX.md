Features
-
- Added ability to rebind the keys WASD, Pause and Help (via Memoria.ini)
- Restored AntiAliasing option, only accessible via `Memoria.ini` (use at your own risk)
- Reduced sensitivity of UI navigation with the analog stick


Launcher
-
- `Auto` resolution has been added
- `Borderless Fullscreen` mode will now always use the current resolution of the selected display
- Improved Mod options functionality and display in the launcher
  - Options can now have a preview displayed in the tooltip (maximum display dimensions: 550x300px)
  - Options can be grouped. Only one option from the group can be active at the same time.
  - Options can be set to be active by default
  - Options can be automatically activated/deactivated based on other mod(s) active state. Those options will be hidden to the user.
  - Headers can be added in between options
- Updated brazilian portuguese translation by @Felipefpl
- Fixed Excalibur II time limit tooltips, thanks to @SimonAfek

Backend
-
- Made the voice acting system work more consistently across all languages

Bugfixes
-
- Fixed a hard-lock that could occur when using the PSX-Like command menu
- Fixed some mod options deactivating while using the launcher
- The game window will no longer be resized when `Fullscreen` is selected
- Made sure to use the selected language when using [Export] Translation
- Export the place titles correctly in the other languages
- AI script variables GetAttackCommandId and GetAttackId now work correctly in functions other than counters (eg. in _Loop functions)
- Fixed `==` being turned into `= =` in `Memoria.ini` formulas (i.e. `SpeedStatFormula = CharacterIndex == CharacterId_Zidane ? 30 : 20` turning into `SpeedStatFormula = CharacterIndex = = CharacterId_Zidane ? 30 : 20`)

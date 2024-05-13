## Features
- Turn-based mode improvements and fixes\*
- Dynamic UI columns for items, shops and abilities (optional)\*\*
- Better detection of controller (optional)
- Fast dialogs with F9

## Launcher
- Ukrainian translation (@DragonOfTheEastUA)

## Bugfixes
- Fixed some music not pausing correctly

## Visual fixes
- Fixed gap/jolting in some scrolling textures
- 44 layer order problems fixed
- 12 layers smooth movement
- 1 animation fixed
- 1 camera jerk movement fixed
- 2 border lines fix
- Fixed visual problems with UI line increase (icons squished, text shadow...)
- Fixed text shadow after colored words

## Backend / mods
- logo_title and UI atlases are replaceable as .png
- Export/import new format: resjson
- Add AA features and NCalc options
- Improve GetItemProperty
- Add more counter possibilities
- AddedStatuses now notices Death/LowHP

\* Turn based fixes
- Can only be triggered in battle when no commands are being performed (including enemies).
- Will advance to the next in line, player or enemy. If it's an enemy it will perform its turn. If it's a player it will switch to it.
- If all players are ready, it will allow an enemy to take its turn.
- When only one person is ready, trying to switch player will force a turn.
- Plays a sound when ForceNextTurn gets activated.
- Fixed Zidane getting a turn prematurely in the Prison Cage fight in Evil Forest

\*\* You can select a maximum number of columns for items or abilities, and the columns/lines will adapt to the number of items on screen.
When you can display everything, the scroll arrow disappear.
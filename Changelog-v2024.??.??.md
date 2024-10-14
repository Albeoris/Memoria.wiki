WIP - needs reordering - Commits until 14/10




### Launcher
* Full redesign (w/ @SamsamTS)
* 4 menu tabs: Settings, Cheats, Advanced (previously a second window) and Mods
* Settings reorganized by subcategories
* Tooltip overhaul, made to look like FFIX help boxes (with cursor)
* New texts, tooltips, translations and illustration images
  * Spanish fixed by Carú
  * Brazilian-Portuguese fixed by dkPsycho
  * Chinese (Simplified) fixed by imcloud
* Added preset choice (@SamsamTS) with memoria default, steam default and PSX default)
* Added button to save current config as preset, and one to remove presets
* Font list populated on game launching (@SamsamTS)
* New button to copy the content of Memoria.log
* New options:
  * Worldmap: mist presets
  * Worldmap: view distance presets
  * Worldmap: FOV slider
  * Worldmap: Cam height
  * Worldmap speed multiplier
  * Worldmap: camera boost toggle
  * Worldmap: camera tilt toggle
  * Cheat: Tetra Master Easy Win
  * Cheat: Easy jump rope
  * Cheat: Excalibur II no time limit
  * Cheat: Vivi auto magic attack
  * Cheat: Hippaul race
  * Cheat: Swordfight
  * Cheat: Frog catching
  * Advanced: new audio engine
  * Advanced: 3 texture filtering
  * Advanced: Launcher language
  * Advanced: save file option (e.g. disable autosave)
  * 3 Volume control
* Options changed:
  * Shader options simplified into 2 preset boxes
  * Made "TetraMaster reduce randomness" into an option in card mode list
  * Removed Anti-aliasing for now (because it's the culprit of several issues)
  * UI lines x1.5 by default
  * Skip intros ON by default
  * Simplified speed cheat
  * Skip battle intro only on when time is 0
  * Unchecking PSX font sets default pc font
  * Speed cheat 1x = off



### Mod Manager
* Integrated into launcher (Mods tab)
* Design overhaul (w/ @SamsamTS)
* Mod checkboxes resemble FFIX abilities.

### Patcher
* Made more verbose and with colors
* Checks if 100% processed, more error catching
* Closes automatically after 5s if success




### Backend
* Some package updates
* Launcher refactorization (centralized methods/variables, added constructors, cleaned unused, unified UI grids...)




* Fix #848 Memoria.ini interface Row/column overridden by Launcher
* "Fixes" section removed, moved to Battle
* Changed UI a bit

* Added preset for mods, with user prompt
* Voice acting: Added ForceMessageSpeed option
* Voice acting: Added ForceLanguage option


Fixed #856 - Some music starting later in the track
Add support for Special Events that need handling in the Voice Acting system Hot and Cold and Festival of the Hunt




- Worldmap settings section
- WM view distance changeable (up to 4.5x)
- Settings for mist/normal fog start/end distance, fog is radial
- Settings for WM Camera FOV, distance, height and direction options
- WM FOV boost on ship acceleration (default on)
- Tilt strength on ships option, fixed tilting the wrong way
- Fixed worldmap sky blinking
- Fixed waterfall visible behind the fog



I added a button in the main menu to change the party when ``AllCharactersAvailable`` is activated, in order to fix #783
<img width="406" alt="FF9FormParty" src="https://github.com/user-attachments/assets/903243f3-4895-43fc-bf5d-6c7229a02366">

But then, with the option ``[Battle] AccessMenus``, that button still appears and lets you change the party during battle (of course it was very buggy at first). So I try to make it work for good in this PR. That's a very old goal; it was already mentioned in #235
It looks like I will not be able to make character swaps work buglessly in all possible situations. In particular, I'm afraid it is dangerous to swap a character out of the team in the middle of that character's action; I think that situation cannot be totally fixed easily.

https://github.com/user-attachments/assets/5936da16-7ade-46a3-8f52-a6871186fe5b

Also in this PR:
- Fix #787 and #792
- Add a couple of ``try / catch`` again to catch more exceptions and make debugging easier
- Fix a bug in which Doom / Gradual Petrify countdown get hidden if the character's model changes (most likely because Trance ended)
- Add a command type ``Instant`` (4) that is similar to command type ``Normal`` (corresponds to 1 ability) except that the targeting is automatic and instant, much like the Defend and Change command (and unlike the command Focus that requires an extra input compared to those). It can be used only with abilities that have a target type that doesn't give any choice to the player, like ``Self``, ``AllEnemies`` etc...

**EDIT:**
Characters can no longer be swapped in/out if they are busy (ie. currently acting or being the target of an ability) or if they have a crippling status (``NoInput`` to be precise). The current decision is to have the character swap be instant after closing the menu and returning to the battle. In the future, it might become a delayed swapping with eg. the character fading out, let their place and the new character fading in. That will depend on how this feature evolves if it ever evolves at some point.
Also:
- Fix #788
- Improve "Magic Caster" identification, for knowing if a character is busy supporting an ally's Magic Sword-like ability
- Fix menu in battle when a character is technically inside the battle but hidden (which happens for example with Blank against Plant Brain or with many characters during the "You're not alone" sequence); now these characters don't appear in the menu until they are shown in the battle
- Fix a bug in which Garnet's Eidolon replica were sometimes off (if Garnet casted a different eidolon while a replica was already queued, the replica would be a strange mix between the two eidolons)




- Un-correlate the language symbol used internally by the engine with the language symbol displayed in the Title screen; there is now an entry ``NameShort`` that can be changed in custom ``Localization.txt`` or ``LocalizationPatch.txt`` to modify the game's language displayed on the Title screen (see #824).
- Move the Memoria added Config field translations so that they can be modded with either ``Localization.txt`` or ``LocalizationPatch.txt``, provided that the old ``LocalizationPatch.txt`` installed by Memoria is deleted (so #822 can be done more easily).
- Add a couple of command utilities to ``BattleUnit``'s API, especially for cancelling commands properly in custom C# code.
- Fix a rare bug that made the fleeing command have no caster (and that being an unhandled exception in another place). Thanks DV for finding and investigating that one.
- Fix a rare bug with Scan messing with ``BattleState.IsBattleStateEnabled`` (which could cancel Zombie's suicide if Melt was performed on the same frame as Scan in dynamic mode).
- Add ``CasterHeight`` and ``TargetHeight`` for ``.sfxmodel`` parametric movements.
- Fix the asset path search for custom ``.sfxmodel`` in ``CreateVisualEffect`` sequence lines; the character specified is now the ``.sfxmodel``'s target, not the caster.
- Avoid applying ``>AA Global+`` and ``>CMD Global+`` features to system commands (``SysEscape``, ``SysStone`` etc...): those must now be specifically handled if one wants to disable them with these features.
- Add an informative error message if non-declarable commands are declared in ``Commands.csv``.



- Now, commands that consist of only 1 ability (like Attack, Steal, Focus...) are greyed out if their unique ability is disabled by an AA feature. These commands are still not meant to be used with abilities that have a MP cost (no MP cost displayed, the command can be selected even if the character doesn't have enough MP, so it will waste a turn). I'm not sure how those should be handled precisely.
- Fix #779 : the texture animation of battle background is smoothened when it can be (for that background but also for backgrounds with flowing water or sand).
- Fix various bugs with status icons, for custom statuses and when there are too many of them.
- Fix ``>AA Global`` features that wrongfully applied to enemy abilities as well.


Improve a couple of thing regarding translations and support of other languages.

**Overview:**
1) Add support for many right-to-left reading languages
2) Add an option to convert a translation mod from a ``[Import]`` format to a mod folder format
3) The same option can also be used to generate the base files required for doing a translation mod (the texts, but also the textures containing texts)
4) Place titles (in fields, like "Iifa, the great tree of life" or the continent names on world map) are now easier to mod and can be resized to allow better displays (eg. for #832); it can also apply to layers like the South Gate map
5) It is now possible to provide a ``LocalizationPatch.txt`` that contains the texts for just 1 language instead of having to provide all the languages at once
6) Fix custom ``Ending_Text_US_JP_GR_Atlas`` and ``Ending_Text_FR_IT_ES_Atlas`` not being imported properly in mod folders
7) Fix a rare bug with wrongly placed icons when they were last on their line or with right-aligned texts (I think only modded texts could have one)

Also, I used the occasion for:
- Adding a text opcode ``[SPRT=...]`` which can be used to print a sprite, much like the ``[ICON=...]`` opcode, except that with ``SPRT`` you can specify the atlas in which the sprite is and optionally resize it:
```txt
[SPRT=ability_stone] The ability stone sprite from "Icon Atlas" (default)
[SPRT=GeneralAtlas,ate_selective_text01_us_uk_jp_fr_gr] The ATE sprite from "General Atlas"
[SPRT=IconAtlas,icon_equip_0,80,64] The weapon equip sprite resized to 80x64
```
- Support for ``BattleHUD.LibraInformation.StatusImmune`` (and ``StatusResist``): Scan can now display the statuses to which the target is immune
- Export a couple more of atlases and their default TPSHEET with ``[Export] Graphics = 1``
- Fix a bug in SPS texture export (``[Export] Graphics = 1``)
- Fix continent titles being permanent if the player leaves the world map before it completly fades out (only the "Mist Continent" title can do that in vanilla if you rush to the Ice Cavern)
- Continent title fade durations can now be customized in ``Data/World/Environment.txt``
- Fix the vertical alignment of the text opcode ``[u][/u]`` (underline)

I'll write a page on the wiki for some of these things eventually.



- Add an option to choose the selling price of items in ``Items.csv`` instead of having it to always be half their buying price. Also, by specifying a negative number, you can make it so these items cannot be sold.
- Add ``GetMemoriaVector``, ``GetMemoriaDictionary`` and ``HasKeyItem`` to NCalc formulas.
- Fix a couple of strange situations that can happen at the end of battles (eg. Maliris's final attack sometimes killed all the player characters but still the battle would end with a victory, or Ozma casting spells on an already dead team).
- Fix #835: Heat effect does not working on enemies with Easy Kill Proof.
- Fix #838: Trance double and glitched command title in ``SFXRework = 0`` and a similar issue with ``DoubleCastCommand`` that uses items.
- Fix #859: Leviathan's summon animation in widescreen.
- Fix #890: Eiko not summoning Madeen in the scripted fight (that bug wasn't in the previous release).
- Add more atlases that can be used with ``[SPRT=...]`` (for example you can now show card images in texts).
- Add text opcodes ``[MIRR]`` (horizontally mirror text glyphs and sprites) and ``[JSTF]`` for to justify text (it already existed as the Memoria tag ``{Justified}``.
- Unicode: multiple fixes and improvements for the support of arabic texts.
- Revert a change I made to support icons placed at the very end of a line of text (it introduced other bugs in some texts); it looks like the game assumes that a space always follows these icons.
- Fix the "New" icon positionning in key item menu.
- Fix the Scan display of status immunities and such, in particular with the old Scan display.
- Main menu: adjust the location frame in widescreen mode.
- #870: adjust the cursor position in the Party menu.


- Field Foreground - Alexandria's candle fire animation does not overlap character https://github.com/Albeoris/Memoria/issues/883
- Field Foreground - Daguerreo middle floor does not overlap character https://github.com/Albeoris/Memoria/issues/874
- Field animation - just one candle was lit with fire animation, nothing on the other 2 candles https://github.com/Albeoris/Memoria/issues/862
- Kuja must not show up early for more realistic Zidane surprise https://github.com/Albeoris/Memoria/issues/860
- Area Text - Chocobo's Dream World stutter https://github.com/Albeoris/Memoria/issues/854
- Ice cavern: mist cut by background https://github.com/Albeoris/Memoria/issues/889
- Field animation - Misaligned candle fire at Prima Vista Crash Site https://github.com/Albeoris/Memoria/issues/891
- Characters Scene - Zidane breaks through Garnet https://github.com/Albeoris/Memoria/issues/892
- Field animation - Misaligned campfire flame outside Evil Forest https://github.com/Albeoris/Memoria/issues/893
- Steiner transparent https://github.com/Albeoris/Memoria/issues/896

- fix ultrawide on f504, 507, f600, f615, f850
- fixed Steiner scene camera
- camera shows more of f609

* Auto-reorder mods button
* Submods can have conditional values based on another mod being on/off
* Fixed Font and emojis on Linux / SteamDeck
* Some MM visual adjustments
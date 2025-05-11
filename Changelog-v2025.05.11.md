Features
-
- Add a FBX importer: 3D models can now be provided as FBX external assets, either replacing existing models or for another usage.
  - Read FBX models in both ASCII and Binary formats.
  - Can be used to create new weapons, NPC, playable characters, enemies, battle backgrounds, accessories...
![402295935-893b3547-86d1-4f12-b797-b2281fdd2f3c](https://github.com/user-attachments/assets/32fdbde3-61df-482d-9cf1-ed848ad2e601)
- The buttons ``X`` and ``O`` (Playstation layout) can be used for the "Confirm" and "Cancel" buttons respectively (as in the PSX western versions of the game) or the other way around (as in the Japanese version of the game).
- Add a cheat option "Get all items" that gives 99 of each item (including the ones added by mods), accessible through the "Max gil" cheat.
- Smoother text appearance of field dialogs.
- Adjustments of the interface layout for a better display of translation mods and custom fonts.
- Increase the character limit for naming player characters from 8 to 12 (eg. allowing to rename Amarant into "Salamander") and also allow using spaces in these names.
- Black Jack terms are now translated when playing in non-english languages.
- [#515](https://github.com/Albeoris/Memoria/issues/515): add a dual-language option. It is now possible to switch between two languages at any time when playing. The language switch is done by activating / de-activating the key ``Caps Lock``.
  - Alternatively, the secondary language can be displayed simultaneously in dialog boxes (which then tend to get rather big) and for some menus, such as item / ability names.

![FF9DualLanguage](https://github.com/user-attachments/assets/5ca79b77-ced5-4ff3-93d6-52d27aef614d)

Launcher
-
- Add Traditional Chinese (繁體中文) in the Launcher's available languages, by **chuck15kimo**.
- Fix priorities (mod order) of non-active mods not saved.
- Fix monitor names in wrong order in some cases.
- Check for update when the launcher opens rather than when clicking play.
- Make "Run" and "Vibration ON" the defaults when starting a new game (this doesn't affect existing saves).
- Sub-mods can now apply a launcher theme.

Backend
-
- Update .NET Framework from 4.7.2 to 4.8.1.
- Allow to use an ATB speed factor of 0, which can be useful for custom-made ATB systems in mods.
- The arrow icons are always displayed in navigation tooltips instead of WASD (or other custom keys) when playing with the keyboard.
- The stat bonuses given by supporting ability features are now be previewed in the "Equip" menu (it mainly concerns SA global features that are bound to pieces of equipments).
- Increase the Magic Stone and AP limitations: they are not capped to 255 anymore.
- Add NCalc functions:
  - Check if a character has learnt an ability, eg. ``CasterHasLearntAbility(BattleAbilityId_Holy)`` or ``CasterHasLearntSupport(0)``. The IDs for supporting abilities have to be provided as numbers there.
  - Add ``AbilityRawId`` and ``AbilityCastingName`` for command-related formulas.
- A couple of sprites in the Grey Atlas and Blue Atlas can now be splitted in two distinct sprites: one for battle interfaces and the other for the other interfaces. For example, one can provide a custom ``battle_panel_frame`` sprite in these atlas: it will then be used in battle in place of the sprite ``panel_frame``.
- It is now possible to use the same animation file for different motion types (``MP_IDLE_NORMAL``, ``MP_IDLE_DYING``...).
- It is now possible to provide a custom files ``StreamingAssets/Data/Items/ItemShopPatch.txt`` and ``ItemAbilityPatch.txt`` (same folder), similar to ``ItemEquipPatch.txt``, that can be used to patch shops and ability teaching in a way that improves mod compatibilities.
- Add new text tags to allow rich text displays (such as animated texts) and fix usage subtleties that were previously implicitely required by existing tags (such as image / sprite tags requiring a space immediatly after them most of the time: that is no longer required). Also add a couple of optional options for existing tags, such as ``[SPRT]`` that can now be provided with an alpha parameter, to add transparency to sprites.
- Improve the display of synthesis recipes with more than 2 ingredients and the list of abilities of equipments that teach more than 3 abilities.
- Add a flexible text modding format, ``TextPatch.txt`` (somewhat similar to ``AbilityFeatures.txt``) that can be used to dynamically patch texts and dialogs.
- Greatly improve the layout and support for right-to-left languages: UI texts should now be placed at a logical place in right-to-left, dialog boxes fit better the text, the selection cursor is placed on the right of buttons / selection, etc.
- It is now possible to replace the set of latin digits with another set of digits, like the arabic digits.
- Enemies now have a flag for whether they gave their individual bonuses already or not (eg. when they are defeated), which eases coding custom systems that makes them give their bonuses in non-standard situations (such as petrifying them).
- [#1027](https://github.com/Albeoris/Memoria/issues/1027): Add a few localizable texts, especially for Black Jack games.
- ``SpeedBonus``, ``SpeedBase``, ``SpiritBonus``, etc... can now all be used in any of the stat growth formula (instead of ``SpeedBonus`` being only available in the ``SpeedStatFormula`` for example).
- Item "shapes" (icon kind) and icon colours can now exceed 255, so there can be a greater variety of item icons.
- Add a convenient way to make custom commands like "Item" that use a different pool of items (similar to what exists in FFX with "Item" and "Use").
- Tweak the way Throw-like commands are handled to allow using a different ability than "Throw (190)" and different SFX than the shape-throwing SFX.
- Add methods ``AddCustomGlowEffect`` for custom glowing / colour filters in battles.
- Make the voice file path convention more robust to avoid ambiguity and conflicts. Convention is now as follow:
  - Object id is preceded by ``_ID``.
  - Page number is preceded by ``_P``.
  - Choice number is preceded by ``_``.
- Improve verbosity of log messages with line numbers for easier debugging of the ``BattleVoiceEffects.txt`` file
- The ModelId can now be used instead of the ModelName for the speaking character.
- Add moments to >Hitted effects: ``WhenDamaged``, ``WhenHealed``, ``WhenAbility``, ``WhenDodged``, ``WhenMissed``.
- Fix ``WhenGameOver`` and ``WhenDefeated`` not ignoring death status resulting in no line being played.


Model Viewer
-
- By pressing ``Shift + P``, you can control one of the following parts:
  - The main model
  - The weapon attached to the main model (if exist)
  - The selected bone from the main model (based on weapon attachment's bone)
- The HUD gives more informations for each parts.
- It is now possible to modify bones specifications (position, orientation, scale), only if the animation is paused.
- It is now possible to modify the weapon scale when designing weapon attachments.
- ``+`` and ``-`` button can be used to adjust the scale of the part selected.
You can combine the ``shift``, ``alt`` and ``ctrl`` with these binds to specifically modify a scale coordinate (x, y or z).
- The keypad ``5`` give more informations : every details about the weapon attachment on the current model (offset/pos/rot/scale) and also, each bones modified by your model (for export anim purpose).
- Custom textures are now working correctly for weapons (main model named GEO_WEP).
- When you change an attached weapon on the main model, these modified coordinates remain intact.
- ``Shift + R`` reset now the main model.
- Add a little QoL for the textures path inserted in the text box (when using ``T``) : no need to use the ``;`` separator anymore.
- The Model Viewer saves every informations about the weapon attachment on your main model, as well as these coordinates.
- Added a few safety checks to the ``ModelViewer.ini`` file, to avoid softlocks when opening the Model Viewer.
- Improve the custom texture loading system for the main/weapon model, preventing some issues when not using a `GEO_WEP` model for the weapon.

Bugfixes
-
- [#572](https://github.com/Albeoris/Memoria/issues/572) and [#789](https://github.com/Albeoris/Memoria/issues/789): remove a 1px line surrounding the screen in non-windowed modes by **andy013**.
- [#1006](https://github.com/Albeoris/Memoria/issues/1006): Jump Rope points now get to the next (vanilla) reward score when ``[Hacks] RopeJumpingIncrement`` is used, to avoid skipping these rewards by mistake.
- [#1030](https://github.com/Albeoris/Memoria/issues/1030): A few specific dialogs are adapted to Voice Acting mods by waiting the voice sound to end before the cutscene continues (eg. during the play "I want to be your Canary" at the start of the game).
- [#1029](https://github.com/Albeoris/Memoria/issues/1029): fix a soft-lock that could trigger against Nova Dragon in mode ``SFXRework = 0``.
- [#1028](https://github.com/Albeoris/Memoria/issues/1028): all non-main characters should now be properly healed/cured by tents, healing springs and story heals, in any situation (the World Map tents when the Beatrix mod is not installed were the last missing situation).
- Fix a bug with the NCalc function ``GetUnitProperty`` having a wrong behaviour when using it on a character that is not present in the battle: it now consistently returns ``0`` for any property type when the character isn't there.
- Fix the controls during the Blank swordfight mini-game.
- Fix a few bugs and inconsistencies when using custom controls.
- Fix a bug with Lani's weapon disappearing in trance (and other similar situations of a weapon disappearing in trance).
- Fix a program crash that could happen with a custom ``InitialItems.csv`` (when adding items related to achievements).
- Fix character animation sets sometimes not loading properly.
- Fix the hit SFX of character weapons not updating when a character changes their weapon during a battle.
- Fix the help in the menu being displayed at a wrong place when opening the menu in battles.
- Fix the menu labels being slightly flattened when the "Form Party" menu is added there.
- Fix the language not updating properly sometimes when changing it in the title screen after returning to that screen mid-game.
- Fix equipped supporting abilities being still activated (invisible) in specific situations for some mods.
- Fix field location names not working properly with a couple of translation mods.
- Fix event script's ``RunAnimation`` not working properly with animation IDs higher than 32267.
- Fix background trembling in the battle against Nove Dragon.
- Fix an incorrect behaviour with permanent statuses in menus (which could lead with characters being permanently stoned in Alternate Fantasy for example).
- Fix ``InitialATB`` formula used by ``AbilityFeatures.txt``.
- Fix a softlock when there are no more players present in combat.
- Fix an issue when using a `WeaponModel` and `WeaponTextureFiles` on a monster, using a weapon model which is not a `GEO_WEP` one.
- Fix ``IsDrain`` features sometimes not displaying the healing number.
- Fix errors that prevented to launch the game when clicking "Play" from the launcher.
- Adjust the appearance speed of dialog: the speed is tweaked based on the first page of Ruby's first mognet letter appearing in ~14 seconds, which is the time it takes in the PSX version. It was a bit slower (~23 seconds) in the Steam version.
- Restore a small moogle animation when reading mognet letters. It looks like it was a dummied sprite animation (even in the PSX version).

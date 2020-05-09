# Battle modifications

This is a list of the settings that can be adjusted under the **[Battle]** section in **Memoria.ini**. To enable these settings, you must set

>Enabled = 1

under the [Battle] section.



## Speed

This setting changes how the Active Time Battle (ATB) behaves in the game. Please note that this setting is **not** directly related to the speed of how quickly an ATB gauge charges from nothing to full.

Possible values:
* 0 - The default system from the game. When the ATB gauge has finished charging up, the character gets a turn, and when the character has performed an action, the ATB gauge slowly charges up again.
* 1 - "Fast" ATB. If none of your characters have a turn ready, the battle time instantly fast-forwards until one of your characters gets a turn. The effects happened during the ATB charging happen right after fast-forwarding as if you had waited for the ATB gauge to charge.

    **Example:** Zidane is the only character alive. He performs a move, and then he gets hit by a Doom countdown. With the setting "**Speed = 0**", Zidane's ATB gauge takes, say, 5 seconds to charge up, and he has 5 seconds left in his Doom counter when he gets a turn. With the setting "**Speed = 1**", Zidane's ATB gauge fills up instantly (since no-one else has a turn ready), and the Doom countdown lowers from 10 to 5, to simulate the effect of waiting for the ATB gauge to fill up.
* 2 - "Turn-based" ATB. Same as Fast ATB (setting "**Speed = 1**"), except ATB is stopped when a character has a turn. Time remains stopped while characters have a turn ready, and when you have given them orders and nobody has a turn ready, time is instantly fast-forwarded until someone else has a turn ready, and similar to "**Speed = 1**", each effect that should have happened during the fast-forwarding occur when the fast-forwarding is done. This effectively works like the Conditional Turn-Based (CTB) system from **Final Fantasy X**.

    **N.b.** You can press the _L2_ button or its keyboard equivalent ("_F_" by default) to have a character remain on standby, and time is fast-forwarded until the next character gets a turn. This only works with the "**Speed = 2**" setting.



## NoAutoTrance

This setting prevents your characters from automatically entering Trance when their Trance bar is full.

Possible values:
* 0 - The default system from the game. When a character's Trance bar is full, they enter Trance immediately, with the player unable to choose when to enter Trance.
* 1 - The player is able to choose when the characters enter Trance. When a character's Trance bar is full, their "Change" command (the command to change from the front row to the back row, and vice versa) is replaced by a "Trance" command. Whenever the character has a turn, the player can use the "Trance" command for making the character go into Trance immediately. Entering Trance drains their ATB gauge, i.e. they won't be able to execute commands until their ATB has filled up again. If the player does not make the character enter Trance, they will remain with a filled Trance bar until the Trance command is selected, so it is possible to save Trance for future battles.


## ViviAutoAttack

This setting changes the normal Vivi attack to one of the available base black magic spells.

Possible values:
* 0 - The default attack.
* 1 - The effectiveness of the spells against the selected enemy will be evaluated. If one of the base spells is effective, it will be applied instead of attack. Applying this spell doesn't waste MP. Against enemies reflecting spells, magic will only be applied if Vivi can ignore reflection. Magic is never used against allies.
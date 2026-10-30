# What it records

| | |
| --- | --- |
| **Killing blows** | per character. A kill is an enemy (not player-owned, not friendly) dropping to 0 HP or being marked defeated, counted once. |
| **Damage** | dealt, taken, friendly fire, healing done and received, the biggest single damage roll |
| **Fallen heroes** | player characters dropping to 0 HP and what dropped them, death saves |
| **Fights** | number of fights, rounds, which enemies took part |
| **Dice** | player rolls only, per player and die type: rolls, 1s and max results. Natural 20s and 1s on d20 tests, split into attacks, saves, checks, death saves and initiative, and the d20 average |
| **Scenes** | the scenes the party spent time in (the active scene), in order, with time spent |
| **Distance** | walked per player character (Foundry's measured movement; undo subtracts, teleports don't count) |
| **Rests** | short and long rests (the whole party resting counts once) |
| **Achievements** | every character gets one per session (see below) |

The achievements are on [Achievements](Achievements).

## Who gets the killing blow

The module looks for the attacker in this order:

1. **midi-qol's GM damage card**, which names the attacker and every target.
2. dnd5e **attack, damage and activity cards**, which remember the targets the roller had selected.
3. **Whoever's combat turn it is**, if no card named an attacker (marked with a ? in the window, `"guessed": true` in the JSON).

The newest hit within the last minute counts. Summons, familiars and companions owned by a player credit that player's character. A character in wild shape or polymorphed (dnd5e makes the form a separate actor, such as "Name (Brown Bear)") is the same character: everything the form does, takes or walks counts for the original character, and the form never gets its own entry or achievement. If an enemy is healed back up within two minutes of its kill (midi's undo, or a GM correction), the kill is taken back.

## Dice

Only player rolls count: the GM's dice (monsters, NPCs) are not recorded. Only kept dice count: the dropped die of advantage or disadvantage and rerolled dice are ignored.

## Where the numbers come from

- Kills, damage and healing come from dnd5e's HP-change hooks, so they work for linked and unlinked tokens and however the HP changed: chat card buttons, midi-qol, the token HUD or the sheet.
- "Scenes" is the active scene, which is the one the players are looking at. Scenes the GM only previews don't count.

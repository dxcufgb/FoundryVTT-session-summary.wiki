# Dxcufgb's Session Summary

Records your play session and hands it to your Discord bot. Who landed the killing blows, who rolled the most natural 1s, who dropped to 0 HP and to what, which scenes the party spent the evening in. When the GM ends the session, a JSON summary and a ready-to-post Discord text are written to the Data folder, where a bot on the same computer picks them up.

| | |
| --- | --- |
| **Foundry VTT** | v13 |
| **System** | dnd5e 5.x |
| **Optional** | [midi-qol](https://foundryvtt.com/packages/midi-qol) |
| **Tested with** | dnd5e 5.2.5 and midi-qol 13.0.67 |
| **Latest release** | [Releases](https://github.com/dxcufgb/FoundryVTT-session-summary/releases/latest) |

## Start here

1. [Installation](Installation): install from the manifest URL.
2. [Recording a Session](Recording-a-Session): starting, pausing and ending a session, and the Session Summary window.
3. [What It Records](What-It-Records): kills, damage, dice, scenes and more, and who gets the killing blow.
4. [Achievements](Achievements): one per character, every session.
5. [Settings](Settings): the GM's options.

## The summary on Discord

- [The Discord Text](The-Discord-Text): an example post, and how a long session is shortened to fit.
- [Posting to Discord](Posting-to-Discord): with the [Foundry VTT Discord integration](https://github.com/dxcufgb/FoundryVTT-discord-integration/wiki/Session-Summaries) bot, or your own.
- [The Files](The-Files): what is written to the Data folder, `index.json` and the JSON layout.

## For module authors

The [API](API) page covers `game.modules.get("dxcufgbs-session-summary").api` and the `dxcufgbs-session-summary.exported` hook.

## Help

[Open an issue](https://github.com/dxcufgb/FoundryVTT-session-summary/issues).

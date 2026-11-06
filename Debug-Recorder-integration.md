# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional. When Dxcufgb's Debug Recorder is installed and the GM is recording, Session Summary adds a snapshot and breadcrumbs to the recording. They contain only counts, true/false values and the dnd5e version. They never include names, the session title or notes, or chat text.

**Snapshot**

- `schemaVersion`, `responsibleGM`, `isGM`, `midiQol`, `system` (`{id, version}` for dnd5e, otherwise `{id: "other"}`), `returnToSetupGuard`, `exportedSessions`
- `session` (null when there is no session):
    - `schema`, `number`, `state` (`recording` / `paused` / `ended`), `recording`, `activeMinutes`
    - `hasTitle`, `hasNotes`, `onScene`
    - the counts of `scenes`, `actors`, `users`
    - `kills`, `killsUnattributed`, `killsGuessed`, `killsByCompanion`
    - `downs`, `combats`, `combatsOpen`, `rests {short, long}`, `biggestHit`, `seenMessages`
- `trackers`: `hitMemory`, `healMemory`, `killedEnemies`

**Breadcrumbs:** `session.start`, `session.pause`, `session.end`, `session.discard`, `session.adopt`, `session.saveFailed`, `ready.check`, `setup.choice`, `export.write`, `rolls.count`, `kill.record`, `kill.undo`, `down.record`, `combat.end`, `move.skip`, `app.render`

`rolls.count` fires once per chat message with player rolls, so a long session can produce many of them.

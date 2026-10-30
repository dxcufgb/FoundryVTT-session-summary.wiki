# The Discord text

Every export writes a ready-to-post Discord text, the `.md` file, never longer than 2000 characters (see [The Files](The-Files)). The same text is in the JSON as `markdown`.

## Example

A session's Discord text looks like this:

```md
## 📜 Session 14 — The Drowned Crypt
*Mon, Oct 19, 2026 · 3 h 42 min*

**⚔️ Combat** — enemies slain: 23 · fights: 4 · rounds: 17
**🏆 Killing blows:** Thorin 9 · Lyra 7 · Vex 5 · Aldric 2
**🩸 Damage dealt:** Vex 212 · Thorin 180 · Lyra 151 · Aldric 64
**💥 Biggest hit:** Vex — 38 (Rapier)
**🪦 Fallen heroes:** Aldric (by Ogre)

**🗺️ Scenes:** Sunken Gate (1 h 10 min) → Crypt Antechamber (52 min) → Ossuary (1 h 40 min)
**👣 Distance walked:** Vex 1,240 ft · Thorin 860 ft

**🎲 Dice**
Natural 20s: Lyra ×4 · Vex ×2
Natural 1s: Thorin ×5

**🏅 Achievements**
😇 **Lyra** — *Session's Blessed* · 4 natural 20s
-# Rolled the most natural 20s in the party.
🐈‍⬛ **Thorin** — *Session's Unluckiest* · 5 natural 1s
-# Rolled the most natural 1s in the party.
✨ **Aldric** — *Death Defier* · natural 20 on a death save
-# Rolled a natural 20 on a death saving throw and got back on their feet.
💥 **Vex** — *Heavy Hitter* · 38 damage in one roll (Rapier)
-# Rolled the biggest single damage roll of the session.
👻 **Pip** — *Untouchable* · no damage taken in 4 fights
-# Didn't take a single point of damage, even though there were fights.

> The party rang the drowned bell. Next: the Ossuary.
```

## Long sessions

When a session has a lot going on, the text is shortened step by step until it fits one message: lists get shorter first, then the least important sections are left out (rests, the small per-player dice lines, distance, biggest hit, damage, then fallen heroes, scenes, dice and GM notes), then the achievement descriptions. Only for a very large party are the last achievements left out, with a line saying how many more there are. An achievement is never cut in the middle, and the JSON always has all of them.

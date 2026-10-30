# Recording a session

Recording runs on the **active GM's** client. Players don't need to do anything.

- When the GM logs in, the module asks whether to start recording **Session N** (change this in the settings to start automatically, or never).
- **Token controls → 📜 Session Summary** opens the window: live stats, title, GM notes, the Discord text, **Pause**, **End session**, **Export now**, downloads, and a trash button that discards the session without exporting it.
- **End session** stops recording and writes the files (if **Export when the session ends** is on). The session number then goes up by one.
- **Return to Setup** with a session still open asks first: **End session and return to setup** (the summary is written before the world closes), **Return without ending** (the session continues the next time the world is launched) or **Stay in the world**. If the summary can't be written, the world stays open so nothing is lost. Turn this off with **Remind me when returning to setup**.
- Reloading, crashing or switching GMs mid-session loses nothing: the session is saved in the world every 20 seconds. Time while Foundry is closed doesn't count towards the session length.
- If a session was never ended and the GM logs in hours later, the module asks whether it's a new session.

## Who records

Only the active GM records. With two GMs logged in, the other one sees the window read-only.

## The files

Ending a session (or **Export now**) writes the summary to the Data folder; see [The Files](The-Files). How recording starts and whether the files are written when the session ends are [settings](Settings).

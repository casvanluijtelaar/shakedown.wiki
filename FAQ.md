# FAQ

## General

**What is Shakedown?**
A test automation framework for Arma 3 addons and mods: Playwright for the game. You write checks in SQF; Shakedown runs them in a live game, in singleplayer or on a dedicated server with clients and headless clients, and reports `pass`, `fail` or `invalid` with a reason.

**Is it released?**
No. Shakedown 0.1.0 is in development (phase 1, the MVP), its repository is private, and nothing is published. You build it from the repository ([[Installing]]).

**Does it work with any mod?**
Yes. Nothing in it is specific to one mod. It loads whatever mods a setup lists, from Workshop folders, `@mod` folders or a build output. Its first user is a CBA-based grappling-hook mod with optional ACE3 integration.

**Do I need CBA?**
Only if your mod needs it, or a check presses a CBA keybind with `skd_fnc_pressKey`. A check that presses no key needs no CBA.

**Do I need ACE?**
No. When ACE medical is loaded, the reset also gives each player ACE's full heal.

**Does it run on Linux or macOS?**
The game sessions need Windows. On macOS and Linux, `list`, `status`, `guide`, `version` and `shakedown mcp` work with no game, so an AI agent there can read checks and the contract.

**Can it run in CI?**
Not on a hosted CI runner: a session needs a Windows machine with Arma 3, Steam running and logged in, and, for game clients to render, a connected desktop. On such a machine, `shakedown run --setup <name>` is one command that exits by the outcomes ([[Unattended Runs]]).

**Does it touch my mouse or keyboard?**
No. Actions and keybinds go to the game through SQF ([[Acting Through the Mod]]).

## Writing checks

**Why SQF?**
So a mod author needs no other language, build step or macro header. The check body is plain SQF compiled with `compile`.

**Why can't code on `p2` see my local variables?**
It is sent to that machine as text and compiled there. Pass what it needs in `args`; it arrives as `_this`. `skd_fnc_step` is the exception: it runs in the body's own script ([[Writing Checks]]).

**Why doesn't `player` work in my dedicated check?**
The body runs on the server, which has no player. Use `["p1"] call skd_fnc_player`, or run player code on the client with `skd_fnc_on`.

**How do I sleep?**
You don't. Wait for a condition with a ceiling: `skd_fnc_waitUntil`, `skd_fnc_expectOn`, `skd_fnc_expectEach` ([[Waits and Assertions]]).

**Can checks share helper functions?**
Not yet. A check cannot `#include` or load another file. Copy the helpers a check uses into it as local code values, or call helpers that exist in your mod.

**Do I have to clean up what my check created?**
No: the reset deletes every object and unit created during the check, and puts players back. Register a `skd_fnc_cleanup` only for state the reset cannot name, such as a variable, an action on a player or a mod setting ([[Resets and Cleanups]]).

**My check passes alone and fails after another. Why?**
An earlier check left state the reset does not touch. Register a cleanup in the earlier check, or give the later one `// @reset mission`.

**What ID goes in `@check`?**
The story or requirement the check proves, as capital letters and digits in parts joined by `-`, holding a digit: `US-012`, `BUG-7`, `SMOKE-01`. Then a short sentence.

**Do I need to reload after editing a check?**
No. Every check is read from disk at the start of each execution.

## Running

**How long does a session take to start?**
The game's own start time: about 40 to 60 s in singleplayer on the test machine, about 45 s for a dedicated server with two clients and a headless client. More mods take longer. After that, a reset between checks takes under a second.

**Can I run two sessions at once?**
No. One session runs at a time.

**What is the difference between `fail` and `invalid`?**
`fail` is the mod's or the check's fault. `invalid` means the environment failed (a crash, a hang, a stopped clock, a broken session, a stopped run) and says nothing about the mod: run the check again ([[Outcomes and Reasons]]).

**Where is the result?**
`.shakedown\runs\<run id>\result.json` in the project, with each machine's logs beside it. `run` prints its path ([[Results and Logs]]).

**Can I keep the game open to look at what a check left?**
Yes. Run against a session you started with `session start`: what a check leaves stays until the next check's reset. Look in the game window, or with `shakedown inspect`.

**How do I stop a run?**
Ctrl+C in its console, `shakedown run stop` from another, or `run_stop` from an agent. The result file is still written.

**How do I get my changed mod code into the session?**
`shakedown reload`. It restarts the game with your build command run in between ([[Reloading]]).

**Why does a reload restart the whole game?**
Arma 3 holds every mod file it has read and reads a changed one only in a new process.

## AI agents

**Which agents can drive it?**
Any MCP client. Claude Code picks it up from a `.mcp.json` beside `shakedown.toml` ([[Agent Tools]]).

**Does the session die when the agent's session ends?**
No. The runner owns the session; a new agent session's `status` finds it `ready`. Stop it with `session_stop` when done.

**Can the agent see my Steam account?**
No. Everything the framework returns has Steam IDs and the account's names replaced by `<steamid>` and `<steamname>`; crash dumps are the one exception ([[Security and Privacy]]).

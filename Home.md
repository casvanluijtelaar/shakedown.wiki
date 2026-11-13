# Shakedown

Shakedown is Playwright for Arma 3. It runs automated checks of an Arma 3 mod inside the live game, in singleplayer or on a dedicated server with game clients and headless clients, all on one Windows machine. You write checks in SQF. Shakedown starts the game, resets it between checks, runs each check, and tells you `pass`, `fail` or `invalid` with a reason.

> **Release state.** Shakedown 0.1.0 is in development: phase 1, the MVP. Its repository is private, and nothing is published yet. You install it by building it from the repository ([[Installing]]).

## What it does for a mod author

- **Starts the game once.** A session is a running game: one game client in singleplayer, or a dedicated server with up to 8 game clients and up to 8 headless clients. One session serves any number of runs ([[Sessions and the Runner]]).
- **Resets between checks.** Before every check the session goes back to the state its mission started in, in under a second ([[Resets and Cleanups]]).
- **Reaches every machine by name.** A check runs code, waits and asserts on `server`, `p1`, `p2`, `hc1` or a group such as `all` ([[Setups]], [[Check API]]).
- **Acts through the mod's real path.** A check fires the mod's scroll-menu actions by title and presses its CBA keybinds by name ([[Acting Through the Mod]]).
- **Explains every verdict.** `fail` means the mod, or the check, is wrong. `invalid` means the environment failed: a crash, a hang, a stopped clock. A script error on any machine fails the check and is traced to its machine and step ([[Outcomes and Reasons]], [[Script Errors]]).
- **Keeps the evidence.** Every run writes one result file, and each machine's log lines for the run and for each check ([[Results and Logs]]).
- **Reloads your code.** A changed mod file is brought into the running session by a game restart, with your build command run in between ([[Reloading]]).
- **Answers questions.** Between and during runs, you can run code on any machine, wait for a condition, try an assertion and inspect a machine ([[Asking a Running Game]]).
- **Works for an AI agent.** `shakedown mcp` gives an agent such as Claude Code every command as a tool ([[Agent Tools]]).
- **Runs unattended.** One command starts a session, runs the suite, stops the session and leaves nothing running ([[Unattended Runs]]).

## Where to start

1. [[Installing]] Shakedown.
2. Write a [[Project File]] for your mod.
3. Write your first check: [[Writing Checks]].
4. Run it: [[Running Checks]].
5. Look things up in the [[Check API]] as you need more.

Already have a PowerShell suite that starts the game and reads the RPT? See [[Porting a Suite]].

## A taste

```sqf
// @check SMOKE-01 A crate placed in front of p1 reaches every client
// @tags smoke

private _crate = ["build the scene", {
    ["p1", AGLToASL [100, 100, 0], 0] call skd_fnc_place;
    ["Land_WoodenBox_F", AGLToASL [100, 105, 0], 0] call skd_fnc_create
}] call skd_fnc_step;

["every client sees the crate", {
    ["clients", { !isNull (_this select 0) }, "==", true, "the crate exists", 10, [_this select 0]] call skd_fnc_expectEach;
}, [_crate]] call skd_fnc_step;
```

```
shakedown run --setup dedicated
```

## All pages

**Setting up:** [[Installing]] · [[Project File]] · [[Setups]] · [[Sessions and the Runner]]

**Writing checks:** [[Writing Checks]] · [[Check API]] · [[Building Scenes]] · [[Waits and Assertions]] · [[Acting Through the Mod]] · [[Resets and Cleanups]] · [[Script Errors]]

**Running checks:** [[Running Checks]] · [[Command Line]] · [[Results and Logs]] · [[Outcomes and Reasons]] · [[Unattended Runs]]

**A live session:** [[Reloading]] · [[Asking a Running Game]] · [[Agent Tools]] · [[Health and Lost Machines]] · [[Security and Privacy]]

**Help:** [[Porting a Suite]] · [[Troubleshooting]] · [[FAQ]]

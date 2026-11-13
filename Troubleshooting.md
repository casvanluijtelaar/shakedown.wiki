# Troubleshooting

Start with `shakedown status`. It works at any time, starts nothing, and shows the runner, the session with each machine's state, process id and profile folder, a failed start with its reason, and the run in progress. When a command exits 5, the framework itself failed: read `%LOCALAPPDATA%\Shakedown\runner.log`.

## A session does not start

`session start` checks its preconditions before it starts any game process, and when one fails it exits 4 naming everything missing:

```
The session cannot start; missing: a running Steam client of this user (start Steam and log in). Provide what is missing and start the session again.
```

| Missing | Fix |
|---|---|
| `a running Steam client of this user (start Steam and log in)` | Start Steam and log in to an account that owns Arma 3, then start again. |
| `the game executable ... (check game in shakedown.toml)` | Point `game` at the folder that holds `arma3_x64.exe`, and for a dedicated setup `arma3server_x64.exe`. |
| `the folder ... of mod ...` | Fix the mod's `path`, or build the mod first. |
| `the framework's addon file ... (install Shakedown again)` | Keep `@shakedown` next to `shakedown.exe`, or run `python tools/install.py` again. |
| `free ports 2402 to 2406 for the server; ... held by another program` | Stop the program holding them (often a game or server left from another run), or set `base_port` in `shakedown.toml`. |

Through the [[Agent Tools]] the same refusal is `precondition-failed`.

### Steam is running but the start fails

A game process that exits with code 53 during the start fails it with `Steam is not running or not logged in (p1 exited with code 53)`. The game exits with 53 when it cannot reach a logged-in Steam client. Make sure Steam is logged in, not only running, and is the same Windows user's.

### Error 20 reading file

A start can fail on the machine itself: a game process logs `Error 20 reading file` on one of the game's own base-game PBOs, such as `...\expansion\addons\rocks_f_exp.pbo`, and ends with `Application terminated intentionally` a few seconds after it starts. The failed start's reason holds the last RPT lines that name the file. This is a fault of the machine, not of Shakedown or your mod, and a second start works: run `session start` again.

### The start passes its ceiling

At `start_timeout` (180 s by default) the start fails, listing every machine that was not ready, with the last 20 RPT lines of the machine at fault. Look at those lines, and at each machine's RPT in its profile folder. A dedicated start with large mods may need a longer `start_timeout`. A client that hangs during its start is only seen at the ceiling, so the start waits the full time first.

### A start was refused, and the retry is too

A start refused for a missing precondition still starts the runner, which stays up about 60 s with no session. A retry within that minute meets that runner; that is expected, and the retry works once the precondition holds.

### Where the reason of a failed start is

`status` keeps a failed start, state `failed` with its reason, until the next `session start` or `session stop`. `session.json` in the session folder holds `reason: null` for a failed start, so read the reason from `status` before the runner exits, or from the machines' RPTs under `machines\` in the session folder.

## Ports

A dedicated server uses `base_port` (default 2402) and the next four ports, and the start refuses when one is held. Another game or server on the machine, or a server left by a session that did not stop, holds them. Check `shakedown status` for a session still up and stop it with `shakedown session stop`. Otherwise give the project another `base_port`, from 1024 to 65530. A singleplayer setup uses no server port.

## The project file is refused

A command that reads `shakedown.toml` refuses a file with a mistake, exit code 3, naming the key and its line ([[Project File]]). The folder of the check files is the key `tests`, default `tests`. A file that names it with `checks` is refused:

```
shakedown.toml, line 2: unknown field `checks`, expected one of `game`, `tests`, `base_port`, `mods`, `setups`. Fix the key as contract/cli.md describes the project file.
```

Write `tests = "<folder>"` instead, or drop the key and keep the check files in `tests\` beside `shakedown.toml`. Through the [[Agent Tools]] the same refusal is `config-error`.

## A broken session

`status` shows the session `broken` with a `reason`: a machine was lost, a reset failed, or a reload failed. Every check run on it ends `invalid` / `session-broken`, `run` is refused with exit 4, and `reset` is refused.

1. Read the reason in `status`: the message, the machine and its last 20 RPT lines.
2. Look while it is still up: `shakedown inspect`, `shakedown logs --machine <m>`, `shakedown errors`, `shakedown exec` on the machines that answer ([[Health and Lost Machines]]).
3. Get out with `shakedown reload`, which on a broken session restarts the game of every machine, or with `shakedown session stop`.

## Checks end `invalid` / `unhealthy`

A machine's mission time or frame stopped while it still answered. On a remote machine, the likeliest cause is a game client whose remote desktop stream was cut: a client window renders only while someone is connected to the desktop. A singleplayer game paused with Escape stops its clock too. Keep the desktop connected while a session with game clients runs, or run what you can on a dedicated server and headless clients, which have no window.

## Checks end `invalid` / `machine-lost`

A process exited (a crash, or something ended it), or the machine stopped answering for 10 s. The message says which, with its exit code and crash dumps under `dumps\` in the run folder. A crash in the mod is still worth investigating: run the check again and read the machine's last RPT lines in the evidence.

## Checks end `invalid` / `reset-failed`

The reset could not bring the session back within 15 s. The message lists what did not match, each item naming its machine, or names the check whose cleanup did not end. Common causes:

- a cleanup that runs long or never ends: keep cleanups short;
- an ACE version without the full heal the reset uses: the message names the ACE version;
- a unit the check made still acting during the reset, such as an enemy whose shot hits a player who is already back at the start.

## Checks fail with errors you did not cause

- A `script-error` from the game's death-camera script, such as `Undefined variable ... tsw_camtargetunit`, can follow a singleplayer check in which `p1` died.
- On a dedicated session, the server can log `Server: Object n:nnn not found` for a dead player's body the reset deletes while it still falls, about once in 40 kills. It comes from the game and the reset, not from your mod.

## The run stops at its runner ceiling

`invalid` / `run-stopped` with "The run reached its runner ceiling" means the run took longer than the sum of its checks' `@timeout` plus 60 s. A check's `@timeout` is too short for what it, its reset or its cleanups take: raise it ([[Unattended Runs]]).

## A command says the runner does not answer

```
The runner (process 12380) does not answer. Ending that process ends its session's game processes with it; the next command then starts a fresh runner.
```

The runner is paused, hung, or of another Shakedown version left from before an install. Resume it, or end it by the process id it names, and only by that id: `taskkill /PID 12380 /F`. Its game processes end with it, and the next command starts a fresh runner that clears what the old one left ([[Sessions and the Runner]]).

**Never delete `runner.json`** while a runner holds a session: the next command would start a second runner, whose start-up recovery ends the first session's game.

## The install fails

- **The binary is locked.** A runner is still running. Stop the session, wait for the runner to exit (60 s after its last session stopped), or end it by the process id `status` gives, then install again.
- **A real folder named `skdfx`, `skdfx_cba` or `@skd_fixture` is in the game folder.** The install links those names to the fixtures and will not replace a real folder. Move it away.
- **HEMTT is missing.** The Windows install builds the addon with HEMTT 1.23; put it on `PATH`.

## A check's header is wrong

`shakedown list` names every header mistake, with the line, without the game. The check itself ends `fail` / `check-error` with the same message ([[Writing Checks]]).

## Code on a client sees `objNull`

On a dedicated session, a client sees an object the server just created a moment later. `skd_fnc_on` looks an object up once, so it can get `objNull`. Wait for the object on that machine with `skd_fnc_waitUntil` first ([[Building Scenes]]).

## Editor cannot save a mod file while a session runs

The game holds every loose mod file it reads. Load a build of your files, not your files themselves, and do not load the mod through `hemtt dev` or `hemtt launch` links ([[Reloading]]).

## Nothing must be left running

After a run, `shakedown status` shows no session, and no `arma3_x64` or `arma3server_x64` process of the session runs. If a session is still up, `shakedown session stop` ends it. End a game process by its process id from `status`, never by name: another Arma 3 on the machine may not be yours.

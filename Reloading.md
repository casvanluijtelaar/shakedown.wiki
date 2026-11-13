# Reloading

A session is kept up across many runs. When you change a file, `shakedown reload` brings the change into the session without `session stop` and `session start`. A changed check needs nothing at all: checks are read from disk for every execution.

## The levels

Every changed file is classified, and the highest level any file needs is the level applied:

| Change | Level | Why |
|---|---|---|
| A check file | `none` | Checks are read fresh for every execution. |
| Any `.sqf` of a watched mod | `game-restart` | The game holds every mod file it has read and reads a changed one only in a new process. |
| A new or deleted file | `game-restart` | File patching finds only files in the built PBO, so the mod must be rebuilt (or, with a `rebuild`, the game restarts after it). |
| `config.cpp` and any other file (`.hpp`, `.h`, `.inc`, `.ext`, string tables, models, textures, sounds) | `game-restart` | Config is read at game start; the others are not reloaded by file patching. |

When the mod has a `rebuild`, each `game-restart` reason ends with "The mod's rebuild runs while no game process runs."

### Why every change of mod code restarts the game

Arma 3 opens each loose mod file it reads, shared for reading only. While a game process holds the file, nothing can write or replace it, and every machine keeps reading the content it holds, across a mission restart, until it lets go of the file at a time nothing the framework does controls. Only a stopped process is sure to let go of a file, and only a new one is sure to read the changed file. So a reload does it in one step: it stops every game process, makes the change while none runs, and starts them again.

## Setting a mod up for reload

The game must load a **build** of your files, not your files themselves, so the file you edit is never the one the game holds. Give the mod three more keys in `shakedown.toml`:

```toml
[mods.mymod]
path = 'C:\path\to\mymod\.hemttout\build'     # the build the game loads
patch = "mymod_main"
source = 'C:\path\to\mymod\addons'            # your files, which reload watches
prefix = 'z\mymod\addons'
rebuild = 'cd /d C:\path\to\mymod && hemtt build'
```

- `source` is the folder of your addon folders. `reload` compares every file under it with the snapshot taken when the session last became ready.
- `prefix` is the game path of `source`.
- `rebuild` is your own command that makes the build from your files. The reload runs it with `cmd /C` in the project folder after every game process has ended and before any starts again, so it can overwrite files the game held. It must end with exit code 0 within 120 s; its output goes to `rebuild-<mod>.log` in the session folder. It is read fresh at each reload, so adding it needs no new session.
- Do **not** load a mod through `hemtt dev` or `hemtt launch` links to watch it. Those link the game folder back to your own files, which the game then holds, and your editor cannot save them while a session runs.

A mod with no `rebuild` is still reloaded: the processes stop and start, and read whatever build is there. Shakedown builds nothing itself.

## Running a reload

```
shakedown reload                        # what changed under the watched folders since the session was last ready
shakedown reload checks\crate\open.sqf  # the files named, relative to the current folder
shakedown reload --json
```

Changed files are found by content: a file with new content, a new file and a deleted file. A file named on the command line is classified whether it changed or not, which is how you ask for a game restart without a change: name a `config.cpp`. A file outside every watched folder and the checks folder is refused, exit 3, naming the watched folders.

- **`none`** is applied at once: nothing in the game changes, and the next run reads the checks from disk.
- **`game-restart`** stops every process of the session, runs each setup mod's `rebuild` in the order of the setup's mods, and starts the processes again in the same session folder, each machine a new start with its start number one higher and its own profile folder (`machines\<name>-<start>`). Every machine captures a new baseline, and the runner takes a new snapshot of the watched files.

On the test machine a game restart of a dedicated session with two clients took about 82 s with a trivial rebuild, about as long as starting the session; a singleplayer session took about 45 s. A setup that loads more mods takes longer to start, and so to reload.

### The reload result

```json
{
  "id": "rl-20261109-140312-4",
  "state": "done",
  "level": "game-restart",
  "files": [{"path": "C:\\path\\to\\mymod\\addons\\main\\functions\\fnc_fire.sqf", "level": "game-restart", "reason": "The game holds every mod file it has read and reads a changed one only in a new process, so the game restarts. The mod's rebuild runs while no game process runs."}],
  "machines": ["server", "p1", "p2"],
  "reason": null,
  "started_at": "2026-11-09T14:03:12.104Z",
  "duration_s": 81.8
}
```

`machines` are the machines the reload reached. `duration_s` is the time from the order to every machine ready on the new code, the rebuild included. The `reload` agent tool returns when the reload is done, or after 50 s with state `applying`; `shakedown status` then shows it as `last_reload`.

### Refused while busy

A reload is refused, exit 4 (the tools: `session-busy`), while a run, another reload or a reset is in progress, naming it. The run goes on untouched, and the change waits in your files until you ask again:

```
$ shakedown reload
Session s-20261111-194841 is running run r-20261111-194939-6 (0 of 1 checks done, now at slow), so it cannot reload now. Wait for the run to end, or stop it with `shakedown run stop`.
```

## Rerunning the checks a fix touches

Tag every check that proves a bug or finding with its id, `// @tags BUG-7`, and after the fix reload and rerun them by the tag:

```
shakedown reload
shakedown run --tag BUG-7
```

## A reload that does not complete

When a machine does not come back during a game restart, because its process exits or the start ceiling passes, the reload ends `failed`, exit 4, with `reason` naming the level, the machine and why, and the session is `broken` with the same reason. A `rebuild` that exits with another code or passes 120 s still lets every machine come back on the files as they are, then fails the reload the same way, naming the mod and its log, with the lead as the machine.

A run asked on a broken session is refused, exit 4 (the `run` tool: `session-broken`), naming `shakedown reload`.

`shakedown reload` on a broken session always restarts the game, whatever the files need, running the rebuilds again. It is the way back for a session broken by a lost machine, a failed reset or a failed reload. The other way is `shakedown session stop`.

## `partial` reloads

Every check execution in the result file has a `reload` field. It would be `partial` after a reload of mod code inside the running mission, where handlers the mod registered keep the old code. No such reload exists, so every execution records `full`: the checks ran on the code the game started with.

## A fresh mission instead

A mission restart, asked by `// @reset mission` in a check's header, gives a check a freshly started mission, but does not reload changed mod files ([[Resets and Cleanups]]).

## Not yet

- Reloading a changed function inside the running mission, without a game restart: the game holds the files it read.

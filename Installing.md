# Installing

Shakedown is not published yet: you build it from its repository. This page says what the machine needs, how to build and install, what the install folder holds and which files Shakedown keeps for itself.

## What the machine needs

- 64-bit Windows 10 or 11 with Arma 3 installed by Steam, on the stable branch, version 2.22 or later.
- The Steam client running and logged in to an account that owns Arma 3. Without it the game exits at once, and the session start fails.
- To build from source: the Rust toolchain 1.99 or later, HEMTT 1.23 and Python 3, each on `PATH`.
- CBA_A3 only when your mod needs it, or when a check presses a CBA keybind ([[Acting Through the Mod]]). Shakedown is built against CBA_A3 3.19.0.
- ACE3 is optional. With ACE medical loaded, the reset gives each player ACE's full heal, checked against ACE3 3.21.2 ([[Resets and Cleanups]]).

On macOS and Linux, `list`, `status`, `guide`, `version` and `shakedown mcp` work with no game, so an AI agent on a Mac can read checks and the contract. Starting a session needs Windows.

## Build and install on Windows

From the root of the Shakedown repository:

```
python tools/install.py
```

The script builds the `shakedown` binary and the extension in release mode, builds the `@shakedown` addon and the two fixture mods with HEMTT, and assembles the install folder `target\shakedown\`. To install somewhere else, give the folder as the first argument:

```
python tools/install.py C:\Tools\Shakedown
```

The game folder is Steam's default unless the `SHAKEDOWN_GAME` variable or `--game <folder>` names another:

```
python tools/install.py --game D:\Games\Arma3
```

Then put the install folder on `PATH`, so you can call `shakedown` from any project and an AI agent's `.mcp.json` finds it. Or call it by its full path.

### What the install folder holds

```
shakedown.exe
@shakedown\addons\shakedown_main.pbo     the in-game agent and the check API
@shakedown\shakedown_x64.dll             the extension
fixtures\@skd_fixture\                  the fixture mod, which needs nothing but the game, with its
                                        extension skdfx_x64.dll, which ends a game process on demand
fixtures\@skd_fixture_cba\              the fixture mod with a CBA keybind
fixtures\skdfx\, fixtures\skdfx_cba\    the fixtures' unpacked files
```

- `shakedown.exe` finds `@shakedown` next to itself, so keep them together.
- The fixtures are small mods the framework's own tests run against. Your project loads them only when one of its setups names them. On Windows the install links three folders in the game folder to the installed fixtures: `skdfx`, `skdfx_cba` and `@skd_fixture`. A link left by an earlier install is replaced; a real folder with one of those names stops the install.
- The first dedicated session links `<game>\@shakedown` to the installed `@shakedown`. Every later dedicated start points that link at the `@shakedown` of the `shakedown.exe` that starts it. A dedicated server and a headless client load an extension only from inside the game folder, which is why the link exists.

### Installing again

Install again only while no runner runs: Windows keeps the binary of a running runner locked. A runner exits by itself 60 s after its last session stopped. Stop your session with `shakedown session stop`, check with `shakedown status` that the runner is `not-running`, then install.

## Build on macOS or Linux

A Mac or Linux machine needs only the `shakedown` binary, and to build it the Rust toolchain 1.99 or later; neither HEMTT nor the game. From the repository root:

```
cargo build --release -p shakedown
```

The binary is `target/release/shakedown`. Put `target/release/` on `PATH`, or copy the binary into a folder on `PATH`. `tools/install.py` is for Windows: it builds the addon and the fixtures with HEMTT, and stops where HEMTT is missing.

## Check the install

```
shakedown version
```

prints the framework version, such as `shakedown 0.1.0`. With `--json` it prints `{"version": "0.1.0"}`.

## The runner and its files

Every command except `list`, `guide`, `version` and `mcp` talks to the **runner**, a background process that the first such command starts and that outlives it. `status` asks a runner that runs and starts none: with no runner it answers `not-running`. The runner owns the session's game processes: when it ends, however it ends, they end with it ([[Sessions and the Runner]]).

The runner keeps its own files in `%LOCALAPPDATA%\Shakedown\`:

| File | Holds |
|---|---|
| `runner.json` | The running runner's port, token, process id and start time, readable by the current user alone. Deleted when the runner exits. Leave it alone ([[Troubleshooting]]). |
| `record.json` | The run record: every session the runner started, with its game processes and its mission copy, so that the next runner can clear what a runner that died left. |
| `runner.log` | One line per thing the runner did: how a client started it, its start, what its start-up recovery cleared, each process started or stopped, each connection refused, each run written, and a panic or console event that ended it. |

When a command says the framework failed (exit code 5), `runner.log` says what happened.

A project gets one folder of its own, `.shakedown\`, with a `.gitignore` that ignores everything in it. Sessions and runs are written there and nowhere else in the project.

## When a session does not start

Before it starts any game process, `session start` checks that:

- `arma3_x64.exe` (and for a dedicated setup `arma3server_x64.exe`) is in the `game` folder;
- a `steam.exe` of the current user runs;
- every mod folder of the setup exists;
- the installed `@shakedown` holds its PBO and its extension;
- for a dedicated setup, the five ports from `base_port` are free.

When one fails, the start is refused with exit code 4 and a message that names everything missing. [[Troubleshooting]] covers each case.

## Not yet

- No release download, package or installer: build from the repository.
- A start refused for a missing precondition still starts the runner, which stays about 60 s with no session ([[Troubleshooting]]).

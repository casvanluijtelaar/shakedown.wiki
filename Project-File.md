# Project File

A project is a folder that holds a `shakedown.toml`. It names the game, the mods, and the setups a session can start. Every command finds the project from the current folder upward, or takes `--project <dir>`. Every command reads the file fresh, so an edit takes effect at the next command.

## A full example

```toml
game = 'C:\Program Files (x86)\Steam\steamapps\common\Arma 3'
tests = "tests"
base_port = 2402

[mods.cba]
path = 'C:\Program Files (x86)\Steam\steamapps\workshop\content\107410\450814997'
patch = "cba_main"

[mods.mymod]
path = '..\..\.hemttout\build'      # the build the game loads
patch = "mymod_main"
source = '..\..\addons'             # your own files, which reload watches
prefix = 'z\mymod\addons'
rebuild = "hemtt build"

[setups.sp]
mode = "singleplayer"
mods = ["cba", "mymod"]

[setups.dedicated]
mode = "dedicated"
clients = 2
headless = 1
mods = ["cba", "mymod"]
world = "VR"
spawn = [100, 100]
start_timeout = 180
```

A project with no mod at all declares `mods = []` in its setup and no `[mods.*]` table.

## Top-level keys

| Key | Needed | Default | Meaning |
|---|---|---|---|
| `game` | yes | - | The Arma 3 folder, the one that holds `arma3_x64.exe`. |
| `tests` | no | `"tests"` | The folder of the check files ([[Writing Checks]]). |
| `base_port` | no | `2402` | A dedicated server's game port, 1024 to 65530. It and the next four ports must be free. |

## Mods: `[mods.<name>]`

One table per mod. The name is yours: letters, digits and `-`, starting with a letter. Setups refer to mods by this name.

| Key | Needed | Meaning |
|---|---|---|
| `path` | yes | The mod's folder, as the game's `-mod` takes it: a Workshop folder, a `@mod` folder, or a build output such as HEMTT's `.hemttout\build`. |
| `patch` | no | A `CfgPatches` class of the mod. Every machine reports that class's `versionStr` as the game loaded it, and the result file records it. Give it, so every result says which version of the mod it judged. |
| `source` | no | The folder of your own files of the mod, the one that holds its addon folders. `reload` watches it ([[Reloading]]). |
| `prefix` | with `source` | The game path of `source`, such as `'z\mymod\addons'`. |
| `rebuild` | no | A command line that makes the build the game loads from your files, such as `hemtt build`. A `game-restart` reload runs it with `cmd /C` in the project folder, after every game process has ended and before any starts again. It must end within 120 s with exit code 0. It is read fresh at each reload. |

## Setups: `[setups.<name>]`

A setup is a mode, its machines and the mods it loads. A session is always a session of one setup. The name follows the same rule as a mod name. [[Setups]] explains singleplayer and dedicated in detail.

| Key | Needed | Default | Meaning |
|---|---|---|---|
| `mode` | yes | - | `"singleplayer"` or `"dedicated"`. |
| `clients` | no | `1` | A dedicated setup's game clients, `p1` to `pN`, 1 to 8. |
| `headless` | no | `0` | A dedicated setup's headless clients, `hc1` to `hcN`, 0 to 8. |
| `mods` | yes | - | The names of the mods to load, in load order. The framework's own addon is loaded after them. |
| `world` | no | `"VR"` | The world the session mission is on: its class name in `CfgWorlds`. |
| `spawn` | no | `[100, 100]` | Where `p1` starts. `pN` starts 10 m further east per N. |
| `start_timeout` | no | `180` | Seconds from the first launch to the session being ready, 30 to 1800. |

A singleplayer setup always has one game client, `p1`, and no headless client: `clients` and `headless` are ignored for it.

On the test machine a dedicated start of a server, two clients and a headless client takes about 45 s, so a `start_timeout` below 60 s cannot hold it. A setup that loads large mods, such as CBA_A3 and ACE3, starts slower.

## Paths

- **Use single quotes** for Windows paths. A TOML literal string keeps backslashes as they are; in double quotes `\` starts an escape.
- **A relative path is relative to the project folder**, and may climb out of it with `..`. With the project in `acceptance\shakedown\` of your mod's repository, `path = '..\..\.hemttout\build'` names the repository's build. Shakedown resolves `.` and `..` before it starts the game, so a committed `shakedown.toml` needs no absolute path to your mod and works in every checkout.
- `game` and the Workshop paths of CBA_A3 and ACE3 are usually absolute.

## Where to put the project

Anywhere. Two common layouts:

- In its own folder of the mod's repository, such as `acceptance\shakedown\`, with `tests\` beside `shakedown.toml`, and mod paths that climb up to the repository's build.
- At the repository root, with `tests\` beside `shakedown.toml`, or `tests = "acceptance/tests"` or similar for another folder.

If an AI agent will drive Shakedown, put a `.mcp.json` beside `shakedown.toml` ([[Agent Tools]]).

## Mistakes in the file

An unknown key, a missing key, a value of the wrong type or out of range, or a setup that names an undeclared mod is refused with exit code 3, naming the key and its line:

```
shakedown.toml, line 12: setups.sp.start_timeout must be a whole number from 30 to 1800, got 5.
```

The folder of the check files is the key `tests`. A file that names it with `checks` is refused the same way, as an unknown key:

```
shakedown.toml, line 2: unknown field `checks`, expected one of `game`, `tests`, `base_port`, `mods`, `setups`. Fix the key as contract/cli.md describes the project file.
```

A setup name the file does not declare, such as `--setup nosuch`, is refused with the setups it does declare. Through the [[Agent Tools]], the first is `config-error` and the second `unknown-setup`.

## What Shakedown writes in the project

Only `.shakedown\`, which holds a `.gitignore` of `*`, so git never sees a session or a run:

```
.shakedown\
  sessions\<session id>\    the generated mission, a dedicated session's server.cfg, each machine's profile folder
  runs\<run id>\            result.json and the logs of each run
  results\                  long results of the agent tools
```

## Not yet

- The file has no key for extra game start options, server options or difficulty settings; the keys above are all there are, and any other key is refused.
- Late joiners (a client that joins after the session started) are not part of a setup.

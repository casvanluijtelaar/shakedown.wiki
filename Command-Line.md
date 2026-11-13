# Command Line

One binary, `shakedown`, does everything. This page lists every command and option. Every command except `list`, `guide`, `version` and `mcp` talks to the runner; `status` asks a runner that runs and starts none, and every other such command starts one when needed ([[Sessions and the Runner]]).

## Common options

| Option | Meaning |
|---|---|
| `--project <dir>` | Use this project folder, instead of the nearest folder upward from the current one that holds `shakedown.toml`. |
| `--json` | Print one JSON document on stdout and nothing else: the structured content of the command's twin agent tool. Messages go to stderr. |
| `--help` | Show the commands, or a command's options. |
| `--version` | Print the version. |

Without `--json`, output is short lines of text for a person. Its wording may change; its information does not. Write scripts against `--json`.

## Commands

| Command | Does | Agent tool |
|---|---|---|
| `shakedown status` | The runner, the session and its machines, the active run, the last reload. Shows a failed start until the next `session start` or `session stop`. Works with no runner, and with one that does not answer. | `status` |
| `shakedown session start --setup <name>` | Starts a session; returns when it is `ready` or `failed`. | `session_start` |
| `shakedown session stop` | Stops the session; returns when nothing of it runs. Clears a failed start that `status` still shows, and exits 0. During a run, stops the run first. | `session_stop` |
| `shakedown list [<id>...] [--tag <tag>]...` | Lists checks from the files, with no runner, each selected check once. A check with a header mistake is listed with it. | `list_checks` |
| `shakedown run [<id>...] [--tag <tag>]... [--setup <name>]` | Runs the selection and returns when the run ends, printing one line per check execution. With `--setup` and no session, starts one and stops it after. | `run_start`, `run_status`, `run_result` |
| `shakedown run stop` | Stops the active run and returns once its result file is written. With no run active, exits 4. | `run_stop` |
| `shakedown reset` | Resets the session in place. | `reset` |
| `shakedown reload [<file>...]` | Reloads changed files at the level they need ([[Reloading]]). On a broken session, restarts the game. | `reload` |
| `shakedown exec --machine <m> (--code <sqf> \| --file <path>) [--args <json>] [--ceiling <s>]` | Runs SQF on a machine or a group; prints the value and any script errors. | `exec` |
| `shakedown wait --machine <m> --condition <sqf> [--description <text>] [--args <json>] [--ceiling <s>]` | Waits for a condition on one machine. | `wait_until` |
| `shakedown expect --machine <m> --value <sqf> --op <op> --expected <json> [--args <json>] [--ceiling <s>]` | Tries an assertion live, as `skd_fnc_expectOn` would. | `expect` |
| `shakedown inspect --machine <m> [--near <netId>] [--radius <m>]` | A compact state summary of a machine. | `inspect` |
| `shakedown logs --machine <m> [--run <id>] [--check <id>] [--grep <regex>] [--last <n>]` | A machine's log lines, redacted. | `logs` |
| `shakedown errors [--machine <m>] [--run <id>] [--check <id>]` | Script errors caught in the session. | `errors` |
| `shakedown guide` | How to use Shakedown and write a check, in short. | `guide` |
| `shakedown version` | The framework version. | - |
| `shakedown mcp` | Runs the MCP server on stdio ([[Agent Tools]]). | - |

`shakedown runner` runs the runner itself. The other commands start it; it is not for direct use.

## Option defaults and limits

| Option | Default | Limits |
|---|---|---|
| `exec --ceiling` | 10 | above 0, at most 600 |
| `wait --ceiling`, `expect --ceiling` | 10 | above 0 |
| `inspect --radius` | 50 | metres |
| `logs --last` | 200 | lines |
| `--args`, `--expected` | - | JSON: `--args` an array, `--expected` any value |

`--op` is one of `==`, `!=`, `<`, `<=`, `>`, `>=`, `~=`, `in`, `contains`.

The command line has no 60 s limit per call; `run`, `session start`, `reload` and `exec` wait up to their own ceilings. The agent tools have one ([[Agent Tools]]).

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Done. For `run`: every executed check passed. |
| `1` | `run`: at least one check `fail`. |
| `2` | `run`: no check `fail`, and at least one `invalid`, or the run was stopped. |
| `3` | The request is wrong: an unknown command, option, check, machine or setup, a malformed project file, SQF that does not compile. The message says what to fix. |
| `4` | The request is right but cannot be done now: no session, a session already running, a missing precondition (Steam, the game, a mod folder, the addon, a free port), a session start or reload that ended `failed`, the session is `broken` or busy with a run, a reload or a reset, the runner refused, or the runner does not answer or runs another version. The message says what to do. |
| `5` | The framework itself failed. The message gives the path of `runner.log`. |

`exec`, `wait` and `expect` exit 0 when they got an answer, whatever the answer: a `wait` that ended at its ceiling and an `expect` that did not hold say so in their output.

## Ctrl+C and Ctrl+Break

A run started by `shakedown run` is stopped when the command receives Ctrl+C or Ctrl+Break, from the moment the command starts, also while the session it starts is starting. The command then prints the run's lines and summary, stops a session it started, and exits by the outcomes. A further Ctrl+C or Ctrl+Break is taken as the same stop. A program that drives the command line sends Ctrl+Break to the command's process group.

Ctrl+C on `exec`, `wait`, `expect` or `inspect` stops the code on the machine.

## Examples

```
shakedown --project C:\path\to\mymod\acceptance\shakedown status --json
shakedown session start --setup dedicated
shakedown run --tag smoke
shakedown exec --machine all --code "count allPlayers" --json
shakedown wait --machine p1 --condition "!isNil 'mymod_ready'" --ceiling 20
shakedown expect --machine p1 --value "damage player" --op "<" --expected 0.5
shakedown inspect --machine p2 --radius 20
shakedown logs --machine server --check rope/US-012-hook --grep "Error"
shakedown errors --machine p1
shakedown reload
shakedown session stop
```

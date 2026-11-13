# Results and Logs

Every run writes exactly one result file, also when it was stopped or its session broke, and keeps each machine's log lines beside it. Nothing in them names the Steam account the game ran on ([[Security and Privacy]]).

## The run folder

```
<project>\.shakedown\runs\<run id>\
  result.json                  the result file
  logs\<machine>.log           each machine's log lines for the whole run, redacted
  checks\<n>\<machine>.log     each machine's log lines for check execution n (1-based, in run order), redacted
  dumps\<machine>\<file>       each crash dump a machine lost during the run left in its profile folder
```

Every path inside `result.json` is relative to this folder. Git ignores everything under `.shakedown\`.

## The result file

`result.json` is valid against the JSON Schema `spec/contract/result.schema.json` in the Shakedown repository. Its top level:

| Field | Holds |
|---|---|
| `schema` | Always `"shakedown/result/1"`. A change that breaks a reader raises the number. |
| `framework_version` | The version of the `shakedown` binary that wrote it. |
| `run` | `id`, `state` (`finished` or `stopped`), `stopped_reason` (`by-hand`, `run-ceiling`, `session-stopped` or `null`), `started_at`, `ended_at`, `duration_s`, and `selection`: the ids and tags it was given. |
| `session` | `id`; `setup` with its name, mode, client and headless counts, world and mod names; and `machines`. |
| `session.machines` | Every machine start that took part in the run: `name`, `kind`, `start`, `game_version`, `mods` (each mod with a `patch`: its version as that machine loaded it), `end_state`, and for a lost machine `lost` ([[Health and Lost Machines]]). |
| `summary` | `total`, `pass`, `fail`, `invalid`, `not_run`. `total` is `pass + fail + invalid + not_run`. |
| `checks` | One entry per check execution, in run order. |
| `not_run` | Each selected check that did not execute, one entry per time it was given, with reason `setup` (its `@setups` leaves the session's setup out) or `run-stopped`. |
| `reloads` | Every reload done in the session between the run's start and end. |
| `logs` | The path of each machine's log for the run. |

### A check execution

| Field | Holds |
|---|---|
| `check_id`, `name`, `tags` | From the check file as it was read for this execution. |
| `repeat` | Which time the run executes this check, from 1; `check_id` and `repeat` name one execution. |
| `outcome` | `pass`, `fail` or `invalid`. |
| `reason` | `null` for `pass`. Otherwise `kind`, `message`, `machine` (when there is one) and `at`, the wall-clock time of the cause ([[Outcomes and Reasons]]). |
| `started_at`, `ended_at`, `duration_s` | Wall clock, from the start of the reset to the outcome. |
| `reload` | `full`: the check ran on the code the game started with. |
| `steps` | Every step in the order it started, nested steps after their parent: `path`, `machine`, `state`, `start` and `end` (each `{utc, tick, time, frame}`), `duration_s`, `error`. A step still running when the check ended has state `running` and no end. |
| `errors` | Every script error caught on any machine, from the start of the reset to the end of the wait for errors in flight ([[Script Errors]]). |
| `evidence.failed_step` | The path of the step the outcome was decided in. |
| `evidence.observed` | The last value each machine read in the wait or assertion that failed. |
| `evidence.attached` | What the check attached with `skd_fnc_evidence`, for every outcome. |
| `evidence.logs` | The path of each machine's lines for this check, `checks/<n>/<machine>.log`, for every outcome. |

### Values

SQF values, in the result file and in every command's JSON, are written as JSON:

| SQF value | JSON |
|---|---|
| Number, String, Boolean, Array | as is |
| HashMap with only String keys | object |
| HashMap with any other key | `{"$type": "hashmap", "pairs": [[key, value], ...]}` |
| `nil` | `null` |
| Object | `{"$type": "object", "netId": "<netId>", "class": "<typeOf>", "alive": <bool>}`; a null object has `"netId": ""` |
| Group | `{"$type": "group", "netId": "<netId>"}` |
| Side | `{"$type": "side", "name": "<str side>"}` |
| Code | `{"$type": "code", "text": "<toString>"}` |
| Any other type | `{"$type": "<typeName>", "text": "<str value>"}` |

An object or group given in that shape as `--args` to `exec`, `wait` or `expect` arrives in the game as the object or group.

### An example

```json
{
  "schema": "shakedown/result/1",
  "framework_version": "0.1.0",
  "run": {
    "id": "r-20261104-213706-1", "state": "finished",
    "started_at": "2026-11-04T21:37:06.123Z", "ended_at": "2026-11-04T21:37:19.880Z", "duration_s": 13.757,
    "selection": { "ids": [], "tags": ["US-012"] }, "stopped_reason": null
  },
  "session": {
    "id": "s-20261104-213512",
    "setup": { "name": "dedicated-2", "mode": "dedicated", "clients": 2, "headless": 0, "world": "VR", "mods": ["cba", "agh"] },
    "machines": [
      { "name": "server", "kind": "server", "start": 1, "game_version": "2.22.154089 stable",
        "mods": [{ "mod": "cba", "patch": "cba_main", "version": "3.19.0.260811" }], "end_state": "ready" },
      { "name": "p1", "kind": "client", "start": 1, "game_version": "2.22.154089 stable",
        "mods": [{ "mod": "cba", "patch": "cba_main", "version": "3.19.0.260811" }], "end_state": "ready" },
      { "name": "p2", "kind": "client", "start": 1, "game_version": "2.22.154089 stable",
        "mods": [{ "mod": "cba", "patch": "cba_main", "version": "3.19.0.260811" }], "end_state": "ready" }
    ]
  },
  "summary": { "total": 1, "pass": 0, "fail": 1, "invalid": 0, "not_run": 0 },
  "checks": [
    {
      "check_id": "rope/US-012-hook-holds", "name": "US-012 A hook thrown at a wall holds a player's weight",
      "tags": ["US-012", "smoke"], "repeat": 1, "outcome": "fail",
      "reason": { "kind": "assertion", "message": "ropes attached to the wall: expected >= 1 on every machine; p2 read 0 for 10 s.", "machine": "p2", "at": "2026-11-04T21:37:19.650Z" },
      "started_at": "2026-11-04T21:37:06.200Z", "ended_at": "2026-11-04T21:37:19.700Z", "duration_s": 13.5,
      "reload": "full",
      "steps": [
        { "path": ["every machine sees the rope"], "machine": "server", "state": "failed",
          "start": { "utc": "2026-11-04T21:37:09.600Z", "tick": 412.5, "time": 301.2, "frame": 20311 },
          "end": { "utc": "2026-11-04T21:37:19.650Z", "tick": 422.6, "time": 311.3, "frame": 20817 },
          "duration_s": 10.05, "error": "ropes attached to the wall: p2 read 0" }
      ],
      "errors": [],
      "evidence": {
        "failed_step": ["every machine sees the rope"],
        "observed": { "server": 1, "p1": 1, "p2": 0 },
        "attached": [],
        "logs": { "server": "checks/1/server.log", "p1": "checks/1/p1.log", "p2": "checks/1/p2.log" }
      }
    }
  ],
  "not_run": [],
  "reloads": [],
  "logs": { "server": "logs/server.log", "p1": "logs/p1.log", "p2": "logs/p2.log" }
}
```

## The logs

Every machine writes its RPT into its profile folder in the session folder (`status` shows each machine's `profile`). At the start and end of a run, and of each check execution, every machine writes a marker line into its RPT:

```
 7:15:18 [shakedown] r-20261106-071512-1#3 start 2026-11-06T07:15:18.412Z
```

The key is the run id, or `<run id>#<n>` for the run's `n`th check execution. The run folder keeps the lines between each pair, redacted: the whole run in `logs\<machine>.log`, each check from its reset to its end in `checks\<n>\<machine>.log`. The engine writes a line to the RPT about half a second after a script writes it, so the runner waits for each end marker to reach the file before it cuts the lines. A machine lost during a check gets its lines up to its last one.

### Reading logs: `shakedown logs`

`shakedown logs --machine <m>` prints a machine's log lines, redacted. It works while a run is going and while the session is broken.

| Option | Takes the lines from |
|---|---|
| none | The machine's RPT in the running session, up to now. |
| `--run <id>` | That run's `logs\<machine>.log`. |
| `--check <id>` | The check's lines: while it executes, its lines so far; otherwise its last execution in the newest run that has one, or in the run `--run` names. |
| `--grep <regex>` | Only the lines the regular expression matches. |
| `--last <n>` | The last `n` lines of those, default 200. |

```
shakedown logs --machine p2 --check US-028-on-p2 --grep "Error"
shakedown logs --machine server --last 50 --json
```

With `--json` it prints `{"lines": [...], "truncated": ..., "path": ...}`: `truncated` is `true` when more lines matched than it printed, and when the lines pass 20,000 characters it prints the last ones that fit and `path` names the file that holds them all.

## The evidence of a failed check

A check that does not pass keeps:

- `reason`: the kind, a message, the machine it concerns and the time of the cause. A wait at its ceiling names what was awaited and the ceiling.
- `evidence.failed_step`: the step it failed in; for a script error, the error's step.
- `evidence.observed`: the last value the failed wait or assertion read on each machine.
- `evidence.attached`: what the check attached.
- `evidence.logs`: each machine's lines for the check.
- `errors`: every script error, expected or not.
- For a lost machine: its last 20 RPT lines as an attachment, and its crash dumps under `dumps\`.

## Other files

| File | Where | Holds |
|---|---|---|
| `session.json` | Each session folder, when the session ends | Its `id`, `state`, `reason`, `stopped_at`. |
| `audit.jsonl` | Each session folder | Every piece of code sent to a machine ([[Security and Privacy]]). |
| `rebuild-<mod>.log` | Each session folder | The output of a mod's `rebuild` ([[Reloading]]). |
| `.shakedown\results\` | The project | Agent tool results over 20,000 characters ([[Agent Tools]]). |

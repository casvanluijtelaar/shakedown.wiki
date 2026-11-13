# Sessions and the Runner

A **session** is a running game of one setup: its game processes, its generated mission and its folder. The **runner** is the background process that owns it. Commands and AI agent tools are clients: they ask the runner, and the session outlives them.

## Starting and stopping a session

```
shakedown session start --setup sp
shakedown status
shakedown session stop
```

- `session start` starts the session and returns when it is `ready`, or exits 4 when it `failed`. The first command that needs a runner starts it.
- `status` shows the runner, the session and each machine, and the run in progress. It starts nothing and works at any time, also while a session starts in another window.
- `session stop` stops every process of the session and returns when they are gone. On a dedicated session it ends the clients and headless clients first, then the server, and deletes the mission copy in `<game>\MPMissions`.

A session that is kept up serves any number of runs without restarting the game. A run started without `--setup` uses the running session and leaves it `ready`.

### `status`

```
runner: running (process 9184)
session: s-20261106-092156 of setup dedicated, ready
  server  server    ready      start 1 process 3116 profile ...\.shakedown\sessions\s-20261106-092156\machines\server-1
  p1      client    ready      start 1 process 3604 profile ...\machines\p1-1
  p2      client    ready      start 1 process 7484 profile ...\machines\p2-1
  hc1     headless  ready      start 1 process 5644 profile ...\machines\hc1-1
```

Each machine shows its kind, state, start number, process id and profile folder. The process id finds a machine's window or lets a tool end or suspend that one process. The profile folder holds its RPT and any crash dump. A machine is listed from the moment its process is launched, so during a dedicated start `status` lists the server alone while it loads its mission, then each client as it starts.

With `--json`, `status` prints `{"runner", "runner_pid", "version", "session", "run", "last_reload"}`. Each machine there also has `process_started_at`, `last_answer_at` and `health` ([[Health and Lost Machines]]).

### Session states

| State | Means |
|---|---|
| `starting` | Processes are being started and the session mission loaded. |
| `ready` | Every machine answers; no run, reload or reset is in progress. |
| `running` | A run is executing checks. |
| `reloading` | A reload or a reset is in progress. |
| `broken` | A machine was lost, a reset failed or a reload failed. No check runs until `shakedown reload` or `session stop` ([[Health and Lost Machines]]). |
| `failed` | The session never became ready. Everything it started has been stopped. |
| `stopping`, `stopped` | Being stopped; nothing of it runs. Its folder stays. |

### Machine states

| State | Means |
|---|---|
| `launched` | The process runs; its extension has not connected. |
| `connected` | The extension connected with the session token; the mission has not reported in. |
| `ready` | The in-game agent answered in the session mission, and on a dedicated session the server sees the client at client state 10 or later. |
| `lost` | The process exited without being asked, or the machine stopped answering. |
| `stopped` | The process ended because the runner asked it to. |

### Start numbers

Every machine has a start number, 1 at the session start. A game restart by `reload`, or a mission restart on a dedicated session that replaces a client, starts a new process with the number one higher and its own profile folder, `machines\<name>-<start>`.

## A start that fails

A start fails when a process exits, or when the setup's `start_timeout` passes. It exits 4 and stops every process it started. Its message names the machine, the state it was in and the last 20 lines of its RPT; at the ceiling it lists every machine that was not ready. With `--json` it prints the session with state `failed` and its `reason`.

`status` keeps showing that session, state `failed` with the same reason, until the next `session start` or `session stop`. `session stop` clears it and exits 0, since nothing of it runs.

A program that runs `session start` in the background reads its stdout and stderr while it runs: the output of a failed start often passes 4 KB, and the command cannot exit before it is read.

## The session folder

Each session gets `.shakedown\sessions\<session id>\` in the project:

| Item | Holds |
|---|---|
| The generated mission | The mission every machine plays. |
| `server.cfg` | A dedicated session's server configuration. |
| `machines\<machine>-<start>\` | Each machine start's profile folder, with its RPT and any crash dump. |
| `audit.jsonl` | Every piece of code sent to a machine ([[Security and Privacy]]). |
| `rebuild-<mod>.log` | The output of each mod's `rebuild` ([[Reloading]]). |
| `session.json` | Written when the session ends: `id`, `state`, `reason` and `stopped_at`. |

`session.json`'s `reason` is `runner-died` for a session the runner's recovery ended and `null` for one stopped with `session stop`; `state` is `failed` for a start that failed.

## The session outlives its client

`shakedown session start` returns once the session is `ready`, and the session keeps running. Any later command, in this terminal or another, works against it.

The same holds for an AI agent. When a Claude Code session ends, Claude Code stops its `shakedown mcp` server; the runner and the game run on, and a new Claude Code session's `status` tool shows the same session `ready`. This holds however the host ends its MCP server: by closing its input, by closing a job object that holds it, or by ending each process of its tree. The client starts the runner outside its own job object and process tree, and `runner.log` says how:

```
2026-11-09T09:59:32.863Z client 3248 started the runner by breakaway
2026-11-09T09:59:33.199Z relay 13328: started the runner by wmi
2026-11-09T09:59:33.598Z runner 12380 started on port 59670; its process was created at 2026-11-09T09:59:33.212Z
```

A session left running holds the game until it is stopped: end it with `shakedown session stop` (or the `session_stop` tool) when you are done. The runner exits by itself 60 s after its last session stopped with no client connected.

## The runner dies

Every game process of a session is held by a job object the runner owns. When the runner ends, however it ends, a crash or `taskkill /F`, Windows ends every game process of its session at once. Nothing waits for the game to answer.

What a job object cannot clean up, the next runner does. The runner keeps a run record, `%LOCALAPPDATA%\Shakedown\record.json`, of every session, each game process and each file or folder it made outside the project (a dedicated session's mission copy). Every runner, when it starts and before it serves any command, ends each recorded process that still runs, deletes each recorded file and folder, marks each recorded session stopped with reason `runner-died`, and empties the record. `runner.log` has a line for each:

```
recovery: s-20261109-095933: deleted C:\...\Arma 3\MPMissions\shakedown_s-20261109-095933.VR
recovery: s-20261109-095933: stopped, reason runner-died
```

Between the death and the next start, `status` shows the runner `not-running` and no session.

## A command cannot reach the runner

A runner can run and still not answer: suspended in a debugger, hung, or a runner of another Shakedown version left from before an install. A command then does not start a second runner beside it, which would lose the session. It waits up to 5 s for an answer, then:

- `shakedown status` exits 0 and shows the runner `unreachable` with its process id:

  ```
  {"runner": "unreachable", "runner_pid": 12380, "version": "0.0.8", "session": null, "run": null, "last_reload": null}
  ```

- every other command exits 4 with what to do:

  ```
  The runner (process 12380) does not answer. Ending that process ends its session's game processes with it; the next command then starts a fresh runner.
  ```

  A runner of another version answers, and the message names both versions.

- every agent tool but `status`, `list_checks` and `guide` returns the error code `runner-unreachable`.

Two ways out:

- **It is only slow or paused.** Resume it and wait. Once it answers, `status` shows the same session, every machine at the start number it had.
- **End it** by the process id `status` gave, and only by that id:

  ```
  taskkill /PID 12380 /F
  ```

  Its game processes end with it, and the next command starts a fresh runner, which clears what the old one left.

## Not yet

- A deleted or unreadable `runner.json` while a runner holds a session makes the next command start a second runner, whose recovery ends the first session's game. Leave the file alone.
- A client that hangs during a start is only seen when `start_timeout` passes, so the start waits the full ceiling before it fails.
- `session.json` of a failed start has `reason` `null`; the reason lives only in the output of `session start` and in `status` until the next start or stop.
- Cancelling the `session_start` tool call does not stop the start; stop it with `session_stop`.

# Agent Tools

`shakedown mcp` is an MCP server on stdio that gives an AI agent, such as Claude Code, every command of the command line as a tool. A tool asks the runner the same request as its command and returns the same JSON the command prints with `--json`, so whatever the other pages say of a command holds for its tool.

## Setting it up

Put a `.mcp.json` beside your `shakedown.toml`:

```json
{
  "mcpServers": {
    "shakedown": { "command": "shakedown", "args": ["mcp"], "timeout": 70000 }
  }
}
```

- `shakedown` must be on `PATH`: put the install folder there ([[Installing]]).
- Start Claude Code in the project folder. It asks once whether to trust the project's servers, then shows the tools as `mcp__shakedown__<tool>`.
- The server finds the project from the folder it is started in.
- It starts and answers `status`, `list_checks` and `guide` on a machine with no game and no runner, such as a Mac. Every other tool reaches the runner, starting one when none runs.
- When the agent's session ends, the runner and the game run on; a new agent session's `status` shows the same session ([[Sessions and the Runner]]).

## The tools

| Tool | Command twin | Input | Returns |
|---|---|---|---|
| `status` | `shakedown status` | `{}` | `{"runner", "runner_pid", "version", "session", "run", "last_reload"}`. `runner` is `running`, `not-running` or `unreachable`. A failed start shows as the session, state `failed`, until the next start or stop. |
| `session_start` | `shakedown session start --setup <name>` | `{"setup"}` | The session, when `ready` or `failed`, or after 50 s with state `starting`: then call `status` until it is `ready` or `failed`. |
| `session_stop` | `shakedown session stop` | `{}` | The session, state `stopped`; or a failed start, which it clears. |
| `list_checks` | `shakedown list` | `{"ids"?, "tags"?}` | `{"checks": [{"id", "name", "tags", "setups", "timeout_s", "reset", "error"}]}`. Needs no runner. |
| `run_start` | `shakedown run` | `{"ids"?, "tags"?, "setup"?}` | `{"run_id", "state", "total"}` at once. With `setup` and no session, the run starts one and stops it at its end. |
| `run_status` | - | `{"run_id", "wait_s"?}` | `{"run_id", "state", "done", "total", "current_check", "outcomes"}`. With `wait_s` (at most 50) it returns as soon as a check or the run ends. |
| `run_result` | `shakedown run --json` | `{"run_id"}` | `{"run_id", "state", "summary", "outcomes", "result_file"}`; each outcome with `failed_step` and `evidence_path`. |
| `run_stop` | `shakedown run stop` | `{"run_id"}` | As `run_status`, state `stopped`, once the result file is written. |
| `reset` | `shakedown reset` | `{}` | `{"state", "duration_s", "mismatches"}`. |
| `reload` | `shakedown reload` | `{"files"?}` (relative to the project) | The reload result ([[Reloading]]); when done, or after 50 s with state `applying`. |
| `exec` | `shakedown exec` | `{"machine", "code", "args"?, "ceiling"?}` | `{"results": {machine: {"state", "value", "duration_s"}}, "errors"}`. |
| `wait_until` | `shakedown wait` | `{"machine", "condition", "description"?, "args"?, "ceiling"?}` | `{"met", "waited_s", "error"}`. |
| `expect` | `shakedown expect` | `{"machine", "value", "op", "expected", "args"?, "ceiling"?}` | `{"passed", "last_value", "waited_s"}`. |
| `inspect` | `shakedown inspect` | `{"machine", "near"?, "radius"?}` | The machine summary ([[Asking a Running Game]]). |
| `logs` | `shakedown logs` | `{"machine", "run_id"?, "check_id"?, "grep"?, "last"?}` | `{"lines", "truncated", "path"}`, redacted. |
| `errors` | `shakedown errors` | `{"machine"?, "run_id"?, "check_id"?}` | `{"errors": [...]}`, oldest first. |
| `guide` | `shakedown guide` | `{}` | `{"text"}`: how to start a session, run checks, read a result and write a check. |

An outcome line is `{"check_id", "repeat", "outcome", "reason": {"kind", "message"} or null, "duration_s"}`.

## Rules every tool keeps

- **Structured results.** Each tool has an `inputSchema` and an `outputSchema`, and returns `structuredContent` and the same JSON as one text block. Shapes shared with the result file, such as a script error, are the result file's.
- **Read-only hints.** `status`, `list_checks`, `run_status`, `run_result`, `inspect`, `logs`, `errors` and `guide` are marked `readOnlyHint`; `exec` is marked `destructiveHint`.
- **No call past 60 s.** `exec`, `wait_until` and `expect` take a `ceiling` of at most 50 s, default 10; `run_status` a `wait_s` of at most 50. A call that waits sends `notifications/progress` every few seconds when the request carries a progress token. A run never holds a call: `run_start` returns at once.
- **Cancelling stops the work.** When the client cancels `exec`, `wait_until`, `expect` or `inspect`, the runner stops the code on the machine. A cancelled `session_start` goes on; stop it with `session_stop`. Stop a run with `run_stop`.
- **Long results go to a file.** A result over 20,000 characters is written to `.shakedown/results/` in the project, and the tool returns `{"result_path": <path>}`. `logs` keeps its own lines under the limit and names the file with all of them in `path`.
- **A failing check is a result.** `run_result` of a run whose checks failed is a successful call; the outcomes say `fail`.

## Errors the agent can fix

Such an error is a result with `isError` `true` and one text block, `<code>: <what is wrong>. <what to do next>.`:

```
unknown-machine: Session s-20261106-180721 has no machine `p9`; its machines are p1, and the groups all, clients and headless. Name one of those.
```

| Code | When |
|---|---|
| `bad-arguments` | An argument does not match the input schema, a ceiling or `wait_s` is above 50, or the operands of `expect` do not fit its operator. |
| `config-error` | `shakedown.toml` is missing or malformed; the message names the key and its line. |
| `unknown-check` | An id or a tag selects nothing; the message lists the checks or tags that exist. |
| `unknown-machine` | The session has no such machine. |
| `unknown-setup` | The project has no such setup; the message lists those it declares. |
| `unknown-run` | No run has that id, or, from `run_result`, the run has not ended: call `run_status`. |
| `compile-error` | The SQF does not compile on the machine; the engine's message follows. |
| `no-session` | The tool needs a session and none runs; the message names the start command and the setups. |
| `session-exists` | A session runs already, or one of another setup than the `setup` given to `run_start`. |
| `session-busy` | The session is starting or stopping, or busy with a run, a reload or a reset. |
| `session-broken` | The session is `broken`; the reason follows. |
| `precondition-failed` | Steam, the game, a mod folder or the framework's addon is missing, or a port is held; the message names it. |
| `runner-unreachable` | The runner does not answer or runs another version; its process id follows. |

A failure of the framework itself is a JSON-RPC error, not a tool result.

## The agent's workflow

1. `guide` once, then `status`.
2. `session_start` with a setup. When it returns `starting`, call `status` until the session is `ready` or `failed`; a failed start keeps its `reason` there.
3. `run_start` with `ids` or `tags`, then `run_status` with `wait_s` 50 until its state is `finished` or `stopped`. Each call returns as soon as a check ends, with every outcome so far. `run_stop` stops a run that should not go on.
4. `run_result` for the summary, each check's reason and failed step, and the path of the result file. `logs` with `check_id` and `run_id` gives a check's log lines.
5. To look into a failure: `inspect` the machine, `exec` code on it, `wait_until` and `expect` to try what the check does, `errors` for the script errors.
6. Edit the check and run it again: it is read fresh. After a change to the mod, `reload`.
7. `session_stop` when done.

## What `guide` returns

`guide` and `shakedown guide` return a short text, under 8,000 characters, that teaches an agent the project, starting a session, running checks, reading a result, asking the running game and writing a check. Run `shakedown guide` to read it.

## Not yet

- A cancelled `session_start` or `reset` goes on in the game.
- With no project, a long tool result goes to a `shakedown-results` folder in the system temp folder.
- An `exec`, `wait_until` or `inspect` sent to a machine whose dedicated mission restarts can keep a call past 60 s, since it waits for the machine before its own ceiling starts.

# Running Checks

A **run** executes a selection of checks against a session and writes one result file. You can run against a session you keep up, or let the run start and stop its own.

## Two ways to run

**Against a session you keep up** — the fast loop while you write checks:

```
shakedown session start --setup sp
shakedown run smoke rope/US-012-hook
shakedown run --tag smoke
shakedown session stop
```

`run` without `--setup` uses the running session and leaves it `ready` afterwards. With no session it exits 4, naming `shakedown session start --setup <name>` and the setups the project declares.

**With a session of its own** — one command, nothing left behind:

```
shakedown run --setup dedicated
```

With no session running, `run --setup` starts a session of that setup, runs the checks and stops the session, whatever the outcomes. With a session of another setup running, it is refused. See [[Unattended Runs]].

## Selecting checks

```
shakedown run                                # every check
shakedown run smoke rope/US-012-hook         # these ids, in this order
shakedown run --tag smoke --tag m07-1        # every check carrying any of these tags
shakedown run a --tag smoke                  # a, then the checks tagged smoke
```

- With no id and no tag, `run` runs every check.
- Ids keep the order given. An id given more than once runs once per time: `run a a b` runs `a`, `a`, `b`, and `run a b a` runs `a`, `b`, `a`.
- Checks a tag selects run after the ids, in id order, each once.
- An unknown id, or a tag that selects nothing, exits 3 with the checks or tags that exist.
- A check whose `@setups` leaves out the session's setup is listed as not run, reason `setup`.
- `shakedown run stop` is always the stop command. To run a check whose id is `stop`, select it with `--tag` or beside another id.

`shakedown list` takes the same `<id>...` and `--tag` and shows what a selection takes, each check once, with no game:

```
shakedown list --tag smoke
```

## What `run` prints

One line per check execution as it ends, then a summary with the path of the result file:

```
pass    smoke  (0.0 s)
1 passed, 0 failed, 0 invalid, 0 not run. Result: C:\...\.shakedown\runs\r-20261105-161317-1\result.json
```

A check that did not pass prints its reason on the next line:

```
pass    pass  (1.2 s)
fail    failing  (0.9 s)
        explicit: broken on purpose
invalid explicit  (0.9 s)
        explicit: no network
```

A check run twice prints two lines, the second with `#2` right after the check id: `pass    sel/RUN-01-a #2  (0.0 s)`.

## Exit codes

| Code | Means |
|---|---|
| `0` | Every executed check passed. |
| `1` | At least one check failed. |
| `2` | No check failed, and at least one was `invalid`, or the run was stopped. |
| `3` | The request is wrong: an unknown check, tag or setup, a malformed project file. |
| `4` | It cannot be done now: no session, a session already running, the session is broken or busy, the game or Steam missing. |
| `5` | The framework failed; see `runner.log`. |

## What happens per check

1. **Preparing.** The session is reset in place, or, for an `@reset mission` check, its mission is restarted ([[Resets and Cleanups]]). The check's file is read from disk, so an edit takes effect at once.
2. **Executing.** The body runs on the lead machine.
3. **Done.** The outcome and reason are fixed, the check's log lines are cut from each machine's RPT, and what the check left in the game stays until the next reset, so you can look at it in the game window or with `inspect`.

## Timing

- A session start takes the game's own start time: 40 to 60 s for singleplayer on the test machine, 43 to 45 s for a dedicated server with two clients and a headless client.
- A reset takes under a second.
- A check's `@timeout`, 120 s by default, bounds its body.

## JSON

`shakedown run --json` prints the run's result as `run_result` gives it: the summary, each check's outcome, reason and failed step, and `result_file` ([[Agent Tools]]). The full result is the file ([[Results and Logs]]).

## Stopping a run

Ctrl+C or Ctrl+Break in the console of `run`, `shakedown run stop` from another console, or `run_stop` from an agent. The check on the go ends `invalid` / `run-stopped`, the rest are listed as not run, and the result file is still written ([[Unattended Runs]]).

## While a run is going

`status` shows the run's progress. `exec`, `inspect`, `logs` and `errors` work during a run. `reset` and `reload` are refused, exit 4, naming the run, its progress and `shakedown run stop`.

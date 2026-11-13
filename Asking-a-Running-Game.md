# Asking a Running Game

Between runs, and while one runs, a session's machines answer questions from outside any check. Use them to try a condition before you write it into a check, or to look into a failure while the session is still up.

Each command needs a running session; with none it exits 4, naming `shakedown session start --setup <name>` and the setups the project declares. Machines are `server`, `p1` to `pN` and `hc1` to `hcN`; in singleplayer `p1` is the only machine and `server` names it too. A name the session does not have exits 3, naming the machines it has. Every command has `--json`, which prints exactly what its agent tool returns ([[Agent Tools]]).

## Run code: `exec`

```
shakedown exec --machine server --code "sleep 1; 1 + 1" --json
```

```json
{
  "errors": [],
  "results": {
    "server": { "duration_s": 1.002, "state": "done", "value": 2 }
  }
}
```

- The code runs scheduled on the machine, so it may `sleep` and `waitUntil`.
- `--machine` takes a machine or a group: `all`, `clients`, `headless`. Each machine has its own entry in `results`.
- `--args '[42, "a"]'` gives it a JSON array as `_this`. `--file <path>` reads the code from a file instead of `--code`.
- The value comes back encoded as the result file encodes values ([[Results and Logs]]). An object given in `--args` as `{"$type": "object", "netId": ...}` arrives as the object.
- `--ceiling` is the in-game ceiling in seconds, default 10, at most 600. Code still running at it is stopped and its state is `ceiling`. A machine that has not answered 10 s after it is `lost`, and the session `broken`.
- A script error the code raises does not stop it: the value comes back, the error is listed in `errors` with its machine, text, file, line and time, and the command exits 0. Its `check_id` is `null`.
- Code that does not compile exits 3 with the engine's message: `The code does not compile on p1: Invalid number in expression (line 1).`
- Ctrl+C, or a cancelled tool call, stops the code on the machine.

Every `exec` is recorded in the session's `audit.jsonl` ([[Security and Privacy]]).

## Wait for a condition: `wait`

```
shakedown wait --machine p1 --condition "!isNil 'mymod_flag'" --ceiling 20 --json
```

The condition is evaluated on the machine every frame until it returns `true` or the ceiling passes. The answer is `{"met", "waited_s", "error"}`, and the command exits 0 whether the condition was met or not. A condition that raises a script error, or returns anything but a Boolean, ends the wait at that evaluation with `met` `false` and the cause in `error`:

```json
{ "error": "the condition raised a script error: Undefined variable in expression: _skdfx_undefined (no file, line 1)", "met": false, "waited_s": 0.0 }
```

`wait` takes one machine, not a group. `--description` says what is awaited; `--args` gives `_this`.

## Try an assertion: `expect`

```
shakedown expect --machine p1 --value "damage player" --op "<" --expected 0.5 --json
```

Reads the value every frame until `value op expected` holds or the ceiling passes, as `skd_fnc_expectOn` does in a check, and answers `{"passed", "last_value", "waited_s"}`. `--expected` is JSON. The operators are those of the check API: `== != < <= > >= ~= in contains`. Operands that do not fit the operator, such as `<` on a string, exit 3 naming what the operator needs.

## Look at a machine: `inspect`

```
shakedown inspect --machine p1
shakedown inspect --machine server --near 2:14 --radius 20 --json
```

A compact summary, read without stopping anything:

- the machine as `status` lists it;
- the mission, its start count and the clocks: `time`, `tick`, `fps`, `frame`;
- the run, check and step running: on the lead, the innermost step of the running check; on another machine, the step whose wait, poll or code runs there; else `[]`;
- the player unit (class, position ASL, direction, damage, alive, vehicle, animation), or `null` on a machine without one;
- up to 50 objects within `--radius` metres (default 50) of the player, or of the object whose net id `--near` gives;
- up to 50 running scheduled scripts (code `exec` runs shows as `skd_exec <order>`; `inspect` leaves its own out);
- the last 10 script errors of that machine.

A `lost` machine is not asked: `inspect` returns it at once with `state` `lost` and every other field `null`. A machine that stops answering while `inspect` waits is returned the same way within 20 s, and is then `lost`.

## Script errors: `errors`

```
shakedown errors --machine p1
shakedown errors --run r-20261106-180800-1 --check fails --json
```

Every script error the session's machines caught, inside checks and outside, oldest first, with its machine and time. `--machine`, `--run` and `--check` narrow the list. An error raised outside any check has `check_id` `null`.

## Logs: `logs`

`shakedown logs --machine <m>` reads a machine's log lines, redacted; see [[Results and Logs]].

## During a run, and on a broken session

`exec`, `inspect`, `logs` and `errors` answer while a run is going and while the session is broken, for every machine that still answers ([[Health and Lost Machines]]). An order sent to a machine while its mission restarts or its process is replaced waits until it is ready again, for at most the setup's `start_timeout`, then runs with its whole ceiling.

## A start that failed stays in `status`

A `session start` that fails exits 4 with the reason and the last RPT lines of the machine at fault. `status` then shows that session, state `failed` with the same `reason`, until the next `session start` or `session stop`; `session stop` clears it and exits 0.

## Not yet

- The code `wait`, `expect` and `inspect` send to a machine is not recorded in `audit.jsonl`; only `exec` is.
- `exec` of code that does not compile can list the compile error twice.

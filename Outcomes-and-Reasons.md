# Outcomes and Reasons

Every check execution ends with exactly one outcome, and every outcome but `pass` has a reason: a kind, a message, the machine it concerns when there is one, and the wall-clock time of its cause.

| Outcome | Means | What to do |
|---|---|---|
| `pass` | The body ran to its end with no failed assertion, no wait at its ceiling and no unexpected script error on any machine. | Nothing. |
| `fail` | The mod did not do what the check asserts, or the check itself is wrong. | Fix the mod, or the check (`check-error`). |
| `invalid` | The environment stopped the check from reaching a verdict: a machine, the session or the run went wrong, not the mod. | Find the cause, then run the check again. It says nothing about the mod. |

A run exits 0 when every check passed, 1 when one failed, and 2 when none failed and one was invalid or the run was stopped.

## Every reason kind

| Outcome | Kind | When |
|---|---|---|
| `fail` | `assertion` | An expectation did not hold. The evidence holds what was expected and what each machine last read. Also a `skd_fnc_useAction` that found no usable action. |
| `fail` | `wait-ceiling` | A wait, `skd_fnc_on`, or a scene function reached its in-game ceiling. |
| `fail` | `script-error` | A script error no `skd_fnc_expectError` expected, on any machine, during the check ([[Script Errors]]). |
| `fail` | `expected-error-missing` | An `skd_fnc_expectError` block saw no matching error. |
| `fail` | `check-timeout` | The body ran past the check's `@timeout` while every machine still answered. |
| `fail` | `check-error` | The check is wrong: it does not compile, its header is malformed, it names a machine the session lacks, an action or keybind that does not exist, or calls the API wrongly. Fix the check ([[Writing Checks]]). |
| `fail` | `explicit` | The check called `skd_fnc_fail`. |
| `invalid` | `machine-lost` | A machine's process ended, or the machine stopped answering. The message names the machine, how it was lost, its exit code and its crash dumps ([[Health and Lost Machines]]). |
| `invalid` | `session-broken` | The session was `broken` before the check started. |
| `invalid` | `reset-failed` | The reset or mission restart before the check did not complete: the message lists what did not match, names the check whose cleanup did not end, the machine that did not come back, or the ACE version with no full heal ([[Resets and Cleanups]]). |
| `invalid` | `reload-failed` | The reload the check needed did not complete. |
| `invalid` | `run-stopped` | The run was stopped by hand or by its runner ceiling ([[Unattended Runs]]). |
| `invalid` | `unhealthy` | A machine's mission time or frame number stopped during the check while the machine still answered. |
| `invalid` | `explicit` | The check called `skd_fnc_invalid`. |

A check not executed at all is not an outcome: it is listed in `not_run`, with reason `setup` or `run-stopped`.

## When two causes come in one check

The first cause in wall-clock time decides. Each reason carries its `at`, so the order is in the result file.

- An assertion that failed before a machine was lost, or before a clock stopped, stays `fail`: the failure is the mod's.
- A machine lost, or a clock stopped, before anything failed makes the check `invalid`, and a failure that follows is not trusted: a wait that reached its ceiling because the machine it waited on had stopped answering is not the mod's fault.
- A check whose body ran to its end and passed, but during which a machine was lost or a clock stood still, is `invalid` too.
- A script error and an earlier failed assertion: the assertion stands, and the error is listed.

## Reading a reason

```
fail    rope/US-012-hook-holds  (13.5 s)
        assertion: ropes attached to the wall: expected >= 1 on every machine; p2 read 0 for 10 s.
```

In the result file, `reason.machine` is `p2`, `evidence.failed_step` is the step, `evidence.observed` holds each machine's last value, and `evidence.logs` points to each machine's lines for the check ([[Results and Logs]]).

## Making a failure on purpose

A suite in which nothing can fail proves nothing. Change one expected value and see the check fail with its step and the value it read. To see what an environment failure does, the fixture mod `@skd_fixture`, loaded by a setup, gives:

- **A crash**: `["p2", {[0.5] call skdfx_fnc_crash}] call skd_fnc_on`. The delay places it between two steps.
- **An exit with a chosen code**: `["p2", {[0.5, 7] call skdfx_fnc_exit}] call skd_fnc_on`.
- **A stopped clock**: `[8] call skdfx_fnc_holdClock` in singleplayer.

Or, from outside: suspend a machine's process by the `pid` `status` gives, or end it with `taskkill /F /PID <pid>` ([[Health and Lost Machines]]).

## Not yet

- Repeating a check to find a flaky one, and a `flaky` verdict.

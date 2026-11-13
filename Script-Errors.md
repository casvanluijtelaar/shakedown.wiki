# Script Errors

A script error on any machine fails the check, even when the body went on and passed. Every machine of the session catches each script error the engine reports, with the `ScriptError` mission event, and sends it to the runner at once. The runner also reads each machine's RPT for errors the handler missed.

## A script error fails the check

```sqf
// @check US-028 An error the mod raises on p2 fails the check
["trigger on p2", {
    ["p2", { [] call skdfx_fnc_throw; true }] call skd_fnc_on;
}] call skd_fnc_step;
```

```
fail    US-028-on-p2  (3.4 s)
        script-error: A script error on p2 in step "trigger on p2": Undefined variable in expression: _skdfx_undefined (skdfx\addons\main\functions\fn_throw.sqf, line 4). Fix the error in the mod, or wrap the code that should raise it in skd_fnc_expectError.
```

The check ends `fail` / `script-error` once the body ends, naming the machine, the error with its file and line, and the step. `evidence.failed_step` is the error's step.

### Which errors count

- Errors from the start of the check's reset to a second after its body ended are listed in the check's `errors`.
- Errors raised during the reset are listed but do not fail the check.
- A compile error in code the check sent ends the check `check-error` itself, and does not count as a `script-error`.
- When something else failed the check first, such as an assertion, that cause stands and the error is listed after it.

### Which step an error belongs to

- On the lead: the step running there.
- On another machine: the step the code it ran in was sent from, through `skd_fnc_on`, a wait or an assertion.
- Code nothing sent, such as a function the server reached with `remoteExec`: the step running on the lead at that moment, or, between two steps, the last step that started.

### What the engine reports

The engine reports an undefined variable only in **scheduled** code: the check body, code a check sends to a machine, and code started with `spawn` or `remoteExec`. The same mistake in unscheduled code, such as an event handler, `isNil` or `remoteExecCall`, is no error at all and leaves nothing to catch. A type error, such as `"a" + 1`, is reported in both.

A step, an `skd_fnc_expectError` block and code sent to a machine may end in an assignment, such as `skd_count = skd_count + 1`; its value is then nothing, which the check API takes as `nil`. That is not an error.

## Expecting an error

A check of the mod's error path says which error it expects:

```sqf
["p2 rejects the bad call", {
    ["_skdfx_undefined", {
        ["p2", { [] call skdfx_fnc_throw; true }] call skd_fnc_on;
    }] call skd_fnc_expectError;
}] call skd_fnc_step;
```

`[text, code, args] call skd_fnc_expectError` runs `code` with `call` and returns its value. Every error on any machine whose text contains `text`, case-insensitively, from the start of `code` to the end of the check, is marked `expected` and fails nothing. Any other error still fails the check. When no error matched by the check's end, a check that would otherwise pass ends `fail` / `expected-error-missing`, quoting the text, with `evidence.failed_step` the step the block was called in. `text` must be a String that is not empty.

## Errors only the RPT shows

The runner reads each machine's lines for every check from its RPT and adds every script error they show that no handler error of that machine, with the same text and file, accounts for. Such an error has `source` `rpt`, fails the check like any other, and has its time to the second from the RPT, with `tick`, `time` and `frame` 0. A line written to the RPT by other means than the engine's error report, such as `diag_log text "Error in expression <...>"`, counts as one.

## What the result file keeps of an error

Each error in a check's `errors`:

| Field | Holds |
|---|---|
| `machine` | The machine it was raised on. |
| `text` | The engine's message without its `Error ` prefix, such as `Undefined variable in expression: _x` or `Generic error in expression`. |
| `file`, `line` | The file as the engine names it, and the line in it. For code that has no file, such as code a check sends to a machine, the file is empty and the line counts from the code's start. |
| `stack` | One `file:line` per frame, outermost first. The frames' variables are left out. |
| `check_id`, `step_path` | The check and step it was raised in. `check_id` is `null` outside any check. |
| `source` | `handler` or `rpt`. |
| `expected` | Whether an `skd_fnc_expectError` block matched it. |
| `at` | The machine's clocks when it was raised: wall clock, `diag_tickTime`, mission time and frame. |

## Errors outside checks

`shakedown errors` lists every script error the session's machines caught, inside checks and outside, oldest first; `--machine`, `--run` and `--check` narrow it. `shakedown exec` returns the errors its code raised without failing ([[Asking a Running Game]]).

## Not yet

- An error the RPT scan found keeps a leading backslash in its `file` when the RPT wrote one; a handler error has none.
- `exec` of code that does not compile can list the engine's compile error twice.

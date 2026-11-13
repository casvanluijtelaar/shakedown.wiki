# Writing Checks

A check is one `.sqf` file under the project's tests folder (`tests` in `shakedown.toml`, default `tests`). It is plain SQF: no build step, no `#include`, no macro, no other language. This page covers the file, its header and its body; the [[Check API]] lists every function a check can call.

## A first check

```sqf
// @check US-012 A hook thrown at a wall holds a player's weight
// @tags US-012 smoke

// Code sent to a machine sees only what it is given in args, as _this.
private _answer = ["ask p1 for a value", {
    ["p1", { (_this select 0) + 1 }, [1]] call skd_fnc_on
}] call skd_fnc_step;

["the answer is two", {
    ["compare it", {
        [_this select 0, "==", 2, "1 + 1 on p1"] call skd_fnc_expect;
    }, _this] call skd_fnc_step;
}, [_answer]] call skd_fnc_step;

["answer", _answer] call skd_fnc_evidence;
```

## The check id

The check id is the file's path under the tests folder, with `/` as separator and without `.sqf`: `tests/rope/US-012-hook.sqf` is `rope/US-012-hook`. You select checks by id or by tag when you run them ([[Running Checks]]).

## The header

The file starts with a header: lines of the form `// @key value`, before any other line except blank lines. The header ends at the first line that is not a header line. A file saved with a UTF-8 byte order mark, as some Windows editors write, reads the same as one without.

| Key | Needed | Value | Default |
|---|---|---|---|
| `@check` | yes | The story or requirement ID the check proves, then a short sentence. The ID is capital letters and digits in parts joined by `-`, holding a digit: `US-012`, `NFR-PF-02`, `SMOKE-01`, `B3`. | - |
| `@tags` | no | Tags separated by spaces, such as story IDs, finding IDs, `smoke`. | none |
| `@setups` | no | Setup names separated by spaces, each one the project file declares. The check runs only in sessions of these setups; in any other it is listed as not run. | every setup |
| `@timeout` | no | The check's ceiling in seconds, a whole number from 1 to 3600. | `120` |
| `@reset` | no | `in-place`, or `mission` for a check that must start in a restarted mission ([[Resets and Cleanups]]). | `in-place` |

```sqf
// @check US-019 The crate opens with the mod's action
// @tags US-019 crate
// @setups sp dedicated
// @timeout 60
// @reset mission
```

## The body

The rest of the file is the body.

- **It runs on the lead machine**: `p1` in singleplayer, the server on a dedicated session. It runs scheduled, so it may `sleep` and `waitUntil`, though a check should wait with a condition instead ([[Waits and Assertions]]). `_this` is empty.
- **It is compiled with `compile`**, so the preprocessor does not run: no `#include`, no `#define`, no macros. Write `mymod_fnc_placeHook`, not `FUNC(placeHook)`.
- **Comments** of both kinds, `//` and `/* ... */`, may stand anywhere. The runner turns them into spaces before it sends the body and keeps the line breaks, so a compile message names the line of the file.
- **On a dedicated session the server has no player**: `player` in the body is `objNull`. A check that runs in both kinds of setup names a player's unit with `["p1"] call skd_fnc_player` ([[Setups]]).
- **Keep long data out of string literals.** The game stands still while it compiles the body, and a long literal compiles in time that grows with the square of its length: about half a second for 100 KB, seconds beyond.

### Code sent to another machine

`skd_fnc_on`, the waits, the polled assertions and cleanups take a code value to run on a machine. That code is sent as text and compiled there, so:

- it does **not** see the check's local variables: pass what it needs in `args`, which arrive as `_this`;
- objects and groups in `args` and in results travel by net id and arrive as the object or group;
- it may call any SQF, but not `skd_fnc_*` functions, which run only in the body;
- it runs scheduled, so it may `waitUntil`.

`skd_fnc_step` is different: its code runs with `call` in the body's own script and does see the body's local variables.

### When the check passes

A check passes when its body runs to its end without a failed assertion, a wait at its ceiling, or an unexpected script error on any machine. A function that fails does not return: the check ends there, and the reason is recorded against the innermost step.

### Steps

Wrap each phase in `skd_fnc_step` with a title. Steps nest. The result records each step's path, state and its clocks at start and end, so a failure says where it happened.

### Helpers

A check cannot load another file, so helper code that several checks use is copied into each, as local code values at the top of the body:

```sqf
private _kits = { { _x == "FirstAidKit" } count items (_this select 0) };
```

Keep each copy to what that check calls, and the copies identical. Helpers that exist in the mod itself are better called there, by their function name.

## When the check itself is wrong

A broken check ends `fail` with reason `check-error` and a message that says what to fix. It is never `invalid`, and the next check of the run still runs.

| Mistake | Message |
|---|---|
| No `@check` line | `The check header is wrong, the header has no @check line. ...` |
| `// @check A hook holds` | `... line 1: @check must start with the story or requirement ID the check proves, such as US-012 or NFR-PF-02, then a short sentence; it starts with `A`.` |
| `// @timeout fast` | `... line 2: @timeout must be a whole number of seconds from 1 to 3600, got `fast`. ...` |
| A key given twice | `... line 3: @tags is given twice, first on line 2. Keep one. ...` |
| `// @setups nosuch` | `... line 2: @setups names the setup `nosuch`, which shakedown.toml does not declare; it declares: sp, dedicated. Fix the name. ...` |
| A syntax error | `The check body does not compile: Invalid number in expression, at line 4 of the check file. ...` |
| `skd_fnc_*` inside code given to `skd_fnc_on` | `skd_fnc_expect was called inside code sent to a machine; skd_fnc_* functions run only in the check body. ...` |
| A wrong argument | `skd_fnc_step: argument 1 (title) must be a String, got SCALAR 5.` |

A header mistake is found without the game: `shakedown list` lists every check and names what is wrong with each broken header:

```
smoke  SMOKE-01 A crate placed in front of p1 reaches every client  [smoke]
broken  (header error: ...)
```

Fix the file and run the check again: the runner reads every check from disk at the start of each execution, so no reload or restart is needed.

## The edit, run, fix loop

1. Start a session once: `shakedown session start --setup sp`.
2. Run the check: `shakedown run rope/US-012-hook`.
3. Read the outcome. Look into a failure with `shakedown logs`, `inspect` or `exec` ([[Asking a Running Game]]).
4. Edit the check and run it again. The game keeps running.
5. `shakedown session stop` when you are done.

What a check leaves in the game stays there until the next check's reset, so you can look at it in the game window after a run.

## Not yet

- Checks cannot share helper code: no `#include`, no library file.

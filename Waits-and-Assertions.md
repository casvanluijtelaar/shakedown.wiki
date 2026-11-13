# Waits and Assertions

Arma 3 is a live simulation: a rope takes a frame to appear, a value takes a moment to reach a client. Shakedown has no sleep. Every wait has a condition and a ceiling, and passes the moment the condition holds.

## Waits

```sqf
["p1", { player getVariable ["mymod_state", "OFF"] == "OFF" }, "p1 is off the rope", 5] call skd_fnc_waitUntil;
private _landed = ["p1", { isTouchingGround player }, "p1 landed", 3] call skd_fnc_tryWaitUntil;
```

| Function | At the ceiling |
|---|---|
| `skd_fnc_waitUntil [machine, condition, description, ceiling, args]` | Ends the check `fail` / `wait-ceiling` with the description. |
| `skd_fnc_tryWaitUntil [machine, condition, description, ceiling, args]` | Returns `false`; the check goes on. |

- The condition is evaluated on the named machine every frame until it returns `true`.
- It must return a Boolean. Anything else ends the check `fail` / `check-error`, naming what it returned, such as `a String`.
- A condition that raises a script error ends the check at that evaluation, `fail` / `script-error`, naming the machine and the error. `skd_fnc_tryWaitUntil` does the same: it returns `false` only at its ceiling.
- The failure message says what was awaited, where, and the ceiling: `skd_fnc_waitUntil: "flag reached p1" was not met on p1 within its ceiling of 3 s.`
- Write the description as the state you wait for, so a failure reads well.

## Assertions

```sqf
[_n, "==", 0, "no box is left"] call skd_fnc_expect;
["p1", { damage player }, "<", 0.1, "p1 is unhurt"] call skd_fnc_expectOn;
["all", { count ropes (_this select 0) }, ">=", 1, "every machine sees the rope", 10, [_anchor]] call skd_fnc_expectEach;
["all", { getPosASL (_this select 0) }, "every machine agrees where p1 is", 0.1, 10, [_p1]] call skd_fnc_expectAgree;
```

| Function | Does |
|---|---|
| `skd_fnc_expect [actual, op, expected, description]` | Asserts at once, on values the body already has. |
| `skd_fnc_expectOn [machine, value, op, expected, description, ceiling, args]` | Reads `value` on a machine every frame until the comparison holds; returns the last value. |
| `skd_fnc_expectEach [machines, value, op, expected, description, ceiling, args]` | The same on several machines; holds when every machine meets it at once. Returns a HashMap of their values. |
| `skd_fnc_expectAgree [machines, value, description, tolerance, ceiling, args]` | Holds when every machine reads the first machine's value, within `tolerance` for numbers and positions. |

A polled assertion is a wait and an assertion in one: prefer `skd_fnc_expectOn` to a `skd_fnc_waitUntil` followed by `skd_fnc_expect`. It passes as soon as the condition holds and, at its ceiling, fails `fail` / `assertion` with the last value it read on each machine. The result keeps those values in `evidence.observed`, and `reason.machine` names the first machine that did not meet it.

### Operators

`==` and `!=` (any type, case-sensitive), `<`, `<=`, `>`, `>=` (numbers), `~=` (expected `[target, tolerance]`, a number or a position), `in` (actual is an element of the array expected), `contains` (expected is an element of the array actual, or a substring of the string actual). Operands of the wrong type end the check `fail` / `check-error`. The [[Check API]] has the full table.

```sqf
[_hp, "~=", [1, 0.05], "health is about full"] call skd_fnc_expect;
[_state, "in", ["ATTACHED", "CLIMBING"], "p1 is on the rope"] call skd_fnc_expect;
[_titles, "contains", "Get on rope", "the action is offered"] call skd_fnc_expect;
```

## Across machines

A wait or polled assertion on another machine evaluates its code there every frame and sends each new value back to the lead, at most one every 0.05 s; the lead compares the newest value of each machine. Objects in `args` are looked up again before every evaluation, so a wait finds an object as soon as it reaches that machine ([[Building Scenes]]).

`skd_fnc_expectAgree` names the machine that differs:

```
flag agrees: the machines did not agree within 2 s (tolerance 0): p2 read 6 where server read 5. Every machine read: server 5, p1 5, p2 6.
```

## Ceilings

- Every ceiling is seconds of real time; the default is 10.
- A ceiling that reaches past the check's `@timeout` is cut to the time left, and the check then ends `fail` / `check-timeout`.
- The runner waits the ceiling plus 10 s on the wall clock. A machine that has not answered by then is lost, and the check ends `invalid` / `machine-lost`, not `fail` ([[Health and Lost Machines]]).

## Trying it live

`shakedown wait` and `shakedown expect` do the same against a running session, outside any check, so you can try a condition before you put it in a check ([[Asking a Running Game]]).

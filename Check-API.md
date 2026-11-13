# Check API

Every `skd_fnc_*` function a check can call, with its arguments, what it returns, where it runs and what it does when it fails. Each is called from the check body, on the lead machine, as `[arguments] call skd_fnc_name`. The topic pages show them at work: [[Building Scenes]], [[Waits and Assertions]], [[Acting Through the Mod]], [[Resets and Cleanups]], [[Script Errors]].

| Group | Functions |
|---|---|
| Context | [`skd_fnc_machines`](#skd_fnc_machines), [`skd_fnc_setup`](#skd_fnc_setup), [`skd_fnc_player`](#skd_fnc_player) |
| Steps and evidence | [`skd_fnc_step`](#skd_fnc_step), [`skd_fnc_evidence`](#skd_fnc_evidence) |
| Code on machines | [`skd_fnc_on`](#skd_fnc_on), [`skd_fnc_onEach`](#skd_fnc_oneach) |
| Waits | [`skd_fnc_waitUntil`](#skd_fnc_waituntil), [`skd_fnc_tryWaitUntil`](#skd_fnc_trywaituntil) |
| Assertions | [`skd_fnc_expect`](#skd_fnc_expect), [`skd_fnc_expectOn`](#skd_fnc_expecton), [`skd_fnc_expectEach`](#skd_fnc_expecteach), [`skd_fnc_expectAgree`](#skd_fnc_expectagree) |
| Script errors | [`skd_fnc_expectError`](#skd_fnc_expecterror) |
| Scene | [`skd_fnc_create`](#skd_fnc_create), [`skd_fnc_place`](#skd_fnc_place), [`skd_fnc_setDate`](#skd_fnc_setdate), [`skd_fnc_setWeather`](#skd_fnc_setweather) |
| Acting | [`skd_fnc_useAction`](#skd_fnc_useaction), [`skd_fnc_pressKey`](#skd_fnc_presskey) |
| Ending a check | [`skd_fnc_cleanup`](#skd_fnc_cleanup), [`skd_fnc_fail`](#skd_fnc_fail), [`skd_fnc_invalid`](#skd_fnc_invalid) |

## Rules for every function

- **Arguments** are one array. Optional arguments may be left off from the end, or given as `nil`.
- **A wrong argument** (wrong type, out of range) ends the check `fail` / `check-error`, naming the function, the argument's number and name, what it takes and what it got:
  `skd_fnc_place: argument 2 (position) must be an ASL position [x, y, z] of three numbers, got STRING "here".`
- **Machines** are strings: `"p1"` (or `"server"`, which names `p1` too) in singleplayer; `"server"`, `"p1"` to `"pN"` and `"hc1"` to `"hcN"` on a dedicated session. Where a function takes several, it takes an array of names or a group: `"all"`, `"clients"`, `"headless"`. Any other name ends the check `fail` / `check-error`, naming the session's machines ([[Setups]]).
- **Code sent to a machine** is compiled from its text there. It does not see the check's local variables; pass what it needs in `args`, which arrive as `_this`. Objects and groups in `args` and results arrive as the object or group, by net id; code in `args` arrives as a tagged value, not as code. It cannot call `skd_fnc_*` functions. It runs scheduled.
- **Ceilings** are seconds of real time, a number above 0, default 10; `nil` takes the default. A ceiling that reaches past the check's `@timeout` is cut to the time left, and the check then ends `check-timeout`. The runner also waits the ceiling plus 10 s on the wall clock; a machine that has not answered by then is lost, and the check `invalid` / `machine-lost`.
- **Failure ends the check at once.** A function that fails does not return. The body's script is terminated, and the outcome and reason are recorded against the innermost step, with the evidence kept ([[Results and Logs]]).
- **When an object is looked up.** `skd_fnc_on`, `skd_fnc_onEach` and `skd_fnc_cleanup` look up each object in `args` once, when the code starts on the target. The waits and polled assertions look them up before every evaluation, and `skd_fnc_useAction` looks up its target every frame. An object the target does not know yet arrives as `objNull` ([[Building Scenes]]).

---

## Context

### skd_fnc_machines

`[] call skd_fnc_machines` → Array of the session's machine names, in the order `server`, `p1`..`pN`, `hc1`..`hcN`. In singleplayer `["p1"]`.

```sqf
private _machines = call skd_fnc_machines;      // ["server", "p1", "p2", "hc1"]
private _players = _machines select { (_x select [0, 1]) == "p" };
```

### skd_fnc_setup

`[] call skd_fnc_setup` → HashMap with `"name"`, `"mode"` (`"singleplayer"` or `"dedicated"`), `"clients"`, `"headless"`, `"world"`.

```sqf
private _setup = call skd_fnc_setup;
if ((_setup get "mode") == "singleplayer") then { /* ... */ };
```

### skd_fnc_player

`[machine] call skd_fnc_player` → the unit the player of that machine controls, as the lead machine sees it. On a dedicated session it is the player whose name is the machine's name. `objNull` for `"server"` on a dedicated session, for a headless client, and for a client with no unit.

```sqf
private _p1 = ["p1"] call skd_fnc_player;   // works in singleplayer and on a dedicated session
```

---

## Steps and evidence

### skd_fnc_step

`[title, code, args] call skd_fnc_step`

| Argument | Type | Default |
|---|---|---|
| `title` | String | - |
| `code` | Code | - |
| `args` | Array | `[]` |

Returns the value of `code`. Runs on the lead, with `call` in the body's own script: it sees the body's local variables, and `_this` is `args`. Steps nest. The result records each step's path (the titles from the outermost in), the machine, its state, its start and end on every clock (wall clock, `diag_tickTime`, mission time, frame) and its duration. Every script error, failed wait and failed assertion inside it is recorded against it.

```sqf
private _n = ["count the boxes", {
    count (allMissionObjects "Land_WoodenBox_F")
}] call skd_fnc_step;
```

### skd_fnc_evidence

`[label, value] call skd_fnc_evidence` → nothing. `label` is a String. Adds the value to the check's `evidence.attached` in the result file, for every outcome, pass included.

```sqf
["boxes", _n] call skd_fnc_evidence;
```

---

## Code on machines

### skd_fnc_on

`[machine, code, args, ceiling] call skd_fnc_on`

| Argument | Type | Default |
|---|---|---|
| `machine` | one machine name | - |
| `code` | Code | - |
| `args` | Array | `[]` |
| `ceiling` | Number, seconds | `10` |

Runs `code` on that machine, scheduled, and returns the value it returned there.

- Code still running at its ceiling: `fail` / `wait-ceiling`.
- Code that does not compile there: `fail` / `check-error` with the engine's message.
- A script error the code raises does not stop it: the value still comes back, and the error fails the check `script-error` when the body ends, unless `skd_fnc_expectError` expects it.
- Code that ends in an assignment returns nothing, which comes back as `nil`.

```sqf
private _dir = ["p1", { getDir (_this select 0) }, [_box]] call skd_fnc_on;
private _pos = ["p2", { getPosASL player }] call skd_fnc_on;
```

### skd_fnc_onEach

`[machines, code, args, ceiling] call skd_fnc_onEach` → HashMap from machine name to the value `code` returned there; a machine whose code returned nothing has no key. `machines` is an array of names or a group. Fails as `skd_fnc_on`, naming each machine that did not finish.

```sqf
private _each = ["all", { profileName }] call skd_fnc_onEach;
// server -> "server", p1 -> "p1", p2 -> "p2", hc1 -> ...
```

---

## Waits

There is no sleep in the API: every wait has a condition and a ceiling. See [[Waits and Assertions]].

### skd_fnc_waitUntil

`[machine, condition, description, ceiling, args] call skd_fnc_waitUntil`

| Argument | Type | Default |
|---|---|---|
| `machine` | one machine name | - |
| `condition` | Code returning a Boolean | - |
| `description` | String: what is awaited | - |
| `ceiling` | Number, seconds | `10` |
| `args` | Array | `[]` |

Evaluates the condition on the machine every frame and returns `true` once it holds.

- At the ceiling: `fail` / `wait-ceiling`, with the description and the ceiling: `skd_fnc_waitUntil: "flag reached p1" was not met on p1 within its ceiling of 3 s.`
- A condition that raises a script error ends the check at that evaluation, `fail` / `script-error`.
- A condition that returns anything but `true` or `false` ends it `fail` / `check-error`, naming the type it returned.

```sqf
["p1", { player getVariable ["mymod_state", "OFF"] == "OFF" }, "p1 is off the rope", 5] call skd_fnc_waitUntil;
```

### skd_fnc_tryWaitUntil

Same arguments as `skd_fnc_waitUntil`. Returns `true` if the condition held within the ceiling, `false` if not. It never fails at the ceiling, but ends the check like `skd_fnc_waitUntil` on a condition that raises an error or returns a non-Boolean.

```sqf
private _landed = ["p1", { isTouchingGround player }, "p1 landed", 3] call skd_fnc_tryWaitUntil;
if (!_landed) then { ["still falling", true] call skd_fnc_evidence };
```

---

## Assertions

The operators, for every assertion:

| `op` | Holds when |
|---|---|
| `"=="` | `actual isEqualTo expected`: any type, case-sensitive. |
| `"!="` | `!(actual isEqualTo expected)`. |
| `"<"`, `"<="`, `">"`, `">="` | Both are numbers and the comparison holds. |
| `"~="` | `expected` is `[target, tolerance]`; `actual` is a number within `tolerance` of `target`, or a position within `tolerance` metres of it. |
| `"in"` | `actual` is an element of the array `expected` (by `isEqualTo`). |
| `"contains"` | `expected` is an element of the array `actual`, or a substring of the string `actual` (case-sensitive). |

Any other `op`, or operands of the wrong type for it, ends the check `fail` / `check-error`.

### skd_fnc_expect

`[actual, op, expected, description] call skd_fnc_expect` → `true`. Asserts at once, on the lead. Fails `fail` / `assertion` with the actual and expected values.

```sqf
[_n, "==", 0, "no box is left"] call skd_fnc_expect;
[getPosASL _box, "~=", [[100, 105, 0], 0.5], "the box is in place"] call skd_fnc_expect;
```

### skd_fnc_expectOn

`[machine, value, op, expected, description, ceiling, args] call skd_fnc_expectOn`

| Argument | Type | Default |
|---|---|---|
| `machine` | one machine name | - |
| `value` | Code returning the value to test | - |
| `op` | String operator | - |
| `expected` | any | - |
| `description` | String | - |
| `ceiling` | Number, seconds | `10` |
| `args` | Array | `[]` |

Reads the value on the machine every frame until the comparison holds, and returns the last value read. At the ceiling: `fail` / `assertion` with the last value read, which the result also keeps under `evidence.observed`.

```sqf
["p1", { damage player }, "<", 0.1, "p1 is unhurt"] call skd_fnc_expectOn;
```

### skd_fnc_expectEach

`[machines, value, op, expected, description, ceiling, args] call skd_fnc_expectEach` → HashMap from machine name to the last value read. Reads the value on each machine every frame until the comparison holds on every machine at once. At the ceiling: `fail` / `assertion` with every machine's last value and which did not meet it; `reason.machine` is the first that did not.

```sqf
["all", { count ropes (_this select 0) }, ">=", 1, "every machine sees the rope", 10, [_anchor]] call skd_fnc_expectEach;
```

### skd_fnc_expectAgree

`[machines, value, description, tolerance, ceiling, args] call skd_fnc_expectAgree` → HashMap from machine name to the last value read. `tolerance` is a Number, default 0. Holds when every machine's value equals the first machine's value in the list, within `tolerance` for numbers and for positions (arrays of 2 or 3 numbers, by distance). At the ceiling: `fail` / `assertion` naming each machine that differs:

```
flag agrees: the machines did not agree within 2 s (tolerance 0): p2 read 6 where server read 5. Every machine read: server 5, p1 5, p2 6.
```

```sqf
["all", { getPosASL (_this select 0) }, "every machine agrees where p1 is", 0.1, 10, [_p1]] call skd_fnc_expectAgree;
```

---

## Script errors

### skd_fnc_expectError

`[text, code, args] call skd_fnc_expectError` → the value of `code`.

| Argument | Type | Default |
|---|---|---|
| `text` | a String that is not empty | - |
| `code` | Code, run with `call` in the body | - |
| `args` | Array | `[]` |

Every script error on any machine whose text contains `text`, case-insensitively, from the start of `code` to the end of the check, is marked expected and fails nothing. When no matching error came by the end of a check that would otherwise pass, it ends `fail` / `expected-error-missing`, quoting the text. See [[Script Errors]].

```sqf
["_skdfx_undefined", { ["p2", { [] call skdfx_fnc_throw; true }] call skd_fnc_on }] call skd_fnc_expectError;
```

---

## Scene

See [[Building Scenes]].

### skd_fnc_create

`[class, position, direction] call skd_fnc_create` → the object.

| Argument | Type | Default |
|---|---|---|
| `class` | String, a `CfgVehicles` class | - |
| `position` | ASL `[x, y, z]` | - |
| `direction` | degrees | `0` |

Creates the object on the server, direction set before position, and records it for the reset. A class that is a kind of `CAManBase` is a unit in a new group of the side its config gives. Returns once the server has made it. An unknown class: `fail` / `check-error`:
`skd_fnc_create: the class "B_Soldier_Typo" is not in CfgVehicles (or is not creatable). ...`

```sqf
private _wall = ["Land_Wall_IndCnc_4_F", AGLToASL [100, 110, 0], 180] call skd_fnc_create;
private _enemy = ["O_Soldier_F", AGLToASL [100, 140, 0], 180] call skd_fnc_create;
```

### skd_fnc_place

`[unit, position, direction, ceiling] call skd_fnc_place` → `true`. `unit` is an object or a machine name (that machine's player); `position` ASL; `direction` degrees; `ceiling` default 10. Runs where the unit is local, direction first, and returns once the server sees the unit within 0.1 m and 3 degrees. At the ceiling: `fail` / `wait-ceiling` with the position the server last saw.

```sqf
["p1", AGLToASL [100, 104, 0], 0] call skd_fnc_place;
```

### skd_fnc_setDate

`[date, ceiling] call skd_fnc_setDate` → `true`. `date` is `[year, month, day, hour, minute]`. Sets it on the server and every other machine, and returns once every machine reports it to the minute. At the ceiling: `fail` / `wait-ceiling` with each machine's date.

```sqf
[[2035, 6, 24, 22, 0]] call skd_fnc_setDate;
```

### skd_fnc_setWeather

`[overcast, fog, rain, ceiling] call skd_fnc_setWeather` → `true`. Each value is 0 to 1. Sets them on every machine and returns once every machine reports the overcast within 0.01. At the ceiling: `fail` / `wait-ceiling` with each machine's values.

```sqf
[0.9, 0.2, 0.6] call skd_fnc_setWeather;
```

---

## Acting

See [[Acting Through the Mod]].

### skd_fnc_useAction

`[machine, target, title, ceiling] call skd_fnc_useAction` → `true` once the action was fired.

| Argument | Type | Default |
|---|---|---|
| `machine` | the acting player's machine | - |
| `target` | the object that carries the action | - |
| `title` | String | - |
| `ceiling` | Number, seconds | `10` |

Finds the action on `target` by its title, with structured-text tags removed, exactly and case-sensitively. Waits on the acting machine until the action exists, its condition holds and the player is within its radius, then fires it as the player's own choice from the scroll menu.

- At the ceiling: `fail` / `assertion` with the reason: no action of that title (listing the titles there), its condition false, or the player's distance and the radius. `reason.machine` is the acting machine.
- A machine with no player (the dedicated server, a headless client), or a `target` that is `objNull`: `fail` / `check-error`.

```sqf
["p1", _crate, "Open crate"] call skd_fnc_useAction;
```

### skd_fnc_pressKey

`[machine, mod, action, mode] call skd_fnc_pressKey` → `true` once the keybind's code ran.

| Argument | Type | Default |
|---|---|---|
| `machine` | one machine name | - |
| `mod`, `action` | the names the mod registered its CBA keybind with | - |
| `mode` | `"press"` (down then up), `"down"` or `"up"` | `"press"` |

Calls the keybind's key-down code, key-up code or both, as the game's key handler would, with its first bound key. Needs CBA on that machine.

- A keybind that is not registered: `fail` / `check-error`, listing the keybinds registered for that mod, in lower case.
- No CBA: `fail` / `check-error`: `skd_fnc_pressKey: CBA is not loaded on p1, ...`

```sqf
["p1", "Grappling hooks", "agh_letGo"] call skd_fnc_pressKey;
["p1", "skd_fixture", "signal", "down"] call skd_fnc_pressKey;
```

---

## Ending a check

See [[Resets and Cleanups]] and [[Outcomes and Reasons]].

### skd_fnc_cleanup

`[code, args, machine] call skd_fnc_cleanup` → nothing.

| Argument | Type | Default |
|---|---|---|
| `code` | Code | - |
| `args` | Array | `[]` |
| `machine` | one machine name | the lead: `p1` in singleplayer, the server on a dedicated session |

Registers `code` to run on `machine` at the start of the next reset, whatever the check's outcome; each machine's cleanups run last registered first. It follows the rules of code sent to a machine. A cleanup still running at the reset's 15 s ceiling is stopped and fails the reset, naming the check that registered it.

```sqf
private _id = player addAction ["Wave", {}];
[{ player removeAction (_this select 0) }, [_id]] call skd_fnc_cleanup;

// On a dedicated session, state that lives on p1 is put back on p1:
["p1", { player allowDamage false }] call skd_fnc_on;
[{ player allowDamage true }, [], "p1"] call skd_fnc_cleanup;
```

### skd_fnc_fail

`[message] call skd_fnc_fail`. Does not return. Ends the check `fail` / `explicit` with the message.

```sqf
if (_n > 3) then { ["too many boxes"] call skd_fnc_fail };
```

### skd_fnc_invalid

`[message] call skd_fnc_invalid`. Does not return. Ends the check `invalid` / `explicit`, for a cause outside the mod that the check itself detects, so the run does not count it as the mod's failure.

```sqf
if (isNil "mymod_fnc_placeHook") then { ["mymod is not loaded"] call skd_fnc_invalid };
```

## Not yet

- `skd_fnc_create` does not switch a vehicle's randomisation off, so a class that randomises its look on init can differ between runs.
- `skd_fnc_create` returns before every other machine sees the object in place on a dedicated session; wait for it there ([[Building Scenes]]).
- `skd_fnc_pressKey` returns `true`, not what the keybind's code returned ([[Acting Through the Mod]] shows how to read that).
- Not in the API yet: ACE interaction-menu actions, recording events and waiting on them, real key input, repeating a check, screenshots, and failure simulation.

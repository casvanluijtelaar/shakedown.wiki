# Building Scenes

A check builds the situation it tests: objects, units, the player's position, the date and the weather. Whatever it builds, the next reset takes away, so every check starts from the same mission start ([[Resets and Cleanups]]).

## The functions

| Function | Does |
|---|---|
| `[class, position, direction] call skd_fnc_create` | Creates a `CfgVehicles` class at an ASL position on the server and returns it. A soldier class is a unit in a new group of its config's side. |
| `[unit, position, direction, ceiling] call skd_fnc_place` | Puts an object, or a machine's player, at an ASL position and direction, and returns once the server sees it within 0.1 m and 3 degrees. |
| `[[year, month, day, hour, minute], ceiling] call skd_fnc_setDate` | Sets the date on every machine and returns once every machine reports it to the minute. |
| `[overcast, fog, rain, ceiling] call skd_fnc_setWeather` | Sets the weather (each 0 to 1) and returns once every machine reports the overcast within 0.01. |

The [[Check API]] has the arguments and failures of each.

```sqf
private _wall = ["Land_Wall_IndCnc_4_F", AGLToASL [100, 110, 0], 180] call skd_fnc_create;
private _enemy = ["O_Soldier_F", AGLToASL [100, 140, 0], 180] call skd_fnc_create;
["p1", AGLToASL [100, 104, 0], 0] call skd_fnc_place;
[[2035, 6, 24, 22, 0]] call skd_fnc_setDate;
[0.9, 0.2, 0.6] call skd_fnc_setWeather;
```

## Positions

Positions are ASL, `[x, y, z]`. On the flat VR world, `AGLToASL [x, y, 0]` gives the ground. Each session's players start at the setup's `spawn`, `[100, 100]` by default, with `pN` 10 m further east per N ([[Project File]]).

## Your own SQF is fine too

The scene functions wait until the change is true where it matters, which makes a check reliable. A check may also build with plain SQF in the body or on a machine. The reset deletes whatever a check created, by these functions or its own SQF, on whichever machine.

## Objects across machines

On a dedicated session `skd_fnc_create` creates on the server and returns there **before** every other machine sees the object in place. For a moment a client can see no object, or the object at the spot the engine made it. A check that reads a just-created object on another machine waits for that machine to see it where it was put:

```sqf
private _crate = ["skdfx_Crate", AGLToASL [100, 102, 0], 0] call skd_fnc_create;
["p2", {
    private _c = _this select 0;
    !isNull _c && { (getPosASL _c) distance2D [100, 102, 0] < 0.1 }
}, "p2 sees the crate in place", 5, [_crate]] call skd_fnc_waitUntil;
```

When each function looks an object in `args` up on the target:

| Function | When the object is looked up | A machine that does not know it yet |
|---|---|---|
| `skd_fnc_waitUntil`, `skd_fnc_tryWaitUntil`, `skd_fnc_expectOn`, `skd_fnc_expectEach`, `skd_fnc_expectAgree` | Before every evaluation, every frame. | Reads `objNull` until the object reaches it, then the object. |
| `skd_fnc_useAction` (its `target`) | Every frame while it waits for the action. | Waits for it, within the ceiling. |
| `skd_fnc_on`, `skd_fnc_onEach`, `skd_fnc_cleanup` | Once, when the code starts there. | Gets `objNull` for the whole run of the code. |

So wait first, then act. A `skd_fnc_on` sent at once after `skd_fnc_create` can get `objNull` on a client, and code that polls the object inside it reads `objNull` until its ceiling. After a wait like the one above, the client has the object, and a `skd_fnc_on` that follows gets it.

`skd_fnc_place` sets a unit where it is local and returns once the server sees it there. `skd_fnc_setDate` and `skd_fnc_setWeather` set the server and every other machine, and return once every machine reads the new values.

## Not yet

- `skd_fnc_create` does not switch vehicle randomisation off: a class that randomises its look on init can differ between runs.
- `skd_fnc_create` does not wait for the other machines; wait as above.

# Acting Through the Mod

A check should reach the mod the way a player does: through its scroll-menu actions and its keybinds, not by calling its functions directly. Shakedown does both without touching the desktop's mouse or keyboard.

## Scroll-menu actions: `skd_fnc_useAction`

```sqf
["p1", _crate, "Open crate"] call skd_fnc_useAction;
["p1", player, "Get on rope"] call skd_fnc_useAction;   // singleplayer: player is p1's unit
```

`[machine, target, title, ceiling]`:

1. Finds the action on `target` by its title, with structured-text tags such as `<t color='#ff0000'>` removed, matched exactly and case-sensitively.
2. Waits on the acting machine until the action exists, its condition holds and the player is within its radius. The condition is evaluated with `_target` the object carrying the action and `_this` the player; a radius of -1 is no limit.
3. Fires it as the player's own choice from the scroll menu, with `action ["User", target, id]`.

The engine itself runs an action fired that way whatever its condition and radius, so Shakedown checks both first, as the menu would.

At the ceiling the check ends `fail` / `assertion` with the reason, and `reason.machine` is the acting machine:

- no action of that title, listing the titles there are;
- its condition is false;
- the player's distance and the action's radius.

On a dedicated session the acting machine is a client: `"server"` or a headless client ends the check `check-error`, since it has no player. So does a `target` that is `objNull`; on a dedicated session that message says `player` in the body is `objNull` and names `skd_fnc_player`. Use `["p1"] call skd_fnc_player` for a player's own actions:

```sqf
private _p1 = ["p1"] call skd_fnc_player;
["p1", _p1, "Get on rope"] call skd_fnc_useAction;
```

The target is looked up on the acting machine every frame, so a just-created object is found once it reaches that machine.

## CBA keybinds: `skd_fnc_pressKey`

```sqf
["p1", "Grappling hooks", "agh_letGo"] call skd_fnc_pressKey;
["p1", "skd_fixture", "signal", "down"] call skd_fnc_pressKey;
```

`[machine, mod, action, mode]` presses a keybind a mod registered with CBA, by the mod and action names it registered. It calls the keybind's own key-down code, key-up code or both, as the game's key handler would, with its first bound key: `mode` `"press"` (down then up, the default), `"down"` or `"up"`.

- A keybind that is not registered ends the check `fail` / `check-error`, listing the keybinds registered for that mod, in lower case as CBA keeps them.
- Without CBA in the setup: `skd_fnc_pressKey: CBA is not loaded on p1, ...`. A check that presses no key needs no CBA.

### Was the key consumed?

`skd_fnc_pressKey` returns `true` once the keybind's code ran, not what that code returned, so it does not say whether the key was consumed or passed on to the game. To assert that, call the keybind's code yourself on the player's machine, as `skd_fnc_pressKey` does, and read its value:

```sqf
private _passed = ["p1", {
    private _bind = ["Grappling hooks", "agh_letGo"] call CBA_fnc_getKeybind;
    private _key = (_bind select 8) param [0, _bind select 5];
    _key params ["_dik", "_mods"];
    _mods params ["_shift", "_ctrl", "_alt"];
    private _out = nil;
    isNil { _out = [findDisplay 46, _dik, _shift, _ctrl, _alt] call (_bind select 3) };
    _out
}] call skd_fnc_on;
[_passed, "==", false, "off a rope the key passes on to the game"] call skd_fnc_expect;
```

## Not yet

- ACE interaction-menu (self-interaction and object interaction) actions.
- Real key input through the game's input system, and keybinds not registered with CBA.
- `skd_fnc_pressKey` returning the keybind code's value.

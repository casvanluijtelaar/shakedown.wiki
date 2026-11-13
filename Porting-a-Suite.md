# Porting a Suite

Many Arma 3 mods test themselves with PowerShell scripts: a script copies a test mission or an `init.sqf` into place, starts `arma3_x64.exe` with the mod and `-autotest` or a mission, sleeps, reads the RPT for lines such as `TEST PASS` or `TEST FAIL`, and kills the game. This page moves such a suite to Shakedown.

The short version: the PowerShell goes away. What stays is the SQF that sets a scene, makes the player act and reads the outcome. It moves into one check file per check, and its waits, verdicts and logs become calls to the [[Check API]].

## What each part becomes

| In the PowerShell suite | In Shakedown |
|---|---|
| The script that finds the game, lists the mods and builds the `-mod=` line | `shakedown.toml`: `game`, one `[mods.<name>]` per mod, one `[setups.<name>]` per combination of mods and mode ([[Project File]]). |
| A launcher variant for CBA, CBA with ACE, or a dedicated server with clients | One setup each, such as `sp-cba`, `sp-ace` and `dedicated` with `clients = 2`. A check names its setups with `// @setups`. |
| A test mission, `init.sqf` or `-autotest` config written per check | Nothing. The session generates its own mission on the setup's `world`, with `p1` at `spawn`. The check builds what it needs with `skd_fnc_create` and `skd_fnc_place` ([[Building Scenes]]). |
| One game start per check | One session for many checks, reset in place before every check in under a second ([[Resets and Cleanups]]). |
| `sleep 5` in SQF, or `Start-Sleep` before reading the RPT | `skd_fnc_waitUntil`, `skd_fnc_expectOn` or `skd_fnc_expectEach`, with a condition and a ceiling ([[Waits and Assertions]]). |
| `diag_log "TEST PASS"` and a `Select-String` over the RPT | `skd_fnc_expect` and its kin. A check that ends without a failed assertion passes; the verdict is in `result.json` and the exit code, not the RPT. |
| `diag_log` of values to read after a failure | `skd_fnc_evidence`, and each machine's lines for the check in `checks\<n>\<machine>.log` ([[Results and Logs]]). |
| A scan of the RPT for `Error in expression` | Automatic: a script error on any machine fails the check, traced to its machine and step. An error the check means to cause goes in `skd_fnc_expectError` ([[Script Errors]]). |
| Calling the mod's action code, or a key sent with SendKeys | `skd_fnc_useAction` by title and `skd_fnc_pressKey` by CBA mod and action name, through the mod's real path, without touching the desktop ([[Acting Through the Mod]]). |
| A timeout after which the script kills the game | `// @timeout` (default 120 s) and each wait's ceiling. A game that hangs or crashes ends the check `invalid` with its cause, not `fail` ([[Outcomes and Reasons]]). |
| `Stop-Process -Name arma3_x64` at the end | `shakedown session stop`, or `shakedown run --setup <setup>`, which stops its own session ([[Unattended Runs]]). |
| A summary the script prints, and its exit code | `run` prints one line per check and the path of `result.json`. Exit 0 every check passed, 1 a check failed, 2 none failed and one was `invalid`. |

## The order of the work

1. **Install Shakedown** and put its folder on `PATH` ([[Installing]]).
2. **Write `shakedown.toml`** in the mod's repository, in its own folder or at the root. Point `mods.<name>.path` at the build the old suite loaded, such as HEMTT's `.hemttout\build`, by a path relative to the project folder (`..\..\.hemttout\build` from `acceptance\shakedown\`), so the file works in every checkout, and at the Workshop folders of CBA_A3 and ACE3. Give each mod its main `CfgPatches` class as `patch`. Add `source`, `prefix` and `rebuild` for your mod if you want `shakedown reload` ([[Reloading]]).
3. **Start one session per setup by hand** and see it come up: `shakedown session start --setup sp-cba`, then `shakedown status`. A setup that does not start says why.
4. **Port one check**, the simplest, as below, and run it in the session that is up: `shakedown run <id>`. Edit and rerun; the runner reads the check from disk each time.
5. **Port the rest**, one file per old check. `shakedown list` reads every header without the game and names any header mistake.
6. **Compare the verdicts** with the old suite's, as the last section says.
7. **Replace the PowerShell entry point** with one `shakedown run --setup <setup>` per setup.

## Rewriting one check

The old check, in a test mission's `init.sqf`:

```sqf
player setPosASL [100, 104, 0];
private _crate = "Land_WoodenBox_F" createVehicle [100, 108, 0];
player action ["UseWeapon", player, player, 0];
sleep 5;
if (damage player < 0.1) then { diag_log "TEST PASS unhurt" } else { diag_log "TEST FAIL unhurt" };
```

As a Shakedown check, `checks\US-012-unhurt.sqf`:

```sqf
// @check US-012 A player who uses the crate is unhurt
// @tags US-012 ported
// @setups sp-cba sp-ace

private _crate = ["build the scene", {
    private _crate = ["Land_WoodenBox_F", AGLToASL [100, 108, 0], 0] call skd_fnc_create;
    ["p1", AGLToASL [100, 104, 0], 0] call skd_fnc_place;
    _crate
}] call skd_fnc_step;

["use the crate through the mod's action", {
    ["p1", _this select 0, "Open crate"] call skd_fnc_useAction;
}, [_crate]] call skd_fnc_step;

["p1 is unhurt", {
    ["p1", { damage player }, "<", 0.1, "p1's damage", 5] call skd_fnc_expectOn;
}] call skd_fnc_step;
```

What changed:

- **The header** names the story or requirement the old check proved. Keep the old check's name in `@tags` too if other documents refer to it.
- **Steps** name each phase, so a failure says where it happened.
- **The scene** is made with `skd_fnc_create` and `skd_fnc_place`, which return only once the object exists and the player stands where asked. Positions are ASL.
- **The action** is fired as the player's own choice from the scroll menu, after its condition and radius are checked.
- **The sleep and the verdict** become one polled assertion. It passes as soon as the condition holds, and fails at its ceiling with the last value it read.

## Points to watch

- **Code sent to a machine does not see the check's locals.** Pass what it needs in `args`, as `_this`. `skd_fnc_*` functions are called only in the body.
- **No `#include` and no macros.** Write `mymod_fnc_placeHook` where the old code wrote `FUNC(placeHook)`.
- **No shared helper code.** A check cannot load another file, so an old suite's shared library (a `lib.sqf` or `.inc.sqf` every test included) has no place to go: each check carries its own copy of the helpers it uses, as local code values at the top of its body (`private _poll = { ... };`). Keep each copy to what that check calls, and the copies identical. Helpers that exist in the mod itself are better called there.
- **The body runs on the lead machine**: `p1` in singleplayer, the server on a dedicated session, which has no player. Name a player's unit with `["p1"] call skd_fnc_player` and run player code with `skd_fnc_on` ([[Setups]]).
- **State the reset does not touch** stays from one check to the next: variables on units or in `missionNamespace`, actions added to the player, a mod's own state and settings. Register a `skd_fnc_cleanup` on the machine where the state lives: `[{ player allowDamage true }, [], "p1"] call skd_fnc_cleanup`. A check that depends on a freshly started mission, as one game per check gave it, says `// @reset mission`. Start without it, and add it only to a check that passes alone and fails after another.
- **ACE medical**: with ACE loaded, the reset gives every player ACE's full heal, so a check that wounds a player through ACE does not leave the next one wounded.
- **A check that stops on purpose** for a cause outside the mod, such as a missing dependency, calls `skd_fnc_invalid`.
- **Several machines.** An old dedicated test that read each client's RPT becomes one check with `skd_fnc_expectEach` or `skd_fnc_expectAgree`, which fails naming the machine that differs.
- **A client that joins late** cannot be ported yet: every client joins at the session start.

## Showing the port reaches the same verdicts

A port is done when, on the same build of the mod, each ported check reaches the verdict the old check reached:

1. Build the mod once, and run the old suite on that build. Note each check's verdict.
2. Run the ported suite on the same build, once per setup: `shakedown run --setup sp-cba`, and so on. Each run leaves one result file, which names the mod versions the game loaded.
3. Compare check by check. A ported check that passes where the old one failed, or the other way, is a mistake in the port or a flaw in the old check; find which. A check that ends `invalid` names its cause and says nothing about the mod: run it again.
4. Make one check fail on purpose, by changing one expected value, and see it fail with its step and the value it read.

An AI agent runs the same suite through the [[Agent Tools]] with the same outcomes, and can look into a failed check with `inspect`, `exec` and `logs` while the session is still up.

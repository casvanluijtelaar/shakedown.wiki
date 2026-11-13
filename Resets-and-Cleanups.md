# Resets and Cleanups

Every check starts from the state the mission started in. Shakedown gets there in one of two ways: a **reset in place** before every check, in under a second, or a **mission restart** for a check that asks for one with `// @reset mission`. A **cleanup** puts back state the reset cannot name.

## The reset in place

Before every check, and on `shakedown reset`, every machine is brought back to the mission's start:

1. The previous check's cleanups run, each on the machine it names.
2. Each client frees its player: alive again after a death, out of any vehicle.
3. Each machine deletes every unit, vehicle and object created since the mission started, whatever created it, and restores its own player's loadout, damage, position, direction and animation. The server's start date and weather are set on every machine.
4. Each machine checks the result; the server also checks every player's position as it sees it.

The runner drives each phase on every machine at once. On the test machine a reset after a check that changed everything takes about 0.75 s on a dedicated session, and one with nothing to undo about 0.45 s.

**Dead players.** In singleplayer a player who dies during a check is handed a new unit where it fell, so the mission goes on; on a dedicated session it respawns at once. The reset brings that unit back to the start and deletes the body. A client keeps its start number.

**ACE medical.** When ACE medical is loaded, each player is also given ACE's full heal (`ace_medical_treatment_fnc_fullHealLocal`, on the machine the player is local to), which clears wounds, blood loss, pain, fractures, tourniquets and medication that `setDamage` leaves. Shakedown is checked against ACE 3.21.2. ACE marks that function as not public, so an ACE version without it fails the reset, `invalid` / `reset-failed`, with a message naming the ACE version the machine loaded.

### What the reset does not touch

- variables set on units or in `missionNamespace`;
- actions added to the player;
- a CBA event handler a check added;
- a mod's own state and settings.

A check that changes these registers a cleanup. A check that depends on them being fresh asks for a mission restart.

### Resetting by hand

```
shakedown reset
reset done in 0.579 s
```

`reset` is refused, exit 4, while a run, a reload or another reset is in progress, and on a broken session. With `--json` (and the `reset` tool) it returns `{"state": "done" or "failed", "duration_s", "mismatches": [...]}`.

### A reset that fails

A reset that cannot bring the session back within 15 s ends the next check `invalid` / `reset-failed`, with what did not match, each item naming its machine, or the check whose cleanup did not end. It leaves the session `broken`: every check after it is `invalid` / `session-broken` until `shakedown reload` restarts the game or the session is stopped. `shakedown reset` that fails exits 4 the same way.

## Cleanups

```sqf
private _id = player addAction ["Wave", {}];
[{ player removeAction (_this select 0) }, [_id]] call skd_fnc_cleanup;
```

`[code, args, machine] call skd_fnc_cleanup` registers code that runs on `machine` at the start of the next reset, each machine's last registered first. It runs whatever the check's outcome, so a check that fails half way leaves no such state to the next.

- `machine` defaults to the lead machine: `p1` in singleplayer, the server on a dedicated session.
- State that is local to one client, such as an action on its player, `allowDamage` on its unit, a CBA event handler or a variable in its `missionNamespace`, is undone on that client, so its cleanup names it:

  ```sqf
  ["p1", { player allowDamage false }] call skd_fnc_on;
  [{ player allowDamage true }, [], "p1"] call skd_fnc_cleanup;
  ```

- Like code given to `skd_fnc_on`, a cleanup sees only its `args` as `_this` and calls no `skd_fnc_*` function. Objects in `args` are looked up once, when it starts.
- A cleanup still running at the reset's 15 s ceiling is stopped and fails the reset, naming the check that registered it.

Cleanups count against a run's runner ceiling ([[Unattended Runs]]).

## A check that needs a fresh mission: `@reset mission`

```sqf
// @check US-011 A fresh mission clears what an earlier check set
// @reset mission
["every machine starts with no such variable", {
    ["all", { isNil "my_flag" }, "==", true, "my_flag is nil"] call skd_fnc_expectEach;
}] call skd_fnc_step;
```

A check that depends on state the reset cannot name, such as a public variable an earlier check set or a mod's setting, starts in a restarted mission instead:

- **Singleplayer**: `p1` ends the mission and the game loads the session mission again, in about 2 s. `p1` keeps its process and its start number.
- **Dedicated**: the game clients and headless clients are stopped, the server kicks any user it still lists and restarts the mission, and fresh client and headless client processes join it, each with its start number one higher. The server keeps its process. With two clients and a headless client this took about 48 s on the test machine, about as long as starting the session.

Every machine captures a new baseline at the new mission start. The result file lists every machine start that took part in the run, so a run with a `@reset mission` check shows the old and the new start of each client.

A mission restart does **not** reload a changed mod file: the processes it keeps still hold the files they read. Use `shakedown reload` for that ([[Reloading]]).

An order sent to a machine while its mission restarts, such as an `exec` from another window, waits until the machine is ready again, for at most the setup's `start_timeout`, then runs with its whole ceiling and is answered once.

When the mission restart does not bring a machine back, that check ends `invalid` / `reset-failed`, naming the machine, and the session is `broken`: the checks after it end `invalid` / `session-broken`, and the run exits 2. `shakedown reload` brings it back.

### When to use it

Start without it. A dedicated mission restart costs about as much as a session start. Add `@reset mission` only to a check that passes alone and fails after another, or that tests what happens at mission start. For everything else, register a cleanup.

## Not yet

- A shot an enemy fired before the reset deleted it can still hit a player already put back; a death after the reset settled fails the reset.
- A run stopped during a reset ends the check at once, but the reset already sent to the machines goes on in the game until it ends or reaches its 15 s.
- After a singleplayer reset that replaced a dead `p1`, the game's death-camera script may still run and raise errors in a later check.

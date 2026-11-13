# Setups

A setup, declared in the [[Project File]], says what kind of session to start: singleplayer, or a dedicated server with game clients and headless clients. Every machine of a session runs on the one Windows machine, on the one Steam account.

## The machines

| Name | Is | Has a player |
|---|---|---|
| `"server"` | The dedicated server. The check body runs here on a dedicated session. | No: `player` is `objNull`. |
| `"p1"` to `"pN"` | The game clients, `N` from `clients` (1 to 8). | Yes. |
| `"hc1"` to `"hcN"` | The headless clients, `N` from `headless` (0 to 8). | No. |

Groups name several machines at once, where a function or command takes several:

| Group | Is |
|---|---|
| `"all"` | Every machine, in the order `server`, `p1`..`pN`, `hc1`..`hcN`. |
| `"clients"` | `p1` to `pN`. |
| `"headless"` | `hc1` to `hcN`. |

Every game process runs under its machine name (`-name=p1`), so `name player` on `p1` is `p1`.

## Singleplayer

```toml
[setups.sp]
mode = "singleplayer"
mods = ["cba", "mymod"]
```

A singleplayer session is one game client, `p1`, playing a mission Shakedown generates on the setup's `world`, with `p1` at `spawn`. `p1` is the only machine:

- `"server"` names `p1` too.
- `"all"` and `"clients"` are `["p1"]`, and `"headless"` is empty.
- `skd_fnc_machines` returns `["p1"]`.
- The check body runs on `p1`, so `player` in the body is `p1`'s unit.

A singleplayer session starts in the game's own start time, 40 to 60 s on the test machine, often less without large mods.

## Dedicated

```toml
[setups.dedicated]
mode = "dedicated"
clients = 2            # game clients p1 and p2
headless = 1           # headless client hc1
mods = ["cba", "mymod"]
```

`session start` starts the server, waits for its mission, then starts every game client and headless client at once. It returns when every machine is ready: a client is ready when its in-game agent answers and the server sees it at client state 10. On the test machine a server with two clients and a headless client is ready in 43 to 45 s.

- **Ports.** The server uses `base_port` (default 2402) and the next four ports. The start refuses when one is held, naming it.
- **Windows.** Each game client opens a game window, titled `Arma 3 - p1 (<session id>)` once its extension connects. A window renders only while someone is connected to the machine's desktop. The server and the headless clients have no window.
- **Mods with an extension.** A dedicated server and a headless client load an extension only from inside the game folder. Shakedown links `<game>\@shakedown` to its installed addon for that reason, and creates or repoints the link at each start. A mod with an extension of its own must also be inside the game folder for the server and the headless clients, as the fixture `@skd_fixture` is through its link `<game>\@skd_fixture`.
- **The mission copy.** A dedicated session puts its mission in `<game>\MPMissions`. `session stop` deletes it.

### What a check sees on a dedicated session

- The body runs on the server, which has no player. Name a player's unit with `["p1"] call skd_fnc_player`, never `player`.
- Code for a client goes there with `skd_fnc_on` and its kin, as text, through the runner. A round trip takes about 12 ms to a client and about 43 ms to the server or a headless client, which run at a lower frame rate.
- An object the server just created reaches the other machines a moment later ([[Building Scenes]]).

## One check for both kinds

A check meant to run in both kinds of setup names a player's unit with `skd_fnc_player`, and names machines through `skd_fnc_machines` or a group where a machine may not exist. This check runs unchanged in singleplayer and on a dedicated session:

```sqf
// @check US-019 p1 opens the crate and the server and every client see the kit
private _p1 = ["p1"] call skd_fnc_player;
private _on = (call skd_fnc_machines) select { (_x select [0, 2]) != "hc" };   // server and clients
private _crate = ["skdfx_Crate", AGLToASL [100, 102, 0], 0] call skd_fnc_create;
["p1", AGLToASL [100, 100, 0], 0] call skd_fnc_place;
private _kits = { { _x == "FirstAidKit" } count items (_this select 0) };
private _before = ["server", _kits, [_p1]] call skd_fnc_on;
["p1", _crate, "Open crate"] call skd_fnc_useAction;
[_on, _kits, "==", _before + 1, "p1's first aid kits", 10, [_p1]] call skd_fnc_expectEach;
```

(`skdfx_Crate` and its "Open crate" action come from the fixture mod.)

A check that only makes sense in some setups says so in its header: `// @setups dedicated`. In a session of any other setup it is listed as not run.

## Several setups in one project

Declare one setup per combination of mode and mods you test, such as `sp`, `sp-ace` and `dedicated`. One session runs at a time: a second `session start` while one runs exits 4. Start the next after stopping the last, or run each with `shakedown run --setup <name>`, which starts and stops its own session ([[Unattended Runs]]).

## Not yet

- Late joiners: every client joins at the session start; a client that joins a running mission is not supported yet.

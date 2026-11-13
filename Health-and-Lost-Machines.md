# Health and Lost Machines

The runner is a process outside the game, so it keeps working when a game stops answering. It watches every machine, and when the environment fails, the check ends `invalid` with the cause instead of `fail`.

## How the runner sees a machine fail

- **A process that ends unasked.** One that ends without the runner asking is `lost` with reason `exited` and its exit code, within a quarter of a second. The runner looks for the `.mdmp` and `.bidmp` crash dumps the engine wrote into that machine's profile folder, waiting up to 5 s for one still being written, and copies each into the run folder as `dumps\<machine>\<file>`. A process ended from outside, such as with `taskkill /F`, leaves exit code 1 and no dump; a crash leaves the exit code of an access violation, `0xC0000005` (3221225477), or 1 in singleplayer, and a dump of each kind.
- **A machine that stops answering.** From the moment a machine is `ready`, its in-game agent sends a heartbeat every second with its clocks. A machine whose heartbeat has not come for 10 s, or that has not answered an order within the order's ceiling plus 10 s, is `lost` with reason `no-answer`. A suspended process, a game that hangs and a machine whose scripts have stopped all end this way, in about 10 s. The 10 s count only time the runner itself runs: a runner that was suspended, paused or starved for 2 s or more counts every machine's gap again from when it runs.
- **A clock that stops.** While a machine still answers, the runner compares its clocks over the last 5 s. When its mission time advanced less than half as much as real time, or its frame number did not advance, the machine is flagged: `status` shows `health.flag` `mission-time` or `frame` and the time it was raised. Every check that overlaps the flagged interval ends `invalid` / `unhealthy`, naming the machine and the clock. The flag clears once both clocks have moved over a whole 5 s again.

The likeliest cause of a stopped clock is a rendering client whose remote desktop stream was cut. A singleplayer game paused with Escape stops its clock too.

## What a lost machine does to the run

A lost machine ends the running check at once: `invalid` / `machine-lost`, naming the machine and how it was lost, the order it was given if any, and its crash dumps, with its last 20 RPT lines in the evidence. The session is then `broken`: each following check of the run ends `invalid` / `session-broken`, and the run exits 2.

```
invalid waitp2  (11.4 s)
        machine-lost: p2 stopped answering: no heartbeat came for 10 s, its last answer at 2026-11-12T12:00:03.120Z; it was asked to poll `false`. The environment failed, not the mod; its process still runs for inspection, and the session is broken: restart its game with `shakedown reload`, or stop it with `shakedown session stop`.
invalid pass  (0.0 s)
        session-broken: The session was broken before this check started: ...
```

In the result file, `session.machines` lists the lost machine with `end_state` `lost` and a `lost` object: its `reason` (`exited` or `no-answer`), the time it was lost (`at`), its `exit_code` (`null` when it stopped answering) and the paths of its crash dumps:

```json
{ "name": "p2", "kind": "client", "start": 1, "end_state": "lost",
  "lost": { "reason": "exited", "at": "2026-11-12T12:00:02.410Z", "exit_code": 3221225477,
            "dumps": ["dumps/p2/arma3_x64_2026-11-12_12-58-41.bidmp", "dumps/p2/arma3_x64_2026-11-12_12-58-41.mdmp"] },
  "game_version": "2.22.154089 stable", "mods": [] }
```

The check's `evidence.logs` points to the machine's lines for that check, up to its last line. A crash dump is copied as the engine wrote it and may hold the Steam account; git ignores it like everything under `.shakedown\`.

## Diagnosing a broken session

A broken session keeps every game process running, so it can be looked at as it is:

1. `shakedown status` shows the session `broken` with its `reason`: the message, the machine and that machine's last 20 RPT lines. Each machine shows its `state` (`lost` for the one that went), its `pid` and `process_started_at`, its `profile` folder, its `last_answer_at` and its `health` with the clocks of its last heartbeat.
2. `shakedown inspect --machine <name>` still answers for every machine that answers. A lost machine comes back at once with `state` `lost` and every other field `null`.
3. `shakedown logs --machine <name>` reads the machine's RPT, also of a lost machine. `shakedown errors` lists the script errors the session caught.
4. `shakedown exec` runs code on any machine that answers.
5. `shakedown reset` is refused on a broken session, exit 4, naming the ways out.

Two ways out: `shakedown reload`, which on a broken session always restarts the game of every machine, and `shakedown session stop`.

## Watching health

`status --json` gives each machine's `health`: `{"flag", "since", "heartbeat"}`, where `flag` is `null`, `mission-time` or `frame`, and `heartbeat` the clocks of the last heartbeat (`utc`, `tick`, `time`, `frame`). `last_answer_at` is the last time the machine answered.

## Making a failure on purpose

To see what a failure does, make one at a known moment:

- **A crash**: `["p2", {[0.5] call skdfx_fnc_crash}] call skd_fnc_on`, with the fixture mod `@skd_fixture` loaded.
- **An exit with a chosen code**: `["p2", {[0.5, 7] call skdfx_fnc_exit}] call skd_fnc_on`.
- **A stopped clock**: `[8] call skdfx_fnc_holdClock` in singleplayer.
- **A stall**: suspend the machine's process by the `pid` `status` gives. From PowerShell:

  ```powershell
  Add-Type -Name N -Namespace W -MemberDefinition '[DllImport("ntdll.dll")] public static extern int NtSuspendProcess(IntPtr h);'
  [W.N]::NtSuspendProcess((Get-Process -Id 10432).Handle)
  ```

  `NtResumeProcess` the same way resumes it.
- **An end from outside**: `taskkill /F /PID 10432`.

## Not yet

- An order's ceiling and a run's runner ceiling still count time the runner itself was paused, so a check running while the runner is paused can end `invalid` though every machine answered.

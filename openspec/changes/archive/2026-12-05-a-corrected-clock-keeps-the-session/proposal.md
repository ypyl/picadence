# A corrected clock keeps the session (L0)

## Why

Three live pi sessions were missing from the panel and the indicator: `temp-folder-ai`,
`folio` and `yauhenpylgithubio`. Their tabs still carried the extension's marks, which
means each one had written its state file and set its title in the same `try` in
`flush`. The files were gone from `%LOCALAPPDATA%\picadence\agents` anyway.

The state file names when its writer's process started, and the tray compares that with
the kernel's creation time for the pid, within two seconds. Past two seconds it calls the
process reused and deletes the file, which is what the 2026-11-23 fact in `REPO-FACTS.md`
asked for. The extension derives that start time as `Date.now() - process.uptime() *
1000`: `uptime` is monotonic, `Date.now` is not. Windows sets the wall clock back every
time the machine wakes, so for a session that begins long after its process, the recorded
start drifts away from the kernel's.

Measured on this machine, per live process, from the `Kernel-General` time-change events
since that process started:

| pid | process started (UTC) | net clock correction since | claim error |
|---|---|---|---|
| 39028 | 2026-11-28 17:42:29 | −12.8 s over 22 corrections | dies |
| 44532 | 2026-11-30 18:37:23 | −8.8 s over 16 | dies |
| 39724 | 2026-12-02 22:09:40 | −5.1 s over 10 | dies |
| 32256 | 2026-12-02 22:09:59 | −5.1 s over 10 | lives |

32256 survived because its current session began at process start, so its claim was
written when the two clocks still agreed. The other three survived only as long as nobody
started a session in them after a wake. Writing a state file with the measured error and
into that directory reproduced the deletion within one tick; the same file with the
kernel's own start time stayed.

`/reload` cannot repair this, because the error belongs to the age of the process. Only a
fresh pi process has no drift since its start.

## What Changes

- The start-time comparison allows a minute instead of two seconds. The kernel's
  creation time is exact and the recorded one is a wall clock that Windows moves, so the
  allowance has to cover the corrections, not the granularity of two clocks.
- One `shortcut:` marker: a machine whose clock is corrected by more than a minute while
  a pi process runs would still hide that session, and widening again is the upgrade.
- Tests: a thirteen-second difference is the same process, and an hour is not.
- The fact in `REPO-FACTS.md` that recorded the two-second window now records the minute
  and the measurement behind it.

The extension, the file's shape, and the panel are untouched.

## Capabilities

None. It restores **An ended session stops being shown**, which already says a live
session is shown and a dead one is not; no rule about states, urgency, or timing moves.
Hence `skip_specs: true`. The pid-reuse case that the exact comparison was added for is
kept: a reused number belongs to a process that started after the dead session wrote its
last word, which is hours away from the recorded start, not seconds.

## Impact

- `src/Picadence/SessionStore.cs`: the tolerance becomes a named constant, and the
  comparison explains what moves a wall clock.
- `tests/Picadence.Tests/SessionStoreTests.cs`: the tolerance theory, plus the case this
  defect produced.
- `REPO-FACTS.md` and `CHANGELOG.md`.
- No dependency, no format change, no new file, no contract another change could break.

## Routing

0. **Does observable behavior change?** No requirement moves. The tray stops dropping a
   live session, which **An ended session stops being shown** already promises: it says
   the tray shows the sessions that are running and removes the state of the ones that
   are not.
1. **Can it be undone easily?** Yes: one commit, and the previous rule is one number.
2. **Can a machine prove it correct?** Yes. The tolerance is a pure function with a
   theory over its boundary, and the defect's own case is a row in it. The reproduction
   above fails today and passes after.
3. **Does anything outside the change depend on it?** No. The state file keeps its shape,
   the extension keeps writing the same field, and no document outside this repository
   describes the window.

Level: **L0**.

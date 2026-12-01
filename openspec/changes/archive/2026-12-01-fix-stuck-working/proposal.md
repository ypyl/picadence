# A finished session stops saying it is working (L0)

## Why

A session that finished its turn kept showing `working (bash)` in the panel for as long
as it sat there. The tab showed the answer; the tray did not.

The state file on disk named the reason. Three of them were found in
`%LOCALAPPDATA%\picadence\agents`, each beside a temporary file the extension wrote and
never replaced:

```
27888-01a232ba-….json        state:"working", detail:"bash",  updated 17:56:13.345Z
27888-01a232ba-….json.27888.tmp   state:"done",            updated 17:56:13.354Z
```

Nine milliseconds apart: the last event of the turn is `agent_settled`, whose write is
`done`, and it never landed. It was written to `<file>.<pid>.tmp` and then renamed over
the state file, and the rename was refused with `EPERM`. The tray reads that file once a
second with `File.ReadAllText`, whose handle forbids a replace, so the rename lost the
race with a read that lasts a few hundred microseconds — and each of those files is from
a different process, which is what a rare collision looks like over a week.

Two things made a lost write permanent: `flush` catches and drops the error, and no later
event arrives to write again, because the run is over. The temporary file is the leftover
of the attempt, and it is what made the cause visible.

## What Changes

- `replaceWithRetry` replaces the state file in one step and tries again when the replace
  is refused because another process holds the file. Six tries, ten milliseconds apart.
- A replace that still cannot land removes its temporary file and re-throws, so the next
  write starts clean and a leftover never sits beside a state file again.
- Two tests: one gives the replace a refusal it must get past, and one proves a replace
  that can never work leaves no temporary file behind.

The tray is not changed. Its read handle is not the thing to fix: a held file refuses to
be replaced on Windows whatever it shares, so the writer is the only side that can be
made to succeed. Confirmed on this machine, see `REPO-FACTS.md`.

## Capabilities

None. It restores **Each pi lifecycle step maps to exactly one state**, which already
says a completed run reports `done`, and leaves every rule about states, urgency, and
timing where it is. Hence `skip_specs: true`.

## Impact

- `extensions/picadence.js`: `writeState` gains the retry, and `replaceWithRetry` comes
  with it.
- `extensions/picadence.test.mjs`: two tests, both new.
- No format change, no new file, no new dependency. The write is synchronous and stalls
  at most fifty milliseconds, which no session will notice.

## Routing

0. **Does observable behavior change?** The tray stops reporting a finished session as
   working, which is what **Each pi lifecycle step maps to exactly one state** already
   promises. No requirement moves.
1. **Can it be undone easily?** Yes: one commit, and nothing on disk outlives a write.
2. **Can a machine prove it correct?** Yes. The refusal is injected into the replace, so
   the test fails when the retry goes away, and a replace that cannot work is proven to
   leave no temporary file behind.
3. **Does anything outside the change depend on it?** No. The file's name, its shape, and
   the way it appears on disk are unchanged.

Level: **L0**.

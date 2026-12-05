# Design

## The choice

Three ways out, and only one is smaller than the defect.

**Drop the start time and compare the file's write time with the process's creation
time.** That was the rule before 2026-11-23, and `REPO-FACTS.md` records what it did: a
`folio` row stayed in the panel for eleven hours after its tab closed, because the
process that had been given the pid started before the file was written. Reverting to it
reopens that, so no.

**Have the extension record the kernel's own start time.** pi exposes no such call, so it
would mean a native module or a spawned process on every session start. That is a new
dependency for a number the tray can already read for itself.

**Widen the window the two values have to agree in.** The kernel's value is exact. The
recorded one is a wall clock that Windows moves while the process runs, so the allowance
is about how far that clock can move, not about two clocks disagreeing by milliseconds.
The answer is a constant with the reason beside it.

## How wide

The measurement that produced this change is the answer: 12.8 seconds of accumulated
correction over seven days of running, on a machine that wakes from standby several times
a day and corrects the clock each time. A minute is roughly five times that, so an
ordinary week of a session's life fits with room to spare, and an hour does not fit at
all.

The other side of the bound is what still has to fail: a pid handed to another process.
That process starts after the dead session ended, so the distance between the two values
is at least the session's own lifetime — hours for anything a person left open. A minute
does not reach it.

`shortcut:` marker on the constant: a machine whose clock is corrected by more than a
minute while a pi process runs still hides that session while the process lives, and
widening the constant is the repair when such a machine is seen.

## What this does not touch

The extension keeps deriving the same value; making it read the kernel's time would fix
the root and is worth its own change if a second symptom ever appears. The state file
keeps its shape, so an older tray and a newer extension stay compatible in both
directions.

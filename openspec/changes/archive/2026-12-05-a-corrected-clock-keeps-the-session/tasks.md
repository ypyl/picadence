# Tasks

## 1. Prove the bug

- [x] 1.1 Reproduce the deletion against the running tray: a state file in
      `%LOCALAPPDATA%\picadence\agents` for a live pid, once with the kernel's creation
      time and once with the measured five-second error, and see the second one removed
      within a tick. Done before the fix, in `.tmp/`, and the probe files deleted after.
- [x] 1.2 Write the failing test first: a start recorded thirteen seconds off the
      kernel's is the same process. It fails on the two-second window.

## 2. Fix the comparison

- [x] 2.1 `SessionStore.StartedTogether` takes its window from one named constant, and
      the comment says what moves a wall clock rather than what two clocks disagree
      about.
- [x] 2.2 The `shortcut:` marker on that constant names the ceiling and the upgrade
      trigger.
- [x] 2.3 The tolerance theory covers the boundaries: zero, a second and a half, the
      measured thirteen seconds, and an hour.

## 3. Check by hand

- [x] 3.1 Write the same probe file with the measured error again while the fixed tray
      runs, and see it stay.
- [x] 3.2 `node --test extensions/picadence.test.mjs`: 30 passed, 0 failed.
      `dotnet test picadence.sln -c Release`: 198 passed, 0 failed (four of them new
      and failing before the fix).

## 4. Record

- [x] 4.1 The `${LOCALAPPDATA}\picadence\agents` reproduction with its numbers in
      `REPO-FACTS.md`, replacing the two-second window that fact names today.
- [x] 4.2 One line in `CHANGELOG.md`: a session that was started in a tab older than the
      last clock correction no longer disappears from the tray.
- [x] 4.3 `bash scripts/verify.sh` and `review-change`.

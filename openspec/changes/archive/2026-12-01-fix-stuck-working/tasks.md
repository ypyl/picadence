# Tasks

## 1. Prove the bug

- [x] 1.1 Show that a plain read handle makes the replace fail: a holder with
      `FileShare.Read`, a rename onto that file, `EPERM`, and the temporary file left
      behind. Reproduced from PowerShell and Node on this machine, then again from a .NET
      host, in `.tmp/` and deleted after.
- [x] 1.2 Show that sharing does not help the reader: a holder with
      `FileShare.ReadWrite | FileShare.Delete` still refuses the replace, while deleting
      the same file succeeds. So the tray cannot be fixed into letting the write land.
- [x] 1.3 Write the two tests before the fix and see both fail: the replace is tried
      once, and the temporary file stays.

## 2. Fix the write

- [x] 2.1 `replaceWithRetry`: retry `EPERM`, `EACCES` and `EBUSY` six times, ten
      milliseconds apart, and throw the last refusal for anything else.
- [x] 2.2 `writeState`: remove the temporary file when the replace cannot land, then
      re-throw, so nothing is left beside a state file.
- [x] 2.3 A `shortcut:` comment on the fifty-millisecond budget, with the trigger that
      says when to make it asynchronous.

## 3. Check the fix by hand

- [x] 3.1 Hold the state file with `FileShare.Read` for 300 ms and call `writeState`
      while it is held: the write lands, the file says `done`, and no temporary file is
      left. The stall was 220 ms, which is the holder plus the retries.
- [x] 3.2 `node --test extensions/picadence.test.mjs`: 30 passed, 0 failed.
- [x] 3.3 `dotnet test picadence.sln -c Release`: 193 passed, 0 failed. The tray is
      unchanged, and so is its suite.

## 4. Record

- [x] 4.1 The Windows behavior in `REPO-FACTS.md`, with the evidence that produced it.
- [x] 4.2 One line in `CHANGELOG.md`: a session that finishes no longer keeps saying it
      is working.
- [x] 4.3 `bash scripts/verify.sh` and `review-change`.

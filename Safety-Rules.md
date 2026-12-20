## What the engine never does

- **Never deletes** a file, on either drive.
- **Never overwrites** a file that differs. A same-path, different-size file is a `CHANGED` row for you to decide.
- **Never uses drive letters** to find a drive: label or serial only, so a letter that moved can't point a copy at the wrong disk.
- **Never carries source deletions** to the target. Files gone from the source show up as `EXTRA` on the target.

## How copies land

Each copy is written as `<name>.bwpart` and renamed only after its size checks out. An interrupted copy leaves a `.bwpart`, never a half file under the real name.

## Journals and undo

Every action is written to `journal-<time>.tsv` before the next one starts. `bw.py undo --journal J` reverses the moves of that run. Copies stay: they only added files.

## Locks

`apply`, `run` and `extract` take a lock file (`bw.lock`) in their state folder, so a scheduled run never overlaps a running copy (0.1.1). A lock left by a process that died is taken over.

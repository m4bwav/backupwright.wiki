## Is this RAID?

No. It is a one-way mirror to a drive that is off most of the time, so a mistake or ransomware on the source doesn't reach the backup until the next run, and deleted files stay on the backup as `EXTRA`.

## Why did it move files on my backup instead of copying them?

The file was already on the backup under another folder. A rename on the same drive costs nothing; a second copy costs space. `undo` reverses the moves.

## My backup has files the source doesn't. Are they safe to delete?

Not without a look. An old backup drive often holds data that exists nowhere else. Use `dupes` to find the real duplicates, and `extract` to copy the rest back to the source before you delete anything.

## Can it run while a long copy is going?

Two runs against the same state folder can't overlap: the second sees the lock and stands down. `extract --state` uses its own folder so it can run beside the mirror. Avoid reading the same drive from two jobs at once: it slows both.

## How fast is it?

Disk-bound. A first copy of about 4.9 TB ran at about 45 MB/s on average between two hard drives.

## Does it work on macOS or Linux?

`drives`, `health` and `install-task.ps1` are Windows-only. The rest is plain Python but is not tested elsewhere.

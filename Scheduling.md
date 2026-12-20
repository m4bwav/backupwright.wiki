`install-task.ps1` registers a per-user Task Scheduler task named `backupwright` that runs `bw.py run`:

- two minutes after a disk is attached (Windows event 1006, Microsoft-Windows-Partition/Diagnostic), and
- once a day at 03:30 as a fallback.

```sh
powershell -File skills/backupwright/scripts/install-task.ps1 -Config C:/backup-config/config.json
```

Options: `-Python <python.exe>` (default: the `python` on PATH), `-TaskName <name>`, and `-Remove` to delete the task. Output goes to `state/task.log` next to the config.

`run` exits quietly when the backup drive is not mounted, so the daily trigger costs nothing on days the drive is off. It applies only what `auto_do` allows: copies by default. Moves rearrange the backup, so add `move` only once you trust the map.

The config is one JSON file. Keep it outside this repository: it names your drives.

```json
{
  "source": {"label": "SourceLabel", "serial": null, "path": "Library"},
  "target": {"label": "BackupLabel", "serial": null, "path": ""},
  "state_dir": "C:/backup-config/state",
  "exclude": ["Downloads/temp", "Downloads/torrents"],
  "keep_target": ["Books/Kindle (author sorted)"],
  "target_exclude": ["WindowsImageBackup"],
  "map": [["", ""], ["Downloads/Audio Books", "Audio Books"], ["Downloads/Scratch", null]],
  "auto_do": "copy",
  "verify_sample": 2000
}
```

| Key | What it does |
|---|---|
| `source`, `target` | the drive by volume `label`, its `serial`, or both (from `bw.py drives`), and the folder on it (`path`, `""` for the root) |
| `state_dir` | where catalogs, plans, journals, logs and the lock live |
| `exclude` | source folders never backed up |
| `keep_target` | target areas whose own layout wins: a match there is `KEEP`, not a move |
| `target_exclude` | target folders left out of the catalog (system images, for example) |
| `map` | source prefix to target prefix; the longest prefix wins; `null` means not backed up |
| `auto_do` | what `run` applies unattended: `copy` (default), or `copy,move` |
| `verify_sample` | how many files `run` re-hashes each time |

A serial is safer than a label: two drives can share a label, never a serial.

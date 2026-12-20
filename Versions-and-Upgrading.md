| Version | Date | Changes |
|---|---|---|
| 0.1.4 | 2026-12-20 | `health`: Windows health flag per disk; `run` prints it first |
| 0.1.3 | 2026-12-20 | `extract`: copy target-only files out to a folder |
| 0.1.2 | 2026-12-18 | `dupes`: read-only report of duplicate target files |
| 0.1.1 | 2026-12-18 | `run` and `apply` lock their state folder |
| 0.1.0 | 2026-12-18 | first release: drives, index, stats, plan, apply, undo, verify, run, install-task.ps1 |

No changelog entry so far changes the config, catalog, plan or journal formats: upgrading means replacing `bw.py` (or updating the plugin). Old plans and journals have not been tested against newer versions.

All commands are subcommands of `skills/backupwright/scripts/bw.py`. `python bw.py <command> --help` lists the options.

## drives

```sh
python bw.py drives
```

Lists mounted volumes with letter, label, serial, file system and free space.

## health

```sh
python bw.py health
```

Prints the Windows health flag of each physical disk. No admin rights needed. `run` prints it before every pass. Output on one machine (models vary):

```text
ok   ST20000NE000-3G5101  Healthy  20.0 TB
```
<!-- outputs: skip (machine-specific drive list) -->

## index

```sh
python bw.py index --root ROOT --db DB [--exclude PATH ...]
```

Catalogs a tree into a SQLite file. Incremental: unchanged files keep their hashes. `--exclude` can be given more than once.

## stats

```sh
python bw.py stats --db DB [--depth 2] [--top 60]
```

Size and file count per folder, to `--depth` levels, largest `--top` first.

## plan

```sh
python bw.py plan --config CONFIG
```

Compares the source and target catalogs through the folder `map` and writes `plan-<time>.tsv` in the state folder, with a summary. Row types are in [Getting started](Getting-Started).

## apply

```sh
python bw.py apply --plan PLAN [--do copy,move] [--limit-gb N]
```

Carries out a plan and writes a `journal-<time>.tsv`. `--do` picks the actions; `--limit-gb` stops after that many GiB copied. Takes the state folder's lock.

## undo

```sh
python bw.py undo --journal JOURNAL
```

Reverses the moves of one apply run. Copies are left in place.

## verify

```sh
python bw.py verify --db DB [--sample 2000]
```

Re-hashes the least recently checked files. A file whose hash differs from the stored one prints `CORRUPT?`, and one that can't be read prints `UNREADABLE`; restore those from the other drive. Exits 1 when it finds any.

```text
verified 2 files, 0 problems
```

## dupes (0.1.2)

```sh
python bw.py dupes --plan PLAN [--min-mb 1]
```

Read-only. Lists `EXTRA` target files whose content (size plus a quick hash) also lives elsewhere on the target, with the GiB they hold. Writes a `dupes-<time>.tsv` report. You choose what to delete.

## extract (0.1.3)

```sh
python bw.py extract --plan PLAN --to DIR [--dupes REPORT] [--only A,B] [--state STATE]
```

Copies `EXTRA` (target-only) files out to `DIR`, usually a folder on the source drive, so content that lives only on the backup gets a second copy. `--dupes` skips one of each duplicate pair from a dupes report. `--only` limits it to some target folders. `--state` gives it its own state folder and lock so it can run beside a scheduled mirror. Copies only, journaled; re-running skips files already there.

## run

```sh
python bw.py run --config CONFIG [--dry] [--do copy,move] [--limit-gb N]
```

The unattended pass: finds the drives by label, prints disk health, indexes both, plans, applies `auto_do` (or `--do`), and verifies a sample. `--dry` plans without applying. If the backup drive is not mounted it exits 0 and does nothing.

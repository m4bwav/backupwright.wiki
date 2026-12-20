## Before you start

- Windows with Python 3.10 or later. No packages to install.
- A source drive and a backup drive, each with a volume label. backupwright finds drives by label or serial, never by drive letter.
- A folder outside the repository for your config and state (the catalogs, plans and journals).

## 1. Find your drives

```sh
python skills/backupwright/scripts/bw.py drives
```

Each line shows the letter, label, serial, file system and free space. Copy the labels and serials into your config.

## 2. Write a config

Start from `skills/backupwright/references/config.example.json` and save it in your own folder. [Configuration](Configuration) explains each key. Set `source.path` to the folder you back up, and leave the `map` as `[["", ""]]` until you have seen both layouts.

## 3. Catalog both drives

```sh
python bw.py index --root D:/Library --db C:/backup-config/state/source.sqlite
python bw.py index --root I:/ --db C:/backup-config/state/target.sqlite
```

The first run hashes nothing it doesn't need and takes minutes to hours on large drives. Later runs skip unchanged files:

```text
indexed fx/src: 2 files, 0.00 TiB, 2 new/changed, 0 gone
indexed fx/src: 2 files, 0.00 TiB, 0 new/changed, 0 gone
```

## 4. Compare the layouts

```sh
python bw.py stats --db C:/backup-config/state/source.sqlite --depth 2
```

```text
       0.0 GiB         1  Movies
       0.0 GiB         1  Books
```

Write the `map` from what you see: a source prefix to the target prefix it belongs under. Put target areas that are better organized than the source in `keep_target`.

## 5. Plan, then read the plan

```sh
python bw.py plan --config C:/backup-config/config.json
```

The plan is a TSV with one row per file:

| Row | Meaning |
|---|---|
| `OK` | already on the target at the mapped path |
| `MOVE` | on the target at another path: a same-drive rename puts it in place |
| `COPY` | not on the target: will be copied |
| `KEEP` | found in a `keep_target` area: counts as backed up |
| `CHANGED` | same path, different size: never overwritten, you decide |
| `EXTRA` | only on the target: listed for review, never deleted |

## 6. Apply

Moves first (fast renames), then copies (hours; run it in the background):

```sh
python bw.py apply --plan C:/backup-config/state/plan-20261218-214519.tsv --do move
python bw.py apply --plan C:/backup-config/state/plan-20261218-214519.tsv --do copy --limit-gb 500
```

## 7. Make it routine

`bw.py run --config C` does index, plan, apply and a verify sample in one go. [Scheduling](Scheduling) runs it whenever the backup drive is switched on.

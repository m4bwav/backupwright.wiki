backupwright keeps a cold mirror drive in step with a source tree on Windows. The mirror is a backup disk you switch on only for backups. It doesn't use the cloud and it never stores a file twice. One stdlib Python script, `bw.py`, does the mechanical work; the agent skill handles the decisions a script can't make.

## Pages

- [Getting started](Getting-Started): the first mirror, step by step
- [Configuration](Configuration): every config key
- [Commands](Commands): every `bw.py` subcommand and its options
- [Safety rules](Safety-Rules): what the engine never does, and how to undo
- [Scheduling](Scheduling): run on disk attach without an agent
- [FAQ](FAQ)
- [Versions and upgrading](Versions-and-Upgrading)

## What it does

- Catalogs both drives into SQLite files, so later runs only look at what changed.
- When a file is already on the backup under another folder, it moves it there instead of copying it again.
- The backup follows your source layout, except in areas you mark as better organized on the backup.
- It never deletes or overwrites. Copies land under a temporary name, every action goes to a journal first, and moves can be undone.
- Each run re-hashes a rolling sample of files to catch bit rot.

Current version: 0.1.4. Windows, Python 3.10+, no packages. MIT.

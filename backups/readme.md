# Backups

## Goals

What I wanted from this project:

- Wanted to protect my photos from accidental deletion
- Prepare for File corruption or Drive failure

## What I Built

- Nextcloud DB Dump
- Nightly Rsync for partition mirroring
- Nightly Restic backups to an "Offsite" machine (Gaming PC)
- Scheduled DB dump for Immich


## Schedule

| Time | Job | Protects against |
|---|---|---|
| 2:00 AM | Nextcloud database dump | Losing Nextcloud's file index and settings |
| 2:15 AM | Immich database dump | Losing albums, faces, and metadata |
| 3:00 AM | Rsync from data partition to mirror partition | Accidental deletion and file corruption |
| 3:30 AM | Restic backup to the Gaming PC | Drive failure, plus older file versions |

## How it works

- The DB dumps run first so the file backups grab fresh copies, no extra nonsense.
- I left the live DB folders out of the file backups. Copying a database while it's running can give you a broken copy, so I back up a clean dump instead.
- Dump files are named by weekday, so I get seven days of history and never have to clean anything up.
- Rsync runs without the delete option, so if I delete something from the data partition it doesn't get wiped from the mirror.
- Restic checks that the backup share is there before it runs.

## Screenshots

![Backup schedule](images/backup-crontab.png)

![Restic snapshot list](images/restic-snapshots.png)

![Database dump files](images/database-dumps.png)

![Backup folder on gaming PC](images/backup-pc-folder.png)

## Limitations and Next Steps

- **My "offsite" machine isn't really offsite.** The gaming PC is a separate machine, but it's still in my house. A fire, a theft, or a power surge could take out both. Plan: add a true offsite or cloud copy.
- **Old restic snapshots never get trimmed.** Nothing cleans them up yet, so the backup repo just keeps growing. Plan: add a retention policy.
- **Failed jobs don't tell me.** If a backup breaks, I'd only find out when I actually need it. Plan: add logging and a notification for when something fails.
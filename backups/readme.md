# Backups

## Goals

What I wanted from this project:

-Wanted to protect my photos from accidental deletion
-Prepare for File corruption or Drive failure

## What I Built

- Nightly Rsync for partition mirroring
- Nightly Restic backups to an "Offsite" machine(Gaming PC)
- Scheduled DB dump for Immich


## Schedule

| Time | Job | Protects against |
|---|---|---|
| 2:00 AM | Nextcloud database dump | Losing Nextcloud's file index and settings |
| 2:15 AM | Immich database dump | Losing albums, faces, and metadata |
| 3:00 AM | Rsync from data partition to mirror partition | Accidental deletion and file corruption |
| 3:30 AM | Restic backup to the Gaming PC | Drive failure, plus older file versions |
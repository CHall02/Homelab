# Immich

## Goals

Replace paid Google and Apple Cloud storage with a private, self-hosted library

## What I Built

- Immich running in a docker container on debian
- Migrated 27380 photos/videos from accounts into Immich
- Moved machine learning to GPU on Gaming PC

## How it works
 
- Exported multiple accounts with Google Takeout
- Imported zips with Immich-go from windows
- Ran first import which wa significantly smaller as a test
- Immich's DB is dumped nightly and backed up (see [Backup](../backups/))

## Screenshots

![Immich containers running](images/immich-containers.png)

![Library statistics](images/immich-stats.png)

## Problems I ran into

- **CPU hit about 82°C during photo processing.** The server's i3 was maxed out, so I stopped thumbnail generation and moved machine learning to the GPU on my gaming PC.
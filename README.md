# Homelab

Like everyone who starts a homelab, you begin with a problem you want to solve. Mine?
Paying Apple and Google x2 for their cloud storage. I sourced an old Dell OptiPlex, a monitor from Goodwill and a generic mouse and keyboard from Walmart. I did some research into homelabbing to decide where I'd start. Obviously backing up photos, right? Coming from someone who has been dealing with computers and technology for the better part of 2 decades, I completely skipped over my choice of OS. Doing more research and ultimately landing on the Linux distro Debian.

## Goals

What I wanted from this project:

- Stop paying for cloud storage subscriptions
- Own and control my photos and files
- Learn Linux, networking, and security by running real services

## Hardware

| Part | What | Notes |
|---|---|---|
| Server | Dell OptiPlex 790 | Found used, i3-2120 and 16 GB DDR3 |
| Storage | 1 x 500 GB HDD, 1 x 1 TB HDD | |
| Display and input | Goodwill monitor, generic keyboard and mouse | Only needed for first setup, now run over SSH |

## Why Debian

It came down to Debian vs. Proxmox. Debian was my champion as I finally wanted to dive into the world of Linux and CLIs while having the flexibility to expand my homelab to more than just services (VMs, networking, etc.).

## What I built

Each project has its own write-up:

1. [Immich: private photo library](immich-photo-migration/)
2. [Backups](backups/)
3. [Secure remote access with Tailscale](tailscale/)
4. [Monitoring and DNS filtering](monitoring-and-dns/)

## Lessons learned

- While pulling over photos into my Immich, my CPU was running at basically 100% and running hot temporarily. I stopped the process causing the overheating (thumbnail generation) and ended up having that one process run through the GPU on my gaming PC in a Docker container.

## What's next

- Add a low-cost GPU to the server to handle image processing without putting strain on the CPU
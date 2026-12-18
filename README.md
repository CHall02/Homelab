# Homelab

Like everyone that starts a homelab you begin with a problem you want to solve. Mine?
Paying Apple and Google x2 for their cloud storage. I sourced an old dell OptiPlex , a monitor from goodwill and a generic mouse and keyboard from Walmart. I did some research into homelabbing to decide where I'd start. Obviously backing up photos right? Coming from someone who has been dealing with computers and technology for the better part of 2 decades I completely skipped over my choice of OS. Doing more research and ultimately landing on Linux distro Debian.

## Goals

What I wanted from this project:

- Stop paying for cloud storage subscriptions
- Own and control my photos and files
- Learn Linux, networking, and security by running real services

## Hardware

| Server | Dell OptiPlex 790 | Found used , I3-2120 AND 16gb DDR3> |
| Storage | 1 x 500gb HDD 1 x 1tb HDD |
| Display and input | Goodwill monitor, generic keyboard and mouse | Only needed for first setup, now ran over SSH |

## Why Debian

It Came Down to Linux vs. Proxmox. Debian was my champion as I finally wanted to dive into the world of linux and CLI's while having the the flexibility to expand my homelab to more than just services(VMs,Networking, etc.)

## What I built

Each project has its own write-up:

1. [Nextcloud: self-hosted cloud storage](nextcloud/)
2. [Immich: private photo library](immich-photo-migration/)
3. [Backups](backups/)
4. [Secure remote access with Tailscale](tailscale-remote-access/)
5. [Monitoring and DNS filtering](monitoring-and-dns/)

## How it fits together

<DIAGRAM IMAGE, WITH GENERIC LABELS LIKE "SERVER" AND "BACKUP PC"

## Lessons learned

- <A MISTAKE OR SURPRISE AND WHAT YOU DID ABOUT IT>
- <ANOTHER ONE>

## What's next

- <NEXT PLANNED IMPROVEMENT, e.g. second drive for redundancy>

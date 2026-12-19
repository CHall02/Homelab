# Tailscale remote Access

## Goal

Reach my services from anywhere without having to open ports on router

## What I Built

- Tailscale installed on the Debian server and connected to my private network
- Subnet routing so the rest of my home network is reachable remotely
- Two-factor authentication on the Tailscale account (authenticator app)
- Remote access tested from my phone over mobile data

## How it works

- Tailscale creates an encrypted private network between my devices, so nothing is exposed to the public internet.
- The server advertises my home network as a subnet route, approved in admin console.
- I handled key expiry so the server doesn't silently drop off the network.

## Screenshots

![Tailscale devices & Status](images/tailscale-devices.png)

# Monitoring and DNS Filtering

## Goal

See what my server is doing at a glance, and block ads and trackers at the DNS level(Network Wide).

## What I Built

- Beszel for system monitoring (CPU, memory, temperature, disk)
- Pi-hole running in Docker for DNS filtering
- Homarr dashboard with links to my services and a Pi-hole integration


## How it works

- Beszel collects stats from the server and shows them in a web dashboard on homarr.
- Pi-hole answers DNS requests and refuses to resolve domains on its blocklists.
- Homarr pulls Pi-hole's stats into one page next to my other services.

## Screenshots

![Beszel dashboard](images/beszel.png)

![Pi-hole dashboard](images/pi-hole.png)

![Homarr dashboard](images/homarr.png)

## Problems I ran into

- **The server's CPU hit about 82°C under photo processing.** I only saw it because of monitoring, which led me to move machine learning to my gaming PC's GPU.
- **Homarr couldn't reach Home Assistant at first.** It worked after I added a firewall rule allowing the Docker network to that port.
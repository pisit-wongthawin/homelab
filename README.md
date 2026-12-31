# Homelab

A home server and network that I build and operate, running Ubuntu Server and Docker.

## Network

![Network view](docs/network_view.png)

- Double NAT: ISP router (192.168.100.0/24), then my TP-Link AX23 (192.168.0.0/24)
- The AX23 handles DHCP and Pi-hole handles DNS
- Remote access through Tailscale
- A UPS monitored by NUT protects the server

## Services

| Service | Purpose |
|---|---|
| Nginx | Reverse proxy |
| Pi-hole | DNS and ad blocking |
| Nextcloud | File storage |
| Jellyfin | Media server |
| Prometheus, Grafana, cAdvisor | Monitoring, with alerts to Discord |

## Design decisions

- **Bare-metal Ubuntu Server instead of Proxmox VE:** better fit for a 120 GB SSD.
- **Graceful shutdown:** NUT shuts the server down on low battery, and the BIOS powers it on when AC returns. Tested with simulated outages.

## Problem solved: subnet conflicts after a router migration

Moving to the AX23 caused subnet conflicts. I reconfigured Netplan on the server and updated Nextcloud's trusted domains.

## Next steps

- Automated backups with a tested restore

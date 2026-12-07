---
title: Project Nexus
description: A private virtualized infrastructure and administration platform built as a hands-on homelab.
---

# Project Nexus

## Project at a glance

I built Nexus to administer a small homelab from one portal. On a Proxmox-hosted Ubuntu VM, I deployed Docker workloads, added metrics and logging, and moved routine access from individual SSH tunnels to named HTTPS endpoints. The project also documents how I scoped overlay access, managed workstation identities, and diagnosed failures across DNS, TLS, and SSH.

[![Early Homepage dashboard with infrastructure links and technical bookmarks](../../assets/images/homelab/nexus/homepage-initial-dashboard.png)](../../assets/images/homelab/nexus/homepage-initial-dashboard.png)

*Early dashboard, November 29, 2026. The later deployment added monitoring and management services and migrated their links to HTTPS. The capture is cropped to the dashboard, with a local hostname masked.*

## Architecture

```text
Name resolution
  Home LAN clients   -> Router DNS -> VM LAN address
  Tailnet clients    -> CoreDNS    -> VM overlay address

Application traffic
  LAN or overlay address :443 -> Caddy -> Loopback backend

Proxmox host
  Ubuntu VM: Caddy, CoreDNS and Docker applications
  pfSense VM: isolated security lab gateway
```

Tailnet clients use CoreDNS for the Nexus namespace. The Ubuntu application VM sits on the home LAN, outside the pfSense-routed security lab. SSH remains available for administration and fallback application tunnels.

## Evidence and implementation status

| Area | Outcome |
|---|---|
| Virtualization | Proxmox VM and LXC environment; Ubuntu application host |
| Container platform | Eleven running containers across nine Compose projects at the December 7 audit |
| Monitoring | Host metrics, container metrics, uptime checks and log viewing |
| Application access | Operator confirmed all seven HTTPS application links on the LAN |
| Private PKI | Caddy root CA distributed to administration clients and Firefox trust configured |
| Remote access | At-home tailnet tests covered TCP 443, the HTTP authentication challenge and DNS |
| Administration | Individual workstation keys in use. Windows named and recovery logins tested; Fedora and Mint named-account retests pending |
| Recovery | Existing weekly guest backup job and dedicated disk inspected. Archive and restore verification pending |

!!! note "Verification boundary"
    Pending tests include off-site access from a mobile hotspot, overlay listener startup after reboot, Fedora and Mint named SSH logins, and backup restores. Root-key cleanup, application backups and off-host copies are future work.

## Technical documentation

- [Proxmox and Docker foundation](foundation.md)
- [Nexus Command Center](command-center.md)
- [Monitoring and observability](observability.md)
- [Container management](container-management.md)
- [Internal DNS, HTTPS and private PKI](dns-https-pki.md)
- [Tailscale and split DNS](remote-access.md)
- [SSH and workstation administration](ssh-administration.md)
- [Troubleshooting case studies](troubleshooting.md)
- [Backup infrastructure assessment](backup-assessment.md)

## Publication notes

Implementation and testing took place from November 29 through December 7, 2026. Examples reconstruct the lab configuration using documentation addresses and placeholders. Screenshots are cropped or masked lab captures. Dashboard values reflect their capture times.

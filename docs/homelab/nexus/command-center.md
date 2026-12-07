---
title: Nexus Command Center
description: Create a centralized Homepage dashboard for infrastructure and technical resources.
---

# Nexus Command Center

## Objective

Replace scattered bookmarks and memorized ports with a single internal portal that provides service links and useful operational context.

## Environment

Homepage on the Ubuntu Docker VM, Proxmox API, Uptime Kuma and the later Caddy reverse proxy. Tested November 29–December 6, 2026.

## Procedure

I organized the dashboard into Infrastructure, Monitoring, Network and Security, and IT Utilities. Bookmarks for documentation, training and technical resources made it useful as a daily administration starting point. The visual theme was based on a midnight mountain background.

The Proxmox widget uses an auditor-scoped API token with its secret supplied through a file reference. Homepage reads the Uptime Kuma status page over an internal Docker network.

The initial dashboard used local forwarded ports. After deploying internal DNS and Caddy, I changed user-facing `href` values to HTTPS names without replacing the internal widget endpoints.

Sanitized representative `services.yaml`:

```yaml
- Infrastructure:
    - Proxmox:
        icon: proxmox.png
        href: https://hypervisor.example.home.arpa:8006
        widget:
          type: proxmox
          url: https://hypervisor.example.home.arpa:8006
          username: "monitor@pve!read-only"
          password: "{{HOMEPAGE_FILE_PROXMOX_SECRET}}"
          fields: ["vms", "lxc", "resources.cpu", "resources.mem"]
    - Portainer:
        icon: portainer.png
        href: https://portainer.nexus.example.home.arpa
- Monitoring:
    - Uptime Kuma:
        icon: uptime-kuma.png
        href: https://status.nexus.example.home.arpa
        widget:
          type: uptimekuma
          url: http://uptime-kuma:3001
          slug: homelab
          fields: ["up", "down", "uptime"]
```

The sample token identifier and hostname are placeholders. Actual internal network connectivity must exist for widgets.

I also added the new portal hostname to Homepage's allowed-host configuration and preserved the legacy localhost entries for fallback access.

## Verification

The [early dashboard capture](index.md#project-at-a-glance) shows the portal before the HTTPS migration. After stopping the SSH tunnel, I confirmed that all seven application links worked on the LAN through Caddy: Homepage, Portainer, Uptime Kuma, Grafana, Prometheus, Dozzle and IT-Tools. The Proxmox and router links remained separate LAN destinations.

## Troubleshooting and security notes

If a widget fails after a link change, distinguish the browser-facing `href` from the server-side widget URL. Keep the token out of the repository and protect the secret directory. Homepage is behind reverse proxy authentication; widget access does not grant general administrative API rights. Avoid committing a live configuration containing secrets.

## What I learned

A dashboard is most valuable when its links, status information and access model are consistent. Front-end navigation and backend integration have different networking requirements.

## References

- [Homepage documentation](https://gethomepage.dev/)
- [Homepage Proxmox widget](https://gethomepage.dev/widgets/services/proxmox/)
- [Homepage Uptime Kuma widget](https://gethomepage.dev/widgets/services/uptime-kuma/)

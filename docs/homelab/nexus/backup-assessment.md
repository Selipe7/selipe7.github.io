---
title: Backup infrastructure assessment
description: Audit existing guest backups and storage without claiming unimplemented recovery improvements.
---

# Backup infrastructure assessment

## Objective

Inventory the existing guest backups and identify what still needs testing for disaster recovery.

## Environment and date

Single Proxmox node, Ubuntu application VM and dedicated backup disk. Audit performed December 7, 2026.

## Observed physical storage

| Storage role | Approximate nominal capacity | Observed utilization |
|---|---:|---:|
| OS NVMe / local VM thin pool | 500 GB drive | 37.3% of VM thin pool |
| Separate VM NVMe thin pool | 1 TB | 6.8% |
| Bulk storage | 1 TB | 5.9% |
| Dedicated backup disk | 2 TB | 8.4% |

The Proxmox inventory contained nine VMs and three LXCs, with only the application VM and firewall VM running at capture time. The dedicated disk had approximately 1.55 TiB available. Storage utilization represents a point in time and may differ from physical disk or filesystem accounting.

## Existing automated backup job

| Setting | Observed value |
|---|---|
| Scope | All guests |
| Schedule | Weekly |
| Mode | Snapshot |
| Compression | Zstandard |
| Retention | Last three backups |
| Destination | Dedicated directory storage on a separate physical disk |
| Missed-run repetition | Disabled |
| Notification | Proxmox notification system |
| Mount-point protection | Enabled |

The audit confirmed that the existing job was enabled. The latest archive, job history, notification delivery and full restore remain unverified. Snapshot-mode guest backups also need application-level consistency checks.

## Application inventory

The application VM had 11 running containers and five named Docker volumes. Grafana and Prometheus accounted for most named-volume capacity (about 627 MB combined), while Caddy and Portainer data occupied much less. The homelab directory was approximately 11 MB at audit time. Uptime Kuma and Homepage have additional bind-mounted data and secrets requiring inspection; the full mount inventory was not completed.

Representative read-only audit commands:

```bash
# On Proxmox
pvesm status
pvesh get /cluster/backup --output-format yaml
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
df -hT
qm list
pct list
# On Docker VM
sudo docker volume ls
sudo docker system df -v
sudo du -sh /opt/homelab
```

## Pending verification and proposed improvements

- A weekly schedule can leave approximately one week of changes at risk, or longer if jobs fail.
- The separate disk reduces exposure to failure of the primary storage. Both disks share the risk of theft, host-wide failure or destructive access.
- Inspect compressed archive sizes before changing retention. Consider daily backups for the firewall and application VM and weekly backups for inactive lab guests.
- Include application-consistent database and volume backups, the private CA and configuration secrets, with encryption and access restrictions.
- Verify notification delivery, guest-agent behavior, actual archives and a restore into an isolated environment.
- Add an off-host copy and plan off-site retention as part of a 3-2-1 backup strategy.

## What I learned

The job settings describe the intended backup cadence. An isolated restore drill would show which data is recoverable and how long recovery takes.

## References

- [Proxmox backup and restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
- [Docker volumes](https://docs.docker.com/engine/storage/volumes/)

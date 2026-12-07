---
title: Proxmox and Docker foundation
description: Deploy a dedicated application VM and organize its container workloads.
---

# Proxmox and Docker foundation

## Objective

Build a lightweight service host that can be maintained independently of the cybersecurity lab, while preserving an existing Proxmox and pfSense environment.

## Environment

| Component | Observed configuration |
|---|---|
| Hypervisor | Proxmox VE, single physical node |
| Application VM | Ubuntu Server 24.04 LTS, VM with 4 vCPU, 8 GiB RAM, 80 GB virtual disk (initial configuration) |
| Networking | Home LAN bridge; separate pfSense-routed lab network |
| Container runtime | Docker Engine and Compose |
| Date tested | November 29–December 7, 2026 |

## Prerequisites

Proxmox administration, a Linux installation image, available virtual disk space, LAN connectivity and a user authorized to administer the VM. Exact hardware, network identifiers and guest IDs are intentionally omitted.

## Procedure

1. Provision an Ubuntu VM on the home LAN. Keep the security lab behind its existing firewall instead of attaching its services to the application server indiscriminately.
2. Assign a stable LAN address using the router's DHCP reservation. Verify the interface and default route with `ip -br -4 addr` and `ip route`.
3. Install and configure the SSH server, key-based access and host firewall. Retain a trusted administration session while changing access settings.
4. Organize each service into a separate Compose project under an application directory. This makes configuration, lifecycle operations and troubleshooting easier to scope.
5. Keep backend ports loopback-only when they are intended to be reached through an SSH tunnel or reverse proxy.

Example project layout (directory names reflect the lab):

```text
/opt/homelab/apps/
  homepage/
  uptime-kuma/
  it-tools/
  dozzle/
  monitoring-stack/
  cadvisor/
  portainer/
  caddy/
  coredns/
```

Representative Compose port binding:

```yaml
ports:
  - "127.0.0.1:8081:80"
```

This illustrative mapping uses port 80 inside the container. Use the port required by the image you deploy.

## Verification

Commands used for operational inventory and inspection:

```bash
sudo docker ps -a
sudo docker volume ls
sudo docker system df -v
df -hT
sudo ss -lntp
sudo ufw status verbose
```

The December audit showed 11 running containers, 5 named volumes, 9 Compose projects and a guest root filesystem around 19% utilized. The inventory is a point-in-time snapshot, not a capacity guarantee. Bind-mounted data is additional to named volumes.

## Troubleshooting

- A container showing `Up` is not sufficient evidence of application health; verify the endpoint separately.
- A failed ping does not prove the host is unreachable; test the intended TCP service.
- A Compose configuration validation checks syntax and structure, not whether the application itself will start correctly.

## Security notes

Use restricted SSH access, maintain independent workstation keys and do not expose the Docker API or management interfaces directly to the internet. The hypervisor, application VM and security lab have different trust boundaries. Image tags used in the lab included floating tags; digest pinning and formal patch management remain potential improvements.

Check the Docker Engine version and verify backend reachability from another LAN client when validating loopback isolation. Docker documents a same-segment reachability caveat for loopback-published ports in releases before 28.0.0. That isolation test is pending. [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

## What I learned

Virtualization and containerization complement each other: VMs provide workload boundaries, while Compose provides repeatable application lifecycle management. Separating projects helped me diagnose failures without unnecessarily restarting the entire platform.

## References

- [Proxmox VE documentation](https://pve.proxmox.com/pve-docs/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Ubuntu Server documentation](https://documentation.ubuntu.com/server/)

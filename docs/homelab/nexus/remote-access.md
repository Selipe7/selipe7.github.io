---
title: Tailscale and split DNS
description: Extend the private HTTPS namespace to an authenticated overlay network.
---

# Tailscale and split DNS

## Objective

Reach the application VM using the same service names through an authenticated WireGuard-based overlay, without exposing the dashboard to the public internet or adding a new home-LAN subnet advertisement.

## Environment

Tailscale on Linux and Windows clients, Ubuntu VM, Proxmox, pfSense and CoreDNS. Tested December 3–7, 2026. Off-site acceptance testing is deferred.

## Procedure

### Device registration and access policy

Reauthenticate existing devices as necessary; register the application VM in the same tailnet. I checked peer connectivity, the Tailscale interface and the existing subnet router configuration. pfSense continued advertising the existing isolated lab subnet. Proxmox had an approved but no-longer-advertised route during the audit; it was left unchanged.

I replaced unrestricted tailnet access with explicit grants for the application VM. The grants scoped access by client and service port, while existing lab destinations retained broader access. A full least-privilege review of those lab destinations remains open.

Policy design:

| Source | Destination | Permitted |
|---|---|---|
| Trusted computers and phone | Application VM | TCP 443, TCP/UDP 53 |
| Trusted computers | Application VM | TCP 22 and diagnostic ICMP |
| Trusted computers and phone | Existing lab infrastructure | Existing broad access retained |
| Other sources | Application VM | No explicit grant |

The policy included host aliases and tests for allowed and denied destinations. Tailscale grants are additive. Any matching broad grant still permits access.

### Caddy dual-interface access

Extend each Caddy site's `bind` directive to the LAN address and the VM's Tailscale IPv4 address. Keep the backend ports on loopback. Verify that both TCP 443 listeners actually exist using `ss`, rather than relying on configuration validation alone.

The first reload did not update listeners because a single-file Docker bind mount still referenced the old file after `sed -i`. Recreating the Caddy container with its persistent volumes retained fixed the issue.

[![Successful Windows TCP 443 and Caddy authentication response](../../assets/images/homelab/nexus/tailscale-https-validation.png)](../../assets/images/homelab/nexus/tailscale-https-validation.png)

*December 6. Windows reached TCP 443 through Tailscale and received Caddy's HTTP 401 challenge. Addresses and the request are masked. The diagnostic used `curl -k`, which bypasses certificate verification.*

### Dedicated CoreDNS service

The Ubuntu resolver already listened on loopback addresses 127.0.0.53 and 127.0.0.54. Instead of replacing it, I deployed a host-network CoreDNS container bound only to the VM's overlay address, mounting its entire configuration directory read-only.

Illustrative Compose configuration:

```yaml
services:
  coredns:
    image: coredns/coredns:latest
    container_name: coredns
    restart: unless-stopped
    network_mode: host
    command: -conf /etc/coredns/Corefile
    volumes:
      - ./config:/etc/coredns:ro
    security_opt:
      - no-new-privileges:true
```

Sanitized example Corefile (replace the documentation address locally):

```text
nexus.example.home.arpa:53 {
    bind 192.0.2.30
    hosts {
        192.0.2.30 home.nexus.example.home.arpa
        192.0.2.30 portainer.nexus.example.home.arpa
        192.0.2.30 status.nexus.example.home.arpa
        192.0.2.30 grafana.nexus.example.home.arpa
        192.0.2.30 prometheus.nexus.example.home.arpa
        192.0.2.30 logs.nexus.example.home.arpa
        192.0.2.30 tools.nexus.example.home.arpa
        ttl 60
        no_reverse
    }
    errors
    log
    reload
}
```

This CoreDNS instance answers static address queries for the Nexus namespace. The configuration has no forwarding or recursive resolution.

[![CoreDNS and systemd-resolved listening simultaneously](../../assets/images/homelab/nexus/coredns-listeners.png)](../../assets/images/homelab/nexus/coredns-listeners.png)

*December 6. CoreDNS had TCP and UDP listeners alongside the Ubuntu stub resolver. The overlay address is masked.*

Register the CoreDNS address as a **restricted** nameserver for the Nexus domain in the Tailscale DNS console. Do not configure it as a general nameserver or enable global override solely for Nexus. Client DNS acceptance is enabled; the application VM's Tailscale DNS acceptance is disabled to avoid replacing its existing resolver configuration.

## Verification

Direct queries for Homepage and Portainer returned the application VM's overlay address. Automatic DNS resolution was subsequently confirmed during client setup.

[![Successful direct DNS responses with private values masked](../../assets/images/homelab/nexus/coredns-query-success.png)](../../assets/images/homelab/nexus/coredns-query-success.png)

*December 6. These direct queries followed the Corefile fix. The responses show answer fields, with query names and addresses masked.*

Representative Windows diagnostics (replace documentation values locally):

```powershell
Test-NetConnection 192.0.2.30 -Port 443
nslookup home.nexus.example.home.arpa 192.0.2.30
Resolve-DnsName home.nexus.example.home.arpa -Type A
```

On Linux, `getent ahostsv4` checks the system resolution path. On Windows, use `Resolve-DnsName` for split-DNS testing rather than assuming `nslookup` follows the system's name resolution policies.

## Pending verification and improvements

- The successful overlay tests were performed with clients at home. A mobile hotspot/off-site test remains outstanding.
- Exercise the permitted and denied paths from actual clients. The included policy tests and successful TCP check cover different aspects of access control.
- Tailscale may install netfilter rules that take precedence over UFW. Verify policy enforcement rather than treating UFW output as proof of tailnet restrictions.
- LAN-only hypervisor/router links in Homepage may still require separate remote access design.
- A dual-interface Caddy listener and a CoreDNS listener bound to an overlay IP may depend on Tailscale startup ordering. Reboot testing and boot-order hardening remain follow-up work.
- Device key expiry and reauthentication remain operational considerations.

## References

- [Tailscale DNS configuration](https://tailscale.com/kb/1054/dns)
- [Tailscale grants](https://tailscale.com/kb/1324/grants)
- [Tailscale subnet routers](https://tailscale.com/kb/1019/subnets)
- [CoreDNS bind](https://coredns.io/plugins/bind/)
- [CoreDNS hosts](https://coredns.io/plugins/hosts/)

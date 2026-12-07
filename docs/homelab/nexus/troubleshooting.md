---
title: Nexus troubleshooting case studies
description: Diagnose real failures from the network layer through configuration, TLS and authentication.
---

# Nexus troubleshooting case studies

## Objective

Trace five failures across network reachability, container configuration, certificate trust and SSH authorization.

## Environment

Proxmox, Ubuntu and Docker, Caddy, CoreDNS, Tailscale, Windows Schannel and OpenSSH. Incidents were recorded during the November 29–December 7, 2026 lab sessions. Commands are representative diagnostics with live values omitted.

## Stale Caddyfile bind mount

**Symptom:** Tailscale ping succeeded but Windows TCP 443 failed after the Caddyfile was updated. Caddy validation and reload reported success; `ss` showed only the LAN listener.

**Diagnosis:** Compare the host configuration with the mounted file:

```bash
grep -n 'bind' Caddyfile
sudo docker exec caddy grep -n 'bind' /etc/caddy/Caddyfile
sudo ss -lntp '( sport = :443 )'
```

The host file contained both addresses, but the mounted file still contained only the LAN address. The `sed -i` edit had replaced the file inode while the existing single-file bind mount retained its prior reference.

[![Host and container Caddyfile bind directives differ](../../assets/images/homelab/nexus/caddy-stale-bind-mount.png)](../../assets/images/homelab/nexus/caddy-stale-bind-mount.png)

*December 6. The host and container showed different bind directives. Masks cover the addresses and terminal prompt.*

**Resolution:** Validate using a temporary Compose container, then recreate Caddy without deleting named volumes:

```bash
sudo docker compose run --rm --no-deps caddy caddy validate --config /etc/caddy/Caddyfile
sudo docker compose up -d --force-recreate caddy
```

The Windows TCP test succeeded and Caddy returned HTTP 401, confirming the authentication boundary was reached. A directory bind mount was used for the later CoreDNS deployment to avoid the same problem. Migrating Caddy itself to a directory mount is future work.

## CoreDNS crash loop after paste corruption

**Symptom:** DNS requests returned no response. Docker showed `Restarting (1)`; CoreDNS reported an unknown directive on line 19.

**Diagnosis:** Docker Compose syntax was valid, but the application Corefile contained extra characters/duplicate content from a clipboard problem. There was no listener on the intended port.

**Resolution:** Stop the restarting service, replace the Corefile with one clean server block, check line numbers, restart and inspect logs. Verify both TCP/UDP listeners and issue direct DNS queries before configuring split DNS.

**Outcome:** The two test names resolved successfully; systemd-resolved remained active on loopback. See [remote access evidence](remote-access.md).

## Internal TLS trust and Windows revocation

**Symptom:** Ubuntu curl reported an untrusted issuer before its CA was installed. Windows curl subsequently returned `CRYPT_E_NO_REVOCATION_CHECK`; Firefox displayed `SEC_ERROR_UNKNOWN_ISSUER` until certificate trust was configured.

[![Windows Schannel certificate revocation check error](../../assets/images/homelab/nexus/windows-revocation-error.png)](../../assets/images/homelab/nexus/windows-revocation-error.png)

*December 6: original error wording, cropped to exclude the hostname and request.*

**Resolution:** Verify and install the public root CA in the client trust store, then import it into Firefox Authorities where required. For Schannel diagnostics, `curl.exe --ssl-revoke-best-effort` can continue when revocation information is missing or unreachable while retaining chain and hostname verification. A successful result with this flag still leaves revocation status unverified.

## Portainer backend TLS certificate

**Symptom:** Attempting to trust the exported self-signed backend certificate directly failed with an issuer-name error.

**Resolution:** Enable Portainer HTTP on loopback and terminate browser-facing TLS at Caddy. Preserve native login and the existing data volume. The same-host backend connection uses plain HTTP.

## SSH key authorization mismatch

**Symptom:** Windows could authenticate as the named Proxmox user, while root rejected the offered key. Mint could initially authenticate only where its key had been installed.

**Diagnosis:** `ssh-keygen -lf` showed separate account-specific key inventories. A case-sensitive search missed the Windows key, leaving root's authorization unchanged.

**Resolution:** Locate and verify the correct public key, append it to the intended account, preserve other keys, and test login from a new terminal while a recovery console remains open. Windows root SSH then worked. The Fedora and Mint named-account retests are pending.

## Additional operational lessons

| Symptom | Finding or action |
|---|---|
| One hostname did not resolve | Corrected an extra period in the router DNS record |
| Linux said `curl.exe` not found | Use `curl` on Linux; `curl.exe` on Windows PowerShell |
| Local forwarded ports already in use | Identify and stop the specific old SSH tunnel, not the entire SSH service |
| SSH alias failed on remote shell | Return to the workstation where the alias is defined |
| Proxmox did not answer ICMP | SSH and HTTP service response established host reachability |
| Terminal paste/selection failed | Use the clipboard command or a fresh terminal; avoid pasting duplicated configuration |
| Grafana series lacked names | Join cgroup metrics to an explicit container-name mapping |

## What I learned

Test the lowest failing layer before changing another one. A successful ping does not imply TCP access; a successful TCP handshake does not imply trusted TLS; a 401 can be a successful security-boundary test. A running container and a valid Compose file do not guarantee the application is healthy.

## References

- [Docker bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [curl TLS options](https://curl.se/docs/manpage.html)
- [OpenSSH client documentation](https://man.openbsd.org/ssh)

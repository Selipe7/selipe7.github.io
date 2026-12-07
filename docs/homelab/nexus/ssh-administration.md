---
title: SSH and administration workstations
description: Use individual Ed25519 identities and standardized aliases across Windows and Linux.
---

# SSH and administration workstations

## Objective

Enable convenient, key-based administration from three laptops while avoiding private-key sharing and reducing routine direct root login.

## Environment

Windows, Fedora and Linux Mint XFCE workstations, Proxmox and the Ubuntu application VM. Tested November 29–December 7, 2026.

## Procedure

### Independent identities

Generate a passphrase-protected Ed25519 key on each workstation. Check whether the target key already exists before generating one. Run the following example in a shell with OpenSSH and a running agent.

```bash
ssh-keygen -t ed25519 -a 100 -C "workstation-homelab" -f ~/.ssh/id_ed25519_homelab
ssh-add ~/.ssh/id_ed25519_homelab
```

Because password-based SSH authentication was not available for the new Mint key, I used an already authorized administration session to append the public key to the correct server account's `authorized_keys` file. I verified authentication before changing any access restrictions. On Proxmox, the web shell was an alternative trusted administration path when another laptop could not authenticate.

Use `ssh-keygen -lf` to compare fingerprints, not comments. Preserve ownership and permissions: `.ssh` generally 700, `authorized_keys` 600. Never copy the private key between devices.

### Standardized aliases

Illustrative configuration using documentation addresses (change the key path to the workstation's actual private key):

```ssh
Host pve
    HostName 192.0.2.10
    User labadmin
Host nexus-vm homelab
    HostName 192.0.2.20
    User labadmin
Host nexus-vm-ts homelab-ts
    HostName 192.0.2.30
    User labadmin
Host homelab homelab-ts
    ExitOnForwardFailure yes
    LocalForward 127.0.0.1:3000 127.0.0.1:3000
    LocalForward 127.0.0.1:3001 127.0.0.1:3001
    LocalForward 127.0.0.1:3002 127.0.0.1:3002
    LocalForward 127.0.0.1:8081 127.0.0.1:8081
    LocalForward 127.0.0.1:8082 127.0.0.1:8082
    LocalForward 127.0.0.1:9090 127.0.0.1:9090
    LocalForward 127.0.0.1:9443 127.0.0.1:9443
Host pve nexus-vm nexus-vm-ts homelab homelab-ts
    IdentityFile ~/.ssh/id_ed25519_homelab
    IdentitiesOnly yes
    AddKeysToAgent yes
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ForwardAgent no
```

The Windows configuration also included separate LAN and overlay aliases for direct hypervisor root login. The fallback tunnels bind to client loopback. Stop one tunnel before launching another that uses the same local ports.

### Agent integration

On Mint XFCE, an OpenSSH agent was already running. `AddKeysToAgent yes` was verified by removing the identity from the agent, reconnecting, entering the passphrase once and confirming the key was reloaded. This is per-session caching, not permanent passphrase storage or a reboot-tested guarantee.

On Windows, the OpenSSH Authentication Agent can be enabled from elevated PowerShell and the existing key added with `ssh-add`. The exact final agent persistence after reboot was not separately recorded.

### Proxmox permissions and intended account policy

This extends my earlier [Proxmox and pfSense hardening exercise](../proxmox-pfsense-security-hardening.md). The earlier direct-root rejection was a point-in-time authentication result; direct root public-key login is now verified for the designated recovery workstation.

The named Proxmox PAM user was verified to have the Administrator role at `/`, a Linux login shell, membership in `sudo`, and unrestricted sudo commands. This is distinct from UID 0 and from a Proxmox-only authentication realm.

| Workstation | Named admin | Direct root target |
|---|---|---|
| Windows | LAN login verified | LAN login verified. Retain for recovery |
| Fedora | Key installed. Retest pending | Remove after named login is verified |
| Mint | Key installed. Retest pending | Remove after named login is verified |

I added the existing Fedora and Mint public keys to the named account's authorized keys. I also added the Windows public key to root and verified direct login. The infrastructure RSA key remains in place. One obsolete installation key awaits review, and direct-root revocation is pending. Preserve Proxmox-managed keys and verify recovery access before editing root authorization.

## Verification

On each client, use `ssh -G <alias>` to inspect effective configuration, `ssh-add -l` to list agent identities and `ssh <alias>` to test login. Mint used the LAN and overlay application aliases, hypervisor root access and fallback tunnels during the lab. The session notes later record successful Proxmox overlay reauthentication and Mint SSH over the overlay. Windows named and direct-root LAN logins passed. Fedora reauthentication and final Fedora and Mint named-account tests remain pending.

## Troubleshooting

- `Permission denied (publickey)` can indicate a wrong account, wrong key or missing authorization; compare fingerprints and use verbose SSH output.
- SSH aliases are local to the workstation. Exit a remote shell before invoking a local alias.
- A case-sensitive search missed a key comment. A case-insensitive search located the key. Verify the fingerprint before copying a key and check for duplicate entries.

## Security notes

Verify host-key fingerprints through a trusted path before accepting a new host key. A named account with unrestricted sudo still has a path to full privilege; reducing direct root access is operational hardening, not a complete privilege separation. Preserve recovery console access. Public keys are not private secrets but are unnecessary personal identifiers in a public portfolio.

## References

- [OpenSSH client configuration](https://man.openbsd.org/ssh_config)
- [OpenSSH ssh-keygen](https://man.openbsd.org/ssh-keygen)
- [Windows OpenSSH key management](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)
- [Proxmox user management](https://pve.proxmox.com/pve-docs/chapter-pveum.html)

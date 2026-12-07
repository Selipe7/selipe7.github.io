---
title: Internal DNS, HTTPS and private PKI
description: Migrate loopback applications to named private HTTPS endpoints with Caddy.
---

# Internal DNS, HTTPS and private PKI

## Objective

Replace routine use of multiple forwarded ports with stable internal names and verified HTTPS, without opening public inbound web ports.

## Environment

Home router DNS records, Ubuntu application VM, Caddy 2, Homepage and seven application endpoints. Tested December 1–6, 2026.

## Procedure

### 1. Internal names and reverse proxy

Create local router DNS records pointing each application name to the stable LAN address of the application VM. The following is a sanitized mapping; the backend ports reflect the lab.

| Application name (sample namespace) | Backend on the VM |
|---|---|
| home.nexus.example.home.arpa | 127.0.0.1:3000 |
| status.nexus.example.home.arpa | 127.0.0.1:3001 |
| grafana.nexus.example.home.arpa | 127.0.0.1:3002 |
| tools.nexus.example.home.arpa | 127.0.0.1:8081 |
| logs.nexus.example.home.arpa | 127.0.0.1:8082 |
| prometheus.nexus.example.home.arpa | 127.0.0.1:9090 |
| portainer.nexus.example.home.arpa | 127.0.0.1:9000 |

Caddy runs in host-network mode to reach these loopback services. Its persistent `/data` volume retains the private CA. The `/config` volume is also retained. Caddy uses `tls internal` for the private namespace and HTTP Basic authentication on Homepage, IT-Tools, Dozzle and Prometheus. Services with their own login keep their native authentication.

Representative Caddyfile, with non-live documentation addresses and an intentionally nonfunctional password-hash placeholder:

```caddyfile
{
    auto_https disable_redirects
    skip_install_trust
}
home.nexus.example.home.arpa {
    bind 192.0.2.20
    tls internal
    basic_auth {
        labadmin <BCRYPT_HASH_GENERATED_LOCALLY>
    }
    reverse_proxy 127.0.0.1:3000 {
        header_up -Authorization
    }
}
```

The example uses an RFC 5737 documentation address. Replace it with the real interface address in a private deployment. Generate the hash locally with `caddy hash-password`; do not publish it. The Authorization header is removed before forwarding where Caddy provides the only required HTTP Basic authentication.

Validate and reload after an ordinary in-place edit:

```bash
sudo docker exec caddy caddy validate --config /etc/caddy/Caddyfile
sudo docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

If the host file was replaced rather than edited in place, verify the container sees the new file first. See the [bind-mount incident](troubleshooting.md#stale-caddyfile-bind-mount).

### 2. Distribute the public CA

Export only Caddy's root certificate from the persistent data volume. Compare the SHA-256 file digest over a trusted channel before installing it. Never export the CA private key to clients.

For Debian/Ubuntu-based clients:

```bash
sudo cp nexus-root-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

For Fedora:

```bash
sudo cp nexus-root-ca.crt /etc/pki/ca-trust/source/anchors/
sudo update-ca-trust
```

For Windows, from elevated PowerShell after validating the certificate:

```powershell
Import-Certificate -FilePath "$HOME\Downloads\nexus-root-ca.crt" -CertStoreLocation Cert:\LocalMachine\Root
```

Firefox may require importing the same verified certificate under Certificates > View Certificates > Authorities and enabling website trust. Do not add a certificate exception as a substitute for trust validation.

## Verification

Representative LAN checks after installing the CA:

```bash
curl -I https://home.nexus.example.home.arpa
curl -I -u labadmin https://home.nexus.example.home.arpa
```

The lab notes record an unauthenticated HTTP 401 followed by HTTP 200 with valid credentials. Windows Schannel reported a separate revocation error, and Firefox trust was configured. I confirmed all seven application links on the LAN after stopping the SSH tunnel. See the [Windows TLS case](troubleshooting.md#internal-tls-trust-and-windows-revocation) for the diagnostic limits.

## Security notes

Installing the root CA lets client devices trust certificates it issues. Restrict access to the signing key, encrypt any backup that includes it, and remove trust if the CA is compromised or retired. Enforce access through the overlay policy, network firewall and application login. I added no public router port forwarding during deployment. External exposure, including over IPv6, remains unaudited.

## References

- [Caddy automatic HTTPS](https://caddyserver.com/docs/automatic-https)
- [Caddy bind directive](https://caddyserver.com/docs/caddyfile/directives/bind)
- [Caddy basic authentication](https://caddyserver.com/docs/caddyfile/directives/basic_auth)
- [Mozilla certificate authorities](https://support.mozilla.org/en-US/kb/setting-certificate-authorities-firefox)

---
title: Container management with Portainer
description: Operate Docker workloads while keeping management backends private.
---

# Container management with Portainer

## Objective

Provide a browser-based Docker management interface while maintaining Compose as the source of configuration and avoiding direct exposure of management ports.

## Environment

Portainer CE LTS on the Ubuntu application VM, Docker socket, persistent named volume and Caddy. Tested December 1–6, 2026.

## Procedure

The original deployment published Portainer's HTTPS listener on loopback. I configured the initial administrator account and connected the local Docker environment. A fallback SSH tunnel forwarded the HTTPS port to my administration laptop.

During migration to Caddy, Portainer's default backend certificate had a `localhost` SAN and empty displayed subject and issuer fields. Exporting the certificate and testing it as a trusted certificate with curl failed with an X.509 issuer-name error. Rather than disabling backend certificate verification, I enabled the local HTTP interface, kept both ports bound to loopback and terminated client-facing TLS at Caddy.

Sanitized deployment example based on the applied change:

```yaml
services:
  portainer:
    image: portainer/portainer-ce:lts
    container_name: portainer
    restart: unless-stopped
    command: --http-enabled
    ports:
      - "127.0.0.1:9443:9443"
      - "127.0.0.1:9000:9000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer-data:/data
volumes:
  portainer-data:
```

The reverse proxy directs the private HTTPS hostname to `127.0.0.1:9000`. Portainer retains its own authentication.

## Verification

Representative checks from the service's Compose directory:

```bash
sudo docker compose config --quiet
sudo docker compose up -d
curl -I http://127.0.0.1:9000
```

The local HTTP test succeeded, and the operator subsequently confirmed the HTTPS application links worked. The existing Portainer data volume was retained.

## Security notes

Caddy terminates browser-facing TLS and sends plain HTTP to Portainer over loopback. The Docker socket makes Portainer a privileged management interface. Keep both backend ports on loopback, verify their isolation as described in the [foundation security notes](foundation.md#security-notes), and retain native authentication and restricted overlay access. A properly issued backend certificate could provide encryption for the backend connection.

## What I learned

Certificate identity and trust are distinct problems. A simpler reverse proxy architecture can be appropriate when the backend remains on the same trusted host, provided the security trade-off is understood and documented.

## References

- [Portainer documentation](https://docs.portainer.io/)
- [Caddy reverse proxy](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)

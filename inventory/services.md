# Services Inventory
>Last Reviewed: December 16, 2026

## 1. Overview

This document provides a centralized inventory of services running across the homelab.

Detailed deployment, configuration, maintenance, and troubleshooting procedures are documented in individual service documentation files.

## 2. Service Hosts

| Host | Role |
| docker-main | Primary application and media services |
| ollama | Local AI, automation, and NFS storage |
| monitoring | Metrics and dashboards |
| balthasar | Proxmox host, UPS server, and Uptime Kuma |
| melchior | Proxmox host and primary application VM infrastructure |

## 3. Application Services

| Service | Host | Port | Container Image | Documentation |
|---|---|---:|---|---|
| Immich | docker-main | 2283 | `ghcr.io/immich-app/immich-server:v3.4.1` | `immich.md` |
| Nextcloud | docker-main | 8081 | `nextcloud:34.0-apache` | `nextcloud.md` |
| Jellyfin | docker-main | 8096 | `jellyfin/jellyfin:12.4` | `jellyfin.md` |
| Message Crate | docker-main | 8080 | `bitrealm/message-crate:sha-66824946` | `message-crate.md` |
| Vaultwarden | docker-main | Internal port 80 | `vaultwarden/server:1.37.5` | `vaultwarden.md` |
| Homepage | docker-main | 3002 | `ghcr.io/gethomepage/homepage:v1.5.0` | `homepage.md` |
| Caddy | docker-main | 80, 443 | `caddy:2` | `caddy.md` |

## 4. Media Management Services

| Service | Host | Port | Container Image | Documentation |
|---|---|---:|---|---|
| qBittorrent | docker-main | 8082, 6881 TCP/UDP | `lscr.io/linuxserver/qbittorrent:5.3.0` | `media-stack.md` |
| Sonarr | docker-main | 8989 | `lscr.io/linuxserver/sonarr:4.0.16` | `media-stack.md` |
| Radarr | docker-main | 7878 | `lscr.io/linuxserver/radarr:6.0.4` | `media-stack.md` |
| Prowlarr | docker-main | 9696 | `lscr.io/linuxserver/prowlarr:3.1.0.5799-ls172` | `media-stack.md` |
| Bazarr | docker-main | 6767 | `lscr.io/linuxserver/bazarr:1.6.2` | `media-stack.md` |
| Seerr | docker-main | 5055 | `ghcr.io/seerr-team/seerr:v3.5.2` | `media-stack.md` |
| Maintainerr | docker-main | Internal | `ghcr.io/maintainerr/maintainerr:3.34.0` | `media-stack.md` |
| FlareSolverr | docker-main | Internal | `ghcr.io/flaresolverr/flaresolverr:v3.5.2` | `media-stack.md` |

## 5. Monitoring and Observability Services

| Service | Host | Port | Container Image | Documentation |
|---|---|---:|---|---|
| Splunk | docker-main | 8000, 8089, 9997 | `splunk/splunk:10.2.11` | `splunk.md` |

## 6. AI Services

Local AI inference and workflow automation run on a dedicated VM (`ollama`) hosted on `balthasar`. This separates AI workloads from the primary application server.

| Service | Host | Port | Container Image | Purpose |
|---|---|---:|---|---|
| Ollama | ollama | 11434 | `ollama/ollama:0.40.21` | Local LLM inference using `qwen3:4b` (`Q4_K_M`) |
| n8n | ollama | 5678 | `n8nio/n8n:3.5.4` | Workflow automation and integration with Splunk, Ollama, and Telegram |

The primary AI workflow retrieves selected Splunk events, processes them in batches, sends them to Ollama for analysis, and forwards summarized findings to Telegram.

Open WebUI and SearXNG are also deployed on the VM but are currently stopped.

See [`ollama.md`](ollama.md) for VM configuration, model details, deployment, and workflow documentation.

## 7. Networking and Supporting Services

| Service | Host | Port | Container Image | Documentation |
|---|---|---:|---|---|
| AdGuard Home | docker-main | Verify | `adguard/adguardhome` | `network.md` |
| Cloudflared | docker-main | Outbound tunnel | `cloudflare/cloudflared:2026.11.2` | `network.md` |

## 8. Supporting Containers

These containers provide databases, caching, and machine-learning functionality for application services.

| Container | Parent Service | Image |
|---|---|---|
| `nextcloud-db` | Nextcloud | `postgres:16-alpine` |
| `nextcloud-redis` | Nextcloud | `redis:7-alpine` |
| `immich_postgres` | Immich | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.0` |
| `immich_redis` | Immich | `valkey/valkey:9` |
| `immich_machine_learning` | Immich | `ghcr.io/immich-app/immich-machine-learning:v3.4.1` |

## 9. Infrastructure and Automation

| Service | Host | Port | Purpose | Documentation |
|---|---|---:|---|---|
| Docker Engine | docker-main | — | Container runtime | `docker.md` |
| Proxmox VE | melchior / balthasar | 8006 | Virtualization management | `proxmox.md` |
| Tailscale | Multiple hosts | 41641 UDP | Private network connectivity | `network.md` |
| NFS | ollama.lan | 2049 TCP | Network storage exports | `storage.md` |
| NUT | balthasar | 3493 TCP | UPS monitoring and shutdown coordination | `ups.md` |
| n8n | docker-main | 5678 | Workflow automation | `n8n.md` |

## 10. Network Access

Caddy: Reverse proxy for selected internal services.

Cloudflare Tunnel: Provides external access to Nextcloud.

Tailscale: Provides private remote access to the homelab.

AdGuard Home: Provides DNS filtering and DHCP services.

NFS: Shares storage between the ollama and docker-main hosts.

Access Policy

The intended access policy is:

Nextcloud: externally accessible through Cloudflare Tunnel.

Immich, Message Crate, Vaultwarden, Homepage, Grafana, and Jellyfin: LAN and Tailscale access.

Other application interfaces: access according to their individual firewall and network configuration.

Direct Docker port bindings and IPv6 firewall exposure should be reviewed independently before considering the entire environment fully restricted.

## 11. Documentation Status

- [x] Inventory Docker containers on docker-main.
- [ ] Verify n8n deployment and status.
- [ ] Document service dependencies.
- [ ] Create individual service documentation.
- [ ] Document backup and recovery procedures.


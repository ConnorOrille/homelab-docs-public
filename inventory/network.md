# Network Inventory

>Last Reviewed: December 15, 2026
## 1. Network Overview

| Component | Configuration |
|---|---|
| Router | Verizon Fios G3100 |
| LAN subnet | `192.168.1.0/24` |
| Default gateway | `<ROUTER_IP>` |
| DHCP server | AdGuard Home |
| DHCP pool | `<DHCP_RANGE>` |
| Primary LAN DNS | AdGuard Home — `<DOCKER_MAIN_VM_IP>` |
| Remote access | Tailscale, Cloudflare Tunnel for Nextcloud sharing |
| Reverse proxy | Caddy |
| Network segmentation | No VLAN configuration currently documented; down the road this will change |

## 2. Main Network Devices

| Device | Role | LAN IP |
|---|---|---|
| `melchior` | ThinkCentre Proxmox host | `<PROXMOX_PRIMARY_IP>` |
| `balthasar` | HP ProBook Proxmox host; NUT server | `<PROXMOX_SECONDARY_IP>` |
| `docker-main` | Main Docker VM; hosting core services | `<DOCKER_MAIN_VM_IP>` |
| AdGuard Home | DNS filtering and DHCP; running on `docker-main` | `<DOCKER_MAIN_VM_IP>` |


## 3. DNS and DHCP

### AdGuard Home

AdGuard Home provides LAN DNS filtering and DHCP.

- DHCP pool: `<DHCP_RANGE>`
- DNS endpoint: `<DOCKER_MAIN_VM_IP`
- Router: Verizon Fios G3100
- DHCP was moved from the router to AdGuard Home.

Configured DNS blocklists include:

- HaGeZi Pro++
- Samsung Tracker
- AdGuard DNS
- Dandelion Sprout

### Local DNS

The `<YOUR_DOMAIN>` domain uses split DNS for internal services.

- Internal DNS is handled through AdGuard Home.
- Tailscale MagicDNS is enabled.
- Internal service names resolve to their LAN destinations when accessed through the configured DNS setup.

## 4. Remote Access

### Tailscale

Tailscale provides remote access to the homelab without requiring direct LAN connectivity.

| Device | Tailscale IP |
|---|---|
| `docker-main` | `<DOCKER_MAIN_TS_VM_IP>` |


- Tailscale MagicDNS enabled.
- `tailscale0` is trusted by the `docker-main` UFW configuration.
- Tailscale is used for remote administration and access to internal services.
- Tailscale provides private remote connectivity without exposing internal services through traditional public port forwarding.
- UDP port `41641` is used by Tailscale for connectivity and NAT traversal.
- Router UPnP mappings to internal UDP port `41641` have been observed on multiple LAN devices.
- Tailscale connectivity was verified using `tailscale netcheck`.

### Access Policy

- Internal services: LAN and Tailscale only.
- Nextcloud: Public access through Cloudflare Tunnel.
- Jellyfin: LAN and Tailscale only.
- No direct router port forwarding for Caddy HTTP/HTTPS.

### Router Port Forwarding

- Caddy's inbound TCP port forwarding rules for ports `80` and `443` were removed.
- Cloudflare Tunnel provides public Nextcloud access without inbound port forwarding.
- UPnP UDP mappings to port `41641` are present for multiple LAN devices and are believed to support Tailscale NAT traversal.
- Additional router loopback TCP mappings exist; their purposes have not yet been verified.

## 5. Reverse Proxy

Caddy runs on `docker-main` and provides HTTPS reverse proxy access to internal homelab services.

| Service | Internal Destination |
|---|---|
| Homepage | `<DOCKER_MAIN_VM_IP>:3002` |
| Immich | `<DOCKER_MAIN_VM_IP>:2283` |
| Message Crate | `<DOCKER_MAIN_VM_IP>:8080` |
| Vaultwarden | Internal Docker service |
| Jellyfin | `<DOCKER_MAIN_VM_IP>:8096` |
| Grafana | `<MONITORING_VM_IP>:3000` |

Caddy's Docker network:

- Network: `caddy_default`
- Caddy container IP: `172.21.0.2`
- Docker bridge gateway: `172.21.0.1`

Jellyfin uses Caddy's internal TLS certificate and is intended to remain accessible only from the LAN and Tailscale.

### Nextcloud Access

Nextcloud is not reverse-proxied through Caddy.

- Public hostname: `<NEXTCLOUD_HOSTNAME>`
- Access method: Cloudflare Tunnel
- Tunnel destination: `<DOCKER_MAIN_VM_IP>:8081`
- Cloudflare Tunnel runs as a container on `docker-main`.
- The tunnel establishes an outbound connection to Cloudflare, eliminating the need for an inbound router port forward.

Nextcloud is intentionally publicly accessible for family sharing.

## 6. Firewall

### docker-main — UFW

UFW is enabled on `docker-main`.

| Setting | Configuration |
|---|---|
| Default incoming policy | Deny |
| Default outgoing policy | Allow |
| Default routed policy | Deny |
| LAN access | Allow `192.168.1.0/24` |
| Tailscale access | Allow via `tailscale0` |
| Tailscale UDP | Allow port `41641` |
| DHCP | Allow UDP port `67` |

### Docker Firewall

- Docker publishes several application ports directly on the host.
- Docker-specific firewall rules are used to restrict selected services.
- Splunk management port `8089/TCP` is restricted to an authorized LAN source.
- Docker-published ports require separate firewall verification because they may bypass normal UFW rules.

## 7. Monitoring and Infrastructure Networking

| Service | Host | Port |
|---|---|---|
| NUT UPS server | `balthasar` (`<SECONDARY_PROXMOX_IP>`) | `3493/TCP` |
| NUT UPS client | `melchior` | Connects to `balthasar:3493` |
| Splunk Web | `docker-main` | `8000/TCP` |
| Splunk management API | `docker-main` | `8089/TCP` |
| Splunk Universal Forwarder | `docker-main` | `9997/TCP` |

Splunk management access is restricted through firewall rules.

## 8. Wi-Fi Configuration

### Verizon Fios G3100

The Verizon Fios G3100 provides the homelab's wireless network.

| Setting | Configuration |
|---|---|
| Primary SSID | `<PRIMARY_SSID>` |
| Security | WPA2 |
| 2.4 GHz | Enabled |
| 5 GHz 1 | Enabled |
| 5 GHz 2 | Enabled (verify) |
| Guest SSID | `<GUEST_SSID>` |
| Guest network | Disabled |
| Group Key | Enabled |
| Wi-Fi QoS (WMM) | Enabled |
| WMM Power Save | Enabled |

Wi-Fi passwords and router administrative credentials are intentionally excluded from this documentation.

## 9. Items to Verify

- [ ] Verify router port-forwarding rules.
- [ ] Document static DHCP reservations.
- [ ] Add Tailscale devices to the table

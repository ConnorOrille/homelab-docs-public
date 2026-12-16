# Network Inventory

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

## 5. Reverse Proxy

Caddy runs on `docker-main` and provides HTTPS reverse proxy access to homelab services.

| Service | Internal Destination |
|---|---|
| Homepage | `DOCKER_MAIN_VM_IP:3002` |
| Immich | `DOCKER_MAIN_VM_IP:2283` |
| Nextcloud | `DOCKER_MAIN_VM_IP:8081` |
| Message Crate | `DOCKER_MAIN_VM_IP:8080` |
| Vaultwarden | Internal Docker service |
| Jellyfin | `DOCKER_MAIN_VM_IP:8096` |
| Grafana | `MONITORING_VM_IP:3000` |

Caddy's Docker network:

- Network: `caddy_default`
- Caddy container IP: `172.21.0.2`
- Docker bridge gateway: `172.21.0.1`

Jellyfin is intended to remain accessible only from the home network and Tailscale, not publicly exposed.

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

Additional Docker firewall rules restrict access to selected services, including Splunk's management interface.

## 7. Monitoring and Infrastructure Networking

| Service | Host | Port |
|---|---|---|
| NUT UPS server | `balthasar` (`<SECONDARY_PROXMOX_IP>`) | `3493/TCP` |
| NUT UPS client | `melchior` | Connects from `<SECONDARY_PROXMOX_IP>`to `<PRIMARY_PROXMOX_IP>` |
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
- [ ] Document whether any VLANs or isolated networks exist.
- [ ] Document static DHCP reservations and other infrastructure IP assignments.
- [ ] Verify which services are accessible from outside the LAN.
- [ ] Add Tailscale devices to the table

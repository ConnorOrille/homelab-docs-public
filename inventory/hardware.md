# Hardware Inventory

> Last reviewed: December 14, 2026  
> Status: Initial inventory — pending physical verification

## 1. Overview

This document tracks the physical hardware supporting the homelab, including compute hosts, storage devices, networking equipment, and power protection.

The infrastructure primarily uses a Lenovo ThinkCentre running Proxmox, with additional hardware repurposed for dedicated virtual machines and services.

## 2. Compute Hardware

### 2.1 Proxmox Host — melchior

| Property | Specification |
|---|---|
| Hostname | `melchior` |
| Manufacturer | Lenovo |
| Model | ThinkCentre M920q |
| CPU | Intel Core i5-8500T |
| CPU Cores | 6 |
| Memory | 8 GB DDR4 |
| Primary Storage | 256 GB NVMe |
| Hypervisor | Proxmox VE 9.3.0 |
| Management IP | `<PROXMOX_HOST_IP` |
| Primary Role | Virtualization host |

**Purpose**

Runs the Proxmox virtualization platform and hosts the homelab's virtual machines.

**Virtual Machines**

- VM 100: `docker-main` (`<DOCKER_VM_IP>`)

**LXC Containers**

- PCT 200: `monitoring` (`<MONITOR_VM_IP>`)

**Hardware Notes**

- One Samsung DDR4 SODIMM (M471A1K43CB1-CTD) was removed after stability problems.
- The machine subsequently booted successfully with one memory module.
- Memory configuration and stability should be reverified.

**Connected External Drives**

| Manufacturer | Model | Capacity | Interface | Filesystem | Label / UUID | Mount Point | Role | Health / Notes |
|---|---|---:|---|---|---|---|---|---|
| Western Digital | My Passport (WD10SDZW) | 1 TB | USB | ext4 | `passport1tb` / `<PASSPORT_UUID>` | `/mnt/storage/passport` | Immich media storage | SMART overall-health assessment: PASSED; previously experienced I/O errors; health verification pending |
| Micron | Micron 1300 SATA 1024GB | 1 TB | USB | ext4 | `<MICRON_UUID>` | `/mnt/storage/micron` | Additional storage / media | SMART overall-health assessment: PASSED; previously experienced USB resets and I/O errors. |

### 2.2 Proxmox Host - balthasar

| Property | Specification |
|---|---|
| Hostname | `balthasar` |
| Manufacturer | HP |
| Model | ProBook 450 G6 |
| CPU | Intel Core i5-8265U |
| CPU Cores | 4 |
| Memory | 16 GB DDR4 |
| Swap | 4 GiB |
| GPU | Intel UHD Graphics 620 |
| Virtualization | Proxmox VE 9.3.0 |
| IP Address | `<PROXMOX_SECOND_IP>` |
| Primary Role | Local AI inference and n8n workflow |

**Purpose**

Runs Ollama, Open WebUI, and SearXNG. Also provides NFS shared media storage to the Docker host. (/mnt/storage/jellyfin/)

**Virtual Machines**

- VM 200: `ollama` (`OLLAMA_HOST_IP`)

**LXC Containers**

- PCT 100: `uptime-kuma` (`<KUMA_HOST_IP>`)

**Hardware Notes**

- CPU configured as `host`.
- Intel UHD 620 graphics available through the underlying hardware.

**Connected External Drives**

| Manufacturer | Model | Capacity | Interface | Filesystem | Label / UUID | Mount Point | Role | Health / Notes |
|---|---|---:|---|---|---|---|---|---|
| Samsung | Exact model pending | 1 TB | USB | Pending | `samsung1tb` / `<SAMSUNG_UUID>` | `/mnt/storage/samsung` | Nextcloud storage | Shared with docker-main through NFS; health verification pending |



## 3. Networking Hardware

### 3.1 Router and Network Gateway

| Property | Specification |
|---|---|
| Manufacturer | Verizon |
| Model | Fios G3100 |
| Device Type | Wireless router / gateway |
| LAN IP | `<ROUTER_IP>` |
| Primary Role | Internet gateway, routing, and wireless networking |
| DHCP | AdGuard Home handles DHCP `<DOCKER_HOST_IP>`|
| DNS | AdGuard Home |
| Firmware Version | 3.8.0.2 |
| Hardware Revision | 1104 |

**Purpose**

Provides internet connectivity, LAN routing, and wireless networking for the homelab.

**Network Notes**

- AdGuard Home handles DNS filtering and DHCP.
- Both Proxmox hosts connect directly to the router using Ethernet.
- No dedicated network switch is currently installed.
- Each server has its own physical Ethernet connection to the router.


## 4. Power Protection

### 4.1 UPS

| Property | Specification |
|---|---|
| Manufacturer | APC |
| Model | 1500M |
| Device Type | UPS / battery backup |
| Capacity | Pending exact model verification |
| Firmware Version | Pending verification |
| Battery Condition | Pending verification |
| Connected Equipment | Homelab equipment (exact connections pending) |


### 4.1 Uninterruptible Power Supply (UPS)

| Property | Specification |
|---|---|
| Manufacturer | APC |
| Model | Back-UPS Pro BX1500M |
| Device Type | Line-interactive UPS / battery backup |
| Capacity | 1500 VA / 900 W |
| Firmware Version | 947.d13 .D |
| USB Firmware | d13 |
| Battery Charge Threshold | 10% |
| Low Runtime Threshold | 120 seconds |
| Battery Condition | Pending battery health verification |
| Purchase Date | Pending |
| Date Placed Into Service | Pending |
| Battery Replacement Date | Pending |
| Connected Equipment | balthasar and melchior (battery-backed outlets) |
| UPS Monitoring | Network UPS Tools (NUT) |
| Primary Monitoring Host | balthasar (`<PROXMOX_SECONDARY_IP>`) |
| Secondary Monitoring Host | melchior (`<PROXMOX_PRIMARY_IP>`) |

**Purpose**

Provides battery backup and surge protection for homelab equipment during power interruptions.

**Hardware Notes**

- Previous power-protection configuration was associated with approximately 20-minute system crashes.
- The cause was not conclusively established.
- Current power connections and UPS operation should be physically verified.
- Battery runtime and condition have not yet been tested.
- 
### 4.2 Power Management and Shutdown

The APC UPS is monitored through USB by Network UPS Tools (NUT), running on balthasar. Melchior connects to balthasar over the local network as a secondary NUT client.

The system is configured for coordinated shutdown during an extended power outage.

**Shutdown sequence:**

1. NUT monitors UPS power and battery conditions.
2. When the UPS reports a critical low-battery condition (`LB`), melchior initiates shutdown first.
3. Balthasar waits for the secondary monitoring host to disconnect before initiating its own shutdown.
4. Proxmox gracefully shuts down running virtual machines and containers before powering off the host.

**Shutdown configuration:**

| Property | Configuration |
|---|---|
| Primary NUT Host | balthasar |
| Secondary NUT Host | melchior |
| Primary Synchronization Timeout (`HOSTSYNC`) | 180 seconds |
| Secondary Synchronization Timeout (`HOSTSYNC`) | 15 seconds |
| Shutdown Command | `/sbin/shutdown -h +0` |
| UPS Monitoring Protocol | NUT over TCP port 3493 |

### 4.3 Validation Status

| Component | Status |
|---|---|
| UPS USB communication | Verified |
| NUT driver and server | Verified |
| Primary UPS monitoring | Verified |
| Secondary UPS monitoring | Verified |
| Primary/secondary authentication | Verified |
| Low-battery thresholds reported by UPS | Verified |
| Coordinated shutdown sequence | Configured; testing pending |
| Graceful VM and container shutdown | Configured; testing pending |
| Automatic recovery after power restoration | Configured; testing pending |
| Battery health and runtime under load | Testing pending |

### 4.4 Maintenance Notes

- Record the UPS purchase date and date placed into service.
- Track battery replacement dates.
- Periodically inspect UPS battery health and estimated runtime.
- Perform controlled shutdown tests to verify NUT coordination.
- Verify that Proxmox guests shut down cleanly.
- Confirm automatic startup after power restoration.

## 5. Outstanding Verification

The following information still needs to be collected:

- [ ] Exact ThinkCentre memory configuration and module count.
- [ ] Proxmox host disk model and health.
- [ ] HP ProBook physical RAM and disk specifications.
- [ ] Whether `balthasar` is a VM, LXC, or separate physical host.
- [ ] Exact storage drive models, serial-independent identifiers, filesystems, and SMART health.
- [ ] Router and UPS firmware/model details.
- [ ] Switches, access points, and other network equipment.
- [ ] Physical connections between storage, compute hosts, and networking equipment.

## 7. Maintenance Notes

- Check storage health periodically.
- Verify backup drives can be mounted and read.
- Monitor Proxmox hardware temperatures and system logs.
- Review memory stability after hardware changes.
- Record hardware replacements and upgrades in this document.

---

**Document owner:** Homelab infrastructure  
**Document type:** Hardware inventory  
**Update policy:** Update whenever physical hardware is added, removed, replaced, or upgraded.

# Proxmox Virtualization Infrastructure

## Overview

Proxmox Virtual Environment (PVE) provides the virtualization layer for the homelab. It manages virtual machines, compute resource allocation, virtual networking, and virtual disk provisioning.

The environment uses Proxmox to isolate workloads into dedicated virtual machines while allowing them to share underlying physical resources.

### Primary Responsibilities

- Virtual machine provisioning and management
- CPU and memory resource allocation
- Virtual disk provisioning and management
- Virtual networking and bridge configuration
- Guest operating system management
- Workload isolation and resource management

---

## 1. Virtualization Configuration

Proxmox provides a centralized management interface for configuring and administering virtual machines.

Virtual machines are provisioned with dedicated virtual hardware, including:

- Virtual CPUs
- Allocated memory
- Virtual disks
- Virtual network interfaces
- Boot and device configurations

Resource allocations are determined by workload requirements and available host capacity.

For physical host specifications and virtual machine assignments, refer to:

- `inventory/hardware.md`
- `inventory/virtual-machines.md`

---

## 2. Virtual Machine Management

Virtual machines are managed through the Proxmox web interface or command-line utilities.

### VM Lifecycle Management

Common administrative operations include:

- Creating and configuring virtual machines
- Starting and stopping guests
- Modifying CPU and memory allocations
- Attaching and managing virtual disks
- Configuring virtual network interfaces
- Monitoring resource utilization
- Managing guest operating system settings

### Resource Allocation

Virtual machine resources are allocated according to workload requirements.

Resource management considerations include:

- Avoiding excessive resource allocation.
- Maintaining sufficient resources for hypervisor operations.
- Monitoring CPU and memory utilization.
- Reviewing allocations as workloads change.
- Separating resource-intensive workloads where appropriate.

---

## 3. Virtual Disk and Storage Management

Proxmox manages virtual disks and provides storage backends for virtual machine workloads.

### Storage Backends

| Storage Type | Purpose |
|---|---|
| Directory storage | ISO images, templates, backups, and other supported content |
| LVM-thin | Thin-provisioned virtual machine disks |

Virtual disks are provisioned through the Proxmox storage system and assigned to individual guests.

Additional physical storage and network-mounted filesystems are made available to workloads through the appropriate storage configuration.

Refer to `infrastructure/storage.md` for filesystem configuration, mounts, storage access, and integration.

---

## 4. Virtual Networking

Proxmox provides virtual networking through Linux network bridges and virtual network interfaces.

Virtual machines connect to the network through their assigned virtual interfaces, which are attached to configured bridges.

### Networking Responsibilities

- Connecting virtual machines to the physical network.
- Managing virtual network interfaces.
- Configuring Linux bridges.
- Providing network connectivity between guests and external systems.
- Supporting communication between virtualized workloads.

Firewall policies, DNS, DHCP, reverse proxy configuration, and remote access are documented in `infrastructure/networking.md`.

---

## 5. Management and Administration

Proxmox provides a web-based management interface and command-line utilities for administering the virtualization environment.

### Common Administrative Commands

Check Proxmox version:

```bash
pveversion -v
```

List virtual machines:

```bash
qm list
```

View virtual machine configuration:

```bash
qm config <VMID>
```

Check virtual machine status:

```bash
qm status <VMID>
```

List configured storage:

```bash
pvesm status
```

View host resource utilization:

```bash
pvesh get /nodes/$(hostname)/status
```

View host network configuration:

```bash
cat /etc/network/interfaces
```

### Administrative Interface

The Proxmox web interface is used for:

- Virtual machine configuration and lifecycle management.
- Storage administration.
- Resource monitoring.
- Network configuration.
- Accessing guest consoles.
- Reviewing host and guest status.

---

## 6. Operational Considerations

Proxmox is a foundational component of the homelab. Its availability directly affects the virtual machines and services running on it.

Important considerations include:

- Monitor host CPU, memory, and storage utilization.
- Monitor physical storage health.
- Maintain sufficient resources for hypervisor operations.
- Review virtual machine resource allocations as workloads grow.
- Ensure guests shut down cleanly during planned maintenance.
- Maintain backups of virtual machines and critical configurations.
- Document changes to virtualization settings.

For ongoing maintenance and recovery procedures, refer to:

- `operations/maintenance.md`
- `operations/backups.md`
- `operations/disaster-recovery.md`
- `operations/troubleshooting.md`

---

## 7. Related Documentation

| Document | Purpose |
|---|---|
| `inventory/hardware.md` | Physical hardware inventory |
| `inventory/virtual-machines.md` | Virtual machine inventory |
| `architecture/compute.md` | Compute architecture |
| `architecture/overview.md` | Overall homelab architecture |
| `infrastructure/docker.md` | Container infrastructure |
| `infrastructure/networking.md` | Network implementation |
| `infrastructure/storage.md` | Storage implementation |

---

*Last reviewed: December 2026*

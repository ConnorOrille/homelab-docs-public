# Storage Infrastructure

## 1. Overview

This document describes the implementation and configuration of persistent storage across the homelab's virtual machines and Docker environment.

It covers:

- Local filesystem configuration and persistent mounts.
- Proxmox virtual disks as presented to guest systems.
- NFS exports and client-side mounts.
- Storage availability and boot behavior.
- Docker bind mounts and persistent application data.
- Filesystem ownership and access considerations.
- Operational dependencies between storage and services.

Hardware specifications, storage capacity planning, and the overall storage design are documented separately in the inventory and architecture documentation.

## 2. Storage Infrastructure Overview

Storage is implemented across two primary virtual machines:

| System | Storage responsibility |
|---|---|
| `ollama` | Hosts additional physical storage presented to the VM and exports selected filesystems over NFS. |
| `docker-main` | Mounts remote NFS storage and directly attached filesystems for Docker services and media. |

The storage arrangement uses two methods:

1. **Direct filesystem mounts:** Drives attached to a VM are formatted with ext4 and mounted using UUID-based entries in `/etc/fstab`.
2. **Network filesystem mounts:** Storage hosted by `ollama` is exported over NFSv4 and mounted by `docker-main`.

Docker services consume storage through host directory bind mounts and application-specific persistent volumes.

## 3. Filesystem Configuration

### 3.1 Filesystem standard

The primary persistent filesystems use ext4.

Ext4 is used for:
- Guest operating system root filesystems.
- Additional storage devices.
- Locally mounted media and application storage.

The NFS shares use NFSv4.2 between the storage host and Docker host.

### 3.2 UUID-based mounting

Persistent local storage is configured using filesystem UUIDs rather than relying exclusively on device names such as `/dev/sdb1`.

This avoids depending on device enumeration order when the VM boots.

The relevant `/etc/fstab` entries use the following structure:

```fstab
UUID=<filesystem-uuid> /mnt/storage/<mount-name> ext4 defaults,nofail,x-systemd.device-timeout=10 0 2
```

The mount options provide the following behavior:

| Option | Purpose |
|---|---|
| `defaults` | Uses standard filesystem mount options. |
| `nofail` | Allows boot to continue if the storage device is unavailable. |
| `x-systemd.device-timeout=10` | Limits the time systemd waits for the device. |
| `0` | Disables the legacy dump utility backup flag. |
| `2` | Schedules filesystem checks after the root filesystem. |

## 4. ollama Storage Configuration

### 4.1 Local storage mounts

The `ollama` VM has two additional ext4 filesystems mounted under `/mnt/storage`.

| Mount point | Device | Filesystem | Label |
|---|---|---|---|
| `/mnt/storage/samsung` | `/dev/sdb1` | ext4 | `samsung1tb` |
| `/mnt/storage/jellyfin` | `/dev/sdc` | ext4 | `jellyfin-media` |

Both filesystems are mounted using UUIDs.

Their persistent configuration is:

```fstab
UUID=b060c9bc-daad-4436-86b1-f427c960ffa6 /mnt/storage/samsung ext4 defaults,nofail,x-systemd.device-timeout=10 0 2
UUID=48c46f8b-3f8a-4dd6-b5b4-452b30d4b500 /mnt/storage/jellyfin ext4 defaults,nofail,x-systemd.device-timeout=10 0 2
```

The `nofail` option allows the VM to complete booting if either additional storage device is unavailable.

### 4.2 NFS server configuration

The `ollama` VM acts as the NFS server for selected storage directories.

The NFS exports are configured in:

```text
/etc/exports
```

Current configuration:

```exports
/mnt/storage/samsung 192.168.1.209(rw,sync,no_subtree_check)
/mnt/storage/jellyfin 192.168.1.209(rw,sync,no_subtree_check)
```

Both exports are restricted to the Docker host.

| Exported directory | Authorized client | Access |
|---|---|---|
| `/mnt/storage/samsung` | `docker-main` | Read/write |
| `/mnt/storage/jellyfin` | `docker-main` | Read/write |

The effective export configuration additionally reports:

- `root_squash`
- `no_all_squash`
- `sec=sys`
- `secure`
- `sync`
- `no_subtree_check`

### 4.3 NFS security and permissions

The NFS configuration uses several important access controls.

**Client restriction**

The exports specify the Docker host as the authorized client rather than allowing access from every machine on the network.

**Root squashing**

`root_squash` maps requests from remote root to an unprivileged identity on the NFS server. This prevents remote root from automatically receiving root privileges on the exported filesystem.

**UNIX authentication**

The exports use `sec=sys`, which relies on UNIX user and group identifiers for access decisions.

This means UID/GID consistency and filesystem permissions remain important when accessing shared directories.

NFS traffic using `sec=sys` is not cryptographically authenticated or encrypted by the export configuration itself. Network-level access restrictions are therefore part of the security boundary.

**Synchronous writes**

The `sync` option makes the NFS server commit changes to stable storage before replying to write requests.

## 5. docker-main Storage Configuration

### 5.1 Local filesystem mounts

The `docker-main` VM directly mounts two additional ext4 filesystems.

| Mount point | Device | Filesystem | Label |
|---|---|---|---|
| `/mnt/storage/passport` | `/dev/sdc1` | ext4 | `passport1tb` |
| `/mnt/storage/micron` | `/dev/sdb1` | ext4 | `micron` |

Both filesystems use UUID-based persistent mounts.

Current `/etc/fstab` entries:

```fstab
UUID=2ded109a-efd7-49fd-b4cd-4dbcd7583600 /mnt/storage/passport ext4 defaults,nofail,x-systemd.device-timeout=10 0 2
UUID=72de3308-ced1-4c6b-a7a7-3ef9b1f09b66 /mnt/storage/micron ext4 defaults,nofail,x-systemd.device-timeout=10 0 2
```

These entries use the same boot-tolerant mounting strategy as the additional storage on `ollama`.

### 5.2 NFS client configuration

The Docker host mounts both NFS exports from `ollama`.

The mounts are configured in `/etc/fstab`:

```fstab
192.168.1.6:/mnt/storage/samsung /mnt/storage/samsung nfs4 rw,hard,_netdev,nofail,noatime,x-systemd.automount,x-systemd.mount-timeout=30 0 0

192.168.1.6:/mnt/storage/jellyfin /mnt/storage/jellyfin nfs4 rw,hard,_netdev,nofail,noatime,x-systemd.automount,x-systemd.mount-timeout=30 0 0
```

| Mount point | Remote export | Protocol |
|---|---|---|
| `/mnt/storage/samsung` | `ollama:/mnt/storage/samsung` | NFSv4.2 |
| `/mnt/storage/jellyfin` | `ollama:/mnt/storage/jellyfin` | NFSv4.2 |

The active mount configuration confirms NFSv4.2 with read/write access.

### 5.3 NFS mount options

| Option | Purpose |
|---|---|
| `rw` | Mounts the remote filesystem read/write. |
| `hard` | Retries NFS requests if the server becomes unavailable instead of returning an immediate I/O error. |
| `_netdev` | Identifies the mount as network-dependent. |
| `nofail` | Prevents an unavailable NFS share from blocking normal boot completion. |
| `noatime` | Avoids updating access timestamps on reads. |
| `x-systemd.automount` | Uses systemd automounting to activate the mount when accessed. |
| `x-systemd.mount-timeout=30` | Sets a timeout for the mount operation. |

The active mounts negotiate NFSv4.2 and use the kernel's NFS client.

### 5.4 NFS availability considerations

Because the NFS shares depend on `ollama`, the Docker host depends on the storage VM being available when those shares are accessed.

The configuration uses systemd automounting to avoid requiring the NFS shares to be mounted immediately during every boot.

The `hard` mount option prioritizes reliable filesystem operations. If the NFS server becomes unavailable, processes accessing the affected filesystem may wait for the server to return.

Services that depend on these mounts should therefore be checked after a storage host outage or restart.

## 6. Docker Storage Integration

### 6.1 Persistent application storage

Docker services use persistent host directories and named or bind-mounted volumes to retain application data outside their container filesystems.

This ensures application configuration, databases, media, and other persistent data can survive container recreation or image updates.

Common persistent storage categories include:

| Category | Examples |
|---|---|
| Application configuration | Compose service configuration and application settings |
| Database storage | PostgreSQL data directories |
| Media storage | Movies, television, music, and photos |
| Application data | Nextcloud files, Vaultwarden data, Message Crate data |
| Model and cache storage | Immich model cache and other application caches |
| Monitoring data | Splunk persistent data |

### 6.2 Media and download storage

The media stack uses the shared Jellyfin filesystem mounted on `docker-main`.

Docker services consume host directories under the shared storage mount.

The media workflow includes:

- qBittorrent downloads.
- Sonarr and Radarr media imports.
- Jellyfin media libraries.
- Related media management and subtitle services.

The media applications use shared host paths so downloaded and imported media can be accessed by the relevant services without maintaining separate copies.

qBittorrent has read/write access to its download and media directories as required by the existing download and import workflow.

### 6.3 Immich storage

Immich uses persistent host storage for photo and video media.

Its storage configuration includes:

- Primary Immich media storage under `/mnt/storage/passport/immich_media`.
- Additional mounted archival storage directories.
- PostgreSQL persistent database storage.
- Model cache storage.

The Immich media directory is bind-mounted into the application container so media persists independently of the container lifecycle.

### 6.4 Nextcloud storage

Nextcloud uses persistent application and database storage.

Its configuration includes:

- Persistent Nextcloud application data.
- User file storage on the Samsung-backed storage.
- PostgreSQL persistent database storage.
- Redis persistent storage.

The Nextcloud data directory is backed by the storage shared from `ollama` and mounted on `docker-main`.

### 6.5 Other persistent application data

Other services also use persistent Docker storage, including:

- Vaultwarden.
- Message Crate.
- Splunk.
- Jellyfin.
- Sonarr, Radarr, Prowlarr, Bazarr, and qBittorrent.
- Seerr and Maintainerr.
- Homepage.
- AdGuard Home.
- Caddy.

Each service maintains its own application configuration and persistent data rather than relying on the container's writable layer.

Exact Compose volume mappings remain documented alongside the individual service configurations.

## 7. Permissions and Ownership

Storage permissions are managed through normal Linux filesystem ownership and permissions, with NFS UID/GID mapping applying to shared directories.

The Jellyfin media directories use UID/GID `1000:1000`.

Important considerations:

- NFS clients use numeric UID/GID identities.
- `root_squash` affects remote root access.
- Docker container users must have the necessary permissions on their mounted host directories.
- Read/write access should be limited to services that require it.
- Application-specific data should remain separated wherever practical.

Docker bind mounts do not automatically isolate access to the underlying host directory. A container with a read/write mount can modify the mounted data within the permissions available to it.

## 8. Storage Dependencies

The storage implementation introduces several operational dependencies.

| Dependency | Impact if unavailable |
|---|---|
| `ollama` VM | NFS-backed Samsung and Jellyfin storage becomes unavailable. |
| Jellyfin NFS export | Media services depending on the shared media filesystem may fail or stall. |
| Samsung NFS export | Services using the Samsung-backed storage may lose access to their data. |
| Passport filesystem | Immich's primary media storage becomes unavailable. |
| Micron filesystem | Applications depending on its mounted directories lose access. |
| Docker persistent volumes | Application configuration and persistent state may become unavailable. |

Storage-dependent Docker services should not be assumed healthy simply because their containers are running. Their required host mounts must also be present.

## 9. Storage Verification and Troubleshooting

The following commands are useful when investigating storage problems.

### 9.1 Inspect block devices and filesystems

```bash
lsblk -f
```

Displays filesystem types, labels, UUIDs, and mount points.

### 9.2 Inspect active mounts

```bash
findmnt
```

Displays mounted filesystems and their active mount options.

To focus on persistent storage:

```bash
findmnt -t ext4,nfs,nfs4
```

### 9.3 Check filesystem capacity

```bash
df -hT
```

Displays filesystem capacity, utilization, and filesystem types.

### 9.4 Inspect persistent mount configuration

```bash
cat /etc/fstab
```

Displays the configured local and network filesystem mounts.

### 9.5 Verify NFS exports

Run on `ollama`:

```bash
sudo exportfs -v
sudo cat /etc/exports
```

### 9.6 Verify NFS mounts

Run on `docker-main`:

```bash
findmnt -t nfs,nfs4
```

### 9.7 Check systemd mount units

```bash
systemctl list-units --type=mount
systemctl list-units --type=automount
```

### 9.8 Inspect mount-related errors

```bash
journalctl -b | grep -Ei 'mount|nfs|storage'
```

For a specific mount:

```bash
systemctl status mnt-storage-jellyfin.mount
```

The exact systemd unit name should be checked if the mount is managed through an automount unit.

## 10. Operational Considerations

The following practices are important for maintaining storage reliability.

**Verify mounts before starting dependent services**

Services that rely on NFS or removable storage should not write into an empty underlying mount directory if the actual filesystem is unavailable.

A missing mount can otherwise result in data being written to the VM's root filesystem.

**Monitor filesystem utilization**

Monitor disk utilization on both storage VMs and the filesystems exposed to Docker.

A full filesystem can affect databases, media imports, uploads, and application availability.

**Verify NFS availability after reboots**

After restarting either VM, verify that the NFS exports and client mounts are available before assuming dependent services are operational.

**Preserve filesystem UUIDs**

Persistent mounts depend on the configured UUIDs. Reformatting a filesystem changes its UUID and requires updating `/etc/fstab`.

**Protect NFS access**

The NFS exports are restricted to the designated Docker host. Changes to the NFS server, client address, firewall, or export configuration should preserve this restriction.

**Avoid unverified mount changes**

Changes to `/etc/fstab` should be validated before rebooting. Incorrect entries can cause mount failures or unexpected boot behavior.

## 11. Related Documentation

- [Hardware Inventory](../../inventory/hardware.md) — Physical storage devices and hardware specifications.
- [Storage Architecture](../../architecture/storage.md) — Storage design, responsibilities, and data organization.
- [Proxmox Infrastructure](../proxmox.md) — Virtualization and VM storage configuration.
- [Docker Infrastructure](../docker.md) — Docker deployment and persistent service configuration.
- [Networking](../networking/networking.md) — Network connectivity between storage hosts.
- [Network Security](../networking/network-security.md) — Network access controls and NFS security boundaries.

---

*This document describes the observed storage implementation. Mount options, exports, and service dependencies should be re-verified when the underlying infrastructure changes.*

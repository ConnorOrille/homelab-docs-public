# Homelab Troubleshooting Runbook

## 1. Purpose

This document is the primary troubleshooting reference for the homelab. It provides diagnostic procedures, common failure scenarios, commands, and recovery guidance for the infrastructure running across the two Proxmox hosts, their virtual machines and containers, Docker services, storage devices, networking, and monitoring systems.

The goal is to provide a consistent approach to diagnosing problems without introducing additional failures or risking important data.

This runbook is based on the actual homelab architecture and recurring issues encountered during operation. It covers both general troubleshooting procedures and system-specific problems.

The environment includes:

- **Melchior:** Primary Proxmox host running the main Docker services and monitoring infrastructure.
- **Balthasar:** Secondary Proxmox host running Ollama, Open WebUI, n8n, SearXNG, and Uptime Kuma.
- **Docker Compose:** Application deployment and service management.
- **Storage:** Internal disks, external USB storage, and network-mounted storage.
- **Networking:** LAN connectivity, Tailscale, AdGuard Home, UFW, Docker networking, Caddy, and Cloudflare Tunnel.
- **Applications:** Nextcloud, Immich, PostgreSQL, Redis, Jellyfin, Vaultwarden, Splunk, and the media automation stack.
- **Monitoring:** Prometheus, Grafana, Node Exporter, and Uptime Kuma.
- **Power management:** APC UPS and Network UPS Tools (NUT).

This document is intended to be used alongside the infrastructure, architecture, inventory, backup, maintenance, and rebuild documentation.

---

## 2. Troubleshooting Philosophy

Troubleshooting should be systematic and evidence-driven.

The primary rule is:

**Diagnose first, change second.**

A service being unavailable does not necessarily mean the application itself is broken. The underlying problem could be a failed physical disk, missing mount, unavailable database, Docker networking issue, firewall rule, DNS failure, or an upstream dependency.

Before making changes:

1. Identify the affected service or system.
2. Determine when the problem started.
3. Establish whether the problem affects one service, one guest, one host, or the entire environment.
4. Check the status of the affected system and its dependencies.
5. Inspect logs for the first relevant error.
6. Identify the likely cause before changing configuration.
7. Protect important data before performing potentially destructive operations.
8. Make one controlled change at a time.
9. Verify the result.
10. Record the cause and resolution.

### 2.1 Troubleshooting priorities

Troubleshooting should prioritize the following:

1. **Data integrity:** Avoid actions that could destroy files, databases, or persistent application data.
2. **System availability:** Restore essential infrastructure and services.
3. **Root cause:** Identify and address the underlying problem rather than repeatedly restarting services.
4. **Security:** Preserve intended firewall rules and access restrictions.
5. **Documentation:** Record significant incidents and preventive actions.

### 2.2 Establish the affected layer

Use the following hierarchy to identify where a failure originates.

| Layer | Examples |
|---|---|
| Physical hardware | RAM, power, USB devices, disks, UPS |
| Proxmox host | Boot failures, storage pools, network bridges, host services |
| Virtual machine / LXC | Guest operating system, virtual disk, guest networking |
| Operating system | Filesystems, systemd services, memory, CPU, package management |
| Docker | Docker daemon, Compose configuration, containers, volumes, networks |
| Storage | Mounts, NFS, USB, filesystem errors, capacity |
| Networking | DNS, routing, firewall, Tailscale, Cloudflare Tunnel |
| Application dependencies | PostgreSQL, Redis, internal APIs |
| Application | Nextcloud, Immich, Jellyfin, and other services |

Start as low in the hierarchy as the symptoms indicate. An application error caused by a missing storage mount should not be treated as an application problem.

---

## 3. Initial Diagnostic Procedure

When a problem is first reported, collect basic information before attempting recovery.

### 3.1 Identify the scope

Determine:

- Which host is affected?
- Which VM or LXC is involved?
- Which application or service is unavailable?
- Is the problem limited to one device or affecting multiple devices?
- Does direct local access work?
- Does access through the normal hostname work?
- Did the issue begin after a reboot, update, configuration change, or power event?

A useful distinction is whether the service is actually down or whether only its normal access path is broken.

For example:

- A container may be healthy while Caddy cannot reach it.
- A service may work on the LAN but fail over Tailscale.
- A hostname may fail because of DNS even though the application is operating normally.
- A monitoring dashboard may be accessible while its metrics are stale.

### 3.2 Check the affected system

Run commands on the appropriate host or guest.

**On a Proxmox host:**

```bash
# System uptime and load
uptime

# Memory
free -h

# Filesystem capacity
df -h

# VM status
qm list

# LXC status
pct list

# Proxmox storage status
pvesm status

# Failed system services
systemctl --failed

# Errors from the current boot
journalctl -p err -b
```

**Inside an Ubuntu or Debian guest:**

```bash
# System load
uptime

# Memory usage
free -h

# Filesystem capacity
df -hT

# Block devices
lsblk -f

# Mounted filesystems
findmnt

# Failed system services
systemctl --failed

# Recent system errors
journalctl -p err -b
```

**Inside a Docker guest:**

```bash
# Running and stopped containers
docker ps -a

# Resource consumption
docker stats --no-stream

# Compose projects
docker compose ls

# Docker networks
docker network ls

# Docker disk usage
docker system df
```

### 3.3 Inspect logs

Logs are often more useful than the current service status.

```bash
# Recent system logs
journalctl -n 100 --no-pager

# Errors from the current boot
journalctl -p err -b

# Logs for a systemd service
journalctl -u SERVICE_NAME -n 100 --no-pager

# Docker container logs
docker logs --tail=100 CONTAINER_NAME

# Docker Compose service logs
docker compose logs --tail=100 SERVICE_NAME
```

Look for:

- The first error rather than only the final failure.
- Repeated restart attempts.
- Database connection failures.
- Missing files or directories.
- Permission errors.
- Disk or filesystem errors.
- DNS resolution failures.
- Connection timeouts.
- Out-of-memory events.

When possible, correlate timestamps across the host, guest, container, and application.

---

## 4. Proxmox Troubleshooting

Proxmox is the foundation of the environment. Problems at the host level can affect every service running on that host.

### 4.1 VM or LXC will not start

**Symptoms:**

- VM remains stopped after attempting to start.
- LXC fails to start.
- Proxmox reports a storage or configuration error.
- Guest startup fails after a host reboot.

**Step 1: Confirm the correct Proxmox node.**

VM and LXC configurations are associated with their respective Proxmox nodes.

```bash
hostname
pvecm status
```

Do not assume a VM exists on the host currently being accessed.

**Step 2: Check the guest state.**

```bash
qm list
pct list
```

**Step 3: Inspect its configuration.**

For a VM:

```bash
qm config VMID
```

For an LXC:

```bash
pct config CTID
```

Confirm:

- Virtual disks are attached.
- Storage references exist.
- Network devices are configured.
- Boot order is reasonable.
- Required passthrough devices are available.
- The guest has not been configured against unavailable storage.

**Step 4: Check Proxmox storage.**

```bash
pvesm status
lsblk -f
df -h
```

If the VM disk resides on `local-lvm`, confirm that the thin pool is available and has sufficient capacity.

**Step 5: Inspect task and system logs.**

```bash
journalctl -p err -b
```

Review the failed task in the Proxmox web interface for its full error output.

**Common causes:**

- VM or LXC configuration references unavailable storage.
- Thin pool is full or nearly full.
- A required passthrough device is missing.
- The VM configuration is being inspected on the wrong node.
- Guest startup depends on a resource that is not ready.
- A previous shutdown or storage problem left the guest in an unexpected state.

Do not recreate VM disks or remove guest configuration files simply because a guest fails to start.

### 4.2 VM starts but the operating system does not boot

**Symptoms:**

- VM starts but displays a boot error.
- Guest remains at a boot screen.
- Guest cannot find its root filesystem.
- VM repeatedly reboots.

**Checks:**

1. Open the VM console in Proxmox.
2. Identify the exact boot error.
3. Inspect the VM configuration.
4. Confirm the boot disk is attached.
5. Confirm the boot order.
6. Check the virtual disk's Proxmox storage.
7. Review recent host and guest changes.

```bash
qm config VMID
pvesm status
```

If the guest reaches a recovery shell, inspect its disks and filesystems before attempting repairs.

Do not format or recreate the virtual disk as an initial troubleshooting step.

### 4.3 Proxmox storage problems

**Symptoms:**

- VM disk operations fail.
- Proxmox reports storage unavailable.
- Thin pool usage is high.
- Guests fail to start or write data.

**Checks:**

```bash
pvesm status
lsblk -f
df -h
lvs
vgs
pvs
```

For LVM-thin storage, pay particular attention to data and metadata utilization.

A thin pool reaching capacity can affect every guest using it. Investigate storage utilization before creating additional virtual disks or expanding existing disks.

Do not delete LVM volumes or manually modify the thin pool without understanding which guests depend on them.

### 4.4 Proxmox host networking

**Symptoms:**

- Proxmox web interface becomes unreachable.
- Guests lose network connectivity.
- Host cannot reach the gateway.
- Network interface changes after reboot.

**Checks:**

```bash
ip addr
ip route
ip link
bridge link
cat /etc/network/interfaces
```

Confirm:

- The physical interface is present.
- The expected bridge is up.
- The host has the correct address and default route.
- The physical interface is attached to the expected bridge.
- Guest virtual NICs use the intended bridge.

If a guest loses network access but the Proxmox host remains reachable, inspect the guest's virtual NIC and operating system configuration before changing the host bridge.

Be cautious when changing bridge or interface configuration remotely. An incorrect change can disconnect the management interface.

### 4.5 Proxmox host boot or hardware failure

**Symptoms:**

- Host fails to boot.
- Host unexpectedly shuts down.
- Hardware disappears after reboot.
- System instability or memory errors.

**Checks:**

```bash
journalctl -b -1 -p err
journalctl -k -b -1
dmesg -T
lsblk
free -h
```

If the host cannot boot, use the local console and inspect firmware, memory, and disk detection.

Check:

- RAM seating and compatibility.
- Boot device detection.
- BIOS/UEFI boot order.
- Storage health.
- Power and UPS events.
- Recent hardware changes.

**Historical lesson — Melchior memory instability:**

Melchior previously experienced boot and stability problems associated with a faulty Samsung DDR4 SODIMM. Removing the problematic module resolved the issue, and the remaining module worked in both slots.

When a host exhibits unexplained boot failures or intermittent instability, do not assume the operating system is responsible. Hardware isolation and memory testing may be necessary.

---

## 5. Linux Guest Troubleshooting

### 5.1 Guest is running but inaccessible

**Symptoms:**

- Proxmox shows a VM as running.
- SSH or application access fails.
- Guest does not respond over the LAN.

**Checks:**

Inside the guest console:

```bash
hostname
ip addr
ip route
systemctl --failed
```

Test the network:

```bash
ping -c 4 GATEWAY_ADDRESS
getent hosts example.com
```

Check whether SSH is operating, if enabled:

```bash
systemctl status ssh
ss -tulpn
```

Possible causes:

- Guest network interface is down.
- Incorrect network configuration.
- Missing default route.
- DNS failure.
- Firewall rules.
- Guest operating system startup problem.

Use the Proxmox console when network access is unavailable.

### 5.2 Guest is running out of disk space

**Symptoms:**

- Applications fail to write data.
- Docker containers fail to start.
- Databases report write errors.
- Updates fail.
- Filesystem reports 100% utilization.

**Checks:**

```bash
df -hT
df -i
du -xhd1 /var 2>/dev/null
du -xhd1 /home 2>/dev/null
```

For Docker guests:

```bash
docker system df
docker ps -a
```

Check for:

- Large Docker logs.
- Database growth.
- Application uploads.
- Old package caches.
- Unexpected temporary files.
- Large Splunk indexes or volumes.

**Historical lesson — Splunk storage growth:**

The main Docker guest previously experienced high root filesystem utilization caused by Splunk data volumes.

When a guest runs out of space, identify the directory responsible before deleting anything. Application data and database files must not be treated as disposable cache.

Do not run `docker system prune -a --volumes` as a generic cleanup command.

### 5.3 systemd service fails

```bash
systemctl status SERVICE_NAME
journalctl -u SERVICE_NAME -n 150 --no-pager
systemctl cat SERVICE_NAME
```

Check:

- Service configuration.
- Environment variables.
- File permissions.
- Required mount points.
- Dependency services.
- Port conflicts.
- Recent package updates.

A service may fail because a dependency is unavailable even when its own configuration is correct.

---

## 6. Docker and Docker Compose Troubleshooting

Docker is used to deploy the application services across the homelab. Each Compose project should be diagnosed from its own project directory.

### 6.1 Container will not start

**Symptoms:**

- Container exits immediately.
- Container is stuck restarting.
- Container shows an unhealthy status.
- Compose reports a startup error.

**Step 1: Inspect container state.**

```bash
docker ps -a
```

**Step 2: Inspect logs.**

```bash
docker logs --tail=150 CONTAINER_NAME
```

Or, from the relevant Compose directory:

```bash
docker compose logs --tail=150 SERVICE_NAME
```

**Step 3: Inspect container details.**

```bash
docker inspect CONTAINER_NAME
```

Look at:

- Exit code.
- Restart count.
- Health status.
- Mounts.
- Environment configuration.
- Network attachments.
- Port mappings.

**Step 4: Validate Compose configuration.**

```bash
docker compose config
```

This can identify invalid YAML, unresolved variables, and configuration problems.

**Step 5: Check dependencies.**

If the service uses PostgreSQL, Redis, or another application, confirm those dependencies are healthy and reachable.

Only after identifying the cause should the service be restarted or recreated.

### 6.2 Container repeatedly restarts

**Symptoms:**

- Restart count increases.
- Application never becomes available.
- Logs repeatedly show the same startup error.

**Checks:**

```bash
docker inspect -f '{{.State.Status}} {{.State.ExitCode}} {{.RestartCount}}' CONTAINER_NAME
docker logs --tail=200 CONTAINER_NAME
docker stats --no-stream
```

Common causes:

- Invalid configuration.
- Missing environment variables.
- Database unavailable.
- Missing or incorrect bind mount.
- Permission errors.
- Full filesystem.
- Incompatible application version.
- Failed database migration.

Do not assume restarting the container will solve a persistent configuration or dependency problem.

### 6.3 Docker Compose configuration errors

**Symptoms:**

- `docker compose up` fails.
- Environment variables are missing.
- Compose cannot locate an environment file.
- Service configuration does not match expectations.

**Checks:**

```bash
pwd
ls -la
docker compose config
```

Confirm:

- The correct project directory is being used.
- The expected Compose filename exists.
- Referenced `.env` files are present.
- Relative bind mount paths resolve correctly.
- Environment variable names are correct.
- External Docker networks exist.

**Historical lesson — n8n environment file:**

The n8n deployment previously encountered a Compose environment-file issue. When a Compose project references `env_file: .env`, the file must exist at the expected relative path and be readable by the deployment process.

Do not paste secrets into public troubleshooting output. Inspect variable names and configuration structure without exposing values.

### 6.4 Port already allocated

**Symptoms:**

- Docker reports `address already in use`.
- Container cannot publish a port.
- Application starts but its expected port is unavailable.

**Checks:**

```bash
sudo ss -tulpn
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Inspect the relevant Compose file and confirm which host port is assigned.

**Historical lesson — qBittorrent port conflict:**

The qBittorrent Web UI previously encountered a conflict involving port 8080. The deployment was moved to a different host port, 8082, while Message Crate continued using its own port.

When a port conflict occurs:

1. Identify the process using the port.
2. Confirm which application should own it.
3. Check the Compose port mapping.
4. Change only the conflicting mapping if appropriate.
5. Recreate the affected service.
6. Verify the application through its new intended port.

Do not kill an unknown process just to free a port.

### 6.5 Docker networking problems

**Symptoms:**

- Containers cannot communicate.
- Application cannot reach PostgreSQL or Redis.
- Reverse proxy cannot reach an application.
- Container DNS resolution fails.

**Checks:**

```bash
docker network ls
docker network inspect NETWORK_NAME
docker inspect CONTAINER_NAME
```

Confirm that the relevant containers share the expected network.

For Compose services, use service names as internal DNS names where the Compose network supports them.

Check whether the application is trying to connect to:

- `localhost` when the dependency is in another container.
- An incorrect container name.
- A host port instead of an internal service port.
- A service on a network it cannot access.

**Historical lesson — n8n and Ollama networking:**

The n8n deployment uses an external Docker network shared with the Ollama Compose project. If n8n cannot reach Ollama, verify that the external network exists and both services are attached to it before changing application configuration.

### 6.6 Container is running but application is unavailable

A running container does not guarantee that the application is ready.

Check:

```bash
docker ps
docker logs --tail=100 CONTAINER_NAME
docker inspect CONTAINER_NAME
```

Then test the application directly from its guest:

```bash
curl -v http://127.0.0.1:PORT/
```

Use the actual application port.

If local access works but hostname access fails, continue to the networking and Caddy troubleshooting sections.

### 6.7 Docker volumes and persistent data

**Symptoms:**

- Application appears to have lost its configuration.
- Container starts with a blank database.
- Files disappear after recreation.
- New container cannot access old application data.

**Checks:**

```bash
docker volume ls
docker volume inspect VOLUME_NAME
docker inspect CONTAINER_NAME
```

Confirm that the expected volume or bind mount is attached to the expected container path.

Distinguish between:

- Named volumes.
- Anonymous volumes.
- Bind mounts.
- Container writable layers.

**Important:** Recreating a container is not the same as deleting its persistent data. However, deleting volumes can permanently remove application data.

Do not use `docker compose down -v` unless volume deletion is specifically intended and a verified recovery path exists.

### 6.8 Docker image update problems

**Symptoms:**

- Application fails after an update.
- Container exits after pulling a new image.
- Database migration fails.
- Application behavior changes unexpectedly.

**Procedure:**

1. Identify the deployed image tag and digest.
2. Review the upstream changelog.
3. Identify database and configuration migrations.
4. Verify relevant backups.
5. Review the Compose configuration.
6. Deploy the intended pinned version.
7. Inspect logs and health.
8. Test application functionality.

Do not use `latest` to work around a broken deployment.

A rollback may require restoring the previous application image and database state. Reverting only the container image is not always sufficient after a database migration.

---

## 7. Storage Troubleshooting

Storage failures are particularly important because the homelab contains multiple drives with personal data and application state.

### 7.1 Expected drive is missing

**Symptoms:**

- A drive does not appear in `lsblk`.
- Expected mount point is empty.
- Application cannot find its media or data.
- Docker container starts without access to expected files.

**Step 1: Inspect block devices.**

Inside the guest:

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINTS
```

**Step 2: Inspect USB devices where applicable.**

```bash
lsusb
dmesg -T | grep -Ei 'usb|reset|disconnect|I/O|error'
```

**Step 3: Check mounts.**

```bash
findmnt
df -hT
```

**Step 4: Inspect filesystem configuration.**

```bash
cat /etc/fstab
```

Confirm that the configured UUID corresponds to the expected filesystem.

Do not assume a disk will always receive the same `/dev/sdX` name.

**Step 5: Check the physical connection.**

For external storage:

- Confirm power and cable connections.
- Check the USB adapter.
- Check whether the device appears in `lsusb`.
- Review kernel messages for resets or disconnections.

Do not immediately run filesystem repair commands or format the disk.

### 7.2 Drive appears but does not mount

**Symptoms:**

- `lsblk` detects the disk.
- Mount point is missing.
- Mount operation reports filesystem or UUID errors.

**Checks:**

```bash
lsblk -f
blkid
findmnt
cat /etc/fstab
```

Confirm:

- The UUID is correct.
- The filesystem type is correct.
- The mount point exists.
- The filesystem is supported.
- The device is not already mounted elsewhere.

For systemd-managed mounts:

```bash
systemctl daemon-reload
systemctl status local-fs.target
```

If a mount is configured in `/etc/fstab`, use a controlled mount attempt after verifying the entry:

```bash
sudo mount -a
```

Review any error before making further changes.

Do not replace UUID-based mount configuration with guessed device names.

### 7.3 USB drive disconnects or produces I/O errors

**Symptoms:**

- Drive disappears intermittently.
- Kernel logs show USB resets.
- Applications report I/O errors.
- NFS or Docker services lose access to files.

**Checks:**

```bash
dmesg -T | grep -Ei 'usb|reset|disconnect|I/O|error'
lsblk -f
findmnt
```

Potential causes:

- Faulty cable.
- Insufficient power.
- USB adapter instability.
- Drive failure.
- USB passthrough problem.
- Filesystem errors.

**Historical lesson — external storage instability:**

The homelab has previously experienced external USB storage resets and I/O errors. Treat repeated disconnects as a hardware or transport issue until proven otherwise.

Stop applications that are actively writing to an affected filesystem before attempting to disconnect or repair it.

Do not continue writing to a filesystem that is reporting I/O errors.

### 7.4 Balthasar USB passthrough problem

Balthasar passes a USB storage adapter through from the Proxmox host to VM 200 (`ollama`).

If the Samsung storage device disappears inside the VM:

**On Balthasar (Proxmox host):**

```bash
lsusb
qm config 200
```

Confirm that the expected USB device is detected by the host and that the VM has the intended USB passthrough configuration.

**Inside VM 200:**

```bash
lsusb
lsblk -f
dmesg -T | tail -100
```

Confirm that the guest detects the adapter and the expected filesystem.

The USB adapter is passed through to the VM, so the storage device should be diagnosed in the guest as well as on the host.

Do not mount the same physical filesystem independently on both host and guest.

### 7.5 NFS mount unavailable

**Symptoms:**

- A guest cannot access a network-mounted directory.
- Docker containers cannot see expected media.
- Filesystem reports stale or unavailable NFS mount.
- Applications fail after the NFS server reboots.

**Checks on the client:**

```bash
findmnt -t nfs,nfs4
mount | grep nfs
df -hT
```

Check connectivity to the NFS server:

```bash
ping -c 4 NFS_SERVER
```

Inspect mount configuration:

```bash
cat /etc/fstab
```

**On the NFS server:**

```bash
systemctl status nfs-server
exportfs -v
```

The exact NFS service name can vary by distribution.

Check:

- NFS server availability.
- Export path.
- Client permissions.
- Firewall rules.
- Network connectivity.
- Whether the underlying disk is mounted on the server.

If the NFS server's backing disk is missing, the client may still see an empty or unavailable mount point. Verify the server-side filesystem before attempting application recovery.

### 7.6 `.nfs` files prevent deletion

**Symptoms:**

- Files cannot be deleted.
- Linux reports `Device or resource busy`.
- Hidden `.nfs...` files appear in directories.

These files are created by NFS when a file is deleted while a process still has it open.

**Procedure:**

1. Identify the process holding the file.
2. Stop or close the process cleanly.
3. Confirm that the file is no longer in use.
4. Allow the NFS client to remove the temporary file.

Commands:

```bash
lsof +D /path/to/directory
```

Or:

```bash
fuser -vm /path/to/directory
```

**Historical lesson — qBittorrent and `.nfs` files:**

qBittorrent previously held files that prevented deletion of NFS-backed media. Stopping the relevant process released the file handles.

Do not force-delete `.nfs` files while processes are still using them.

### 7.7 Disk is nearly full

**Symptoms:**

- Application uploads fail.
- Databases cannot write.
- Docker containers become unhealthy.
- Media downloads stop.
- Filesystem usage approaches 100%.

**Checks:**

```bash
df -hT
df -i
du -xhd1 /path/to/mount 2>/dev/null
```

Check Docker usage:

```bash
docker system df
```

Identify which directory is growing before deleting or moving data.

Important areas include:

- Immich media.
- Nextcloud files.
- PostgreSQL data.
- Docker volumes.
- Splunk indexes.
- Jellyfin media.
- Download directories.

Do not remove database files, application directories, or Docker volumes to free space.

### 7.8 SMART and drive health

Where the drive and connection support SMART, inspect its health.

```bash
sudo smartctl -a /dev/sdX
```

For supported USB adapters, the command may require a device-type option. Check the `smartctl` documentation for the correct interface.

Review:

- Overall SMART health.
- Reallocated sectors.
- Current pending sectors.
- Offline uncorrectable sectors.
- Temperature.
- Error logs.
- Self-test history.

USB bridges may not expose all SMART information.

A successful SMART status does not guarantee that a drive is healthy. Correlate it with kernel logs, I/O errors, and observed behavior.

Do not run destructive tests on a drive containing the only copy of important data.

---

## 8. Networking and Remote Access Troubleshooting

Networking problems can occur at several different layers. Diagnose local connectivity before investigating remote access.

### 8.1 Service inaccessible through its hostname

**Symptoms:**

- Application works through its direct IP and port.
- Public or internal hostname fails.
- Caddy returns an error.
- Browser reports connection refused or timeout.

**Step 1: Test DNS resolution.**

```bash
getent hosts SERVICE_HOSTNAME
```

Confirm that the hostname resolves to the expected destination for the network being used.

**Step 2: Test the application directly.**

From the Docker guest:

```bash
curl -v http://127.0.0.1:PORT/
```

If the application works locally, investigate the reverse proxy and network path.

**Step 3: Check the Caddy container.**

```bash
docker ps
docker logs --tail=150 caddy
docker inspect caddy
```

Use the actual Caddy container name if it differs.

**Step 4: Inspect Caddy configuration.**

Check the active Caddyfile and confirm:

- Correct hostname.
- Correct upstream address.
- Correct upstream port.
- Correct protocol.
- Correct Docker or host network reachability.

**Step 5: Test upstream reachability.**

From the Caddy container or its network, verify that the configured upstream is reachable.

**Step 6: Investigate firewall and DNS.**

Only after confirming that the application and reverse proxy work locally should firewall rules, DNS, and remote access be changed.

### 8.2 Caddy cannot reach an upstream application

**Symptoms:**

- Caddy returns a gateway error.
- Direct application access works.
- Caddy logs report connection refused or timeout.

**Checks:**

```bash
docker logs --tail=150 caddy
docker ps
docker network ls
```

From the Docker guest:

```bash
ss -tulpn
curl -v http://UPSTREAM_ADDRESS:PORT/
```

Confirm:

- Application is listening.
- Upstream address is correct.
- Container network allows communication.
- Host firewall permits the connection.
- The application is bound to an interface reachable from Caddy.

**Historical lesson — Caddy and UFW:**

The homelab previously required investigation of Docker bridge traffic and UFW forwarding behavior. Docker's network rules can interact with UFW in ways that make a service reachable locally but inaccessible through a containerized reverse proxy.

When diagnosing this situation, inspect the Docker firewall chains and UFW forwarding policies rather than disabling the firewall.

Useful commands:

```bash
sudo ufw status verbose
sudo iptables -S
sudo iptables -S DOCKER-USER
sudo iptables -S ufw-user-forward
```

Some chains may not exist on every installation. Inspect the active firewall backend and rules before assuming a particular chain is present.

Do not flush firewall rules or disable UFW as a troubleshooting shortcut.

### 8.3 DNS resolution fails

**Symptoms:**

- Applications cannot resolve hostnames.
- Websites fail by hostname but work by IP.
- Local service names resolve incorrectly.
- AdGuard Home appears unavailable.

**Checks:**

```bash
getent hosts example.com
resolvectl status
cat /etc/resolv.conf
```

Test a known DNS server directly:

```bash
dig @DNS_SERVER example.com
```

If `dig` is not installed, use an available DNS lookup utility.

Check:

- DNS server availability.
- AdGuard Home status.
- DHCP-provided DNS configuration.
- Local DNS records.
- Upstream DNS configuration.
- Tailscale DNS settings.
- Client-specific DNS configuration.

Do not change multiple DNS settings simultaneously. Identify whether the failure affects one client, the LAN, or the DNS server itself.

### 8.4 Service works by IP but not hostname

This usually indicates a DNS, reverse-proxy, TLS, or hostname configuration issue rather than an application failure.

Check:

1. DNS resolution.
2. Caddy hostname configuration.
3. TLS certificate status.
4. Upstream service address.
5. Browser error details.
6. Whether the hostname is expected to work on the current network.

For services intended to remain LAN-only or tailnet-only, failure from the public internet may be expected behavior.

### 8.5 Tailscale connectivity failure

**Symptoms:**

- Device cannot reach a homelab service over Tailscale.
- Device appears offline.
- LAN access works but tailnet access fails.

On the affected device:

```bash
tailscale status
tailscale ip
tailscale ping PEER_NAME
```

On the Linux host or guest:

```bash
ip addr show tailscale0
ip route
systemctl status tailscaled
```

Check:

- Both devices are online.
- Tailscale authentication is valid.
- Device authorization.
- Tailnet access policies.
- DNS configuration.
- Firewall rules affecting `tailscale0`.
- Whether the service listens on an accessible interface.

Test the service directly over its tailnet address and port before investigating the hostname.

Do not expose a service publicly simply to work around a Tailscale connectivity problem.

### 8.6 Cloudflare Tunnel / public Nextcloud access

Nextcloud is the intended publicly reachable application through Cloudflare Tunnel.

If external access fails:

1. Confirm Nextcloud is healthy locally.
2. Confirm its database and Redis dependencies are available.
3. Check the Cloudflare Tunnel connector status.
4. Inspect tunnel logs.
5. Verify the configured public hostname and origin service.
6. Check Nextcloud trusted-domain and proxy configuration.
7. Test access from an external network.

Do not expose additional applications as a troubleshooting workaround.

The intended design keeps Jellyfin and other private services restricted to their designated access paths.

### 8.7 Service unexpectedly exposed

If a private service becomes publicly reachable:

1. Treat it as a security incident.
2. Confirm the exposure from an external network.
3. Identify the hostname, port, and access path.
4. Check router forwarding configuration.
5. Inspect Cloudflare Tunnel routes.
6. Review Caddy configuration.
7. Review UFW and Docker firewall rules.
8. Restrict access and verify the result.
9. Review logs for unexpected access.

Do not assume that the absence of router port forwarding guarantees a service is private. Cloudflare Tunnel and other outbound connectivity mechanisms can create public access without inbound router forwarding.

---

## 9. Database Troubleshooting

PostgreSQL is a critical dependency for applications including Nextcloud and Immich. Database problems should be handled carefully because application data and database state must remain consistent.

### 9.1 PostgreSQL container unavailable

**Symptoms:**

- Applications report database connection errors.
- PostgreSQL container is stopped or unhealthy.
- Application starts but cannot load data.

**Checks:**

```bash
docker ps -a
docker logs --tail=200 POSTGRES_CONTAINER
docker inspect POSTGRES_CONTAINER
```

Check:

- PostgreSQL container state.
- Persistent volume attachment.
- Filesystem capacity.
- Memory availability.
- PostgreSQL logs.
- Database credentials and environment configuration.
- Whether the application and database share the expected network.

Do not delete or recreate the PostgreSQL data directory.

### 9.2 Application cannot connect to PostgreSQL

**Symptoms:**

- `connection refused`.
- Authentication failure.
- Database host not found.
- Application repeatedly retries database connections.

Check:

1. PostgreSQL is running.
2. Database is accepting connections.
3. Application uses the correct hostname.
4. Application and PostgreSQL share a Docker network.
5. Database name and username are correct.
6. Password and environment configuration match.
7. Database has completed initialization or recovery.

If PostgreSQL is running in another container, `localhost` generally refers to the application container itself, not PostgreSQL.

### 9.3 PostgreSQL reports disk or write errors

**Symptoms:**

- Database cannot write.
- Database reports insufficient disk space.
- WAL-related errors.
- Database fails during startup or recovery.

Check:

```bash
df -hT
df -i
docker logs --tail=200 POSTGRES_CONTAINER
```

Do not delete PostgreSQL WAL files manually.

Do not remove files from the PostgreSQL data directory to free space.

If the database cannot recover, preserve its existing data directory and investigate the logs before attempting restoration.

### 9.4 PostgreSQL backup and restore

Database backups should use logical dumps rather than copying a live database directory as an ordinary file backup.

For a database using the custom dump format, a typical dump command is:

```bash
pg_dump -Fc -U DATABASE_USER -d DATABASE_NAME -f DATABASE.dump
```

A corresponding restore into a prepared target database may use:

```bash
pg_restore -U DATABASE_USER -d DATABASE_NAME DATABASE.dump
```

These are examples. The actual container, database name, username, connection method, and restore procedure must match the deployed Compose configuration.

Before restoration:

1. Identify the correct backup.
2. Confirm the target database.
3. Preserve the existing database state if possible.
4. Confirm the target application version is compatible.
5. Review the restoration plan.
6. Verify the restored database before reconnecting the application.

Refer to `backups.md` for the authoritative backup and restoration procedure.

---

## 10. Application-Specific Troubleshooting

### 10.1 Nextcloud

**Common symptoms:**

- Web interface unavailable.
- Login page works but files do not load.
- Uploads fail.
- Database connection errors.
- Background jobs fail.
- Redis locking errors.
- External access fails while local access works.

**Diagnostic procedure:**

1. Check the Nextcloud container.
2. Inspect container logs.
3. Check PostgreSQL availability.
4. Check Redis availability.
5. Verify the Nextcloud data mount.
6. Check filesystem capacity.
7. Review Nextcloud application logs.
8. Test direct local access.
9. Investigate Caddy or Cloudflare Tunnel only after local functionality is verified.

For the official Nextcloud command-line interface, run commands inside the appropriate container and use the correct web-server user.

Example:

```bash
docker exec -u www-data NEXTCLOUD_CONTAINER php occ status
```

Other useful commands include:

```bash
docker exec -u www-data NEXTCLOUD_CONTAINER php occ maintenance:mode
docker exec -u www-data NEXTCLOUD_CONTAINER php occ background:status
```

Confirm the deployed image and container configuration before using maintenance commands.

Do not enable maintenance mode or run database repair commands without understanding the effect on active users and background jobs.

Official references:

- https://docs.nextcloud.com/server/latest/admin_manual/
- https://docs.nextcloud.com/server/latest/admin_manual/maintenance/

### 10.2 Immich

**Common symptoms:**

- Photos fail to upload.
- Library does not load.
- Background jobs fail.
- Database connection errors.
- External storage becomes unavailable.
- Immich reports missing files.

**Diagnostic procedure:**

1. Check all Immich containers.
2. Inspect the server and machine-learning logs as relevant.
3. Check PostgreSQL availability.
4. Confirm the media storage mount is present.
5. Check filesystem capacity.
6. Confirm container mount paths.
7. Check file permissions.
8. Verify that the library path contains expected data.

Commands:

```bash
docker ps -a
docker compose logs --tail=150
findmnt
df -hT
```

**Important data protection rule:**

Do not delete Immich database records, media directories, or storage volumes as an initial troubleshooting step.

The database contains important metadata and references to stored media. A missing mount can make an intact library appear empty or unavailable.

If Immich cannot see media, verify the underlying storage mount before attempting library repair or re-import.

Official references:

- https://immich.app/docs/overview/introduction
- https://immich.app/docs/administration/backup-and-restore

### 10.3 Jellyfin

**Common symptoms:**

- Media library is empty.
- Media files cannot be played.
- Library scan fails.
- Files cannot be deleted.
- Jellyfin cannot access NFS-backed media.

**Diagnostic procedure:**

1. Check Jellyfin container status.
2. Inspect Jellyfin logs.
3. Verify the media filesystem is mounted.
4. Check permissions and ownership.
5. Confirm the container sees the expected directories.
6. Check the media file itself.
7. Investigate NFS or USB errors if the underlying storage is unavailable.

Commands:

```bash
docker logs --tail=150 jellyfin
findmnt
df -hT
ls -lah /path/to/media
```

Check the container's actual mount configuration:

```bash
docker inspect jellyfin
```

Jellyfin runs with a specific user and group identity. A directory may be accessible to the host administrator but not to the Jellyfin process.

Do not change ownership recursively across a large media library without confirming the intended UID/GID and filesystem behavior.

**Network restriction:**

Jellyfin is intended to remain accessible through the LAN and Tailscale, not through public Cloudflare Tunnel access.

If it becomes publicly accessible, investigate the exposure rather than treating it as a connectivity improvement.

Official reference:

- https://jellyfin.org/docs/

### 10.4 Vaultwarden

**Common symptoms:**

- Login fails.
- Web vault is unavailable.
- Clients cannot synchronize.
- Database or persistent storage errors.

**Diagnostic procedure:**

1. Check the container state.
2. Inspect logs.
3. Verify the `/data` persistent mount.
4. Check filesystem capacity.
5. Confirm reverse-proxy access.
6. Confirm the application is reachable through its intended hostname.
7. Check whether the database or persistent files are intact.

Commands:

```bash
docker logs --tail=150 vaultwarden
docker inspect vaultwarden
docker volume ls
```

Vaultwarden stores highly sensitive information. Never publish its database, environment file, authentication tokens, or unredacted logs.

Do not remove its data volume to resolve a login or synchronization problem.

### 10.5 Splunk

**Common symptoms:**

- Web interface unavailable.
- Search results stop updating.
- Forwarded events are missing.
- Splunk consumes unexpected storage.
- Container becomes unhealthy.

**Diagnostic procedure:**

1. Check container status.
2. Inspect Splunk logs.
3. Check guest filesystem capacity.
4. Inspect Docker volume usage.
5. Verify the expected listening ports.
6. Check whether data ingestion is functioning.
7. Investigate resource usage.

Commands:

```bash
docker ps -a
docker logs --tail=200 splunk
docker stats --no-stream
docker system df
df -hT
```

Pay attention to persistent Splunk data volumes. Index growth can consume substantial storage.

**Historical lesson — root filesystem pressure:**

Splunk volumes previously contributed to high root filesystem utilization on the main Docker guest. Always inspect volume growth before attempting cleanup.

Do not delete index directories or persistent Splunk volumes as a generic fix.

### 10.6 qBittorrent

**Common symptoms:**

- Web UI unavailable.
- Downloads stop.
- Files cannot be moved or deleted.
- Sonarr or Radarr cannot access completed downloads.
- Port conflict.

**Diagnostic procedure:**

1. Check qBittorrent container status.
2. Inspect logs.
3. Verify the Web UI port mapping.
4. Confirm download and media mounts.
5. Check filesystem capacity.
6. Confirm the container can write to its download directory.
7. Check whether another process is holding files open.

Commands:

```bash
docker logs --tail=150 qbittorrent
docker inspect qbittorrent
docker exec qbittorrent ls -lah /downloads
```

Use the actual container name and mount paths from the deployed Compose configuration.

If files cannot be deleted from NFS-backed storage, investigate `.nfs` file handles before forcing deletion.

### 10.7 Sonarr, Radarr, and Prowlarr

**Common symptoms:**

- Indexers fail.
- Downloads are not imported.
- Completed downloads remain in the download directory.
- Applications cannot communicate.
- Search results are missing.

**Diagnostic procedure:**

1. Check the affected application container.
2. Inspect logs.
3. Verify application connectivity.
4. Confirm indexer status in Prowlarr.
5. Verify qBittorrent connectivity.
6. Confirm download paths match across containers.
7. Check permissions.
8. Review series or movie metadata and release matching.

Check whether the download client and media manager see the same underlying path.

A common Docker configuration problem is that qBittorrent and Sonarr have different internal mount paths for the same host directory. This can prevent completed downloads from being imported.

### 10.8 Anime episode numbering and imports

**Historical lesson — Naruto absolute numbering:**

The Naruto import problem involved a mismatch between absolute anime episode numbering and season-based numbering.

A release containing episodes from a season or part may not match the numbering Sonarr expects if the series is configured with the wrong series type or metadata mapping.

When anime imports fail:

1. Confirm the series type is set appropriately.
2. Check the series metadata and episode ordering.
3. Compare the release folder naming with the expected episode numbering.
4. Inspect Sonarr's import decision.
5. Check whether the release uses absolute numbering or season/episode numbering.
6. Correct the metadata or naming configuration before manually moving files.

Do not rename an entire anime library without confirming the intended episode order.

### 10.9 Bazarr

**Common symptoms:**

- Subtitles are missing.
- Subtitle downloads fail.
- Language profile does not match expectations.
- Subtitle files are saved in the wrong location.

**Checks:**

1. Verify Bazarr can reach Sonarr and Radarr.
2. Confirm library paths.
3. Review language profiles.
4. Check configured providers.
5. Inspect provider errors.
6. Confirm permissions for subtitle directories.

The configured language profile and provider availability affect whether the expected subtitles can be found. A translation fallback should not be assumed to produce accurate subtitles.

### 10.10 Seerr

**Common symptoms:**

- Requests do not reach Radarr or Sonarr.
- Media availability does not update.
- Application cannot communicate with download managers.

**Checks:**

1. Confirm Seerr is running.
2. Inspect logs.
3. Verify Sonarr and Radarr API connectivity.
4. Check configured API credentials without exposing them.
5. Confirm quality profiles and root folders.
6. Check whether the requested title is already present.

Do not publish API keys or configuration screenshots containing credentials.

### 10.11 Maintainerr

**Common symptoms:**

- Rules do not run.
- Media is incorrectly marked for cleanup.
- Recently watched items are selected unexpectedly.

**Checks:**

1. Confirm Maintainerr is running.
2. Inspect logs.
3. Verify Jellyfin connectivity.
4. Review rule definitions.
5. Check free-space thresholds.
6. Confirm last-watched data is being read correctly.
7. Review candidate selections before allowing deletion.

Because Maintainerr can influence media deletion, use conservative rules and verify behavior before enabling destructive actions.

---

## 11. Balthasar: Ollama, Open WebUI, n8n, and SearXNG

Balthasar runs the secondary AI and automation environment. Troubleshooting should distinguish between the VM, its Docker services, model storage, and workflow configuration.

### 11.1 Ollama unavailable

**Symptoms:**

- Open WebUI cannot connect to Ollama.
- Model requests fail.
- Model does not appear.
- Inference stops unexpectedly.

**Checks inside VM 200:**

```bash
docker ps -a
docker logs --tail=150 ollama
docker stats --no-stream
```

Check the API locally:

```bash
curl -v http://127.0.0.1:11434/api/tags
```

Check available models:

```bash
docker exec ollama ollama list
```

If the API is available but inference fails, investigate:

- Model availability.
- Model storage.
- Memory pressure.
- CPU utilization.
- Context size.
- Model configuration.
- Container logs.

The host uses an Intel UHD 620, but do not assume hardware acceleration is active. Verify the actual runtime configuration before attributing performance to GPU acceleration.

### 11.2 Open WebUI cannot connect to Ollama

**Symptoms:**

- Open WebUI loads but reports no connection to Ollama.
- Model list is empty.
- Chat requests fail.

Check:

1. Ollama container status.
2. Ollama API response.
3. Docker network attachment.
4. Open WebUI configuration.
5. Configured Ollama URL.
6. Container logs.

If both services are on the same Compose network, verify the internal service hostname and port.

Do not use `localhost` for a separate container unless the network arrangement specifically supports it.

### 11.3 Ollama model storage or model missing

**Symptoms:**

- Expected model is absent.
- Model download fails.
- Disk usage increases unexpectedly.
- Ollama starts without previously available models.

Check:

```bash
docker volume ls
docker inspect ollama
docker exec ollama ollama list
df -hT
```

Verify the persistent volume mounted at the model storage path.

Do not delete the Ollama data volume to resolve a missing model. Confirm whether the model directory is mounted correctly first.

### 11.4 n8n unavailable

**Symptoms:**

- Web interface does not load.
- Workflow execution fails.
- Credentials or workflows appear missing.
- Container exits during startup.

Check:

```bash
docker ps -a
docker logs --tail=200 n8n
docker inspect n8n
```

Verify:

- Compose configuration.
- `.env` file availability.
- Persistent bind mount.
- Docker network attachment.
- Filesystem capacity.
- Port mapping.
- Environment configuration.

The n8n persistent data directory is mounted into the container. Do not recreate or remove it as a troubleshooting step.

Keep `.env` contents private.

### 11.5 n8n workflow fails between Splunk and Ollama

The monitoring automation workflow uses Splunk searches, HTTP requests, Ollama inference, and Telegram notifications.

When it fails, inspect each stage independently:

1. Confirm Splunk is reachable.
2. Verify the search request succeeds.
3. Confirm the search job completes.
4. Check the SID polling and wait logic.
5. Confirm the result batch contains the expected events.
6. Verify the Ollama API request.
7. Check the model response.
8. Validate the JSON output.
9. Confirm Telegram accepts the final message.

Do not troubleshoot the entire workflow as one unit. Identify the first failing node.

**Historical lessons:**

- Splunk search jobs may need polling before results are available.
- Large result batches can produce oversized prompts.
- Ollama output can exceed Telegram message limits.
- Model output should be constrained and validated before downstream processing.
- A workflow can fail even when the individual services are healthy.

The existing workflow uses a small local model and structured output. Changes to context size, output limits, prompt format, or batching should be tested individually.

### 11.6 SearXNG unavailable or not returning results

**Symptoms:**

- SearXNG page unavailable.
- Search requests return errors.
- Search engine requests fail.
- Settings changes do not appear to take effect.

Check:

```bash
docker ps -a
docker logs --tail=150 searxng
docker inspect searxng
```

Verify:

- Container health.
- Host bind-mounted settings file.
- File permissions.
- Docker networking.
- Internal service port.
- Search engine availability.

**Historical lesson — SearXNG volumes:**

The SearXNG Compose deployment uses a host bind mount for its `settings.yml` file. Docker also creates anonymous volumes for image-declared paths.

Do not assume that an anonymous Docker volume is the authoritative location of the SearXNG configuration. Inspect the container's actual mounts.

### 11.7 Open WebUI or SearXNG changes do not persist

Check the relevant bind mounts and named volumes:

```bash
docker inspect CONTAINER_NAME
docker volume ls
docker volume inspect VOLUME_NAME
```

Confirm that the intended persistent directory is mounted at the expected container path.

A container may appear to work while storing changes in its disposable writable layer if the persistent mount is missing.

---

## 12. Monitoring Troubleshooting

Monitoring is intended to provide visibility into system health and service availability.

Uptime Kuma provides availability monitoring and Telegram notifications. Prometheus collects metrics, and Grafana presents dashboards.

### 12.1 Uptime Kuma reports a service down

**Procedure:**

1. Identify the affected monitor.
2. Confirm the target hostname and port.
3. Test the service directly.
4. Check DNS resolution.
5. Check network connectivity from the monitoring guest.
6. Check the target service's logs.
7. Verify that the monitor is configured for the correct access path.

A failed monitor does not automatically mean the application is down. It may be a DNS, network, TLS, or monitor configuration problem.

### 12.2 Telegram notifications stop

Check:

- Uptime Kuma service health.
- Notification configuration.
- Telegram delivery test.
- Network and DNS connectivity.
- Uptime Kuma logs.
- Whether the notification destination or credentials changed.

Do not expose Telegram bot tokens in logs or public documentation.

### 12.3 Prometheus target is down

Check the Prometheus interface and target health.

Then inspect:

```bash
docker logs --tail=150 prometheus
```

If Prometheus is running but a target is unavailable, check:

- Target address and port.
- Exporter status.
- Network connectivity.
- Firewall rules.
- Scrape configuration.
- DNS resolution.
- Whether the target is still deployed.

A target being down is different from Prometheus itself being down.

### 12.4 Prometheus metrics are missing or stale

Check:

1. Prometheus service status.
2. Target status.
3. Scrape errors.
4. Scrape intervals.
5. Time range selected in Grafana.
6. Exporter availability.
7. Prometheus storage capacity.

If a target is healthy but metrics are missing, inspect the scrape configuration and metric names.

### 12.5 Grafana dashboard is empty

Check:

- Grafana service status.
- Data source health.
- Prometheus URL.
- Dashboard time range.
- Query syntax.
- Metric availability in Prometheus.

If the Prometheus data source is unavailable, troubleshoot the data source connection before changing dashboard queries.

### 12.6 Node Exporter metrics are incomplete

Check:

- Node Exporter container status.
- Host filesystem mounts.
- Container permissions.
- Exporter arguments.
- Prometheus scrape target.
- Which host or guest the exporter actually observes.

A Node Exporter deployed inside an LXC may not expose every metric for the underlying Proxmox host. Verify the mount and namespace arrangement before interpreting its metrics as host-wide visibility.

---

## 13. UPS and NUT Troubleshooting

The APC Back-UPS Pro BX1500M is managed through NUT on Balthasar. Melchior connects as a secondary client.

### 13.1 UPS not detected

**On Balthasar:**

```bash
lsusb
systemctl status nut-server
systemctl status nut-monitor
```

Check the driver process and logs:

```bash
journalctl -u nut-server -n 100 --no-pager
journalctl -u nut-monitor -n 100 --no-pager
```

Verify:

- UPS USB connection.
- USB device detection.
- Driver configuration.
- NUT service state.
- USB permissions.
- Correct UPS identifier.

### 13.2 NUT reports communication failure

Check the local UPS status:

```bash
upsc bx1500m@localhost
```

Review:

- `ups.status`
- `battery.charge`
- `battery.runtime`
- `ups.load`
- Battery voltage.
- Communication errors.

If local communication works but Melchior cannot connect, investigate the network path and NUT server configuration.

### 13.3 Melchior cannot communicate with Balthasar

**On Balthasar:**

```bash
systemctl status nut-server
ss -tulpn | grep 3493
```

Check the configured NUT server listener and firewall.

**On Melchior:**

```bash
upsc bx1500m@NUT_SERVER
```

Use the configured NUT server hostname or address.

Check:

- Balthasar is online.
- NUT server is running.
- Port 3493 is listening on the intended interface.
- Firewall permits the secondary client.
- Secondary credentials match the server configuration.
- The secondary monitor is configured correctly.

Never publish NUT credentials or paste active password files into troubleshooting logs.

### 13.4 UPS reports on-battery status

When the UPS reports `OB`, determine whether the utility power interruption is real.

Check:

- UPS status.
- Input voltage.
- Battery charge.
- Estimated runtime.
- Load.
- Power event history.

Do not manually trigger shutdown or disconnect power as a test.

The configured NUT shutdown sequence should be treated as a coordinated process between the primary and secondary hosts. Do not alter shutdown timing or credentials without reviewing the existing configuration.

---

## 14. Updates and Post-Maintenance Failures

A service that fails immediately after an update should be investigated in the context of the change.

### 14.1 Application breaks after update

1. Identify the exact image version deployed before and after the update.
2. Review release notes.
3. Check container logs.
4. Check application migrations.
5. Verify database health.
6. Check configuration compatibility.
7. Confirm storage mounts.
8. Determine whether a rollback is safe.

Do not assume changing the image tag back is sufficient. Database migrations may have changed persistent state.

### 14.2 Operating system update causes problems

Check:

```bash
journalctl -b -p err
journalctl -k -b
systemctl --failed
```

Investigate:

- Kernel changes.
- Driver changes.
- Network interface naming.
- Mount failures.
- Package configuration.
- Service startup ordering.

For a Proxmox host, check the installed and running kernel versions:

```bash
uname -r
pveversion -v
```

Do not remove old kernels or packages during an unresolved boot issue.

### 14.3 Docker image pull fails

Check:

```bash
docker compose config
docker compose pull SERVICE_NAME
```

Possible causes:

- Registry unavailable.
- DNS resolution failure.
- Authentication failure.
- Incorrect image name.
- Invalid tag.
- Network connectivity.
- Registry rate limits.

Do not replace a pinned image with `latest` to bypass an image pull problem.

---

## 15. Dangerous Operations and Data Protection

Some commands can cause irreversible data loss or make an existing problem significantly worse.

They must not be used as generic troubleshooting shortcuts.

### 15.1 Docker

Avoid running these without a specific, verified reason:

```bash
docker compose down -v
docker volume rm VOLUME_NAME
docker system prune -a --volumes
```

These commands can remove persistent application data and databases.

Before deleting any Docker resource:

1. Identify the exact container or volume.
2. Inspect its mounts.
3. Confirm whether it contains persistent data.
4. Confirm a usable backup exists.
5. Verify that the resource is no longer required.

### 15.2 Storage

Do not run filesystem formatting or repair commands without identifying the correct device and understanding its state.

Dangerous operations include:

```bash
mkfs
wipefs
fsck
```

`fsck` is not a generic repair command. It must be used with the correct filesystem and appropriate unmounted or recovery conditions.

Never format a disk merely because it fails to mount.

### 15.3 Synchronization

The Seagate synchronization uses `rsync` and propagates deletions.

Always perform and review a dry run before synchronization.

Do not reverse source and destination paths without verifying them.

### 15.4 Databases

Do not:

- Delete PostgreSQL data directories.
- Remove WAL files manually.
- Reinitialize an existing database.
- Restore a dump over a live database without a plan.
- Assume an application file copy is a complete database backup.

### 15.5 Firewalls and networking

Do not:

- Disable UFW as a routine troubleshooting step.
- Flush iptables rules.
- Remove Docker firewall chains.
- Expose private services publicly to bypass a connectivity issue.
- Change the Proxmox management bridge remotely without a recovery path.

### 15.6 Secrets and logs

Never commit or publish:

- `.env` files.
- Passwords.
- API keys.
- Telegram bot tokens.
- NUT credentials.
- Vaultwarden data.
- Private keys.
- Unredacted authentication logs.

Before sharing diagnostic output, review it for secrets and private infrastructure identifiers.

---

## 16. Escalation and Recovery

If the issue cannot be resolved through normal diagnosis, stop making changes and preserve the current state.

### 16.1 When to stop troubleshooting

Stop and reassess if:

- A drive reports repeated I/O errors.
- A database cannot recover.
- Important files appear missing.
- A filesystem is unexpectedly read-only.
- A Proxmox storage pool is unavailable.
- A host repeatedly fails to boot.
- A security exposure is discovered.
- A proposed command could overwrite or delete important data.

Preserve logs and configuration before attempting further recovery.

### 16.2 Recovery priorities

Use the relevant operational document:

| Situation | Documentation |
|---|---|
| Important data missing or corrupted | `backups.md` |
| Melchior needs reconstruction | `melchior-rebuild.md` |
| Balthasar needs reconstruction | `balthasar-rebuild.md` |
| Routine upkeep or updates | `maintenance.md` |
| Hardware or software inventory | Inventory documentation |
| Configuration details | Infrastructure documentation |
| System design questions | Architecture documentation |

Do not rebuild a host until the required storage, application data, configuration, and database recovery options have been identified.

### 16.3 Information to collect before asking for assistance

When an issue cannot be resolved, collect:

1. A concise description of the problem.
2. The affected host, guest, and service.
3. When the problem began.
4. Whether anything changed immediately beforehand.
5. Current service or container status.
6. Relevant logs around the failure.
7. Disk, memory, and CPU status where relevant.
8. Network and mount status where relevant.
9. Actions already attempted.
10. Whether important data is at risk.

Provide command output as text where possible. Redact passwords, tokens, private IP addresses, disk UUIDs, and other sensitive information before sharing.

---

## 17. External Documentation and References

Use upstream documentation when troubleshooting behavior specific to a platform or application. Prefer official documentation over forum instructions, especially for storage, database, security, and recovery operations.

### Proxmox

- Administration guide: https://pve.proxmox.com/pve-docs/
- Proxmox VE Wiki: https://pve.proxmox.com/wiki/

### Docker

- Docker documentation: https://docs.docker.com/
- Compose documentation: https://docs.docker.com/compose/
- Docker networking: https://docs.docker.com/engine/network/
- Docker volumes: https://docs.docker.com/engine/storage/volumes/

### Ubuntu and Linux

- Ubuntu Server documentation: https://documentation.ubuntu.com/server/
- systemd documentation: https://www.freedesktop.org/software/systemd/man/
- Linux manual pages: https://man7.org/linux/man-pages/

### Storage

- smartmontools: https://www.smartmontools.org/
- util-linux documentation: https://www.kernel.org/pub/linux/utils/util-linux/
- rsync documentation: https://rsync.samba.org/documentation.html

### Networking

- UFW documentation: https://help.ubuntu.com/community/UFW
- Tailscale documentation: https://tailscale.com/kb/
- Caddy documentation: https://caddyserver.com/docs/
- AdGuard Home documentation: https://adguard.com/kb/adguard-home/

### Applications

- Nextcloud administration: https://docs.nextcloud.com/server/latest/admin_manual/
- Immich documentation: https://immich.app/docs/
- Jellyfin documentation: https://jellyfin.org/docs/
- Vaultwarden project: https://github.com/dani-garcia/vaultwarden
- Splunk documentation: https://docs.splunk.com/
- Sonarr documentation: https://wiki.servarr.com/sonarr
- Radarr documentation: https://wiki.servarr.com/radarr
- Prowlarr documentation: https://wiki.servarr.com/prowlarr
- Bazarr documentation: https://wiki.bazarr.media/

### Monitoring and AI

- Prometheus documentation: https://prometheus.io/docs/
- Grafana documentation: https://grafana.com/docs/
- Uptime Kuma project: https://github.com/louislam/uptime-kuma
- Ollama documentation: https://docs.ollama.com/
- Open WebUI documentation: https://docs.openwebui.com/
- n8n documentation: https://docs.n8n.io/
- SearXNG documentation: https://docs.searxng.org/

### UPS

- Network UPS Tools documentation: https://networkupstools.org/docs/

---

## 18. Incident Documentation

Significant incidents and their resolutions should be recorded so that recurring problems can be recognized and resolved more quickly.

For each incident, document:

- Date and time.
- Affected host, guest, and service.
- Observed symptoms.
- Root cause, if known.
- Diagnostic commands and findings.
- Resolution.
- Whether data or availability was affected.
- Preventive actions.

Use `maintenance-log.md` for maintenance activity and operational changes. Significant incidents should also be summarized in the troubleshooting history when they provide reusable diagnostic knowledge.

Historical problems should remain documented even after resolution, because they provide useful context when similar symptoms appear again.

---

## 19. Troubleshooting Checklist

Use this condensed checklist as the first response to an unfamiliar problem.

- [ ] Identify the affected host, guest, and service.
- [ ] Determine whether the problem is isolated or widespread.
- [ ] Check host and guest status.
- [ ] Check CPU, memory, and disk capacity.
- [ ] Check storage mounts and filesystem health.
- [ ] Check Docker container state and health.
- [ ] Inspect application and system logs.
- [ ] Check required databases and dependencies.
- [ ] Test direct local connectivity.
- [ ] Check DNS and routing.
- [ ] Check Caddy and reverse-proxy connectivity.
- [ ] Check firewall and Tailscale rules where relevant.
- [ ] Identify the root cause before making changes.
- [ ] Confirm a recovery path before risky operations.
- [ ] Make one controlled change at a time.
- [ ] Verify the application and its dependencies afterward.
- [ ] Record the issue and resolution.

The objective is not simply to restore service as quickly as possible. It is to restore service while preserving data, maintaining the intended security boundaries, and understanding why the failure occurred.

# Homelab Maintenance

## 1. Purpose

This document defines the recurring maintenance procedures used to keep the homelab reliable, secure, and recoverable.

The maintenance strategy prioritizes data integrity, service availability, security, and controlled changes. Maintenance is performed manually on a planned schedule, with critical security issues and unexpected failures addressed outside the normal maintenance window.

The homelab is maintained as a self-hosted environment supporting personal and family services. Immich, Nextcloud, and their associated databases and storage are particularly important because they contain personal files and family data.

This document describes when and how routine maintenance is performed. Detailed configuration, backup procedures, troubleshooting steps, and host rebuild instructions are maintained in their respective documents.

## 2. Maintenance Philosophy

The following principles guide all maintenance activities:

- **Manual and deliberate changes:** System and application updates are performed intentionally rather than through unattended upgrades.
- **Pinned versions:** Docker images use explicit version tags rather than floating `latest` tags.
- **Review before updating:** Release notes, changelogs, security advisories, and breaking changes are reviewed before deployment.
- **Protect data first:** Important application data and databases are backed up before risky maintenance.
- **Staged updates:** Updates are performed on one system or manageable service group at a time.
- **Post-update verification:** Services are checked after maintenance to confirm they remain functional.
- **Document changes:** Significant updates, backup operations, and maintenance issues are recorded in the maintenance log.

Critical security vulnerabilities, especially those affecting publicly reachable services, are reviewed and addressed promptly rather than waiting for the next scheduled maintenance window.

## 3. Maintenance Schedule

The following schedule defines the normal maintenance cadence.

| Frequency | Maintenance activity |
|---|---|
| Weekly | Review storage capacity and drive health |
| Weekly | Check Prometheus collection health and Grafana resource trends |
| Monthly | Synchronize important data to the offline Seagate drive |
| Monthly | Review and apply operating system and application updates |
| Monthly | Check UPS and NUT status |
| Quarterly | Review network security, firewall rules, and remote access |
| Quarterly | Review monitoring coverage and alerting |
| Annually | Perform UPS battery self-test |
| Annually | Review hardware condition, capacity, and overall infrastructure |

Additional maintenance is performed when necessary, including:

- Before risky system or application upgrades.
- After significant application migrations or configuration changes.
- When storage capacity approaches a critical threshold.
- When security advisories affect deployed software.
- When monitoring identifies a developing hardware or service issue.

## 4. System and Application Updates

### 4.1 Update Policy

System and application updates follow a manual, staged process.

The normal update window is monthly. Critical security updates are reviewed and applied promptly outside this schedule when appropriate.

Updates are not automatically deployed across the environment.

### 4.2 Update Procedure

Before applying updates:

1. Identify available updates for the relevant host, guest, or application.
2. Review release notes, changelogs, and security advisories.
3. Identify breaking changes, compatibility concerns, and database migrations.
4. Confirm that required backups are current and usable.
5. Determine whether the update requires downtime or additional preparation.

During maintenance:

1. Update one host or manageable service group at a time.
2. Apply operating system updates manually.
3. Update Docker applications using explicitly selected image versions.
4. Avoid changing unrelated services during the same maintenance operation.
5. Record the versions and configuration changes made.

After maintenance:

1. Confirm containers and services are running.
2. Review application and container logs for errors.
3. Confirm monitoring is functioning.
4. Test important application functionality.
5. Confirm access through the expected network paths.
6. Record any issues or deferred updates.

A successful container restart alone is not sufficient verification.

### 4.3 Application-Specific Considerations

Some applications require additional care:

- **Nextcloud:** Review upgrade requirements and compatibility before changing versions. Protect application files and database data.
- **Immich:** Review release notes and migration requirements. Back up application data and PostgreSQL before risky upgrades.
- **PostgreSQL:** Apply minor updates deliberately. Treat major-version upgrades as separate migration projects.
- **Vaultwarden:** Confirm persistent data is protected before updating.
- **Monitoring applications:** Verify that Prometheus, Grafana, Node Exporter, and Uptime Kuma continue collecting or reporting the expected information.
- **Ollama and Open WebUI:** Review model compatibility, application changes, and persistent data requirements before updating.

Major-version upgrades are planned separately from routine maintenance.

## 5. Storage Maintenance

Storage reliability is a priority because multiple drives contain important personal and family data.

### 5.1 Weekly Storage Checks

Perform a weekly review of:

- Available capacity on each mounted filesystem.
- Percentage of disk space consumed.
- Drive health and SMART information where supported.
- Filesystem or I/O errors in system logs.
- Unexpected changes in storage consumption.
- Availability of expected mounts.

Pay particular attention to the storage used by:

- Immich media.
- Nextcloud data.
- PostgreSQL and application databases.
- Docker persistent volumes.
- Jellyfin media.

Jellyfin media storage should be monitored for capacity even though it is excluded from the Seagate backup.

### 5.2 Storage Health

Investigate warnings or unexpected changes rather than waiting for the next maintenance window.

Examples include:

- SMART health warnings.
- Increasing reallocated or pending sectors.
- I/O errors or filesystem errors.
- Unexpected drive disconnections.
- Filesystems becoming read-only.
- Storage mounts failing after a reboot.

Do not assume a drive is healthy simply because it remains mounted.

### 5.3 Capacity Management

Review storage growth over time, especially for services that continuously generate data.

If a filesystem approaches capacity:

1. Identify which directories or services are consuming space.
2. Determine whether the growth is expected.
3. Review logs, databases, media, and temporary files.
4. Address the cause before deleting data.
5. Verify that the service continues functioning afterward.

Do not manually delete application data or Docker volumes as a routine capacity-management measure.

## 6. Backup Maintenance

The Seagate external drive serves as the offline master copy for important homelab data.

It is manually connected and synchronized rather than continuously mounted or updated by an automated backup job.

### 6.1 Monthly Synchronization

Perform a manual Seagate synchronization once per month.

The general procedure is:

1. Connect the Seagate drive.
2. Verify that the expected source and destination filesystems are mounted.
3. Confirm that the destination is the correct Seagate filesystem.
4. Review available capacity.
5. Run an `rsync` dry run.
6. Review the proposed additions, updates, and deletions.
7. Perform the synchronization after confirming the changes are expected.
8. Verify the resulting backup.
9. Safely unmount and disconnect the drive.

The synchronization uses `rsync` to maintain the latest copy of the selected data. Deletions on the source are propagated to the destination, so the dry run must be reviewed before execution.

The Seagate drive uses exFAT. Synchronization should account for its metadata limitations rather than assuming Linux ownership, permissions, ACLs, and extended attributes are preserved.

Jellyfin media is excluded from the Seagate synchronization.

### 6.2 Additional Backups

Perform additional backups when:

- Preparing for a risky application upgrade.
- Performing a database migration.
- Making significant changes to important application data.
- Changing storage arrangements.
- Performing a major system reconfiguration.

PostgreSQL logical dumps must be included for database-backed applications. A copy of application files alone is not a complete database backup.

### 6.3 Backup Verification

A completed synchronization should not automatically be considered a verified backup.

Check that:

- Expected directories and files are present.
- No unexpected synchronization errors occurred.
- Database dumps were created successfully.
- Important configuration and application data are included.
- The drive can be safely unmounted and disconnected.

Detailed backup and restoration procedures are maintained in `backups.md`.

## 7. UPS and Power Maintenance

The APC Back-UPS Pro BX1500M protects the homelab against power interruptions.

Balthasar acts as the NUT primary server, with Melchior configured as a secondary client.

### 7.1 Monthly UPS Checks

Once per month:

1. Check UPS status through NUT.
2. Confirm that the UPS reports normal online operation.
3. Review battery charge and estimated runtime.
4. Review reported load and input voltage.
5. Confirm that the NUT services are running.
6. Confirm that Melchior can still communicate with the NUT server.
7. Review logs for communication or battery warnings.

Investigate unexpected battery, runtime, or communication changes.

### 7.2 Annual Battery Self-Test

Perform an annual UPS battery self-test according to the manufacturer's instructions.

Review the result and replace the battery when its condition or runtime indicates that it is no longer reliable.

Do not perform an uncontrolled power-loss test as part of routine maintenance.

### 7.3 Power Event Review

After a power interruption or unexpected shutdown:

- Confirm both Proxmox hosts boot correctly.
- Verify that the NUT services are operating.
- Confirm that VMs and containers have started as expected.
- Check application health and storage mounts.
- Review system logs for filesystem or database recovery errors.

## 8. Network and Security Maintenance

Network and security configuration is reviewed quarterly.

The goal is to ensure that the environment remains accessible through intended paths without introducing unnecessary exposure.

### 8.1 Quarterly Security Review

Review:

- UFW firewall policies and rules.
- Docker-related firewall behavior.
- Tailscale connectivity and authorized devices.
- Cloudflare Tunnel configuration.
- Publicly reachable services.
- LAN-only and tailnet-only service restrictions.
- Router port-forwarding configuration.
- DNS and AdGuard Home operation.
- Administrative access and exposed management interfaces.

Nextcloud is the intended publicly accessible application. Other services should remain restricted to their intended access paths.

### 8.2 Security Updates

Security advisories are reviewed throughout the month rather than only during quarterly reviews.

When a critical vulnerability affects deployed software:

1. Determine whether the affected service is exposed.
2. Review the severity and available remediation.
3. Prioritize an appropriate update or mitigation.
4. Back up important data before risky changes.
5. Verify the service and its intended access restrictions afterward.

Unexpected public exposure or unauthorized access is investigated immediately.

### 8.3 Access Review

Periodically review Tailscale devices and authorized users.

Remove access that is no longer required and verify that administrative services remain restricted to intended networks.

## 9. Monitoring Maintenance

Monitoring is divided between availability monitoring and infrastructure metrics.

### 9.1 Uptime Kuma

Uptime Kuma provides service availability monitoring and sends notifications through Telegram.

During normal operation:

- Respond to Telegram alerts.
- Investigate persistent service failures.
- Review monitor status after maintenance.
- Confirm that important services remain covered by appropriate monitors.

Uptime Kuma notifications are already configured through Telegram.

### 9.2 Prometheus

Prometheus collects infrastructure metrics.

Perform a weekly check to confirm:

- Expected scrape targets are available.
- Scrape errors are not accumulating.
- Metrics continue updating.
- Retention and storage usage remain reasonable.

A running Prometheus container does not guarantee that all configured targets are successfully reporting.

### 9.3 Grafana

Grafana provides dashboards for reviewing infrastructure health and resource trends.

Perform a weekly review of:

- CPU utilization.
- Memory consumption.
- Disk usage and filesystem capacity.
- Network activity.
- Resource trends that may indicate developing problems.

### 9.4 Future Monitoring Improvements

Additional alerting for critical disk capacity, sustained resource exhaustion, drive health warnings, and unavailable Prometheus targets should be considered as the monitoring environment develops.

These are desired improvements and should not be considered implemented until their alert rules and notification paths have been configured and tested.

## 10. Documentation and Configuration Maintenance

Documentation should be updated whenever significant infrastructure changes are made.

Examples include:

- Adding or removing hardware.
- Changing Proxmox VM or container configurations.
- Adding Docker services.
- Changing storage mounts or backup scope.
- Modifying network access or firewall rules.
- Changing UPS or NUT configuration.
- Replacing drives or changing hardware.

Keep public documentation free of credentials, private IP addresses, MAC addresses, disk UUIDs, serial numbers, and other sensitive infrastructure identifiers.

Configuration files and recovery instructions should remain consistent with the actual deployed environment.

Refer to the relevant inventory, architecture, and infrastructure documents rather than duplicating configuration details here.

## 11. Maintenance Records

Completed maintenance should be recorded in `maintenance-log.md`.

Record:

- Date of maintenance.
- Systems or services involved.
- Updates and version changes.
- Backup synchronization completion.
- Storage or hardware issues discovered.
- UPS and network maintenance performed.
- Problems encountered and their resolution.
- Deferred work requiring follow-up.

Only completed work should be recorded as completed. Planned maintenance and future improvements should be identified separately.

## 12. Related Documentation

| Document | Purpose |
|---|---|
| `backups.md` | Backup scope, synchronization, and restoration procedures |
| `melchior-rebuild.md` | Melchior host reconstruction |
| `balthasar-rebuild.md` | Balthasar host reconstruction |
| `troubleshooting.md` | Diagnosis and resolution of operational problems |
| Infrastructure documentation | Proxmox, Docker, storage, networking, and security configuration |
| Inventory documentation | Hardware and software inventory |
| Architecture documentation | System design and architectural decisions |
| `maintenance-log.md` | Chronological maintenance history |

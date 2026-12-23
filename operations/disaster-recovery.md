# Disaster Recovery

## 1. Purpose

This document defines the disaster recovery strategy for the homelab. It describes how the environment would be restored following a major hardware failure, data loss event, or complete infrastructure outage.

The homelab currently uses a rebuild-based recovery model rather than virtual machine image restoration. If the primary Proxmox host fails, the environment must be recreated using infrastructure documentation, Docker Compose configurations, and data stored on the external Seagate drive.

The primary recovery objective is to restore essential family services and infrastructure while maintaining the integrity of application data.

**Recovery Time Objective (RTO): 48 hours.**

This is the target time to restore essential services following a complete infrastructure failure. It has not yet been validated through a full recovery exercise and depends on acquiring replacement hardware.

## 2. Recovery Architecture

### 2.1 Recovery resources

The recovery strategy relies on three primary resources.

| Resource | Purpose | Recovery role |
|---|---|---|
| GitHub | Documentation and deployment configurations | Rebuild infrastructure |
| Seagate 5 TB external drive | Offline copy of selected application data and database dumps | Restore persistent data |
| Apple Passwords | Independent credential and recovery information | Recover access to services and secrets |

Vaultwarden remains the primary self-hosted password manager. Apple Passwords provides an independent credential recovery path if Vaultwarden becomes unavailable.

### 2.2 GitHub as the infrastructure recovery reference

The homelab documentation and deployment configurations are maintained in GitHub so they remain accessible if the physical homelab is destroyed.

The repository is intended to contain:

- Hardware inventory and architecture documentation.
- Proxmox host and VM configuration documentation.
- Docker deployment and Compose configurations.
- Storage architecture and mount configuration.
- Networking and network security documentation.
- Operational procedures and troubleshooting guidance.
- Backup and disaster recovery procedures.

GitHub provides the information needed to reconstruct the environment, but it does not replace application data backups or secret management.

Plaintext credentials, private keys, and `.env` files must not be committed to a public repository.

### 2.3 Seagate offline recovery copy

The Seagate external drive provides a manually maintained offline copy of selected homelab data.

It contains:

- Immich media from Passport storage.
- Nextcloud data from Samsung storage.
- Additional data from Micron storage.
- PostgreSQL logical database dumps.
- Encrypted copies of machine-level secrets and environment files.

Jellyfin media is intentionally excluded.

The Seagate uses exFAT and is kept disconnected when backups are not being performed. It is stored in the same room as the homelab.

The backup retains the latest synchronized state rather than historical versions. Consequently, deleted files and overwritten versions cannot necessarily be recovered.

## 3. Recovery Objectives

### 3.1 Recovery Time Objective

The target recovery time for a complete infrastructure failure is 48 hours.

This target assumes:

- Compatible replacement hardware can be acquired.
- The GitHub repository is accessible.
- The Seagate drive remains functional and available.
- Required credentials can be recovered.
- The infrastructure can be rebuilt using documented procedures.

The recovery target is aspirational until a full rebuild has been completed and timed.

### 3.2 Recovery Point Objective

The Recovery Point Objective is determined by the most recent successful manual backup to Seagate.

There is currently no automated backup schedule. Therefore, the amount of potentially lost data depends on how much time has passed since the last successful backup.

For example, if the most recent successful backup occurred two days before a failure, changes made after that backup may be unrecoverable.

The RPO is therefore variable rather than a guaranteed fixed interval.

### 3.3 Recovery priorities

Services are restored in the following order.

| Priority | Infrastructure or service | Reason |
|---|---|---|
| 1 | Network infrastructure and DNS | Required for connectivity and service discovery |
| 2 | Proxmox and `docker-main` | Provides the primary virtualization and application environment |
| 3 | Vaultwarden | Restores access to stored credentials |
| 4 | Nextcloud and Immich | Restores essential family files and photos |
| 5 | Remaining Docker services | Restores secondary applications |
| 6 | Jellyfin and local AI | Lower priority; media library is expendable |

The priority order reflects service importance rather than technical deployment dependencies. Services may need to be deployed in a different order when one application depends on another.

## 4. Complete Proxmox Host Failure

### 4.1 Scenario

The primary Proxmox host, `melchior`, becomes permanently unavailable due to hardware failure.

There are currently no Proxmox VM backups available for direct restoration. The recovery process therefore requires rebuilding the virtualization environment.

A replacement host with similar hardware capabilities must be acquired. No dedicated spare Proxmox hardware is currently maintained.

### 4.2 Recovery procedure

1. Acquire compatible replacement hardware.
2. Install Proxmox VE.
3. Configure the host networking and management access.
4. Recreate the required storage configuration.
5. Recreate the `docker-main` VM using documented specifications.
6. Recreate the `ollama` VM using documented specifications.
7. Recreate any additional infrastructure required by the environment.
8. Restore the storage devices and mount configurations.
9. Reestablish NFS exports and client mounts.
10. Verify connectivity between the hosts and VMs.
11. Continue with Docker service recovery.

The infrastructure documentation serves as the primary reference for VM specifications, storage assignments, network configuration, and service dependencies.

### 4.3 Recovery considerations

Because VM backups do not exist, the original VM disks and their configurations cannot be directly restored.

The following must be reconstructed:

- VM CPU and memory allocations.
- Virtual disk configuration.
- Network interfaces and bridges.
- Storage assignments.
- Filesystem mounts.
- NFS exports and client configuration.
- Operating system installations.
- Docker installation and service deployments.

The documentation should be maintained whenever significant infrastructure changes are made so it remains an accurate reconstruction reference.

## 5. Docker Environment Recovery

### 5.1 Scenario

The `docker-main` VM becomes unavailable or must be recreated following a host failure.

Docker services are reconstructed using the Compose configurations maintained in GitHub.

### 5.2 Recovery procedure

1. Recreate the Ubuntu VM using the documented specifications.
2. Install Docker Engine and Docker Compose.
3. Restore the required storage mounts.
4. Retrieve the Compose configurations from GitHub.
5. Recover encrypted environment files and service secrets from Seagate.
6. Recreate the required Docker networks and persistent directories.
7. Deploy services in dependency order.
8. Restore application databases and persistent application data.
9. Verify container health and application functionality.

Docker volumes and bind-mounted directories must be restored separately from Compose configurations.

A Compose file describes how a service is deployed; it does not contain the service's persistent application data.

### 5.3 Configuration and secrets recovery

The environment depends on credentials, environment variables, API keys, and other machine-level secrets.

These are currently stored on the machines themselves. The planned recovery process includes creating encrypted copies of the necessary `.env` files and other secrets and storing them on Seagate.

The encryption recovery password must remain accessible independently of the homelab through Apple Passwords.

Before relying on this procedure, the encrypted backup must be tested by decrypting it on a separate system without depending on Vaultwarden.

Plaintext secrets must not be committed to GitHub.

## 6. Storage Recovery

### 6.1 Scenario

One or more active storage devices fail or become unavailable.

The recovery process depends on the Seagate copy of the affected data.

### 6.2 Recovery procedure

1. Identify the failed storage device and affected applications.
2. Replace or repair the storage device.
3. Recreate the required filesystem.
4. Restore the filesystem mount configuration.
5. Connect and mount the Seagate.
6. Restore the corresponding data.
7. Reconstruct Linux ownership and permissions where required.
8. Verify the data and dependent applications.

### 6.3 Filesystem considerations

The Seagate uses exFAT, which does not natively preserve all Linux filesystem metadata.

In particular, ownership, permissions, ACLs, extended attributes, and hard links cannot be assumed to survive the backup and restoration process.

After restoring data, required ownership and permissions must be reapplied according to the service configuration.

The backup process should be tested with representative files and directories before it is treated as a reliable full recovery procedure.

### 6.4 NFS recovery

The `ollama` VM acts as the NFS server for the Samsung and Jellyfin storage locations.

The `docker-main` VM mounts these exports for use by Docker services.

If the NFS server must be rebuilt:

1. Restore or recreate the storage filesystems.
2. Recreate the NFS export directories.
3. Restore the export configuration.
4. Verify that the authorized client can access the exports.
5. Recreate the NFS client mounts on `docker-main`.
6. Verify application access to the mounted data.

Jellyfin media is not included in the Seagate backup and is treated as expendable.

## 7. PostgreSQL Recovery

### 7.1 Scenario

The PostgreSQL container or its persistent database storage becomes unavailable.

Database recovery relies on logical dumps created with `pg_dump` before the Seagate synchronization process.

### 7.2 Recovery procedure

1. Recreate the PostgreSQL container using its documented Compose configuration.
2. Restore the required PostgreSQL configuration.
3. Create or prepare the target database.
4. Retrieve the corresponding database dump from Seagate.
5. Restore the dump using `pg_restore`.
6. Verify database ownership and permissions.
7. Reconnect the dependent application.
8. Test application functionality.

Example restoration command:

```bash
pg_restore -U <database-user> \
  -d <database-name> \
  <database-name>.dump
```

The actual restoration command must reflect the database's authentication, ownership, and target database configuration.

### 7.3 Database validation

A successful dump file does not guarantee that the application will work after restoration.

The recovery process should include:

- Confirming that the database archive is readable.
- Confirming that PostgreSQL starts successfully.
- Verifying the restored database and required roles.
- Checking application database connectivity.
- Testing normal application functionality.

Nextcloud and Immich are particularly important because their application data and database contents must remain consistent.

## 8. Application Recovery

### 8.1 Vaultwarden

Vaultwarden is restored before other application services because it provides access to stored credentials.

Recovery requires its persistent application data, deployment configuration, and required secrets.

Apple Passwords provides an independent credential recovery path if Vaultwarden is unavailable.

### 8.2 Nextcloud

Nextcloud recovery requires:

- Docker Compose configuration.
- Environment variables and secrets.
- PostgreSQL database restoration.
- Persistent Nextcloud application data.
- Required storage mounts.
- Redis configuration.
- Reverse proxy and network configuration.

After restoration, verify that users can authenticate and access their files.

### 8.3 Immich

Immich recovery requires:

- Docker Compose configuration.
- Environment variables and secrets.
- PostgreSQL database restoration.
- Persistent Immich application data.
- Passport media restoration.
- Required permissions and storage mounts.

After restoration, verify that the application can access its media and that existing photos and albums are available.

### 8.4 Remaining applications

Remaining Docker services are restored after the essential family services.

These include monitoring, media management, messaging, and other supporting applications.

Their restoration depends on the availability of their Compose configurations, persistent data, environment files, and external dependencies.

## 9. Network and Remote Access Recovery

Network infrastructure and DNS are the first recovery priority.

The recovery process includes:

1. Restore router connectivity.
2. Restore the documented LAN configuration.
3. Reestablish AdGuard Home and DNS services.
4. Restore DHCP configuration where applicable.
5. Reapply documented firewall rules.
6. Reestablish Tailscale connectivity.
7. Restore reverse proxy configuration.
8. Verify local and remote service access.

Network recovery must preserve the existing security model, including restrictions on publicly exposed services and the intended separation between LAN, Tailscale, and public access.

Do not assume that restoring Docker services automatically restores their network exposure or access controls.

## 10. Physical Disaster Recovery

### 10.1 Scenario

The homelab experiences a physical disaster, such as fire, flooding, or theft.

The Seagate is stored in the same room as the homelab. Therefore, it may be lost in the same incident.

The current backup architecture does not provide geographic separation.

### 10.2 Recovery limitations

If both the active infrastructure and Seagate are destroyed, recovery depends on what remains accessible through GitHub and independent credential storage.

GitHub can provide infrastructure documentation and deployment configurations, but it cannot recreate application data that was not backed up elsewhere.

Apple Passwords provides access to independently stored credentials, but it does not replace the Seagate application data backup.

An off-site backup would be required to protect against a complete loss of the home environment.

## 11. Data Exclusions

Jellyfin media is intentionally excluded from the disaster recovery strategy.

The library is considered expendable and can be rebuilt after infrastructure recovery.

The following are therefore not recovery requirements:

- Restoring the original Jellyfin media library.
- Preserving the original media download history.
- Recovering the original media directory structure.

Jellyfin can be redeployed after essential infrastructure and family services have been restored.

## 12. Recovery Testing and Maintenance

The recovery strategy depends heavily on documentation and manual procedures.

To ensure that the environment can actually be reconstructed, the following activities should be performed periodically:

- Review infrastructure documentation after configuration changes.
- Confirm that the GitHub repository contains the current deployment configurations.
- Verify that the Seagate backup completes successfully.
- Validate PostgreSQL dump archives.
- Test decryption of the secrets backup independently of Vaultwarden.
- Test restoration of representative files.
- Perform a test PostgreSQL restoration in a separate environment.
- Review VM specifications and storage assignments.
- Verify that network and firewall recovery instructions remain accurate.

A full rebuild exercise should eventually be performed to establish whether the 48-hour RTO is achievable.

Recovery testing must not overwrite production data.

## 13. Known Risks and Limitations

| Risk | Current condition | Impact |
|---|---|---|
| Proxmox host failure | No VM backups | Requires complete rebuild |
| Replacement hardware | No spare host | Recovery depends on acquiring hardware |
| Application data loss | One planned secondary copy | Data depends on Seagate availability |
| Backup frequency | Manual | RPO is variable |
| Backup retention | Latest state only | Deleted or overwritten files may be unrecoverable |
| Secret recovery | Planned encrypted Seagate copies | Must be implemented and tested |
| Physical disaster | Seagate stored in same room | Both primary and secondary copies may be lost |
| Filesystem metadata | Seagate uses exFAT | Linux permissions and ownership must be reconstructed |
| Jellyfin media | Excluded | Library must be rebuilt |
| Recovery time | 48-hour target | Not yet validated |

## 14. Recovery Strategy Summary

The homelab uses a rebuild-based disaster recovery strategy.

GitHub provides the infrastructure documentation and deployment configurations required to recreate the environment. The Seagate provides an offline copy of selected application data, PostgreSQL dumps, and planned encrypted secrets backups. Apple Passwords provides an independent credential recovery path.

If the primary Proxmox host fails, replacement hardware must be acquired and the environment rebuilt. Essential infrastructure and family services take priority, while Jellyfin media and local AI are restored last.

The primary objective is to restore essential services within 48 hours while accepting that the recovery point depends on the last successful manual backup.

The strategy prioritizes documented infrastructure, recoverable application data, independent credential access, and a repeatable rebuild process over direct VM image restoration.

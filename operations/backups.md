# Backup and Recovery Operations

## 1. Purpose

This document defines the backup strategy, procedures, verification steps, and recovery considerations for the homelab.

The primary backup destination is a manually connected 5 TB Seagate external drive. It serves as an offline copy of the important homelab data, updated periodically by the administrator.

The backup process is intentionally manual. It uses `rsync` for file synchronization and PostgreSQL logical dumps for database backups.

The Seagate is intended to retain the latest state of the selected source data, rather than historical versions.

> **Current limitation:** Backups are not automated or scheduled. The Seagate is the only planned secondary copy, so the age of the most recent successful backup determines how much data could be lost in a storage failure.

## 2. Backup Architecture

### 2.1 Backup destination

| Property | Configuration |
|---|---|
| Device | Seagate external drive |
| Capacity | 5 TB |
| Filesystem | exFAT |
| Connection | Manually connected |
| Backup method | `rsync` |
| Database method | PostgreSQL `pg_dump` |
| Retention | Latest synchronized copy |
| Automation | None |
| Availability | Offline when disconnected |

The Seagate is kept disconnected when backups are not being performed. This reduces its exposure to accidental modification, application failures, and threats affecting the running server environment.

### 2.2 Backup sources

The following storage locations are included in the backup plan:

| Source | Contents | Backup destination |
|---|---|---|
| Passport | Immich media | Seagate |
| Samsung | Nextcloud files and associated stored data | Seagate |
| Micron | Additional stored data | Seagate |
| PostgreSQL | Application databases | Seagate database dump directory |
| Jellyfin storage | Movies, television, and music | Excluded |

Jellyfin media is intentionally excluded because of its size and the separate storage role it serves.

The PostgreSQL databases must be exported separately using database-aware backup procedures. Copying a live PostgreSQL data directory with `rsync` is not a substitute for a consistent database backup.

### 2.3 Latest-state retention

The Seagate is maintained as a mirror of the selected source data:

- New files are copied to the Seagate.
- Modified files replace their previous copies.
- Files deleted from a source are removed from the corresponding Seagate backup.
- Previous file versions are not retained.

The synchronization process uses `rsync --delete` to remove destination files that no longer exist in the source.

**Important:** This is synchronization, not versioned backup. Accidental deletion, corruption, or unwanted modifications can propagate to the Seagate during the next synchronization. The dry-run and verification steps below are therefore mandatory.

## 3. Filesystem Considerations

The Seagate uses exFAT, which is compatible with multiple operating systems but does not provide the same Linux filesystem features as ext4.

In particular, exFAT does not natively preserve Linux ownership, permissions, ACLs, extended attributes, or hard links.

This has several consequences:

- Do not assume that an `rsync` copy to exFAT preserves the original Linux filesystem metadata.
- Do not rely on the Seagate alone to recreate application directory ownership and permissions.
- Preserve important Docker Compose files, configuration, and deployment documentation separately.
- Database dumps must be restored through PostgreSQL rather than copied into a live database directory.
- Validate the behavior of symlinks and other special files before relying on the backup.

The Seagate is primarily a data-recovery copy. Rebuilding the Linux service environment may require recreating permissions, mounts, containers, and configuration.

## 4. Backup Procedure

### 4.1 Preparation

Before beginning a backup:

1. Connect the Seagate to the appropriate host.
2. Identify the drive using `lsblk -f`.
3. Confirm its filesystem and mount point.
4. Confirm that the expected source filesystems are mounted.
5. Check available space on the Seagate.
6. Confirm that the destination directory is the intended Seagate location.

Useful commands:

```bash
lsblk -f
findmnt
df -h
```

Do not begin synchronization if the Seagate is not mounted correctly or an expected source filesystem is missing.

This is particularly important for NFS-backed storage. A missing NFS mount could otherwise cause a backup command to read an empty local mount directory instead of the intended data.

### 4.2 PostgreSQL database dumps

PostgreSQL databases must be exported before file synchronization.

The intended method is `pg_dump`, producing a PostgreSQL custom-format dump that can later be restored with `pg_restore`.

A general command pattern is:

```bash
docker exec <postgres-container> \
  pg_dump -U <database-user> \
  -d <database-name> \
  -Fc \
  > <backup-directory>/<database-name>.dump
```

The actual container name, database name, database user, and output directory must be verified against the deployed Compose configuration.

Run this for each PostgreSQL database that needs protection, including the databases used by Nextcloud and Immich.

After each dump:

- Check the command's exit status.
- Confirm that the output file exists and is nonempty.
- Record the dump date.
- Keep the dump on the Seagate as part of the latest-state backup.

A failed dump must not be treated as a successful backup.

Example verification:

```bash
ls -lh <backup-directory>/
```

A stronger validation is to inspect the dump with PostgreSQL's restore utility:

```bash
pg_restore --list <database-name>.dump
```

This checks that PostgreSQL can read the dump's archive structure. It does not replace a full test restore.

### 4.3 File synchronization with rsync

Use `rsync` to synchronize each included source directory with its corresponding Seagate destination directory.

The final command options must account for the Seagate's exFAT filesystem. In particular, Linux ownership and permission preservation cannot be assumed.

A general synchronization pattern is:

```bash
rsync -rt --delete --dry-run \
  <source-directory>/ \
  <seagate-destination>/
```

Review the proposed changes before executing the real synchronization.

Once the dry run has been checked:

```bash
rsync -rt --delete \
  <source-directory>/ \
  <seagate-destination>/
```

The trailing slash on the source directory means that its contents are synchronized into the destination directory.

Repeat this process for each included storage location.

**Do not run a synchronization command until both paths have been verified.** A mistaken source or destination combined with `--delete` can remove important data.

The example above is a starting point. The exact options should be validated against the actual filesystems and directory contents before being adopted as the permanent procedure.

### 4.4 Synchronization verification

After each synchronization:

- Confirm that `rsync` completed successfully.
- Review any reported errors.
- Confirm that the expected destination directories contain data.
- Check the Seagate's available space.
- Verify that the PostgreSQL dump files are present and readable.

For an additional comparison, a checksum-based dry run can identify content differences:

```bash
rsync -rcn --delete \
  <source-directory>/ \
  <seagate-destination>/
```

Checksum comparison is more resource-intensive than normal timestamp-based synchronization, but it provides a stronger content comparison.

Do not disconnect the Seagate while synchronization or verification is still running.

### 4.5 Safe disconnection

Once the backup has completed:

1. Confirm that all synchronization commands have finished.
2. Review the command output for errors.
3. Confirm that the database dumps are present.
4. Flush pending writes:

```bash
sync
```

5. Unmount the Seagate:

```bash
sudo umount <seagate-mount-point>
```

6. Confirm that it is no longer mounted:

```bash
findmnt <seagate-mount-point>
```

Only disconnect the drive after it has been safely unmounted.

## 5. Backup Frequency and Retention

Backups are performed manually and do not currently have an automated schedule.

The administrator is responsible for connecting the Seagate and updating it periodically.

| Item | Policy |
|---|---|
| Backup frequency | Manual, periodic |
| Database dumps | Created before synchronization |
| File synchronization | `rsync` |
| Deleted source files | Deleted from the Seagate copy |
| Modified source files | Replaced on the Seagate |
| Historical versions | Not retained |
| Offline storage | Seagate disconnected after backup |

The time since the last successful backup represents the potential recovery point. More time between backup runs means a greater amount of recent data could be lost.

## 6. Recovery Procedures

### 6.1 File recovery

For a file lost from an active storage device:

1. Connect and mount the Seagate.
2. Locate the corresponding backup directory.
3. Identify the required file or directory.
4. Copy the data back to the appropriate active storage location.
5. Verify the recovered files.

Because the Seagate retains only the latest synchronized state, it cannot recover files that were deleted from the source and subsequently removed from the Seagate.

### 6.2 PostgreSQL recovery

PostgreSQL recovery uses the logical dumps created during the backup procedure.

A custom-format dump can be restored with:

```bash
pg_restore -U <database-user> \
  -d <database-name> \
  <database-name>.dump
```

The target database must be prepared appropriately before restoration. The correct restoration process depends on whether the database is being recreated, overwritten, or restored into an existing PostgreSQL instance.

After restoration:

- Confirm that PostgreSQL starts successfully.
- Verify that the expected database exists.
- Confirm that the associated application can connect.
- Test the application's normal functionality.

Database restoration should be tested before it is needed in an actual failure.

### 6.3 Docker service recovery

If a Docker service must be rebuilt:

1. Restore its required persistent application data.
2. Restore its PostgreSQL database from the appropriate dump, if applicable.
3. Recover its Compose configuration and environment files.
4. Recreate the service using the documented deployment procedure.
5. Verify container health and application functionality.

The Seagate backup should not be assumed to contain every item needed to rebuild the Docker environment until configuration files, environment files, and secrets have been explicitly included and verified.

### 6.4 Storage device failure

If an active storage device fails:

1. Identify the affected filesystem and services.
2. Replace or repair the failed storage device.
3. Recreate the required filesystem and mount configuration.
4. Restore the corresponding files from the Seagate.
5. Reapply required Linux ownership and permissions.
6. Restore associated PostgreSQL databases where necessary.
7. Verify the applications that depend on the restored data.

Because exFAT does not preserve Linux ownership and permissions, these must be reconstructed as part of recovery.

## 7. Security and Operational Considerations

- Keep the Seagate disconnected except during backup and recovery operations.
- Do not expose the backup drive as a network share.
- Verify the source and destination before using `rsync --delete`.
- Keep database dumps protected because they may contain sensitive application data.
- Protect Compose environment files, credentials, and application secrets.
- Do not assume that a successful file copy guarantees a successful database backup.
- Do not disconnect the Seagate before pending writes have been flushed and the filesystem safely unmounted.

The offline design limits exposure to incidents affecting the active server environment, but it does not protect against physical loss, theft, or failure of the Seagate itself.

## 8. Recovery Testing

A backup is only useful if its contents can be recovered.

The following checks should be performed periodically:

- Confirm that the Seagate mounts correctly.
- Confirm that expected source directories exist on the backup.
- Inspect PostgreSQL dump archives with `pg_restore --list`.
- Perform a test restoration of PostgreSQL into a separate test database or environment.
- Restore a sample file to verify that file recovery works.
- Confirm that restored application data has appropriate ownership and permissions.

Testing should not overwrite production data.

## 9. Known Limitations

The current backup strategy has several limitations:

1. **Single secondary copy:** The Seagate is the only planned backup destination.
2. **Manual operation:** There is no scheduled backup or automated failure alert.
3. **No historical versions:** The latest-state synchronization overwrites modified files and removes deleted files.
4. **Database dependency:** PostgreSQL dumps must be created successfully before synchronization.
5. **Filesystem metadata:** exFAT cannot preserve all Linux filesystem metadata.
6. **Jellyfin exclusion:** Jellyfin media is not included in this backup.
7. **Recovery testing:** Full database and application restoration procedures still need to be validated.

These limitations should be understood when assessing the reliability of the homelab's data protection.

## 10. Related Documentation

- [Storage Inventory](../inventory/hardware.md)
- [Storage Architecture](../architecture/storage.md)
- [Storage Infrastructure](../infrastructure/storage.md)
- [Docker Infrastructure](../infrastructure/docker.md)
- [Proxmox Infrastructure](../infrastructure/proxmox.md)
- [Network Security](../infrastructure/network-security.md)

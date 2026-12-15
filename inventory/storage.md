## 3. Storage Hardware

| Device | Capacity | Role | Notes |
|---|---|---|---|
| Seagate One Touch | 5 TB nominal | Cold/offline master backup | exFAT filesystem |
| WD Passport | 1 TB nominal | Immich media storage | Previously experienced I/O errors |
| Samsung external drive | 1 TB nominal | Nextcloud storage | Device `/dev/sdd1` |
| Micron external drive | 1 TB nominal | Additional storage | Device `/dev/sdc1`; previous USB reset/I/O errors |
| NVMe | 256 GB | Proxmox host storage | Installed in ThinkCentre |

**Storage Design**

- Seagate: offline/cold master copy.
- WD Passport: primary Immich media storage.
- Samsung: Nextcloud data storage.
- Micron: additional storage; health requires verification.
- NVMe: Proxmox operating system and host storage.

**Important:** Drive assignments and mount paths should be verified before performing recovery or maintenance operations. Device names such as `/dev/sdb` can change across reboots.

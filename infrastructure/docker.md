# Docker Container Infrastructure

## Overview

Docker provides the containerization platform for deploying and managing applications across the homelab.

Docker Engine runs application containers, while Docker Compose is used to define, configure, and manage multi-container applications through declarative YAML configuration files.

Containerization allows applications to operate in isolated environments while sharing the underlying operating system kernel.

### Primary Responsibilities

- Application containerization and deployment
- Multi-container application orchestration
- Container networking
- Persistent data management
- Image and version management
- Container lifecycle administration
- Application environment configuration

---

## 1. Docker Engine

Docker Engine provides the runtime responsible for building, running, and managing containers.

### Core Components

| Component | Responsibility |
|---|---|
| Docker Daemon | Manages containers, images, networks, and volumes |
| Docker CLI | Provides command-line interaction with Docker |
| Docker Images | Provide the application templates used to create containers |
| Docker Containers | Run isolated application processes |
| Docker Networks | Enable communication between containers and external systems |
| Docker Volumes | Provide persistent storage for containerized applications |

Docker Engine is managed through the Docker CLI and Docker Compose.

---

## 2. Docker Compose

Docker Compose is used to define and manage multi-container applications through YAML configuration files.

Each Compose project describes the services, networks, volumes, environment variables, and dependencies required to deploy an application.

### Compose Configuration

Common configuration elements include:

| Configuration | Purpose |
|---|---|
| `services` | Defines application containers |
| `image` | Specifies the container image |
| `build` | Defines an image build configuration |
| `ports` | Maps container ports to host ports |
| `volumes` | Defines persistent storage and bind mounts |
| `environment` | Configures application environment variables |
| `networks` | Defines container network membership |
| `depends_on` | Defines service startup dependencies |
| `restart` | Controls container restart behavior |

### Configuration Management

Compose files are maintained alongside application configuration and deployment files.

Configuration conventions include:

- Use Docker Compose for repeatable deployments.
- Keep application configurations organized by service or project.
- Use explicit image versions rather than relying on the `latest` tag.
- Store sensitive environment variables outside publicly tracked configuration files.
- Document persistent volume mappings.
- Avoid unnecessary container privileges.
- Define restart policies appropriate to each workload.

---

## 3. Container Networking

Docker provides networking capabilities that allow containers to communicate with one another and external systems.

### Network Drivers

| Driver | Purpose |
|---|---|
| Bridge | Provides isolated container networking on a Docker host |
| Host | Allows a container to share the host network namespace |
| None | Disables container networking |
| Overlay | Enables networking across multiple Docker hosts when configured with a supporting orchestration environment |

### Networking Considerations

- Use dedicated Docker networks to organize application communication.
- Restrict unnecessary external port exposure.
- Use internal container communication where possible.
- Document port mappings and network dependencies.
- Consider host networking only when application requirements justify it.
- Coordinate Docker networking with host firewall policies.

External access to applications is managed through the network infrastructure and reverse proxy configuration.

Refer to `infrastructure/networking.md` for firewall rules, reverse proxy configuration, DNS, and remote access.

---

## 4. Persistent Storage

Container filesystems are generally ephemeral. Data that must survive container recreation or replacement requires persistent storage.

Docker supports persistent data through named volumes and bind mounts.

### Storage Methods

| Method | Description |
|---|---|
| Named Volumes | Docker-managed persistent storage |
| Bind Mounts | Maps an existing host filesystem path into a container |
| Temporary Filesystems | Provides non-persistent storage for runtime data |

### Storage Considerations

- Persist application data outside disposable container filesystems.
- Use bind mounts when explicit host filesystem control is required.
- Use named volumes when Docker-managed storage is appropriate.
- Maintain consistent directory structures.
- Ensure container processes have appropriate filesystem permissions.
- Verify storage availability before starting dependent applications.
- Document external storage dependencies.

Application-specific storage mappings are documented in their respective service files.

Refer to `infrastructure/storage.md` for filesystem mounts, NFS integration, and storage configuration.

---

## 5. Image Management and Versioning

Docker images provide the application environments used to create containers.

Images are obtained from container registries and used to deploy application workloads.

### Image Management Practices

- Use explicit image tags to control application versions.
- Avoid unpinned `latest` tags in production-like deployments.
- Review image updates before deploying them.
- Maintain awareness of image compatibility and breaking changes.
- Remove unused images when appropriate to reclaim storage.
- Verify application functionality after updates.

### Common Image Management Commands

List locally available images:

```bash
docker images
```

Pull an image:

```bash
docker pull <image>:<tag>
```

Inspect an image:

```bash
docker image inspect <image>:<tag>
```

Remove an unused image:

```bash
docker image rm <image>:<tag>
```

---

## 6. Container Lifecycle Management

Docker provides commands for managing container deployment, execution, monitoring, and removal.

### Common Administrative Commands

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

View container logs:

```bash
docker logs <container>
```

Follow container logs:

```bash
docker logs -f <container>
```

Inspect container configuration:

```bash
docker inspect <container>
```

View resource utilization:

```bash
docker stats
```

Restart a container:

```bash
docker restart <container>
```

Stop a container:

```bash
docker stop <container>
```

### Docker Compose Commands

Start services:

```bash
docker compose up -d
```

Stop services:

```bash
docker compose down
```

View service status:

```bash
docker compose ps
```

View service logs:

```bash
docker compose logs -f
```

Pull updated images:

```bash
docker compose pull
```

Recreate services using updated images:

```bash
docker compose up -d
```

Validate Compose configuration:

```bash
docker compose config
```

---

## 7. Security Considerations

Container security is managed through a combination of Docker configuration, host security controls, and application-level protections.

### Security Practices

- Avoid running containers with unnecessary elevated privileges.
- Restrict container capabilities where possible.
- Avoid exposing unnecessary ports.
- Protect environment files containing credentials and API keys.
- Use trusted container images.
- Keep Docker Engine and application images updated.
- Apply host firewall policies to control network access.
- Use read-only mounts when applications do not require write access.
- Review container configurations for unnecessary access to host resources.

Docker containers provide process isolation but should not be treated as a replacement for host-level security controls.

---

## 8. Operational Considerations

Docker is a core component of the homelab application infrastructure. Container availability and persistent storage directly affect hosted services.

Important considerations include:

- Monitor container health and resource consumption.
- Review logs when investigating application failures.
- Verify persistent storage mounts before deploying dependent services.
- Maintain backups of application data and Compose configurations.
- Validate Compose files before applying configuration changes.
- Review image updates before replacing running containers.
- Confirm service availability following deployments and restarts.

For ongoing maintenance and recovery procedures, refer to:

- `operations/backups.md`
- `operations/maintenance.md`
- `operations/disaster-recovery.md`
- `operations/troubleshooting.md`

---

## 9. Related Documentation

| Document | Purpose |
|---|---|
| `inventory/services.md` | Deployed service inventory |
| `architecture/overview.md` | Overall homelab architecture |
| `architecture/compute.md` | Compute architecture |
| `infrastructure/proxmox.md` | Virtualization infrastructure |
| `infrastructure/networking.md` | Network implementation |
| `infrastructure/storage.md` | Storage implementation |
| `services/` | Application-specific deployment documentation |

---

*Last reviewed: December 2026*

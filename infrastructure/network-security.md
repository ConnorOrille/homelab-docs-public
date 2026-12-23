# Network Security

## Overview

The homelab uses a layered network security model combining router-level filtering, host-based firewall policies, Docker network isolation, and private remote access through Tailscale.

The primary security objective is to keep self-hosted services accessible to trusted devices on the home network and authorized remote devices while limiting public exposure to explicitly intended services.

Nextcloud is the only application intentionally published to the public internet. It is exposed through Cloudflare Tunnel rather than traditional router port forwarding.

The network follows these principles:

- **Default-deny inbound traffic:** Unsolicited inbound connections are blocked unless explicitly permitted.
- **Private service access:** Internal applications are intended for LAN or Tailscale access.
- **Limited public exposure:** Only Nextcloud is intentionally published.
- **Layered filtering:** Router firewall, UFW, and Docker-specific firewall rules provide separate enforcement layers.
- **Container isolation:** Applications operate in separate Docker networks with restricted privileges.
- **No unnecessary external access:** Services are not intentionally exposed simply because they are listening on a host interface.

---

## 1. Network Access Architecture

The network has three primary access categories.

### 1.1 Home LAN Access

Trusted devices on the home network can access the homelab's internal services.

UFW explicitly permits inbound IPv4 traffic from the trusted home LAN through the primary network interface.

This is intentional. The objective is not to isolate the server from the home network, but to restrict access from untrusted networks while preserving normal household access to self-hosted applications.

Examples of internally accessible services include:

- Immich
- Jellyfin
- Nextcloud
- Vaultwarden
- Homepage
- Message Crate
- Media management applications
- Internal monitoring and administration interfaces

Individual application availability still depends on the service's listening configuration and firewall rules.

### 1.2 Remote Access Through Tailscale

Tailscale provides private remote access to the homelab without requiring conventional inbound router port forwarding.

The host firewall explicitly permits inbound traffic through the Tailscale interface.

Tailscale-related firewall allowances include:

- Inbound traffic through `tailscale0`.
- UDP connectivity on the designated Tailscale port.
- IPv4 and IPv6 Tailscale interface access.

This allows authorized tailnet devices to reach private services remotely without publishing those applications through Cloudflare or opening general-purpose WAN access.

Tailscale is used as the private remote-access mechanism rather than exposing administrative interfaces directly to the internet.

### 1.3 Public Access Through Cloudflare Tunnel

Nextcloud is the only intentionally public application.

Cloudflare Tunnel provides the external connection to Nextcloud through an outbound tunnel established by the `cloudflared` container.

The architecture does not require traditional inbound router port forwarding.

The public hostname directs visitors to the Nextcloud login page, where Nextcloud handles user authentication.

Other applications are not intentionally published through Cloudflare Tunnel.

In particular:

- Jellyfin remains private.
- Vaultwarden remains private.
- Immich remains private.
- Homepage remains private.
- Media management applications remain private.
- Administrative and monitoring interfaces remain private.

Cloudflare Tunnel is therefore used for a specific application rather than as a general-purpose public gateway to the homelab.

---

## 2. Router Security

The network uses a Verizon Fios G3100 router.

### 2.1 IPv4 Inbound Protection

The router has no manually configured inbound port-forwarding rules.

This prevents conventional unsolicited IPv4 WAN connections from being directed to internal services through configured port forwards.

The absence of port forwarding does not independently guarantee that every service is inaccessible from the internet. Router firewall behavior, UPnP, IPv6, and other exposure mechanisms must also be considered.

### 2.2 IPv6 Configuration

IPv6 is enabled on the router.

The WAN receives a delegated IPv6 prefix through DHCPv6-PD, and the LAN uses stateless IPv6 address configuration.

Because IPv6 devices can receive globally routable addresses, IPv6 inbound filtering was explicitly reviewed rather than assuming that IPv4 protections also apply.

The G3100 is configured with:

- IPv6 firewall security level: **Normal Security**
- Unsolicited inbound IPv6 traffic: **Blocked**
- Outbound IPv6 traffic: **Allowed**
- Remote IPv6 web administration: **Disabled**

The router's Normal Security policy is retained to block unsolicited inbound IPv6 connections while allowing normal outbound connectivity.

### 2.3 Router Administration

Remote administration from the WAN is disabled.

Both incoming IPv4 and IPv6 web management options are unchecked.

WAN-side ICMP echo responses and UDP traceroute responses are separately configurable. These diagnostic options do not enable remote router administration or automatically publish internal applications.

---

## 3. Host Firewall — UFW

The primary Docker host uses UFW as its host-based firewall.

### 3.1 Default Policies

The configured policies are:

| Direction | Default policy |
|---|---|
| Incoming | Deny |
| Outgoing | Allow |
| Routed/forwarded | Deny |

This establishes a default-deny inbound policy while allowing the server to initiate outbound connections and retrieve updates.

### 3.2 IPv4 Access Rules

Explicit IPv4 allowances support the intended network architecture:

- Trusted home LAN traffic is permitted through the primary network interface.
- Tailscale traffic is permitted through the Tailscale interface.
- UDP traffic for Tailscale connectivity is permitted.
- AdGuard Home DHCP traffic is permitted from the LAN.
- Specific Docker bridge traffic is permitted where required.

Additional forwarding rules support selected Docker network communication.

The LAN allowance is intentional and should not be removed as a blanket security measure. Internal application access is an explicit requirement of the homelab.

### 3.3 IPv6 Access Rules

IPv6 firewall policies were inspected independently.

The following policies are configured:

| Chain | Policy |
|---|---|
| INPUT | DROP |
| FORWARD | DROP |
| OUTPUT | ACCEPT |

The IPv6 UFW configuration permits:

- Established and related connections.
- Necessary ICMPv6 traffic, including neighbor discovery and error handling.
- Tailscale interface traffic.
- The designated UDP port for Tailscale connectivity.

There is no general inbound IPv6 LAN allowance in the current UFW user rules.

IPv4 LAN access is explicitly permitted. IPv6 LAN access is not separately opened by the current configuration.

This is intentional until a specific requirement for general IPv6 LAN service access is established.

---

## 4. Docker Network Security

Docker provides application-level network separation and additional filtering for published container ports.

### 4.1 Network Isolation

Most applications operate within their own Docker Compose networks.

Related applications share networks when necessary for communication.

Examples include:

- Nextcloud and its database and Redis services.
- Immich and its supporting database and Redis services.
- Sonarr, Radarr, and their respective application networks.
- Caddy and services configured to use its network.

Host networking is used selectively where required.

The following containers use host networking:

- Jellyfin
- AdGuard Home
- Cloudflared
- Maintainerr

Host networking is a deliberate configuration choice and means those applications use the host's network namespace rather than an isolated Docker bridge network.

### 4.2 Docker Firewall — IPv4

The Docker `DOCKER-USER` chain contains additional IPv4 filtering rules.

These rules include:

- Explicit allowances for Caddy traffic on TCP ports 80 and 443 and UDP port 443.
- A source-restricted allowance for Splunk management API access.
- A rule dropping other inbound connections to the Splunk management API.
- Acceptance of established and related traffic.
- A restriction dropping other non-LAN traffic arriving through the primary network interface.

Splunk management API access is restricted to an explicitly authorized LAN source.

The Caddy allowances are positioned before the general non-LAN drop rule. They permit matching traffic that reaches the host through the primary network interface; the router configuration and other network controls remain relevant to actual external reachability.

### 4.3 Docker Firewall — IPv6

IPv6 Docker firewall chains were inspected.

The inspected configuration showed:

- IPv6 INPUT policy: DROP.
- IPv6 FORWARD policy: DROP.
- An empty IPv6 `DOCKER-USER` chain.
- No explicit IPv6 forwarding accept rules in the inspected Docker forwarding chains.

Docker-published ports and host-networked services must still be considered alongside the host INPUT policy, because not all container traffic follows the same forwarding path.

The host firewall provides default-deny IPv6 inbound filtering.

---

## 5. Container Privilege and Isolation

Running containers were inspected for privileged execution, additional Linux capabilities, host namespace sharing, and device access.

### 5.1 Privileged Execution

All inspected running containers reported:

`Privileged=false`

No inspected container was running in privileged mode.

### 5.2 Linux Capabilities

All inspected containers reported:

`CapAdd=null`

No additional Linux capabilities were configured through Docker's `CapAdd` setting.

### 5.3 Host Namespace and Device Access

The inspection found:

- No host PID namespace sharing.
- No additional host devices passed into containers.
- No Docker socket mounts.
- No broad host-root directory mounts.

Host networking is used by selected services as documented above.

### 5.4 AppArmor and Seccomp

Docker reports the following security options:

- AppArmor: `docker-default`
- Seccomp: `builtin`
- Cgroup namespace: enabled

All inspected running containers reported the `docker-default` AppArmor profile.

These controls provide additional restrictions on container processes and system calls.

### 5.5 Writable Container Filesystems

All inspected containers currently use writable root filesystems.

`ReadOnlyRootfs=false`

This is retained to support application requirements and avoid breaking services that need writable temporary or runtime directories.

A read-only root filesystem remains a possible future hardening improvement for applications that support it.

---

## 6. Storage and Volume Permissions

Containers receive access to host storage through explicitly configured volume mounts.

The inspected mounts are generally limited to application configuration, application data, databases, downloads, and media directories.

Examples include:

- Nextcloud data and database storage.
- Immich media storage and supporting databases.
- Jellyfin media libraries.
- Sonarr and Radarr media-management directories.
- qBittorrent download and media directories.
- Vaultwarden application data.
- Splunk configuration and data volumes.

### 6.1 Read-Only Mounts

The Caddy configuration file is mounted read-only.

Other application configuration and data mounts are generally writable because the applications need to maintain their configuration, databases, metadata, or application state.

### 6.2 Media Storage Access

Media-management applications receive write access to their respective download and media directories.

qBittorrent has write access to downloads, movies, and television directories to support the existing download and import workflow.

Immich has access to multiple photo and archival storage directories.

These permissions are deliberate operational choices, although they represent areas where future least-privilege refinement could be considered.

No broad host filesystem mount was identified during the inspection.

---

## 7. SSH Administration

SSH is used for administrative access to the Docker host.

The current SSH configuration was inspected using the effective `sshd` configuration.

| Setting | Configured value |
|---|---|
| Permit root login | `prohibit-password` |
| Password authentication | `yes` |
| Public key authentication | `yes` |
| Keyboard-interactive authentication | `no` |
| Empty passwords | `no` |
| Maximum authentication attempts | `6` |

Administrative access currently uses SSH key authentication.

Password authentication remains enabled intentionally and has not been disabled as part of this audit.

Root password authentication is prohibited.

SSH remains subject to the host firewall's inbound access controls.

---

## 8. Public Service Security Boundary

Nextcloud is the only intentionally public application.

The public access path is:

`Internet → Cloudflare → Cloudflare Tunnel → Nextcloud`

The tunnel establishes an outbound connection, eliminating the need for a conventional inbound router port-forwarding rule.

Nextcloud presents its own login page and handles authentication.

The remaining applications are intended to remain within the private LAN or Tailscale access boundary.

This separation reduces the number of applications that need to be directly reachable from untrusted networks.

The public Nextcloud endpoint remains an externally accessible application and therefore requires ongoing attention to authentication, updates, account security, and application configuration.

---

## 9. Security Decisions and Trade-offs

The following decisions are intentional and should be preserved unless the network architecture changes.

| Decision | Reason |
|---|---|
| Permit trusted LAN IPv4 traffic | Preserve household access to self-hosted applications. |
| Permit Tailscale traffic | Provide private remote access without general WAN exposure. |
| Keep Nextcloud publicly accessible | Support external access to the self-hosted cloud. |
| Use Cloudflare Tunnel | Avoid conventional inbound router port forwarding. |
| Keep other services private | Reduce unnecessary public application exposure. |
| Retain IPv4 Docker filtering | Restrict non-LAN access and protect sensitive management interfaces. |
| Retain IPv6 default-deny policies | Protect globally addressed devices from unsolicited inbound connections. |
| Keep SSH key authentication | Use key-based administrative access. |
| Retain SSH password authentication | Preserve the current administrative configuration. |
| Avoid privileged containers | Reduce container access to host-level resources. |
| Retain application-specific writable volumes | Support normal application operation and storage workflows. |
| Retain writable container root filesystems | Avoid disrupting applications that require writable runtime paths. |

---

## 10. Audit Scope and Remaining Considerations

The following areas were inspected during this review:

- Router IPv4 port-forwarding configuration.
- Verizon G3100 IPv6 firewall security level.
- Router remote administration settings.
- UFW IPv4 and IPv6 policies.
- IPv6 INPUT and FORWARD chains.
- Docker IPv4 `DOCKER-USER` filtering.
- Docker IPv6 firewall chains.
- Published container ports and host listening sockets.
- Container networking modes.
- Container privileges and Linux capabilities.
- Container volume mounts.
- Docker AppArmor and Seccomp configuration.
- SSH effective configuration.

No privileged running containers, additional Docker capabilities, Docker socket mounts, or broad host-root mounts were identified.

This review does not constitute a penetration test or prove that every service is inaccessible from the public internet.

Areas that remain subject to ongoing review include:

- Nextcloud authentication, MFA, brute-force protection, and public sharing settings.
- Container and application update management.
- Backup integrity and restoration testing.
- Service-specific authentication and access controls.
- UPnP and other router mechanisms that could alter external reachability.
- IPv6 exposure testing from an external network.
- Least-privilege refinement of application storage mounts.

Security is treated as an ongoing operational responsibility rather than a one-time configuration task.

---

## 11. Security Posture Summary

The homelab uses a layered security model with distinct public, LAN, and private remote-access boundaries.

| Security area | Current configuration |
|---|---|
| Router inbound IPv4 | No manual port forwarding |
| Router inbound IPv6 | Normal Security; unsolicited inbound blocked |
| Router remote administration | Disabled |
| Host IPv4 inbound | UFW default deny |
| Host IPv6 inbound | UFW default DROP |
| Host forwarding | Default deny |
| LAN access | Explicitly permitted for trusted IPv4 LAN |
| Remote access | Tailscale |
| Public application | Nextcloud only |
| Public connection method | Cloudflare Tunnel |
| Docker privileged containers | None identified |
| Additional Docker capabilities | None identified |
| Docker socket mounts | None identified |
| AppArmor | `docker-default` |
| Seccomp | Built-in profile |
| SSH administration | Key-based access; password authentication retained |

The resulting architecture is designed to provide convenient private access to household services while limiting public exposure to the single application that requires it.

The guiding principle is **private by default, explicitly exposed when necessary, and protected through multiple independent security controls.**

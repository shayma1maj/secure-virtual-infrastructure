# Secure Virtual Infrastructure — VMware, pfSense, FreeNAS, Docker

Design, deployment and hardening of a small company network, fully virtualized on **VMware Workstation**: segmented zones behind a **pfSense** firewall, encrypted **ZFS** storage, a hardened Linux server running a **Docker** monitoring stack, a monitored Windows workstation, and remote access through **OpenVPN**.

Final project of the *Virtualization & Cloud* course at **ESPRIM** (engineering school, Tunisia), 2026. Team project; I designed and deployed the technical infrastructure.

## Architecture

```mermaid
flowchart LR
    NET((Internet)) --- WAN
    VPN[Remote user<br/>OpenVPN 10.10.50.0/24] -. UDP 1194 .-> WAN
    subgraph PF[pfSense firewall]
      WAN[WAN<br/>NAT]
      LAN[LAN<br/>10.10.20.254]
      OPT1[OPT1<br/>10.10.30.254]
      OPT2[OPT2<br/>10.10.40.254]
    end
    LAN --- W[Windows 10<br/>10.10.20.100<br/>workstation]
    OPT1 --- U[Ubuntu Server 22.04<br/>10.10.30.100<br/>Docker: nginx, Prometheus,<br/>node-exporter, Grafana]
    OPT2 --- F[FreeNAS<br/>10.10.40.100<br/>RAIDZ1, SMB, NFS]
```

| Zone | VMware network | Subnet | Machine | Role |
|---|---|---|---|---|
| WAN | VMnet8 (NAT) | DHCP | pfSense | Internet access |
| LAN | VMnet2 | 10.10.20.0/24 | Windows 10 (.100) | Workstations |
| OPT1 | VMnet3 | 10.10.30.0/24 | Ubuntu Server (.100) | Server and containers |
| OPT2 | VMnet4 | 10.10.40.0/24 | FreeNAS (.100) | Storage |
| VPN | OpenVPN tunnel | 10.10.50.0/24 | Remote clients | Remote work |

All traffic between zones goes through pfSense. Outbound NAT lets each zone reach the Internet without being reachable from outside.

## Firewall rules (least privilege)

| From | To | Action | Why |
|---|---|---|---|
| Windows (LAN) | Ubuntu | Block | A workstation cannot administer the server |
| Windows (LAN) | FreeNAS, Internet | Allow | File shares (SMB) and browsing |
| Ubuntu (OPT1) | Windows | Block | Server zone isolation |
| Ubuntu (OPT1) | FreeNAS, Internet | Allow | NFS mount and updates |
| FreeNAS (OPT2) | Windows, Ubuntu | Block | Storage stays passive |
| Internet (WAN) | Inside | Block | Nothing exposed except OpenVPN (UDP 1194) |
| VPN clients | 10.10.40.100:445 only | Allow | Remote users only reach the file share |

## Hardening per machine

- **Windows 10**: Sysmon (SwiftOnSecurity config), Defender real-time protection, inbound traffic blocked by default, logon and process-creation auditing.
- **Ubuntu Server 22.04**: SSH with keys only and root login disabled, iptables with a default DROP policy, auditd, rsyslog, fail2ban, ClamAV antivirus (tested with the EICAR file).
- **FreeNAS**: ZFS RAIDZ1 pool on 3 disks with encryption, group-based permissions per dataset, authenticated SMB share, NFS export limited to 10.10.30.0/24, snapshots.
- **Docker**: services reachable from the internal network only (DOCKER-USER iptables rule), non-root containers, hardened daemon; Docker Bench for Security score raised from 7 to 30.
- **OpenVPN**: certificate + username authentication, own CA (RSA 2048), AES-256-GCM with TLS key.

## Monitoring

`monitoring/` contains the Docker Compose stack deployed on Ubuntu: **nginx** (sample app, port 8080), **Prometheus** (scrapes every 15 s, port 9090), **node-exporter** (server metrics) and **Grafana** (port 3000, dashboard *Node Exporter Full*, ID 1860).

```bash
cd monitoring
docker compose up -d
```

## Test results

| From | To | Test | Result |
|---|---|---|---|
| Windows | Internet (8.8.8.8) | ping | OK, through pfSense NAT |
| Windows | Ubuntu | ping | Blocked |
| Windows | FreeNAS | ping | OK (TTL 63, routed by pfSense) |
| Windows | FreeNAS share | anonymous access | Denied |
| Ubuntu | Windows | ping | Blocked |
| Ubuntu | FreeNAS | NFS mount | OK, 35 GB mounted |
| VPN client | FreeNAS SMB (445) | Test-NetConnection | Allowed |
| VPN client | Ubuntu SSH (22) | Test-NetConnection | Blocked |
| VPN client | pfSense admin (80) | Test-NetConnection | Blocked |

## Tech stack

VMware Workstation · pfSense · OpenVPN · FreeNAS (ZFS) · Ubuntu Server 22.04 · Windows 10 · Docker Compose · Prometheus · Grafana · iptables · fail2ban · Sysmon

## Author

**Chaima Majdoub**, Data Science & AI engineering student at ESPRIM, Tunisia.

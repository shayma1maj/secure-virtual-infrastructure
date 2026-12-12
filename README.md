# Secure virtual infrastructure

Final project for the Virtualization & Cloud course at ESPRIM (2026). I did all of it myself: design, setup of every machine, and the tests.

The idea: simulate a small company network on one PC with VMware Workstation, split it into zones, and secure every machine.

## Machines and network

pfSense sits in the middle with 4 network cards, one per zone. Every packet going from one zone to another passes through it.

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
    LAN --- W[Windows 10<br/>10.10.20.100]
    OPT1 --- U[Ubuntu Server 22.04<br/>10.10.30.100<br/>Docker]
    OPT2 --- F[FreeNAS<br/>10.10.40.100]
```

| Zone | VMware net | Subnet | Machine |
|---|---|---|---|
| WAN | VMnet8 (NAT) | DHCP | pfSense |
| LAN | VMnet2 | 10.10.20.0/24 | Windows 10 (workstation) |
| OPT1 | VMnet3 | 10.10.30.0/24 | Ubuntu Server (server and containers) |
| OPT2 | VMnet4 | 10.10.40.0/24 | FreeNAS (storage) |
| VPN | tunnel | 10.10.50.0/24 | remote users |

## Firewall rules

Each zone only gets what it needs:

- Windows can reach FreeNAS, **not** the Ubuntu server. It can ping the Internet, but HTTP, HTTPS, FTP and Telnet going out of the LAN are blocked
- Ubuntu can reach FreeNAS (NFS) and the Internet, **not** Windows
- FreeNAS can't open connections to the other zones
- From the Internet, only the VPN port (UDP 1194) is open
- A VPN user can only reach the file share on FreeNAS (10.10.40.100:445), nothing else

![pfSense LAN rules](screenshots/pfsense-lan-rules.png)

## What's on each machine

**Windows 10:** Sysmon (SwiftOnSecurity config), Defender, firewall blocking inbound by default, audit of logons and process creation.

**Ubuntu Server:** SSH with keys only (no password, no root), iptables with DROP policy, auditd, rsyslog, fail2ban, ClamAV (tested with EICAR). Docker runs nginx, Prometheus, node-exporter and Grafana. The compose file is in [`monitoring/`](monitoring).

**FreeNAS:** encrypted RAIDZ1 pool on 3 disks, SMB share with login, NFS export only for 10.10.30.0/24, snapshots.

**OpenVPN on pfSense:** own certificate authority, a certificate and a password for each user, AES-256-GCM.

![OpenVPN server](screenshots/openvpn-server.png)

| FreeNAS encrypted pool | ClamAV detecting the EICAR test file |
|---|---|
| ![FreeNAS pool](screenshots/freenas-pool.png) | ![ClamAV](screenshots/clamav-eicar.png) |

## Tests

| Test | Expected | Result |
|---|---|---|
| Windows to Internet (ping 8.8.8.8) | OK | OK |
| Windows to Ubuntu (ping) | blocked | blocked |
| Windows to FreeNAS (ping) | OK | OK, TTL 63 so it goes through pfSense |
| Windows to FreeNAS share without login | refused | refused |
| Ubuntu to Windows (ping) | blocked | blocked |
| Ubuntu to FreeNAS NFS mount | OK | OK, 35 GB mounted |
| VPN to FreeNAS port 445 | OK | True |
| VPN to Ubuntu SSH (22) | blocked | False |
| VPN to pfSense web admin (80) | blocked | False |

VPN tests from my PC:

<img src="screenshots/vpn-tests.png" width="600" alt="VPN tests">

## Problems I ran into

- Docker doesn't go through the normal iptables INPUT chain, so my firewall rules on Ubuntu didn't apply to the containers. I had to add a rule in the `DOCKER-USER` chain instead.
- The pfSense package that exports VPN client configs wouldn't install, so I wrote the `.ovpn` file by hand.
- Encrypting the FreeNAS pool can't be done afterwards, I had to delete it and recreate it.
- My keyboard is AZERTY but the VM consoles were in QWERTY, which caused a lot of typos in commands at the beginning.

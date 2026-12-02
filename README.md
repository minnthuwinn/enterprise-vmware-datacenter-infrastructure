# IP-002 — Enterprise VMware Virtualization & Data Center Infrastructure

**Project type:** Anonymized production engineering case study

I designed, deployed, tested and maintained a VMware vSphere environment for a client, integrating clustered compute, shared iSCSI storage, redundant networking, a dedicated management network, monitoring and selected VM backups. The pre-existing Xen environment remained separate; this was not a Xen-to-VMware migration.

## Featured achievement

I performed two major VMware vSphere upgrades, from 6.7 to 7.0 and subsequently to 8.0, without observed production VM workload downtime, based on my operational experience. This is not a measured availability SLA or a claim of uninterrupted vCenter management access.

## Architecture at a glance

```mermaid
flowchart TD
    U["Upstream network"] --- F["MikroTik firewall pair - VRRP"]
    F --- N["Dual Cisco Nexus fabric - vPC"]
    N --- H["ESXi clusters - vDS and NIC teaming"]
    N --- S["Shared iSCSI storage"]
    C["vCenter - centralized management"] -.-> H
    H --- M["Separate host management - vSS"]
    I["Dedicated iDRAC interfaces"] --- M
    N -. Device management .-> M
    Z["Physical Zabbix monitoring server"] --- M
    B["Veeam - selected VM protection"] -. Logical backup scope .-> H
```

Generalized logical overview; backup network and storage destination are not depicted. See [architecture](docs/architecture.md).

| Layer | Engineering scope |
| --- | --- |
| Compute | Dell PowerEdge, ESXi, vCenter, two clusters, HA, DRS, vMotion |
| Network | Cisco Nexus vPC fabric, dual 10 GbE host uplinks, active/active VMware NIC teaming, VLAN segmentation |
| Gateway | MikroTik VRRP, firewall, NAT and inter-VLAN routing |
| Storage | Synology iSCSI, RAID 10, SSD cache and SSD-only LUN |
| Management | vSS, separate management switching, iDRAC |
| Operations | Dedicated Zabbix hardware, Veeam backup for selected VMs |

## Engineering documentation

- [Architecture and traffic separation](docs/architecture.md)
- [Virtualization and lifecycle](docs/virtualization.md)
- [Network design](docs/network-design.md)
- [Storage and resilience](docs/storage-design.md)
- [Commissioning and testing](docs/commissioning-and-testing.md)
- [Monitoring and backup](docs/monitoring-and-backup.md)
- [Enterprise operations and recovery runbook](docs/operations-runbook.md)
- [Lifecycle and upgrades](docs/lifecycle-and-upgrades.md)

## Evidence and confidentiality

This case study reflects first-hand experience as reported by its author. No production configurations, test logs, customer identifiers, exact VLAN IDs, addresses or storage capacities are included. Test execution and observed upgrade continuity are self-reported; results were not independently audited. No end-to-end availability guarantee or recovery time is claimed. The diagrams are generalized and intentionally do not disclose deployment-specific failure exposure.

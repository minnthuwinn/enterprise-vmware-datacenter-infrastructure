# Architecture and traffic separation

The environment uses centrally managed VMware clusters, a redundant physical data fabric, a separate management network and shared block storage. The earlier Xen environment remained independent.

```mermaid
flowchart TD
    F["VRRP firewall pair"] --- N1["Nexus fabric member A"]
    F --- N2["Nexus fabric member B"]
    N1 ---|vPC peer link| N2
    N1 ---|10 GbE| H["Representative ESXi host - vDS"]
    N2 ---|10 GbE| H
    N1 --- S["iSCSI storage - bonded interfaces"]
    N2 --- S
    H ---|Separate 1 GbE management| M["Management switch"]
    I["iDRAC interface"] --- M
    Z["Dedicated Zabbix hardware"] --- M
```

Logical representation only. Links are not a wiring diagram. Host uplinks use VMware native teaming, not a host-facing vPC or LACP bundle. Exact production interface mapping is omitted.

| Traffic class | Logical separation |
| --- | --- |
| VM workloads | Dedicated VLANs on data fabric |
| iSCSI | Dedicated storage VLAN |
| vMotion | Dedicated migration VLAN |
| Office and DMZ | Separate VLANs |
| ESXi management | vSS and separate management switching |
| Hardware management | Dedicated iDRAC interfaces |

Centralized vCenter manages both clusters. Device management interfaces connect to the management network. ESXi management and iDRAC are distinct functions; physical separation of management from data does not by itself prove complete security isolation.

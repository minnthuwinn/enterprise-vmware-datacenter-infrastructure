# Monitoring and backup

Zabbix runs on dedicated physical hardware connected to the management network. Monitoring covers the VMware environment, shared storage, gateway and switching infrastructure, and server hardware management. The design provides operational visibility outside the virtualized workload layer.

```mermaid
flowchart LR
    H["ESXi and vCenter"] -.-> Z["Dedicated Zabbix server"]
    N["Switches and firewalls"] -.-> Z
    S["Storage"] -.-> Z
    I["Server hardware management"] -.-> Z
```

Veeam runs on dedicated hardware and protects selected VMs. The engineer reports experience restoring VMs. Separate backup storage, off-site copies, immutability and recovery objectives are not claimed. Backup transport, target, retention and restore results are not disclosed. Monitoring is not itself a high availability mechanism.

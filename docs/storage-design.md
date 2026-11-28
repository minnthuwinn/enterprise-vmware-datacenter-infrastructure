# Storage and resilience

Shared Synology iSCSI storage provides VM datastores, ISO media storage and an SSD-only LUN. RAID 10 and SSD caching support the storage design. Storage traffic has a dedicated VLAN; the storage appliance uses NIC bonding.

Multiple iSCSI VMkernel adapters / multipathing were reported, but exact adapter counts, port binding, target path presentation and path-selection policy were not confirmed. NIC bonding is not equivalent to independent iSCSI paths. No claim of verified end-to-end storage path redundancy is made.

## Engineering trade-offs

RAID, SSD caching and storage networking address different requirements. RAID is not a backup, and SSD cache is not a resilience guarantee. Compute HA depends on accessible shared storage. Storage-system redundancy, independent backup destinations, recovery objectives and restore testing require their own design and evidence. No deployment-specific vulnerability or exact capacity is disclosed.

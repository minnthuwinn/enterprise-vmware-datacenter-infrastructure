# Virtualization and resource management

The environment uses Dell PowerEdge ESXi hosts organized into two clusters under one vCenter instance. The engineer designed and deployed the environment end to end.

- vSphere HA supports restarting affected VMs following qualifying host failures, subject to available resources and storage access.
- DRS supports workload placement and balancing; exact automation level is not documented.
- vMotion supports live VM migration and planned maintenance.
- vSS provides ESXi management connectivity on separate management switching.
- vDS provides workload, storage and migration connectivity through dual 10 GbE uplinks with active/active VMware NIC teaming.

The physical switching fabric uses vPC; ESXi uplinks do not use host-side vPC or LACP. The specific teaming load-balancing policy is not confirmed. See [lifecycle and upgrades](lifecycle-and-upgrades.md) for the major-version upgrade achievement.

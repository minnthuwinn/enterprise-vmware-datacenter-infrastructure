# Network design

## Gateway and switching

A MikroTik firewall pair uses VRRP for active/backup gateway operation. The gateway layer performs firewall filtering, NAT and inter-VLAN routing. Both gateways connect to the Nexus fabric and separate management switching. VRRP is not a claim of stateful session synchronization.

The Cisco Nexus pair uses vPC, with a separate peer-link and keepalive connectivity as reported by the engineer. Detailed interface wiring and protocol settings are intentionally omitted. Network commissioning included taking one Nexus switch offline to exercise redundancy.

## Host connectivity

ESXi hosts use dual 10 GbE data uplinks to the Nexus pair, with active/active VMware NIC teaming on the vDS. This is not host-side link aggregation. Management and iDRAC interfaces are separate from the production data uplinks.

Dedicated VLANs separate iSCSI, vMotion, customer VM workloads, office and DMZ traffic. Actual VLAN identifiers, addressing and firewall rules are omitted. VLAN segmentation alone does not establish security policy or complete isolation.

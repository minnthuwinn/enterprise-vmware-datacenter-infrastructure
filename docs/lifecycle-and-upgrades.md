# VMware lifecycle and major-version upgrades

```mermaid
flowchart LR
    A["vSphere 6.7"] --> B["vSphere 7.0"] --> C["vSphere 8.0"]
```

The engineer reports performing both successive major-version upgrades in production, with no observed production VM workload downtime. This is a first-hand operational account, not a measured SLA. It does not imply that vCenter management services were continuously accessible.

## Confirmed scope

- Two major-version transitions in successive years.
- Production VMware environment with HA, DRS and vMotion available.
- Experience performing host maintenance and live VM migration.

## Procedure details not yet confirmed

The exact vCenter and ESXi upgrade order, upgrade tooling, host evacuation sequence, compatibility checks, rollback plan, vDS and virtual hardware upgrades, and storage continuity procedure have not been confirmed. They are not presented as actions performed.

A general rolling-upgrade approach may include compatibility review, capacity checks, workload evacuation, maintenance mode and validation, but this is illustrative guidance rather than a reconstruction of the actual procedure.

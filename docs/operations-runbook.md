# Enterprise infrastructure operations and recovery runbook

**Illustrative operational checklist — not a record of completed production checks or a compliance attestation.** This checklist translates the engineering practices discussed in this portfolio into a reusable review framework. Frequencies, thresholds, maintenance windows, recovery objectives and approvals must be defined by the service owner.

## Routine health review

| Area | Review | Evidence to record |
| --- | --- | --- |
| Linux systems | CPU/load, memory pressure, filesystem capacity and inode usage, service status, recent errors and disk latency | Time, affected service, observed values, baseline comparison |
| VMware clusters | Host connectivity, alarms, HA/DRS status, available capacity and migration readiness | Cluster health, relevant events, resource headroom |
| Shared storage | Datastore capacity, latency, path state, iSCSI connectivity and array health | Affected datastore, observed latency and path status |
| Physical and virtual network | Link state, errors, uplink redundancy and management reachability | Relevant counters, affected traffic class, observed scope |
| Backup | Latest job result, last usable recovery point, repository capacity and alerts | Job identifier (internal record only), status, recovery point and action |
| Monitoring | Zabbix data freshness, trigger state, alert delivery and coverage | Alert timestamps, monitoring gaps and follow-up |

Example Linux read-only inspection commands, not an execution transcript:

```sh
uptime
free -h
df -h
df -i
systemctl --failed
journalctl -p err -n 50 --no-pager
iostat -xz 1 3
```

Some utilities require packages or permissions. Filesystem queries can block when remote mounts are unavailable; narrow the check to known responsive filesystems if a storage outage is suspected. Never expose raw output containing client identifiers.

## Incident triage

1. Record the symptom, affected services, business impact and last known healthy state.
2. Check monitoring, recent changes, host and service state before disruptive action.
3. Separate compute, storage, network, application and backup dependencies.
4. Compare evidence from healthy and affected components; identify the supported fault domain.
5. Select a reversible mitigation where possible, communicate impact, and verify service functionality.
6. Record observed findings, suspected mechanisms, confirmed cause where available, preventive actions and ownership.

The related [Linux/NFS incident case study](https://github.com/minnthuwinn/nginx-nfs-failure-isolation-case-study) demonstrates this approach in a real production incident.

## Backup and restore readiness

- Establish the required recovery point objective (RPO: acceptable data loss measured in time) and recovery time objective (RTO: target time to recover service) with the service owner.
- Review backup completion, retention, repository health and availability of recovery points. A successful backup job is not proof that the application can be restored.
- For an approved restore exercise, choose a recovery point appropriate to the incident; restore into an isolated environment when practical.
- Verify VM boot, storage and networking, application functionality and data consistency with the application owner. If a recovery point is unsuitable, evaluate an earlier point.
- Record the actual recovered data point, restore duration and service validation separately. Do not claim an RPO/RTO target was met without measurements and agreed requirements.
- Consider independent or immutable backups and periodic recovery exercises according to the organization's risk and recovery requirements.

The author has hands-on Veeam VM backup and restore experience, as documented in [monitoring and backup](monitoring-and-backup.md). This checklist is vendor-neutral guidance, not a claim of experience with other backup products or of any particular backup policy.

## Planned change and capacity review

Before an approved upgrade or maintenance event, assess compatibility, available cluster capacity for evacuated workloads, backup readiness, dependencies, rollback criteria and communications. After the change, validate cluster and service health, workload placement, monitoring and backup status. Maintain a record of exceptions and unresolved issues.

See [lifecycle and upgrades](lifecycle-and-upgrades.md) for the author's reported production upgrade experience. Exact historical procedures are not reconstructed here.

## Example operations evidence record

Use approved internal systems to record evidence. The following fields are a blank template, not a populated production record.

| Field | Entry |
| --- | --- |
| Review or incident reference | [internal reference] |
| Date and reviewer | [recorded internally] |
| Service scope and impact | [approved description] |
| Observations and measurements | [actual results] |
| Action and approval | [change or incident record] |
| Validation and outcome | [actual checks] |
| Follow-up owner and due date | [assigned internally] |

This framework can support operational documentation and audit evidence preparation, but does not establish PCI-DSS compliance, audit participation, or certification. No current client configuration, security weakness, customer information or production measurements are disclosed.

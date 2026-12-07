# Sentinel Migration and Portal Transition

Atlanta, USA (United States of America)

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS (open-source software) - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-07-27

----------

<details markdown>
<summary>References</summary>

- [Microsoft Sentinel in the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-defender-portal)
- [Transition your Sentinel environment to the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/move-to-defender)
- [Migrate to Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/migration)
- [Microsoft Sentinel documentation](https://learn.microsoft.com/en-us/azure/sentinel/)

</details>

[Back to the documentation hub](../index.md)

Sentinel capabilities and portal experiences evolve. Treat a portal transition,
security information and event management (SIEM) migration, or connector replacement as a controlled service change with an
inventory, parallel validation, responder training, and rollback plan.

Microsoft states that after **March 31, 2027**, Sentinel will no longer be
supported in the Azure portal and customers will be redirected to the Defender
portal. Sentinel is available there without Defender XDR or an E5 license, though
some Defender capabilities require additional services or licensing. Plan the
transition using the current Microsoft guidance rather than assuming both portal
experiences remain available indefinitely.

## Build the migration inventory

Inventory workspaces, connectors, data collection rules, tables, transformations,
retention, analytic rules, watchlists, threat intelligence, workbooks, notebooks,
playbooks, managed identities, role assignments, integrations, incidents, and
external runbooks. Map each item to an owner, dependency, test, target state, and
rollback action.

## Transition safely

1. Confirm current product guidance, supported migration paths, and portal
   availability for your region and tenant.
2. Export or version-control custom content and configuration before changing it.
3. Review the documented changes to permissions, privacy, customer-managed keys,
   incident correlation, and private networking; pilot representative workflows.
4. Run the old and new paths in parallel when the use case requires continuity.
5. Compare data freshness, rule results, incident behavior, role-based access control (RBAC), and cost.
6. Train responders on the selected portal and update runbooks before cutover.
7. Decommission old integrations only after evidence, retention, and recovery
   requirements are satisfied. Confirm which rollback options Microsoft supports
   for each change; don't assume that a portal transition can be reversed.

The transition guide notes that Azure Monitor Private Link supports private
ingestion, but Defender portal experiences cannot query workspace data when Log
Analytics query access is restricted to private endpoints. Assess this constraint
before onboarding and validate an approved network design.

## Set up the transition

1. Create a migration backlog mapping every workspace, connector, rule, workbook, playbook, identity, and responder runbook to an owner and target state.
2. Export or commit custom Sentinel content and record the current portal configuration, role assignments, and incident-routing settings.
3. Follow the documented prerequisites to onboard a pilot workspace and grant a small responder group the required roles.
4. Reconnect or validate each pilot connector, then test priority analytics, automation, and incident workflows against representative data.
5. Run the existing and target paths in parallel for the agreed review period and compare coverage, freshness, access, costs, and responder outcomes.
6. Approve cutover, train responders, update runbooks, and retain the rollback decision and evidence before decommissioning the old path.

## Acceptance criteria

- Required data reaches the expected tables with the expected schema and volume.
- Priority analytics and hunting queries return equivalent or intentionally
  improved results.
- Incidents retain correct entities, ownership, comments, and automation behavior.
- Privileged access, break-glass access, and audit trails are tested.
- Costs, retention, archive, exports, and legal obligations remain understood.

## Business example

> A security operations center (SOC) transitions Sentinel operations to the Defender portal. Before changing
> the responder workflow, it pilots high-severity incidents from Defender extended detection and response (XDR),
> Entra, and a third-party firewall. The team verifies that assignments, comments,
> playbook approvals, and incident status remain consistent, updates analyst
> runbooks, and retires the old queue only after a two-week parallel review.

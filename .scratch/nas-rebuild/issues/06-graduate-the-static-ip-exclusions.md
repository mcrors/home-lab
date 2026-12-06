Status: needs-info
Blocked by: 04

# 06: Drop lib-pi-04 and lib-pi-06 from the static IP exclusion

## Context

The Set Static IP play in `infra/playbooks/common.yaml` targets
`all_nodes:!nas:!pis_monitor_only`. The `nas` exclusion is permanent, since OMV
owns lib-pi-08's network. The `pis_monitor_only` one is temporary and covers two
hosts with different destinations:

- **lib-pi-04** currently serves DNS on 192.168.1.15, so moving it to its
  declared 192.168.1.237 would break every client pointed at it, including
  lib-pi-08. Rory's intent is to repurpose it as a cluster node once the
  cluster is back, at which point it joins `pis` and leaves the exclusion
  behind.
- **lib-pi-06** stays the off-cluster Prometheus host, but is to be brought
  into the same setup as the rest: root on SSD via `root_on_ssd`, and a static
  IP from the playbook.

Before this change, those two were already in scope and only escaped because
`net_interface` was undefined for them. That was an accident, not a design, and
is why the exclusion is now explicit.

## Acceptance

- Each host dropped from the negation as it graduates, not both at once
- lib-pi-04 moved into `pis`; its DNS role handed over first
- lib-pi-06 added to `root_on_ssd` before its root is migrated

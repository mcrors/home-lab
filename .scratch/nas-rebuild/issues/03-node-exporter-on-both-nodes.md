Status: ready-for-agent
Blocked by: 04

# 03: Scrape lib-pi-07 and lib-pi-08

## Context

Both hosts are in `all_nodes`, so `observability.yaml` will install
`node_exporter` on them and add them to the Prometheus scrape list without any
change to the repo. Neither has been run against them yet.

Prometheus runs off-cluster on `lib-pi-06`, which is currently powered down, so
the scrape-list half cannot be applied.

## Why needs-info

The `node_exporter` half could run now against the two nodes. Worth checking
with Rory whether to do it in two passes or wait and do the whole playbook once
lib-pi-06 is up.

## Acceptance

- `node_exporter` answering on both hosts
- Both appear as targets in Prometheus

### 2026-12-06 — the needs-info is answered, and one stale target removed

**One pass, after lib-pi-06 is up.** Rory's stated goal is to get things working
one at a time without creating future work, and he does not mind having no
metrics until the cluster is back. Running `node_exporter` now and the scrape
list later would be two passes over the same playbook for no benefit, so this
waits on issue 04 and then runs whole.

`prometheus.yml.j2` had a hardcoded `lib-hp-01.home:9100` target sitting outside
the inventory loop, left there because the old NAS was not an Ansible-managed
node. It is now a permanent scrape failure, so it is removed. Nothing replaces
it: `all_nodes` already contains `lib-pi-07.home` and `lib-pi-08.home`, verified
with `ansible-inventory --graph all_nodes`, so the existing loop covers both.

That means this ticket needs no repo change at all. It is a playbook run.

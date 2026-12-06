Status: needs-info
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

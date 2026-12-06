Status: ready-for-human

# 04: Power lib-pi-06 back on

## Context

`lib-pi-06` is the off-cluster Prometheus host. It is down, which blocks the
Prometheus half of issue 03 and means nothing in the lab is being scraped.

It is in `pis_monitor_only`, so it takes `common` and `node_exporter` but not
`set_static_ip` or the root-to-SSD migration. Rory's stated intent is to bring
it into the same setup as the others eventually: root on SSD and a static IP
from the playbook. That graduation is issue 06.

## Acceptance

- Host up and reachable
- Prometheus serving

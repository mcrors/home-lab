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

### 2026-12-06 — power it on and leave its network alone

Settled with Rory. Power the host on and change nothing else about it.

**Its DNS stays as-is.** Every scrape target in `prometheus.yml.j2` is a
hostname, and `set_static_ip` writes only the two cluster Pi-hole addresses as
nameservers. Both Pi-holes are in the cluster and were confirmed silent on
2026-12-06, so if lib-pi-06 resolves through them, Prometheus comes up unable
to resolve any target and every job fails on DNS rather than on a refused
connection. lib-pi-06 is excluded from `set_static_ip`, so its resolver was set
by hand and cannot be read while the host is off.

lib-pi-04 at `192.168.1.15` is up and answering with current records, including
`omv.houli.eu` at `192.168.1.241`, so pointing lib-pi-06 at it would make
Prometheus useful immediately. Rory declined, and that is the right call: it
would be undeclared config that issue 06 then has to unwind when
`set_static_ip` takes over this host and writes the Pi-hole addresses back. A
data gap costs nothing and closes itself at step 5 of the restart.

**Expect two kinds of noise, neither a fault.**

- Every target alerts, Alertmanager is in the cluster, so nothing is delivered
  and Prometheus logs send failures. A burst of resolved notifications arrives
  when the cluster returns.
- The `dead_mans_switch` timer posts daily to the Alertmanager API and fails
  until the cluster is up. That is the switch working as designed.

One Pi caveat: a Pi has no RTC, so it boots with a stale clock. Prometheus
refuses samples outside its head window, so if Docker starts it before
systemd-timesyncd syncs, the log may show out-of-bounds sample errors. It
settles itself.

**Separate finding worth not losing.** lib-pi-04 is serving DNS for the whole
lab right now and nothing in this repo declares it. Its records are already
correct for the new NAS, so someone updated them by hand. That is the same
undeclared-state pattern as lib-pi-06 and it is what issue 06 is for.

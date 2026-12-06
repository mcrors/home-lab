Status: ready-for-agent
Blocked by: 01

# 10: Add uptime-kuma monitors for lib-pi-07 and lib-pi-08

## Context

Neither host is monitored. Both are powered on 24/7, so a reachability check is
meaningful rather than a source of false alarms.

Worth being clear what this does and does not cover. uptime-kuma tells you the
host answers. A host that is up with a broken backup looks perfectly healthy to
it, so this complements issue 09 rather than replacing it.

## Monitors worth having

| Target | Check |
|---|---|
| lib-pi-08 | ping, and HTTP on the OMV web UI |
| lib-pi-08 | the NFS export, once issue 01 is done |
| lib-pi-07 | ping |

The NFS check is the valuable one: the cluster's media workloads all depend on
that export answering, and an export that has stopped serving is invisible from
a ping.

## Acceptance

- Both hosts appear in uptime-kuma
- Stopping the NFS server on lib-pi-08 trips the NFS monitor

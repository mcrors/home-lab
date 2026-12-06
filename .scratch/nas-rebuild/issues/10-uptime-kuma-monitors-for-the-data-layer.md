Status: ready-for-agent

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

### 2026-12-06 — the NFS export now exists to monitor

Issue 01 is done on the server side. The export to check is
`192.168.1.241:/export/media`, with `/export/downloads` and
`/export/transmission` alongside it. uptime-kuma has no NFS monitor type, so
this is either a TCP check on 2049 or a port check plus a script. A TCP check
on 2049 proves `nfs-server` is listening, which is strictly more than ping
tells you and strictly less than proving the export resolves.

### 2026-12-06 — unblocked

Issue 01 is resolved and all three exports are confirmed mountable read-write.
The export to monitor is `192.168.1.241:/media` as a v4 client sees it; the
`/export/` prefix in the earlier note applies only to v3.

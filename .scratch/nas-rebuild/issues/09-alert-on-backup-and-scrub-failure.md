Status: needs-info
Blocked by: 04, 08

# 09: Alert on the backup and scrub

## Context

With issue 08 emitting metrics, these are the rules worth having. Prometheus
runs off-cluster on `lib-pi-06` and Alertmanager runs in the cluster, so both
have to be up first.

| Alert | Catches |
|---|---|
| `nas-backup.service` in state `failed` | the run errored |
| no successful backup in 36h | the timer never fired at all |
| scrub error count > 0 | bit-rot found; restore that file from the other copy |
| no completed scrub in 100 days | quarterly plus margin |

The 36-hour one is the important one, and the reason this is not just a
unit-failed alert. A job that stops being scheduled produces no failure to
alert on, so only a stale last-success timestamp reveals it.

The scrub-errors alert is the one with a real action attached: find the
affected files with `dmesg | grep -i btrfs` and restore each from the other
machine. Worth putting that in the alert annotation rather than leaving it to
be rediscovered.

## Why needs-info

Overlaps issue 05, which asks whether a backup-failure notification should
depend on in-cluster ntfy at all. The backup host is deliberately outside the
cluster, so an alert path that only works when the cluster is healthy has a
gap. Settle 05 first, or settle both together.

## Acceptance

- Rules deployed and visible in Prometheus
- A deliberately failed run produces an alert that reaches Rory

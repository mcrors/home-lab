Status: needs-info

# 05: Make a failed nightly backup visible

## Context

`nas-backup.timer` fires at 03:00 and nothing reports a failure. If the SSH key
breaks, the NAS is unreachable, or `--max-delete` trips, the run fails quietly
and the backup silently stops being current. The `--max-delete` case is the one
that matters: it fires precisely when something has deleted a lot on the NAS,
which is exactly when a human should hear about it.

The notification path is `ntfy` and `signal-bridge` in the cluster, so this
cannot be wired until the cluster is back.

## Shape

A systemd drop-in on `nas-backup.service` with `OnFailure=` pointing at a
oneshot unit that posts to ntfy. The same unit would serve `btrfs-scrub.service`.

## Why needs-info

Whether to depend on the in-cluster ntfy at all. A backup alert that only works
when the cluster is healthy has a gap, and the backup host is deliberately
outside the cluster. Worth deciding with Rory whether this posts to ntfy
directly, or somewhere that does not depend on k3s being up.

## Acceptance

- A deliberately failed run produces a notification

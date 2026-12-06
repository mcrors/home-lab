Status: ready-for-human

# 11: Re-point the Longhorn backup target at the new NAS

## Context

`infra/roles/longhorn_chart/files/values.yaml` declared
`nfs://192.168.1.96:/longhorn-backup`, so the backup target named a host that
no longer exists and the new NAS had no such share. Nothing in the original ten
tickets covered it, and `CLUSTER-RESTART.md` names the backup target as one of
the two things the dead NAS took with it.

Found 2026-12-06 while grepping for the old address for issue 02.

## `no_root_squash` is required

longhorn-manager mounts the backup store and writes as root inside its pod. The
default `root_squash` maps root to `nobody`, so every backup fails. This is the
one export on lib-pi-08 that differs from the other three.

It is also the one that widens access: combined with the `192.168.1.0/24`
client, any host on the LAN can write as root into that share. The blast radius
is the Longhorn backup data. The tighter alternative is one share entry per
cluster node IP against the same shared folder, which OMV supports by emitting
several clients on one export line. Rory took the `/24`, consistent with the
other three.

## No old backups are being restored

Settled by Rory on 2026-12-06. The 2026-10-19 backups on the drive from the old
chassis will not be restored. The cluster starts fresh from whatever is on the
volumes when it comes up and new backups accumulate from there. The store
therefore starts empty, and `available: true` with an empty backup list is the
expected end state.

That lifts the spec's constraint about not reusing the other HP drive, which
existed only to keep those backups as a rollback for the Grafana unified-storage
migration.

## Done

- Shared folder `longhorn-backup` created on the pool and exported with
  `no_subtree_check,insecure,no_root_squash`, fsid
  `39a6d873-ee36-4783-ab92-bfd2592cf4b5`.
- Verified from lib-pi-07: mounts at `nfsvers=4.1`, a root write lands as
  `owner=0:100` rather than being squashed to `nobody`, and `mkdir` of a nested
  directory works. Test files removed.
- `values.yaml` now declares `nfs://192.168.1.241:/longhorn-backup`, with the
  reasoning in a comment.

## Remaining, gated on the cluster

The chart has to be re-run and the result checked. Both steps are in step 4 of
`CLUSTER-RESTART.md`, including the caveat that Helm does not reliably rewrite
an existing `BackupTarget` custom resource, so the CR may need editing
directly.

## Acceptance

- `kubectl get backuptargets.longhorn.io -n longhorn-system` names
  `192.168.1.241` and reports `available: true`
- A manual backup of one volume completes and appears in the store

# NAS rebuild

Replacing the NAS that died on 2026-10-20 and bringing the data layer back
before the k3s cluster is restarted.

## Context

`lib-hp-01` at 192.168.1.96 died on 2026-10-20, taking down the `plex-media`
NFS share and the Longhorn backup target with it. The whole cluster was shut
down; `CLUSTER-RESTART.md` is the artifact for bringing it back and is the
downstream of this effort.

Two machines replace it.

| Host | Role | Hardware |
|---|---|---|
| `lib-pi-08` 192.168.1.241 | the NAS | Pi 5, Radxa Penta SATA HAT, 3x4TB, OMV 8.8.0 |
| `lib-pi-07` 192.168.1.240 | backup target | Pi 4, the two recovered 10TB drives |

No RAID on either. Redundancy is the second chassis, because the old setup lost
everything to one dead chassis. Both use mergerfs, which unions whole files, so
a lost drive loses its own files and leaves the rest readable.

## Done

- Recovered 6.52 TiB from the old mirror: `media` 6.82 TB, `downloads` 346.9 GB,
  `transmission` 97 MB. The other nine subvolumes were pre-migration leftovers
  and were dropped.
- Built lib-pi-08: Pi OS Lite on a USB SSD, root moved to an LVM volume by
  `root_storage`, OMV installed, SATA HAT enabled, btrfs per drive, mergerfs
  pool at `/srv/mergerfs/data`, three shared folders.
- Copied everything to the NAS and verified it three ways: counts and bytes
  match, a dry-run rsync reports no file-level differences, and a scrub of all
  three drives found no errors.
- Rebuilt lib-pi-07 as the backup: both 10TB drives wiped in stages so two
  copies existed at every moment, btrfs, mergerfs pool at `/mnt/pool`, verified
  the same way.
- Codified it: five roles in `infra/playbooks/nas.yaml`, the inventory reworked
  around `sbc` / `root_on_ssd` / `nas` / `backup`. Commits 6bbf914, ece501b,
  c6fd1e1, b7266d4, d790bb1.
- Nightly backup armed at 03:00, pulling NAS to backup. A no-op run takes 8
  seconds. Scrubs scheduled monthly on the NAS, quarterly on the backup.
- Exported `media`, `downloads` and `transmission` over NFS from lib-pi-08 and
  verified them from a Linux client: all three mount read-write and accept
  writes as uid 1000. An unqualified mount negotiates NFSv4.2, under which the
  paths are `/media`, `/downloads` and `/transmission`, unchanged from the old
  NAS. Issue 01.
- Pointed the cluster at it in the repo: `nfs_server_ip` is `192.168.1.241` and
  the declared capacities are `8Ti` for media and `1Ti` for downloads. Fixed two
  defects found while verifying, a capacity value the transmission role was
  passing under a key the chart ignored, and two transmission PVCs that bound by
  size rather than by name. Issue 02.
- Exported `longhorn-backup` as a fourth share with `no_root_squash`, which
  longhorn-manager needs because it writes as root, and repointed the chart at
  it. Issue 11.
- Moved `omv.houli.eu` to the new address in the Pi-hole records, dropped the
  `lib-hp-01.home` host entry and added `lib-pi-07.home` and `lib-pi-08.home`.
  Repointed the homepage NAS card at lib-pi-08.
- Rewrote `CLUSTER-RESTART.md` around the replacement: its step 1 was still
  "power the old NAS on". It now carries the three role re-runs the restart
  needs and the delete-and-recreate sequence for the NFS volumes.

## Constraints carried forward

**The old drives' USB 3 ports do not train.** Both ports on lib-pi-07 fail with
`Cannot enable. Maybe the USB cable is bad?`, through two different keystone
inserts, two adapters and two hosts. Direct connection works, so the cause is
the topology rather than a faulty part. Treated as permanent: 35 MB/s is the
working speed, which is why the backup scrub is quarterly.

**The constraint on the other HP drive is lifted.** It previously said not to
wipe that drive until Longhorn reported every volume healthy, because it holds
the 2026-10-19 Longhorn backups and they were the only rollback for the one-way
Grafana unified-storage migration. Rory settled on 2026-12-06 that those backups
will not be restored: the cluster starts fresh from whatever is on the volumes
when it comes up, and new backups accumulate from there.

What that gives up is the Grafana rollback. If the unified-storage migration
turns out to have damaged something, there is no earlier state to return to.
Rory accepted that.

**OMV owns part of lib-pi-08.** Its mergerfs pool, shared folders, NFS exports
and network configuration live in OMV's own database, not this repo. It also
owns `/etc/ssh/sshd_config` through salt, so anything `common` sets there has
to be set in the OMV UI as well or it reverts.

## Settled

**lib-pi-07 stays powered on.** The phrase "wakes each night to rsync" was
about the timer, not suspend-to-RAM. It runs 24/7, which is what the pull-based
backup needs: the puller has to be awake at 03:00. That also makes a
reachability monitor meaningful rather than a source of constant false alarms.

## Open work

See `issues/`.

Status: resolved

# 02: Point the cluster's NFS volumes at the new NAS

## Context

Every NFS PersistentVolume in `services/` still names the dead NAS. Two things
changed, not just the address: the host is now 192.168.1.241, and the exported
paths come from the mergerfs pool rather than the old btrfs subvolumes.

Where the values live:

- `services/group_vars/all/nfs.yaml` holds `nfs_server_ip`,
  `nfs_media_path`, `nfs_media_capacity`, `nfs_downloads_path`,
  `nfs_downloads_capacity`
- `services/roles/transmission/tasks/main.yaml` sets the transmission config
  server inline, and `services/roles/transmission/files/values.yaml` sets its
  path to `/transmission`. This one is easy to miss: it is the only share not
  declared in the shared `nfs.yaml`.

## Capacity declarations are now wrong

`nfs_media_capacity` is `10Ti` and `nfs_downloads_capacity` is `500Gi`, sized
against the old NAS. The new pool is 10.9 TiB in total, shared three ways, so
declaring 10Ti for media alone is untrue. NFS PV capacity is advisory and
enforced by nothing, so this is cosmetic rather than functional, but it should
not claim something false.

Decide the numbers with Rory rather than picking them.

## Acceptance

- `helm template` for plex, radarr, sonarr and transmission shows the new
  server and paths
- No reference to 192.168.1.96 remains under `services/`
- Capacities reflect the real pool

### 2026-12-06 — the server side now exists, two inputs still missing

Issue 01's exports are live and verified on the server, so the blocker is
lifted as far as "something to point at" goes. The values this ticket needs:

| Variable | Current | New |
|---|---|---|
| `nfs_server_ip` | `192.168.1.96` | `192.168.1.241` |
| `nfs_media_path` | `/media` | `/export/media` or `/media`, pending the mount test |
| `nfs_downloads_path` | `/downloads` | `/export/downloads` or `/downloads`, same |
| transmission path | `/transmission` | `/export/transmission` or `/transmission`, same |

The path depends on the NFS version the cluster's nodes negotiate. OMV
bind-mounts each shared folder under `/export` and exports `/export` itself as
the NFSv4 pseudo-root with `fsid=0`, so a v4 client resolves `:/media` while a
v3 client needs `:/export/media`. Issue 01 carries the mount commands that
settle it.

Writing `/export/<name>` and pinning `nfsvers=3` in `mountOptions` would work
under either, but it gives up NFSv4 for no gain. Better to confirm v4 and use
the short paths, which also leaves `nfs.yaml` unchanged on those three keys.

**Still blocked on a decision: the capacity numbers.** The pool is 10.9 TiB
total across three shares, currently 6.52 TiB used. `nfs_media_capacity` is
`10Ti` and `nfs_downloads_capacity` is `500Gi`. NFS PV capacity is advisory and
enforced by nothing, so this is about not asserting something false.

### 2026-12-06 — unblocked, and the paths do not change

Issue 01 is resolved. The mount matrix in that ticket shows an unqualified
mount of `192.168.1.241:/media` negotiates NFSv4.2 and succeeds, while
`:/export/media` fails under v4 and only works under v3. The `/export` prefix
is the server's on-disk bind-mount location and is hidden by the v4
pseudo-root.

So the only functional change here is the server address:

| Variable | From | To |
|---|---|---|
| `nfs_server_ip` | `192.168.1.96` | `192.168.1.241` |
| `nfs_media_path` | `/media` | unchanged |
| `nfs_downloads_path` | `/downloads` | unchanged |
| transmission server (inline in `roles/transmission/tasks/main.yaml`) | `192.168.1.96` | `192.168.1.241` |
| transmission path (`roles/transmission/files/values.yaml`) | `/transmission` | unchanged |

Do not add `nfsvers=3` to `mountOptions`. It would force the `/export/...`
paths and give up NFSv4 for nothing.

The capacity numbers were still open at this point; they are settled in the
section below.

### 2026-12-06 — capacities decided, ticket fully specified

Rory chose `8Ti` for media and `1Ti` for downloads. The full change set in
`services/group_vars/all/nfs.yaml`:

```yaml
nfs_server_ip: 192.168.1.241
nfs_downloads_path: /downloads
nfs_downloads_capacity: 1Ti
nfs_media_path: /media
nfs_media_capacity: 8Ti
```

Only `nfs_server_ip`, `nfs_media_capacity` and `nfs_downloads_capacity` change.

`nfs_server_ip` is the single source for the address across all four charts:
plex, radarr and sonarr take it in their roles' inline values, and
`roles/transmission/tasks/main.yaml` applies it to both `configVolume` and
`dataVolume`. The hardcoded `10Ti` and `500Gi` in the charts' own `values.yaml`
are defaults the roles override, so they need no edit, though leaving them
stale is a trap for anyone running the chart directly.

`roles/transmission/files/values.yaml` keeps `configVolume.nfs.path:
/transmission`. Its config PV already pins `mountOptions: [hard, nfsvers=4.1]`,
which is a v4 version, so the short path is correct there as well.

#### Changing these later is not an in-place edit

Worth recording because the numbers will drift as drives are added. The chart
feeds one `capacity` value into both the PV's `spec.capacity.storage` and the
PVC's `resources.requests.storage`, so the two always match. A PV's capacity
can be patched, but a PVC's request cannot: expansion needs a provisioner that
supports it, and these are static NFS PVs with no CSI driver behind them. No
`StorageClass` object named `nfs` exists in the repo at all; the name only
serves to bind each PVC to its PV.

So raising media later means deleting the PVC and the PV and re-running the
role. That is safe for the data, since every one of these PVs sets
`persistentVolumeReclaimPolicy: Retain` and the files live on the NAS
regardless, but the pods that mount them have to restart.

NFS PV capacity is advisory and enforced by nothing, so the alternative is to
treat the number as documentation and not track the pool. That argues for
leaving `8Ti` alone until it is actually wrong rather than editing it per drive.

### 2026-12-06 — repo change made and verified by rendering, resolved

`services/group_vars/all/nfs.yaml` now reads `192.168.1.241`, `8Ti` and `1Ti`,
with the pseudo-root reasoning and the advisory-capacity note as comments. The
paths are unchanged, confirmed by an `nfsvers=4.1` mount of all three shares
from lib-pi-07 using the exact `hard,nfsvers=4.1` options the PVs pin.

`helm template` on all four charts:

| Chart | PV | server | path | capacity |
|---|---|---|---|---|
| plex | `plex-media` | `.241` | `/media` | `8Ti` |
| radarr | `radarr-media`, `radarr-downloads` | `.241` | `/media`, `/downloads` | `8Ti`, `1Ti` |
| sonarr | `sonarr-media`, `sonarr-downloads` | `.241` | `/media`, `/downloads` | `8Ti`, `1Ti` |
| transmission | `transmission-config`, `transmission-data` | `.241` | `/transmission`, `/downloads` | `1Gi`, `1Ti` |

Every PVC's request matches its PV and every PV carries `hard,nfsvers=4.1`.

#### Two defects found by rendering, both fixed

**The transmission role passed a key the chart does not read.** It set
`dataVolume.nfs.capacity`, while the chart reads `dataVolume.capacity` for both
the PV and the PVC. So `nfs_downloads_capacity` never reached that volume and it
silently used the chart default of `500Gi`. Radarr and sonarr would have
declared `1Ti` for the same share while transmission declared `500Gi`. Fixed in
the role rather than the chart, because the chart's own `values.yaml` correctly
places `capacity` outside the `nfs:` block: it applies to the PVC whatever the
volume type is.

**Transmission's two PVCs had no `volumeName`.** plex, radarr and sonarr all set
it, so those bind to a named PV. Transmission's bound by storage class and size
alone, which was harmless while the volumes stayed bound but becomes live the
moment every PV and PVC is recreated at once, which is exactly what the restart
now does. `transmission-data` asking for `1Ti` could have bound to
`sonarr-media` at `8Ti` and mounted the wrong share. Both PVCs now name their
own PV.

#### What is left, and where it is tracked

Applying this needs the cluster. The delete-and-recreate sequence is step 8 of
`CLUSTER-RESTART.md`, because a PV's spec is largely immutable and a PVC's
request cannot be lowered, so media going `10Ti -> 8Ti` forces recreation rather
than a patch. All these PVs set `persistentVolumeReclaimPolicy: Retain`, so
nothing on the NAS is touched.

The only remaining mention of the old NAS under `services/` is the name
`lib-hp-01` in a homepage comment recording what lib-pi-08 replaced. The address
is gone, which is what the acceptance asked.

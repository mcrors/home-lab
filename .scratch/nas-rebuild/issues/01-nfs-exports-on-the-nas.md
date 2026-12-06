Status: resolved

# 01: Export the three shares from the NAS over NFS

## Context

The cluster does not reach the NAS through mergerfs or OMV. Its
PersistentVolumes mount NFS, and the new NAS exports nothing: `nfs-server` is
inactive and `/etc/exports` is still the stock Debian file.

Until this is done, plex, radarr, sonarr and transmission all sit in
`ContainerCreating` when the cluster comes back, exactly as they did when the
old NAS died.

Three exports are needed, matching what `lib-hp-01` served:

| Export | Consumed by |
|---|---|
| `media` | plex, radarr, sonarr |
| `downloads` | radarr, sonarr, transmission data volume |
| `transmission` | transmission config volume |

## Why this is a human task

OMV keeps its NFS configuration in its own database and deploys it with salt.
Driving that from Ansible means `omv-rpc` calls against an undocumented
interface, so it is configured in Services -> NFS in the web UI.

## `fsid` is load-bearing

Every export needs an explicit `fsid`. Re-exporting mergerfs over NFS hands
clients stale file handles without it, because NFS keeps handles valid beyond
the kernel's cache and is sensitive to inode values changing. The pool already
carries the other half of that fix, `noforget` and `inodecalc=path-hash`.

See the mergerfs NFS guidance:
https://github.com/trapexit/mergerfs/discussions/1304

## Acceptance

- `sudo exportfs -v` on lib-pi-08 lists all three with an `fsid`
- A client outside the cluster can mount each one read-write
- The export paths are recorded in this ticket, since issue 02 needs them

### 2026-12-06 — exports configured in OMV and verified on the server

Rory created the three shares in Services -> NFS. `nfs-server` is `active` and
`enabled`, and `rpcinfo -t 192.168.1.241 nfs` answers for both version 3 and
version 4.

`sudo exportfs -v` on lib-pi-08:

| Export path | Client | fsid |
|---|---|---|
| `/export/media` | `192.168.1.0/24` | `eb1cc118-d21d-49e7-b4cd-e80538c67acd` |
| `/export/downloads` | `192.168.1.0/24` | `19bb3351-9dd3-4c84-ab33-1be54ebe5941` |
| `/export/transmission` | `192.168.1.0/24` | `1c35dbb7-deec-41c3-8a11-3f94d2c035fa` |
| `/export` (v4 pseudo-root) | `192.168.1.0/24` | `0` |

Effective options on the three shares are
`sync,wdelay,hide,no_subtree_check,fsid=...,sec=sys,rw,insecure,root_squash,no_all_squash`.
The pseudo-root is `ro,fsid=0`.

OMV bind-mounts each shared folder into `/export`, so `/export/media` is
`fuse.mergerfs[/media]` from the pool. The client-visible paths are
`/export/<name>`, which is what issue 02 needs.

#### Two corrections to the body above

**OMV writes `fsid` itself.** `/srv/salt/omv/deploy/nfs/files/etc-exports.j2`
emits `(fsid={{ share.uuid }},...)` on every export line, so the "`fsid` is
load-bearing" section is satisfied without operator action. Putting it in Extra
options would in fact be rejected: that field validates against
`^(([a-zA-Z_]+)(=([\w@:\/]+))?[,])*...$`, and `\w` excludes the hyphens in a
UUID.

**`no_subtree_check` replaced OMV's default `subtree_check`.** `subtree_check`
encodes a file's parent directory into the file handle, so a file renamed into
another directory while a client holds it open starts returning ESTALE. Radarr
and Sonarr import by renaming across directories, which is exactly that case.
`insecure` was kept so a client can mount without `-o resvport`.

#### Write path checked, no mapping needed

Every share's contents are owned by uid 1000, and plex, radarr, sonarr and
transmission all run `PUID/PGID 1000`. The default `root_squash` is therefore
irrelevant and no `anonuid`/`anongid` mapping is required. The two share roots
are `root:users 775`, so a write directly into the top of `media` or
`downloads` would fail; the services write into subdirectories that uid 1000
owns, which is how the old NAS was laid out too.

#### Remaining: one mount test

The third acceptance criterion, a client outside the cluster mounting each
share read-write, is not done. Neither available client could do it:

- lib-pi-07 has no `nfs-common`, so there is no `mount.nfs` helper. All four
  attempts failed with `NFS: mount program didn't pass remote address`, which
  is the client missing the helper, not a server fault.
- The Mac needs an interactive `sudo` password, which an agent shell cannot
  supply.

This also settles an open question for issue 02. With the pseudo-root at
`/export` with `fsid=0`, an NFSv4 client should resolve `:/media`, while a v3
client needs `:/export/media`. Run both on the Mac:

```sh
sudo mount -t nfs -o vers=4,ro 192.168.1.241:/media /Volumes/t   # expect success
sudo mount -t nfs -o vers=3,ro 192.168.1.241:/media /Volumes/t   # expect failure
sudo mount -t nfs -o vers=3,ro 192.168.1.241:/export/media /Volumes/t
```

Whichever path answers under the version the cluster negotiates is the one
issue 02 writes into `nfs.yaml`.

### 2026-12-06 — mount test passed from a Linux client, ticket resolved

The Mac was a dead end for this. `/Volumes/t` did not exist, and macOS 27's
`/etc/nfs.conf` on Rory's machine carries a malformed
`nfs.client.mount.options = -o nfsvers=3` line, where the `-o` is parsed as
part of the option name. Since every real client here is Linux, `nfs-common`
was installed on lib-pi-07 and the matrix run there instead.

| Version | Path | Result |
|---|---|---|
| 4.2 | `:/media` | mounts, `fstype=nfs4 vers=4.2` |
| 4.2 | `:/export/media` | fails, `No such file or directory` |
| 3 | `:/media` | fails, `access denied by server` |
| 3 | `:/export/media` | mounts, `vers=3` |
| unspecified | `:/media` | mounts, negotiates `vers=4.2` |

**The client-visible path is `/media`, not `/export/media`.** With the
pseudo-root exported at `/export` with `fsid=0`, a v4 client's paths are
relative to it, so `/export` must be omitted. A v3 client needs the full path,
and the two are mutually exclusive. An unqualified mount negotiates 4.2, so the
cluster gets the short path with no `mountOptions` pinning needed.

That settles issue 02: `nfs_media_path` and `nfs_downloads_path` keep their
current values and only `nfs_server_ip` changes.

#### Read-write verified on all three

Mounted `rw` and written to as uid 1000, which is what `PUID/PGID 1000` gives
the pods. Each test file was created and removed, and a `find` across the pool
confirms none were left behind.

| Share | Write target | New file owner |
|---|---|---|
| `/media` | `Movies/` | `1000:100` |
| `/downloads` | `completed/` | `1000:1000` |
| `/transmission` | share root | `1000:1000` |

All three acceptance criteria are now met, so this is resolved.

#### Drift introduced on lib-pi-07

`nfs-common` is installed by hand and is not declared in any role. It also
enabled two units that were not running before: `nfs-blkmap.service`, which
serves pNFS block layout and is useless here, and `rpc-statd.service`, pulled
in by the v3 attempt as `enabled-runtime` so it will not survive a reboot. OMV
masks `nfs-blkmap` on the NAS for the same reason. Either declare the package
in a role or remove it again; left as-is for now and raised with Rory.

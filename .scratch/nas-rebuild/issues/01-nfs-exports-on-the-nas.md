Status: ready-for-human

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

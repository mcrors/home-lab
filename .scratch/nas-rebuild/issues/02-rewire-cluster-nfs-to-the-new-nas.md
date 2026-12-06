Status: ready-for-agent
Blocked by: 01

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

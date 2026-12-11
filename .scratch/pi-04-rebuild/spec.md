# Retire the Docker Pi-hole on lib-pi-04 and rebuild it as a k3s worker

Decisions settled with Rory on 2026-12-11. Blocked on
`.scratch/standby-resolver/spec.md`, which has to be live before this host's
Pi-hole goes away.

## Goal

lib-pi-04 is the last host running a service that the cluster now also provides.
Retire its Docker Pi-hole and bring the host into the k3s cluster as a worker.

## What the host is today

```
Raspberry Pi 4 Model B Rev 1.5, 3.7G RAM, Ubuntu (not Raspberry Pi OS)
192.168.1.15                       its inventory static_ip is 192.168.1.237
root on /dev/mmcblk0p2 (SD card)   a 477G ADATA SU650 sits on USB, unused for root
inventory group: pis_monitor_only  in all_nodes, not in k3s_cluster
```

It runs one Docker container, `pihole/pihole:latest`, serving DNS on
`192.168.1.15:53`. That container is deployed by `docker-server/`, a separate
playbook whose entire inventory is this one host. `infra/roles/pihole` does not
manage it; that role owns the two in-cluster releases.

## The prerequisite that gates everything

**An off-cluster DNS resolver has to exist before this host's Pi-hole goes away.**

As of 2026-12-11 the router hands out `192.168.1.251` and `192.168.1.252`, the two
in-cluster Pi-holes. They are redundant against a node failure, on different
nodes with a MetalLB speaker everywhere, and not against a cluster failure. The
only resolver outside the cluster is the container on this host.

Why that matters concretely: during the 2026-10-20 to 2026-12-11 outage, DNS kept
working because `.15` was outside the cluster. Ansible also needs `.home`
resolution to reach the nodes at all, and the Longhorn playbook failed at fact
gathering on 2026-12-11 purely because the Mac was on ISP DNS. A cluster outage
with no off-cluster resolver means no `.home` names at the moment they are needed
to fix it.

Adding a public resolver to the router does not cover this. Resolvers are not
strictly ordered, so `.home` queries can land on the public one and return
NXDOMAIN.

That resolver is now its own effort, on lib-pi-06. See
`.scratch/standby-resolver/spec.md`.

## Traps, each already paid for once

- **Ubuntu, not Raspberry Pi OS.** The `sbc` group vars are wrong for this host on
  two counts and are already overridden in `infra/inventory.yaml`: its interface
  is `eth0` not `end0`, and cloud-init owns its netplan.
- **It is at `.15`, not its declared `.237`.** `set_static_ip` is deliberately
  excluded for it because it serves DNS on `.15`, and the host entry in
  `infra/roles/pihole/files/dnsmasq.yaml` matches where it actually is. Both the
  exclusion and that entry change when the host moves.
- **Root is on the SD card, and a migration was started and abandoned.** The SSD
  already carries `ssd_vg/root_lv`, formatted ext4, but it is empty and
  unmounted: `lost+found` only, 24K used. Root still boots from
  `/dev/mmcblk0p2`. The LV is also 50G against the `root_lv_size: "30g"` in
  `infra/vars/root_storage.yaml`. Nothing is at risk in redoing it. lib-pi-06 is
  in the same position, root on SD with its SSD used for Prometheus only.
- **The SSD is 477G, not 1TB.** `docs/infra/node-storage.md` claimed 1TB for both
  lib-pi-04 and lib-pi-06; corrected 2026-12-11. The other pi workers really are
  953.9G drives.
- **The Pi-hole's DNS records are not in the repo, and that is fine.**
  `docker-server/roles/pihole` holds only a tasks file and a
  docker-compose.yaml, so whatever that container serves was configured by hand
  on the host. Nothing is lost: the cluster Pi-holes already carry every record
  that matters, and theirs are in the repo. Rory confirmed this on 2026-12-11.
  The reinstall can wipe the host without capturing anything from it.

## Decisions, 2026-12-11

The host is to end up indistinguishable from the other pi workers, so every
choice below picks the standard path over adapting to what is on the host now.

### Reinstall Armbian trixie

The Ubuntu install goes. With it go both inventory host vars: `net_interface`
returns to the `sbc` default `end0`, and `netplan_default_file` to the pi
default, so the host stops being a special case in `set_static_ip`. Armbian
also brings `ramlog` back into scope, which ADR 0001 disables fleet-wide.

### Wipe the SSD and let root_storage build it

The abandoned `ssd_vg/root_lv` is removed rather than adapted to. It is empty
and the wrong size, and the point is for this host to go through
`common.yaml --tags storage` exactly as the others did. `root_storage` then
creates `ssd_vg/root_lv` at the 30g in `infra/vars/root_storage.yaml` and
`root_dir_migrate` moves root off the SD card. The 477G drive sits inside the
role's 100 to 2000 GB discovery range, so nothing in the role needs to change
for the smaller disk.

### Move it to 192.168.1.237, its declared address

That is the address already in the inventory and in
`infra/roles/pihole/files/dnsmasq.yaml`, and it sits in the reserved band above
the DHCP pool, which an ARP sweep on 2026-12-10 showed reaching at least `.219`.
Moving off `.15` is what retires the host's resolver role, so it happens in step
with the resolver decision below. The router's reservation for `.15` and the
exclusion `!lib-pi-04.home` in the Set Static IP play both go at the same time.

### It takes Longhorn

The 477G disk is about half of what the other pi workers contribute, and the
cluster is over-provisioned enough that this does not matter. Adding a replica
target does not move existing replicas on its own, so what the existing volumes
do after the node joins is worth checking rather than assuming.

### Inventory membership this implies

lib-pi-04 leaves `pis_monitor_only` and joins `pis`, which enrols it in
`root_on_ssd` and the watchdog rollout. It is added to `longhorn` and
`k3s_workers`. `pis_monitor_only` is then down to lib-pi-06 alone.

## The off-cluster resolver is its own effort

Settled on 2026-12-11 and split out to `.scratch/standby-resolver/spec.md`: a
standby Pi-hole in Docker on lib-pi-06, carrying the node records and ad
blocking, switched in by hand at the router. That effort also absorbs the nginx
split on lib-pi-06 and the Prometheus DNS pin, which currently points at this
host's Pi-hole at `192.168.1.15`.

This effort starts when that one closes. Nothing here can begin before it.

## Open questions

None. Ready for tickets once `.scratch/standby-resolver/` is done.

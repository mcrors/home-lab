# Retire the Docker Pi-hole on lib-pi-04 and rebuild it as a k3s worker

Draft. The shape is agreed, the details are not. Work them out with Rory before
writing tickets.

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

lib-pi-06 is the obvious candidate: off-cluster, already runs Docker for
Prometheus, and came through the outage untouched. Not yet decided.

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
- **The Pi-hole's DNS records are not in the repo.** `docker-server/roles/pihole`
  holds only a tasks file and a docker-compose.yaml. Whatever that container
  serves was configured by hand on the host. Capture it before deleting anything.

## Open questions

1. Where does the off-cluster resolver go, and is standing it up part of this
   effort or a prerequisite effort of its own?
2. Does the host keep `.15` or move to its declared `.237`? Moving it touches
   `set_static_ip`, the dnsmasq host entry, and the router's DHCP reservation.
3. Finish the abandoned root migration, or start it over? The LV exists at the
   wrong size and is empty, so `root_dir_migrate` may need the LV removed first
   rather than adapting to it. Worth reading that role before deciding, and
   worth knowing why it stopped last time.
4. Rebuild the OS to match the other pis, or keep Ubuntu and keep the overrides?
5. Does this node take Longhorn replicas, and does that change the replica
   placement of existing volumes?

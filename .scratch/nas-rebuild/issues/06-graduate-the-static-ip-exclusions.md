Status: needs-info
Blocked by: 04

# 06: Drop lib-pi-04 and lib-pi-06 from the static IP exclusion

## Context

The Set Static IP play in `infra/playbooks/common.yaml` targets
`all_nodes:!nas:!pis_monitor_only`. The `nas` exclusion is permanent, since OMV
owns lib-pi-08's network. The `pis_monitor_only` one is temporary and covers two
hosts with different destinations:

- **lib-pi-04** currently serves DNS on 192.168.1.15, so moving it to its
  declared 192.168.1.237 would break every client pointed at it, including
  lib-pi-08. Rory's intent is to repurpose it as a cluster node once the
  cluster is back, at which point it joins `pis` and leaves the exclusion
  behind.
- **lib-pi-06** stays the off-cluster Prometheus host, but is to be brought
  into the same setup as the rest: root on SSD via `root_on_ssd`, and a static
  IP from the playbook.

Before this change, those two were already in scope and only escaped because
`net_interface` was undefined for them. That was an accident, not a design, and
is why the exclusion is now explicit.

## Acceptance

- Each host dropped from the negation as it graduates, not both at once
- lib-pi-04 moved into `pis`; its DNS role handed over first
- lib-pi-06 added to `root_on_ssd` before its root is migrated

### 2026-12-10 — lib-pi-06 graduated, lib-pi-04 still excluded

The play's pattern changed from `all_nodes:!nas:!pis_monitor_only` to
`all_nodes:!nas:!lib-pi-04.home`, so the exclusion now names the one host it is
actually for. Verified membership: 11 hosts, including lib-pi-06 and excluding
lib-pi-04 and lib-pi-08.

lib-pi-06 is on its declared `192.168.1.239` and `/etc/netplan` holds only
`10-static.yaml`. Rory chose `.239` over the `.226` it had drifted to, because
`.226` sits outside the reserved range and his scheme increments upward from
lib-potato-01. An ARP sweep from lib-pi-07 showed `.216` to `.239` all empty
except `.219`, which holds a device with a randomised MAC, so the DHCP pool
reaches at least that far and a static host in the `.220`s risks a future lease
collision.

#### Two host vars were needed, and without them the play would have failed quietly

lib-pi-06 runs Ubuntu, not Raspberry Pi OS, so the `sbc` group vars were wrong
for it twice over: `net_interface` is `eth0` rather than `end0`, and cloud-init
owns its netplan, so the file to remove is `50-cloud-init.yaml` as on the nucs.
Run without these, the role would have written a config for an interface that
does not exist and left DHCP in place, reporting success. Both are now inline
host vars in the inventory.

#### A cloud-init guard was added to the role

`set_static_ip` now writes `/etc/cloud/cloud.cfg.d/99-disable-network-config.cfg`
containing `network: {config: disabled}` wherever `/etc/cloud/cloud.cfg.d`
exists. Without it, cloud-init can regenerate the `50-cloud-init.yaml` the role
deletes, and netplan reads its directory in filename order, so a recreated
`50-` file overrides `10-static.yaml` and puts the interface back on DHCP. The
static IP would revert with nothing to explain why. This is what the generated
file's own header instructs. It covers the nucs too, which had the same latent
problem.

#### Still open for lib-pi-06: root on SSD

Not done, and it needs a role change rather than a run. `root_storage`
discovers a disk between 100 and 2000 GB, which here is `/dev/sda`, then calls
`lvg` with `pvs: /dev/sda` to build a new `ssd_vg`. That cannot work:

```
$ sudo pvcreate --test /dev/sda
  Cannot use /dev/sda: device is partitioned
```

`sda1` is already a physical volume in `prometheus_vg` with live mounted
volumes. It fails safely rather than destructively, but putting root on this
SSD means creating a `root_lv` inside the existing volume group, which the role
does not support. There is now room for it: removing the orphaned
`prometheus_snap` snapshot returned 200G, so the group has about 276G free.

Rory's view on 2026-12-10 was that this is not urgent. Root is at 13% on a 58G
card and Prometheus data already lives on the SSD, so the write-wear argument
is weaker here than on the cluster nodes.

#### One manual step outside the repo

lib-pi-04 answers `prometheus.houli.eu` and `lib-pi-06.home` with the old
`.226` from hand-managed config, and it will keep doing so until Rory changes
it there. Right now that is most of the lab's resolver. The `dnsmasq.yaml`
change in this repo only takes effect when the cluster returns and
`pihole.yaml` runs.

Status: resolved

# 04: Power lib-pi-06 back on

## Context

`lib-pi-06` is the off-cluster Prometheus host. It is down, which blocks the
Prometheus half of issue 03 and means nothing in the lab is being scraped.

It is in `pis_monitor_only`, so it takes `common` and `node_exporter` but not
`set_static_ip` or the root-to-SSD migration. Rory's stated intent is to bring
it into the same setup as the others eventually: root on SSD and a static IP
from the playbook. That graduation is issue 06.

## Acceptance

- Host up and reachable
- Prometheus serving

### 2026-12-06 — power it on and leave its network alone

Settled with Rory. Power the host on and change nothing else about it.

**Its DNS stays as-is.** Every scrape target in `prometheus.yml.j2` is a
hostname, and `set_static_ip` writes only the two cluster Pi-hole addresses as
nameservers. Both Pi-holes are in the cluster and were confirmed silent on
2026-12-06, so if lib-pi-06 resolves through them, Prometheus comes up unable
to resolve any target and every job fails on DNS rather than on a refused
connection. lib-pi-06 is excluded from `set_static_ip`, so its resolver was set
by hand and cannot be read while the host is off.

lib-pi-04 at `192.168.1.15` is up and answering with current records, including
`omv.houli.eu` at `192.168.1.241`, so pointing lib-pi-06 at it would make
Prometheus useful immediately. Rory declined, and that is the right call: it
would be undeclared config that issue 06 then has to unwind when
`set_static_ip` takes over this host and writes the Pi-hole addresses back. A
data gap costs nothing and closes itself at step 5 of the restart.

**Expect two kinds of noise, neither a fault.**

- Every target alerts, Alertmanager is in the cluster, so nothing is delivered
  and Prometheus logs send failures. A burst of resolved notifications arrives
  when the cluster returns.
- The `dead_mans_switch` timer posts daily to the Alertmanager API and fails
  until the cluster is up. That is the switch working as designed.

One Pi caveat: a Pi has no RTC, so it boots with a stale clock. Prometheus
refuses samples outside its head window, so if Docker starts it before
systemd-timesyncd syncs, the log may show out-of-bounds sample errors. It
settles itself.

**Separate finding worth not losing.** lib-pi-04 is serving DNS for the whole
lab right now and nothing in this repo declares it. Its records are already
correct for the new NAS, so someone updated them by hand. That is the same
undeclared-state pattern as lib-pi-06 and it is what issue 06 is for.

### 2026-12-10 — host up, but it had filled its SD card

Powered on. It came back on a DHCP address, `192.168.1.93`, rather than the
`.226` it used to hold, and root was **100% full with 0 bytes free**. The
journal error Rory saw was a symptom of that, not a cause: the journal is only
47.5M.

**The cause was a backup job writing to a dead NFS mount.** `/etc/fstab`
carried `192.168.1.96:/lvm-backups /mnt/lvm-backups nfs defaults 0 0`. That is
the NAS that died on 2026-10-20, and with no `nofail` the mount simply failed,
leaving an empty directory on the root filesystem. A nightly 23:00 cron job
then tarred the 200G `prometheus` logical volume into it, landing 16-17G per
night on a 58G SD card. Four nights filled it; the fourth tarball was truncated
mid-write, and the job could not even remove its own LVM snapshot afterwards
because LVM could not write its metadata archive.

This is the same class of fault as the mergerfs branch trap recorded in the NAS
roles: a directory that exists with nothing mounted on it accepts writes onto
the root filesystem.

**None of it was in the repo.** The script, the cron entry, the directory and
the fstab line all came from `infra/roles/iscsi_target`, deleted on 2026-05-16
in commit `e33d41d` "remove iscsi stuff". Deleting a role removes the code, not
what it has already deployed. The `#Ansible:` comment on the crontab was a
fossil of a role that no longer exists.

The script's cleanup was not broken, which is worth recording so nobody goes
looking for a bug in it. `delete_old_files(days=30)` works. At ~17G a night,
30-day retention needs roughly 500G. That was reasonable against a NAS share
and impossible on the SD card, and also impossible on the SSD, whose volume
group had 76G free.

#### Removed, not recreated

Rory decided the Prometheus data does not warrant this. The backup protected
logical volumes that lib-pi-06 served over iSCSI to Plex, Grafana and the
*arrs, and Longhorn replaced all of that. Removed: the cron job, the
`/opt/backup-scripts` directory, the dead fstab line (a copy is at
`/etc/fstab.bak-20261210`), the orphaned `prometheus_snap` logical volume, and
the `/mnt/lvm-backups` directory. Root went from 100% to 13%, and 200G of
allocation returned to the volume group.

#### Prometheus itself is fine

Healthy and serving through its nginx proxy. 41 active targets with 2 up,
lib-pi-04 and itself, which is correct with the cluster off. Note that
Prometheus does not publish 9090 to the host; only nginx publishes 80 and 443,
so check it with
`curl -sk -H "Host: prometheus.houli.eu" https://localhost/-/healthy`.

#### The DNS prediction in the entry above did not come true

That entry warned the host would lose all name resolution once it took the
fleet's static config, since its nameservers become the two cluster Pi-holes
and both are down. It did not happen. The router's IPv6 router advertisement
supplies a resolver, and netplan leaves `accept-ra` on, so systemd-resolved
lists `fe80::daec:e5ff:fe15:5028` alongside the two static addresses and is
actively using it. `lib-pi-04.home` resolves, `deb.debian.org` resolves, and
`apt-get update` returns 0.

Worth knowing that this rests on the router advertising a resolver. If it
stopped, the host would fall back to two dead addresses with nothing else.

# Stand up an off-cluster standby DNS resolver on lib-pi-06

Decisions settled with Rory on 2026-12-11. Ready for tickets.

Split out of `.scratch/pi-04-rebuild/`, which this effort gates. lib-pi-04
cannot be wiped and rebuilt as a k3s worker until this is live, because its
Docker Pi-hole is the only resolver outside the cluster.

## Goal

A standby Pi-hole in Docker on lib-pi-06. It serves no client. If the cluster
goes down, Rory SSHes to lib-pi-06, checks the container is up, and changes the
router's DNS setting to point at it by hand.

## Why it has to exist

The router hands out `192.168.1.251` and `192.168.1.252`, the two in-cluster
Pi-holes. They are redundant against a node failure, on different nodes with a
MetalLB speaker everywhere, and not against a cluster failure.

During the 2026-10-20 to 2026-12-11 outage, DNS kept working only because
lib-pi-04 sat outside the cluster. Ansible needs `.home` resolution to reach the
nodes at all: the Longhorn playbook failed at fact gathering on 2026-12-11
purely because the Mac was on ISP DNS. A cluster outage with no off-cluster
resolver means no `.home` names at the moment they are needed to fix it.

Adding a public resolver to the router does not cover this. Resolvers are not
strictly ordered, so `.home` queries can land on the public one and return
NXDOMAIN.

lib-pi-06 is the host because it is off-cluster, already runs Docker for
Prometheus, and came through the outage untouched.

## What it carries

The thirteen `.home` node records, three hand-written names, and the default
adlist. Nothing else.

Most of `customDnsEntries` in `infra/roles/pihole/files/dnsmasq.yaml` is dead
weight here: eighteen of its twenty names resolve to `192.168.1.250`, the
in-cluster Traefik load balancer, which is down in exactly the situation the
standby exists for. The `.home` records are what Ansible needs to reach the
nodes and fix things. The adlist is there so the standby is usable as the house
resolver while it is in service.

### The node records are templated from the inventory

Rendered from the `static_ip` values in `infra/inventory.yaml` when the playbook
runs. That list has already drifted twice in `dnsmasq.yaml`: lib-pi-06 sat at a
stale `.226` after it moved, and lib-pi-04's entry is a hand-kept exception.
Templating avoids a third hand-maintained copy.

### The three hand-written records

- `omv.houli.eu` at `.241`, convenience only, since OMV answers on `.241`
  directly.
- `prometheus.houli.eu` at `.239`. This one matters. After the nginx split there
  are two name-based vhosts on lib-pi-06, so reaching the host by IP lands on
  whichever nginx treats as default. Getting to Prometheus during an outage
  depends on this name resolving, and Prometheus is what Rory would be reading.
- The standby UI's own hostname, which is why the UI is reachable by name during
  an outage. The IP is the fallback.

### Nothing pulls at runtime

No timer on lib-pi-06 pulls from the repo or from the cluster Pi-holes. The
config is written by Ansible and sits still until the next run. Host addresses
change rarely, and a standby with one stale entry still beats no off-cluster
resolver. Accepted on 2026-12-11 as the cost of a much smaller change.

This also drops the idea of making the records a single source of truth rendered
into both consumers. The cluster Pi-hole deploy is untouched by this effort,
with one exception added on 2026-12-17: the upstream DNS servers come from one
shared variable for all three Pi-holes, which issue 04 wires into the cluster
role.

## The nginx split

`infra/roles/prometheus` owns nginx today, in `tasks/nginx.yaml` and
`templates/docker-compose.yaml.j2`. Adding the Pi-hole vhost and a second
service there would make the prometheus role deploy Pi-hole. Rory chose the
larger change on 2026-12-11 on the grounds that the coupling would otherwise
never get fixed.

### Services register by drop-in

A new `nginx_proxy` role owns `nginx.conf`, the `conf.d` directory, the
certificate mounts, the `data_service` network and its own compose project. Each
service role templates `conf.d/<service>.conf`, runs its own compose project
with `data_service` declared external, and reloads nginx when its vhost changes.
Chosen so that the next service on this host touches only its own role.

Three costs come with it. Three compose projects replace one. The
`data_service` network has to exist before any service project starts, so the
playbook runs `nginx_proxy` first. And a vhost change needs
`docker exec nginx_reverse_proxy nginx -s reload`, which is a service role
reaching into another role's container.

A fourth role came out of it on 2026-12-16. `/mnt/nginx` is a logical volume
the prometheus role created, so running `nginx_proxy` first would have it
writing into an unmounted directory on a rebuilt host. The volume setup moved to
a shared `lvm_volumes` role, parameterised and fed from
`group_vars/prometheus/main.yaml`. Rory chose this over moving the nginx config
off the volume to `/opt/containers/nginx_proxy`.

One improvement falls out: a Prometheus run stops recreating nginx. Today
`docker-compose up --force-recreate -d` bounces both containers on every run.

### Why the UI goes behind nginx rather than on a second host port

The certificate at `/etc/letsencrypt/live/houli.eu` is a wildcard for
`*.houli.eu`, so a new vhost needs no certbot work. `nginx.conf` already has
`include /etc/nginx/conf.d/*.conf`, so a vhost drops in. The compose file
already defines the `data_service` bridge network and the existing vhost proxies
to `http://prometheus:9090` by container name, so the Pi-hole UI needs no
published host port at all.

It gets a hostname of its own rather than a subpath, because the Pi-hole admin
UI behind a path prefix is awkward. Port 53 does not pass through nginx, so an
nginx failure costs the UI and not DNS.

## Prometheus pins to the standby, and nothing else monitors it

`templates/docker-compose.yaml.j2` pins the Prometheus container to
`dns: 192.168.1.15`, lib-pi-04's Pi-hole. That moves to the standby.

Pointing it at the in-cluster Pi-holes instead was considered and rejected.
`prometheus.yml.j2` renders every node_exporter target as `'{{ host }}:9100'`
over `groups['all_nodes']`, with a comment saying the hostnames are deliberate,
so Prometheus needs `.home` resolution for every scrape. Pinning it at the
cluster would blind the only monitoring that survives a cluster outage, which is
how the lib-pi-05 network wedge and the NAS failure were both seen.

Pinning it at the standby on the same host adds no failure domain: if lib-pi-06
is up, both are up, and if it is down, Prometheus is down regardless.

No probe and no alert are built for the standby. The pin is the check. A broken
standby shows up as every node_exporter target going down at once, which is loud
and already alerted on.

## Two port conflicts on lib-pi-06, checked 2026-12-11

- **53.** `systemd-resolved` is active and holds `127.0.0.53:53` and
  `127.0.0.54:53`. Publishing the container on `0.0.0.0:53` collides with it.
  Publishing on `192.168.1.239:53` does not, and is preferable to disabling the
  stub listener on a host that resolves its own names through it.
- **80 and 443.** `nginx_reverse_proxy` already publishes both. The drop-in
  decision removes this conflict rather than working around it: the Pi-hole
  container publishes no HTTP port.

## Tickets

Written 2026-12-16 under `issues/`. They run in order, since 01 creates the
network and the `conf.d` directory the other two attach to.

- `01-split-nginx-out-of-prometheus.md` — ready-for-human, it touches the live
  reverse proxy
- `02-standby-pihole-role.md` — ready-for-agent, its open decisions settled on
  2026-12-17
- `03-repoint-prometheus-dns.md` — ready-for-agent, one line
- `04-cluster-pihole-shared-upstream.md` — ready-for-human, it changes the
  cluster Pi-hole deploy

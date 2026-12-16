Status: needs-info
Blocked by: 01

# 02: Build the standby Pi-hole role on lib-pi-06

## Context

The standby is the off-cluster resolver that lets lib-pi-04 be wiped. It serves
no client. Rory switches the router's DNS to it by hand during a cluster outage.
See `../spec.md` for why it exists and what it carries.

## What changes

A new `infra/roles/pihole_standby`, targeting lib-pi-06, with its own compose
project:

- Publishes DNS on `192.168.1.239:53`, TCP and UDP. Not `0.0.0.0:53`:
  `systemd-resolved` on that host holds `127.0.0.53:53` and `127.0.0.54:53`, and
  binding the wildcard collides with it. Binding the host address avoids the
  collision without disabling the stub listener that the host resolves its own
  names through.
- Publishes no HTTP port. It joins `data_service` as an external network and
  nginx proxies the UI by container name, the way `prometheus:9090` already
  works.
- Templates `/mnt/nginx/conf.d/pihole.conf` and reloads nginx, per issue 01.
  The wildcard `*.houli.eu` certificate already covers whatever name it gets, so
  there is no certbot work.
- Takes the admin password from `vault_pihole_admin_password`, which the
  in-cluster role already uses.

## The records it serves

Thirteen node records templated from the `static_ip` values of `all_nodes` in
`infra/inventory.yaml`, and three hand-written entries:

- `omv.houli.eu` at `192.168.1.241`
- `prometheus.houli.eu` at `192.168.1.239`
- the standby UI's own hostname at `192.168.1.239`

Plus the default adlist, so the standby is usable as the house resolver while it
is in service. Nothing from `customDnsEntries` in
`infra/roles/pihole/files/dnsmasq.yaml`: eighteen of those twenty names point at
the in-cluster load balancer and are dead during an outage.

## Why needs-info

Three things need Rory before this is AFK-ready.

1. **The UI hostname.** `pihole-standby.houli.eu` is the proposal.
   `pihole-3.houli.eu` would match the cluster naming but reads as a third
   active instance, which it is not.
2. **The image tag.** `docker-server/roles/pihole` ran `pihole/pihole:latest`
   and the chart pins no tag either. Pin an explicit one here. This also settles
   where the records go: Pi-hole v6 moved configuration to
   `/etc/pihole/pihole.toml` with `FTLCONF_`-prefixed environment variables,
   and v5 used `/etc/dnsmasq.d` with the older variables. Confirm the mechanism
   against the tag actually pinned rather than assuming either.
3. **The upstream resolver.** Nothing in `infra/roles/pihole/files/values.yaml`
   or `dnsmasq.yaml` sets one, so the cluster Pi-holes are running on a chart or
   image default. Set one explicitly here rather than inheriting it.

## Acceptance

- `dig @192.168.1.239 lib-pi-01.home` returns `192.168.1.234`
- All thirteen node records answer, and match `ansible-inventory` output
- The three hand-written names answer
- A known ad domain is blocked
- The UI loads over TLS at its hostname, and the container publishes no port 80
- `ss -lnup` on the host shows the standby on `192.168.1.239:53` with
  `systemd-resolved` still on its two loopback addresses

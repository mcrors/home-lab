Status: ready-for-agent
Blocked by: 02

# 03: Repoint the Prometheus container at the standby

## Context

`infra/roles/prometheus/templates/docker-compose.yaml.j2` pins the Prometheus
container to `dns: 192.168.1.15`, which is lib-pi-04's Pi-hole. Wiping that host
breaks DNS inside the container, and `prometheus.yml.j2` renders every
node_exporter target as `'{{ host }}:9100'` over `groups['all_nodes']`, so every
scrape needs `.home` resolution.

The in-cluster Pi-holes were considered and rejected as the target. They would
make the whole cluster a dependency of the only monitoring that survives a
cluster outage. The standby sits on the same host as Prometheus, so pinning
there adds no failure domain.

## What changes

One line: `dns: 192.168.1.15` becomes `dns: 192.168.1.239`. Docker's `dns:` key
takes an address, so this is the host address the standby publishes on rather
than the container name.

This pin is also the only check on the standby. No probe and no alert are built
for it. A broken standby shows up as every node_exporter target going down at
once, which is loud and already alerted on.

## Acceptance

- `docker exec prometheus getent hosts lib-pi-01.home` resolves
- All node_exporter targets are up in Prometheus after the change
- Targets stay up after lib-pi-04 is powered off, which is the real test and
  belongs to the first ticket of `.scratch/pi-04-rebuild/`

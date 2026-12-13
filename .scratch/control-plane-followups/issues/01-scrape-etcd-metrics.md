Status: ready-for-human

# Scrape etcd's metrics and graph the fsync tail

## Context

Each k3s server runs an embedded etcd that publishes a full Prometheus metrics
endpoint, and Prometheus collects none of it. Confirmed 2026-12-13: `:2381` is
bound to `127.0.0.1` only, so lib-pi-06 cannot reach it.

```
$ ss -ltnp | grep 2381
LISTEN 0 4096 127.0.0.1:2381 0.0.0.0:*  users:(("k3s-server",pid=...))
```

This cost real time. Across 12-11 to 12-13 every latency question needed a fresh
SSH measurement rather than a graph, and the question that mattered most, whether
the fsync tail was new or had always been there, was never answerable because no
history existed. The answer had to be inferred from `node_exporter`'s *average*
write latency instead.

## Scope

**1. Bind the endpoint so Prometheus can reach it.** An `etcd-arg` in both
`config-init.yaml.j2` and `config-join.yaml.j2`, alongside the existing
`election-timeout` and `heartbeat-interval`:

```yaml
etcd-arg:
    - "election-timeout=15000"
    - "heartbeat-interval=1500"
    - "listen-metrics-urls=http://{{ static_ip }}:2381"
```

Bind to the node's own address, not `0.0.0.0`. The endpoint is unauthenticated
and exposes cluster internals, though no secrets.

**2. Add the scrape job** to `infra/roles/prometheus/templates/prometheus.yml.j2`,
targeting `groups['k3s_servers']` on `:2381`, with the `cluster` relabel the other
jobs use.

**3. Alert on the tail**, since that is what actually breaks things. etcd's own
guidance is p99 `wal_fsync` under 10ms; this hardware ran 256-512ms while failing
and 4ms at p50 while healthy.

## The metrics worth having

| metric | what it answers |
|---|---|
| `etcd_disk_wal_fsync_duration_seconds` | the p99 tail, the number this whole effort is about |
| `etcd_disk_backend_commit_duration_seconds` | commit latency, which reached 1024ms |
| `etcd_server_has_leader` | quorum loss, found by hand during the 12-12 outage |
| `etcd_server_leader_changes_seen_total` | election churn, 43 in one 25-minute window |
| `etcd_server_slow_apply_total` | "apply took too long" without reading logs |
| `etcd_network_peer_round_trip_time_seconds` | peer RTT, 1638ms on the leader |
| `etcd_mvcc_db_total_size_in_bytes` vs `_in_use_bytes` | fragmentation, so a defrag is visible as due |

**The sleeper benefit.** etcd is embedded in the k3s process, so `:2381` also
exposes `go_*` and `process_*` metrics for all of k3s. That gives `go_goroutines`
and `go_memstats_heap_alloc_bytes` per server as history. Those are exactly the
numbers that exposed lib-potato-03 as an outlier (8473 goroutines against 3095)
and led to the agent convergence finding on 12-13. With a graph that was visible
on day one rather than hour nine. Nothing else scraped provides k3s heap or
goroutine counts.

## Traps

- **The Jinja whitespace trap.** A key added after the final `{% endfor %}` in
  `prometheus.yml.j2` breaks the template. Place the new job carefully and
  validate with `lstrip_blocks=False` before it goes near the host.
- **Applying the `etcd-arg` restarts k3s on each server.** Roll one host at a time
  with `--tags server --limit <host>`, leader last. `serial: 1` does not serialise
  recovery: the role's `wait_for` on `/etc/rancher/k3s/k3s.yaml` returns instantly
  because the file already exists, while k3s needs 75-100s to come back.
- **Low-traffic NaN.** At ~7 writes/sec a `histogram_quantile` over a window with
  no fsyncs returns NaN, so p99 panels show gaps when the cluster is quiet. That
  is the maths being honest, not a broken dashboard.

## Dashboard

Grafana.com ID **25766**, "Etcd Cluster Overview". Validated against etcd 3.7 and
this cluster reports 3.5 (`etcd_cluster_version{cluster_version="3.5"}`), so expect
some panels to be empty rather than wrong.

Grafana currently takes dashboards through the UI: `downloadDashboards` and
`dashboardProviders` are both commented out in
`infra/roles/grafana/files/values.yaml`. Importing 25766 by ID is the quick path.
Wiring it into the repo so it is reproducible is separate work and should be its
own ticket if wanted.

## Why ready-for-human

The repo changes are mechanical, but applying them rolls the control plane one
host at a time with a verification step between each. That is not AFK work.

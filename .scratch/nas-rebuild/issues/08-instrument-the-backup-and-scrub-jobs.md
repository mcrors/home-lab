Status: ready-for-agent

# 08: Expose backup and scrub results as metrics

## Context

Nothing can see whether the nightly backup or the quarterly scrub worked. Both
log to the journal and that is all. `node_exporter` runs with no extra
collectors, so neither of the two mechanisms that would surface them exists:

```
ExecStart={{ node_exporter_bin_path }}/node_exporter --web.listen-address=:{{ node_exporter_port }}
```

## Two parts

**`--collector.systemd`** gives `node_systemd_unit_state{name=...,state="failed"}`
and `node_systemd_timer_last_trigger_seconds` with no script changes. That
covers "did it fail" and "when did it last fire".

**`--collector.textfile`** serves a directory of `.prom` files, which the
scripts write at the end of a run. That is the standard pattern for batch jobs
and carries the detail worth having: exit code, duration, files transferred,
bytes moved, scrub error count per filesystem, and a last-success timestamp.

The last-success timestamp is the one that matters most. A failure alert cannot
see a job that silently stopped running; a stale timestamp can.

## Decision to make first

Whether to enable the collectors fleet-wide or only on `nas` and `backup`.
`node_exporter` is installed from `all_nodes`, so changing the role's
`ExecStart` affects all thirteen hosts. The systemd collector queries D-Bus per
unit, which is not free on a Pi, and no other host has batch jobs worth
watching this way. A `group_vars` override for the two hosts is probably the
right shape, but it is Rory's call.

## Acceptance

- `curl :9100/metrics` on both hosts shows the systemd unit states and the
  textfile metrics
- A deliberately failed backup run changes the metrics

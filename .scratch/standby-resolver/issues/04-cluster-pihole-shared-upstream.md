Status: ready-for-human
Blocked by: 02

# 04: Point the cluster Pi-holes at the shared upstream variable

## Context

Issue 02 adds `pihole_upstream_dns` to `infra/group_vars/all/main.yaml` and
uses it for the standby. The cluster Pi-holes still take their upstream servers
from the chart's defaults, `DNS1: "8.8.8.8"` and `DNS2: "8.8.4.4"` in chart
2.35.0. Nothing in the repo shows where cluster queries go.

Rory chose on 2026-12-17 to define the upstream servers once for all three
Pi-holes. It is a separate ticket because the spec keeps the cluster deploy out
of the standby effort. This ticket is the one deliberate exception to that.

## What changes

In `infra/roles/pihole/tasks/instance.yaml`, the inline `values:` block gains:

```yaml
DNS1: "{{ pihole_upstream_dns[0] }}"
DNS2: "{{ pihole_upstream_dns[1] }}"
```

The values go in the inline block, since the files under `files/` are static
and Ansible does not render them.

The chart renders `DNS1` and `DNS2` into one environment variable,
`FTLCONF_dns_upstreams: 8.8.8.8;8.8.4.4`, which is the setting the standby uses.
Checked with `helm template` against 2.35.0 on 2026-12-17.

The chart has exactly two slots, so the variable must hold exactly two servers.
A comment next to the variable in `group_vars/all/main.yaml` says so.

## What the run does

The values match the chart defaults, so the rendered Deployment is identical
and the pods do not restart. Helm records a new revision only.

A later change to `pihole_upstream_dns` does change the pod spec, and each
release then restarts in turn. The role verifies each instance before it moves
to the next, so one Pi-hole serves DNS at all times.

Run the role in check mode first and confirm the diff is empty.

## Acceptance

- `kubectl -n pihole exec deploy/pihole-1 -- pihole-FTL --config dns.upstreams`
  returns `[ 8.8.8.8, 8.8.4.4 ]`, and the same for `pihole-2`
- Changing `pihole_upstream_dns` and running in check mode shows the change in
  both releases and in the standby compose file

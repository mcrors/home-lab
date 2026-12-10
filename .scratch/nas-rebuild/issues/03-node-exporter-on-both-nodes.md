Status: ready-for-agent

# 03: Scrape lib-pi-07 and lib-pi-08

## Context

Both hosts are in `all_nodes`, so `observability.yaml` will install
`node_exporter` on them and add them to the Prometheus scrape list without any
change to the repo. Neither has been run against them yet.

Prometheus runs off-cluster on `lib-pi-06`, which is currently powered down, so
the scrape-list half cannot be applied.

## Why needs-info

The `node_exporter` half could run now against the two nodes. Worth checking
with Rory whether to do it in two passes or wait and do the whole playbook once
lib-pi-06 is up.

## Acceptance

- `node_exporter` answering on both hosts
- Both appear as targets in Prometheus

### 2026-12-06 — the needs-info is answered, and one stale target removed

**One pass, after lib-pi-06 is up.** Rory's stated goal is to get things working
one at a time without creating future work, and he does not mind having no
metrics until the cluster is back. Running `node_exporter` now and the scrape
list later would be two passes over the same playbook for no benefit, so this
waits on issue 04 and then runs whole.

`prometheus.yml.j2` had a hardcoded `lib-hp-01.home:9100` target sitting outside
the inventory loop, left there because the old NAS was not an Ansible-managed
node. It is now a permanent scrape failure, so it is removed. Nothing replaces
it: `all_nodes` already contains `lib-pi-07.home` and `lib-pi-08.home`, verified
with `ansible-inventory --graph all_nodes`, so the existing loop covers both.

That means this ticket needs no repo change at all. It is a playbook run.

### 2026-12-10 — node_exporter done, the scrape list is blocked on the cluster

`observability.yaml --tags node_exporter --limit 'lib-pi-07.home,lib-pi-08.home'`
ran clean, `ok=11 changed=9 failed=0` on both. Verified: the service is `active`
on each and `/metrics` serves 824 series on lib-pi-07 and 1154 on lib-pi-08.

**The scrape-list half cannot be applied yet, and not for the reason this
ticket assumed.** It is not that lib-pi-06 was down; that host is up and
serving. The `prometheus` play fails at `prometheus : Get prometheus-scraper
token`, which reads a ServiceAccount token from the k3s API:

```
fatal: [lib-pi-06.home -> localhost]: FAILED! =>
  HTTPSConnectionPool(host='192.168.1.249', port=6443) ... No route to host
```

That task runs before the config template, so `prometheus.yml` is never
rendered. The template needs `prometheus_scraper_token` and there is no way to
produce it without the cluster. Found by running in `--check` first.

So the live Prometheus config is still the pre-rebuild one. Its
`node_exporter` job scrapes twelve targets including `lib-hp-01.home:9100`, the
dead NAS, and has no entry for lib-pi-07 or lib-pi-08. The repo is correct and
the deployed config is stale.

#### Remaining

Re-run `observability.yaml --tags prometheus` once the k3s API answers. This is
now recorded in `CLUSTER-RESTART.md`. It needs no repo change.

Note when running it: lib-pi-06 moved to `192.168.1.239`, and lib-pi-04 still
serves a wrong record for that name, so pass `-e ansible_host=192.168.1.239`
until DNS is fixed.

After it runs, validate the rendered file rather than trusting the exit code.
The `lib-hp-01.home:9100` target sat directly after a Jinja `{% endfor %}`, and
Ansible renders with `trim_blocks=True` and `lstrip_blocks=False`, so the
indentation of that `endfor` line is prepended to whatever follows it. Removing
the line should be safe, because the stray whitespace now lands on a blank line
rather than on a YAML key, but confirm it with
`docker exec prometheus promtool check config /etc/prometheus/prometheus.yml`.

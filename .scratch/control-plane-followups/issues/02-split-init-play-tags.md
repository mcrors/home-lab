Status: ready-for-agent

# Give the init play's roles their own tags

## Context

The "Setup initial k3s server" play in `infra/playbooks/k3s.yaml` carries a single
`tags: init` and runs two roles:

```yaml
- name: Setup initial k3s server
  hosts: k3s_servers[0]
  roles:
    - role: k3s/server
      vars:
        k3s_cluster_init: true
    - role: k3s/kube_vip
  tags: init
```

So `--tags init` is the only way to reach `k3s/kube_vip`, and it drags `k3s/server`
with `k3s_cluster_init: true` along with it. That renders `config-init.yaml.j2`,
the template carrying `cluster-init: true` and **no `server:` line**, over
lib-potato-01's live config. On a running cluster that reconfigures the first
server as a cluster initialiser rather than a joiner.

This is the same shape of problem as the `config` tag, which bundled metallb with
cert_manager and k3s_config and is why the 2026-10-17 cert-manager upgrade was
abandoned rather than attempted. That one was fixed by giving each role its own
tag; this play needs the same treatment.

## Scope

Add per-role tags, keeping the play-level `init` tag so existing behaviour is
unchanged:

```yaml
  roles:
    - role: k3s/server
      vars:
        k3s_cluster_init: true
      tags: [init, server_init]
    - role: k3s/kube_vip
      tags: [init, kube_vip]
  tags: init
```

Role tags are additive to the play tag, so `--tags init` still runs both exactly
as before, and `--tags kube_vip` runs kube-vip alone.

Add a comment saying why, in the same spirit as the one now on the `config` play:
that `--tags init` rewrites the first server's config as an initialiser, so the
kube_vip tag exists to avoid needing it.

## Verification

No deploy. Confirm the scoping with `--list-tasks` and nothing else:

```
ansible-playbook playbooks/k3s.yaml --tags kube_vip --list-tasks
ansible-playbook playbooks/k3s.yaml --tags init --list-tasks
```

The first should show only the kube_vip role's tasks. The second should be
unchanged from before the edit.

## Why ready-for-agent

Repo-only, verifiable with `--list-tasks`, and nothing is applied to the cluster.

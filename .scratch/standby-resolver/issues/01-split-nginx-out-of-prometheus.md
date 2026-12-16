Status: resolved

# 01: Split nginx out of the prometheus role

## Context

`infra/roles/prometheus` deploys nginx today. It owns `tasks/nginx.yaml`,
`templates/nginx.conf.j2`, `templates/nginx-http.conf.j2`, and a
`docker-compose.yaml.j2` holding both the prometheus and nginx services plus the
`data_service` bridge network.

Nothing else can register a vhost without that role growing a second service it
has no business owning. Issue 02 needs exactly that.

## What changes

`/mnt/nginx` is an ext4 logical volume in `prometheus_vg`, created and mounted
by `infra/roles/prometheus/tasks/volume-setup.yaml` from the `prometheus_lvs`
list. Two roles now write to volumes in that group, and `nginx_proxy` has to run
first, so a new `infra/roles/lvm_volumes` owns the volume setup. It takes
`lvm_disk`, `lvm_vg_name` and `lvm_volumes`, read from
`infra/group_vars/prometheus/main.yaml`. Without this, a rebuilt host has
`nginx_proxy` write into an unmounted `/mnt/nginx` and the prometheus role then
mounts the volume over the top and hides the files.

A new `infra/roles/nginx_proxy` owns:

- `/mnt/nginx/nginx.conf`, moved from `templates/nginx.conf.j2`. It already ends
  with `include /etc/nginx/conf.d/*.conf`, so no change to its contents is
  needed.
- `/mnt/nginx/conf.d/`, a new directory. The compose file mounts the whole
  directory at `/etc/nginx/conf.d:ro` in place of today's single-file mount of
  `nginx-http.conf` onto `conf.d/default.conf`. Drop-ins do not work until this
  changes.
- The two certificate mounts from `/etc/letsencrypt/live/houli.eu`.
- Its own compose project, publishing 80 and 443, declaring the `data_service`
  network with `name: data_service` so that this project creates it.

`infra/roles/prometheus` then keeps only the prometheus service in its compose
file, declares `data_service` as `external: true`, and templates its vhost to
`/mnt/nginx/conf.d/prometheus.conf` instead of `/mnt/nginx/nginx-http.conf`. The
vhost body is unchanged; it already proxies to `http://prometheus:9090` by
container name.

`infra/playbooks/observability.yaml` runs `lvm_volumes`, then `nginx_proxy`,
then `prometheus`, in one play. The network has to exist before a project
declaring it external can start, and `/mnt/nginx` has to be mounted before
`nginx_proxy` writes into it. One play rather than three also keeps each role's
reload handler visible to the others.

A vhost change reloads nginx with
`docker exec nginx_reverse_proxy nginx -s reload`, notified by the template
task in the owning service role.

## Host cleanup

`/mnt/nginx/nginx-http.conf` is left behind by the mount change and should be
removed. `/mnt/nginx/streams-enabled` is created by `tasks/nginx.yaml` and is
referenced by nothing in `nginx.conf.j2`; drop the directory and the task that
creates it unless there is a use for it that is not in the repo.

## Acceptance

- `https://prometheus.houli.eu` serves over TLS as before
- `/mnt/nginx/conf.d/` holds one file per service, `prometheus.conf` to start
- `docker network inspect data_service` shows the network created by
  `nginx_proxy`, and the prometheus project joined to it
- A prometheus-only run does not recreate the nginx container. Today
  `docker-compose up --force-recreate -d` bounces both on every run
- `nginx -t` passes inside the container after the reload
- `findmnt /mnt/nginx` still shows the volume mounted, and `lvs` shows both
  logical volumes unchanged

## Why ready-for-human

This touches the live reverse proxy and Prometheus on lib-pi-06, and there is a
window where nginx has no vhost at all if the mount changes before the drop-in
lands. Rory confirms before it runs.

## Comments

### 2026-12-16 — repo change written, not deployed

Decision taken first: `/mnt/nginx` is a logical volume the prometheus role
creates, which conflicts with running `nginx_proxy` before it. Three options
were put to Rory — move the config to `/opt/containers/nginx_proxy` and drop the
volume, extract a shared `lvm_volumes` role, or give `nginx_proxy` its own
volume-setup tasks. Rory chose `lvm_volumes`. The body above is updated to match.

Written:

- `infra/roles/lvm_volumes/` — the moved volume setup, plus an assert so a host
  with volumes declared but no disk or group name fails instead of half-building
  a volume group.
- `infra/group_vars/prometheus/main.yaml` — `lvm_disk`, `lvm_vg_name`,
  `lvm_volumes` and `nginx_proxy_conf_root`. The group holds one host. The
  `backup` group already stores `data_mounts` this way.
- `infra/roles/nginx_proxy/` — `nginx.conf`, `conf.d/`, the cert mounts, ports
  80 and 443, `data_service` as creator, its own compose project at
  `/opt/containers/nginx_proxy`, and removal of the two stale paths.
- `infra/roles/prometheus/handlers/main.yaml` and `tasks/vhost.yaml`.
- `nginx-http.conf.j2` renamed to `prometheus-vhost.conf.j2`. The body is
  unchanged except `server_name`, which now reads `prometheus_vhost_name`.
- `docker-compose.yaml.j2` keeps one service and declares `data_service` as
  `external: true`.
- `observability.yaml` runs `docker`, `lvm_volumes`, `nginx_proxy`, `prometheus`
  in that order in one play. `nginx_proxy` also gets its own `nginx` tag.

Three things decided while writing it:

1. **Each service role carries its own `Reload nginx` handler.** A single
   handler in `nginx_proxy` only resolves for roles in the same play, which
   would force every future service on this host into the prometheus play.
   Handlers flush at the end of the play, so the reload lands after the service
   role's `docker-compose up` and the upstream container name resolves.
2. **`nginx_proxy` drops `--force-recreate`; the prometheus role keeps it.**
   Prometheus picks up a changed `prometheus.yml` through that recreate today,
   and changing it is a separate job.
3. **`pvcreate {{ prometheus_vg_name }}` was passing a volume group name where
   `pvcreate` wants a device.** The `creates:` guard hides it on lib-pi-06 and
   it would fail on a rebuild. It is `pvcreate {{ lvm_disk }}` in the new role.

Checked, all static: `ansible-playbook playbooks/observability.yaml
--syntax-check` passes, `ansible-inventory --host lib-pi-06.home` resolves all
four new vars, and nothing in the repo still references `prometheus_lvs`,
`prometheus_disk`, `prometheus_vg_name`, `nginx-http.conf` or
`streams-enabled`.

Not done. Every acceptance criterion is runtime and none has been checked. The
live state of lib-pi-06 was never inspected: SSH from the agent sandbox failed
on `publickey`. Rory is reloading the SSH agent so the host can be read before
this runs.

### 2026-12-16 — deployed to lib-pi-06

The live host showed a first-run conflict the static checks could not see. The
running `nginx_reverse_proxy` container and the `data_service` network both
belonged to the `prometheus` compose project. `nginx_proxy` would have failed on
the container name, and its network would have kept the old project label.

One-time manual step, run first: `docker-compose down` in
`/opt/containers/prometheus`. It removed both containers and the network.

Then `ansible-playbook playbooks/observability.yaml --tags prometheus`: 9
changed, 0 failed. Prometheus took 23s to replay its WAL before `/-/ready`
answered.

Acceptance, all checked on the host:

- `https://prometheus.houli.eu/` returns 302 to `/query` with a valid
  certificate, and `/-/ready` reports ready
- `/mnt/nginx/conf.d/` holds only `prometheus.conf`; `nginx-http.conf` and
  `streams-enabled` are gone
- `data_service` carries `com.docker.compose.project=nginx_proxy`, with
  `nginx_reverse_proxy` and `prometheus` attached
- A second run recreated `prometheus` and left `nginx_reverse_proxy` at its
  20:06:40 creation time; 1 changed, no handler fired
- `nginx -t` passes inside the container
- `findmnt /mnt/nginx` shows the volume mounted, and `lvs` shows both logical
  volumes at their old sizes

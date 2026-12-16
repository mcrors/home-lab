Status: ready-for-human

# 01: Split nginx out of the prometheus role

## Context

`infra/roles/prometheus` deploys nginx today. It owns `tasks/nginx.yaml`,
`templates/nginx.conf.j2`, `templates/nginx-http.conf.j2`, and a
`docker-compose.yaml.j2` holding both the prometheus and nginx services plus the
`data_service` bridge network.

Nothing else can register a vhost without that role growing a second service it
has no business owning. Issue 02 needs exactly that.

## What changes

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

`infra/playbooks/observability.yaml` runs `nginx_proxy` before `prometheus`,
since the network has to exist before a project declaring it external can start.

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

## Why ready-for-human

This touches the live reverse proxy and Prometheus on lib-pi-06, and there is a
window where nginx has no vhost at all if the mount changes before the drop-in
lands. Rory confirms before it runs.

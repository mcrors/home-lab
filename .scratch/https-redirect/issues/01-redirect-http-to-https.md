Status: needs-triage

# 01: Decide whether Traefik redirects HTTP to HTTPS

Nothing is decided yet. This ticket records what we found on 2026-12-31 and
the options we discussed. Sit down and decide before any change.

## Current state

Traefik does not redirect HTTP to HTTPS. We checked the repo and the live
cluster.

- `infra/roles/k3s_config/templates/traefik-helm-chart-config.yaml.j2` sets
  the default TLS certificate, the MetalLB IP, the dashboard and the Plex TCP
  port. It has no `ports.web.redirections` block and no redirect middleware.
- The live Traefik deployment defines the `web` (`:8000`) and `websecure`
  (`:8443`) entrypoints. Neither has a redirect argument. The cluster has no
  Traefik Middleware objects.
- `curl -I http://traefik.houli.eu/` returned `404 Not Found`.

What plain HTTP does depends on each ingress:

- An ingress with no entrypoint annotation listens on both `web` and
  `websecure`. It serves its app over plain HTTP.
- An ingress pinned to `websecure` returns a 404 over HTTP. Pi-hole does this
  (`infra/roles/pihole/files/values.yaml:38`).

The Prometheus nginx vhost on lib-pi-06 has its own HTTP to HTTPS redirect.
That vhost does not go through Traefik.

## Options

1. **Global entrypoint redirect.** Add `ports.web.redirections.entryPoint`
   (target `websecure`, scheme `https`) to the HelmChartConfig. One setting
   covers every current and future ingress.
2. **Per-ingress middleware.** Create a Traefik `redirectScheme` middleware
   and attach it to each ingress with an annotation. This gives per-app
   control. Each ingress needs the annotation, and an ingress without it stays
   on plain HTTP.
3. **Leave it as it is.**

Claude leaned toward option 1, starting with `permanent: false` and switching
to permanent after checking the sites. Rory has not decided.

## Trade-offs of a redirect

Costs:

- The chart defaults to a permanent redirect (308). Browsers cache it. Undoing
  it later needs a browser cache clear. `permanent: false` sends a temporary
  redirect while testing.
- Clients that only speak plain HTTP break. Examples are old IoT devices and
  scripts that cannot do TLS.
- Monitors and widgets that use `http://` URLs through Traefik get a redirect.
  The blackbox exporter has `follow_redirects: true`, so its probes would
  still pass with one extra round trip.

Things a redirect does not affect:

- cert-manager uses the Cloudflare DNS-01 solver. No HTTP-01 challenge exists
  to break.
- Plex uses its own TCP entrypoint on port 32400.
- In-cluster calls to `service.namespace.svc` addresses bypass Traefik.

## Open questions

- Does `omv.houli.eu` resolve straight to the NAS, bypassing Traefik? Prometheus
  (`infra/roles/prometheus/templates/prometheus.yml.j2:93`) and Homepage
  (`services/roles/homepage/files/services.yaml:44,47`) use `http://` URLs for
  it. These are the only `http://*.houli.eu` URLs in the repo apart from Plex.
- Is HSTS wanted? HSTS tells browsers to use HTTPS before they send any
  request. It is a separate step and harder to undo than a redirect.
- Does any device on the LAN reach a Traefik ingress over plain HTTP?

## Comments

# Cluster restart checklist

Working artifact for the graceful shutdown started 2026-10-20. Every workload
scaled to 0 during the shutdown is recorded here with its original replica count
and the exact command to restore it.

## Root cause

The NAS at `192.168.1.96` died. The cluster is being shut down until it is back.

That host serves two things the cluster depends on:

- The `plex-media` NFS share, 10Ti RWX. Mounts fail with "No route to host".
- The Longhorn backup target, `nfs://192.168.1.96:/longhorn-backup`, which now
  reports `available: false`.

No new Longhorn backups are being taken. The most recent completed backups are
from 2026-10-19 around 23:01, which is the last night the NAS was up. Those
backups should be intact on its disks, they are simply unreachable until it
returns.

That host is not coming back. See the next section for what replaced it.

## The NAS was replaced

`lib-hp-01` was never repaired. `lib-pi-08` at `192.168.1.241` is the NAS now, a
Pi 5 with a Radxa Penta SATA HAT running OpenMediaVault over three 4TB drives in
a mergerfs pool. `lib-pi-07` at `192.168.1.240` holds the two recovered 10TB
drives as its nightly backup target. Both are powered on and the full history is
in `.scratch/nas-rebuild/`.

As of 2026-12-06 the three shares are exported and verified: `media`,
`downloads` and `transmission` all mount read-write under `nfsvers=4.1` and
accept writes as uid 1000, which is what the media pods run as.

Two things changed that the cluster has to be told about.

**The declared capacities.** `media` is now `8Ti` and `downloads` `1Ti`, sized
against a 10.9 TiB pool shared three ways rather than the old NAS. The paths did
not change: OMV bind-mounts each share under `/export` and exports `/export`
itself as the NFSv4 pseudo-root, so a v4 client still asks for `/media`.

**The Longhorn backup store starts empty.** The 2026-10-19 backups are on a
drive from the old chassis and will not be restored. Rory settled that on
2026-12-06: the cluster starts fresh from whatever is on the volumes when it
comes up, and new backups accumulate from there. Nothing in this file depends on
restoring a backup.

Scale-downs were done imperatively with `kubectl scale`. The repo still declares
the original replica counts, so a full Ansible or Helm run would also restore
them. The commands below are the targeted way to bring things back one at a
time.

## Scaled to 0

| # | Namespace | Kind | Name | Original replicas | Scaled down |
|---|-----------|------|------|-------------------|-------------|
| 1 | `alertmanager` | StatefulSet | `alertmanager` | 1 | 2026-10-20 |
| 2 | `blackbox` | Deployment | `blackbox-prometheus-blackbox-exporter` | 1 | 2026-10-20 |
| 3 | `cert-manager` | Deployment | `cert-manager` | 1 | 2026-10-20 |
| 4 | `cert-manager` | Deployment | `cert-manager-cainjector` | 1 | 2026-10-20 |
| 5 | `cert-manager` | Deployment | `cert-manager-webhook` | 1 | 2026-10-20 |
| 6 | `grafana` | Deployment | `grafana` | 1 | 2026-10-20 |
| 7 | `homepage` | Deployment | `homepage` | 1 | 2026-10-20 |
| 8 | `jenkins` | StatefulSet | `jenkins` | 1 | 2026-10-20 |
| 9 | `kube-state-metrics` | Deployment | `kube-state-metrics` | 1 | 2026-10-20 |
| 10 | `plex` | Deployment | `plex` | 1 | 2026-10-20 |
| 11 | `prowlarr` | Deployment | `prowlarr` | 1 | 2026-10-20 |
| 12 | `radarr` | Deployment | `radarr` | 1 | 2026-10-20 |
| 13 | `sonarr` | Deployment | `sonarr` | 1 | 2026-10-20 |
| 14 | `transmission` | Deployment | `transmission` | 1 | 2026-10-20 |
| 15 | `uptime-kuma` | Deployment | `uptime-kuma` | 1 | 2026-10-20 |
| 16 | `ntfy` | Deployment | `ntfy-bridge` | 1 | 2026-10-20 |
| 17 | `ntfy` | Deployment | `signal-bridge` | 1 | 2026-10-20 |
| 18 | `ntfy` | Deployment | `ntfy` | 1 | 2026-10-20 |
| 19 | `ntfy` | Deployment | `signal-cli` | 1 | 2026-10-20 |

### Restore commands

```sh
kubectl scale statefulset alertmanager -n alertmanager --replicas=1
kubectl scale deployment blackbox-prometheus-blackbox-exporter -n blackbox --replicas=1
kubectl scale deployment cert-manager-webhook -n cert-manager --replicas=1
kubectl scale deployment cert-manager cert-manager-cainjector -n cert-manager --replicas=1
kubectl scale deployment grafana -n grafana --replicas=1
kubectl scale deployment homepage -n homepage --replicas=1
kubectl scale statefulset jenkins -n jenkins --replicas=1
kubectl scale deployment kube-state-metrics -n kube-state-metrics --replicas=1
kubectl scale deployment plex -n plex --replicas=1
kubectl scale deployment prowlarr -n prowlarr --replicas=1
kubectl scale deployment radarr -n radarr --replicas=1
kubectl scale deployment sonarr -n sonarr --replicas=1
kubectl scale deployment transmission -n transmission --replicas=1
kubectl scale deployment uptime-kuma -n uptime-kuma --replicas=1

# ntfy namespace: backends first, then the bridges. See the ntfy note below.
kubectl scale deployment ntfy signal-cli -n ntfy --replicas=1
kubectl scale deployment ntfy-bridge signal-bridge -n ntfy --replicas=1
```

Bring `cert-manager-webhook` up first and wait for it to report ready before the
other two, and before anything reapplies a Certificate or Issuer. See the
cert-manager note below.

## Notes per workload

### alertmanager

Deployed by the `alertmanager` role from `infra/playbooks/observability.yaml`,
via Helm with `infra/roles/alertmanager/files/values.yaml`.

It is a StatefulSet, not a Deployment. It has no PVC and no
`volumeClaimTemplates`. Its `storage` volume is an `emptyDir`, so alert state and
active silences are lost on every restart. Nothing to recover there.

Bring this back early in the restart. Until it is running, no alert reaches you.

### blackbox-prometheus-blackbox-exporter

Stateless. One ConfigMap volume, no PVC.

Before shutdown the pod had 101 restarts in under 3 days. That was first read as
OOMKilled against the memory limit added in `659824b`, because the container exits
137 either way. It was not. Resolved on 2026-12-11:

- 90 days of `container_memory_rss` peak between 20.2 and 37.7 MiB against the
  55 MiB limit, and no `OOMKilled` termination reason was ever recorded.
- The kubelet event says `Container blackbox-exporter failed liveness probe, will
  be restarted`.
- The repo set `failureThreshold` but never `timeoutSeconds`, so Kubernetes
  applied its 1 second default. `/-/healthy` is served by the same HTTP server
  that runs the outbound probes, so it exceeds 1 second whenever probes are in
  flight, which for this exporter is its normal state.

`timeoutSeconds: 5` on both probes fixed it: zero restarts where it had been
dying every 90 seconds. Raising the memory limit would have changed nothing.

### cert-manager

Three Deployments, all stateless, no PVCs. Every piece of cert-manager state
lives in CRDs and Secrets in etcd and survives the shutdown. The TLS certificate
was issued on 2026-10-20 and is valid for 3 months, so there is no renewal
pressure on the restart.

That held only while the restart was expected within weeks. By the time it ran on
2026-12-11 the margin was three days, not three months: `houli-eu-wildcard` dates
from Oct 15 with `renewalTime` 2026-12-14 and expiry 2027-01-13. Check the
certificate's own `renewalTime` rather than trusting this paragraph.

One ordering detail the note above misses: the webhook alone is not enough for
`cert-manager.io` resources to validate. The webhook generates its own CA at
startup and the cainjector propagates it into the webhook configurations, so
until the cainjector runs every apply fails with
`x509: certificate signed by unknown authority`. That is expected between the two
scale-ups, not a fault.

Both the validating and the mutating webhook configuration use
`failurePolicy: Fail`. While `cert-manager-webhook` is at 0 replicas the API
server rejects every create, update and delete of `cert-manager.io` and
`acme.cert-manager.io` resources. The block is scoped to those two API groups
and affects no other workload.

On restart this means two things. Start `cert-manager-webhook` and wait for it
to be ready before the controller and the cainjector. Do not run a playbook or
Helm release that applies Certificate or Issuer resources until it is ready, or
the apply fails.

A related upgrade is deferred, recorded separately: the cert-manager chart bump
was skipped on 2026-10-17 because the `config` tag bundles metallb and
k3s_config. Do not fold that upgrade into the restart.

### grafana

One Deployment, one PVC. This is the first workload in the shutdown with real
persistent storage.

| | |
|---|---|
| PVC | `pvc-grafana`, 1Gi, RWO, StorageClass `longhorn` |
| Longhorn volume | `pvc-22d72383-223d-495a-9cd2-0934538df359` |
| State before shutdown | `attached` on `lib-nuc-01`, robustness `healthy` |
| Replicas | 2, running on `lib-pi-01` and `lib-nuc-01` |
| State after scale-down | `detached`, confirmed |
| Last completed backup | 2026-10-19 23:01 UTC |

The volume detached cleanly when the Deployment went to 0, so there is no stale
VolumeAttachment to clear on the way back.

Grafana was migrated to unified storage on 12.4.13. That migration is one-way,
so the Longhorn backup is the only rollback. The most recent one predates the
shutdown by a day. Confirm the volume comes back `healthy` with both replicas
before trusting the dashboards.

### homepage

Stateless. One Deployment, no PVC. Two volumes: the `homepage` ConfigMap and an
`emptyDir` for logs.

Homepage reads from the services it links to, so its cards stay broken until
whatever they point at is running again. Bring it back last, or accept a wall of
errors in the meantime.

### jenkins

StatefulSet, not a Deployment. Carries the largest volume in the shutdown so
far.

| | |
|---|---|
| PVC | `jenkins`, 8Gi, RWO, StorageClass `longhorn` |
| Longhorn volume | `pvc-976f1727-7c34-455b-b2de-9f1308f5ecb8` |
| State before shutdown | `attached` on `lib-pi-01`, robustness `healthy` |
| Replicas | 2, running on `lib-pi-01` and `lib-pi-02` |
| State after scale-down | `detached`, confirmed |
| Last completed backup | 2026-10-19 23:05 UTC |

Jenkins was idle at shutdown. No agent pods existed anywhere in the cluster and
the controller had logged nothing for 30 minutes, so no build was killed
mid-run. JENKINS_HOME is written incrementally rather than held open as a single
database file, so the clean pod shutdown is sufficient.

On restart, check that the volume returns `healthy` with both replicas before
letting any job run. If a future shutdown happens while a build is running, use
Jenkins quiet-down mode first to drain it.

### kube-state-metrics

Stateless. One Deployment, no PVC, no volumes of any kind on the pod. It reads
the Kubernetes API and serves metrics on port 8080.

Managed from this repo: role `infra/roles/kube_state_metrics/`, run from
`infra/playbooks/observability.yaml`, installed with Helm from chart
`prometheus/kube-state-metrics` pinned to `7.3.0`. The role also applies a
Traefik Ingress at `ksm.houli.eu`.

Prometheus runs outside the cluster, on `lib-pi-06.home`. It is not part of this
shutdown and there is nothing to scale for it. It does scrape
kube-state-metrics, so bring kube-state-metrics up before expecting those
metrics to return. The off-cluster dead man's switch warns when
`kube_pod_container_info` goes stale, which it will during the shutdown. That
warning is expected and needs no action.

### plex

Already broken before the shutdown. The pod had been stuck `ContainerCreating`
for nearly 7 hours with a restart count of 0, so it never started. The kubelet
was retrying the media mount every few minutes and failing.

| | |
|---|---|
| PVC | `plex-media`, 10Ti, RWX, StorageClass `nfs`, from `192.168.1.96:/media` |
| PVC | `pvc-plex`, 12Gi, RWO, StorageClass `longhorn` |
| Longhorn volume | `pvc-87f3e1f6-13ad-435c-88ad-89ec08b73796` |
| State before shutdown | `attached` on `lib-nuc-01`, robustness `healthy` |
| State after scale-down | `detached`, confirmed |

The pod deleted without hanging. The NFS mount had failed at connect rather than
going stale while mounted, so there was no wedged NFSv4 session to clear.

Plex cannot start until its media PVC resolves. `192.168.1.241` serves `/media`
now, but the PVC in the cluster still names the dead host, so restore plex only
after the rewiring step in the restart order.

### prowlarr

Deployment, one replica, healthy at shutdown.

| | |
|---|---|
| PVC | `pvc-prowlarr`, 1Gi, RWO, StorageClass `longhorn` |
| Longhorn volume | `pvc-c3e6a308-2532-4016-89ed-22ca2d2303d0` |
| State after scale-down | `detached`, confirmed |

### radarr

Already broken before the shutdown, same cause as plex. Stuck
`ContainerCreating` for 7 hours with a restart count of 0, blocked on NFS mounts
from the dead NAS.

| | |
|---|---|
| PVC | `pvc-radarr`, 5Gi, RWO, StorageClass `longhorn` |
| PVC | `radarr-media`, 10Ti, RWX, StorageClass `nfs` |
| PVC | `radarr-downloads`, 500Gi, RWX, StorageClass `nfs` |
| Longhorn volume | `pvc-f4916706-6548-44af-875b-4278e3d052f7` |
| State after scale-down | `detached`, confirmed |

Needs the NAS back before it can start.

### sonarr

Already broken before the shutdown, same cause as plex and radarr. Stuck
`ContainerCreating` for 7 hours with a restart count of 0, blocked on NFS mounts
from the dead NAS.

| | |
|---|---|
| PVC | `pvc-sonarr`, 5Gi, RWO, StorageClass `longhorn` |
| PVC | `sonarr-media`, 10Ti, RWX, StorageClass `nfs` |
| PVC | `sonarr-downloads`, 500Gi, RWX, StorageClass `nfs` |
| Longhorn volume | `pvc-096aa072-a421-4f49-8842-f49ab5a3784e` |
| State after scale-down | `detached`, confirmed |

Needs the NAS back before it can start.

### transmission

Already broken before the shutdown. Stuck `ContainerCreating` for 7 hours with a
restart count of 0, blocked on NFS mounts from the dead NAS.

| | |
|---|---|
| PVC | `transmission-config`, 1Gi, RWX, StorageClass `nfs` |
| PVC | `transmission-data`, 500Gi, RWX, StorageClass `nfs` |

This is the only workload so far with no Longhorn volume. Both PVCs, config
included, live on the NAS. No Longhorn backup covers any of its state, so
transmission's settings and torrent list depend entirely on the NAS disks
surviving.

Needs the NAS back before it can start.

### uptime-kuma

Deployment, one replica, running and healthy at shutdown.

| | |
|---|---|
| PVC | `uptime-kuma-pvc`, 2Gi, RWO, StorageClass `longhorn` |
| Longhorn volume | `pvc-6ba093b6-d871-4099-912c-b7d9b15f8e0e` |
| State after scale-down | `detached`, confirmed |

Uptime-kuma monitors the other services, so it will show everything down until
they are back. Bring it up late, alongside homepage.

### ntfy namespace (four Deployments, three roles)

The `ntfy` namespace holds four Deployments owned by three different roles. The
`signal_bridge` role deploys two of them, which is easy to miss when working
role by role.

| Deployment | Role | Storage |
|---|---|---|
| `ntfy` | `infra/roles/ntfy` | `pvc-ntfy`, 2Gi RWO Longhorn |
| `ntfy-bridge` | `infra/roles/ntfy_bridge` | none |
| `signal-bridge` | `infra/roles/signal_bridge` | none |
| `signal-cli` | `infra/roles/signal_bridge` | `signal-cli-data`, 1Gi RWO Longhorn |

Longhorn volumes:

| PVC | Volume | Node before shutdown | Last backup | After scale-down |
|---|---|---|---|---|
| `pvc-ntfy` | `pvc-6bd495e6-d25d-4082-9fd6-0afed0fba9d3` | `lib-pi-03`, healthy | 2026-10-19 23:02 | `detached`, confirmed |
| `signal-cli-data` | `pvc-47ce95bd-1c4a-4ac3-9b58-b6a8a7dc0ed7` | `lib-nuc-01`, healthy | 2026-10-19 23:02 | `detached`, confirmed |

#### Shutdown order used

Bridges first, then backends, so no sender was mid-delivery when its backend
disappeared.

1. `ntfy-bridge` and `signal-bridge` to 0
2. `ntfy` and `signal-cli` to 0

#### Restart order

Reverse it. Backends first, then the bridges.

1. `ntfy` and `signal-cli` to 1. Wait for both to be ready.
2. `ntfy-bridge` and `signal-bridge` to 1.

A bridge started before its backend will log connection errors until the backend
answers. It recovers on its own, the ordering just keeps the logs clean.

#### signal-cli registration

`signal-cli-data` holds the Signal device registration. Losing it means
re-linking the device to your number. The volume had two healthy Longhorn
replicas and a backup from the night before the shutdown, and it detached
cleanly, so the registration should survive. Confirm signal-cli comes up already
registered before assuming the notification path works.

It did not survive, and no backup could have saved it. On 2026-12-11, after 52
days off, signal-cli loaded the account from the volume, asked Signal to check it
and got `[403] Authorization failed`, then wrote `"registered": false` into its
own account file. The account is `deviceId: 2` with `isMultiDevice: true`, a
linked secondary device, and Signal revokes those after roughly a month idle.
`POST /v2/send` then returns 400 `Specified account does not exist`.

The volume, both replicas and the backup were all intact. Registration is
server-side state with an inactivity timeout, so replica and backup discipline
does not protect it. Expect to re-link after any shutdown longer than about a
month, via `POST /v1/qrcodelink?device_name=signal-cli` and a scan from Signal
under Settings, Linked Devices. Check with `curl localhost:8080/v1/accounts`
inside the pod: an empty `[]` means not registered, whatever `accounts.json`
on disk says. Send one test message
through `ntfy-bridge` to check the whole chain.

This namespace is the entire outbound notification path. While it is at 0,
nothing in the lab can reach you. Alertmanager also needs to be running for
alerts to flow, see its note above.

## Nodes

Nine nodes. Three are control plane and etcd members, six are workers.

| Node | IP | Role |
|---|---|---|
| `lib-potato-01` | 192.168.1.230 | control-plane, etcd, master |
| `lib-potato-02` | 192.168.1.231 | control-plane, etcd, master |
| `lib-potato-03` | 192.168.1.232 | control-plane, etcd, master |
| `lib-potato-04` | 192.168.1.233 | worker |
| `lib-nuc-01` | 192.168.1.242 | worker |
| `lib-pi-01` | 192.168.1.234 | worker |
| `lib-pi-02` | 192.168.1.235 | worker |
| `lib-pi-03` | 192.168.1.236 | worker |
| `lib-pi-05` | 192.168.1.238 | worker |

Workers go down first, control plane last. The kubeconfig points at
`https://192.168.1.249:6443` by IP, so kubectl keeps working without DNS.

### Shutting a node down

Run on the node itself:

```sh
# Confirm the unit name first. These nodes use k3s-node.service, not the
# stock k3s-agent.service.
systemctl list-units | grep k3s

sudo systemctl stop k3s-node
sudo shutdown -h now
```

From a machine with kubectl, before the above:

```sh
kubectl cordon <node>
```

Cordon only. Do not drain. See the next section for why.

Stop k3s explicitly rather than letting `shutdown` do it. The agent has to
unmount a pile of containerd and kubelet bind mounts, and if it exceeds
systemd's stop timeout during a general shutdown, systemd kills it and leaves
those mounts dirty. That is what produces stale container name reservations on
the next boot. Wait for the stop to return before running shutdown. If it hangs
for more than a minute, `sudo /usr/local/bin/k3s-killall.sh` clears leftover
containers, mounts and network interfaces. Safe here only because no Longhorn
volume is attached.

### Why not to drain during a full shutdown

Drain is the wrong tool here. It exists to take one node out of a cluster that
keeps running, by making sure that node's data stays reachable from elsewhere.
A full shutdown takes every replica offline by design, so the guarantee drain
enforces cannot hold and should not be forced.

Longhorn's own shutdown procedure is to scale workloads to 0, confirm every
volume is detached, then stop the nodes. There is no drain step.

What happened on 2026-10-20, recorded so it is not rediscovered later:

`lib-nuc-01` drained cleanly, evicting only the Longhorn `instance-manager`.
Everything else on it was a DaemonSet: `longhorn-manager`,
`longhorn-csi-plugin`, `engine-image`, `metallb-frr-k8s`, `metallb-speaker`.

`lib-pi-01` then refused to drain, looping on:

```
Cannot evict pod as it would violate the pod's disruption budget.
```

The Longhorn setting `node-drain-policy` is `block-if-contains-last-replica`.
The first block was correct and useful: Pi-hole had not been scaled down yet, so
`pihole-1-data` was attached and live with a replica on `lib-pi-01`. Scaling
Pi-hole to 0 cleared that.

The second block was also correct, and not clearable. With `lib-nuc-01` already
powered off, `lib-pi-01` held the last online replica of two volumes:

| Volume | Replica nodes |
|---|---|
| grafana, `pvc-22d72383-223d-495a-9cd2-0934538df359` | `lib-pi-01`, `lib-nuc-01` (off) |
| signal-cli-data, `pvc-47ce95bd-1c4a-4ac3-9b58-b6a8a7dc0ed7` | `lib-nuc-01` (off), `lib-pi-01` |

Every replica on the node was `stopped` and nothing was attached, so no data was
moving. The policy looks at availability, not activity, and once nodes start
going off every remaining node holds somebody's last online replica.

The drain was abandoned and the node powered down cordoned. Do not work around
this by deleting the PodDisruptionBudget or passing `--disable-eviction`. Just
skip the drain.

The one thing the drain did achieve was catching a workload still running, which
is now covered by checking that no volume is attached before shutting nodes
down:

```sh
kubectl get volumes.longhorn.io -n longhorn-system \
  -o 'custom-columns=NAME:.metadata.name,STATE:.status.state,NODE:.status.currentNodeID' \
  --no-headers | awk '$2!="detached"'
```

Empty output means everything is detached and the nodes are safe to stop.

### What each worker was running at shutdown

Every worker held the same DaemonSets: `longhorn-manager`,
`longhorn-csi-plugin`, `engine-image`, `metallb-frr-k8s`, `metallb-speaker`,
plus a Longhorn `instance-manager`. The exceptions worth knowing:

- The Longhorn CSI control plane Deployments (`csi-attacher`, `csi-provisioner`,
  `csi-resizer`, `csi-snapshotter`), `longhorn-ui` and
  `longhorn-driver-deployer` have no node affinity, so they hopped from node to
  node as each one went down. Expect them `Pending` near the end of a shutdown
  and scheduling themselves on restart.
- `lib-potato-04` runs no Longhorn components at all, only MetalLB. It is not a
  storage node.
- `metallb-controller`, which allocates LoadBalancer IPs, was on
  `lib-potato-04`.

### Control plane and etcd quorum

`lib-potato-01`, `lib-potato-02` and `lib-potato-03` are the etcd members.
Quorum is two of three.

On these nodes the k3s unit is `k3s.service`. The workers use
`k3s-node.service`. Check before typing, a wrong unit name fails silently.

Stopping the first one is uneventful, two members remain and kubectl keeps
working. Stopping the second takes quorum away: the API server stops serving and
kubectl dies with

```
Unable to connect to the server: net/http: request canceled
```

That is the expected result of the shutdown, not a fault. It also means every
kubectl check has to happen before the second control plane node stops. Run the
attached-volume check and anything else you need first.

The same applies in reverse on restart. The API server answers nothing until two
of the three are up.

### Do not delete node objects

Leave every node registered in the cluster. Do not run `kubectl delete node`.

Longhorn tracks replica data per node. Deleting a node object tells Longhorn
those replicas are gone, so it marks them failed and starts rebuilding
elsewhere. You do not want rebuilds running during a shutdown, and you do not
want Longhorn discarding replica records for data sitting intact on a powered
off disk.

A node that is simply off goes `NotReady`, Longhorn marks it down, and the
replicas stay where they are. On power up k3s rejoins and Longhorn finds them.

### Uncordon list

Cordon state lives in the API server and survives the reboot. A node comes back
`Ready,SchedulingDisabled` and schedules nothing until it is uncordoned by hand.
This is easy to forget weeks later.

Cordoned and drained during this shutdown:

All six workers were cordoned and powered down on 2026-10-20, in this order:

- [ ] `lib-nuc-01` — cordoned and drained
- [ ] `lib-pi-01` — cordoned, drain abandoned, see above
- [ ] `lib-pi-02` — cordoned only
- [ ] `lib-pi-03` — cordoned only
- [ ] `lib-pi-05` — cordoned only
- [ ] `lib-potato-04` — cordoned only

The three control plane nodes were stopped last, in this order:
`lib-potato-03`, `lib-potato-02`, `lib-potato-01`. They were deliberately not
cordoned, since nothing was left to schedule and it would only add three more
entries to uncordon later.

The whole cluster was down by 2026-10-20 21:40 local.

```sh
kubectl uncordon lib-nuc-01 lib-pi-01 lib-pi-02 lib-pi-03 lib-pi-05 lib-potato-04
```

Bring the three control plane nodes up first and wait for the API server to
answer before powering on any worker.

Add each node to this list as it is cordoned, and tick it off as it is
uncordoned. Check for stragglers with:

```sh
kubectl get nodes | grep SchedulingDisabled
```

## Still to come back to

The restart completed on 2026-12-11: all 9 nodes `Ready` and uncordoned, all 19
workloads from the list below back at 1 replica, all 11 Longhorn volumes
`attached healthy`, etcd in lockstep with no errors, and no PV left naming
`192.168.1.96`.

The notification path was verified end to end on 2026-12-11, alertmanager through
ntfy and signal-bridge to signal-cli and a phone. The signal-cli device had to be
re-linked first, see its note below. All 19 blackbox probes report up, transmission
included.

Two things are still open.

**The NAS exports still have to be set by hand.** OpenMediaVault owns them, so
`no_root_squash` on `/export/transmission` (added 2026-12-11, see the transmission
note) and on `/export/longhorn-backup` are settings in the OMV web UI, not in
this repo. A NAS rebuild recreates the shares with OMV's defaults and drops them.

What changed on 2026-12-11 is that it no longer happens silently. The
`nfs_export_check` role in `nas.yaml` asserts both flags and fails the play if
either is missing, naming the share and where to set it:

```sh
cd infra && ansible-playbook playbooks/nas.yaml --tags nfs_export_check
```

Run it after any NAS rebuild. It verifies rather than sets, because driving OMV's
config database means omv-rpc against an undocumented interface and two sources
of truth for the same setting.

**The Docker Pi-hole on lib-pi-04** still runs at `192.168.1.15` alongside the two
in-cluster releases, and its records are set by hand rather than declared in the
repo. Rory intends to retire the host and rebuild it as another worker node. Note
that `docker-server/` is a separate playbook whose whole inventory is that host,
so `infra/roles/pihole` does not manage it.

## Restart order

### 1. NAS

Already up. `lib-pi-08` is powered on and exporting, so this step is a check
rather than an action:

```sh
ssh hla@192.168.1.241 'systemctl is-active nfs-server; sudo exportfs -v'
```

Expect `active` and four export lines: `/export/media`, `/export/downloads`,
`/export/transmission` and the `/export` pseudo-root at `fsid=0`. Those are the
server's own paths; a v4 client asks for `/media` and so on.

`longhorn-backup` is a fourth shared folder created separately. Its export needs
`no_root_squash`, because longhorn-manager mounts the store and writes as root,
which the default `root_squash` maps to `nobody`. Confirm it is in the
`exportfs` output before step 4.

### 2. Control plane

Power on all three potatoes: `lib-potato-01`, `lib-potato-02`,
`lib-potato-03`. kubectl answers nothing until two of them are up. Wait for all
three to report `Ready`.

### 3. Workers

Power on the six workers. They come back `Ready,SchedulingDisabled` because the
cordon is stored in the API server:

```sh
kubectl uncordon lib-nuc-01 lib-pi-01 lib-pi-02 lib-pi-03 lib-pi-05 lib-potato-04
kubectl get nodes | rg SchedulingDisabled
```

The second command should return nothing.

Watch for stale container name reservations from the unclean parts of this
shutdown. The fix is to delete the affected pod.

### 4. Longhorn

Before scaling any workload, confirm Longhorn is healthy. Every volume should be
`detached` with both replicas present, and the backup target available.

```sh
kubectl get volumes.longhorn.io -n longhorn-system \
  -o 'custom-columns=NAME:.metadata.name,STATE:.status.state,ROBUST:.status.robustness'
kubectl get backuptargets.longhorn.io -n longhorn-system \
  -o 'custom-columns=URL:.spec.backupTargetURL,AVAILABLE:.status.available'
```

Pay attention to grafana (`pvc-22d72383`) and signal-cli-data (`pvc-47ce95bd`).
Both had their only two replicas on `lib-nuc-01` and `lib-pi-01`, so both nodes
must come back for those volumes to be whole.

The backup target will come back naming `192.168.1.96` and reporting
`available: false`, because the setting lives in the cluster rather than in the
repo. The repo now declares `nfs://192.168.1.241:/longhorn-backup`, so re-run
the chart:

```sh
cd infra && ansible-playbook playbooks/longhorn.yaml --tags longhorn_chart
```

The tag matters. The three plays before the chart play run LVM operations
against live storage disks, and they are untagged, so this skips them.
`--limit localhost` is not an alternative: localhost is not in the inventory,
so the limit matches nothing and ansible-playbook aborts.

Then check the `backuptargets` command above again. Helm does not reliably
rewrite an existing `BackupTarget` custom resource, so if it still names `.96`,
edit it directly:

```sh
kubectl -n longhorn-system edit backuptargets.longhorn.io default
```

`available: true` with an empty backup list is the expected end state. The old
backups are not being restored.

Done on 2026-12-11. Helm did rewrite the `BackupTarget` this time, so no manual
edit was needed. It reported `available: false` for about a minute first, while
the controller was still retrying the old `.96` URL; it flipped at the next
reconcile. Longhorn then synced against the empty store and deleted the 54 stale
`Backup` records from October by itself.

One limit worth knowing before trusting the first nightly run. The global setting
`allow-recurring-job-while-volume-detached` is `false`, Longhorn's default, so
`daily-backup` covers only *attached* volumes. The first run after the restart
backed up 3 of 11 and silently skipped the 8 whose workloads were still at 0
replicas. Coverage reaches 11/11 as the workloads come back and their volumes
attach, so finishing the restart is the fix rather than changing the setting.
Check coverage by counting distinct volumes in `backups.longhorn.io` against
`volumes.longhorn.io`.

### 5. DNS

Pi-hole serves the local records for `*.houli.eu` via the `dnsmasq.yaml` in its
role, so ingress hostnames will not resolve until it is back.

The router was switched to ISP DNS during the shutdown, and this Mac was
switched to OpenDNS by DHCP renewal. Point the router back at the Pi-hole
LoadBalancer addresses, `192.168.1.251` and `192.168.1.252`, once both Pi-holes
are serving. Renew the lease on clients afterwards.

Bring up `pihole-1` and `pihole-2` early, since much of the rest is easier to
check by hostname.

The records changed while the cluster was down: `omv.houli.eu` now points at
`192.168.1.241`, the `lib-hp-01.home` host entry is gone, and `lib-pi-07.home`
and `lib-pi-08.home` were added. Both releases need the role re-run to pick
them up:

```sh
cd infra && ansible-playbook playbooks/pihole.yaml --tags pihole
```

### 6. Platform services

`cert-manager-webhook` first and wait for ready, then `cert-manager` and
`cert-manager-cainjector`. Nothing may reapply a Certificate or Issuer before
the webhook answers.

### 7. Notifications

`ntfy` and `signal-cli` first, then `ntfy-bridge` and `signal-bridge`, then
`alertmanager`. Send one test message to confirm the chain before trusting it.

### 8. Re-point the NFS volumes at the new NAS

Do this before scaling plex, radarr, sonarr or transmission. Every one of their
NFS PersistentVolumes still names `192.168.1.96` and carries the old
capacities, so they will fail to mount exactly as they did on 2026-10-20.

The repo already declares the new values. The obstacle is that a PV's spec is
largely immutable once created and a PVC's request cannot be lowered at all, and
`media` drops from `10Ti` to `8Ti`. So the objects have to be deleted and
recreated rather than patched.

That is safe. Every one of these PVs sets
`persistentVolumeReclaimPolicy: Retain`, and the data lives on the NAS
regardless, so a PV here is only a pointer.

```sh
# Confirm what is bound and to what, before deleting anything.
kubectl get pv -o 'custom-columns=NAME:.metadata.name,SERVER:.spec.nfs.server,PATH:.spec.nfs.path,CAP:.spec.capacity.storage,CLAIM:.spec.claimRef.name,POLICY:.spec.persistentVolumeReclaimPolicy' \
  | rg 'NAME|192.168.1.96'

# The claims must go first, or the PVs sit in Terminating waiting on them.
kubectl -n plex delete pvc plex-media
kubectl -n radarr delete pvc radarr-media radarr-downloads
kubectl -n sonarr delete pvc sonarr-media sonarr-downloads
kubectl -n transmission delete pvc transmission-config transmission-data

kubectl delete pv plex-media radarr-media radarr-downloads \
  sonarr-media sonarr-downloads transmission-config transmission-data
```

Then re-run the four roles, which recreate both halves with the new server,
paths and capacities:

```sh
cd services && ansible-playbook playbook.yaml --tags plex,radarr,sonarr,transmission
```

Confirm every PVC reaches `Bound` and names the PV it was meant to:

```sh
kubectl get pvc -A -o 'custom-columns=NS:.metadata.namespace,NAME:.metadata.name,STATUS:.status.phase,VOLUME:.spec.volumeName,CAP:.status.capacity.storage'
```

The `volumeName` check matters. These claims bind to a PV by name, so a
mismatch means a workload mounted another workload's share.

### 9. Prometheus scrape config

Prometheus runs off-cluster on lib-pi-06 and is already up, but its deployed
config predates the NAS rebuild. The `node_exporter` job still scrapes
`lib-hp-01.home:9100`, the NAS that died, and has no entry for lib-pi-07 or
lib-pi-08, which do have `node_exporter` running and serving as of 2026-12-10.

The repo is correct and the fix is a role re-run. It could not be done while the
cluster was down: the play fails at `prometheus : Get prometheus-scraper token`,
which reads a ServiceAccount token from the k3s API. So this can run as soon as
the API answers, which is any time after step 2.

```sh
cd infra && ansible-playbook playbooks/observability.yaml --tags prometheus \
  --limit lib-pi-06.home -e ansible_host=192.168.1.239
```

The `ansible_host` override was needed while lib-pi-04 served a wrong record for
`lib-pi-06.home`. It is no longer: both Pi-holes resolve `lib-pi-06.home` to
`192.168.1.239`, and the role ran without it on 2026-12-11. Drop it from the
command above.

Ansible needs working `.home` resolution for any playbook that touches node
groups, because `--tags` filters tasks but not `Gathering Facts`, so a play still
connects to its hosts even when none of its tasks are selected. With the Mac on
ISP DNS this fails at fact gathering before any task runs. Point the Mac at
`192.168.1.251` and `192.168.1.252` first.

Validate the result rather than trusting the exit code. The removed
`lib-hp-01.home` target sat directly after a Jinja `{% endfor %}`, and Ansible
renders with `trim_blocks=True` and `lstrip_blocks=False`, so that line's
indentation is prepended to whatever follows:

```sh
ssh hla@192.168.1.239 'sudo docker exec prometheus \
  promtool check config /etc/prometheus/prometheus.yml'
```

### 10. Everything else

`kube-state-metrics`, then the application workloads. Plex, radarr, sonarr and
transmission all need the NAS, so they come last. Finish with `homepage` and
`uptime-kuma`, which only look right once the things they point at are up.

The homepage NAS card was repointed at lib-pi-08 while the cluster was down, so
homepage needs its role re-run rather than just a scale-up. Its config reaches
the pod through a ConfigMap built with `--set-file`, and a `--set-file` failure
is silent, so check the deployed ConfigMap rather than the playbook's exit
code. Homepage also caches what it has discovered, so restart the pod if the
card still reads `lib-hp-01`:

```sh
cd services && ansible-playbook playbook.yaml --tags homepage
kubectl -n homepage get configmap homepage-config -o yaml | rg 'omv|lib-pi-08|lib-hp-01'
kubectl -n homepage rollout restart deployment/homepage
```

Both Ansible trees read their own `ansible.cfg`, which is why each command
changes directory first: it supplies the inventory path, and `services/` also
supplies the vault password file.

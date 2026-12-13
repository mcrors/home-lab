Status: ready-for-human
Blocked by: 02

# Raise kube-vip's lease timings to match the k3s components

## Context

kube-vip holds the API VIP 192.168.1.249 through a Kubernetes lease called
`plndr-cp-lock`, and it still runs the defaults that were killing
kube-controller-manager and kube-scheduler before 53d2de5:

```
vip_leaseduration=15   vip_renewdeadline=10   vip_retryperiod=2
```

It is a DaemonSet rather than a k3s component, so none of the
`--kube-controller-manager-arg`, `--kube-scheduler-arg` or
`--kube-cloud-controller-manager-arg` changes reached it. `plndr-cp-lock` appears
among the slow lease writes in the 12-11 and 12-12 etcd logs.

**Blast radius if it loses the lease is narrow.** Agents connect straight to
.230/.231/.232 through their own failover list, not the VIP, so workloads and
agents are unaffected. What breaks is `kubectl` access from outside and a server
trying to rejoin, since `config-join.yaml.j2` points at `master_ip` and the
kubeconfig does too.

## Scope

The role does not ship a static manifest. `infra/roles/k3s/kube_vip/tasks/main.yaml`
runs kube-vip's own generator in a throwaway container and writes its stdout to
`/var/lib/rancher/k3s/server/manifests/kube-vip.yaml`, which k3s then applies. The
`vip_*` env vars seen on the DaemonSet are the generator's baked-in defaults.

So the change is three flags on the generator command at lines 11-19, verified
present in v1.1.2 via `manifest daemonset --help`:

```yaml
      --arp \
      --leaderElection \
      --leaseDuration 45 \
      --leaseRenewDuration 30 \
      --leaseRetry 6
```

Integers in seconds. Same constraint as everywhere else: duration > renew > retry.
45/30/6 matches what the three k3s components now use.

## Verification

```
kubectl -n kube-system get ds kube-vip-ds \
  -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}' \
  | grep -E 'lease|renew|retry'
```

Expect `vip_leaseduration=45`, `vip_renewdeadline=30`, `vip_retryperiod=6`.
Then confirm the VIP still answers: `curl -sk https://192.168.1.249:6443/readyz`
returns 401, which means the apiserver is alive and refusing an unauthenticated
probe.

## Traps

- **Needs ticket 02 first.** Without per-role tags, reaching kube_vip means
  `--tags init`, which rewrites lib-potato-01's config as a cluster initialiser.
- **The new manifest is inert until the pods are recreated.** Writing
  `kube-vip.yaml` updates the DaemonSet spec; the rollout replaces pods one at a
  time, and the VIP moves when the holder's pod goes. Expect a brief `kubectl`
  interruption.
- **Do not confuse this with `plndr-svcs-lock`**, the separate services lease in
  ARP mode, which has its own `--servicesLeaseName` and is not what holds the API
  VIP.

## Why ready-for-human, and how much it is worth

Applying it can interrupt `kubectl` access, which is also the tool used to verify
it. Worth saying plainly that the payoff is modest: this is the last component
still on the defaults, and today's other changes should make etcd stalls rare
enough that it may never fire. Tidying rather than fixing.

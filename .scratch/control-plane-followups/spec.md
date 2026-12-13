# Control plane follow-ups from the 2026-12-13 restart loop

What is left after the k3s restart loop on the potato servers was brought under
control. The loop itself is dealt with: see the commits from 53d2de5 to the
per-role tags change, and the memory notes on the keystones, the agent
convergence and the retracted anon-memory threshold.

As of 2026-12-13 19:37 the cluster had been clean for two hours with zero k3s
restarts, sda write latency at 1.62-1.70ms against a 1.52-1.70ms baseline, sda
reads at 0.00-0.04 KB/s, and zero active alerts, down from 17.

## What this effort covers

Two leftovers, neither urgent:

1. **etcd publishes metrics that nothing scrapes.** Every server exposes a full
   etcd metrics endpoint on `127.0.0.1:2381` and Prometheus collects none of it.
   The whole 12-11 to 12-13 investigation was slowed by this: each question
   needed a fresh measurement over SSH instead of a graph, and the one question
   that mattered most (was the fsync tail always there, or is it new?) was never
   answerable because no history existed.

2. **kube-vip still runs the default lease timings** that were killing
   kube-controller-manager and kube-scheduler before 53d2de5. It is a DaemonSet
   rather than a k3s component, so none of the `--kube-*-arg` changes reached it.

## What this effort deliberately does not cover

- **The cabling on lib-potato-04.** Rory, 2026-12-13: "I probably won't dig into
  the cabling again, so let's forget that." It is the one node still behind a USB
  keystone and that is accepted. It is a worker doing ~5 writes/sec, its
  `k3s-node.service` has never restarted once, and blackbox (the only workload the
  slow disk was hurting) moved to lib-pi-03 in c619125.

- **TRIM on the ASM1153 bridge.** `discard_max_bytes=0`, so `fstrim.timer` has
  never once succeeded. Still the only candidate explanation for why the fsync
  tail grew at all. Not a cabling job, it is a per-device kernel setting, but it
  is out of scope here and wants its own effort if it is ever picked up.

- **Reducing the server count to one plus two agents.** Stronger than it first
  looked, because agent convergence means three servers buy failover rather than
  load distribution. A structural change, not a follow-up.

- **GOMEMLIMIT on the k3s process.** Investigated 2026-12-13 and judged not worth
  it: live heap is 346-530MB, so a limit safely above it reclaims maybe 80MB,
  against a real risk of the GC death spiral Go's own docs warn about.

## Known unknown

Why major faults rose from 0-13/sec in October to 20-50/sec in December, when
December had *more* free memory. Three explanations were tried and refuted. The
cleanest unexplained signal is swap: `pswpin` was exactly 0.0/sec for all 90 days
to 10-20 and was 5-24/sec in December. Swap is now off on all three servers as a
side effect of `--tags server` running k3s_prereq's `swapoff -a`. If the quiet
holds, that side effect is a candidate for why, and ticket 01 is what would let
anyone answer it next time.

Status: wontfix

# 07: Replace the USB keystone inserts with pass-through plates

## Context

USB 3 links drop to 480M through the rack's keystone inserts. Tested: a drive
connected direct trains at 5000M; through a keystone it does not, across two
different inserts, two SATA-to-USB adapters, a Pi 4 and a Pi 5. The part is an
AAOTOKK USB 3.0 A female-to-female keystone insert, a passive pass-through with
no signal conditioning.

This is the topology, not a faulty unit. The path is drive -> SATA-to-USB cable
-> keystone socket -> USB-A cable -> host, which adds two connector transitions
and a second cable's insertion loss. SuperSpeed at 5 Gbps needs controlled 90
ohm differential impedance end to end and has little loss budget; USB 2 at 480
Mbps has wide margins, which is why the link falls back rather than failing.
An early attempt trained at 5 Gbps through a keystone and later ones did not,
which is the signature of a marginal path rather than a broken component.

## Why this matters beyond the backup host

Every cluster node's SSD is USB-attached and the rack run goes through these
inserts. The damage is latency and IOPS on small random I/O, not bandwidth:

- The potatoes are the etcd members and Le Potato cannot boot from USB, so
  their system SSDs are USB-attached. etcd fsyncs every write and is unusually
  latency-sensitive. Expect "apply request took too long", slow leader
  elections and quorum wobble on 480M.
- The pi workers hold Longhorn replicas on SSDs that also serve root. Longhorn
  writes synchronously to both replicas, so one slow disk slows every write to
  any volume with a replica there. Past the engine timeout Longhorn fails the
  replica and rebuilds, which generates far more I/O than the workloads do.

The potatoes have not been measured with the inserts at all. `lib-potato-04` is
the safe proxy: same hardware, same inserts, a worker running no API server and
no Longhorn components, so it can be powered on alone.

## Chosen direction

Replace the USB keystone inserts with a brush or grommet plate, a panel with a
hole rather than sockets, and run one continuous SATA-to-USB cable through it.
That is the configuration already proven to work. Accepted cost: less neat than
a row of sockets.

Blocked on buying longer SATA-to-USB cables. The current ones are 50cm, sized
to reach the patch panel only. Rory's plan is the drive shelf one rack unit
above the compute units with the cable through a brush panel between them, which
50cm would cover if the drives were not already committed elsewhere.

When buying, take the shortest cable that reaches rather than the longest
available, since total length is the constraint. Watch voltage drop on
bus-powered cables for the cluster SSDs: a long thin cable can brown out a
drive even when the data link trains.

## Verification

`lsusb -t` prints the negotiated speed per device. `5000M` is USB 3, `480M` is
USB 2.

## Acceptance

- Every data drive reports 5000M, or the host is recorded as permanently 480M
- The three potatoes measured with and without an insert

### 2026-12-10 — the backup host's 480M has a second cause, and is accepted

Re-checked after lib-pi-07 and lib-pi-08 were moved to their final location.
The backup host's drives are still at 480M, but `lsusb -t` shows the keystone
inserts are not currently the reason:

```
Bus 001: root_hub, 480M, 1 port          <- USB 2 bus
    Port 001: Hub, 4 ports, 480M         <- a USB 2.0 hub
        Port 003: Mass Storage (sda), 480M
        Port 004: Mass Storage (sdb), 480M
Bus 002: root_hub, 5000M, 4 ports        <- USB 3 bus, nothing attached
```

Both drives hang off **one USB 2.0 hub** and the USB 3 bus is empty. Two things
follow. A USB 2.0 hub caps at 480 Mbps whatever port it occupies, so moving it
to a USB 3 port would achieve nothing; it has to leave the path entirely. And
both drives share that single uplink rather than getting 480 Mbps each, which
matches the measured 33.6 MB/s outbound and 31.6 MB/s inbound against a 60 MB/s
theoretical ceiling.

There are no `Cannot enable` errors in this boot's dmesg. That is not evidence
the USB 3 ports now train, because nothing is attached to them.

**Rory accepted 480M on the backup host on 2026-12-10.** The nightly job is
incremental and a no-op run takes 8 seconds, so the speed only matters for a
full restore, and a restore taking a few days is acceptable. No cable or hub
change is planned for lib-pi-07.

#### This ticket stays open for the cluster nodes

The decision above is about backup throughput. The larger argument in the body
is not: every cluster node's SSD is USB-attached through these inserts, and
there the damage is latency and IOPS rather than bandwidth. etcd fsyncs every
write, and Longhorn writes synchronously to both replicas and rebuilds a
replica it times out on. Neither has been measured with the inserts in place,
and `lib-potato-04` is still the safe proxy for that test.

So the backup host is settled and the cluster half is untouched. Do not read
this entry as closing the ticket.

### 2026-12-10 — closed, the cluster half does not exist

Rory supplied the two facts the body was missing.

**The potatoes only have USB 2 ports.** So 480M on them is the hardware
ceiling, not degradation caused by a keystone insert. The etcd latency argument
above assumed the inserts were costing them SuperSpeed, and they were never
capable of it. Nothing to measure and nothing to fix.

**The cluster Pis run through a brush panel directly to USB 3.** There is no
keystone insert in their path, so the Longhorn replica argument does not apply
to them either.

That leaves lib-pi-07 as the only host that was ever affected, and its 480M
turned out to be a USB 2.0 hub in the path rather than an insert. Rory accepted
that speed, because the nightly backup is incremental and only a full restore
would feel it.

So the premise of this ticket is gone: no cluster node is behind a USB keystone
insert, and the one host that is slow is slow by a different mechanism and by
choice. Closing as wontfix rather than resolved, since nothing was changed.

The one fact worth keeping from the body: a drive connected directly trains at
5000M where the same drive through an AAOTOKK USB 3.0 keystone insert does not.
If those inserts are ever used for a SuperSpeed run again, expect a silent fall
back to 480M rather than a failure.

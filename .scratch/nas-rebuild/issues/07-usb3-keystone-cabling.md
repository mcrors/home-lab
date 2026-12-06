Status: ready-for-human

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

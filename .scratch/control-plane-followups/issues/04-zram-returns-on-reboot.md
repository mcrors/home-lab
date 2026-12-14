Status: ready-for-agent

# zram swap comes back on reboot and may undo part of the fix

## Context

Swap being off is a candidate for why the 2026-12-13 restart loop stopped. It was
turned off as a side effect of `--tags server` running k3s_prereq's `swapoff -a`,
and `pswpin` had gone from exactly 0.0/sec across all 90 good days to 5-24/sec
during the failure period, which was the cleanest regime change in the dataset.
Armbian pairs zram with `vm.swappiness=100`, which on a 1917MB node is a poor
combination.

**But `swapoff -a` is a runtime action, not a persistent one.** Checked
2026-12-14 on all three servers:

```
armbian-zram-config=enabled   swap_now=0   zram_devs=3
```

The service that creates the zram swap devices is still enabled. On the next
reboot it runs again and swap returns. k3s_prereq would disable it at the next
playbook run, but nothing closes the gap between a reboot and that run, and
nobody runs a playbook after every reboot. All three servers were rebooted on
12-12 for the keystone re-cabling, so reboots are not hypothetical.

This is a silent regression: nothing alerts on swap being present, and the
symptom it may cause takes 45-140 minutes to appear.

## Scope

Disable the unit so the state survives a reboot, in `infra/roles/k3s_prereq/tasks/main.yaml`
next to the existing swap handling:

```yaml
- name: Disable Armbian zram swap
  systemd:
    name: armbian-zram-config.service
    state: stopped
    enabled: false
  when: ansible_service_mgr == 'systemd'
```

Guard it the way the dphys-swapfile tasks are guarded, since the unit only exists
on Armbian hosts and k3s_prereq runs across all of `k3s_cluster`, including the
Ubuntu nuc.

Note the role currently does `swapoff -a` with no persistence for this case; the
dphys-swapfile and fstab tasks cover the other two swap sources but nothing covers
zram.

## Verification

```
systemctl is-enabled armbian-zram-config.service   # disabled
swapon --show                                      # empty
```

Then confirm it survives: the real test is the next planned reboot of a server,
checking `swapon --show` is still empty afterwards.

## Caveat on the reasoning

Swap is a *candidate* for the improvement, not a proven cause. The direction was
never clear: `swappiness=100` should mean more anon gets swapped and *less* file
cache evicted, which is the opposite of what the thrashing looked like. See the
known-unknown section of `spec.md`. Disabling the unit is worth doing regardless,
because Kubernetes wants swap off and because the current state is accidental
rather than chosen.

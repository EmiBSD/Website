---
title: Status
description: Where the EmiBSD redesign stands, milestone by milestone, with the unsafe left in each crate.
---
{%- assign s = site.data.status -%}
{%- assign hal = s.crates | where: "name", "hal" | first -%}
{%- assign frozen = s.crates | where: "name", "frozen" | first %}
# Status

**Pre-alpha.** EmiBSD boots in QEMU on arm64 and runs OpenBSD's userland. On
arm64 the kernel no longer links the tree ported from LandingZone: its crate, `bsd`, was deleted on
2026-12-26. amd64 is frozen until milestone N10. There is no release.

The goal is a kernel with no `unsafe`: today the `kernel` and `abi` crates hold **0**, and the
hardware layer `hal` holds {{ hal.unsafe }} (each with a written proof). Another {{ frozen.unsafe }} are in amd64's tree,
which was set aside in `frozen`, not reduced, and is not compiled until N10 rewrites it. Figures from the
[Kernel]({{ site.repo }}) repository at commit `{{ s.commit }}` ({{ s.date }}), {{ s.at }}; the
[numbers per crate](#the-crates-today) are at the end of the page.

## What already works

Everything the port could do when Kernel split from it still works, and the redesign may not
change it. On arm64 in QEMU, with OpenBSD's own binaries:

- **System:** boot to `login:`, rc(8), ksh(1), ddb(4), multiprocessor boots on two and four CPUs.
- **Network:** ifconfig(8) and ping(8), pfctl(8), ipsecctl(8), TLS with ftp(1) and nc(1).
- **Storage:** FFS, tmpfs, FAT, ISO 9660, ext2fs and FUSE; softraid(4) RAID 0/1/5/6 and CRYPTO;
  NVMe and AHCI disks, USB storage.
- **Devices:** USB keyboards, audio, the frame buffer console.

Each line is checked by a scripted QEMU boot, the smoke tests, at every milestone close.

## Milestones

| Milestone | Scope | State |
|---|---|---|
{%- for m in s.milestones %}
| {{ m.name }} {{ m.title }} | {{ m.scope }} | {% if m.date %}<span class="state state-done">done</span> {{ m.date | slice: 0, 10 }}{% elsif m.state %}<span class="state state-wip">{{ m.state }}</span>{% else %}<span class="state state-todo">pending</span>{% endif %} |
{%- endfor %}

## {{ s.next.name }}, the milestone in progress

N9 deleted what was left of the LandingZone tree on arm64: the last glue, the kernel debugger's
connections and the boot code moved, and the kernel no longer links the old crate. It began with a
hardening, N9.PRE, which made the system sturdier under load and under limits.

N9.0 to N9.16 are the plan of 2026-12-24. The preparation, N9.0.1 to N9.0.3,
deleted nothing and is done; the rest does not go in the order of the numbers, and a slice may
still be split, renumbered or changed.
"Planning" means its design is being written, before any code.

| Slice | What moves | State |
|---|---|---|
{%- for sl in s.next.slices %}
| {{ sl.slice }} | {{ sl.what }} | {% if sl.state == "done" %}<span class="state state-done">done</span>{% elsif sl.state == "in progress" %}<span class="state state-wip">in progress</span>{% elsif sl.state == "planning" %}<span class="state state-plan">planning</span>{% else %}<span class="state state-todo">pending</span>{% endif %} |
{%- endfor %}

N12.1, a performance slice brought forward, made the walks over a process's memory map 36-80 % faster.

N8, the milestone before, closed on 2026-12-24: the crypto framework, softraid's encryption,
WireGuard, pf, IPsec, unveil, exec and pledge now run from the safe kernel. N7, every arm64
driver, closed on 2026-12-20
([tag n7-devices](https://github.com/EmiBSD/Kernel/releases/tag/n7-devices)).

## The crates today

Files and `unsafe` counts printed by `cargo xtask unsafe-report` at `{{ s.commit }}`.

| Crate | Files | `unsafe` | Note |
|---|---|---|---|
{%- for c in s.crates %}
| `{{ c.name }}`{% if c.label %} ({{ c.label }}){% endif %} | {{ c.files }} | {{ c.unsafe }} | {{ c.note }} |
{%- endfor %}
{: .numbers}

Programs of their own, not part of the kernel, are left out: the boot loaders (574 `unsafe`) and
the small test program that some boot tests run in place of OpenBSD's init(8) (11).

The detailed plan, with each milestone's exit criterion, is
[ROADMAP.md]({{ site.repo }}/blob/main/docs/ROADMAP.md) in the Kernel repository; the day-to-day state
is [STATUS.md]({{ site.repo }}/blob/main/docs/STATUS.md).

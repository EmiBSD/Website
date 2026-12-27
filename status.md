---
title: Status
description: Where the EmiBSD redesign stands, milestone by milestone, with the unsafe left in each crate.
---
{%- assign s = site.data.status -%}
{%- assign hal = s.crates | where: "name", "hal" | first -%}
{%- assign frozen = s.frozen %}
# Status

**Pre-alpha.** EmiBSD boots in QEMU on arm64 and runs OpenBSD's userland. On
arm64 the kernel no longer links the tree ported from LandingZone: its crate, `bsd`, was deleted on
2026-12-26. amd64 is being brought back at milestone N10, under way. There is no release.

The goal is a kernel with no `unsafe`: today the `kernel` and `abi` crates hold **0**, and the
hardware layer `hal` holds {{ hal.unsafe }} (each with a written proof). Another {{ frozen.unsafe }} are in amd64's tree,
which was set aside in the directory `sys/frozen/`, not reduced, and is not compiled: N10 is rewriting it. Figures from the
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

## {{ s.next.name }}, under way

N10 brings amd64 up to where arm64 is: the kernel first boots to `login:`, then every test runs on it,
then come the devices of a PC and the protections of its processor. It began on 2026-12-26 with the
preparation, N10.0 to N10.3. The larger slices after it will be split into numbered steps (N10.4.1, N10.4.2...)
when their turn comes.

| Slice | What moves | State |
|---|---|---|
{%- for sl in s.next.slices %}
| {{ sl.slice }} | {{ sl.what }} | {% if sl.state == "done" %}<span class="state state-done">done</span>{% elsif sl.state == "in progress" %}<span class="state state-wip">in progress</span>{% elsif sl.state == "planning" %}<span class="state state-plan">planning</span>{% else %}<span class="state state-todo">pending</span>{% endif %} |
{%- endfor %}

N12.1, a performance slice brought forward, made the walks over a process's memory map 36-80 % faster.

N9, the milestone before, closed on 2026-12-26: it deleted what was left of the LandingZone tree on
arm64, after a hardening that made the system sturdier under load and under limits. N8 closed on 2026-12-24: the crypto framework, softraid's encryption,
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
the small test program that some boot tests run in place of OpenBSD's init(8) (11). `sys/frozen/` is not a
crate: it is the directory of LandingZone's code for amd64, {{ frozen.files }} files and {{ frozen.unsafe }} `unsafe`, compiled by nothing;
N10 rewrites it into the crates above and it is gone at the end of N10.6.

The detailed plan, with each milestone's exit criterion, is
[ROADMAP.md]({{ site.repo }}/blob/main/docs/ROADMAP.md) in the Kernel repository; the day-to-day state
is [STATUS.md]({{ site.repo }}/blob/main/docs/STATUS.md).

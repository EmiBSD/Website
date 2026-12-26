---
title: Process
description: The EmiBSD pipeline - LandingZone as the 1:1 port, Kernel as the redesigned system, Userland and DevTools around it, the migration agents, and how the work to optimise is chosen.
---
# Process

## The pipeline

<figure class="diagram">
  <picture>
    <source srcset="{{ '/assets/img/pipeline-dark.svg' | relative_url }}?v={{ site.time | date: '%Y%m%d%H%M%S' }}" media="(prefers-color-scheme: dark)">
    <img src="{{ '/assets/img/pipeline.svg' | relative_url }}?v={{ site.time | date: '%Y%m%d%H%M%S' }}" alt="OpenBSD's pinned C is ported file by file into LandingZone, which is synced commit by commit into Kernel. The same C feeds Userland, the base system, which takes its pin from LandingZone. DevTools, the toolchains that build all three, comes from LLVM's and Rust's own sources and feeds LandingZone, Kernel and Userland. Kernel, Userland and DevTools feed OS, the assembly and the release." width="910" height="584">
  </picture>
  <figcaption>The specification, the port, the redesign; the base system and the toolchains beside them; the assembly at the end.</figcaption>
</figure>

The repositories live in the [EmiBSD organisation]({{ site.repo_org }}) on GitHub:

| Repository | What it holds |
|---|---|
| [LandingZone]({{ site.repo_lz }}) | the faithful port of the OpenBSD kernel, one C file to one Rust file |
| [Kernel]({{ site.repo }}) | the redesign of that port into a few crates with one purpose each, subsystem by subsystem |
| [Userland]({{ site.repo_userland }}) | the base system above the kernel: every program, library and configuration file placed by what it does, not by where history left it |
| [DevTools]({{ site.repo_devtools }}) | the toolchains, imported and built once from the forks alone: upstream LLVM for the C and as rustc's backend, and a pinned stable Rust with its `std` for `aarch64-emibsd-emibsd` and `x86_64-emibsd-emibsd`, the project's own targets, for arm64 and amd64 |
| [OS]({{ site.repo_os }}) | the assembly and the releases: a manifest pins each of the three, the recipes take Kernel's and Userland's releases by tag and sum, make the install ISO and USB image, install them in QEMU and tag `YEAR.MONTH`; the releases so far, `2026.11` to `2026.11.4`, are pre-releases, signed from `2026.11.2` on |
| [Governance]({{ site.repo_governance }}) | what binds the rest: the invariants every repository obeys, the process, the architecture of the repositories, the roadmap across them, the decision log and the policies |

The forks beside them carry the prefix `ext-`, for external (`ext-openbsd-src`, `ext-rust`,
`ext-llvm-project`, `ext-cargo` and the others): read-only mirrors of the sources the
repositories pin; nothing of EmiBSD's is committed to them.

### LandingZone, the port

[LandingZone]({{ site.repo_lz }}) (formerly EmiBSD.LZ) ports the OpenBSD kernel to Rust one C file at a time. Each Rust
file names the C file it came from and keeps its structure, so a reader can hold the two side by
side. Its job is fidelity: it boots OpenBSD's userland, and its own milestones (M0 onwards)
track which parts of the C are ported. It builds and boots on both architectures, amd64 and
arm64, with DevTools' toolchains since 2026-11-02, one pair per architecture.

### Kernel, the redesign

[Kernel]({{ site.repo }}) started from LandingZone's tree on 2026-10-09 and has been rebuilding it since. On
arm64 it is these pieces:

| Crate | Path | What it holds | `unsafe` |
|---|---|---|---|
| `kernel` | `sys/kernel/` | every decision of the OS | forbidden by the compiler |
| `abi` | `sys/abi/` | OpenBSD's system-call interface | forbidden by the compiler |
| `entry` | `sys/entry/` | the way in, for a trap and for the boot; it builds the kernel image | two attributes, on the two symbols the assembly calls |
| `hal` | `sys/hal/` | the hardware and the runtime (locks, pools, user copies) | allowed, each site proved |
| `lib` | `sys/lib/` | shared definitions and primitives: OpenBSD's types and constants, cryptography, compression, strings | forbidden by the compiler |

LandingZone's tree was the crate `bsd`. Each subsystem left it when it was redesigned into `kernel`,
written from the C's behaviour with LandingZone's code as the reference, and on 2026-12-26 the crate,
empty by then, was deleted. LandingZone's code for amd64 is set aside in `sys/frozen/`, not compiled, until
milestone N10.

LandingZone keeps porting after the split. Every LandingZone commit is triaged in Kernel: applied, re-implemented in
the new shape, already covered by the redesign, or not applicable, with the reason recorded.
A security fix is never skipped silently.

### Userland, the base system

[Userland]({{ site.repo_userland }}) is where the system above the kernel takes shape. Its first
decision is order: OpenBSD's tree grew by accretion (`bin`, `sbin`, `usr.bin`, `usr.sbin`,
`libexec`, programs side by side with no grouping); Userland's tree places every one of them by
what it does, with a catalogue that maps each OpenBSD program to exactly one place. Each entry
is one of three classes: **inherited**, OpenBSD's base system at the pin LandingZone shares,
byte for byte and changed only by patches, each with its reason; **imported**, a third-party
project at its own pin; or **written**, a program written from scratch in Rust with no
`unsafe`, which replaces an inherited one when it is ready. Today every entry is inherited:
the whole base system, 37 libraries and every program, builds for EmiBSD with OpenBSD's own
make, from a clean tree in a few minutes, into the install sets (base, comp, game, man), and
a ramdisk of it boots on the Kernel. Where the inherited C tests for `__OpenBSD__`, the build
makes it `__EmiBSD__`.

### DevTools, the toolchains

[DevTools]({{ site.repo_devtools }}) holds what compiles the rest, all of it imported, nothing
written, and nothing of it from OpenBSD: upstream LLVM at a pinned release, one compiler for
the C and the backend of rustc; and rust-lang/rust at a pinned stable tag, built against that
LLVM, so that `aarch64-emibsd-emibsd` and `x86_64-emibsd-emibsd`, the project's own targets,
get their standard library from a stable release's source without nightly. Built once,
released as artifacts the other repositories consume: LLVM 23.1.4 (clang, lld and the
binutils, with compiler-rt, libunwind, libc++abi and libc++ for each target) and Rust 1.99.1
(rustc, cargo, clippy, rustfmt and `rust-src`, with `std` for the system's target and `core`
and `alloc` for the kernel's, `aarch64-emibsd-none-softfloat` or
`x86_64-emibsd-none-softfloat`). First released on 2026-10-31 for arm64, made again on
2026-11-02 for arm64 and amd64: one tarball per host and architecture with its SHA-256; a
consumer fetches by tag and checks the sum, never "latest". Since 2026-11-11 a release also
carries the native toolchain, the same LLVM and Rust built to run on EmiBSD itself, which
Userland puts in its `comp` set: on arm64 its cc, c++, ar, rustc, cargo, clippy, rustfmt and
rustdoc build and run their programs under the EmiBSD kernel in QEMU; the amd64 one is built
and waits for the kernel's amd64 boot. The current releases are `llvm-23.1.4+emibsd.6` and
`rust-1.99.1+emibsd.5` (2026-11-12). LandingZone builds and boots both
architectures with them; in Kernel arm64 stays first, and amd64 waits for its own milestone,
N10.

### OS, the assembly

[OS]({{ site.repo_os }}) builds nothing of its own: Kernel makes the kernel, Userland the base
system, and OS puts them together. Its manifest pins Kernel, Userland and DevTools and records
the OpenBSD pin Kernel and Userland share. Its recipes take Kernel's kernels and Userland's sets
and installer ramdisk from their GitHub releases, by tag and sum, and make the install media:
an ISO for VMs and a USB stick image laid out as OpenBSD's, both carrying the sets, so nothing
is downloaded during the install. Since 2026-11-06 each one installs EmiBSD in QEMU and the
installed disk boots to `login:`, and two builds give the same images. The first release,
[`2026.11`]({{ site.repo_os }}/releases/tag/2026.11), came on 2026-11-06, then
[`2026.11.1`]({{ site.repo_os }}/releases/tag/2026.11.1) and
[`2026.11.2`]({{ site.repo_os }}/releases/tag/2026.11.2) on 2026-11-07,
[`2026.11.3`]({{ site.repo_os }}/releases/tag/2026.11.3) on 2026-11-08, and
[`2026.11.4`]({{ site.repo_os }}/releases/tag/2026.11.4), which replaces 2026.11.3's ISO, on 2026-11-09, all pre-releases with both
media for arm64. From `2026.11.2` on the media are signed with EmiBSD's own signify key: the
installer verifies the sets against the medium's `SHA256.sig`, and the release's tree is also on
the mirror, `https://cdn.emibsd.org/pub/EmiBSD/`, where network installs and sysupgrade will look;
its directories list their files like a web server's, and each release keeps its own copy under
`releases/`.
A new EmiBSD comes every six months, following OpenBSD's releases, and each cycle carries a
Chilean region's name, north to south: the first, on OpenBSD 8.0 and from `2026.11` on, is
**Arica**; the next will be Tarapacá.
Still to come is comparing the installed system with a real OpenBSD.

### Provenance

Every Rust file under `sys/` is listed in `lineage.toml` with the LandingZone files it derives from, and
its status: `inherited` (byte for byte LandingZone's), `adapted` (only its call sites changed) or
`redesigned`. Every function a LandingZone file had is accounted for: kept, renamed, split, merged or
dropped with a reason. The tooling can answer where any LandingZone or OpenBSD function went.

## The migration agent

The redesign is carried out by AI coding agents (Claude Code), each with a fixed role and a
shared rulebook that lives in the repository. One human maintainer takes the decisions: scope,
dependencies, the `unsafe` ceilings, anything userland could see. They see every plan and
approve every commit. The rules that cross repositories, and every decision that does, are
public in [Governance]({{ site.repo_governance }}), one file per decision, numbered and dated.

| Role | Does |
|---|---|
| surveyor | a read-only inventory of a module: every `unsafe`, its callers, the C's constraints, the tests that cover it |
| planner | the design brief: types, ownership, locks, the commit series, and the questions for the maintainer |
| redesigner | writes the new module in its own branch, with tests, and records its lineage |
| reviewer | an independent review: behaviour kept, `unsafe` arguments, security invariants |
| integrator | merges the branches and runs the full test suite |
| debugger | finds the root cause of a failing or flaky test without weakening it |

Agents that write code work in separate git worktrees. Lessons that outlive one run are kept
as short notes, committed with the tree, so the next agent starts from them.

## How the work is chosen

- **By milestone.** The roadmap orders the subsystems: the leaves first (string routines, zlib,
  crypto primitives), then the foundations, memory, processes, file systems, network and
  devices, and the security subsystems (pf, IPsec, WireGuard, pledge, unveil, exec) last, with
  extra review. See [Status]({{ '/status/' | relative_url }}).
- **One module at a time.** The unit of work is one module of one subsystem. Before a line is
  written, the LandingZone module and the C behind it are read completely.
- **Safety first.** The first measure of progress is `unsafe` removed from the kernel, counted
  by a tool and capped by budgets that only the maintainer can raise.
- **Performance only when measured.** On a hot path (the page fault, fork, exec, mmap, the
  scheduler), host microbenchmarks run before each commit; an operation more than 10 % slower
  without a written reason stops the work until the maintainer decides.

## How a change is checked

- **Boots in QEMU.** Each milestone closes with the full set of smoke tests: 86
  scripted boots that drive OpenBSD's own binaries (login, disks, softraid, pf, IPsec, TLS,
  USB, audio, multiprocessor stress) and compare their serial output.
- **Against OpenBSD itself.** `diff-openbsd` runs the same scenarios on EmiBSD and on a real
  OpenBSD in QEMU and compares them step by step. Each known difference is listed with its
  reason; no new one is allowed.
- **Host tests.** Thousands of unit tests run on the development machine.
- **Lineage and budgets.** Tools check that every file's provenance is recorded and that no
  subsystem's `unsafe` count rose.

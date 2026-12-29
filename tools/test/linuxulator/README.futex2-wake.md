# FreeBSD Linuxulator — Linux 6.18 futex2 ABI, first four calls

Original development branch: `linuxulator/futex2-wake-454`. The change was
merged into this fork in [PR #1](https://github.com/ckcameron/freebsd-src/pull/1),
commit `f65a1b3fdad35647c6bacedbb0ab6dc6cf4dfdf9`, based on upstream
`36d9f18d390b9ba41af5211e253062db4edbab78`. Continue development from main.

**Contents:** [Implementation](#implementation) · [ABI map](#abi-map) ·
[Regeneration](#syscall-regeneration) · [Smoke tests](#linux-elf-conformance-smoke-tests) ·
[Verification status](#verification-status)

The changes register and provide candidate implementations for:

| Linux syscall | Number | Candidate behavior |
| --- | ---: | --- |
| `futex_waitv` | 449 | Wait on 1–128 futexes, return awakened member index |
| `futex_wake` | 454 | Wake by bitmask with futex2 strict count semantics |
| `futex_wait` | 455 | 32-bit word comparison plus absolute-time masked wait |
| `futex_requeue` | 456 | Compare source value; wake/requeue bounded number of waiters |

These are **not** claims of full Linux 6.18 kernel ABI parity.

## Implementation

The FreeBSD `umtx` subsystem provides futex keys and wait queues.
The Linuxulator dispatcher and 64-bit timespec translation live in
`sys/compat/linux/linux_futex.{c,h}`; a small opt-in multikey waiter
extension lives in `sys/{sys/umtxvar.h,kern/kern_umtx.c}`.

`futex_waitv` allocates separate keyed registrations (up to 128), associates
them with one group wake state, and serializes the wake-before-sleep handoff
under a group mutex. Each registration is removed under its own chain mutex
before its key is released or the group state destroyed. Wakes through the
legacy futex ABI and futex2 can both notify this group.

Requeue now acquires key-chain locks in a consistent order and enforces the
exact wake and requeue quotas, including zero-count requests.

**Known semantic limitation:** Requeueing an active **vector** waiter currently
notifies/wakes that vector member instead of transferring its registration
to the destination key. This avoids unsafe reassignment of shared-mapping key
references, but is not fully Linux-compatible behavior. Plain futex waiters
are requeued normally. This limitation should be addressed before claiming
complete `futex_waitv`/`futex_requeue` interoperability.

Only 32-bit futex words are implemented. Futex2 8-, 16-, 64-bit, NUMA, and
memory-policy options are rejected. Timeouts use the 64-bit Linux
`__kernel_timespec` layout, even for Linux32, with overflow rejected where
the native kernel time type cannot represent the timestamp.

## ABI map

```mermaid
flowchart TD
    A["Linux ELF: futex syscalls"] --> B["ABI-specific syscall dispatch"]
    B --> C["Linuxulator: validate ABI / translate timeout"]
    C --> D["Single-word wait / wake / requeue"]
    C --> E["Vector wait: register up to 128 keys"]
    D --> F["umtx key and queue chains"]
    E --> F
    F --> G["Group mutex / first awakened index"]
    G --> E
    D --> H["Linux return code"]
    E --> H
    classDef linux fill:#153b50,stroke:#50d5ed,color:#fff
    classDef compat fill:#43306d,stroke:#ba96f8,color:#fff
    classDef native fill:#174c3d,stroke:#6de0ac,color:#fff
    class A,B linux
    class C,D,E compat
    class F,G,H native
```

The four ABI tables register the calls at the same numbers, but that does
not establish binary compatibility or a bootable kernel on each target.

| ABI table | Authoritative input |
| --- | --- |
| amd64 | [syscalls.master](../../../sys/amd64/linux/syscalls.master) |
| amd64 Linux32 | [syscalls.master](../../../sys/amd64/linux32/syscalls.master) |
| arm64 | [syscalls.master](../../../sys/arm64/linux/syscalls.master) |
| i386 | [syscalls.master](../../../sys/i386/linux/syscalls.master) |

Implementation entry points: [linux_futex.c](../../../sys/compat/linux/linux_futex.c),
[linux_futex.h](../../../sys/compat/linux/linux_futex.h),
[kern_umtx.c](../../../sys/kern/kern_umtx.c) and
[umtxvar.h](../../../sys/sys/umtxvar.h).
Generated files are review artifacts, not the place to add hand-maintained
comments. The upstream [linux(4) manual](../../../share/man/man4/linux.4)
continues to describe the subsystem generally; this guide documents only
the fork's experimental changes.

## Syscall regeneration

Edit `syscalls.master` (the authoritative definitions); generated Linux
syscall headers, tables, and DTrace descriptors were updated for review.
**Regenerate on a native FreeBSD CURRENT build host, and check consistency before attempting to release this extension.**

```sh
cd /usr/src
make -C sys/amd64/linux sysent
make -C sys/amd64/linux32 sysent
make -C sys/arm64/linux sysent
make -C sys/i386/linux sysent
git diff --check
git diff -- sys/amd64/linux sys/amd64/linux32 sys/arm64/linux sys/i386/linux
```

The Linux shadow-stack syscall (453) is reserved as an unimplemented slot
for ABIs other than amd64.

## Linux ELF conformance smoke tests

Compile on Linux:

```sh
cc -O2 -std=c11 -Wall -Wextra -Werror -pthread \
  tools/test/linuxulator/futex_wake_linux.c -o futex_wake_linux
cc -O2 -std=c11 -Wall -Wextra -Werror -pthread \
  tools/test/linuxulator/futex2_linux.c -o futex2_linux
./futex_wake_linux
./futex2_linux
```

Run the **same Linux ELF binaries** inside a disposable FreeBSD CURRENT
Linuxulator VM. Exit code 77 means unavailable syscall.

The regression suite checks invalid arguments, mismatched values, timeouts,
bitmask wakeups, legacy interoperability, vector return indices, bounded
requeue, and target wakeups. Further race/stress tests and external review
are necessary.

## Verification status

- Linux 6.18.57: raw reference syscall checks passed for all three new calls
  and interoperability with the existing `futex_wake` operation.
- FreeBSD kernel/module build: **not executed**.
- FreeBSD runtime validation: **not executed**.
- Official FreeBSD syscall table regeneration: **not executed**.
- Linux 6.18.64, GCC 14.2.0: both test sources compiled with the commands above and both executables returned exit 0 (28 PASS assertions combined). This validates Linux reference behavior only, not the FreeBSD kernel.
- Static source review: all four ABI master files and the checked-in syscall numbers, names, dispatch tables and tracing sources contain the four target entries. This is not generator verification.

The next validation gate is a disposable FreeBSD CURRENT VM: regenerate the
syscall artifacts, build a matching kernel and modules (see [build(7)](https://man.freebsd.org/cgi/man.cgi?query=build&sektion=7)
and the [Handbook](https://docs.freebsd.org/en/books/handbook/kernelconfig/)),
boot the resulting kernel, enable Linux binary compatibility as documented
in linux(4), and run both Linux ELF executables. Include bounded race/stress
and cross-process shared mappings, all target ABIs where available, and the
known vector requeue limitation. Do not raise `compat.linux.osrelease` or
represent the extension as production-ready before these gates pass.

References: Linux v6.18 [syscalls.c](https://github.com/torvalds/linux/blob/v6.18/kernel/futex/syscalls.c),
[waitwake.c](https://github.com/torvalds/linux/blob/v6.18/kernel/futex/waitwake.c),
[requeue.c](https://github.com/torvalds/linux/blob/v6.18/kernel/futex/requeue.c), and
[futex.h](https://github.com/torvalds/linux/blob/v6.18/include/uapi/linux/futex.h).

# Linuxulator development fork

> [!WARNING]
> Experimental FreeBSD source fork. Its futex2 extension is a candidate implementation, not an upstream release or complete Linux ABI compatibility claim.

**Contents:** [Fork scope](#fork-scope) · [Documentation map](#documentation-map) · [FreeBSD source](#freebsd-source) · [Source roadmap](#source-roadmap)

## Fork scope

This fork explores newer Linux synchronization syscalls in the FreeBSD
Linuxulator. The current extension is limited to futex2 syscall numbers
449 and 454–456. The [original change](https://github.com/ckcameron/freebsd-src/pull/1)
is on main; it still requires FreeBSD kernel build and runtime validation.
See the [compatibility matrix, architecture, build and test guide](tools/test/linuxulator/README.futex2-wake.md)
before evaluating the patch. In particular, vector-waiter requeue semantics
are incomplete.

## Documentation map

| Area | Reference |
| --- | --- |
| Fork architecture, limitations, test commands | [Futex2 guide](tools/test/linuxulator/README.futex2-wake.md) |
| Linux reference test sources | [Wake](tools/test/linuxulator/futex_wake_linux.c), [wait/waitv/requeue](tools/test/linuxulator/futex2_linux.c) |
| Linuxulator manual | [linux(4)](share/man/man4/linux.4) |
| Kernel source map | [sys/README.md](sys/README.md) |
| Upstream reference | [FreeBSD source](https://github.com/freebsd/freebsd-src), [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/), [FreeBSD manual pages](https://man.freebsd.org/) |

This in-tree map is the fork's documentation entry point. The upstream
documentation, source roadmap, copyright notices, and licensing below
remain intact.

FreeBSD Source:
---------------
This is the top level of the FreeBSD source directory.

FreeBSD is an operating system used to power modern servers, desktops, and embedded platforms.
A large community has continually developed it for more than thirty years.
Its advanced networking, security, and storage features have made FreeBSD the platform of choice for many of the busiest web sites and most pervasive embedded networking and storage devices.

For copyright information, please see [the file COPYRIGHT](COPYRIGHT) in this directory.
Additional copyright information also exists for some sources in this tree - please see the specific source directories for more information.

The Makefile in this directory supports a number of targets for building components (or all) of the FreeBSD source tree.
See build(7), config(8), [FreeBSD handbook on building userland](https://docs.freebsd.org/en/books/handbook/cutting-edge/#makeworld), and [Handbook for kernels](https://docs.freebsd.org/en/books/handbook/kernelconfig/) for more information, including setting make(1) variables.

For information on the CPU architectures and platforms supported by FreeBSD, see the [FreeBSD
website's Platforms page](https://www.freebsd.org/platforms/).

For official FreeBSD bootable images, see the [release page](https://download.freebsd.org/ftp/releases/ISO-IMAGES/).

Source Roadmap:
---------------
| Directory | Description |
| --------- | ----------- |
| bin | System/user commands. |
| cddl | Source code for third-party software under the Common Development and Distribution License. |
| contrib | Source code for third-party software. |
| crypto | Source code for cryptographic libraries and commands (see [crypto/README](crypto/README)). |
| etc | Template files for /etc. |
| include | System include files. |
| kerberos5 | Build system for Kerberos 5 (Heimdal). |
| krb5 | Build system for Kerberos 5 (MIT). |
| lib | System libraries. |
| libexec | System commands intended to be executed by other commands or daemons. |
| packages | Base system packages. |
| release | Makefiles and scripts used for building releases and VM images. |
| rescue | Build system for statically linked /rescue commands. |
| sbin | System commands. |
| secure | Build system for cryptographic libraries and commands (excluding Kerberos). |
| share | Shared resources. |
| stand | Boot loader sources. |
| sys | Kernel sources (see [sys/README.md](sys/README.md)). |
| targets | Support for experimental `DIRDEPS_BUILD` |
| tests | Tests which can be run by Kyua.  See [tests/README](tests/README) for additional information. |
| tools | Ancillary utilities and tests (not included in the build). |
| usr.bin | User commands. |
| usr.sbin | System administration commands. |

For information on synchronizing your source tree with one or more of the FreeBSD Project's development branches, please see [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/cutting-edge/#current-stable).

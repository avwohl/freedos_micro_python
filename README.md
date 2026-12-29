# freedos_micro_python

> **AI — no code written by a primate.**

[MicroPython](https://github.com/micropython/micropython) for FreeDOS
on a 386 or later processor. The [uc386](https://github.com/avwohl/uc386)
C23 compiler builds the port. Use `MP.EXE` with the DOS/32A extender
on DOS and `micropython.bin` with the uc386 emulator.

See the [user manual](https://avwohl.github.io/freedos_micro_python/).
The interpreter banner uses a fixed build date. Check the MPYTHON
package version to identify the port build.

```
MicroPython uc386-triage on 2026-05-01; uc386-dos with i386
Type "help()" for more information.
>>> def fib(n):
...     if n < 2: return n
...     return fib(n-1) + fib(n-2)
...
>>> print([fib(i) for i in range(10)])
[0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

## Install on FreeDOS

For the combined uc386 and MicroPython media, boot FreeDOS and mount
`UC386MP.ISO` as a data CD or extract `U386REPO.ZIP`. Run `INSTALL.BAT`
from the CD or extracted directory. For drive D, `FDIMPLES D:\PACKAGES`
opens the same menu. Under Development, select MPYTHON with Space.
Tab to OK and press Enter. UC386 adds four C examples if you want them.

For a single package, copy `MPYTHON.ZIP` to the DOS machine. Run
`FDINST INSTALL MPYTHON.ZIP` in the directory with that file.

With the default installation paths, start the interpreter with

```bat
C:
CD \DEVEL\MPYTHON
MP
```

Press Ctrl-D to exit. Use `MP SCRIPT.PY` to run a file. The combined
media include `HELLO.PY`. Run `MP HELLO.PY` for a greeting and the sum
55. The `MP` launcher works from other directories when the FreeDOS
links directory is on your `PATH`.

See [FreeDOS packaging](https://github.com/avwohl/freedos_micro_python/blob/main/docs/FREEDOS_PACKAGING.md)
for the standalone package. The [combined media instructions](https://github.com/avwohl/uc386/blob/main/docs/freedos.md)
cover the FDIMPLES menu, offline host kit and installer tests.
The combined build writes its files under `uc386/dist/freedos/`.

## Build on the host

Use Python 3.11 or later, a Unix shell, curl, tar, awk, sed, Perl and
NASM. Run these commands in a virtual environment. The Python package
installs the compiler and build scripts.

```sh
python -m pip install freedos_micro_python
mkdir mp-build && cd mp-build
freedos-micropython fetch
freedos-micropython build
NASMENV="-O1 -Werror=number-overflow" freedos-micropython port
```

`fetch` downloads the upstream sources into `upstream/`. `build` generates
headers and checks individual files. `port` produces
`build/micropython.asm` and the flat image `build/micropython.bin`.
NASM `-O1` limits the number of optimization passes on the large file.

To make `MP.EXE`, use the uc386 source checkout and the `upyle` linker.
The [build guide](https://github.com/avwohl/freedos_micro_python/blob/main/docs/BUILDING.md)
includes commands for local checkouts, binding and testing.

## Bundled networking utilities

The port ships three pure-MicroPython programs, `wget.py`, `scp.py` and
`sftp.py`, in [`examples/`](https://github.com/avwohl/freedos_micro_python/blob/main/examples/). The three programs double as regression
tests and as usable standalone tools. See
[`docs/bundled-utilities.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/bundled-utilities.md).

## Documentation

- [User manual](https://avwohl.github.io/freedos_micro_python/) - the full manual, also in [`docs/`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/index.md)
- [`docs/feature-matrix.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/feature-matrix.md) - MicroPython features enabled, not implemented, and in progress
- [`docs/bundled-utilities.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/bundled-utilities.md) - running programs, and the wget / scp / sftp tools
- [`docs/BUILDING.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/BUILDING.md) - build tooling, quick start, testing, source layout
- [`docs/FREEDOS_PACKAGING.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/FREEDOS_PACKAGING.md) - the FreeDOS package and FDNPKG repository
- [`docs/TESTS.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/TESTS.md) - catalog of tests and rigs
- [`docs/WIP.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/WIP.md) - work in progress and known issues
- [`docs/THIRD_PARTY.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/THIRD_PARTY.md) - third-party projects and licenses
- [`NOTES.md`](https://github.com/avwohl/freedos_micro_python/blob/main/NOTES.md) - per-slice development log

## A debt to FreeDOS

This project targets [FreeDOS](https://www.freedos.org/) and would have been
impossible without the FreeDOS source tree to read. The
[release scripts](https://github.com/avwohl/freedos_micro_python/blob/main/release/README.md)
can fetch the FreeDOS sources for distribution. The full statement is
in [`docs/credits.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/credits.md#a-debt-to-freedos).

## License

[MIT](https://github.com/avwohl/freedos_micro_python/blob/main/LICENSE), matching upstream MicroPython. The integration glue
(scripts, port files, CLI, tests) is what's covered here. Third-party
sources fetched by `fetch.sh` and the components downloaded by
`release/fetch-freedos.sh` retain their own licenses. See
[`docs/THIRD_PARTY.md`](https://github.com/avwohl/freedos_micro_python/blob/main/docs/THIRD_PARTY.md).

## Related projects

- [FreeDOS](https://www.freedos.org/) — The target operating system. This port runs on FreeDOS on i386.
- [uc386](https://github.com/avwohl/uc386) — C23 compiler for the i386 processor and MS-DOS. It builds this port and hosts the `dos_emu` test harness.
- [uc_core](https://github.com/avwohl/uc_core) — Shared C23 frontend and AST optimizer that the uc386 compiler and its Z80 sibling uc80 both use.
- [MicroPython](https://github.com/micropython/micropython) — The upstream project. This repository is its port for FreeDOS on i386.

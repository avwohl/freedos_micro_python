# Building and testing the port

The [README](../README.md) covers installation on FreeDOS.
The following commands build the current source on a host with
Python 3.11 or later, a Unix shell, curl, tar, awk, sed, Perl and NASM.
Use a file system that supports symbolic links.

## Build the port

Start in the freedos_micro_python checkout with sibling uc386 and
upeep386 checkouts. The local installs select the compiler and
optimizer in those directories.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install pytest unicorn upyle -e ../upeep386 -e ../uc386 -e .
MP_WORK="$PWD/build/mp-work"
freedos-micropython --workdir "$MP_WORK" fetch
freedos-micropython --workdir "$MP_WORK" build
NASMENV="-O1 -Werror=number-overflow" freedos-micropython --workdir "$MP_WORK" port
```

`fetch` downloads source archives and support files. `build` generates
headers and checks individual files. `port` compiles the selected files
together. NASM `-O1` limits optimization passes on the large assembly file.

## Bind the DOS executable

Run the harness from the uc386 checkout. It uses NASM and `upyle` to
bind DOS/32A. Give it the assembly file.

```sh
(cd ../uc386 && python -m addons.harness.exe "$MP_WORK/build/micropython.asm" -o "$MP_WORK/build/MP.EXE")
```

Copy `MP.EXE` to DOS or [build a FreeDOS package](../release/README.md).
The [combined media build](https://github.com/avwohl/uc386/blob/main/docs/freedos.md)
also produces an FDIMPLES CD and a host kit.

## Test the flat image

Keep the same shell and run these commands in freedos_micro_python.

```sh
export FREEDOS_MP_BIN="$MP_WORK/build/micropython.bin"
export FREEDOS_MP_UPSTREAM="$MP_WORK/upstream"
python -m pytest tests/ -rs
(cd ../uc386 && python -m pytest tests/test_micropython_integration.py -rs)
```

For a direct emulator check, use the same environment.

```python
import os
from pathlib import Path
from uc386.dos_emu import run

result = run(Path(os.environ["FREEDOS_MP_BIN"]), stdin_bytes=b"print(6*7)\r\n\x04",
             timeout_seconds=10, instruction_limit=2_000_000_000)
print(result.stdout)
```

## Layout

- `src/freedos_micro_python/scripts/` — the three shell scripts
  (`fetch.sh`, `build.sh`, `build_port.sh`); invoked via the CLI
  wrapper, which sets `UC386_LIB_INCLUDE` from the installed `uc386`
- `src/freedos_micro_python/port/` — the FreeDOS port files
  (`mpconfigport.h`, `*_uc386dos.c`, lwIP + axtls glue)
- `src/freedos_micro_python/gen_qstrdefs.py` — qstr table generator
  (mirrors upstream's `tools/makeqstrdata.py`)
- `src/freedos_micro_python/cli.py` — the `freedos-micropython` CLI
- `examples/` — standalone MicroPython programs (`wget.py`, `scp.py`,
  `sftp.py`) shipped as both regression tests and usable utilities
- `tests/` — pytest smoke tests + qstr unit tests
- `rigs/dosbox-x-rig/` — DOSBox-X regression rig (network packet driver)
- `rigs/tls-rig/` — axtls TLS regression rig
- `rigs/ssh-rig/` — paramiko-fixture SSH/SFTP/SCP rig
- `rigs/fdpkg-rig/` — installs the FreeDOS package with the real
  FreeDOS installer on a real FreeDOS kernel under QEMU
- `release/mkfdpkg.py` — builds the FreeDOS package and a drop-in
  FDNPKG repository from a built `MP.EXE`

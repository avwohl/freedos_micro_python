# FreeDOS packaging

## Standalone MicroPython package

Build a DOS/32A `MP.EXE` with the [build guide](../docs/BUILDING.md).
Use Python 3.11 or later and Git. From the freedos_micro_python
checkout, run

```sh
python3 release/mkfdpkg.py --exe /path/to/MP.EXE
```

This creates two outputs under `release/fdpkg/`.

- `mpython.zip` is the installable FreeDOS package. Put it on the DOS
  machine and run `FDINST INSTALL MPYTHON.ZIP` in that directory.
- `repo/devel/` contains the package and the `index.lst` and `index.gz`
  files for an FDNPKG repository.

By default, the interpreter and bundled scripts go in
`C:\DEVEL\MPYTHON`. The package includes a source archive at
`SOURCE\MPYTHON\SOURCES.ZIP`. Installers can skip source extraction.
See the [package format](../docs/FREEDOS_PACKAGING.md) and
[FDINST test](../rigs/fdpkg-rig/README.md).

## Combined FDIMPLES media

The [uc386 media builder](https://github.com/avwohl/uc386/blob/main/docs/freedos.md)
uses the package code here. Run it from the sibling uc386 checkout.
It creates `dist/freedos/UC386MP.ISO` and `dist/freedos/U386REPO.ZIP`.
These include the MPYTHON and UC386 packages under `PACKAGES/DEVEL/`,
FDIMPLES metadata, `INSTALL.BAT` and the offline `HOST.ZIP`.
This version of MPYTHON also includes `HELLO.PY`.

## Optional FreeDOS reference sources

We used FreeDOS sources to investigate DOS system calls, disk access,
networking and historical PMODE/W issues. To prepare a separate
reference archive, run the following from this checkout.

```sh
bash release/fetch-freedos.sh
```

The script writes `release/freedos-sources-YYYY-MM-DD.tar.gz`.
It pins the kernel tag and FreeCOM commit in the script and downloads
a boot floppy image. It also tries historical mirrors for PMODE/W
and can include a local stub via `UC386_PMW_STUB`. See
[fetch-freedos.sh](fetch-freedos.sh) for the exact inputs and fallback
behavior. The script checks the PMODE/W ZIP signature. It has no
pinned checksum list.

These generated files are ignored by Git. The interpreter and media
builds do not require the reference archive.

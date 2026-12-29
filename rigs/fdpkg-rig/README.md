# Test the standalone FreeDOS package

This test boots FreeDOS in QEMU, installs `mpython.zip` with FDINST
and runs the installed interpreter. For the FDIMPLES menu and the
combined CD, see the [uc386 media tests](https://github.com/avwohl/uc386/blob/main/docs/freedos.md#test).

## Run

Use the [build guide](../../docs/BUILDING.md) to make `MP.EXE`.
Start in the freedos_micro_python checkout with `MP_WORK` set to
the absolute work directory. Install Bash, curl, unzip, mtools and
`qemu-system-i386` on the host.

```sh
python3 release/mkfdpkg.py --exe "$MP_WORK/build/MP.EXE"
rigs/fdpkg-rig/run-fdinst-rig.sh
```

The script fetches a boot floppy and the package installer if needed.
It creates a 32 MB FAT16 disk and supplies its own `HELLO.PY`. It
checks the files, launcher and package registration on the disk with
mtools. It checks for `FDINST-RIG: 42 micropython` in the serial log.
The success message is `FDINST-RIG: PASS`.

Look in `rigs/fdpkg-rig/` for `qemu-fdinst.log`, `fdinst-hdd.img` and
`_mtoolsrc` after the run.

## Things this rig found

- **FDINST refuses to run without `%TEMP%`.** It prints
  `%TEMP% not set!` and exits without extracting anything — but its
  exit status still looks unremarkable from a batch file, so a rig that
  only checked the console would have called it a pass.
- **`LINKS/*.BAT` becomes `*.COM`.** The marker batch file we ship is
  replaced at install time with an ~80 byte `.COM` launcher, so
  `LINKS/MP.BAT` in the zip arrives as `%DOSDIR%\LINKS\MP.COM`.
- **Sources are not extracted by default.** `installsources 0` is the
  FreeDOS default, so `SOURCE/MPYTHON/SOURCES.ZIP` stays in the package
  unless the user asks for it. That is correct behaviour and the reason
  shipping sources costs installed disk space only when wanted.

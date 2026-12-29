# Compare MicroPython build sizes

Use the [build guide](../../docs/BUILDING.md) to run `fetch`, `build`
and `port`. The last step writes `build/_port_sources.txt` and
`build/micropython.bin`. Keep `MP_WORK` set to the absolute work
directory. Run this command from the freedos_micro_python checkout.

```sh
FREEDOS_MP_WORK="$MP_WORK" sh rigs/size-compare/run.sh
```

- **uc386** reports the flat emulator image size. The separate
  `MP.EXE` also contains the DOS/32A extender and loader.
- **DJGPP** compiles individual files at `-O2` and reports the number
  that compile and the total object size.
- **Open Watcom** attempts to link a small sample with `wcc386` under
  DOSBox-X. It needs `WATCOM_DOS_DIR` and an editable uc386 checkout
  with the DOSBox harness.

The script skips optional toolchains that it cannot find. The object
sizes and sample link do not give a complete interpreter size for
those compilers. See [the comparison notes](../../docs/COMPILER_COMPARISON.md)
for earlier results and setup instructions.

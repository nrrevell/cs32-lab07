# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

This repository contains a **SETI lab parallel band scanner** (`p_band_scan`): a pthread-based C program that loads radio signal samples, filters them into frequency bands, and reports bands in the 50–150 kHz range with unusually high power as **"POSSIBLE ALIENS"**.

The student implementation lives in `setilab-handout/p_band_scan.c`. Supporting handout library code (`filter`, `signal`, `timing`) and a `Makefile` are in the same directory.

### Build and run

From the repo root:

```bash
make -C setilab-handout
./setilab-handout/p_band_scan text setilab-handout/test-signal.txt 441000 100 10
```

Usage: `band_scan text|bin|mmap signal_file Fs filter_order num_bands`

- `filter_order` must be a positive even integer.
- `Fs` is the sample rate in Hz.

### Lint / tests

There is no separate linter or automated test suite. Build with warnings enabled via the Makefile (`gcc -Wall`). A successful `make -C setilab-handout` is the primary sanity check.

### Notes for agents

- **No long-running services** — this is a CLI binary built and run on demand.
- **System deps**: `gcc`, `make`, `ar`, and POSIX threads (`-pthread`) are required; they are available on the Cloud VM image.
- The handout helper `convolve_and_compute_power` is provided in `filter.c` because `p_band_scan.c` calls it (the serial `band_scan` reference uses `convolve` + `avg_power` instead).
- Course signal files (`sig-N.bin`) and grading tools (`siggen`, `seti-eval`) are optional and not included; use `test-signal.txt` for local smoke tests.

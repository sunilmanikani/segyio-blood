# blood-segyio

A SEG-Y seismic file reader implemented in [Blood](https://github.com/anomalyco/blood), with benchmarks against [segyio](https://github.com/equinor/segyio).

## Overview

Blood is a compiled, memory-safe language targeting native code via Clang/LLVM. This project implements a complete SEG-Y reader in Blood and measures throughput against the industry-standard segyio Python library.

Supported SEG-Y sample formats: IBM float (format 1), 16-bit integer (format 3), IEEE float (format 5).

## Structure

```
segy-reader/     Blood source (main.blood, package.blood)
benchmark.py     Python benchmark harness (segyio vs Blood)
report/          PDF report and benchmark figures
```

## Requirements

- [Blood](https://github.com/anomalyco/blood) v0.0.28+
- Clang 16+
- Python 3.10+ with segyio installed
- A SEG-Y file (F3 Netherlands dataset or any standard SEG-Y)

## Build

```bash
export BLOOD_CC=/path/to/clang
export BLOOD_CPU=native
cd segy-reader
blood build --release --lto=full --opt=3 -o ../segy-reader-release
```

## Run

```bash
./segy-reader-release --file data/survey.segy --mode sequential
./segy-reader-release --file data/survey.segy --mode headers
./segy-reader-release --file data/survey.segy --mode random --count 5000
```

Each mode outputs a JSON line with throughput (MB/s) and a checksum.

## Benchmark

```bash
pip install segyio
python benchmark.py
```

## Report

See [`report/blood_segy_report.pdf`](report/blood_segy_report.pdf) for methodology and results.

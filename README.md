# supr-eqminer 1.0.0

A fast GPU miner for **TCASH (TCSH)** — Equihash 200,9 with the BLAKE3 list hash. By Suprnova.

- **One process uses every GPU in the rig.** Each GPU gets its own thread, its own nonce range and a tuned profile
  for its architecture and card, selected automatically. No need to start several instances.
- Standard Zcash stratum (ZIP 301) with extranonce support, plain or TLS. Works with pools and stratum proxies.
- Read-only stats API for mining operating systems (mmpOS, SimpleMining, HiveOS custom stats).

## Download

Binary releases are on the [Releases](../../releases) page: Linux, Windows, mmpOS and SimpleMining packages,
each with SHA-256 checksums. This repository distributes **binaries only**; the miner's optimized kernels are our own work
and are not published.

## Quick start

Use your **shielded unified TCASH address** (starts with `tcu1`). The worker name after the dot is optional.

Linux:

```
./supr-eqminer -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1
```

Windows (or edit and double-click `start.bat`):

```
supr-eqminer.exe -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1
```

Suprnova TCASH ports (all VarDiff): `8584` GPUs, `8585` farms and proxies, `8583` CPUs. Encrypted:
`stratum+ssl://tcash.suprnova.cc:8586` — use it if your provider or antivirus cuts plain mining traffic.

## Hashrates

Measured with this miner, one process per rig, every solution checked:

| GPU | Sol/s |
|---|---|
| RTX 5090 | 3,620 |
| RTX 5080 | 1,850 |
| RTX 5070 Ti | 1,710 |
| RTX 4070 Ti SUPER | 1,370 |
| RTX 5060 Ti | 870 |
| RTX 3070 | 760 |

## Requirements

- NVIDIA GPU: RTX 50 (Blackwell), RTX 40 (Ada), RTX 30 and A-series (Ampere).
- NVIDIA driver 570 or newer (kernels built with CUDA 12.9; tested on drivers 610 to 620).
- Linux x86_64 with glibc 2.25 or newer (Ubuntu 18.04 and later, and the mining systems built on them), or
  Windows 10 / 11 x64.
- AMD GPUs are not supported in this version.

## Options

```
-o, --url <url>        pool, e.g. stratum+tcp://host:port or stratum+ssl://host:port
-u, --user <a.w>       TCASH address (tcu1...), a dot, a worker name
-p, --pass <pass>      pool password (default x)
-d <list>              GPUs to use, e.g. 0,2 (default: all, numbered in PCI bus order like nvidia-smi)
-i <n>                 intensity, 0 = automatic (default)
--api [--api-port N]   read-only JSON stats on http://127.0.0.1:4068/ (port N)
--benchmark [sec]      measure without a pool
--tls-verify           verify the pool's TLS certificate
-h                     all options
```

## Mining operating systems

- **mmpOS**: use the `supr-eqminer-mmpos_1.0.0.tar.gz` package as a custom miner. It starts the stats API
  and reports hashrate per GPU, accepted, rejected and invalid shares.
- **SimpleMining (SMOS)**: choose CUSTOM and put the ZIP URL first in Miner OPTIONS, followed by the miner arguments:
  `https://github.com/ocminer/supr-eqminer/releases/download/v1.0.0/supr-eqminer-1.0.0-smos.zip -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1`
  The ZIP contains one directory with the executable named `miner`. A real SMOS installation has not been tested yet.
- **HiveOS**: use the Linux tarball as a custom miner; `--api` provides the stats.

## Dev fee

Mining on **Suprnova pools (`*.suprnova.cc`) is free — no dev fee.** On any other pool, 1 % of the time (36 seconds
per hour) is mined for the developer. The miner states this at startup, and those seconds are marked `[devfee]`
in the log.

## Checksums, antivirus, licence

Each release lists SHA-256 checksums (`SHA256SUMS` and one `.sha256` file per download); compare them before you
run anything. Some antivirus products flag every cryptocurrency miner as a "potentially unwanted program"; download
only from the official release page and check the checksum. This software is distributed in binary form only —
see [LICENSE.txt](LICENSE.txt).

Questions and help: the Suprnova Discord, linked from https://tcash.suprnova.cc

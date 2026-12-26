# supr-eqminer 1.0.11

A fast GPU miner for **TCASH (TCSH)** — Equihash 200,9 with the BLAKE3 list hash. By Suprnova.

- **NVIDIA and AMD in one program.** NVIDIA cards run on CUDA, AMD cards on OpenCL; the miner finds every GPU in the
  rig by itself, also in mixed rigs.
- **One process uses every GPU.** Each GPU gets its own thread, its own nonce range and a profile tuned for its
  architecture and card. No need to start several instances.
- **Live console** per GPU: Sol/s, Sol/W, temperature and hotspot, fan, power, clocks, load and shares.
- Standard Zcash stratum (ZIP 301) with extranonce support, plain or TLS. Works with pools and stratum proxies.
- Read-only APIs: JSON for mining operating systems (HiveOS, mmpOS, SimpleMining) and a ccminer-style `-b` API for
  monitoring tools.
- Packages for Linux, Windows, HiveOS, mmpOS, SimpleMining, and Docker images for cloud GPUs (vast.ai and others).

## Contents

[Quick start](#quick-start) · [Mining on Suprnova](#mining-on-suprnova) · [Benchmarks](#benchmarks) ·
[Requirements](#requirements) · [All options](#all-options) · [Console](#console) · [APIs](#apis) ·
[HiveOS](#hiveos) · [mmpOS](#mmpos) · [SimpleMining](#simplemining-smos) ·
[Docker / cloud GPUs](#docker--cloud-gpus-vastai-runpod-) · [Dev fee](#dev-fee) ·
[Troubleshooting](#troubleshooting) · [Checksums and licence](#checksums-antivirus-licence)

## Download

Binary releases are on the [Releases](../../releases/latest) page: Linux, Windows, HiveOS, mmpOS and
SimpleMining packages, plus Docker images. Each download has a SHA-256 checksum (`SHA256SUMS`). This repository
distributes **binaries only**; the optimized kernels are our own work and are not published.

## Quick start

Use your **shielded unified TCASH address** (starts with `tcu1`). The worker name after the dot is optional
(letters, digits, `_` and `-`, up to 24 characters).

Linux:

```
./supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1
```

Windows (or edit and double-click `start.bat`):

```
supr-eqminer.exe -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1
```

## Mining on Suprnova

Server `tcash.suprnova.cc` (Germany) or `stratum-us.suprnova.cc` (USA), same ports. All ports use VarDiff:

| Port | Use |
|---|---|
| `8584` | GPUs — the right port for this miner, also for farms, rental rigs and stratum proxies (PPLNS) |
| `8583` | CPUs (PPLNS) |
| `8586` | **TLS** (encrypted version of 8584): `stratum+ssl://tcash.suprnova.cc:8586` |
| `8585` | **SOLO**: you are paid only for blocks your own rigs find, then 99 % of the block (1 % fee) |
| `8587` | **SOLO over TLS**: `stratum+ssl://tcash.suprnova.cc:8587` |

Mining on Suprnova has no dev fee. Examples:

```
# every GPU in the rig, plain stratum
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1

# encrypted - when your provider, router or antivirus cuts plain mining traffic
supr-eqminer -a 200_9 -o stratum+ssl://tcash.suprnova.cc:8586 -u tcu1YOURADDRESS.rig1

# only GPUs 0 and 2, under their own worker name
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1b -d 0,2

# a farm behind a stratum proxy, or rented hashrate (PPLNS; VarDiff goes up to 20M)
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.farm

# solo: the finder keeps 99 % of each block it finds, nothing in between
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8585 -u tcu1YOURADDRESS.rig1

# JSON stats API for a mining OS + ccminer-style API for a monitoring tool on the network
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1 --api -b 0.0.0.0:4068

# only the AMD cards of a mixed rig
supr-eqminer -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1 --backend opencl
```

Your stats, payouts and blocks: https://tcash.suprnova.cc (log in with the same `tcu1…` address).

## Benchmarks

Measured with this miner on our own rigs, one process per rig, every solution verified on the CPU:

| GPU | Architecture | Sol/s | Power | Sol/W |
|---|---|---:|---:|---:|
| RTX 5090 | Blackwell | 4,410 | 585 W | 7.5 |
| RTX 5080 | Blackwell | 2,350 | 336 W | 7.0 |
| RTX 5070 Ti | Blackwell | 2,065 | 267 W | 7.7 |
| RTX 4070 Ti SUPER | Ada | 1,640 | 284 W | 5.8 |
| RTX 5060 Ti | Blackwell | 1,030 | 156 W | 6.6 |
| RTX 3070 | Ampere | 935 | 238 W | 3.9 |
| CMP 170HX | Ampere (GA100) | 1,285 | | |
| GTX 1080 Ti | Pascal | 600 | | |
| RX 7900 XTX | RDNA3 | 1,775 | | |
| RX 9070 XT | RDNA4 | 1,545 | | |
| Radeon VII / MI50 | Vega 20 | 735 | | |
| RX 7600 XT | RDNA3 | 548 | | |

Power is the board power the driver reports while mining, at stock settings. Compared with the coin's reference
miner (tcash-nheqminer, one instance per card): RTX 5090 4,410 vs about 1,900 Sol/s, RTX 5070 Ti 2,065 vs 935,
RTX 5060 Ti 1,030 vs 620.

Measure your own cards without a pool: `supr-eqminer --benchmark 60`.

## Requirements

- **NVIDIA**: RTX 50 (Blackwell), RTX 40 (Ada), RTX 30 and A-series / CMP (Ampere), GTX 10 and P100 (Pascal);
  RTX 20 / GTX 16 (Turing) and V100 (Volta) are expected to work but untested. Driver **570 or newer**
  (kernels built with CUDA 12.9; tested on drivers 610 to 620).
- **AMD**: Radeon RX 9000 (RDNA4), RX 7000 (RDNA3), Instinct MI50 / Radeon VII (Vega 20); RX 6000 (RDNA2) is
  expected to work but untested. Needs an OpenCL runtime: ROCm on Linux, the Adrenalin driver on Windows.
- **Linux** x86_64 with glibc 2.25 or newer (Ubuntu 18.04 and later, HiveOS, mmpOS, SimpleMining), or
  **Windows** 10 / 11 x64. The GPU drivers are loaded at runtime: the same file runs on NVIDIA, AMD and mixed rigs.

## All options

| Option | Meaning |
|---|---|
| `-o, --url <url>` | Pool: `stratum+tcp://host:port`, `stratum+ssl://host:port` (TLS), or `host:port`. IPv6: `[addr]:port`. |
| `-u, --user <address.worker>` | Your shielded TCASH address (`tcu1…`), a dot, a worker name (optional). |
| `-p, --pass <pass>` | Pool password (default `x`). |
| `-a, --algo <name>` | Algorithm, default `200_9` = Equihash 200,9 / BLAKE3 (TCASH). `tcash`, `equihash`, `equihash200_9_blake3` mean the same. |
| `-d <list>` | GPUs to use, e.g. `0,2`. Default: all. Numbered in PCI bus order (like `nvidia-smi`), NVIDIA and AMD together. |
| `--backend <auto\|cuda\|opencl>` | `auto` (default): NVIDIA via CUDA and AMD via OpenCL; `cuda` or `opencl`: only one of them. |
| `-i <n>` | Intensity. `0` = automatic (default, fills the whole GPU); `1`–`99` = share of the GPU memory and work the miner may use, e.g. to keep a desktop responsive. |
| `--tls-verify` | Verify the pool's TLS certificate (`stratum+ssl://`). Off by default, like most miners. |
| `--api` | Read-only JSON stats on `http://127.0.0.1:4068/` for mining operating systems. |
| `--api-port <n>` | Port of the JSON API (implies `--api`). |
| `--api-bind <ip>` | Address of the JSON API (default `127.0.0.1`, this machine only). `--api-bind <ip>:<port>` works like `-b`. |
| `-b <[ip:]port>` | ccminer-style API for monitoring tools (`summary`, `threads`, `pool`, `hwinfo`). `-b 4068`: this machine; `-b 0.0.0.0:4068`: the whole network; `-b 0`: off. May share the port with `--api`. |
| `--stats <sec>` | Seconds between the statistics tables (default 30). |
| `--benchmark [sec]` | Measure the GPUs without a pool (default 60 s). |
| `--no-color` | Plain output. Automatic when the output is not a terminal or `NO_COLOR` is set. |
| `--debug` | Log the pool protocol. |
| `--verify-all` | Check every solution on the CPU (diagnostics; submitted shares are always checked). |
| `--cpu-test`, `-t <n>` | Built-in slow CPU solver with `n` threads — for testing a pool connection, not for mining. |
| `--selftest [file]` | Run the built-in self-tests and exit. |
| `-h, --help` / `--version` | Help / version. |

Environment: `NO_COLOR=1` disables colours; `CUDA_DEVICE_ORDER` is set to `PCI_BUS_ID` unless you set it yourself.

## Console

On start the miner lists every GPU it uses (card, backend, PCI bus, profile). Every `--stats` seconds it prints a
table:

```
━━ 21:57:20 · tcash.suprnova.cc:8584 · diff 4096 · job 556c0001ed · up 1h02m ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   #  GPU                   Sol/s  Sol/W  Temp  Hot   Fan   Power   Core    Mem  Load   Shares A/R/I
   0  RTX 3070              734.7   3.44   60°    -   34%   214 W   1905   6801   99%   41/0/0
   1  RTX 3070              745.1   3.49   60°    -   34%   213 W   1920   6801   99%   44/0/0
   2  RTX 5080             1828.9   6.25   61°    -   48%   293 W   2895  14801   98%   103/0/0
      Total                3308.8   4.60                    720 W                          188/0/0
```

`Total` adds up the hashrate and the board power of the rig. If a card does not report its power, the line says how many
do (`Total (2/3 W)`), and Sol/W counts only those cards. `Hot` is the hotspot temperature (AMD; NVIDIA consumer cards do not report it). Shares are accepted / rejected
(including stale) / invalid. Each accepted share prints as `✔ accepted GPU0 21 ms [188/0/0]`. During the dev-fee
seconds (only on non-Suprnova pools) the header shows `dev fee` and those lines are marked `[devfee]`.

## APIs

Both APIs are **read-only** — nothing can be changed through them. One port can serve both.

**JSON** (`--api`): `curl http://127.0.0.1:4068/` returns one document: `miner`, `ver`, `algo`, `units` (`sol/s`),
`uptime`, `pool`, `connected`, `difficulty`, `job`, `total_hs`, `total_power` (W), `total_sol_per_watt`,
`power_cards` (how many GPUs report their power), `hs` (per GPU), `bus_numbers`, `temp`, `fan`,
`power` (arrays per GPU), `ar` (accepted, rejected + stale, invalid), `stale`, `reconnects`, `dev_fee_percent`,
`dev_fee_active`, and `gpus` — one object per GPU with `id`, `bus`, `name`, `hs`, `hs10`, `accepted`, `rejected`,
`stale`, `invalid`, `temp`, `hotspot`, `mem_temp`, `fan`, `fan_rpm`, `power`, `power_limit`, `core_mhz`,
`mem_mhz`, `load`, `sol_per_watt` (`null` when a sensor is not available).

**ccminer-style** (`-b`): send a command word over TCP, get `KEY=VALUE;…|` records back:

```
$ echo summary | nc 127.0.0.1 4068
NAME=supr-eqminer;VER=1.0.11;API=1.9;ALGO=200_9;GPUS=3;KHS=3.309;POWER=720000;KHW=0.00460;SOLV=0;ACC=188;REJ=0;ACCMN=3.012;DIFF=4096.000000;NETKHS=0;POOLS=1;WAIT=0;UPTIME=3720;TS=1797198366|
```

Commands: `summary` (`POWER` = whole rig in mW, `KHW` = kSol/s per watt), `threads` (per GPU: `TEMP`, `POWER` in mW, `FAN`, `RPM`, `FREQ`, `MEMFREQ`, `KHS`, `KHW`,
`PLIM`, shares), `pool`, `hwinfo`, `help`. Hashrates are in the `KHS` fields as kSol/s (1.0 = 1,000 Sol/s).

## HiveOS

Use the `supr-eqminer-1.0.11_hiveos.tar.gz` package. Flight sheet → Miner: **Custom** → Setup Miner Config:

| Field | Value |
|---|---|
| Miner name | `supr-eqminer` (filled in from the URL) |
| Installation URL | `https://github.com/ocminer/supr-eqminer/releases/download/v1.0.11/supr-eqminer-1.0.11_hiveos.tar.gz` |
| Hash algorithm | `200_9` (passed to the miner as `-a 200_9`) |
| Wallet and worker template | `%WAL%.%WORKER_NAME%` |
| Pool URL | `stratum+tcp://tcash.suprnova.cc:8584` (or `stratum+ssl://tcash.suprnova.cc:8586`) |
| Pass | `x` |
| Extra config arguments | optional, any option above, e.g. `-d 0,1` or `-b 0.0.0.0:4068` |

Create the wallet with your `tcu1…` address. The package reports hashrate per GPU, temperatures, fans and shares to
the HiveOS dashboard. NVIDIA and AMD rigs use the same package.

## mmpOS

Use the `supr-eqminer-mmpos_1.0.11.tar.gz` package as a custom miner: pool `stratum+tcp://tcash.suprnova.cc:8584`,
user `tcu1YOURADDRESS.<worker>`, pass `x`, algorithm `200_9`. It starts the stats API and reports hashrate per GPU and the share counts.

## SimpleMining (SMOS)

Choose **CUSTOM** and put the ZIP URL first in Miner OPTIONS, followed by the miner arguments:

```
https://github.com/ocminer/supr-eqminer/releases/download/v1.0.11/supr-eqminer-1.0.11-smos.zip -a 200_9 -o stratum+tcp://tcash.suprnova.cc:8584 -u tcu1YOURADDRESS.rig1 -p x
```

The ZIP contains one directory with the executable named `miner`. A real SMOS installation has not been tested yet.

## Docker / cloud GPUs (vast.ai, RunPod, …)

Images on Docker Hub: **`ocminersupr/supr-eqminer:latest`** (NVIDIA) and **`ocminersupr/supr-eqminer:amd`** (AMD,
ROCm OpenCL), also tagged with the version (`:1.0.11`, `:1.0.11-amd`). Configured with environment variables:

| Variable | Meaning | Default |
|---|---|---|
| `WALLET` | your shielded TCASH address (`tcu1…`) — **required** | |
| `WORKER` | worker name | the container's host name |
| `POOL_URL` | pool | `stratum+tcp://tcash.suprnova.cc:8584` |
| `PASSWORD` | pool password | `x` |
| `DEVICES` | GPUs (`-d`) | all |
| `INTENSITY` | `-i` | automatic |
| `BACKEND` | `auto`, `cuda`, `opencl` | `auto` (`opencl` in the AMD image) |
| `API_PORT` | JSON + ccminer API on `0.0.0.0:<port>`; `0` = off | `4068` |
| `ALGO` | algorithm for `-a` | `200_9` |
| `EXTRA_ARGS` | any further miner options | |

```
# NVIDIA
docker run -d --gpus all -e WALLET=tcu1YOURADDRESS -e WORKER=rig1 -p 4068:4068 ocminersupr/supr-eqminer

# AMD
docker run -d --device /dev/kfd --device /dev/dri -e WALLET=tcu1YOURADDRESS -e WORKER=rig1 ocminersupr/supr-eqminer:amd
```

**vast.ai**: create a template with the image `ocminersupr/supr-eqminer:latest`, launch mode **Docker ENTRYPOINT**,
and as docker options `-e WALLET=tcu1YOURADDRESS -e WORKER=vast1 -p 4068:4068`. With the SSH or Jupyter launch
modes the image's start command is replaced: add `/entrypoint.sh &` to the on-start script and set `WALLET` in the
template's environment. The image contains no SSH server and no passwords.

## Dev fee

Mining on **Suprnova pools (`*.suprnova.cc`) is free — no dev fee.** On any other pool, 1 % of the time
(36 seconds per hour) is mined for the developer. The miner states this at startup, and those seconds are marked
`[devfee]` in the log and `dev fee` in the statistics header.

## Troubleshooting

- **`no usable GPU found`**: NVIDIA needs the driver (it provides `libcuda` / `nvcuda.dll`); AMD needs an OpenCL
  runtime (ROCm on Linux, the Adrenalin driver on Windows). In Docker, start NVIDIA containers with `--gpus all` and
  AMD containers with `--device /dev/kfd --device /dev/dri`.
- **`pool rejected the payout address`**: use the shielded unified address (`tcu1…`); transparent `T1`/`T3` and
  `tcpq1` addresses are not accepted for mining.
- **Connection drops after a few shares**: some providers and antivirus products block plain mining traffic — use
  the TLS port `stratum+ssl://tcash.suprnova.cc:8586`.
- **A sensor shows `-`**: the driver does not report that value for this card (e.g. the hotspot on NVIDIA consumer
  cards). AMD sensors on Windows use the AMD driver's ADL library and have not been tested on real hardware yet.
- **The desktop feels slow while mining**: lower the intensity, e.g. `-i 70`.

## Checksums, antivirus, licence

Each release lists SHA-256 checksums (`SHA256SUMS` and one `.sha256` file per download); compare them before you
run anything. Some antivirus products flag every cryptocurrency miner as a "potentially unwanted program"; download
only from the official release page and check the checksum. This software is distributed in binary form only —
see [LICENSE.txt](LICENSE.txt).

Questions and help: the Suprnova Discord, linked from https://tcash.suprnova.cc

# supr-eqminer

A fast GPU miner for **TCASH (TCSH)** — Equihash 200,9 with the BLAKE3 list hash.

By Suprnova (ocminer), from the team behind the original nheqminer.

- One process uses the whole GPU — no need to launch several instances.
- Optimized kernels per GPU architecture and per card (Blackwell, Ada, Ampere; RTX 5090 / 5080 / 5070 Ti, RTX 3070, …), selected automatically.
- NVIDIA (CUDA). Zcash-protocol stratum (ZIP 301), plain and TLS.

## Download

Binary releases are on the [Releases](../../releases) page. Each release lists SHA-256 checksums.
This repository distributes **binaries only**; the miner's optimized kernels are the team's own work and are not published.

## Usage

```
supr-eqminer -o stratum+tcp://<pool-host>:<port> -u <YOUR_TCU1_ADDRESS>.<worker>
```

Mine TCASH on Suprnova:

```
supr-eqminer -o stratum+ssl://tcash.suprnova.cc:8586 -u tcu1YOURADDRESS.rig1
```

Log in with your **shielded unified TCASH address** (starts with `tcu1`). Run `supr-eqminer -h` for all options.

## Support

Questions and help: the Suprnova Discord (linked from https://tcash.suprnova.cc).

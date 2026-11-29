# Solvyren (`SVY`) — `smw16_2048` Guide

[Back to main README](../../README.md)

## Overview

`smw16_2048` implements Solvyren's `SMW-16/2048 v1` matrix proof-of-work for NVIDIA CUDA GPUs (`SM 6.1` through `SM 12.0`).

- **Default DevFee**: `1.00%` (starts after a 15-minute warm-up window).
- **Kernels**: Shared-memory fused INT8 Tensor Core (`mma.sync`, `SM 8.0+`) with coalesced DP4A fallback (`SM 6.1–7.5`).
- **Fast-block tuning**: Auto-batch sizing (`SMs × 256`, capped at `16,384` nonces) keeps kernel launches around `~12 ms` on mid/high-end Ada GPUs, minimizing stale shares on SVY's 10-second block cadence and keeping Windows WDDM telemetry responsive.
- **Dual-protocol auto-routing**: The pool URL scheme automatically selects standard **Stratum v1** or official **`SMW/1`**.
- **Address validation**: Built-in SS58-42 checksum validation prevents mining to mistyped payout addresses.

## Supported Protocols & Pools

### 1. Standard Stratum v1 Pools

| Transport | URL Scheme | Default Port | Example Endpoint |
|---|---|---:|---|
| Stratum v1 over TLS | `stratum+ssl://` | `8485` | `stratum+ssl://svy.suprnova.cc:8485` |
| Stratum v1 over TCP | `stratum+tcp://` | `8484` | `stratum+tcp://svy.suprnova.cc:8484` |

Works with any pool implementing SVY Stratum v1 (`mining.subscribe`, `mining.authorize`, `mining.set_difficulty`, `mining.notify`, `mining.submit`).

### 2. Official Solvyren `SMW/1` Pools (`tls://`)

| Region | Shared Pool (`:18444`) | SOLO Pool (`:18445`) | TLS Trust |
|---|---|---|---|
| Unified Global | `tls://pool.solvyren.com:18444` | `tls://pool.solvyren.com:18445` | System CA |
| Europe (DE) | `tls://pool-eu.solvyren.com:18444` | `tls://pool-eu.solvyren.com:18445` | System CA |
| Hong Kong (HK) | `tls://boot2.solvyren.com:18444` | `tls://boot2.solvyren.com:18445` | Official CA built-in |
| United States (US) | `tls://boot3.solvyren.com:18444` | `tls://boot3.solvyren.com:18445` | Official CA built-in |

## Command-Line Examples

### Windows (x64)

```cmd
REM Stratum v1 over TLS (recommended for Stratum pools)
irisminer.exe -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x

REM Stratum v1 over plain TCP
irisminer.exe -a smw16_2048 -o stratum+tcp://svy.suprnova.cc:8484 -u YOUR_SVY_WALLET.rig01 -p x

REM Official Solvyren SMW/1 Shared Pool
irisminer.exe -a smw16_2048 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01

REM Official Solvyren SMW/1 SOLO Pool (HK regional endpoint)
irisminer.exe -a smw16_2048 -o tls://boot2.solvyren.com:18445 -u YOUR_SVY_WALLET.rig01

REM Offline 10-second GPU benchmark (no pool or wallet required)
irisminer.exe -a smw16_2048 --benchmark 10
```

### Linux (x86_64)

```bash
chmod +x irisminer

# Stratum v1 over TLS
./irisminer -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x

# Official Solvyren SMW/1 Shared Pool
./irisminer -a smw16_2048 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01
```

### HiveOS Custom Miner Flight Sheet

- **Installation URL**: `https://github.com/TravelerNeuer/irisminer/releases/download/v0.2.0/irisminer-0.2.0.tar.gz`
- **Hash algorithm**: `smw16_2048`
- **Wallet and worker template**: `%WAL%.%WORKER_NAME%`
- **Pool URL**: `stratum+ssl://svy.suprnova.cc:8485` (or `stratum+tcp://svy.suprnova.cc:8484`, or `tls://pool.solvyren.com:18444`)
- **Pass**: `x`
- **Extra config arguments (optional)**: `--matmul auto --batch auto`

## Algorithm-Specific Options

```text
--matmul <auto|tensor|dp4a>  Matrix multiplication backend (default: auto)
                             auto   - auto-tunes INT8 Tensor Core vs DP4A at startup
                             tensor - force INT8 Tensor Core (SM 8.0+ required)
                             dp4a   - force coalesced DP4A path (SM 6.1+)
--batch <auto|N>             Nonces per kernel launch per GPU (default: auto = SMs * 256, max 16384)
```

## Benchmarks

All measurements below were collected on **Windows x64** with default auto-tuning (`--matmul auto --batch auto`).

| GPU | Power Limit | `irisminer v0.2.0` Hashrate | Power / Efficiency | Baseline (Same GPU & Power) | Raw Speedup | Net Advantage (after 1% DevFee) |
|---|---:|---:|---:|---|---:|---:|
| **RTX 4070 Ti SUPER** | 255 W | **1.48 MH/s** (`1,477–1,483 kH/s`) | `254.7 W` (`5.81 kH/W`) | Live pool steady-state | — | — |
| **RTX 4070 Ti** | 210 W | **1.24–1.30 MH/s** | `209.6 W` (`6.07–6.18 kH/W`) | Live pool steady-state | — | — |
| **RTX 4070 Ti** | 180 W | **1.24 MH/s** (`1,240.7 kH/s`) | `179.8 W` (`6.90 kH/W`) | `suprminer v1.9.64` (`-a svy`, Windows): `1,089.5 kH/s` (10s) / `1,073.5 kH/s` (median) / `1,010.3 kH/s` (30s total) | **+13.9% to +15.6%** (`+22.8%` vs 30s total) | **+12.7% to +14.4%** (`+21.6%` vs 30s total) |
| **RTX 4060 Laptop** | 60 W | **440 kH/s** (`434–440 kH/s`) | `59.9 W` (`7.33 kH/W`) | Official `Solvyren SMW 1.6.8+`: `402.9 kH/s` (`b=6144`) / `408.1 kH/s` (`b=12288`) | **+7.8% to +9.2%** | **+6.7% to +8.1%** |

### Test Methodology & Notes

1. **Same-GPU ABBA vs `suprminer v1.9.64` (`RTX 4070 Ti @ 180 W`, Windows x64)**:
   - Four alternating live Stratum v1 legs (`A1 -> B1 -> B2 -> A2`) on the exact same GPU and `180 W` power limit (`Driver 591.59`), using the identical `smw16_2048` fused CUDA kernel (`batch=15360`).
   - Efficiency improved by **`+13.3%`** (`6.90` vs `6.09 kH/W`).
   - `suprminer` uses `76,800`-nonce launches (`~65–70 ms/launch`), whereas `irisminer` defaults to `15,360` nonces (`~12 ms/launch`), reducing stale risk on 10-second block switches and avoiding Windows WDDM telemetry stalls.
   - *Fairness note*: `suprminer` release notes state that its Windows builds are compiled without physical GPU testing and tuned primarily on Linux (where its published `RTX 4070 Ti SUPER @ 285 W` rate is `1.49–1.51 MH/s`, `~5.26 kH/W`, compared to our `1.48 MH/s` at `255 W`, `5.81 kH/W`).
2. **Same-GPU vs Official `Solvyren SMW 1.6.8+` (`RTX 4060 Laptop @ 60 W`, Windows x64)**:
   - Direct measurement of the published `irisminer v0.2.0` binary (`439.87 kH/s` 10-second offline benchmark; `434–440 kH/s` live Stratum v1 with `15/15` accepted shares across 7 consecutive blocks) against the official `Solvyren SMW 1.6.8` CUDA kernel (unchanged in `1.6.9+`).
   - Runs natively on Windows with a `1.7 MB` ZIP — no WSL2, Ubuntu container, or Python environment required.
3. **Kernel Parity Verification**:
   - The `RTX 4070 Ti` and `RTX 4070 Ti SUPER` measurements used the identical fused INT8 Tensor Core CUDA kernel shipped in `irisminer v0.2.0` (verified on `RTX 4060 Laptop` to have zero overhead after `v0.2.0` packaging).

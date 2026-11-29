# Solvyren (`SVY`) — `smw16_2048` Guide

[Back to main README](../../README.md)

## Overview

`smw16_2048` implements Solvyren's `SMW-16/2048 v1` matrix proof-of-work for NVIDIA CUDA GPUs (`SM 6.1` through `SM 12.0`).

- **Default DevFee**: `1.00%` time-based mining window (up to 36 seconds per hour, starting after a 15-minute warm-up).
- **Kernels**: Shared-memory fused INT8 Tensor Core (`SM 8.0+`) with coalesced DP4A fallback (`SM 6.1–7.5`).
- **Fast-block tuning**: Auto-batch sizing (`SMs × 256`, capped at `16,384` nonces) keeps kernel launch latency low for SVY's 10-second block cadence.
- **Dual-protocol auto-routing**: The pool URL scheme automatically selects **Stratum v1** or official **`SMW/1`**.
- **Address validation**: Built-in SS58-42 checksum validation prevents mining to mistyped payout addresses.

## Supported Protocols & Pools

### 1. Stratum v1 Pools

| Transport | URL Scheme | Default Port | Example Endpoint |
|---|---|---:|---|
| Stratum v1 over TLS | `stratum+ssl://` | `8485` | `stratum+ssl://svy.suprnova.cc:8485` |
| Stratum v1 over TCP | `stratum+tcp://` | `8484` | `stratum+tcp://svy.suprnova.cc:8484` |

Supports SVY Stratum v1 pools using the 6-parameter `mining.notify` job format (`mining.subscribe`, `mining.authorize`, `mining.set_difficulty`, `mining.notify`, `mining.submit`, verified live on Suprnova). For safety, `client.reconnect` reconnects only to the user-configured pool endpoint.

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
tar -xzf irisminer-0.2.1-linux-x86_64.tar.gz
cd irisminer-0.2.1
chmod +x irisminer

# Stratum v1 over TLS
./irisminer -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x

# Official Solvyren SMW/1 Shared Pool
./irisminer -a smw16_2048 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01
```

### HiveOS Custom Miner Flight Sheet

- **Installation URL**: `https://github.com/TravelerNeuer/irisminer/releases/download/v0.2.1/irisminer-0.2.1.tar.gz`
- **Hash algorithm**: `smw16_2048`
- **Wallet and worker template**: `%WAL%.%WORKER_NAME%`
- **Pool URL**: `stratum+ssl://svy.suprnova.cc:8485` (or `stratum+tcp://svy.suprnova.cc:8484`, or `tls://pool.solvyren.com:18444`)
- **Pass**: `x`
- **Extra config arguments (optional)**: `--matmul auto --batch auto`

## Algorithm-Specific Options

```text
--matmul <auto|tensor|dp4a>  Matrix multiplication backend (default: auto)
                             auto   - auto-tunes INT8 Tensor Core vs DP4A at startup
                             tensor - prefer INT8 Tensor Core (SM 8.0+; falls back to DP4A if unsupported)
                             dp4a   - force coalesced DP4A path (SM 6.1+)
--batch <auto|N>             Nonces per kernel launch per GPU (default: auto = SMs * 256, max 16384)
```

## Reference Hashrates

| GPU | Hashrate | Power |
|---|---:|---:|
| RTX 4070 Ti SUPER | ~1.48 MH/s | ~255 W |
| RTX 4070 Ti | ~1.25 MH/s | ~180 W |
| RTX 4060 Laptop | ~440 kH/s | ~60 W |

*Approximate values measured with default auto-tuning (`--matmul auto --batch auto`). You can test your own GPU locally at any time with `irisminer -a smw16_2048 --benchmark 10`.*

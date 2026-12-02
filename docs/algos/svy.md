# Solvyren (`SVY`) — `smw16_2048` Guide

[Back to main README](../../README.md)

## Overview

`smw16_2048` implements Solvyren's `SMW-16/2048 v1` matrix proof-of-work for NVIDIA CUDA GPUs (`SM 6.1` through `SM 12.0`).

- **Default DevFee**: `1.00%` time-based mining window (up to 36 seconds per hour, starting after a 15-minute warm-up).
- **Kernels**: Shared-memory fused INT8 Tensor Core (`SM 8.0+`) and shared-memory fused DP4A (`SM 6.1–7.5`).
- **4-SMSP wave-aligned auto-batching**: Auto-batching strictly aligns to `4 warps/SM` (`SMs × 128`, targeting `12 warps/SM` up to `65,536` nonces within VRAM budget), keeping all 4 warp schedulers balanced across mid-range and flagship GPUs (including 66–170 SM cards) while keeping per-batch latency around ~15–20 ms.
- **Dual-protocol auto-routing & failover**: The pool URL scheme automatically selects **Stratum v1** or official **`SMW/1`**. Repeat `-o` to define an ordered failover list (mixing protocols is supported).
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
REM Stratum v1 TLS with official SMW/1 failover
irisminer.exe -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01 -p x

REM Stratum v1 over plain TCP
irisminer.exe -a smw16_2048 -o stratum+tcp://svy.suprnova.cc:8484 -u YOUR_SVY_WALLET.rig01 -p x

REM Official Solvyren SMW/1 SOLO Pool (HK regional endpoint)
irisminer.exe -a smw16_2048 -o tls://boot2.solvyren.com:18445 -u YOUR_SVY_WALLET.rig01

REM Optional NVML power limit (run as Administrator; restored cleanly on exit)
irisminer.exe -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x --pl 180

REM Offline 10-second GPU benchmark (no pool or wallet required)
irisminer.exe -a smw16_2048 --benchmark 10
```

### Linux (x86_64)

```bash
tar -xzf irisminer-0.2.2-linux-x86_64.tar.gz
cd irisminer-0.2.2

# Option 1: Edit WALLET in start-svy.sh and run
./start-svy.sh

# Option 2: Run directly with primary + failover pool
./irisminer -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01 -p x
```

### HiveOS Custom Miner Flight Sheet

- **Installation URL**: `https://github.com/TravelerNeuer/irisminer/releases/download/v0.2.2/irisminer-0.2.2.tar.gz`
- **Hash algorithm**: `smw16_2048`
- **Wallet and worker template**: `%WAL%.%WORKER_NAME%`
- **Pool URL**: `stratum+ssl://svy.suprnova.cc:8485` (add a second line such as `tls://pool.solvyren.com:18444` for automatic failover)
- **Pass**: `x`
- **Extra config arguments (optional)**: `--matmul auto --batch auto`

## Algorithm-Specific Options

```text
--matmul <auto|tensor|dp4a>  Matrix multiplication backend (default: auto)
                             auto   - auto-tunes INT8 Tensor Core vs fused DP4A at startup
                             tensor - prefer INT8 Tensor Core (SM 8.0+; falls back to DP4A if unsupported)
                             dp4a   - force shared-memory fused DP4A path (SM 6.1+)
--batch <auto|N>             Nonces per kernel launch per GPU (default: auto = 4-SMSP aligned, max 131072)
--lock-cclock <MHz>          Optional NVML core clock lock (requires admin/root; reset on exit)
--lock-mclock <MHz>          Optional NVML memory clock lock (requires admin/root; reset on exit)
--pl <watts>                 Optional NVML power limit in watts (requires admin/root; restored on exit)
```

## Reference Hashrates

| GPU | Hashrate | Power |
|---|---:|---:|
| RTX 4070 Ti SUPER | ~1.55 MH/s | ~255 W |
| RTX 4070 Ti | ~1.21–1.25 MH/s | ~180 W |
| RTX 4060 Laptop | ~440 kH/s | ~60 W |

*Approximate values measured with default auto-tuning (`--matmul auto --batch auto`). You can test your own GPU locally at any time with `irisminer -a smw16_2048 --benchmark 10`.*

# Nostra (`N`) — `nostra_scrypt` Guide

[Back to main README](../../README.md)

## Overview

`nostra_scrypt` implements Nostra's `scrypt(N=4096, r=8, p=1)` proof-of-work for NVIDIA CUDA GPUs (`SM 6.1` through `SM 12.0`).

- **DevFee**: `3.00%`.
- **Automatic GPU tuning**: Automatically selects batch size per GPU at startup based on available VRAM and `--vram-reserve-mb` (default `1536` MiB).
- **Pool & SOLO support**: Supports HTTPS JSON mining pools (`https://...`) as well as local Nostra SOLO nodes (`http://127.0.0.1:4210`), with repeated `-o` ordered failover.
- **Address validation**: Validates Nostra `0x` + 64 hex character addresses upfront before starting GPU work.

## Supported Protocols & Endpoints

| Mode | URL Scheme | Default Port | Example Endpoint |
|---|---|---:|---|
| Mining Pool (HTTPS JSON) | `https://` | `443` | `https://n-pool.gozero.trade` |
| Mining Pool Backup Port | `https://` | `8443` | `https://n-pool.gozero.trade:8443` |
| Local Nostra SOLO Node | `http://` | `4210` | `http://127.0.0.1:4210` |

*Pool dashboard & payout monitor for GoZero Nostra Pool: https://pool.gozero.trade/N*

## Command-Line Examples

### Windows (x64)

```cmd
REM Pool mining with automatic port failover
irisminer.exe -a nostra_scrypt -o https://n-pool.gozero.trade -o https://n-pool.gozero.trade:8443 -u YOUR_NOSTRA_WALLET.rig01

REM Short algorithm alias (-a nostra or -a N)
irisminer.exe -a nostra -o https://n-pool.gozero.trade -u YOUR_NOSTRA_WALLET.rig01

REM Local Nostra SOLO node
irisminer.exe -a nostra_scrypt -o http://127.0.0.1:4210 -u YOUR_NOSTRA_WALLET.rig01

REM Optional NVML power limit (run as Administrator; restored cleanly on exit)
irisminer.exe -a nostra_scrypt -o https://n-pool.gozero.trade -u YOUR_NOSTRA_WALLET.rig01 --pl 180

REM Offline 10-second GPU benchmark (no pool or wallet required)
irisminer.exe -a nostra_scrypt --benchmark 10
```

### Linux (x86_64)

```bash
tar -xzf irisminer-0.3.0-linux-x86_64.tar.gz
cd irisminer-0.3.0

# Option 1: Edit WALLET in start-nostra.sh and run
./start-nostra.sh

# Option 2: Run directly with primary + failover pool
./irisminer -a nostra_scrypt -o https://n-pool.gozero.trade -o https://n-pool.gozero.trade:8443 -u YOUR_NOSTRA_WALLET.rig01
```

### HiveOS Custom Miner Flight Sheet

- **Installation URL**: `https://github.com/TravelerNeuer/irisminer/releases/download/v0.3.0/irisminer-0.3.0.tar.gz`
- **Hash algorithm**: `nostra_scrypt`
- **Wallet and worker template**: `%WAL%.%WORKER_NAME%`
- **Pool URL**:
  ```text
  https://n-pool.gozero.trade
  https://n-pool.gozero.trade:8443
  ```
- **Extra config arguments (optional)**: `--batch auto`

## Algorithm-Specific Options

```text
--batch <auto|N>             Batch size per GPU (default: auto; rounded down to multiple of 8)
--vram-reserve-mb <n>        Minimum free GPU memory reserve in MiB (default: 1536)
--lock-cclock <MHz>          Optional NVML core clock lock (requires admin/root; reset on exit)
--lock-mclock <MHz>          Optional NVML memory clock lock (requires admin/root; reset on exit)
--pl <watts>                 Optional NVML power limit in watts (requires admin/root; restored on exit)
```

## Reference Hashrates

| GPU | Hashrate | Power |
|---|---:|---:|
| RTX 4070 Ti SUPER | ~84 kH/s | ~250 W |
| RTX 4070 Ti | ~67–73 kH/s | ~220 W |
| RTX 4070 Ti (efficiency cap) | ~58 kH/s | ~170 W |

*Approximate values measured with default auto-tuning (`--batch auto`). You can test your own GPU locally at any time with `irisminer -a nostra_scrypt --benchmark 10`.*

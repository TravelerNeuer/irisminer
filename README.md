# irisminer

High-performance multi-algorithm NVIDIA CUDA GPU miner for Windows, Linux, and HiveOS.

- **Lightweight & self-contained**: Native CUDA Driver API executable (~1.7 MB Windows ZIP / ~3.2 MB static Linux archive, `GLIBC <= 2.31`) — no WSL2, Python, or CUDA Toolkit required.
- **Optimized CUDA kernels**: Fused shared-memory INT8 Tensor Core kernels (`SM 8.0+`) with coalesced DP4A fallback (`SM 6.1–7.5`) and low-latency auto-batching.
- **Transparent DevFee**: Declared upfront in release notes and startup logs; DevFee rounds begin only after a 15-minute warm-up window so short benchmark runs remain unaffected.

## Supported Algorithms

| Algorithm | Coin | DevFee | Supported GPUs | Protocols | Guide |
|---|---|---:|---|---|---|
| `smw16_2048` | Solvyren (`SVY`) | `1.00%` | NVIDIA `SM 6.1`–`SM 12.0` (GTX 10xx/16xx, RTX 20xx–50xx, T4/A100/H100) | Stratum v1 (`stratum+ssl://`, `stratum+tcp://`), Official `SMW/1` (`tls://`) | [SVY Guide](docs/algos/svy.md) |

## Reference Hashrates (`smw16_2048`)

| GPU | Hashrate | Power |
|---|---:|---:|
| RTX 4070 Ti SUPER | ~1.48 MH/s | ~255 W |
| RTX 4070 Ti | ~1.25 MH/s | ~180 W |
| RTX 4060 Laptop | ~440 kH/s | ~60 W |

*Approximate values with default auto-tuning (`--batch auto`). Actual hashrate varies with clocks, power limit, cooling, and driver version.*

## Quick Start

Download the latest archive from [Releases](https://github.com/TravelerNeuer/irisminer/releases/latest) and verify its checksum against `SHA256SUMS`.

### Windows (x64)

```cmd
irisminer.exe -a <algo> -o <pool_url> -u <WALLET.WORKER> -p x
```

Example (`smw16_2048` / SVY on Stratum v1 TLS — see [SVY Guide](docs/algos/svy.md) for TCP and official `SMW/1` endpoints):

```cmd
irisminer.exe -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x
```

### Linux (x86_64)

```bash
chmod +x irisminer
./irisminer -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x
```

## Common Options

Algorithm-specific flags are documented in each coin guide under `docs/algos/`.

```text
-a, --algo <name>          Algorithm name or coin ticker (use --list-algos)
-o, --pool <url>           Pool URL (scheme selects protocol automatically)
    --tls-ca <path>        Optional custom PEM CA certificate file for TLS verification
-u, --user <wallet.worker> Payout wallet and optional worker name
-p, --pass <password>      Pool password for Stratum v1 (default: x)
    --wallet <addr>        Payout wallet address (alternative to -u)
-w, --worker <name>        Worker name (default: hostname)
-d, --devices <list>       GPU index list: "all" (default) or "0,1,2"
    --batch <auto|N>       Batch size per GPU (default: auto)
    --api-port <port>      Local read-only HTTP JSON stats on 127.0.0.1:<port> (0 = disabled)
    --api-bind <host>      Loopback bind host (127.0.0.1 or localhost only)
    --list-algos           List supported algorithms and DevFee rates
    --list-devices         Detect and list available NVIDIA CUDA GPUs
    --self-test            Verify GPU math bit-exactness against reference vectors
    --benchmark [sec]      Run an offline GPU benchmark (1..120s, default 5s)
    --probe-pool           Verify transport + pool protocol handshake and exit
-v, --version              Print version information
-h, --help                 Show help message
```

## HiveOS Custom Miner

1. Copy the **`irisminer-<version>.tar.gz`** URL from [Releases](https://github.com/TravelerNeuer/irisminer/releases/latest) (e.g., `irisminer-0.2.0.tar.gz`).
2. In your HiveOS Flight Sheet, select **Custom** miner and paste the URL into **Installation URL** (name `irisminer` and version are auto-detected).
3. Set **Hash algorithm** (e.g., `smw16_2048`), **Wallet and worker template** (`%WAL%.%WORKER_NAME%`), **Pool URL**, and **Pass** (`x`).
4. Add any optional algorithm flags in **Extra config arguments** (see the corresponding guide in `docs/algos/`).

## Requirements & Verification

- **NVIDIA Drivers**:
  - `SM 6.1`–`SM 9.0` (GTX 10xx/16xx, RTX 20xx/30xx/40xx, T4/V100/A100/H100): built with CUDA 12.2 (PTX 8.2) — requires Driver **R535+** (Linux `>= 535.x` / Windows `>= 536.x`).
  - `SM 10.0` / `SM 12.0` (Blackwell RTX 50xx / B200): native CUDA 12.8 CUBINs — requires Driver **R570+**.
- **Linux Compatibility**: Statically linked C++ runtime and OpenSSL (`GLIBC <= 2.31` — verified on Ubuntu 20.04, Ubuntu 22.04, Debian 12, and Ubuntu 24.04).
- **Checksums**: Always verify downloaded archives against the published `SHA256SUMS` file before running.

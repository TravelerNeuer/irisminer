# irisminer

High-performance multi-algorithm NVIDIA CUDA GPU miner for Windows and Linux / HiveOS.

## Supported Algorithms

| Algorithm | Coin | Default DevFee | Supported GPUs | Notes |
|---|---|---|---|---|
| `smw16_2048` | Solvyren (`SVY`) | `1.00%` | NVIDIA CUDA `SM 6.1` – `SM 12.0` (GTX 10xx / 16xx / RTX 20xx / 30xx / 40xx / 50xx / T4 / A100 / H100) | Native CUDA Driver API (no WSL2 / Python / CUDA Toolkit required), fused shared-memory INT8 Tensor Core (`SM 8.0+`) with coalesced DP4A fallback (`SM 6.1–7.5`), multi-GPU support, **dual-protocol pool client**: standard **Stratum v1** (`stratum+ssl://` & `stratum+tcp://`) plus official **`SMW/1`** (`tls://` shared `:18444`, SOLO `:18445`, and regional HK/US/EU endpoints) |

> **Driver Requirements**:
> - `SM 6.1` – `SM 9.0` (GTX 10xx / 16xx, RTX 20xx / 30xx / 40xx, T4 / V100 / A100 / H100): built with CUDA 12.2 (ELF ABI 7, PTX 8.2) — requires NVIDIA Driver **R535+** (Linux `>= 535.x` / Windows `>= 536.x`).
> - `SM 10.0` / `SM 12.0` (Blackwell RTX 50xx / B200): native CUDA 12.8 CUBINs (ELF ABI 8) — requires NVIDIA Driver **R570+**.
>
> **Transparent DevFee Policy**: Every algorithm's DevFee is declared upfront in the release notes and startup console output. DevFee rounds begin only after a 15-minute warm-up window so short benchmark runs remain unaffected.

## Quick Start

### Windows (x64)

No WSL2, Ubuntu, or CUDA Toolkit installation is required — only an NVIDIA display driver matching your GPU generation.

```cmd
REM Standard Stratum v1 TLS pool (e.g. Suprnova)
irisminer.exe -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x

REM Standard Stratum v1 plain TCP pool
irisminer.exe -a smw16_2048 -o stratum+tcp://svy.suprnova.cc:8484 -u YOUR_SVY_WALLET.rig01 -p x

REM Official SMW/1 TLS pool
irisminer.exe -a smw16_2048 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01
```

### Linux (x86_64)

Statically linked against C++ runtime and OpenSSL (`GLIBC <= 2.31` — verified on Ubuntu 20.04, Ubuntu 22.04, Debian 12, and Ubuntu 24.04).

```bash
chmod +x irisminer
./irisminer -a smw16_2048 -o stratum+ssl://svy.suprnova.cc:8485 -u YOUR_SVY_WALLET.rig01 -p x
```

### Protocol Routing & Pool Examples

`irisminer` automatically selects the wire protocol from your pool URL scheme:

- **Stratum v1 over TLS** (`stratum+ssl://`, default port `:8485`): e.g. `stratum+ssl://svy.suprnova.cc:8485` (any standard SVY Stratum v1 pool)
- **Stratum v1 over TCP** (`stratum+tcp://`, default port `:8484`): e.g. `stratum+tcp://svy.suprnova.cc:8484`
- **Official SMW/1 over TLS** (`tls://`, default port `:18444`):
  - Unified Shared: `tls://pool.solvyren.com:18444` (SOLO: `:18445`)
  - Europe (DE) Shared: `tls://pool-eu.solvyren.com:18444` (SOLO: `:18445`)
  - Hong Kong (HK) Shared: `tls://boot2.solvyren.com:18444` (SOLO: `:18445`) — official trust anchor built-in
  - United States (US) Shared: `tls://boot3.solvyren.com:18444` (SOLO: `:18445`) — official trust anchor built-in

### Common Options

```text
-a, --algo <name>          Algorithm name or coin ticker (use --list-algos)
-o, --pool <url>           Pool URL (stratum+ssl://, stratum+tcp://, or tls://)
    --tls-ca <path>        Optional custom PEM CA certificate file for TLS verification
-u, --user <wallet.worker> Payout wallet (SS58-42 checksum verified) and optional worker name
-p, --pass <password>      Pool password for Stratum v1 (default: x)
    --wallet <addr>        Payout wallet address (alternative to -u)
-w, --worker <name>        Worker name (default: hostname)
-d, --devices <list>       GPU index list: "all" (default) or "0,1,2"
    --batch <auto|N>       Batch size per GPU (default: auto)
    --matmul <auto|tensor|dp4a>  Matrix backend for smw16_2048 (default: auto)
    --api-port <port>      Enable local read-only HTTP JSON stats on 127.0.0.1:<port> (0 = disabled)
    --api-bind <host>      Loopback bind host (127.0.0.1 or localhost only)
    --list-algos           List supported algorithms and DevFee rates
    --list-devices         Detect and list available NVIDIA CUDA GPUs
    --self-test            Verify GPU math bit-exactness against reference vectors
    --benchmark [sec]      Run an offline GPU benchmark (1..120s, default 5s)
    --probe-pool           Verify transport + pool protocol handshake and exit
-v, --version              Print version information
-h, --help                 Show help message
```

## HiveOS Custom Miner Integration

1. Copy the **`irisminer-<version>.tar.gz`** release archive URL (for example `irisminer-0.2.0.tar.gz`).
2. In HiveOS Flight Sheet, select **Custom** miner and paste the archive URL as **Installation URL** (HiveOS automatically parses miner name `irisminer` and version `0.2.0`).
3. Set **Hash algorithm** to `smw16_2048` (or leave blank / Custom), **Wallet and worker template** to `%WAL%.%WORKER_NAME%`, **Pool URL** to `stratum+ssl://svy.suprnova.cc:8485` (or `stratum+tcp://` / `tls://`), and **Pass** to `x`.
4. Optional extra config arguments: `--matmul auto --batch auto`.

## Verification

Always verify downloaded archives against the published `SHA256SUMS` file before running.

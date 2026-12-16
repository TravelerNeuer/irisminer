# irisminer

High-performance NVIDIA CUDA GPU miner for Windows, Linux, and HiveOS (`v0.3.0` supports Solvyren `SVY` and Nostra `N`).

- **Lightweight & self-contained**: Native CUDA Driver API executable (~1.3 MB Windows ZIP / ~2.9 MB static Linux archive, `GLIBC <= 2.31`) — no WSL2, Python, or CUDA Toolkit required.
- **Optimized NVIDIA CUDA support**: Native CUDA kernels covering `SM 6.1`–`SM 12.0` (GTX 10xx/16xx through RTX 50xx) with automatic per-GPU tuning at startup.
- **Pool failover & optional GPU tuning**: Repeat `-o` for ordered failover across supported pools; optional NVML `--pl`, `--lock-cclock`, and `--lock-mclock` flags restore limits cleanly on exit.
- **Transparent DevFee**: Declared upfront per coin in `--list-algos` and startup logs (`1.00%` for `SVY`, `3.00%` for `N`).

## Supported Coins & Algorithms

| `-a` Argument | Coin | Algorithm | DevFee | Supported GPUs | Protocols | Guide |
|---|---|---|---:|---|---|---|
| `nostra` or `N` (`nostra_scrypt`) | Nostra (`N`) | Scrypt(4096,8,1) | `3.00%` | NVIDIA `SM 6.1`–`SM 12.0` (GTX 10xx/16xx, RTX 20xx–50xx, T4/A100/H100) | HTTPS JSON Pool (`https://`), Local SOLO Node (`http://`) | [Nostra Guide](docs/algos/nostra.md) |
| `svy` (`smw16_2048`) | Solvyren (`SVY`) | SMW-16/2048 | `1.00%` | NVIDIA `SM 6.1`–`SM 12.0` (GTX 10xx/16xx, RTX 20xx–50xx, T4/A100/H100) | Stratum v1 (`stratum+ssl://`, `stratum+tcp://`), Official `SMW/1` (`tls://`) | [SVY Guide](docs/algos/svy.md) |

## Reference Hashrates

| Coin | GPU | Hashrate | Power |
|---|---|---:|---:|
| Nostra (`-a nostra`) | RTX 4070 Ti SUPER | ~84 kH/s | ~250 W |
| Nostra (`-a nostra`) | RTX 4070 Ti | ~66–73 kH/s | ~170–220 W |
| Solvyren (`-a svy`) | RTX 4070 Ti SUPER | ~1.55 MH/s | ~255 W |
| Solvyren (`-a svy`) | RTX 4070 Ti | ~1.21–1.25 MH/s | ~180 W |
| Solvyren (`-a svy`) | RTX 4060 Laptop | ~440 kH/s | ~60 W |

*Approximate values with default auto-tuning (`--batch auto`). Actual hashrate varies with clocks, power limit, cooling, and driver version.*

## Quick Start

Download the latest archive from [Releases](https://github.com/TravelerNeuer/irisminer/releases/latest) and verify its checksum against `SHA256SUMS`.

### Windows (x64)

Extract the ZIP archive, edit `start-nostra.bat` or `start-svy.bat` with your wallet address, or run directly:

```cmd
REM Nostra (N) — "-a nostra" or "-a N"
irisminer.exe -a nostra -o https://n-pool.gozero.trade -o https://n-pool.gozero.trade:8443 -u YOUR_NOSTRA_WALLET.rig01

REM Solvyren (SVY)
irisminer.exe -a svy -o stratum+ssl://svy.suprnova.cc:8485 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01 -p x
```

### Linux (x86_64)

```bash
tar -xzf irisminer-0.3.0-linux-x86_64.tar.gz
cd irisminer-0.3.0
# Edit WALLET in start-nostra.sh or start-svy.sh and launch, or run directly:
./irisminer -a nostra -o https://n-pool.gozero.trade -o https://n-pool.gozero.trade:8443 -u YOUR_NOSTRA_WALLET.rig01
./irisminer -a svy -o stratum+ssl://svy.suprnova.cc:8485 -o tls://pool.solvyren.com:18444 -u YOUR_SVY_WALLET.rig01 -p x
```

## Common Options

Algorithm-specific flags are documented in each coin guide under `docs/algos/`.

```text
-a, --algo <name>          Algorithm name or coin ticker (use --list-algos)
-o, --pool <url>           Pool/node URL (repeat -o for ordered failover; supports
                           stratum+ssl://, stratum+tcp://, tls://, https://, http://)
    --tls-ca <path>        Optional custom PEM CA certificate file for TLS verification
-u, --user <wallet.worker> Payout wallet and optional worker name
-p, --pass <password>      Pool password for Stratum v1 (default: x)
    --wallet <addr>        Payout wallet address (alternative to -u)
-w, --worker <name>        Worker name (default: hostname)
-d, --devices <list>       GPU index list: "all" (default) or "0,1,2"
    --batch <auto|N>       Batch size per GPU (default: auto, 1..131072)
    --vram-reserve-mb <n>  Minimum free GPU memory in MiB (256..16384, default 1536)
    --lock-cclock <MHz>    Optional NVML GPU core clock lock (100..4000 MHz, admin/root)
    --lock-mclock <MHz>    Optional NVML GPU memory clock lock (100..25000 MHz, admin/root)
    --pl <watts>           Optional NVML GPU power limit (30..1000 W, restored on exit)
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

1. Copy the **`irisminer-<version>.tar.gz`** URL from [Releases](https://github.com/TravelerNeuer/irisminer/releases/latest) (e.g., `irisminer-0.3.0.tar.gz`).
2. In your HiveOS Flight Sheet, select **Custom** miner and paste the URL into **Installation URL** (name `irisminer` and version are auto-detected).
3. Set **Hash algorithm** (e.g., `nostra` or `svy`), **Wallet and worker template** (`%WAL%.%WORKER_NAME%`), **Pool URL** (one or more lines for automatic failover), and **Pass** (`x`).
4. Add any optional algorithm or tuning flags in **Extra config arguments** (see the corresponding guide in `docs/algos/`).

## Requirements, Verification & Notices

- **NVIDIA Drivers**:
  - `SM 6.1`–`SM 9.0` (GTX 10xx/16xx, RTX 20xx/30xx/40xx, T4/V100/A100/H100): NVIDIA Driver **R535+** recommended.
  - `SM 10.0` / `SM 12.0` (Blackwell RTX 50xx / B200): NVIDIA Driver **R570+** recommended.
- **Linux Compatibility**: Statically linked C++ runtime and OpenSSL 1.1.1f (`GLIBC <= 2.31` — verified on Ubuntu 20.04, Ubuntu 22.04, Debian 12, and Ubuntu 24.04).
- **Checksums**: Always verify downloaded archives against the published `SHA256SUMS` file before running.
- **Third-Party Notices**: Linux and HiveOS static releases include software developed by the OpenSSL Project for use in the OpenSSL Toolkit (https://www.openssl.org/) and cryptographic software written by Eric Young (`eay@cryptsoft.com`). See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).

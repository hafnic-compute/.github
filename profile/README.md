<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hafnic-compute/.github/main/assets/banner-light.svg">
    <img src="https://raw.githubusercontent.com/hafnic-compute/.github/main/assets/banner.svg" alt="Hafnic Compute — Bare-metal execution plane for autonomous compute" width="100%" />
  </picture>
</p>

**Hafnic Compute** builds **Hyperion**, a clean-sheet `x86_64` capability exokernel written in C23. It isolates untrusted native ELF64 and AOT WASI workloads in hardware Ring-3 sandboxes — for RL and eval verifier fleets, AI-for-science and math verifiers, and air-gapped teams that need an auditable Ring-0 TCB.

Two products sit under one parent.

| Product | Role |
| :--- | :--- |
| **Personal Compute Box** | Open-source single-node wedge: kernel, `HBP`, `libwasi`, `hypctl`, bootable x86 ISO/USB, and a thin RPC SDK. |
| **Hyperion Fabric** | Commercial multi-node agent sandbox infrastructure. Bare-metal execution cluster beside GPU training and inference racks. |

Horizon 1 stays native ELF64 + AOT WASI. It does not contest general Python/bash/Chrome coding-agent sandboxes.

### Measured on `blackbox` (`i5-13600KF`, 20T @ `5.29 GHz` HWP)

| Metric | Result |
| :--- | :--- |
| Ring-0 TCB | **9,251 LoC** (`7,815` excl. headers — auditable `< 10k`) |
| Idle RAM | **1.89 MiB** — 664× smaller than Ubuntu 26.04.1 Server / Linux 7.0.0-30-generic |
| Local p50 cold start | **0.52–0.76 ms** (`82.6×` faster than Firecracker, `229×` faster than Docker) |
| 10,000-job RL verifier (C23, encrypted 2.5GbE LAN) | **49,785.6 jobs/sec** (`0.201 s` total, `p99=2.60 ms`, `10,000/10,000` verified, **0 B** leaked) |
| 10,000-job RL verifier (Rust `std` WASI, encrypted LAN) | **7,573.0 jobs/sec** (`1.320 s` total, `argv[1]` + `/etc/passwd` denied, **0 B** leaked) |
| Uncached single-job 2.5GbE AEAD LAN | **29.02 ms** (Step 5 baseline) |
| Parallel sandbox density | **76.0 KiB** (16-way baseline) · **256** simultaneous live domains at **84.0 KiB**, **0 B** leaked |
| Zero-syscall IPC | **39.6M msg/s** (`25 ns/msg`) |

Public materials: [hafnic.com](https://hafnic.com)

<sub>HAFNIC COMPUTE · HYPERION EXECUTION PLANE</sub>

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

### Measured on `blackbox` (`i5-13600KF`, 20T / 16 Compute Cores @ `5.29 GHz` HWP)

| Metric | Result |
| :--- | :--- |
| Ring-0 TCB | **9,251 LoC** (`7,815` excl. headers — auditable `< 10k`) |
| Idle RAM | **1.89 MiB** (v0.1) / **3.93 MiB** (Phase 2A) — **680×** smaller than headless Ubuntu 26.04.1 Server (`1,286.3 MiB`) |
| 10,000-job 3-SAT RL verifier (C23, encrypted 2.5GbE LAN) | **49,785.6 jobs/sec** (`0.201 s`, `p99=2.60 ms`, `10,000/10,000` verified, **0 B** leak) — **8.3×** faster than local unsandboxed Linux (`6,003/s`), **11.3×** faster than Wasmtime AOT (`4,393/s`), **194×** faster than Firecracker `v1.18.0` `LoadSnapshot` (`257/s`), **353×** faster than Docker (`141/s`), **458×** faster than Unikraft `v0.21.0` KVM (`109/s`) |
| 10,000-job 3-SAT RL verifier (Rust `std` WASI, encrypted LAN) | **7,573.0 jobs/sec** (`1.320 s`, `argv[1]` + `/etc/passwd` denied, **0 B** leak) — **1.26×** faster than local unsandboxed Linux · **1.72×** faster than local Wasmtime AOT |
| Real-world RLVR demo (Rust `std` symbolic math GRPO + 6/6 hostile suite) | **7,670.7 jobs/sec** (`5,000/5,000` AST math rollouts in `0.652 s`, `p99=11.09 ms`, `/etc/passwd` `ENOTCAPABLE`, **0 B** leak) — **1.28×** faster than unsandboxed Linux · `6/6` attacks (`while(1)` EDF hog w/ same-core benign `0.30–0.33 ms`, Ring-0 `#PF`, WASM OOB, `CSpace` escalation) contained |
| Local pre-staged spawn (`p50`) | **0.34–0.76 ms** (`55.2×` faster than Firecracker `v1.18.0` `LoadSnapshot`, `89.2×` faster than Cold Boot, `171×` faster than Unikraft KVM, `214×` faster than Docker) |
| Parallel sandbox density | **76.0 KiB** (16-way) · **256** live domains at **84.0 KiB**, **0 B** leak — **22.2×** denser than Firecracker `v1.18.0` `LoadSnapshot` (`1.65 MiB` PSS) · **95.5×** denser than Unikraft KVM (`7.09 MiB` PSS) |
| Zero-syscall IPC | **39.6M msg/s** (`25 ns/msg`) |

Public materials: [hafnic.com](https://hafnic.com)

<sub>HAFNIC COMPUTE · HYPERION EXECUTION PLANE</sub>

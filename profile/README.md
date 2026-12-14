<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hafnic-compute/.github/main/assets/banner-light.svg">
    <img src="https://raw.githubusercontent.com/hafnic-compute/.github/main/assets/banner.svg" alt="Hafnic Compute — Bare-metal sandboxes for frontier RL & eval fleets." width="100%" />
  </picture>
</p>

**Hafnic Compute** builds **Hyperion**, a clean-sheet `x86_64` capability exokernel written in C23. It isolates untrusted native ELF64 and AOT WASI workloads in hardware Ring-3 sandboxes — for RL and eval verifier fleets, AI-for-science and math verifiers, and air-gapped teams that need an auditable Ring-0 TCB.

Two products sit under one parent.

| Product | Role |
| :--- | :--- |
| **Personal Compute Box** | Open-source single-node wedge: kernel, `HBP`, `libwasi`, `hypctl`, bootable x86 ISO/USB, and a thin RPC SDK. |
| **Hyperion Fabric** | Commercial multi-node bare-metal execution cluster for RL/eval verifier fleets, beside GPU training and inference racks. |

Horizon 1 stays native ELF64 + AOT WASI. It does not contest general Python/bash/Chrome coding-agent sandboxes.

### Measured on `blackbox` (`i5-13600KF`, 20T / 16 Compute Cores @ `5.29 GHz` HWP)

| Metric | Result |
| :--- | :--- |
| Ring-0 TCB | **9,251 LoC** (`7,815` excl. headers — auditable `< 10k`) |
| Idle RAM | **1.89 MiB** (v0.1) / **3.93 MiB** (Phase 2A) — **680×** smaller than headless Ubuntu 26.04.1 Server (`1,286.3 MiB`) |
| RL-verifier throughput | **49,785.6 jobs/s**: 10,000 seeded 3-SAT rollouts, 16 cores, encrypted 2.5GbE. **8.3×** unsandboxed local Linux `fork+exec` and **11.3×** Wasmtime 48 AOT, same 10,000 rollouts. |
| 10,000-job 3-SAT RL verifier (Rust `std` WASI, encrypted LAN) | **7,573.0 jobs/sec** (`1.320 s`, `argv[1]` + `/etc/passwd` denied, **0 B** leak) — **1.26×** faster than unsandboxed local Linux `fork+exec` · **1.72×** faster than local Wasmtime AOT |
| Real-world RLVR demo (Rust `std` symbolic math GRPO + 6/6 hostile suite) | **7,670.7 jobs/sec** (`5,000/5,000` AST math rollouts in `0.652 s`, `p99=11.09 ms`, `/etc/passwd` `ENOTCAPABLE`, **0 B** leak) — **1.28×** faster than unsandboxed local Linux `fork+exec` · `6/6` attacks (`while(1)` EDF hog w/ same-core benign `0.30–0.33 ms`, Ring-0 `#PF`, WASM OOB, `CSpace` escalation) contained |
| Local pre-staged spawn (`p50`) | **0.34–0.76 ms** (`55.2×` faster than Firecracker `v1.18.0` `LoadSnapshot`, `89.2×` faster than Cold Boot, `171×` faster than Unikraft KVM, `214×` faster than Docker) |
| Parallel sandbox density | **76.0 KiB** (16-way) · **256** live domains at **84.0 KiB**, **0 B** leak — **22.2×** denser than Firecracker `v1.18.0` `LoadSnapshot` (`1.65 MiB` PSS) · **95.5×** denser than Unikraft KVM (`7.09 MiB` PSS) |
| Zero-syscall IPC | **39.6M msg/s** (`25 ns/msg`) |

<sub>Firecracker v1.18.0, Docker and Unikraft comparisons use 256 or 64 rollouts. See BENCHMARKS.md §5 for full caveats.</sub>

Public materials: [hafnic.com](https://hafnic.com)

<sub>HAFNIC COMPUTE · HYPERION EXECUTION PLANE</sub>

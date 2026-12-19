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
| **Personal Compute Box** | Single-node wedge: kernel, `HBP`, `libwasi`, `hypctl`, bootable x86 ISO/USB, and a thin RPC SDK. |
| **Hyperion Fabric** | Commercial multi-node bare-metal execution cluster for RL/eval verifier fleets, beside GPU training and inference racks. |

Horizon 1 stays native ELF64 + AOT WASI. It does not contest general Python/bash/Chrome coding-agent sandboxes.

### Measured on `blackbox` (`i5-13600KF`, 20T / 16 Compute Cores `P04..E19` @ `5.29 GHz` HWP)

| Metric | Result |
| :--- | :--- |
| Ring-0 TCB | **11,804 LoC** (`10,008` excl. headers — auditable `< 12k`) |
| Idle RAM | **1.89 MiB** (v0.1) / **4.20 MiB** (P1 v0.2 final) — **680×** smaller than headless Ubuntu 26.04.1 Server (`1,286.3 MiB`; **307×** vs. P1 v0.2) |
| Cold-template 10k 3-SAT (Native C23, encrypted 2.5GbE LAN) | **80,278.9 jobs/s** (`0.125 s`, `12.5 µs/job`, `p50=1.49 ms`, `p99=1.67 ms`, **0 B** leak) — **13.4×** faster than unsandboxed local Linux `fork+exec` (`6,002.6 jobs/s`), **18.3×** faster than local Wasmtime 48 AOT (`4,393.3 jobs/s`), **312×** faster than Firecracker `v1.18.0` `LoadSnapshot` |
| Cold-template 10k 3-SAT (Rust `std` WASI, encrypted 2.5GbE LAN) | **49,865.0 jobs/s** (`0.201 s`, `argv[1]` + `/etc/passwd` denied, **0 B** leak) — **8.3×** faster than unsandboxed local Linux `fork+exec`, **11.4×** faster than local Wasmtime AOT, **194×** faster than Firecracker `v1.18.0` `LoadSnapshot` |
| Real-world RLVR demo (Rust `std` symbolic math GRPO) | **47,593.5 jobs/s** (`5,000/5,000` AST math rollouts in `0.105 s`, `p99=1.80 ms`, `/etc/passwd` `ENOTCAPABLE`, **0 B** leak); contained all 4 hostile cases in our test suite (EDF hog, Ring-0 `#PF`, WASM OOB, `CSpace` escalation); 2 benign controls graded correctly. |
| Warm snapshot-reset engine (`HBP v1.2`, 16 warm slots, **0 B** leak) | On-box `WARM_BENCH`: C23 **2,236,136.0 jobs/s** (`0.447 µs/job`) · Rust `std` WASI **1,069,862.0 jobs/s** (`0.935 µs/job`, identical hash to C23) · `4 MiB` (`1,024`-page) Hybrid CoW **1,000,000.0 jobs/s** (`1.0 µs/job`, 40-page hostile spray quarantined, **0 B** leak). Encrypted 2.5GbE LAN warm `p50`: `0.391 ms` C23 / `0.518 ms` Rust WASI / `0.525 ms` GRPO; deterministic SHA-256 receipts (`det=True, verified=True`). |
| Local pre-staged spawn (`p50`) | **0.34–0.76 ms** (`55.2×` faster than Firecracker `v1.18.0` `LoadSnapshot`, `89.2×` faster than Cold Boot, `171×` faster than Unikraft KVM, `214×` faster than Docker) |
| Parallel sandbox density | **76.0 KiB** (16-way) · **256** live domains at **84.0 KiB**, **0 B** leak — **22.2×** denser than Firecracker `v1.18.0` `LoadSnapshot` (`1.65 MiB` PSS) · **95.5×** denser than Unikraft KVM (`7.09 MiB` PSS) |

<sub>Firecracker v1.18.0, Docker and Unikraft comparisons use 256 or 64 rollouts. See the Methodology, Fairness Notes & Explicit Caveats section of BENCHMARKS.md.</sub>

Public materials: [hafnic.com](https://hafnic.com)

<sub>HAFNIC COMPUTE · HYPERION EXECUTION PLANE</sub>

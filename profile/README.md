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

### Measured on `blackbox` (`i5-13600KF`)

| Metric | Result |
| :--- | :--- |
| Ring-0 TCB | **9,108 LoC** (auditable) |
| Idle RAM | **1.89 MiB** — 664× smaller than Ubuntu 26.04.1 Server / Linux 7.0.0-30-generic |
| Local p50 cold start | **0.52–0.76 ms** |
| 2.5GbE AEAD LAN | **29.02 ms** |
| Sandbox | **76.0 KiB**, **0 B** leaked |
| IPC | **39.6M msg/s** |

Public materials: [hafnic.com](https://hafnic.com)

<sub>HAFNIC COMPUTE · Hf · 72</sub>

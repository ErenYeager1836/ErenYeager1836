# Nithishvelan M

**Application Security & Runtime Security Engineer** building low-level **C++ systems & game-engine architecture** on the side · Chennai, India

Two tracks: Linux/eBPF runtime security and SAST/secret-scanning tooling in Python/Rust/C++ — and real-time C++ systems programming (networking engines, ECS game architecture, KV stores). Open to **Application Security**, **Product Security**, **DevSecOps/Cloud Security**, and **C++ Systems / Game Engine Programming** roles.

Contact: [mnithishvelan@gmail.com](mailto:mnithishvelan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nithishvelan-m-096847263/) · [HackerOne](https://hackerone.com/erenyeager94) · [Bugcrowd](https://bugcrowd.com/erenyeager94) · [Intigriti](https://app.intigriti.com/researcher/profile/erenyeager94)

---

## Flagship Project

- **[culprit](https://github.com/ErenYeager1836/culprit)** *(Rust)* — Cross-platform resource-monitoring and host-security CLI/GUI: ranks processes by CPU/disk-IO/memory with plain-English explanations, detects suspicious/masquerading/miner-pattern processes, correlates "hides when a monitor opens" evasion via a continuous daemon, cross-checks for kernel-level process hiding, audits persistence mechanisms (systemd/cron/autostart), and exports Prometheus metrics — plus a native `egui` desktop GUI with system tray, and a Windows port of the core ranking engine verified on real Windows CI. Every detection layer documents what it honestly cannot prove, rather than overclaiming. Prebuilt binaries via GitHub Releases.

---

## Featured Security Projects

- **[minirun](https://github.com/ErenYeager1836/minirun)** *(Rust, eBPF/C)* — From-scratch rootless Linux container runtime and eBPF active-defense sandbox.
  Implements 6 Linux namespaces, Cgroups v2 resource quotas (`memory.max`, `cpu.max`, `pids.max`), pure-Rust Seccomp-BPF syscall filtering (`clone3` fallback), and ring-buffered eBPF tracepoints (`execve`, `connect`, `open*`, `dup2/3`) that correlate reverse-shell stdio redirection and terminate offending containers via `cgroup.kill`, with measured syscall overhead benchmarks. Correctly dual-licensed (MIT userspace / MIT+GPL-2.0 eBPF) to satisfy kernel verifier requirements for GPL-restricted helpers.
- **[ast-guard](https://github.com/ErenYeager1836/ast-guard)** *(Python)* — AST-based Static Application Security Testing (SAST) scanner and reusable GitHub Action (`ErenYeager1836/ast-guard@v1`).
  Uses `ast.NodeVisitor` traversal to avoid regex comment/docstring false positives and emits OASIS **SARIF 2.1.0** output for GitHub Code Scanning PR gates.
- **[secure-api](https://github.com/ErenYeager1836/secure-api)** *(Python, FastAPI)* — Hardened REST API demonstrating defensive engineering: Argon2id password hashing, JWT authentication, anti-IDOR ownership checks, rate limiting, `THREAT_MODEL.md`, Bandit/flake8 CI gates, and a 28-test pytest suite.
- **[secret-scanner](https://github.com/ErenYeager1836/secret-scanner)** *(Python)* — Filesystem and Git commit-history secret scanner combining regex signatures with Shannon entropy heuristics (`H >= 3.2`) and mandatory output masking. Verified with 48 automated tests across a Python 3.10–3.13 CI matrix.
- **[solidity-security-labs](https://github.com/ErenYeager1836/solidity-security-labs)** *(Solidity, Foundry)* — Runnable labs on smart contract bugs (reentrancy, access control, share-inflation rounding). Each has a vulnerable contract, an exploit, a fix and tests, with CI running `forge test`. Learning project, not audit findings.
- **[reconflow](https://github.com/ErenYeager1836/reconflow)** *(Python, PyPI)* — Attack-surface reconnaissance CLI (`pip install reconflow`) combining subdomain discovery, wildcard DNS filtering, and live HTTP probing with structured JSON/Markdown reporting.

---

## Featured Systems & Game-Engine Projects

- **[game-dev-labs](https://github.com/ErenYeager1836/game-dev-labs)** *(C++17)* — Core game engine architecture portfolio: sparse-set ECS with entity recycling, 2D physics (SAT collision, impulse + friction solver), A*/procedural generation (BSP + cellular automata), fixed-timestep loop with interpolation, and a hierarchical FSM. Full suite verified clean under ASan/UBSan; CI runs a dedicated sanitizer job on every push.
- **[subtick](https://github.com/ErenYeager1836/subtick)** *(C++20)* — Zero-dependency reliable UDP game networking engine with sub-tick input precision and delta compression, built for low-latency multiplayer.
- **[tinykv](https://github.com/ErenYeager1836/tinykv)** *(C++20)* — Minimal Redis-compatible key-value server: single-threaded epoll event loop, custom open-addressing hash table, and a slab allocator, built from scratch for Linux.
- **[asciiforge](https://github.com/ErenYeager1836/asciiforge)** *(C++17)* — ASCII terminal game engine with a double-buffered diff renderer, fixed-timestep loop, tile-map loader, and grid collision. Builds warning-clean under `-Wall -Wextra -Wpedantic -Werror` with full ASan/UBSan coverage.
- **[build-your-own-kafka](https://github.com/ErenYeager1836/build-your-own-kafka)** *(Java)* — Kafka-like distributed message broker: custom binary TCP protocol, commit-log indexing, and ZooKeeper-based consensus.
- **[miniraft](https://github.com/ErenYeager1836/miniraft)** *(Go)* — Raft consensus from the original paper: leader election, log replication with conflict-based fast backtracking, the Figure-8 commit-index safety rule, and persistence across simulated restarts, tested over a simulated unreliable network (delay/drop/partition) rather than direct in-process calls. `go test -race` clean, including a 5-node partition/split-brain test.
- **[minilsm](https://github.com/ErenYeager1836/minilsm)** *(Rust)* — LSM-tree storage engine: WAL-backed memtable, block-based SSTables with sparse indexing and bloom filters, newest-wins reads with tombstone handling, and compaction — a different storage-engine design from `tinykv`'s hash table. Fuzz-tested against a `HashMap` reference model; Criterion benchmarks show compaction's real read-amplification win (29µs → 8µs point lookups). `#![forbid(unsafe_code)]`.

---

## Upstream Open-Source Contributions

- **[boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5)** *(C++)*: **58 merged PRs** covering system module exports (`sceSysmoduleIsLoadedInternal`, `#6823`), FreeBSD math/libc correctness (`tgammaf`, `#7876`), dialog state validation, and guest test suites (`#7486`, `#7483`, `#7482`).
- **[ValveSoftware/gamescope](https://github.com/ValveSoftware/gamescope)** *(C++/Vulkan)*: Merged allocation-failure handling in `vulkan_create_flat_texture` ([`#2483`](https://github.com/ValveSoftware/gamescope/pull/2483)); additional PipeWire NV12 (`#2502`) and Wayland constraint (`#2501`) PRs under review.
- **[doitsujin/dxvk](https://github.com/doitsujin/dxvk)** *(C++/Vulkan)*: Merged `D3DKMTAcquireKeyedMutex` null-timeout fix on `INFINITE` waits ([`#5986`](https://github.com/doitsujin/dxvk/pull/5986)).
- **Linux Kernel (`drivers/staging/iio/impedance-analyzer/ad5933.c`)** *(C)*: Refactored error-path mutex locking to scoped RAII `guard(mutex)` (`<linux/cleanup.h>`); submitted to `linux-staging`.
- **[abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)**: Merged optional branch import enhancement ([`#4267`](https://github.com/abhigyanpatwari/GitNexus/pull/4267)).

---

## Core Skills

- **Application & Runtime Security:** SAST (AST traversal), OASIS SARIF 2.1.0, Secret Scanning (Shannon entropy), Threat Modeling (STRIDE), OWASP API Top 10, eBPF Tracepoints, Seccomp-BPF, Linux Namespaces & Cgroups v2
- **Systems & Game Engine Programming:** ECS architecture, 2D physics (SAT, impulse resolution), A*/procedural generation, real-time UDP networking (delta compression, reliability), epoll event loops, custom hash tables & slab allocators, distributed systems (commit logs, consensus)
- **Languages:** C++17/20, Python, Rust, C, Java, Bash, Solidity
- **DevSecOps & Quality:** GitHub Actions, Docker, Pytest, Bandit, Valgrind, ASan/UBSan, Linux

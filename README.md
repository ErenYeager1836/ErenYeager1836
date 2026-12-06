# Nithishvelan M

**Application Security & Runtime Security Engineer** · Chennai, India

Building SAST/secret-scanning tooling in Python and Linux/eBPF runtime isolation systems in Rust and C++.  
Open to **Application Security (AppSec)**, **Product Security**, and **DevSecOps / Cloud Security** roles.

Contact: [mnithishvelan@gmail.com](mailto:mnithishvelan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nithishvelan-m-096847263/)

---

## Featured Security Projects

- **[minirun](https://github.com/ErenYeager1836/minirun)** *(Rust, eBPF/C)* — From-scratch rootless Linux container runtime and eBPF active-defense sandbox.
  Implements 6 Linux namespaces, Cgroups v2 resource quotas (`memory.max`, `cpu.max`, `pids.max`), pure-Rust Seccomp-BPF syscall filtering (`clone3` fallback), and ring-buffered eBPF tracepoints (`execve`, `connect`, `open*`, `dup2/3`) that correlate reverse-shell stdio redirection and terminate offending containers via `cgroup.kill`, with measured syscall overhead benchmarks.
- **[ast-guard](https://github.com/ErenYeager1836/ast-guard)** *(Python)* — AST-based Static Application Security Testing (SAST) scanner and reusable GitHub Action (`ErenYeager1836/ast-guard@v1`).
  Uses `ast.NodeVisitor` traversal to avoid regex comment/docstring false positives and emits OASIS **SARIF 2.1.0** output for GitHub Code Scanning PR gates.
- **[secret-scanner](https://github.com/ErenYeager1836/secret-scanner)** *(Python)* — Filesystem and Git commit-history secret scanner combining regex signatures with Shannon entropy heuristics (`H >= 3.2`) and mandatory output masking.
  Verified with 48 automated tests across a Python 3.10–3.13 GitHub Actions CI matrix.
- **[reconflow](https://github.com/ErenYeager1836/reconflow)** *(Python, PyPI)* — Attack-surface reconnaissance CLI (`pip install reconflow`) combining subdomain discovery, wildcard DNS filtering, and live HTTP probing with structured JSON/Markdown reporting.
- **[secure-api](https://github.com/ErenYeager1836/secure-api)** *(Python, FastAPI)* — Hardened REST API demonstrating defensive engineering: Argon2id password hashing, JWT authentication, anti-IDOR ownership checks, rate limiting, `THREAT_MODEL.md`, Bandit/flake8 CI gates, and a 28-test pytest suite.
- **[solidity-security-labs](https://github.com/ErenYeager1836/solidity-security-labs)** *(Solidity, Foundry)* — Runnable labs on smart contract bugs (reentrancy, access control, share-inflation rounding). Each has a vulnerable contract, an exploit, a fix and tests, with CI running `forge test`. Learning project, not audit findings.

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
- **Languages:** Python, Rust, C++17/20, C, Bash
- **Smart Contract Security (learning):** Solidity, Foundry, reentrancy, access control, ERC-4626 share inflation
- **DevSecOps & Quality:** GitHub Actions, Docker, Pytest, Bandit, Valgrind, ASan/UBSan, Linux

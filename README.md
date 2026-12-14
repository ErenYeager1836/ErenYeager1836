# Nithishvelan M

**Application and supply-chain security engineer.** I build tools that answer one security question well, ship them as installable packages, and fix bugs upstream in the projects I depend on. Chennai, India.

Open to **Application Security**, **Product Security**, **DevSecOps** and **C++/Rust systems** roles.

[mnithishvelan@gmail.com](mailto:mnithishvelan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/nithishvelan-m-096847263/) · [HackerOne](https://hackerone.com/erenyeager94) · [Bugcrowd](https://bugcrowd.com/erenyeager94) · [Intigriti](https://app.intigriti.com/researcher/profile/erenyeager94)

---

## Security tools

| Project | What it does | Proof |
| --- | --- | --- |
| **[reachvex](https://github.com/ErenYeager1836/reachvex)** *(Python)* | Tells you whether the vulnerable function in a Python dependency is actually called by your code, shows the call path, and writes OpenVEX, CycloneDX VEX or SARIF. | Benchmarked on 157 advisories in 4 open-source projects: 10 marked unreachable, none of them wrongly. |
| **[buildjail](https://github.com/ErenYeager1836/buildjail)** *(Rust)* | Runs `build.rs`, proc macros and Python PEP 517 builds with no network and no access to your SSH keys, cloud credentials or tokens. No root, no container runtime. | Landlock + seccomp; [threat model](https://github.com/ErenYeager1836/buildjail/blob/main/docs/THREAT_MODEL.md) and benchmarks in the repo. |
| **[orkskit](https://github.com/ErenYeager1836/orkskit)** *(Python)* | Reference implementation of the ORKS draft standard for revocable API keys: issuer service, scanner bridge and a conformance suite. | `pip install orkskit`; conformance suite runs against the upstream server in CI. |
| **[culprit](https://github.com/ErenYeager1836/culprit)** *(Rust)* | Finds which process is really slowing a machine down and flags suspicious ones (deleted binaries, masquerading names, miner patterns). TUI, GUI, CLI and daemon from one core. | Property tests and benchmarks; Linux and Windows CI; prebuilt binaries. |
| **[reconflow](https://github.com/ErenYeager1836/reconflow)** *(Python)* | Scheduled bug bounty recon that reports only what changed since the last run, and refuses anything outside your scope file. | `pip install reconflow`; container image on ghcr.io. |
| **[ast-guard](https://github.com/ErenYeager1836/ast-guard)** *(Python)* | AST-based SAST scanner for Python with SARIF 2.1.0 output and a reusable GitHub Action. | `pip install ast-guard`. |
| **[secret-scanner](https://github.com/ErenYeager1836/secret-scanner)** *(Python)* | Secret scanner for directories and git history, using rules plus entropy, with output masking and ORKS key revocation. | `pip install entropyscan`. |

Also: [minirun](https://github.com/ErenYeager1836/minirun) (rootless container runtime with an eBPF reverse-shell guard), [secure-api](https://github.com/ErenYeager1836/secure-api) (hardened FastAPI service with a threat model), [solidity-security-labs](https://github.com/ErenYeager1836/solidity-security-labs) (learning labs, not audit findings).

## Upstream contributions

- **[boykopovar/AnyPS5](https://github.com/boykopovar/AnyPS5)** *(C++)*: [58 merged PRs](https://github.com/boykopovar/AnyPS5/pulls?q=is%3Apr+author%3AErenYeager1836+is%3Amerged): system module exports, FreeBSD libc correctness, dialog state validation and guest test suites.
- **[ValveSoftware/gamescope](https://github.com/ValveSoftware/gamescope)** *(C++/Vulkan)*: allocation-failure handling in `vulkan_create_flat_texture` ([#2483](https://github.com/ValveSoftware/gamescope/pull/2483), merged); PipeWire NV12 ([#2502](https://github.com/ValveSoftware/gamescope/pull/2502)) and Wayland constraint ([#2501](https://github.com/ValveSoftware/gamescope/pull/2501)) under review.
- **[doitsujin/dxvk](https://github.com/doitsujin/dxvk)** *(C++/Vulkan)*: null timeout for `D3DKMTAcquireKeyedMutex` on `INFINITE` waits ([#5986](https://github.com/doitsujin/dxvk/pull/5986), merged).
- **[abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus)**: optional branch input for GitHub import ([#4267](https://github.com/abhigyanpatwari/GitNexus/pull/4267), merged).
- **Linux kernel** (`drivers/staging/iio/impedance-analyzer/ad5933.c`): error-path locking converted to scoped `guard(mutex)`; submitted to linux-staging.

Write-ups: [engineering notes](docs/engineering-notes/).

## Systems projects

- **[miniraft](https://github.com/ErenYeager1836/miniraft)** *(Go)*: Raft leader election, log replication and persistence, tested over a simulated lossy, partitioned network under `-race`.
- **[minilsm](https://github.com/ErenYeager1836/minilsm)** *(Rust)*: LSM-tree storage engine with WAL, SSTables, bloom filters and compaction; fuzzed against a `HashMap` model.
- **[tinykv](https://github.com/ErenYeager1836/tinykv)** *(C++20)*: Redis-compatible key-value server on a single-threaded epoll loop with a custom hash table and slab allocator.
- **[subtick](https://github.com/ErenYeager1836/subtick)** *(C++20)*: reliable UDP game networking with sub-tick input and delta compression.
- **[game-dev-labs](https://github.com/ErenYeager1836/game-dev-labs)** *(C++17)*: ECS, 2D physics, pathfinding and procedural generation, tested under ASan/UBSan.

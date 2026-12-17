# Sung Joo Kim

**Open-source systems engineer · Rust · Decompiler engineering · Program analysis**

Maintainer of [Fission Systems](https://github.com/fission-systems). I build binary analysis infrastructure, reproducible benchmarks, and native Rust tools with a focus on correctness and verifiability.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sjkim1127/)
[![Fission Systems](https://img.shields.io/badge/Fission_Systems-Website-24292f?style=flat-square&logo=github)](https://fission-systems.dev)
[![Rust](https://img.shields.io/badge/Rust-Systems_Engineering-CE422B?style=flat-square&logo=rust&logoColor=white)](https://github.com/topics/rust)
[![Pull requests](https://img.shields.io/badge/GitHub-Pull_Requests-8250df?style=flat-square&logo=github)](https://github.com/pulls?q=is%3Apr+author%3Asjkim1127)

## Featured projects

| Project | Focus | Status |
|---|---|---|
| [**Fission**](https://github.com/fission-systems/Fission) | Rust binary analysis, SLEIGH, decompilation, emulation, verification and MCP. | [![Release](https://img.shields.io/github/v/release/fission-systems/Fission?style=flat-square&label=release)](https://github.com/fission-systems/Fission/releases) [![Stars](https://img.shields.io/github/stars/fission-systems/Fission?style=flat-square)](https://github.com/fission-systems/Fission/stargazers) |
| [**FreshBench**](https://github.com/fission-systems/freshbench) | Reproducible decompiler evaluation and research. | [![Benchmark](https://img.shields.io/badge/benchmark-leaderboard-2563eb?style=flat-square)](https://bench.fission-systems.dev) |
| [**Reversecore MCP**](https://github.com/sjkim1127/Reversecore_MCP) | Security-oriented binary analysis and forensics MCP infrastructure. Maintenance mode. | [![Release](https://img.shields.io/github/v/release/sjkim1127/Reversecore_MCP?style=flat-square)](https://github.com/sjkim1127/Reversecore_MCP/releases) [![Stars](https://img.shields.io/github/stars/sjkim1127/Reversecore_MCP?style=flat-square)](https://github.com/sjkim1127/Reversecore_MCP/stargazers) |
| [**Rust Motion**](https://github.com/sjkim1127/rust-motion) | Browser-free programmatic video rendering in Rust. | [![Stars](https://img.shields.io/github/stars/sjkim1127/rust-motion?style=flat-square)](https://github.com/sjkim1127/rust-motion/stargazers) |
| [**Eon**](https://github.com/sjkim1127/Eon) | Rule-based calculation engine with CLI and MCP interfaces. | [![Stars](https://img.shields.io/github/stars/sjkim1127/Eon?style=flat-square)](https://github.com/sjkim1127/Eon/stargazers) |
| [**VEIL**](https://github.com/sjkim1127/VEIL) | Human-readable document format designed for SIMD parsing, zero-copy access and structural indexing. | Early development |

## Fission ecosystem

[Documentation](https://docs.fission-systems.dev) · [Studio](https://studio.fission-systems.dev) · [Benchmarks](https://bench.fission-systems.dev) · [Dataset](https://huggingface.co/datasets/sjkim1127/freshbench-v2)

| Component | Focus |
|---|---|
| [Fission Research](https://github.com/fission-systems/fission-research) | Experimental FSL/FIR semantics and architecture research |
| [Fission Data](https://github.com/fission-systems/fission-data) | Provenance-aware FunctionDB, TypeDB and SemanticDB |
| [Fission Python](https://github.com/fission-systems/fission-python) | Native Python SDK via PyO3 · [![Release](https://img.shields.io/github/v/release/fission-systems/fission-python?style=flat-square)](https://github.com/fission-systems/fission-python/releases) |
| [Fission Ghidra](https://github.com/fission-systems/fission-ghidra) | Ghidra integration · [![Release](https://img.shields.io/github/v/release/fission-systems/fission-ghidra?style=flat-square)](https://github.com/fission-systems/fission-ghidra/releases) |
| [Plugin API](https://github.com/fission-systems/fission-plugin-api) · [Fission Scan](https://github.com/fission-systems/Fission-scan) | Extensibility and defensive artifact analysis |

## Selected upstream contributions

| Project | Selected merged work |
|---|---|
| [Kuna](https://github.com/Noelo-Lab/kuna) | Instruction semantics, ABI recovery, raw P-code and differential checking ([#1714](https://github.com/Noelo-Lab/kuna/pull/1714), [#2098](https://github.com/Noelo-Lab/kuna/pull/2098)) |
| [angr](https://github.com/angr/angr) · [angr/binaries](https://github.com/angr/binaries) | CFGFast data-reference fix ([#8099](https://github.com/angr/angr/pull/8099)) and regression fixtures ([#280](https://github.com/angr/binaries/pull/280), [#281](https://github.com/angr/binaries/pull/281)) |
| [B2R2](https://github.com/B2R2-org/B2R2) | SSA stack-pointer propagation ([#724](https://github.com/B2R2-org/B2R2/pull/724)) |
| [DecBench](https://github.com/Noelo-Lab/decbench) · [rust-joern](https://github.com/Noelo-Lab/rust-joern) | Debug-info readers and C++ parser/CFG recovery ([#115](https://github.com/Noelo-Lab/decbench/pull/115), [#116](https://github.com/Noelo-Lab/decbench/pull/116), [#18](https://github.com/Noelo-Lab/rust-joern/pull/18)) |
| [NVIDIA/yaml-sigil-rs](https://github.com/NVIDIA/yaml-sigil-rs) · [Remotion](https://github.com/remotion-dev/remotion) | YAML key normalization ([#131](https://github.com/NVIDIA/yaml-sigil-rs/pull/131), incorporating [#123](https://github.com/NVIDIA/yaml-sigil-rs/pull/123)); Studio agent context ([#11277](https://github.com/remotion-dev/remotion/pull/11277)) |
| [Aqua Registry](https://github.com/aquaproj/aqua-registry) | Fission distribution ([#66207](https://github.com/aquaproj/aqua-registry/pull/66207)) |

[All merged PRs](https://github.com/pulls?q=is%3Apr+is%3Amerged+author%3Asjkim1127) · [Open PRs](https://github.com/pulls?q=is%3Apr+is%3Aopen+author%3Asjkim1127)

<sub>Selected contributions; AI-assisted or automated work retains its original attribution in the linked PRs.</sub>

## GitHub activity

<p>
  <a href="https://github.com/stats-organization/github-readme-stats-action"><img src="./profile/stats.svg" alt="GitHub statistics" height="165"></a>
  <a href="https://github.com/stats-organization/github-readme-stats-action"><img src="./profile/top-langs.svg" alt="Top languages" height="165"></a>
</p>

### Detailed activity metrics

[![GitHub contribution calendar](./profile/metrics.svg)](https://github.com/lowlighter/metrics)

[![Recent coding activity](./profile/habits.svg)](https://github.com/lowlighter/metrics)

<sub>Cards are refreshed daily by GitHub Actions. Language distribution is repository-based, not a measure of skill. Coding activity is sampled from up to 100 recent public events.</sub>

## Research interests

Decompiler correctness · Compiler IR · ABI and type recovery · SMT · Differential testing · Translation validation · Reproducible evaluation · Agent-oriented infrastructure

Open to open-source collaboration, research-oriented systems engineering, and remote opportunities.

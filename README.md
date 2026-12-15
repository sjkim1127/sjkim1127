# Sung Joo Kim

**Open-source systems engineer · Rust · Decompiler engineering · Program analysis**

I build software that makes complex systems understandable, programmable, and verifiable. My main work is in binary analysis, decompiler correctness, intermediate representations, and reproducible evaluation.

I maintain [Fission Systems](https://github.com/fission-systems), an open-source ecosystem for binary analysis and decompiler research. I also build native Rust engines and contribute to upstream systems software.

[LinkedIn](https://www.linkedin.com/in/sjkim1127/) · [Fission Systems](https://fission-systems.dev) · [All pull requests](https://github.com/pulls?q=is%3Apr+author%3Asjkim1127)

## Featured projects

| Project | Focus | Development focus |
|---|---|---|
| **[Fission](https://github.com/fission-systems/Fission)** | Agent-first Rust binary analysis toolkit: ELF/PE/Mach-O, a SLEIGH-based lift and an owned decompiler pipeline, emulation, execution-based verification, a versioned JSON contract, and MCP. Reached v1.0 in December 2026; [v1.2.0 release](https://github.com/fission-systems/Fission/releases/tag/v1.2.0) · [Studio](https://studio.fission-systems.dev) · [Docs](https://docs.fission-systems.dev) | Core development |
| **[FreshBench](https://github.com/fission-systems/freshbench)** | Reproducible static decompiler benchmarking on recent open-source C corpora, with structural, type recovery, and recompilation metrics. Structural scores are not semantic correctness verdicts. [Leaderboard](https://bench.fission-systems.dev) · [Dataset](https://huggingface.co/datasets/sjkim1127/freshbench-v2) | Research and evaluation |
| **[Reversecore MCP](https://github.com/sjkim1127/Reversecore_MCP)** | Security-oriented MCP infrastructure for binary analysis, evidence-oriented malware triage, and digital forensics. [v3.2.1](https://github.com/sjkim1127/Reversecore_MCP/releases/tag/v3.2.1) · 190+ tools · 220+ GitHub stars (December 2026). | Stability, security, compatibility |
| **[Rust Motion](https://github.com/sjkim1127/rust-motion)** | Deterministic, browser-free programmatic video engine with a typed scene IR, parallel native rendering, multiple language front ends, and WASM playback. | Development |
| **[Eon](https://github.com/sjkim1127/Eon)** | Pure-Rust rule-based calculation engine for traditional metaphysical systems, with reusable libraries, structured CLI output, and MCP interfaces. | Maintenance |

## Research and engineering

My focus is not simply producing plausible decompiled code, but making its behavior measurable and its limitations explicit.

- **Decompiler correctness:** differential execution, replayable evidence, regression detection, and semantic bug localization.
- **Program analysis:** intermediate representations, control-flow structuring, type and data-flow recovery, ABI recovery, and binary semantics.
- **Translation validation:** bounded checks using independent execution references and SMT, with explicit assumptions and inconclusive outcomes.
- **Decompiler evaluation:** reproducible corpora, benchmark integrity, and separation of structural quality from behavioral correctness.
- **Agent-oriented infrastructure:** versioned interfaces, deterministic CLIs, SDKs, and interoperable tooling.

### Fission ecosystem

| Project | Focus |
|---|---|
| **[Fission Research](https://github.com/fission-systems/fission-research)** | Experimental FSL architecture description language and FIR semantic IR; selected instruction windows, circuits and authored kernels. General function recovery remains research, separate from the current SLEIGH-based product pipeline. |
| **[Fission Plugin API](https://github.com/fission-systems/fission-plugin-api)** | Experimental headless Rust SDK and compatibility runtime for selected external scripting APIs. Capabilities are negotiated rather than assumed. |
| **[Fission Python](https://github.com/fission-systems/fission-python)** | Independently maintained Python SDK using the same native Rust analysis engine through PyO3. |
| **[Fission Scan](https://github.com/fission-systems/Fission-scan)** | Early-stage local-first defensive artifact analysis with evidence-oriented reporting and isolated workers. |
| **[Fission Data](https://github.com/fission-systems/fission-data)** | Versioned, digest-pinned Function ID data packs. |

## Open-source contributions

Selected public contributions, grouped by upstream status. Some upstream PRs are explicitly marked as AI-assisted or automated; the linked PRs retain their original attribution. This is a curated list, not a complete activity log.

### Merged contributions

| Project | Selected work |
|---|---|
| **[Kuna](https://github.com/Noelo-Lab/kuna)** | Differential semantic checking proposal ([#1714](https://github.com/Noelo-Lab/kuna/pull/1714)); SLEIGH processor-spec documentation ([#1766](https://github.com/Noelo-Lab/kuna/pull/1766)); SBORROW comparison polarity and escaped stack-store liveness ([#1833](https://github.com/Noelo-Lab/kuna/pull/1833), [#1834](https://github.com/Noelo-Lab/kuna/pull/1834)); ARM/Thumb and AArch64 instruction semantics ([#1901](https://github.com/Noelo-Lab/kuna/pull/1901), [#1907](https://github.com/Noelo-Lab/kuna/pull/1907), [#1909](https://github.com/Noelo-Lab/kuna/pull/1909), [#1951](https://github.com/Noelo-Lab/kuna/pull/1951)); 32-bit-address REP string semantics on x86-64 ([#1981](https://github.com/Noelo-Lab/kuna/pull/1981)); return-width recovery ([#1923](https://github.com/Noelo-Lab/kuna/pull/1923)); calling-convention and argument/return recovery ([#1924](https://github.com/Noelo-Lab/kuna/pull/1924), [#1927](https://github.com/Noelo-Lab/kuna/pull/1927), [#1929](https://github.com/Noelo-Lab/kuna/pull/1929), [#1935](https://github.com/Noelo-Lab/kuna/pull/1935), [#1937](https://github.com/Noelo-Lab/kuna/pull/1937)); RISC-V aggregate ABI handling ([#2098](https://github.com/Noelo-Lab/kuna/pull/2098)); stack-frame alignment and i386 callee stack cleanup ([#1925](https://github.com/Noelo-Lab/kuna/pull/1925), [#1928](https://github.com/Noelo-Lab/kuna/pull/1928), [#1888](https://github.com/Noelo-Lab/kuna/pull/1888)); instruction-level raw P-code and diagnostics ([#1316](https://github.com/Noelo-Lab/kuna/pull/1316), [#639](https://github.com/Noelo-Lab/kuna/pull/639)); FID candidate inspection and evidence-based renaming ([#1547](https://github.com/Noelo-Lab/kuna/pull/1547), [#1549](https://github.com/Noelo-Lab/kuna/pull/1549), [#1550](https://github.com/Noelo-Lab/kuna/pull/1550)). |
| **[B2R2](https://github.com/B2R2-org/B2R2)** | Fixed `RoundCtrl` handling in LowUIR and SSA stack-pointer propagation, with regression tests for SSA promotion ([#724](https://github.com/B2R2-org/B2R2/pull/724)). |
| **[angr/binaries](https://github.com/angr/binaries)** | x86-64 regression fixtures for function-pointer tables, tail-call-dispatched function recovery, and computed-goto label tables ([#280](https://github.com/angr/binaries/pull/280), [#281](https://github.com/angr/binaries/pull/281)). |
| **[DecBench](https://github.com/Noelo-Lab/decbench)** | Standalone Mach-O DWARF reader and bounded PDB/MSF stream reader ([#115](https://github.com/Noelo-Lab/decbench/pull/115), [#116](https://github.com/Noelo-Lab/decbench/pull/116)). |
| **[rust-joern](https://github.com/Noelo-Lab/rust-joern)** | C++ parser and CFG recovery improvements for templates, constructors, type-name context, call operands, range-for loops, and C++20 init-statements ([#3](https://github.com/Noelo-Lab/rust-joern/pull/3), [#5](https://github.com/Noelo-Lab/rust-joern/pull/5), [#9](https://github.com/Noelo-Lab/rust-joern/pull/9), [#12](https://github.com/Noelo-Lab/rust-joern/pull/12), [#15](https://github.com/Noelo-Lab/rust-joern/pull/15), [#18](https://github.com/Noelo-Lab/rust-joern/pull/18)). |
| **[NVIDIA / yaml-sigil-rs](https://github.com/NVIDIA/yaml-sigil-rs)** | Quoted and escaped YAML signature-document key normalization with regression tests ([original #123](https://github.com/NVIDIA/yaml-sigil-rs/pull/123), incorporated in [merged #131](https://github.com/NVIDIA/yaml-sigil-rs/pull/131)). |
| **[Remotion](https://github.com/remotion-dev/remotion)** | Copy context for agents in Remotion Studio folder menus ([#11277](https://github.com/remotion-dev/remotion/pull/11277)). |

### Active upstream work

| Project | Work | Status |
|---|---|---|
| **Kuna — DiffVerify** | [#1830](https://github.com/Noelo-Lab/kuna/pull/1830): parent differential semantic-checking PR, split into reviewable components below. Concrete/concolic checks and scoped formal validation are not unconditional proofs of whole-program equivalence. | Open |
| **Kuna — DiffVerify core** | Engine hooks [#2107](https://github.com/Noelo-Lab/kuna/pull/2107); final-IR differential checker [#2108](https://github.com/Noelo-Lab/kuna/pull/2108); rewrite-rule localization [#2109](https://github.com/Noelo-Lab/kuna/pull/2109); corpus CI baseline [#2110](https://github.com/Noelo-Lab/kuna/pull/2110). | Open |
| **Kuna — DiffVerify extensions** | Concolic input generation [#2111](https://github.com/Noelo-Lab/kuna/pull/2111); instruction-level Unicorn checks [#2112](https://github.com/Noelo-Lab/kuna/pull/2112); replayable function oracle [#2113](https://github.com/Noelo-Lab/kuna/pull/2113); scoped Z3 equivalence [#2114](https://github.com/Noelo-Lab/kuna/pull/2114); compiled-code calling-convention checks [#2115](https://github.com/Noelo-Lab/kuna/pull/2115). | Open |
| **Kuna — Tier L portability** | [#2116](https://github.com/Noelo-Lab/kuna/pull/2116): additional cross-checks for targets not supported by Unicorn, using objdump, rasm2 and ESIL; these references have their own limitations. | Draft |
| **Kuna — Registry and documentation** | Registry count derivation and documentation workflow improvements ([#2266](https://github.com/Noelo-Lab/kuna/pull/2266), [#2267](https://github.com/Noelo-Lab/kuna/pull/2267), [#2268](https://github.com/Noelo-Lab/kuna/pull/2268)); proposal [#1949](https://github.com/Noelo-Lab/kuna/pull/1949). | Open PRs / draft |
| **Kuna — WBCQ** | [#1947](https://github.com/Noelo-Lab/kuna/pull/1947): active automata learning and solver-backed path-closure certificates for supported binary state machines. | Draft |
| **Kuna — CSIC** | [#1948](https://github.com/Noelo-Lab/kuna/pull/1948): counterfactual interventions to produce localization witnesses for semantic mismatches, with mutation-based evaluation. | Draft |
| **angr** | [#7839](https://github.com/angr/angr/pull/7839): CFGFast recovery of functions tail-called through jump tables, using unwind and table-encoding evidence. | Open |
| **Ghidra** | Thumb-2 shifter carry semantics ([#10274](https://github.com/NationalSecurityAgency/ghidra/pull/10274)). | Open |
| **DecBench** | C++ backend definition-name normalization ([#128](https://github.com/Noelo-Lab/decbench/pull/128)), deterministic Fission backend ([#129](https://github.com/Noelo-Lab/decbench/pull/129)), and toolchain-sensitivity analysis ([#127](https://github.com/Noelo-Lab/decbench/issues/127)). | Open PRs / research |

### Ecosystem integration

- **Merged:** Fission listing in [awesome-reverse-engineering #65](https://github.com/morluto/awesome-reverse-engineering/pull/65).
- **Open:** Windows Package Manager submission ([#499421](https://github.com/microsoft/winget-pkgs/pull/499421)) and decompiler-explorer integration ([#302](https://github.com/decompiler-explorer/decompiler-explorer/pull/302)).

[Browse all contributions](https://github.com/pulls?q=is%3Apr+author%3Asjkim1127)

## Other work

- **[ANANKE](https://github.com/sjkim1127/ANANKE)** — experimental simulation game exploring determinism, fate, and emergent life trajectories.
- **LISAthon-ADAPT 2026** — competed as team Fission, with an emphasis on reproducible offline analysis, statistical reasoning, and technical documentation.
- **Archived research prototypes:** [Kymion](https://github.com/sjkim1127/Kymion) (Rust audio engineering) and [Reforge MCP](https://github.com/sjkim1127/reforge-mcp) (software migration). Both are preserved as historical experiments and are no longer under active development.

## Technical interests

**Systems:** Rust · C/C++ · Python · TypeScript · Linux · WebAssembly · ELF/PE/Mach-O · DWARF/PDB · SLEIGH/P-code · FSL/FIR (experimental)

**Program analysis:** Decompilation · Compiler IR · CFG/DFG · SSA · Calling conventions · Type recovery · Symbolic execution · SMT · Differential testing · Automata learning

**Infrastructure:** MCP · Versioned APIs · Developer tools · Automated testing · Continuous integration · Reproducible builds

I'm interested in open-source collaboration, research-oriented systems engineering, and remote opportunities.

<sub>Profile and selected upstream status updated 2026-12-15.</sub>

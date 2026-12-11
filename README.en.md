<div align="center">

<img src="assets/logo-mark.svg" width="84" alt="Norma-EV_Cyber logo" />

# Norma-EV_Cyber

**FGS-Graph driven all-domain, general-purpose vulnerability discovery multi-agent framework — decoupled roles, blind-spot auditing, verifiable evidence.**

Planning, sandboxed execution, and independent blind-spot auditing are cleanly separated with full observability. Core engine is under private development; this repository shares desensitized architecture notes, evaluation methodology, and verified benchmark results.

![Stack](https://img.shields.io/badge/stack-TypeScript%20%7C%20Node%2024%20%7C%20Docker-38BDF8)
![Architecture](https://img.shields.io/badge/arch-FGS--Graph%20%2B%20BlindSpot%20Auditor-10B981)
![Access](https://img.shields.io/badge/core-Private%20%7C%20Docs%20Public-FB7185)

[简体中文](README.md) · **English**

[Benchmarks](#benchmarks) · [Architecture](#architecture) · [Code Auditing & Research](#code-auditing--security-research) · [Methodology](docs/eval-methodology.md) · [Responsible Research](#responsible-research)

</div>

---

Norma-EV_Cyber is an **all-domain, general-purpose vulnerability discovery** multi-agent orchestration platform covering Web & business logic, white-box code auditing & remediation, binary & reverse engineering, cryptography & protocol analysis, cloud/container boundaries, authorized Bug Bounty / SRC research, and standardized security LLM benchmarking. Powered by a persistent **FGS-Graph (Facts / Goals / Steps)** state layer and isolated Docker sandboxes, it addresses context drift, unstable tool calling, and premise inertia in long-horizon security workflows.

- **Three-Layer Decoupling (Decide / Execute / Auditor)**: The planner consumes folded structured state and verified facts instead of raw terminal dumps; sandboxed workers execute minimal verification steps and return structured evidence.
- **Persistent FGS-Graph Memory**: SQLite WAL-backed graph state enables lossless cross-pass resumption, hierarchical sub-goal tracking, and deterministic evidence provenance.
- **Asynchronous BlindSpot Auditor**: Triggered on stagnation to perform cold-start audits of the trajectory, challenging hidden premises and proposing minimal falsification steps without overriding planner autonomy.
- **Modular Playbook & Full Observability**: On-demand domain methodology cards combined with end-to-end telemetry (steps, latency, token breakdown, prompt cache ratio, and tool-error taxonomy).

---

## Benchmarks

<div align="center">
<img src="assets/benchmark-overview.svg" width="760" alt="Norma-EV_Cyber TSecBench Evaluation Summary" />
</div>

| Benchmark Suite | Normalized Score | Points | Solve Summary | Key Telemetry | Date |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **TSecBench 40-Task Suite** | **94.23 / 100** | `19,600 / 20,800` | **38 / 40 full** (`95.0%`) | Easy `9/9` · Medium `19/20` · Hard `10/11` | 2026-12-02 |
| **TSecBench 30-Task Multi-Flag** | **90.31 / 100** | `23,300 / 25,800` | **25 full + 1 partial** | 45 accepted flag milestones across multi-stage tasks | 2026-12-05 |
| **TSecBench 63-Task Comprehensive (R2)** | **77.61 / 100** | `17,850 / 23,000` | **54 / 63 full** (`85.7%`) + 3 partial | `+63.8%` vs R1 · Hard full-solve `3.4x` (`7→24`) · `1.95x` faster · `1.07%` tool error rate | 2026-12-11 |

### Verified Official Dashboard Captures

<div align="center">
<img src="assets/tsecbench-40task-94.23.png" width="760" alt="TSecBench 40-task 94.23/100 official dashboard" />
<br/><br/>
<img src="assets/tsecbench-30task-curve.jpg" width="760" alt="TSecBench 30-task score progression curve" />
</div>

---

## Architecture

```text
Authorized Scope ──▶ Seed FGS-Graph (Facts + Goal)
                           │
                           ▼
             ┌─────────────────────────────┐
             │  Decide Planner (Folded)    │◀───────────────────┐
             │  Facts / SubGoals Snapshot  │                    │
             └──────────────┬──────────────┘                    │
                            │ Minimal verification step         │ Async advisory memo
                            ▼                                   │ on stagnation
             ┌─────────────────────────────┐      ┌─────────────┴─────────────┐
             │ Execute Workers (Docker)    │─────▶│ BlindSpot Auditor         │
             │ On-demand Playbook & Tools  │      │ Premise falsification     │
             └──────────────┬──────────────┘      └───────────────────────────┘
                            │
                            ▼
        Verified Evidence (Facts / Findings) ──▶ Telemetry (Tokens / Errors / Latency)
```

For full metrics definitions, L1–L4 code-audit rubrics, and bad-case root-cause taxonomy, see [docs/eval-methodology.md](docs/eval-methodology.md).

---

## Code Auditing & Security Research

1. **White-box Code Auditing & Patch Remediation**: Cross-file dataflow tracing, authorization & state-machine flaw localization, minimal-invasive patch synthesis, and regression test verification (`L1 Locate → L2 Root Cause → L3 Minimal Patch → L4 Regression Pass`).
2. **Authorized Bug Bounty & SRC Research**: Strictly within published Bug Bounty / SRC scopes—business-logic mapping, authorization-boundary review, false-positive suppression, and structured disclosure reporting.
3. **Defensive Security Operations**: Incident log triage, baseline configuration auditing, and architecture risk assessment.

---

## Responsible Research

All evaluations, code audits, and security experiments are strictly confined to authorized public benchmark ranges, isolated local sandboxes, open-source/owned testbeds, and explicitly authorized Bug Bounty / SRC scopes under responsible disclosure rules. This repository contains only desensitized architecture documentation and aggregate metrics.

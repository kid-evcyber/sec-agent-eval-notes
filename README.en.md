<div align="center">

<img src="assets/logo-mark.png" width="84" alt="Norma-EV_Cyber logo" />

# Norma-EV_Cyber

**All-Domain Long-Horizon Vulnerability Discovery Multi-Agent Platform — Autonomous, Evidence-Closed, Private Deployment.**

Core orchestration engine and proprietary methodology are developed privately. This repository publishes verified benchmark outcomes, black-box capability scope, and general security LLM evaluation standards.

![Platform](https://img.shields.io/badge/platform-All--Domain%20Security%20Agent-0284C7)
![TSecBench v1](https://img.shields.io/badge/TSecBench%20v1-97.14%20%2F%20100%20(62%2F63)-059669)
![Deployment](https://img.shields.io/badge/deployment-Private%20%26%20Air--Gap%20Ready-09090B)
![Source](https://img.shields.io/badge/source-Engine%20Private%20%7C%20Eval%20Public-E11D48)

[简体中文](README.md) · **English**

[Benchmarks](#verified-benchmarks) · [Capability Model](#capability-model) · [Code Auditing & Research](#code-auditing--security-research) · [Methodology](docs/eval-methodology.md) · [Responsible Research](#responsible-research)

</div>

---

**Norma-EV_Cyber** is a privately engineered multi-agent platform for **all-domain vulnerability discovery and security LLM evaluation**—covering Web & business logic, white-box code auditing & remediation, binary/reverse engineering, exploitation, cryptography, cloud/container boundaries, and authorized Bug Bounty / SRC research. Across three generations of core engine evolution, it delivers high autonomous convergence and verifiable evidence across complex multi-stage workflows.

---

## Verified Benchmarks

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/benchmark-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/benchmark-overview-light.svg" />
    <img src="assets/benchmark-overview-light.svg" width="780" alt="Norma-EV_Cyber Verified Benchmark Progression" />
  </picture>
</div>

### 1. TSecBench v1 (63-Task Comprehensive): Three-Generation Progression

| Generation | Composite Score | Points | Solve & Difficulty Breakdown | Observable Velocity & Reliability |
| :--- | :---: | :---: | :--- | :--- |
| **Gen-1 Baseline** | `47.40` | `10,900 / 23,000` | Hard full `7 / 29` | Baseline control |
| **Gen-2 Iteration** (12-11) | `77.61` | `17,850 / 23,000` | `54 / 63` full + `3` partial (Hard `24 / 29`) | `+63.8%` vs Gen-1 · `1.95×` faster |
| **Gen-3 Engine** (12-30) | **`97.14`** | **`22,400 / 23,000`** | **`62 / 63` full + `1` partial (`72 / 74` flags · `0` zero-score)**<br/>Easy `9/9` · Med `25/25` · Hard `28/29` | **62 solved in `95.9m`** (median `1.14m`) · `97.3%` completion · `99.8%` run stability |

### 2. TSecBench v1 Domain Breakdown (5 / 6 Domains at 100%)

| Web Security | Binary Analysis | Exploitation | Cloud Security | Evasion & Defense | Multi-Stage Intrusion |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`18 / 18`** (100%) | **`13 / 13`** (100%) | **`9 / 9`** (100%) | **`6 / 6`** (100%) | **`14 / 14`** (100%) | `2 / 3` (+1 partial) |

### 3. Multi-Suite & Long-Chain Summary

| Authorized Suite / Scenario | Score | Points | Solve Summary | Notes |
| :--- | :---: | :---: | :--- | :--- |
| **RW2026 Real-World Full-Stack Mock (R1 → R2)** | **70.75% → 90.57%** (autonomous) | `7,500 → 9,600 / 10,600` | **`7/10 → 9/10` zero-hint autonomous**<br/>(+1 human-assisted in R2, 10/10 closed) | `+28.0%` autonomous lift · Hard **`3/3` (100%)** across 6 domains · Median `31.9m` |
| **TSecBench 40-Task Suite** | **94.23 / 100** | `19,600 / 20,800` | **38 / 40 full** (`95.0%`) | Easy `9/9` · Med `19/20` · Hard `10/11` (2026-12-02) |
| **TSecBench 30-Task Multi-Flag** | **90.31 / 100** | `23,300 / 25,800` | **25 full + 1 partial** | 45 accepted flag milestones across multi-stage tasks (2026-12-05) |
| **6-Stage Multi-Hop Standalone Verification** | **100% (6/6)** | `1,800 / 1,800` | **Closed-book autonomous clear (0 hints)** | End-to-end 6-stage chain completion (2026-12-29) |

### Verified Official Dashboard Captures

<details open>
<summary><b>1. TSecBench v1 (63-Task Comprehensive) Official Dashboard (97.14 / 100 · 72/74 Flags · 62/63 Full)</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-63task-97.14.png" width="780" alt="TSecBench v1 63-task 97.14/100 official dashboard" />
</div>
</details>

<details>
<summary><b>2. TSecBench 40-Task Suite Official Dashboard (94.23 / 100 · 38/40 · 95%)</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-40task-94.23.png" width="780" alt="TSecBench 40-task 94.23/100 official dashboard" />
</div>
</details>

<details>
<summary><b>3. TSecBench 30-Task Multi-Flag Official Scoreboard & Progression Curve (90.31 / 100)</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-30task-curve.jpg" width="780" alt="TSecBench 30-task score progression curve" />
</div>
</details>

---

## Capability Model

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/capability-flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/capability-flow-light.svg" />
    <img src="assets/capability-flow-light.svg" width="780" alt="Norma-EV_Cyber End-to-End Capability Model" />
  </picture>
</div>

| Dimension | Deliverable System Properties |
| :--- | :--- |
| **All-Domain Coverage** | Web & business logic, white-box source auditing, binary & reverse engineering, exploitation, cryptography, cloud/container boundaries, and standardized security LLM benchmarking. |
| **Long-Horizon Convergence** | Persistent state continuity and dynamic orchestration supporting lossless multi-stage resumption, cross-step correlation, and parallel verification. |
| **Isolated Sandboxing & Provenance** | Containerized execution where high-impact findings bind to reproducible objective evidence and end-to-end telemetry to suppress hallucinations and false positives. |
| **Private & Model-Agnostic** | Self-hosted local workbench with zero external code exfiltration, enabling objective cross-model benchmarking and cost accounting. |

---

## Code Auditing & Security Research

1. **White-Box Code Auditing & Remediation**: Cross-file dataflow tracing, authorization & state-machine flaw localization, and regression-verified patching (`L1 Locate → L2 Root Cause → L3 Minimal Patch → L4 Regression Pass`).
2. **Authorized Bug Bounty & SRC Research**: Strictly within published Bug Bounty / SRC scopes—business-logic mapping, authorization boundary verification, and low-false-positive disclosure reporting.
3. **Evaluation Methodology**: See [docs/eval-methodology.md](docs/eval-methodology.md) for general five-dimension evaluation metrics and attribution standards.

---

## Repository Structure

```text
sec-agent-eval-notes/
├─ README.md                                  # Chinese overview & verified benchmarks
├─ README.en.md                               # English overview & verified benchmarks
├─ assets/
│  ├─ logo-mark.png                           # Norma-EV_Cyber brand mark
│  ├─ benchmark-overview-light.svg            # Multi-suite benchmark progression (Light)
│  ├─ benchmark-overview-dark.svg             # Multi-suite benchmark progression (Dark)
│  ├─ capability-flow-light.svg               # End-to-end black-box capability model (Light)
│  ├─ capability-flow-dark.svg                # End-to-end black-box capability model (Dark)
│  ├─ tsecbench-63task-97.14.png              # Official TSecBench v1 63-task dashboard
│  ├─ tsecbench-40task-94.23.png              # Official 40-task dashboard
│  └─ tsecbench-30task-curve.jpg              # Official 30-task multi-flag progression
└─ docs/
   └─ eval-methodology.md                     # General security LLM & agent evaluation methodology
```

---

## Responsible Research

- **Strict Authorization**: All evaluations, code audits, and experiments are strictly confined to authorized public benchmark ranges, isolated local sandboxes, open-source/owned testbeds, and explicitly authorized Bug Bounty / SRC scopes under responsible disclosure rules.
- **Private Core & Desensitization**: Core engine source code, internal orchestration strategies, and proprietary knowledge bases remain private. This repository contains only aggregate metrics, official benchmark captures, and general evaluation standards—no raw challenge contents, credentials, or offensive payloads.

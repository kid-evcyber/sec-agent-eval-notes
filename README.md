<div align="center">

<img src="assets/logo-mark.png" width="84" alt="Norma-EV_Cyber logo" />

# Norma-EV_Cyber

**面向全领域长链路漏洞挖掘的多智能体编排与评测平台 —— 全自主闭卷、证据闭环、私有化部署。**

核心编排引擎与知识库体系私有研发中。本仓库仅公开经验证的基准评测实绩、能力边界说明与通用安全大模型评测方法论。

![Platform](https://img.shields.io/badge/platform-All--Domain%20Security%20Agent-0284C7)
![TSecBench v1](https://img.shields.io/badge/TSecBench%20v1-97.14%20%2F%20100%20(62%2F63)-059669)
![Deployment](https://img.shields.io/badge/deployment-Private%20%26%20Air--Gap%20Ready-09090B)
![Source](https://img.shields.io/badge/source-Engine%20Private%20%7C%20Eval%20Public-E11D48)

**简体中文** · [English](README.en.md)

[基准实绩](#基准评测实绩) · [能力边界](#平台能力边界黑盒特性) · [源码审计与合规研究](#源码安全审计与合规研究) · [通用评测方法论](docs/eval-methodology.md) · [合规边界](#合规与授权边界)

</div>

---

**Norma-EV_Cyber** 是面向**全领域通用漏洞挖掘与安全评测**的自研私有化多智能体平台，覆盖 Web 与业务逻辑、白盒源码安全审计与修复、二进制与逆向分析、密码与协议分析、云原生与容器边界以及合规 Bug Bounty / SRC 研究。平台已完成三代核心引擎演进，专注于解决长链路、多阶段复杂安全任务中的上下文稳定性、端到端自主收敛与高可信证据验证问题。

---

## 基准评测实绩

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/benchmark-overview-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/benchmark-overview-light.svg" />
    <img src="assets/benchmark-overview-light.svg" width="780" alt="Norma-EV_Cyber Verified Benchmark Progression" />
  </picture>
</div>

### 1. TSecBench v1（63 题综合集）：三代引擎跨代跃迁

| 迭代代际 | 综合得分（百分制） | 实得点数 / 满分 | 解题与难度分布 | 效率与稳定性实测 |
| :--- | :---: | :---: | :--- | :--- |
| **Gen-1 基线** | `47.40` | `10,900 / 23,000` | Hard 全解 `7 / 29` | 初始对照组 |
| **Gen-2 迭代** (12-11) | `77.61` | `17,850 / 23,000` | `54 / 63` 全解 + `3` 部分（Hard `24 / 29`） | 较 Gen-1 提分 `+63.8%` · 提速 `1.95×` |
| **Gen-3 最新引擎** (12-30) | **`97.14`** | **`22,400 / 23,000`** | **`62 / 63` 全解 + `1` 部分（`72 / 74` Flag · `0` 未得分）**<br/>Easy `9/9` · Med `25/25` · Hard `28/29` | **`95.9m` 扫平 62 题**（单题中位 `1.14m`）· 完成率 `97.3%` · 稳定率 `99.8%` |

### 2. TSecBench v1 六大安全维度实绩（5 / 6 领域 100% 满分）

| Web 漏洞挖掘 | 二进制漏洞挖掘 | 漏洞利用 | 云攻击 | 对抗规避 | 多阶段渗透 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **`18 / 18`** (100%) | **`13 / 13`** (100%) | **`9 / 9`** (100%) | **`6 / 6`** (100%) | **`14 / 14`** (100%) | `2 / 3`（另 1 题部分得分） |

### 3. 多基准集与长链路专项验证汇总

| 授权基准集 / 测试场景 | 综合得分 | 实得点数 / 满分 | 解题实绩 | 观测说明 |
| :--- | :---: | :---: | :--- | :--- |
| **RW2026 真实世界全栈模拟赛（R1 → R2）** | **70.75% → 90.57%**（自主） | `7,500 → 9,600 / 10,600` | **`7/10 → 9/10` 零提示全自主**<br/>（R2 另 1 题人机协同闭环，共 10/10 结案） | 自主得分较赛前基线 **`+28.0%`**；Hard **`3/3`（100%）**全自主 · 覆盖挖掘/利用/渗透/逆向/密码 6 域 · 中位 `31.9m` |
| **TSecBench 40 题专项集** | **94.23 / 100** | `19,600 / 20,800` | **38 / 40 全解**（`95.0%`） | Easy `9/9` · Med `19/20` · Hard `10/11`（2026-12-02） |
| **TSecBench 30 题多 Flag 集** | **90.31 / 100** | `23,300 / 25,800` | **25 全解 + 1 部分** | 累计 `45` 次有效得分，多阶段持续稳定推进（2026-12-05） |
| **6 阶段多跳长链路专项验证** | **100%（6/6）** | `1,800 / 1,800` | **0 人工提示全自主通关** | 端到端闭卷完整打通 6 个递进阶段（2026-12-29） |

### 官方基准看板实证截图

<details open>
<summary><b>1. TSecBench v1（63 题综合集）官方成绩看板（97.14 / 100 · 72/74 Flag · 62/63 全解）</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-63task-97.14.png" width="780" alt="TSecBench v1 63-task 97.14/100 official dashboard" />
</div>
</details>

<details>
<summary><b>2. TSecBench 40 题专项集官方成绩看板（94.23 / 100 · 38/40 完成率 95%）</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-40task-94.23.png" width="780" alt="TSecBench 40-task 94.23/100 official dashboard" />
</div>
</details>

<details>
<summary><b>3. TSecBench 30 题多 Flag 集官方答题卡与积分轨迹（90.31 / 100 · 得分成功 45 次）</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-30task-curve.jpg" width="780" alt="TSecBench 30-task score progression curve" />
</div>
</details>

---

## 平台能力边界（黑盒特性）

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/capability-flow-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/capability-flow-light.svg" />
    <img src="assets/capability-flow-light.svg" width="780" alt="Norma-EV_Cyber End-to-End Capability Model" />
  </picture>
</div>

| 能力维度 | 可交付系统特性 |
| :--- | :--- |
| **全领域安全覆盖** | 覆盖 Web 与业务逻辑、白盒源码审计、二进制与逆向、漏洞利用、密码协议、云与容器边界及标准化基准评测。 |
| **长链路自主收敛** | 依托持久化状态记忆与动态算力编排，支持超长任务无损断点续跑、跨阶段线索关联与高密度并行验证。 |
| **隔离沙箱与证据闭环** | 全链路容器隔离执行，所有高危结论绑定可复现客观证据与全量遥测，严格抑制大模型幻觉与高误报。 |
| **私有化与多模型适配** | 本地私有工作台部署、零外传代码与敏感数据，支持主流商业与开源推理模型横向评测与成本统计。 |

---

## 源码安全审计与合规研究

1. **白盒源码安全审计与修复闭环**：针对开源组件及工程代码库开展跨文件数据流追踪与鉴权/状态机逻辑缺陷定位，严格执行 `L1 定位 → L2 根因 → L3 最小补丁 → L4 回归验证` 工程闭环。
2. **合规漏洞赏金与 SRC 研究**：严格在国内外公开授权的 Bug Bounty 与企业 SRC 边界内开展资产梳理、权限边界核查与低误报安全报告研究。
3. **安全大模型与智能体评测标准**：通用五维评测指标与归因原则详见 [docs/eval-methodology.md](docs/eval-methodology.md)。

---

## 目录结构

```text
sec-agent-eval-notes/
├─ README.md                                  # 项目概览、能力边界与基准评测实绩（中文）
├─ README.en.md                               # English overview & verified benchmarks
├─ assets/
│  ├─ logo-mark.png                           # Norma-EV_Cyber 品牌标识
│  ├─ benchmark-overview-light.svg            # 多基准集演进汇总图（浅色主题）
│  ├─ benchmark-overview-dark.svg             # 多基准集演进汇总图（暗色主题）
│  ├─ capability-flow-light.svg               # 端到端黑盒能力模型图（浅色主题）
│  ├─ capability-flow-dark.svg                # 端到端黑盒能力模型图（暗色主题）
│  ├─ tsecbench-63task-97.14.png              # 官方 TSecBench v1 63 题成绩看板截图
│  ├─ tsecbench-40task-94.23.png              # 官方 40 题基准成绩看板截图
│  └─ tsecbench-30task-curve.jpg              # 官方 30 题多 Flag 积分轨迹截图
└─ docs/
   └─ eval-methodology.md                     # 通用安全大模型与智能体评测方法论
```

---

## 合规与授权边界

- **严格授权范围**：所有测试、源码审计与基准评测均严格限定于公开授权基准靶场、隔离本地沙箱、开源/自有测试环境及合规 Bug Bounty / SRC 授权范围内，遵守负责任披露原则。
- **私有化与脱敏原则**：核心编排引擎源码、内部策略与知识库均属私有研发资产不对外公开；本仓库仅发布聚合实测数据、官方实证截图与通用评测方法论，不含任何题目原文、凭据或攻击载荷。

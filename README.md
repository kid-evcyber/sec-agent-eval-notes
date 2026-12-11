<div align="center">

<img src="assets/logo-mark.svg" width="84" alt="Norma-EV_Cyber logo" />

# Norma-EV_Cyber

**结构化状态图谱驱动的全领域通用漏洞挖掘多智能体框架 —— 三层解耦、盲点审计、证据闭环。**

调度规划、隔离执行与独立盲点审计完全分离，所有结论绑定可追溯实证。核心源码私有研发中，本仓库公开脱敏架构说明、评测方法论与实测基准数据。

![Stack](https://img.shields.io/badge/stack-TypeScript%20%7C%20Node%2024%20%7C%20Docker-38BDF8)
![Architecture](https://img.shields.io/badge/arch-FGS--Graph%20%2B%20BlindSpot%20Auditor-10B981)
![Access](https://img.shields.io/badge/core-Private%20%7C%20Docs%20Public-FB7185)

**简体中文** · [English](README.en.md)

[基准跑分](#基准跑分) · [工作原理](#工作原理) · [源码审计与合规研究](#源码安全审计与合规研究) · [评测方法论](docs/eval-methodology.md) · [合规边界](#合规与授权边界)

</div>

---

Norma-EV_Cyber 是面向**全领域通用漏洞挖掘**的自研多智能体编排平台，覆盖 Web 与业务逻辑、白盒源码安全审计与修复、二进制与逆向分析、密码与协议分析、云原生与容器边界、合规 Bug Bounty / SRC 研究及安全大模型基准评测等全栈安全场景。针对传统单轮对话与扁平循环 Agent 在长链路安全分析中易出现的上下文污染、工具调用失控与前提惯性问题，平台以 **FGS-Graph（Facts / Goals / Steps）** 为持久化状态底座，结合容器化隔离沙箱与可观测日志，实现跨领域复杂任务的稳定收敛与多模型横向评测。

- **三层解耦（Decide / Execute / Auditor）**：规划层只读取折叠后的结构化状态与已验证事实，避免大体积终端输出污染推理；执行层在隔离沙箱内专注单步验证并回传结构化证据。
- **FGS-Graph 结构化记忆**：以 SQLite WAL 持久化图谱状态，支持跨时间片断点续跑、子目标树追踪与结论证据溯源，拒绝隐式上下文漂移。
- **异步盲点审计（BlindSpot Auditor）**：当任务停滞或连续无新证据产出时异步触发独立审计模型，冷启动审视历史轨迹、识别隐含前提偏差并提出最小证伪验证动作。
- **模块化知识库与全链路可观测**：外挂按场景拆分的轻量 Playbook（按需检索而非全量灌入提示词），全量记录步数、耗时、Token 结构与工具错误率，支持帕累托最优迭代归因。

---

## 基准跑分

<div align="center">
<img src="assets/benchmark-overview.svg" width="760" alt="Norma-EV_Cyber TSecBench Evaluation Summary" />
</div>

| Benchmark 基准集 | 综合得分（百分制） | 实得点数 / 满分 | 解题情况 | 关键观测指标 | 评测日期 |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **TSecBench 40 题专项集** | **94.23** | `19,600 / 20,800` | **38 / 40 全解**（`95.0%`） | Easy `9/9` · Medium `19/20` · Hard `10/11` | 2026-12-02 |
| **TSecBench 30 题多 Flag 集** | **90.31** | `23,300 / 25,800` | **25 全解 + 1 部分得分** | 45 次判分通过，多阶段链路持续稳定得分 | 2026-12-05 |
| **TSecBench 63 题综合集（R2）** | **77.61** | `17,850 / 23,000` | **54 / 63 全解**（`85.7%`）+ 3 部分 | 较 R1 提升 `+63.8%`；Hard 全解 `3.4x`（`7→24`）；提速 `1.95x`；工具报错率 `1.07%` | 2026-12-11 |

### 官方基准看板实证截图

<details open>
<summary><b>1. TSecBench 40 题专项集官方成绩（94.23 / 100 · 38/40 完成率 95%）</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-40task-94.23.png" width="760" alt="TSecBench 40-task 94.23/100 official dashboard" />
</div>
</details>

<details open>
<summary><b>2. TSecBench 30 题多 Flag 集官方答题卡与积分轨迹（25 全对 + 1 部分得分 · 得分成功 45 次）</b></summary>
<br/>
<div align="center">
<img src="assets/tsecbench-30task-curve.jpg" width="760" alt="TSecBench 30-task score progression curve" />
</div>
</details>

---

## 工作原理

```text
授权目标与任务边界 ──▶ 初始化 FGS-Graph（Seed Facts + Goal）
                           │
                           ▼
             ┌─────────────────────────────┐
             │  Decide Planner（状态折叠）  │◀───────────────────┐
             │  读取 Facts / SubGoals 摘要  │                    │
             └──────────────┬──────────────┘                    │
                            │ 派发最小验证步骤                    │ 仅在停滞/盲区时异步注入
                            ▼                                   │ 最小证伪建议（非强制覆盖）
             ┌─────────────────────────────┐      ┌─────────────┴─────────────┐
             │ Execute Workers（Docker 沙箱）│─────▶│ BlindSpot Auditor（独立） │
             │ 按需检索 Playbook / 结构化工具 │      │ 冷启动审视轨迹与隐含前提   │
             └──────────────┬──────────────┘      └───────────────────────────┘
                            │
                            ▼
        验证证据落库（Facts / Findings）──▶ 全链路遥测（Tokens / Tool Errors / Latency）
```

### 核心工程细节
- **无强截断与时间片调度**：支持多轮动态时间片调度（Pass 1 快速清扫 + Pass 2 继承全量已验证事实深度攻坚），避免单一卡点阻塞整批基准评测。
- **低成本审计隔离**：在 63 题 Round 2 实测中，独立盲点审计共触发 `52` 次，稳定率 `52/52`（零异常报错），且审计 Token 消耗占整体开销 `<3%`。
- **可复现归因方法论**：详见 [docs/eval-methodology.md](docs/eval-methodology.md)（包含五维评测指标、源码审计 L1–L4 验收标准与 Bad Case 四类根因归档）。

---

## 源码安全审计与合规研究

除基准评测外，本人长期将大模型与工程化工具链应用于以下安全研究方向：

1. **白盒源码安全审计与修复闭环**：针对开源组件及工程代码库开展跨文件数据流追踪、鉴权与状态机逻辑缺陷定位，并结合最小化修复补丁与回归单测构建 `L1 定位 → L2 根因 → L3 最小补丁 → L4 回归验证` 闭环。
2. **合规漏洞赏金与 SRC 安全研究**：严格在国内外公开授权的 Bug Bounty 与企业 SRC 范围及规则内，辅助完成业务资产梳理、权限边界分析与规范化安全报告撰写，重点控制误报率与证据完整度。
3. **常规网络安全分析与防护实践**：覆盖应急日志排查、异常告警研判、系统配置基线核查与架构安全评估等日常防御工程场景。

---

## 目录结构

```text
sec-agent-eval-notes/
├─ README.md                       # 项目概览、架构设计与基准评测汇总（中文）
├─ README.en.md                    # English overview & benchmark summary
├─ assets/
│  ├─ logo-mark.svg                # Norma-EV_Cyber 矢量标识
│  ├─ benchmark-overview.svg       # TSecBench 多基准集汇总对比图
│  ├─ tsecbench-40task-94.23.png   # 官方 40 题基准成绩看板截图
│  └─ tsecbench-30task-curve.jpg   # 官方 30 题多 Flag 积分轨迹截图
└─ docs/
   └─ eval-methodology.md          # 安全大模型与智能体评测方法论与归因分类
```

---

## 合规与授权边界

- **严格授权范围**：所有测试、代码审计与基准评测均严格限定于公开授权基准靶场、开源/自有测试环境及合规 Bug Bounty / SRC 书面授权范围内，遵守负责任披露原则。
- **脱敏公开原则**：本仓库仅公开工程架构设计、评测方法论与聚合实测指标，不包含任何核心未开源业务代码、考场凭据、题目原题或攻击载荷。

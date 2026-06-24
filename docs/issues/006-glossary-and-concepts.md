# 术语与概念分层

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-006 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |

---

## 1. StormCortex 是什么 / 不是什么

| | |
|---|---|
| ✅ 独立 SRE 平台（Go） | ❌ StackStorm 扩展或 Pack |
| ✅ 事件驱动 + 原生 Agent | ❌ Stakpak fork |
| ✅ 借 ST2 + Stakpak **概念** | ❌ 1:1 复刻 ST2 代码或 API |
| ✅ 新 Pack / CortexFlow 格式 | ❌ Exchange Python Pack 直接运行 |

---

## 2. 名称：StormCortex 是否仍适用

**适用。** 作为独立产品：

- **Storm** — 事件驱动（Trigger / Rule / 自动化风暴）
- **Cortex** — 皮层智能（LLM / Agent / Rulebook）

不暗示「必须是 StackStorm 插件」。全称建议：

> **StormCortex — Event-Driven SRE Platform with Native AI Agent**

---

## 3. 硬路径 vs 软路径

| 层级 | 术语 | 格式 | 作用 |
|------|------|------|------|
| **硬** | Rule | YAML | 何时走哪条路 |
| **硬** | CortexFlow | YAML | 确定性多步执行 |
| **硬** | Action | YAML | 单次执行单元 |
| **软** | Rulebook | Markdown | Agent SOP（建议怎么想） |
| **软** | Agent | Session | 开放域推理 |
| **执行** | Execution | DB 记录 | 审计（硬） |

**常见误解纠正：**

| 误解 | 正确 |
|------|------|
| ST2 / 平台 = Rulebook | 平台是引擎；Rulebook 给 Agent 看 |
| Rulebook = 确定性保证 | Rulebook 是软约束；CortexFlow 才是硬保证 |
| Agent 可以直接改生产 | Agent 选 Tool → Approval → Runner 执行 |

---

## 4. 与行业术语 Runbook

| 术语 | 含义 |
|------|------|
| **Runbook** | 行业通称 — 运维手册 |
| **Rulebook** | Stakpak 命名 — Agent 用 markdown SOP |
| **CortexFlow** | StormCortex 命名 — 可执行 workflow |
| **Playbook** | Ansible 等 — 勿与 Pack 混淆 |

关系：Runbook 知识 → 沉淀为 **Rulebook（软）** + **CortexFlow（硬）**。

| 口语 / 行业 | StormCortex 术语 | 硬/软 |
|-------------|------------------|:-----:|
| Runbook | **Rulebook** | 软 |
| Playbook | **CortexFlow** | 硬 |
| 动作 / 工具 | **Action** | 硬 |
| 集成包 | **Pack** | 容器 |
| Agent 技能模块 | **Skill** | 软+硬边界 |

StormCortex **没有**名为 Runbook / Playbook 的一等类型，用 Rulebook 与 CortexFlow 区分「指导」与「执行」。

---

## 5. Pack、Action、Skill、Rulebook、Playbook 关系

### 5.1 一句话

**Pack 是容器；Action 是可执行原子；CortexFlow 是可执行 Playbook；Rulebook 是给 Agent 看的 Runbook；Skill 是 Pack 内可发现、可组合的 Agent 能力包。**

### 5.2 包含关系

```
Pack（交付与版本单元）
├── actions/          ← Action：最小执行单元
├── workflows/        ← CortexFlow（= 可执行 Playbook）
├── rules/            ← Rule：何时触发 Flow / Action / Agent
├── rulebooks/        ← Rulebook（= 软 Runbook）
├── skills/           ← Skill：Agent 能力包
├── profiles/
└── connectors.yaml
```

Skill **位于 Pack 内部**，不是与 Pack 平级的另一种交付格式。

### 5.3 关系图

```mermaid
flowchart TB
    subgraph Pack["Pack 容器"]
        ACT[Action]
        FLOW[CortexFlow]
        RULE[Rule]
        RB[Rulebook]
        SK[Skill]
    end

    RULE -->|触发| FLOW
    RULE -->|触发| ACT
    RULE -->|escalate| AG[Agent]

    FLOW -->|编排| ACT
    AG -->|Tool| ACT
    AG -->|读| RB
    SK -->|限定 tools + 注入| RB
    SK -->|引用| ACT
    SK -.->|可选绑定| RULE
```

### 5.4 各概念对照

| 概念 | 是什么 | 谁消费 | 自动执行 |
|------|--------|--------|:--------:|
| **Pack** | 自动化内容的安装/版本单元 | 平台 `pack register` | — |
| **Action** | 一次可调用操作（shell/http…） | Rule、CortexFlow、Agent | ✅ |
| **CortexFlow** | 多步 Playbook（分支、retry、human_gate） | Rule | ✅ |
| **Rulebook** | Runbook 的 Agent 版（Markdown SOP） | Agent、Skill | ❌ |
| **Skill** | 场景能力包：`allowed_tools` + Rulebook + 可选 Rule | Agent | ❌ 经 Agent 调 Action |
| **Rule** | 事件 → Flow / Action / Agent | cortex-reactor | ✅ 调度 |

### 5.5 Skill vs Rulebook vs Action

| | Rulebook | Skill | Action |
|--|----------|-------|--------|
| 粒度 | 一篇 SOP | 一个场景能力包 | 一个工具 |
| 格式 | Markdown | `SKILL.md` | YAML |
| 工具范围 | 不限制（靠 Profile） | **`allowed_tools` 子集** | 单个 ref |
| 类比 | 手册章节 | 「K8s 排障专员」岗位包 | 螺丝刀 |

### 5.6 Runbook 知识如何沉淀

```
Runbook（运维知识）
    ├─→ Rulebook（软）    指导 Agent 怎么想
    └─→ CortexFlow（硬）  Rule 触发后必按步执行

Incident 后：Agent 探索 → 人审 → 新 CortexFlow（Playbook 固化）
```

### 5.7 示例链路（磁盘满告警）

1. **Rule** → CortexFlow `disk_cleanup`（硬）
2. CortexFlow 依次调用 Action `check_disk`、`cleanup_logs`
3. 未解决 → **Rule** escalate → **Agent**
4. Agent 加载 **Skill** `disk-incident`（`allowed_tools` + **Rulebook**）
5. Agent 选 Tool → 仍通过 **Action** 执行 → Execution 审计

### 5.8 速记

> **Pack 装全部，Action 是手脚，CortexFlow 是硬剧本，Rulebook 是软手册，Skill 是 Agent 岗位包。**

---

## 6. Pack 目录结构

```
packs/myops/
├── pack.yaml
├── rules/
├── actions/
├── workflows/       # CortexFlow
├── rulebooks/
├── skills/
└── profiles/
```

---

## 7. 组件速查

| 组件 | 一句话 |
|------|--------|
| `cortex-ingest` | 外部事件 → Trigger |
| `cortex-reactor` | Trigger → Rule 匹配 |
| `cortex-flow` | Workflow 引擎 |
| `cortex-runner` | 执行 Action |
| `cortex-agent` | LLM 多轮 + Approval |
| `cortex-gateway` | Slack 等 Chat |
| `cortex-scheduler` | Cron 巡检 |
| `cortex-api` | REST + SSE |
| `cortexd` | All-in-one 进程 |

---

## 8. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿 |
| 0.2 | 2026-06-24 | 新增 §5 Pack / Skill / Rulebook / Playbook / Action 关系专节 |

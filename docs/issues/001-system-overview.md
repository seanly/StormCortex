# StormCortex 系统总览

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-001 |
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |

---

## 1. 是什么

**StormCortex** 是一套 **独立的开源 SRE 自动化平台**，原生集成 LLM Agent。

它不是 StackStorm 的 Pack、插件或 fork，而是：

- 借用 **StackStorm 的事件自动化核心概念**
- 借用 **Stakpak Agent 的 AI 运行时核心模式**
- **全部用 Go 实现**，面向现代部署（单二进制 / 容器 / K8s）

副标题：**Event-Driven SRE Platform with Native AI Agent**

---

## 2. 核心闭环

```
外部事件 → Trigger → Rule ─┬→ Workflow / Action  （硬路径 · ST2 血统）
                           └→ Agent + Rulebook    （软路径 · Stakpak 血统）
                                        ↓
                              Execution + Audit
```

**分工速记：**

| 层级 | 职责 | 血统 |
|------|------|------|
| **Rule / Workflow / Action** | 确定性保证 | StackStorm 概念 |
| **Rulebook** | Agent 操作手册（软约束） | Stakpak 概念 |
| **Agent** | 开放域推理 | Stakpak 概念 |
| **Execution / Audit** | 统一执行与治理 | StormCortex 平台 |

---

## 3. 为什么独立成系统

早期讨论曾将 StormCortex 定位为「ST2 上的增强层」。经架构评估后调整为 **独立系统**，原因：

| 考量 | 说明 |
|------|------|
| **技术栈** | 目标全 Go；ST2 为 Python 微服务 + Orquesta + MongoDB |
| **Workflow** | 不背负 Orquesta/YAQL；用 CortexFlow 新 DSL |
| **Agent 原生** | Rule type=`agent` 是一等公民，非后装 Bridge |
| **部署** | 单 `cortexd` 可跑；非 12 个 systemd 单元 + RabbitMQ |
| **边界清晰** | 不与 ST2 版本/生命周期绑定 |

与 ST2 的关系：**概念继承 + 可选 Pack 迁移工具**，非运行时依赖。

---

## 4. 架构一览

详见 [SC-ISSUE-002 — 最小功能最全架构](./002-minimal-architecture.md)。

```mermaid
flowchart LR
    subgraph SC["StormCortex (Go)"]
        R[cortex-reactor]
        F[cortex-flow]
        RUN[cortex-runner]
        A[cortex-agent]
        G[cortex-gateway]
        API[cortex-api]
    end

    subgraph BorrowedConcepts["借用的核心概念"]
        ST2[ST2: Trigger Rule Action Pack Audit]
        SP[Stakpak: Agent Approval Rulebook Profile Gateway]
    end

    ST2 -.-> R
    ST2 -.-> F
    ST2 -.-> RUN
    SP -.-> A
    SP -.-> G
```

---

## 5. 与上游项目对比

| 维度 | StackStorm | Stakpak Agent | StormCortex |
|------|------------|---------------|-------------|
| 定位 | 事件自动化平台 | DevOps AI Agent CLI | **SRE 平台（事件 + Agent）** |
| 语言 | Python | Rust | **Go** |
| 事件 Rule | ✅ 核心 | ❌ | ✅ |
| Workflow | Orquesta | ❌ | CortexFlow |
| LLM Agent | ❌ | ✅ 核心 | ✅ 原生 |
| Pack 生态 | Exchange 庞大 | ❌ | 新生态 |
| 部署 | 多服务 + MQ | 单机/autopilot | **cortexd 或微服务** |
| 关系 | 参考 | 参考 | **独立产品** |

---

## 6. 文档索引

| 编号 | 文档 |
|------|------|
| SC-ISSUE-001 | 本文 — 系统总览 |
| SC-ISSUE-002 | 最小功能最全架构 |
| SC-ISSUE-003 | 应用场景集 |
| SC-ISSUE-004 | Agent 生成 Pack 内容 |
| SC-ISSUE-005 | 上游参考（st2 / stakpak） |
| SC-ISSUE-006 | 术语与概念分层 |
| SC-ISSUE-007 | Go 实现可行性 |

---

## 7. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 独立系统定位；自 ST2-ISSUE-001 迁移改写 |
| 0.2 | 2026-06-24 | 明确非 ST2 扩展 |

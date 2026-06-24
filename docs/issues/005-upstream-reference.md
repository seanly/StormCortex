# 上游参考：StackStorm 与 Stakpak Agent

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-005 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |

---

## 1. 借用原则

| 原则 | 说明 |
|------|------|
| **借概念，不借代码** | 不重用的源码 fork |
| **借模式，不借产品** | 不依赖 ST2/Stakpak 运行时 |
| **可迁移，不兼容** | 可选 ST2 Pack 迁移工具，非 API 兼容 |

本地参考路径（开发机）：

- `../st2` — StackStorm
- `../stakpak-agent` — Stakpak Agent

---

## 2. 从 StackStorm 借什么

### 2.1 核心抽象（必须）

| 概念 | ST2 参考 | StormCortex |
|------|----------|-------------|
| Sensor | `st2reactor` sensor container | `cortex-ingest` 适配器 |
| Trigger | trigger instance + payload | `internal/trigger` |
| Rule | `st2reactor/rules/engine.py` | `internal/rule` |
| Action | action + runner_type | `internal/action` + `runner/` |
| Workflow | Orquesta（**仅概念**） | **CortexFlow**（新实现） |
| Pack | `contrib/packs` 结构思想 | `internal/pack` |
| Execution Audit | executions API | `internal/store` |
| Human gate | `inquirer` runner | CortexFlow `human_gate` + Approval |

### 2.2 不借什么

| ST2 组件 | 原因 |
|----------|------|
| Orquesta / YAQL | Python；用 CEL + CortexFlow |
| Python runners / pack venv | Go shell/http 为主 |
| MongoDB + mongoengine | PostgreSQL |
| RabbitMQ + kombu | **NSQ**（消息）+ **Redis**（缓存/锁，固定） |
| st2api OpenAPI 1:1 | 新 API `/v1/*` |
| StackStorm Exchange Pack | 新 Pack 格式 |
| chatops alias 正则 | Agent 自然语言 |
| 12 systemd 微服务 | cortexd 或少量 Go 服务 |

### 2.3 ST2 代码索引

| 路径 | 参考价值 |
|------|----------|
| `st2reactor/st2reactor/rules/engine.py` | Rule 匹配流程 |
| `st2reactor/st2reactor/rules/enforcer.py` | Rule → Action 调度 |
| `contrib/examples/rules/` | Rule YAML 样例 |
| `contrib/examples/actions/workflows/` | Workflow 编排思路（非语法） |
| `conf/st2.conf.sample` | 配置面参考 |
| `packaging/deb/scripts/post-install.sh` | 默认 Pack 列表参考 |

---

## 3. 从 Stakpak Agent 借什么

### 3.1 核心模式（必须）

| 概念 | Stakpak 参考 | StormCortex |
|------|--------------|-------------|
| Agent 循环 | `libs/agent-core` `run_agent` | `internal/agent` |
| ToolExecutor | trait 契约 | Action 即 Tool |
| Approval FSM | `agent-core/approval.rs` | `internal/approval` |
| AgentHook | lifecycle hooks | checkpoint / audit |
| Compaction | context overflow | 长 incident 压缩 |
| Rulebook | `stakpak rulebooks` | `internal/rulebook` |
| Profile | `config.toml` profiles | `cortex-config` |
| Gateway | `libs/gateway` | `cortex-gateway` |
| Autopilot | `cli/commands/autopilot` | `cortex-scheduler` |
| Secret 替换 | `libs/shared/secrets` | LLM 上下文 redaction |

### 3.2 不借什么

| Stakpak 组件 | 原因 |
|--------------|------|
| Rust 实现 | 用 Go 重写模式 |
| TUI (ratatui) | 二期 Web/CLI |
| Stakpak API / 远程 provider | BYOK LLM 直连 |
| MCP 全量内置 tools | 精简 + Action 映射 |
| ACP / Zed 集成 | 非首期 |
| shell 为主的无 Rule 自治 | 必须有 Rule/Workflow 硬路径 |

### 3.3 Stakpak 代码索引

| 路径 | 参考价值 |
|------|----------|
| `libs/agent-core/README.md` | Agent 架构契约 |
| `AGENTS.md` | 消息流、Approval、Profile |
| `libs/gateway/README.md` | Chat 路由 |
| `README.md` | Rulebook 格式、Autopilot 配置 |

---

## 4. 概念映射总表

```
StackStorm                    Stakpak                 StormCortex (Go)
─────────────────────────────────────────────────────────────────────
Sensor/Trigger          +     (无)              →    cortex-ingest
Rule                    +     (无)              →    cortex-reactor
Action/Runner           +     ToolExecutor      →    cortex-runner + agent tools
Workflow (Orquesta)     +     (无)              →    cortex-flow
Execution Audit         +     Session           →    cortex-store
(无)                    +     run_agent         →    cortex-agent
(无)                    +     Rulebook          →    cortex-rulebook
(无)                    +     Gateway           →    cortex-gateway
(无)                    +     Autopilot         →    cortex-scheduler
Pack                    +     Profile 片段      →    cortex-pack
```

---

## 5. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿 |

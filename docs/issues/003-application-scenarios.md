# StormCortex 应用场景集

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-003 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **关联** | [SC-ISSUE-002 架构](./002-minimal-architecture.md) |

---

## 1. 说明

场景标注：

| 标签 | StormCortex 实现 |
|------|------------------|
| **硬路径** | Rule → CortexFlow / Action（`cortex-reactor` + `cortex-flow`） |
| **软路径** | Rule type=`agent` 或 Gateway → `cortex-agent` |
| **混合** | 先硬后软 escalate |
| **人机** | Approval FSM 或 CortexFlow `human_gate` |

---

## 2. 场景分类

| 类别 | 场景数 |
|------|:------:|
| [告警与 Incident](#3-告警与-incident-响应) | 5 |
| [ChatOps / On-call](#4-chatops--on-call) | 4 |
| [巡检与预防](#5-巡检与预防) | 4 |
| [变更与发布](#6-变更与发布) | 4 |
| [容量与成本](#7-容量与成本) | 3 |
| [安全与合规](#8-安全与合规) | 3 |
| [知识沉淀](#9-知识沉淀) | 3 |

---

## 3. 告警与 Incident 响应

### 3.1 监控告警自动 triage（混合）

- **Trigger**：Alertmanager webhook → `cortex-ingest`
- **硬路径**：Rule → CortexFlow `ops.alert_triage`（check disk / pod / deploy）
- **软路径**：未 resolved → Rule `type: agent`，profile=`monitoring`
- **组件**：`cortex-reactor` → `cortex-flow` → `cortex-agent`

### 3.2 P0 Critical（混合 + 人机）

- **硬路径**：`notify_oncall` workflow + `p0_diagnostics`
- **软路径**：Agent 生成 Slack 摘要（Rulebook `pack/payments/p0`）
- **人机**：`ops_restart_*` 需 Approval FSM
- **Fallback**：Agent max_turns → workflow `p0_failover`

### 3.3 未知告警（软路径）

- Rule 默认 `type: agent`，事后沉淀为 CortexFlow + Rule

### 3.4 告警风暴（硬路径 + 软路径）

- Policy 限流合并 Trigger；Agent 批量根因分析

### 3.5 已知 auto-remediation（硬路径为主）

- Rule → `ops.disk_cleanup` workflow；失败 escalate Agent

---

## 4. ChatOps / On-call

### 4.1 Slack 自然语言运维

- `cortex-gateway` → Session → `cortex-agent`（profile=`ops`）
- Tool = 注册 Action；结果回频道

### 4.2 交接摘要（软路径 · readonly）

- Agent 拉 24h executions + open approvals → Rulebook 格式化

### 4.3 War room bot（混合）

- Workflow 建 channel；Agent 答状态/建议；执行走 Approval

### 4.4 批量审批

- `GET /v1/agent/sessions/{id}/decisions` + bulk approve

---

## 5. 巡检与预防

### 5.1 定时巡检（混合）

- `cortex-scheduler` cron → Phase A workflow → Phase B agent

### 5.2 发布门禁（硬 + 软）

- Workflow hard gates；yellow 项 Agent 解读

### 5.3 配置漂移

- Workflow diff → Agent 报告

### 5.4 SLO 周报

- Workflow 拉数据 → Agent 写报告

---

## 6. 变更与发布

### 6.1 金丝雀回滚（混合）

- 硬阈值 → workflow rollback；灰区 Agent + 人机

### 6.2 滚动重启（硬路径）

- Agent 仅解析意图；CortexFlow 执行

### 6.3 DB 变更（软 + 强人机）

- Rulebook 约束；`human_gate` 每步

### 6.4 Game Day

- Workflow 注入故障；Agent 记录时间线

---

## 7. 容量与成本

- 7.1 扩容建议（混合）
- 7.2 闲置资源（混合 + 人机 delete）
- 7.3 账单异常（软路径解读）

---

## 8. 安全与合规

- 8.1 高危 execution 审计 + Agent 摘要
- 8.2 密钥轮换（workflow 硬步骤 + Agent 解释）
- 8.3 合规扫描（workflow + Agent 映射条款）

---

## 9. 知识沉淀

### 9.1 Incident → Pack 草稿（软 → 硬）

Agent 生成 Rule + CortexFlow + Rulebook → PR → Pack 注册

### 9.2 新人问答（readonly agent）

### 9.3 Runbook 覆盖率分析

---

## 10. Profile 速查

| Profile | auto_approve | 典型场景 |
|---------|:------------:|----------|
| `readonly` | 只读 tools | 问答、报告 |
| `monitoring` | check/notify | 巡检、triage |
| `ops` | 否 | On-call |
| `content-author` | 否 | 仅写 Pack 草稿 |

---

## 11. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 自 ST2 讨论迁移；模块名改为 cortex-* |

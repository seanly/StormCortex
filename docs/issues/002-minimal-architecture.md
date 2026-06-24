# StormCortex 最小功能最全架构

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-002 |
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **详细设计** | [SC-ISSUE-010](./010-detailed-module-design.md) |

---

## 1. 设计目标

在 **不移植 StackStorm / Stakpak 源码** 的前提下，用 **Go 重写完整平台**，仅借用两者的 **核心概念与运行时模式**：

| 来源 | 借什么 | 不借什么 |
|------|--------|----------|
| **StackStorm** | Trigger / Rule / Action / Pack / Workflow / Audit 抽象 | Python、Orquesta、YAQL、MongoDB、RabbitMQ、Exchange Pack |
| **Stakpak Agent** | Agent 循环、Approval FSM、Rulebook、Profile、Gateway、Autopilot | Rust 实现、Stakpak API、TUI、MCP 全量工具集 |

**「最小功能最全」** 指：用最少模块覆盖 SRE 平台 **80% 关键能力**，避免 ST2 历史包袱，也避免 Stakpak 单机 DevOps 局限。

---

## 2. 能力边界（什么算 MVP+）

### 2.1 必须有的（MVP 核心）

| 能力 | 来源概念 | Go 模块 |
|------|----------|---------|
| 事件入口 | ST2 Sensor + Trigger | `cortex-ingest` |
| 规则路由 | ST2 Rule + criteria | `cortex-reactor` |
| 动作执行 | ST2 Action + Runner | `cortex-runner` |
| 工作流 | ST2 Workflow（简化） | `cortex-flow` |
| 审计 | ST2 Execution trail | `cortex-store` |
| Agent 循环 | Stakpak `run_agent` | `cortex-agent` |
| 工具审批 | Stakpak Approval FSM | `cortex-agent` |
| Rulebook | Stakpak rulebooks | `cortex-pack` |
| Profile | Stakpak profiles | `cortex-config` |
| Chat 入口 | Stakpak Gateway | `cortex-gateway` |
| 定时巡检 | Stakpak Autopilot schedule | `cortex-scheduler` |
| HTTP API + SSE | 两者兼有 | `cortex-api` |
| Pack 分发 | ST2 Pack | `cortex-pack` |

### 2.2 第一期可省略（后续迭代）

| 能力 | 原因 |
|------|------|
| ST2 Action Alias 正则 ChatOps | Agent 自然语言替代 |
| Orquesta / YAQL 全兼容 | 用 `cortex-flow` 新 DSL |
| Python Action / Pack venv | Go plugin + shell/http 为主 |
| LDAP / SAML | 先 OIDC + API Key |
| StackStorm Exchange 兼容 | 新 Pack 格式，可提供迁移工具 |
| st2web UI | **StormCortex Web Console**（[SC-ISSUE-012](./012-web-console-design.md)）；Chat 仍走 Gateway |

### 2.3  deliberately 不做

- 1:1 复刻 ST2 API（`/v1/actions` 等）
- 嵌入式 Python 跑旧 Pack
- 完整 Orquesta 语义

---

## 3. 逻辑架构

```mermaid
flowchart TB
    subgraph Ingress
        WH[Webhook / Alertmanager]
        CRON[Scheduler]
        CHAT[Gateway Slack/Discord]
        API_IN[API / CLI]
    end

    subgraph CortexReactor["cortex-reactor (ST2 核心)"]
        ING[Ingest → Trigger]
        RULE[Rule Engine]
        ROUTE{Hard or Soft?}
    end

    subgraph HardPath["硬路径 (ST2 核心)"]
        FLOW[cortex-flow Workflow]
        RUN[cortex-runner Actions]
    end

    subgraph SoftPath["软路径 (Stakpak 核心)"]
        AG[cortex-agent run_agent]
        RB[Rulebook + Profile]
        APR[Approval FSM]
    end

        subgraph Platform["Go 平台层"]
        STORE[(PostgreSQL)]
        CACHE[(Redis 缓存/锁)]
        BUS[NSQ 消息总线]
        API[cortex-api REST+SSE]
    end

    WH --> ING
    CRON --> AG
    CHAT --> AG
    API_IN --> API

    ING --> RULE --> ROUTE
    ROUTE -->|match| FLOW --> RUN
    ROUTE -->|escalate| AG
    AG --> RB --> APR --> RUN
    RUN --> STORE
    FLOW --> STORE
    AG --> STORE
    API --> STORE
    RULE --> BUS
    RUN --> BUS
```

---

## 4. Go 模块划分

> **Module：** `github.com/seanly/stormcortex`  
> 完整包设计、接口、领域模型见 **[SC-ISSUE-010](./010-detailed-module-design.md)**。

```
github.com/seanly/stormcortex/
├── cmd/          cortexd, cortex, cortex-api, cortex-reactor, cortex-runner, ...
├── internal/     app, domain, reactor, runner, flow, agent, store, cache, bus, ...
├── pkg/          cortexflow, packschema
├── packs/        内置 Pack
└── api/openapi/
```

### 4.1 部署形态

| 形态 | 命令 | 场景 |
|------|------|------|
| **All-in-one** | `cortexd` | 开发、PoC、小团队 |
| **拆分微服务** | 各 `cortex-*` | 生产 HA |
| **K8s** | Helm chart（见 `deploy/helm/`） | 平台级 SRE |

> 生产 HA 拓扑、RBAC、审计、灾备与 Pack 治理详见 **[SC-ISSUE-011 — 企业级架构](./011-enterprise-architecture.md)**。

---

## 5. 借用的 ST2 核心（概念 → Go 实现）

### 5.1 数据模型（最小集）

```go
// Trigger — 一次事件实例
type TriggerInstance struct {
    ID        string
    Type      string            // e.g. alertmanager.webhook
    Payload   map[string]any
    OccurredAt time.Time
}

// Rule
type Rule struct {
    Name     string
    Pack     string
    Trigger  TriggerRef
    Criteria map[string]Criteria // 简化 criteria
    Action   RuleAction          // action | workflow | agent
}

type RuleAction struct {
    Type       string // "action" | "workflow" | "agent"
    Ref        string
    Parameters map[string]any
    // agent 专用
    Profile    string
    Rulebooks  []string
    MaxTurns   int
    Fallback   string // workflow ref
}

// Action
type Action struct {
    Ref        string // pack.name
    Runner     string // shell | http | grpc
    Parameters JSONSchema
}

// Execution — 审计根对象
type Execution struct {
    ID           string
    ActionRef    string
    Status       string
    Input        map[string]any
    Output       map[string]any
    TriggerRef   *TriggerInstanceRef
    RuleRef      string
    AgentSession *string
    StartedAt    time.Time
    FinishedAt   *time.Time
}
```

### 5.2 Rule Engine（cortex-reactor）

对齐 ST2 `RulesEngine.handle_trigger_instance` 语义：

1. 创建 `TriggerInstance`
2. 查绑定该 trigger 的 rules
3. `Criteria` 匹配（equals, regex, jsonpath — 首期 3 种）
4. 匹配成功 → `RuleAction` 分发：
   - `action` → cortex-runner
   - `workflow` → cortex-flow
   - `agent` → cortex-agent（**StormCortex 扩展，ST2 无原生**）

### 5.3 Pack（cortex-pack）

目录结构（兼容 ST2 **思想**，非格式 1:1）：

```
packs/myops/
├── pack.yaml
├── triggers/          # 可选，多为 ingest 配置引用
├── rules/
├── actions/
├── workflows/         # CortexFlow YAML
├── rulebooks/         # Stakpak 风格 markdown
└── profiles/          # agent profile 片段
```

### 5.4 CortexFlow（替代 Orquesta）

**最小 Workflow DSL** — 够用即可：

```yaml
version: "1"
input: [host, service]
tasks:
  check:
    action: ops.check_disk
    input: { host: "{{ input.host }}" }
    next:
      - when: "output.usage_pct > 90"
        goto: cleanup
      - when: "else"
        goto: notify_ok
  cleanup:
    action: ops.cleanup_logs
    input: { host: "{{ input.host }}" }
  notify_ok:
    action: notify.slack
    input: { message: "disk ok" }
```

表达式：**CEL** 或简单模板（不用 YAQL）。支持：`sequential`、`when`、`retry`、`timeout`、`human_gate`（对齐 ST2 inquirer）。

### 5.5 Runners（cortex-runner）

| Runner | 说明 |
|--------|------|
| `shell` | 本地/SSH 命令（Go exec + gliderlabs/ssh） |
| `http` | REST 调用 |
| `grpc` | 内部服务 |
| `script` | 嵌入 starlark 或 lua（可选，二期） |

**无 Python runner** — 与 ST2 生态切割点；需要时用 shell 调 `python script.py`。

---

## 6. 借用的 Stakpak 核心（模式 → Go 实现）

### 6.1 Agent Runtime（cortex-agent）

端口 `stakpak-agent-core` 契约：

```go
type AgentConfig struct {
    Profile    string
    MaxTurns   int
    Model      string
    Rulebooks  []string
}

type ToolExecutor interface {
    Execute(ctx context.Context, call ProposedToolCall) (ToolResult, error)
}

type AgentHook interface {
    BeforeInference(ctx context.Context, state *AgentState) error
    AfterToolExecution(ctx context.Context, state *AgentState, result ToolResult) error
}

func RunAgent(ctx context.Context, cfg AgentConfig, exec ToolExecutor, hooks []AgentHook) (*AgentResult, error)
```

**Tool 来源：**

- 注册的 `Action` → 自动暴露为 LLM tool schema
- 外部 MCP server（可选，`cortex-mcp` 二期）

### 6.2 Approval FSM（cortex-agent/approval）

对齐 Stakpak：单工具 / 批量 approve、reject、cancel；与 `human_gate` workflow 节点、Gateway 按钮打通。

### 6.3 Rulebook（cortex-rulebook）

Stakpak frontmatter 格式；加载后注入 system prompt。与 Pack 同仓分发。

### 6.4 Profile（cortex-config）

```toml
[profiles.monitoring]
model = "anthropic/claude-sonnet-4-5"
max_turns = 8
allowed_tools = ["ops_*", "notify_*"]
auto_approve = ["ops_check_*"]
rulebooks = ["pack/core/monitoring"]

[profiles.ops]
auto_approve = false
require_approval_for = ["ops_restart_*", "ops_delete_*"]
```

### 6.5 Gateway + Scheduler

- **Gateway**：Slack/Discord → Session → `RunAgent` 或 Rule
- **Scheduler**：Cron → 触发 readonly Profile Agent 或 Rule

---

## 7. Hybrid Router（StormCortex 核心差异化）

ST2 原生无 `agent` action type；Stakpak 无 Rule Engine。**StormCortex 在 Rule 层统一：**

```yaml
# rules/disk_critical.yaml
name: disk_critical
trigger: alertmanager.webhook
criteria:
  alertname: DiskSpaceCritical
action:
  type: workflow          # 硬路径优先
  ref: ops.disk_cleanup
---
name: disk_critical_escalate
trigger: alertmanager.webhook
criteria:
  alertname: DiskSpaceCritical
  workflow_result: unresolved   # 二期：workflow 输出条件
action:
  type: agent
  profile: ops
  rulebooks: [ops/disk-incident]
  fallback: ops.manual_ticket
```

Chat 路径：

1. 尝试 Command 精确匹配（可选，兼容习惯）
2. 否则 → Agent（Stakpak 路径）

---

## 8. 存储、缓存与消息

| 组件 | 选型 | 替代 ST2 | 说明 |
|------|------|----------|------|
| 主库 | **PostgreSQL** | MongoDB | Execution、Rule、Pack、Audit |
| **缓存** | **Redis**（固定） | Redis coordination | 见 §8.1 |
| 消息总线 | **NSQ**（默认） | RabbitMQ | 见 §8.2；与 Redis 职责分离 |
| 审计冷归档 | PG + 可选 S3 | Mongo executions | |

**标准三件套：** PostgreSQL + **Redis（缓存）** + **NSQ（队列）**。

### 8.1 Redis 缓存（`internal/cache`）

Redis 为 **固定组件**，不承担默认消息队列职责（队列走 NSQ，见 §8.2）。

```go
type Cache interface {
    Get(ctx context.Context, key string) ([]byte, error)
    Set(ctx context.Context, key string, val []byte, ttl time.Duration) error
    Del(ctx context.Context, key string) error
    Lock(ctx context.Context, key string, ttl time.Duration) (Unlock func(), error)
}
```

**用途：**

| 用途 | Key 示例 | TTL |
|------|----------|-----|
| Gateway 会话路由 | `gw:route:{slack:channel:ops}` → session_id | 24h |
| Agent Session 热状态 | `agent:session:{id}` | 可配置 |
| 分布式锁 / 协调 | `lock:rule:{rule_id}`、`lock:exec:{id}` | 短 TTL |
| 告警去重 / 限流 | `dedup:alert:{fingerprint}` | 5–60m |
| LLM / API 限流 | `ratelimit:{tenant}:{api}` | 滑动窗口 |
| SSE  fan-out（可选） | Redis Pub/Sub `stream:{exec_id}` | — |
| Pack 元数据缓存 | `pack:action:{ref}` schema | 长 TTL + 失效 |

**配置：**

```toml
[cache]
driver = "redis"   # 当前仅支持 redis

[cache.redis]
url = "redis://127.0.0.1:6379"
db = 0
key_prefix = "cortex:"
pool_size = 32

# 可选 TTL 默认
session_ttl = "24h"
dedup_ttl = "15m"
```

**Dev / Compose：**

```yaml
redis:
  image: redis:7-alpine
  command: redis-server --appendonly yes
  ports: ["6379:6379"]
```

**注意：**

- Redis 与 NSQ **分工明确**：Redis = 快、短、锁/缓存；NSQ = 可靠任务投递。
- 不建议在同一 Redis 实例上同时跑 **Streams 作 bus** 与 heavy cache（内存争用）；标准方案 **bus 用 NSQ**。
- HA：Redis Sentinel 或 Redis Cluster（生产）；PoC 单实例即可。

### 8.2 消息总线（`internal/bus`）

`internal/bus` 定义统一接口，运行时通过 `[bus]` 配置选择 backend：

```go
type Bus interface {
    Publish(ctx context.Context, topic string, msg []byte) error
    Subscribe(ctx context.Context, topic, channel string, handler Handler) error
    Close() error
}
```

| Backend | 配置 `driver` | 典型场景 |
|---------|---------------|----------|
| **NSQ** | `nsq` | **默认** — 与 Redis 缓存分工，Go 原生 |
| **NATS JetStream** | `nats` | 已有 NATS、要回放 |
| ~~Redis Streams~~ | — | **不作为默认**；已固定 Redis 做缓存，避免同实例兼做队列 |

ST2 使用 RabbitMQ（kombu/AMQP）；StormCortex **不兼容** AMQP。

#### 8.2.1 NSQ（默认，配合 Redis 缓存）

**拓扑：**

```
cortex-reactor / cortex-flow  ──publish──►  nsqd
cortex-runner (×N)            ◄─consume──   topic + channel
nsqlookupd（可选，K8s/动态扩缩容时使用）
```

**Topic / Channel 映射（对齐 ST2 多队列语义）：**

| Topic | Channel | 生产者 | 消费者 | 说明 |
|-------|---------|--------|--------|------|
| `cortex.actions` | `runner` | reactor, flow, api | cortex-runner | 待执行 Action（负载均衡） |
| `cortex.actions.control` | `runner` | api, workflow | cortex-runner | cancel / pause / resume |
| `cortex.triggers` | `reactor` | ingest | cortex-reactor | 可选：Trigger 异步化 |
| `cortex.notifications` | `notifier` | runner, agent | notifier 服务 | 出站通知 |

- 同一 **channel** 下多 consumer → **每条消息只给一个 worker**（等同 ST2 多 actionrunner）。
- 不同 **channel** 同 topic → 广播（audit、stream 等扩展用）。

**配置示例：**

```toml
[bus]
driver = "nsq"

[bus.nsq]
# 静态部署：直连 nsqd，可不启 lookupd
nsqd_tcp_addresses = ["127.0.0.1:4150"]
# 动态部署（K8s）：
# nsqlookupd_http_addresses = ["nsqlookupd:4161"]

# 可选
max_in_flight = 60          # 对齐 ST2 actions_pool_size 思路
msg_timeout = "15m"         # 长任务需调大
```

**Dev / 单节点 `cortexd`：**

```toml
[bus]
driver = "nsq"
[bus.nsq]
nsqd_tcp_addresses = ["127.0.0.1:4150"]
# 本地起 nsqd: nsqd --broadcast-address=127.0.0.1
```

**注意：**

- 至少一次投递 → runner **必须幂等**（execution id 去重）。
- 消息处理中需 periodic `Touch()` 或调大 `msg_timeout`，避免长 Action 被 requeue。
- 与 **Redis 缓存** 并存：Redis 管 cache/lock，NSQ 管 action 队列。

#### 8.2.2 NATS JetStream

```toml
[bus]
driver = "nats"
[bus.nats]
url = "nats://127.0.0.1:4222"
stream = "CORTEX"
```

适用：需要 JetStream 持久策略、回放或与现有 NATS 基础设施统一。

#### 8.2.3 选型建议

| 场景 | 推荐 |
|------|------|
| **标准部署**（PG + Redis + NSQ） | `cache.redis` + `bus.nsq` |
| 已有 NATS 集群 | `cache.redis` + `bus.nats` |
| 从 ST2 迁移 | 重写 bus；缓存仍用 Redis |

#### 8.2.4 Docker Compose（PostgreSQL + Redis + NSQ）

```yaml
services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: cortex
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
  nsqd:
    image: nsqio/nsq
    command: /nsqd --broadcast-address=nsqd --lookupd-tcp-address=nsqlookupd:4160
  nsqlookupd:
    image: nsqio/nsq
    command: /nsqlookupd
  cortexd:
    depends_on: [postgres, redis, nsqd]
    environment:
      CORTEX_STORE_POSTGRES_URL: postgres://postgres@postgres/cortex?sslmode=disable
      CORTEX_CACHE_REDIS_URL: redis://redis:6379
      CORTEX_BUS_DRIVER: nsq
      CORTEX_BUS_NSQD_TCP: nsqd:4150
```

---

## 9. API 面（最小全集）

| 端点 | 用途 |
|------|------|
| `POST /v1/triggers` | 手动注入 trigger |
| `GET/POST /v1/rules` | Rule CRUD |
| `POST /v1/executions` | 执行 action |
| `GET /v1/executions/{id}` | 审计查询 |
| `POST /v1/agent/sessions` | 启动 Agent |
| `GET /v1/agent/sessions/{id}/events` | SSE 流 |
| `POST /v1/agent/sessions/{id}/decisions` | Approval |
| `GET/POST /v1/packs` | Pack 管理 |
| `POST /v1/gateway/webhook/{channel}` | Chat 回调 |

---

## 10. 安全（借 Stakpak 思想）

| 机制 | 说明 |
|------|------|
| Secret 替换 | LLM 只见占位符，Runner 侧注入 |
| Profile 白名单 | `allowed_tools` |
| RBAC | Pack / Action / Rule 级 |
| Audit | Execution ↔ AgentSession 双向索引 |
| `human_gate` | Workflow 与 Approval FSM 统一 |

---

## 11. 与 ST2 / Stakpak 功能对照

| 功能 | ST2 | Stakpak | StormCortex |
|------|:---:|:-------:|:-----------:|
| Trigger/Rule/Action | ✅ | ❌ | ✅ Go |
| Workflow | Orquesta | ❌ | ✅ CortexFlow |
| Agent 循环 | ❌ | ✅ | ✅ Go |
| Rulebook | ❌ | ✅ | ✅ |
| Gateway | chatops | ✅ | ✅ Go |
| Pack | ✅ | ❌ | ✅ 新格式 |
| Python Pack 兼容 | ✅ | ❌ | ❌ |
| 单二进制部署 | ❌ | 部分 | ✅ cortexd |
| LLM 原生 | ❌ | ✅ | ✅ |

---

## 12. 实施阶段

### Phase 1 — 骨架（8–10 周）

- [ ] `cortexd` + PostgreSQL + **Redis** + NSQ
- [ ] Trigger / Rule / shell Action / Execution 审计
- [ ] `cortex-api` REST
- [ ] 1 个 ingest（webhook）

### Phase 2 — 硬路径完整（6–8 周）

- [ ] CortexFlow v1（sequential + when + retry）
- [ ] Pack 加载与校验
- [ ] `human_gate` + 基础 RBAC

### Phase 3 — 软路径（8–10 周）

- [ ] `cortex-agent` RunAgent + Approval FSM
- [ ] Rulebook + Profile
- [ ] Action → Tool schema 自动生成
- [ ] Hybrid Router（rule type=agent）

### Phase 4 — 平台化（持续）

- [ ] Gateway（Slack）
- [ ] Scheduler / Autopilot
- [ ] MCP 出站
- [ ] Web Console（[SC-ISSUE-012](./012-web-console-design.md) — React + RBAC）
- [ ] Agent 生成 Pack 内容（SC-ISSUE-004）
- [ ] 企业级：OIDC、完整 RBAC、Pack 签名（SC-ISSUE-011）
- [ ] 企业级：OpenTelemetry 全链路 + Prometheus 告警模板
- [ ] 企业级：HA 部署（`deploy/ha`、`deploy/helm`）与 audit export

---

## 13. 名称是否仍适用

**StormCortex 仍然适合作为独立系统名称：**

- 不绑定 StackStorm 产品，只继承 **Storm**（事件风暴）隐喻
- **Cortex** 体现 Agent 智能层
- 作为独立 repo / 产品名无歧义

副标题建议：**StormCortex — Event-Driven SRE Platform with Native AI Agent**

---

## 14. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 最小功能最全架构初稿 |
| 0.2 | 2026-06-24 | §8.1 消息总线：NSQ 默认推荐 |
| 0.3 | 2026-06-24 | §8.1 Redis 固定为缓存；与 NSQ 职责分离；移除 Redis Streams 作 bus 默认选项 |
| 0.4 | 2026-06-24 | §4.1 指向 SC-ISSUE-011；Phase 4 补充企业级 checklist |
| 0.5 | 2026-06-24 | Web Console 指向 SC-ISSUE-012 |

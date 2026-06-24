# StormCortex 详细模块设计

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-010 |
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **参考** | `../st2`、`../stakpak-agent`、SC-ISSUE-001~008 |

---

## 1. 文档目的

在 [SC-ISSUE-002](./002-minimal-architecture.md) 架构基础上，给出 **可落地的 Go 模块划分**：

- 统一 module path：`github.com/seanly/stormcortex`
- 每个包的职责、接口、依赖、与 ST2 / Stakpak 的对应关系
- 领域模型、配置、存储、消息、API 的详细约定

企业生产部署（HA、RBAC、审计、可观测）见 **[SC-ISSUE-011](./011-enterprise-architecture.md)**。

---

## 2. Module 与仓库布局

### 2.1 Go Module

```
module github.com/seanly/stormcortex
go 1.22
```

单模块 monorepo；**业务代码不放 `pkg/` 根导出**（除非 Pack SDK），默认 `internal/` 封装。

### 2.2 目录树

```
github.com/seanly/stormcortex/
├── cmd/                          # 可执行入口
│   ├── cortexd/                  # all-in-one（dev / 小部署）
│   ├── cortex/                   # CLI：pack, agent, doctor, init
│   ├── cortex-api/
│   ├── cortex-reactor/
│   ├── cortex-runner/
│   ├── cortex-agent/
│   ├── cortex-gateway/
│   └── cortex-scheduler/
│
├── internal/                     # 私有实现
│   ├── app/                      # 依赖注入、生命周期、graceful shutdown
│   ├── config/                   # TOML + env 加载与校验
│   ├── domain/                   # 核心领域类型（无 IO）
│   ├── ingest/                   # Sensor 适配 → Trigger
│   ├── reactor/                  # Rule Engine + Enforcer
│   ├── flow/                     # CortexFlow 引擎
│   ├── runner/                   # Action 执行 + Runner 插件
│   ├── agent/                    # run_agent 循环
│   ├── gateway/                  # Chat 通道
│   ├── scheduler/                # Cron → Trigger / Agent
│   ├── api/                      # HTTP + SSE handlers
│   ├── store/                    # PostgreSQL repository
│   ├── cache/                    # Redis
│   ├── bus/                      # NSQ（默认）
│   ├── pack/                     # Pack 加载、校验、注册
│   ├── rulebook/                 # Rulebook / Skill 解析
│   ├── connector/                # Ingest/Outbound/MCP bridge
│   ├── auth/                     # RBAC、API Key、OIDC
│   ├── audit/                    # 审计 append-only
│   ├── llm/                      # LLM provider 抽象
│   ├── notify/                   # 出站通知
│   └── policy/                   # 并发、重试、限流
│
├── pkg/                          # 对外稳定 API（Pack 作者 / 工具）
│   ├── cortexflow/               # Flow DSL 解析与校验
│   └── packschema/               # pack.yaml JSON Schema 校验
│
├── packs/                        # 内置 Pack（core、examples）
├── api/openapi/                  # OpenAPI 3 spec
├── web/                          # React Web Console（见 SC-ISSUE-012）
├── deploy/                       # compose、helm（后续）
├── docs/issues/                  # 设计文档
├── go.mod
└── README.md
```

### 2.3 与参考项目布局对照

| StormCortex | StackStorm (`st2`) | Stakpak (`stakpak-agent`) |
|-------------|-------------------|---------------------------|
| `internal/reactor` | `st2reactor` | — |
| `internal/runner` | `st2actions` + runners | — |
| `internal/flow` | `st2actions/workflows` + orquesta | — |
| `internal/api` | `st2api` | `libs/server` |
| `internal/auth` | `st2auth` | — |
| `internal/agent` | — | `libs/agent-core` |
| `internal/gateway` | `contrib/chatops` | `libs/gateway` |
| `internal/scheduler` | timers + scheduler | `cli/commands/autopilot` |
| `internal/pack` + `rulebook` | `contrib/packs` | rulebooks + skills |
| `internal/llm` | — | `libs/ai` |
| `cmd/cortex` | `st2client` | `cli/` |

---

## 3. 分层架构

```mermaid
flowchart TB
    subgraph CMD["cmd/* 进程入口"]
        cortexd
        cortex_api[cortex-api]
        cortex_runner[cortex-runner]
    end

    subgraph APP["internal/app"]
        DI[Wire / 生命周期]
    end

    subgraph DOMAIN["internal/domain 纯领域"]
        T[Trigger Rule Action Execution Session]
    end

    subgraph CORE["核心业务"]
        ingest
        reactor
        flow
        runner
        agent
    end

    subgraph ADAPT["适配层"]
        api
        gateway
        scheduler
        connector
    end

    subgraph INFRA["基础设施"]
        store
        cache
        bus
        llm
        auth
        audit
    end

    CMD --> APP --> CORE
    CORE --> DOMAIN
    ADAPT --> CORE
    CORE --> INFRA
    ADAPT --> INFRA
```

**依赖规则：**

1. `domain` 不依赖任何 `internal/*` 或 `pkg/*`
2. `reactor/runner/flow/agent` 只依赖 `domain` + infra 接口
3. `api/gateway` 依赖 core，不反向依赖
4. `cmd/*` 仅组装 `internal/app`

---

## 4. 领域模型（`internal/domain`）

参考 ST2：`TriggerInstance`、`Rule`、`LiveAction`、`ActionExecution`；参考 Stakpak：`AgentRunContext`、Session。

### 4.1 核心类型

```go
package domain

// Environment — 部署环境（私有化多实例，非 SaaS tenant）
type Environment string

const (
    EnvDev     Environment = "dev"
    EnvStaging Environment = "staging"
    EnvProd    Environment = "prod"
)

// AuditEvent — append-only 审计事件（见 SC-ISSUE-011 §6.4）
type AuditEvent struct {
    ID           string
    OccurredAt   time.Time
    Environment  Environment
    ActorID      string
    ActorType    string         // user | service | system
    Action       string         // e.g. action.execute, pack.register
    ResourceType string
    ResourceRef  string
    RequestID    string         // X-Request-ID
    TraceID      string
    Outcome      string         // success | failure | denied
    Metadata     map[string]any // 脱敏后摘要
}

// Principal — 认证主体（API / OIDC）
type Principal struct {
    ID    string
    Type  string // user | service_account
    Roles []string
    Env   Environment
}

// --- ST2 血统 ---

type Trigger struct {
    Type string            // e.g. "alertmanager.webhook"
    Ref  string            // pack.name
}

type TriggerInstance struct {
    ID           string
    Trigger      Trigger
    Payload      map[string]any
    OccurredAt   time.Time
    Status       string    // pending|processing|processed|failed
    Environment  Environment
}

type Criteria struct {
    Field    string         // jsonpath 或 dot path
    Operator string         // eq|neq|regex|exists
    Value    any
}

type RuleActionType string
const (
    RuleActionWorkflow RuleActionType = "workflow"
    RuleActionAction   RuleActionType = "action"
    RuleActionAgent    RuleActionType = "agent"
)

type RuleAction struct {
    Type       RuleActionType
    Ref        string
    Parameters map[string]any
    // agent 专用
    Profile    string
    Skill      string
    Rulebooks  []string
    MaxTurns   int
    Fallback   string         // workflow ref
}

type Rule struct {
    ID        string
    Pack      string
    Name      string
    Ref       string            // pack.name
    Enabled   bool
    Trigger   Trigger
    Criteria  []Criteria
    Action    RuleAction
}

type Action struct {
    Ref        string            // pack.action_name
    Pack       string
    Name       string
    Runner     string            // shell|http|grpc
    Parameters JSONSchema
    Enabled    bool
}

type Execution struct {
    ID            string
    Status        string         // requested|scheduled|running|succeeded|failed|...
    ActionRef     string
    Input         map[string]any
    Output        map[string]any
    Error         string
    Environment   Environment
    TriggerInstID *string
    RuleRef       *string
    WorkflowID    *string
    AgentSessionID *string
    RequestID     string         // 链路 X-Request-ID
    StartedAt     time.Time
    FinishedAt    *time.Time
}

type WorkflowRun struct {
    ID         string
    FlowRef    string
    Status     string
    Input      map[string]any
    Context    map[string]any
    CurrentTask string
}

// --- Stakpak 血统 ---

type AgentSession struct {
    ID          string
    Profile     string
    Skill       string
    Status      string         // running|completed|failed|waiting_approval
    Source      AgentSource
    TurnCount   int
    CreatedAt   time.Time
}

type AgentSource struct {
    Type            string     // chat|schedule|rule|api
    TriggerInstID   *string
    RuleRef         *string
    Channel         string
}

type ApprovalRequest struct {
    ID          string
    SessionID   string
    ToolCallID  string
    ActionRef   string
    Parameters  map[string]any
    Risk        string         // low|medium|high
    Status      string         // pending|approved|rejected
}
```

### 4.2 ST2 对照

| domain 类型 | ST2 参考 |
|-------------|----------|
| `TriggerInstance` | `st2common/models/db/trigger.py` |
| `Rule` | `st2reactor/rules/engine.py` + Rule DB |
| `Execution` | `ActionExecutionDB` / LiveAction |
| `WorkflowRun` | Orquesta workflow execution（语义简化） |

---

## 5. 包级详细设计

### 5.1 `internal/config`

**职责：** 加载 `/etc/cortex/cortex.toml`，环境变量 `CORTEX_*` 覆盖。

```toml
[environment]
name = "prod"

[store.postgres]
url = "${VAULT:secret/cortex/pg}"
max_conns = 32

[cache.redis]
url = "redis://127.0.0.1:6379"
key_prefix = "cortex:"
session_ttl = "24h"

[bus]
driver = "nsq"
[bus.nsq]
nsqd_tcp_addresses = ["127.0.0.1:4150"]
max_in_flight = 60
msg_timeout = "15m"

[llm]
default_profile = "ops"

[profiles.ops]
model = "anthropic/claude-sonnet-4-5"
max_turns = 12
allowed_tools = ["*"]
auto_approve = []
require_approval_prefix = ["*_delete_*", "*_restart_*"]

[packs]
paths = ["/opt/cortex/packs"]
auto_reload = true

[api]
listen = "0.0.0.0:8080"

[auth]
mode = "api_key"   # api_key | oidc | hybrid
# 企业 RBAC、OIDC 见 SC-ISSUE-011 §5
```

**Stakpak 参考：** `~/.stakpak/config.toml` profiles、`autopilot.toml` 分离 → StormCortex 合并为 `[profiles.*]` + `[scheduler]` + `[gateway]`。

---

### 5.2 `internal/ingest`

**职责：** 外部事件 → `TriggerInstance` → 交给 reactor（同步或经 bus）。

**ST2 参考：** `st2reactor/sensor/*`、`st2reactor/container/process_container.py`

```go
type Adapter interface {
    Name() string
    Start(ctx context.Context, emit func(domain.TriggerInstance) error) error
    Stop(ctx context.Context) error
}
```

| Adapter | 来源 |
|---------|------|
| `WebhookAdapter` | ST2 `core.st2.webhook` |
| `AlertmanagerAdapter` | 常见集成 |
| `TimerAdapter` | ST2 `st2timersengine` |
| `ScheduleAdapter` | 转发 scheduler |

**流程：**

```
HTTP POST /hooks/am →  normalize payload → TriggerInstance → reactor.Handle()
```

---

### 5.3 `internal/reactor`

**职责：** Rules Engine — 对齐 ST2 `RulesEngine` + `RuleEnforcer`。

**ST2 参考：**

- `st2reactor/st2reactor/rules/engine.py` — `handle_trigger_instance`
- `st2reactor/st2reactor/rules/enforcer.py` — `_invoke_action`
- `st2reactor/st2reactor/rules/matcher.py`

```go
type Engine interface {
    HandleTriggerInstance(ctx context.Context, ti domain.TriggerInstance) error
}

type Matcher interface {
    Match(ctx context.Context, ti domain.TriggerInstance, rules []domain.Rule) ([]domain.Rule, error)
}

type Enforcer interface {
    Enforce(ctx context.Context, ti domain.TriggerInstance, rule domain.Rule) error
}
```

**Enforce 分支：**

```go
switch rule.Action.Type {
case domain.RuleActionWorkflow:
    return flowEngine.Start(ctx, rule.Action.Ref, params, meta)
case domain.RuleActionAction:
    return runner.Schedule(ctx, rule.Action.Ref, params, meta)
case domain.RuleActionAgent:
    return agentRuntime.StartSession(ctx, agentStartRequest{...})
}
```

**缓存（Redis）：** Rule 列表 cache key `pack:rules:{trigger_type}`；告警 dedup `dedup:alert:{fp}`。

---

### 5.4 `internal/flow`

**职责：** CortexFlow 工作流引擎（替代 Orquesta）。

**ST2 参考：** `st2actions/workflows/`、`st2common/services/workflows.py`（语义，非 YAQL）

```go
type Engine interface {
    Start(ctx context.Context, ref string, input map[string]any, meta ExecutionMeta) (string, error)
    Resume(ctx context.Context, runID string) error
    Cancel(ctx context.Context, runID string) error
}
```

**DSL：** 见 `pkg/cortexflow`；表达式用 **CEL** 或 Go template。

**节点类型（MVP）：**

| Task | 说明 |
|------|------|
| `action` | 调 runner |
| `when` | 条件分支 |
| `retry` | 重试策略 |
| `human_gate` | 对齐 ST2 inquirer + Agent Approval |
| `delay` | 等待 |

**持久化：** `workflow_runs` 表 + Redis 热状态 `flow:run:{id}`。

---

### 5.5 `internal/runner`

**职责：** 消费 NSQ `cortex.actions`，执行 Action。

**ST2 参考：** `st2actions/worker.py` — `ActionExecutionDispatcher`；`RunnerContainer`

```go
type Runner interface {
    Name() string
    Run(ctx context.Context, spec ActionSpec) (*RunResult, error)
}

type Scheduler interface {
    Schedule(ctx context.Context, actionRef string, input map[string]any, meta ExecutionMeta) (executionID string, error)
}
```

**Runner 实现：**

| Runner | ST2 对应 |
|--------|----------|
| `shell` | `local-shell-cmd` / `remote` |
| `http` | `http-runner` |
| `grpc` | 新 |

**NSQ 消费：**

- Topic `cortex.actions`, channel `runner`
- 多 `cortex-runner` 进程 = ST2 `st2actionrunner@N`
- `max_in_flight` 对齐 ST2 `actions_pool_size`

**幂等：** Redis `lock:exec:{id}` + PG status check。

---

### 5.6 `internal/agent`

**职责：** Stakpak `run_agent` 的 Go 实现。

**Stakpak 参考：** `libs/agent-core` — `run_agent`, `ToolExecutor`, `ApprovalStateMachine`, hooks

```go
type Runtime interface {
    RunAgent(ctx context.Context, req RunAgentRequest) (*RunAgentResult, error)
    SubmitDecision(ctx context.Context, sessionID string, d Decision) error
}

type ToolExecutor interface {
    Execute(ctx context.Context, call ProposedToolCall) (ToolResult, error)
}

type Hook interface {
    BeforeInference(ctx context.Context, s *SessionState) error
    AfterToolExecution(ctx context.Context, s *SessionState, r ToolResult) error
}
```

**Tool 来源：**

1. Pack Action → schema 自动生成 tool definition
2. MCP Connector（`internal/connector`）→ 前缀 `mcp_`

**ToolExecutor 实现：** 委托 `runner.Scheduler`（同步等待 execution 完成），写 `AgentSessionID` 到 Execution context。

**Approval：** `internal/agent/approval` FSM — 对齐 Stakpak `approval.rs`；高危走 `human_gate` 或 Gateway 按钮。

**Compaction：** 上下文超 token → `CompactionEngine` 接口；Rulebook/历史 execution 摘要。

---

### 5.7 `internal/gateway`

**职责：** Slack/Discord/Telegram → Agent 或 Rule。

**Stakpak 参考：** `libs/gateway` — dispatcher, router, store

```go
type Gateway interface {
    Start(ctx context.Context) error
    RouteInbound(ctx context.Context, msg InboundMessage) error
}
```

**Redis：** `gw:route:{routing_key}` → `session_id`（Stakpak GatewayStore 语义）。

---

### 5.8 `internal/scheduler`

**职责：** Cron → Trigger 或 Agent prompt。

**Stakpak 参考：** `cli/commands/autopilot` schedule

```toml
[[schedules]]
name = "health"
cron = "*/15 * * * *"
profile = "monitoring"
prompt = "Check cluster health"
# 或
rule_ref = "core.health_check"
```

---

### 5.9 `internal/pack` + `internal/rulebook`

**Pack 加载：** 扫描 `pack.yaml`、rules/、actions/、workflows/、rulebooks/、skills/

**ST2 参考：** `st2common/content/`、`st2ctl reload --register-all`

```go
type Registry interface {
    Load(ctx context.Context, path string) error
    Reload(ctx context.Context) error
    Actions() []domain.Action
    Rules() []domain.Rule
    Flows() []FlowDefinition
    Rulebook(uri string) (string, error)
    Skill(name string) (SkillDefinition, error)
}
```

**Skill：** 见 SC-ISSUE-006 §5；`skills/*/SKILL.md`

**对外校验：** `github.com/seanly/stormcortex/pkg/packschema`

---

### 5.10 `internal/store`（PostgreSQL）

**表（MVP）：**

| 表 | 内容 |
|----|------|
| `trigger_instances` | Trigger 实例 |
| `rules` | Rule 注册（或仅 pack 文件 + 缓存） |
| `executions` | 审计主表 |
| `workflow_runs` | Flow 状态 |
| `agent_sessions` | Agent 会话 |
| `agent_messages` | 可选，或 blob |
| `approval_requests` | 待审批 |
| `audit_log` | append-only |

**ST2 参考：** MongoDB collections → 关系型规范化。

---

### 5.11 `internal/cache`（Redis）

固定用途，见 SC-ISSUE-002 §8.1。

```go
type Cache interface {
    Get/Set/Del
    Lock/Unlock
    Publish/Subscribe  // 可选 SSE
}
```

Key 前缀：`cortex:`（可配置）。

---

### 5.12 `internal/bus`（NSQ）

见 SC-ISSUE-002 §8.2。

```go
type Bus interface {
    Publish(ctx context.Context, topic string, body []byte) error
    Consume(ctx context.Context, topic, channel string, handler func([]byte) error) error
}
```

| Topic | Channel | 消费者 |
|-------|---------|--------|
| `cortex.actions` | `runner` | cortex-runner |
| `cortex.actions.control` | `runner` | cortex-runner |
| `cortex.triggers` | `reactor` | cortex-reactor（可选异步） |

---

### 5.13 `internal/api`

**ST2 参考：** `st2api/controllers/v1/*`

**Stakpak 参考：** `libs/server` SSE sessions

| Method | Path | 说明 |
|--------|------|------|
| POST | `/v1/triggers` | 注入 trigger |
| GET/POST | `/v1/rules` | Rule CRUD（或 pack 驱动只读） |
| POST | `/v1/executions` | 执行 action |
| GET | `/v1/executions/{id}` | 查询 |
| GET | `/v1/executions/{id}/stream` | SSE 输出 |
| POST | `/v1/agent/sessions` | 启动 agent |
| GET | `/v1/agent/sessions/{id}/events` | SSE |
| POST | `/v1/agent/sessions/{id}/decisions` | Approval |
| POST | `/v1/packs/reload` | 热加载 |
| POST | `/v1/hooks/{name}` | Webhook ingest |
| GET | `/v1/audit/export` | 审计导出（NDJSON；需 audit:export） |
| GET | `/health/live` | 存活探针 |
| GET | `/health/ready` | 就绪探针（PG/Redis/NSQ） |

**Console 扩展 API（SC-ISSUE-012，待实现）：**

| Method | Path | 说明 |
|--------|------|------|
| GET | `/v1/auth/me` | 登录会话、roles、permissions、env_access |
| GET | `/v1/auth/permissions` | 角色定义（Enterprise Admin） |
| POST | `/v1/auth/check` | 可选：批量权限预检 |
| GET | `/v1/executions` | 列表 + filter + pagination |
| GET | `/v1/packs` | Pack 列表 |
| GET | `/v1/packs/{pack}/contents` | 只读文件树与内容 |
| POST | `/v1/packs/validate` | Pack 校验 |
| GET | `/v1/approvals` | 待审批队列 |
| GET | `/v1/agent/sessions` | Agent 会话列表 |
| GET | `/v1/dashboard/summary` | Dashboard 聚合指标 |

Web UI 页面、RBAC 映射见 **[SC-ISSUE-012](./012-web-console-design.md)**。

**请求头：** 所有 API 接受并回传 `X-Request-ID`（客户端未提供则服务端生成 UUID），写入 `AuditEvent.RequestID` 与 OTel baggage。

---

### 5.14 `internal/llm`

**Stakpak 参考：** `libs/ai` providers

```go
type Client interface {
    ChatCompletion(ctx context.Context, req ChatRequest) (ChatResponse, error)
    ChatCompletionStream(ctx context.Context, req ChatRequest) (Stream, error)
}
```

Provider：Anthropic、OpenAI、OpenAI-compatible（BYOK）。

---

### 5.15 `internal/connector`

见 SC-ISSUE-008 L4。

```go
type IngestConnector interface { ... }
type OutboundConnector interface { ... }
type MCPBridge interface { ... }
```

---

### 5.16 `internal/auth`

**职责：** 认证、RBAC 授权；MVP flat role，企业版完整 backend（SC-ISSUE-011 §5）。

**ST2 参考：** `st2auth`、`st2common/rbac/types.py`

```go
type Authenticator interface {
    Authenticate(ctx context.Context, cred Credentials) (domain.Principal, error)
}

type Authorizer interface {
    Authorize(ctx context.Context, p domain.Principal, perm Permission, resource ResourceRef) error
}

type RBACBackend interface {
    ListRoles(ctx context.Context) ([]Role, error)
    RolePermissions(ctx context.Context, role string) ([]Permission, error)
    AssignRole(ctx context.Context, principalID, role string) error
}

type Permission struct {
    Type     string // action_execute, pack_register, audit_export, ...
    Resource string // glob: action:core:*, pack:myops:*
}
```

---

### 5.17 `internal/audit`

**职责：** append-only 审计写入与导出；与 execution 解耦。

```go
type Recorder interface {
    Record(ctx context.Context, ev domain.AuditEvent) error
}

type Exporter interface {
    Export(ctx context.Context, filter ExportFilter) (io.ReadCloser, error)
}

type ExportFilter struct {
    Since       time.Time
    Until       time.Time
    Environment domain.Environment
    Format      string // ndjson
}
```

**约束：** `audit_log` 禁止 UPDATE/DELETE；retention 仅归档冷存储。

---

### 5.18 `internal/policy`

**职责：** 并发、重试、限流、LLM circuit breaker（SC-ISSUE-011 §8）。

```go
type RateLimiter interface {
    Allow(ctx context.Context, key string, limit RateLimit) (bool, error)
}

type ConcurrencyGate interface {
    Acquire(ctx context.Context, key string, max int) (release func(), err error)
}

type RetryPolicy interface {
    ShouldRetry(ctx context.Context, exec domain.Execution, attempt int) (bool, time.Duration)
}

type CircuitBreaker interface {
    Allow(ctx context.Context, name string) error
    RecordSuccess(ctx context.Context, name string)
    RecordFailure(ctx context.Context, name string)
}
```

**ST2 参考：** `st2common/policies/meta/retry.yaml`

---

### 5.19 `internal/app`

**职责：** 组装依赖，供 `cmd/cortexd` 与各微服务共用。

```go
type App struct {
    Config   *config.Config
    Store    store.Store
    Cache    cache.Cache
    Bus      bus.Bus
    Pack     pack.Registry
    Reactor  reactor.Engine
    Flow     flow.Engine
    Runner   runner.Scheduler
    Agent    agent.Runtime
    API      *api.Server
}

func New(cfg *config.Config) (*App, error)
func (a *App) Run(ctx context.Context) error
func (a *App) Shutdown(ctx context.Context) error
```

**cortexd：** 同进程起 reactor consumer + runner consumer + api + optional gateway。

**拆分部署：** 各 `cmd/cortex-*` 只起 App 子集 + 共享 PG/Redis/NSQ。

---

## 6. 进程与部署映射

| 进程 | 包依赖 | ST2 systemd |
|------|--------|-------------|
| `cortexd` | 全部 | 单机 all-in-one |
| `cortex-reactor` | ingest, reactor, bus | st2rulesengine + sensorcontainer |
| `cortex-runner` | runner, bus | st2actionrunner@N |
| `cortex-flow` | flow, runner | st2workflowengine（合并可选） |
| `cortex-agent` | agent, llm, runner | — |
| `cortex-api` | api, auth | st2api + st2auth |
| `cortex-gateway` | gateway, agent | chatops |
| `cortex-scheduler` | scheduler | st2scheduler + timers |

**标准依赖栈：** PostgreSQL + Redis + NSQ

---

## 7. 关键时序

### 7.1 硬路径：告警 → Workflow → Action

```
Alertmanager → ingest.Webhook
  → reactor.Engine.HandleTriggerInstance
  → Matcher → Rule(disk_cleanup)
  → flow.Engine.Start
  → runner.Schedule (check_disk) via NSQ
  → cortex-runner consumes → shell.Runner
  → store.UpdateExecution
```

### 7.2 软路径：Rule type=agent

```
reactor → agent.Runtime.RunAgent
  → pack.Rulebook + Skill allowed_tools
  → llm.Client tool_calls
  → approval.FSM (if needed)
  → ToolExecutor → runner.Schedule
  → store link AgentSessionID ↔ ExecutionID
```

### 7.3 Chat Gateway

```
Slack → gateway.RouteInbound
  → cache session routing
  → agent.RunAgent (profile=ops)
  → outbound connector → Slack thread
```

---

## 8. `cmd/cortex` CLI（规划）

| 命令 | 说明 |
|------|------|
| `cortex init` | 交互配置 |
| `cortex doctor` | 连通性检查 PG/Redis/NSQ/LLM |
| `cortex pack validate` | 校验 Pack |
| `cortex pack install` | 安装 Pack |
| `cortex skill init` | 创建 Skill 骨架 |
| `cortex agent run` | 本地试跑 Agent |
| `cortex rule test` | 对齐 ST2 `st2-run` / rule_tester |

---

## 9. 实现阶段与包优先级

| Phase | 包 | 交付 |
|-------|-----|------|
| P0 | `domain`, `config`, `store`, `cache`, `bus` | 基础设施 |
| P1 | `pack`, `ingest`, `reactor`, `runner`, `api` | 硬路径闭环 |
| P2 | `flow`, `policy`, `auth`, `audit` | Workflow + 治理 |
| P3 | `agent`, `llm`, `rulebook`, `approval` | Agent 闭环 |
| P4 | `gateway`, `scheduler`, `connector`, `notify` | 平台化 |

---

## 10. 测试策略

| 层级 | 方式 |
|------|------|
| `domain`, `pkg/cortexflow` | 单元测试 |
| `reactor`, `runner` | 集成测试 + testcontainers PG/Redis |
| `agent` | mock ToolExecutor + 录制 LLM |
| E2E | `packs/examples` + docker compose |

---

## 11. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿；module `github.com/seanly/stormcortex` |
| 0.2 | 2026-06-24 | Environment/AuditEvent；auth/audit/policy 企业接口；audit export API |
| 0.3 | 2026-06-24 | `web/` 目录；Console API stub；指向 SC-ISSUE-012 |

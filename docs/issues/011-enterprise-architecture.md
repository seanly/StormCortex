# StormCortex 企业级架构

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-011 |
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **参考** | SC-ISSUE-002、010、008；ST2 RBAC/HA/Audit；Stakpak Approval |

---

## 1. 文档目的

在 [SC-ISSUE-002](./002-minimal-architecture.md) MVP 架构与 [SC-ISSUE-010](./010-detailed-module-design.md) 模块设计基础上，补齐**私有化单租户**生产部署所需的企业级能力：

- 高可用与灾备（HA/DR）
- 身份认证与 RBAC
- 安全基线与审计
- 可观测性与 SRE 运维
- Pack 变更治理与能力分级

**不在本文范围：** SaaS 多租户全链路实现（见附录 A）；具体合规认证 checklist（SOC2/等保）。

---

## 2. 定位与部署模型

### 2.1 私有化单租户

StormCortex 企业版默认交付形态为**每客户独立部署**：

| 维度 | 约定 |
|------|------|
| **组织** | 单 `org_id`（配置固定，非运行时多租户） |
| **环境** | `dev` / `staging` / `prod` 三套独立实例或命名空间 |
| **隔离** | 配置 Profile + Pack overlay + Secret namespace，**非** DB 行级多租户 |
| **数据** | 每环境独立 PostgreSQL 实例（或 schema，推荐独立实例） |

多环境策略详见 [SC-ISSUE-008 §9](./008-customer-extensibility.md#9-私有化多环境与隔离)。

```toml
[environment]
name = "prod"           # dev | staging | prod
org_id = "acme-corp"    # 单值，审计与 Pack catalog 前缀

[packs.overlays]
base = "/opt/cortex/packs/base"
env = "/opt/cortex/packs/acme-prod"
merge_strategy = "env_wins"
```

### 2.2 与 MVP 的关系

| 层级 | 文档 | 关注点 |
|------|------|--------|
| 功能架构 | SC-ISSUE-002 | Hybrid Router、NSQ、Redis、CortexFlow |
| 模块实现 | SC-ISSUE-010 | 包结构、接口、领域模型 |
| **企业生产** | **SC-ISSUE-011（本文）** | HA、RBAC、审计、运维、治理 |

MVP（`cortexd` 单机）可完成 PoC；**生产必须**拆分微服务并启用本文 §3–§9 能力。

### 2.3 部署参考

| 形态 | 路径 | 场景 |
|------|------|------|
| PoC 单节点 | [deploy/compose/README.md](../../deploy/compose/README.md) | 开发、演示 |
| HA 参考拓扑 | [deploy/ha/README.md](../../deploy/ha/README.md) | 生产 VM / 裸金属 |
| K8s | [deploy/helm/README.md](../../deploy/helm/README.md) | 平台级 SRE、滚动升级 |

---

## 3. 参考拓扑（生产 HA）

### 3.1 逻辑架构

```mermaid
flowchart TB
  subgraph dmz [DMZ]
    GW[cortex_gateway]
    LB[Ingress_TLS]
  end
  subgraph app [Application_Tier]
    API[cortex_api xN]
    RE[cortex_reactor xN]
    RUN[cortex_runner xN]
    AG[cortex_agent xN]
    SCH[cortex_scheduler]
  end
  subgraph data [Data_Tier_HA]
    PG[(PostgreSQL_Primary_Replica)]
    RD[(Redis_Sentinel)]
    NSQ[(NSQ_Cluster)]
    VAULT[Secret_Backend]
  end
  subgraph obs [Observability]
    OTEL[OTel_Collector]
    PROM[Prometheus]
    LOG[Log_Aggregator]
  end
  LB --> GW
  LB --> API
  GW --> API
  API --> PG
  RE --> NSQ
  RUN --> NSQ
  RUN --> PG
  AG --> PG
  SCH --> RE
  API --> RD
  RE --> RD
  RUN --> VAULT
  AG --> VAULT
  app --> OTEL
  OTEL --> PROM
  OTEL --> LOG
```

### 3.2 网络分区

| 区域 | 组件 | 暴露 |
|------|------|------|
| **DMZ** | `cortex-gateway`、Webhook 入口、Chat 回调 | 公网 / 企业 DMZ，TLS 终结 |
| **应用区** | `cortex-api`、`cortex-reactor`、`cortex-runner`、`cortex-agent` | 内网 only |
| **数据区** | PostgreSQL、Redis、NSQ、Vault | 内网 only，最小权限 SG |
| **观测区** | OTel Collector、Prometheus、日志聚合 | 运维网段 |

**原则：** Runner 与 Agent 持有 Secret 与内网 Action 执行权限，**不得**暴露公网端口。

### 3.3 组件副本建议（prod）

| 组件 | 最小副本 | 说明 |
|------|----------|------|
| `cortex-api` | 2 | 无状态，Ingress 负载均衡 |
| `cortex-reactor` | 2 | NSQ channel `reactor` 竞争消费 |
| `cortex-runner` | 3+ | NSQ channel `runner`；按 Action 并发调 `max_in_flight` |
| `cortex-agent` | 2 | LLM 长连接；会话亲和可选 Redis |
| `cortex-gateway` | 2 | Chat webhook 无状态 |
| `cortex-scheduler` | 1（主） | 单 leader 或 K8s lease |
| `nsqlookupd` | 3 | 奇数，避免脑裂 |
| `nsqd` | 3+ | 与 Runner 同 AZ 优先 |
| PostgreSQL | 1 主 + 1+ 从 | 同步/异步复制按 RPO 选 |
| Redis Sentinel | 3 sentinel + 1 主 2 从 | 见 SC-ISSUE-002 §8.1 |

### 3.4 控制面与数据面

| 面 | 组件 | 职责 |
|----|------|------|
| **控制面** | api、pack reload、auth、audit export | 配置、查询、治理 |
| **数据面** | reactor、runner、agent、NSQ | 事件驱动执行 |
| **入口面** | ingest webhook、gateway | 外部事件注入 |

升级时**先滚动控制面，再数据面**；Pack 热加载不影响已在途 Execution。

---

## 4. 高可用与灾备（HA/DR）

### 4.1 设计目标（非商业 SLA 承诺）

| 指标 | 建议目标 | 说明 |
|------|----------|------|
| **RPO** | ≤ 15 min | PG WAL 连续归档 + 定时 snapshot |
| **RTO** | ≤ 4 h | 含 DNS/Ingress 切换与 NSQ 重建 |
| **可用性** | 99.9% | 单 AZ 内组件 N+1 |

### 4.2 PostgreSQL

- **主从复制：** 生产强制 streaming replication；staging 可单实例。
- **备份：** 每日全量 + WAL 归档（`archive_mode=on`）；保留 30 天（可配置）。
- **恢复演练：** 每季度 restore 到隔离环境并跑 smoke test。
- **关键表：** `executions`、`audit_log`、`workflow_runs`、`agent_sessions` — 恢复后必须一致。

### 4.3 Redis

- **角色：** 仅 cache / lock / ratelimit / session routing（**非**消息持久化，见 SC-ISSUE-002）。
- **HA：** Redis Sentinel 或 Redis Cluster；PoC 单实例。
- **丢失影响：** Rule cache  miss → 重载 Pack；dedup 窗口失效 → 可能重复 trigger（可接受或缩短窗口）；session routing 丢失 → Chat 会话重建。
- **恢复：** 从空 Redis 启动即可；启动后 `pack reload` + cache warm。

### 4.4 NSQ

- **持久化：** 消息在 nsqd 磁盘；集群需多 nsqd + lookupd。
- **Consumer 故障：** 消息超时 requeue；Runner 幂等（`lock:exec:{id}` + PG status）。
- **全集群丢失：** 未消费 Action 丢失；**Trigger 可重放**（Webhook 源需支持或人工补发）。
- **恢复步骤：** 1) 恢复 PG  2) 启动 lookupd/nsqd  3) 启动 reactor/runner  4) 验证 queue depth = 0。

### 4.5 滚动升级

```
1. 暂停 Pack register（可选 maintenance 模式）
2. 滚动 cortex-api → gateway → agent → runner → reactor
3. DB migration（向前兼容 schema）
4. cortex pack reload
5. 退出 maintenance；监控 error rate / queue depth
```

**Schema 迁移：** 仅 additive 列/表；destructive 变更需双写过渡期。

### 4.6 故障降级

| 故障 | 降级行为 |
|------|----------|
| **Agent / LLM 不可用** | 硬路径（Rule → Workflow → Action）**继续**；`type=agent` Rule 走 `Fallback` workflow 或标记 failed + notify |
| **NSQ 积压** | reactor 仍写 PG trigger；告警 queue depth；限流新 trigger ingest |
| **Redis 不可用** | 降级无 cache（直读 PG/Pack）；ratelimit 放行或本地 token bucket |
| **Vault 不可用** | **拒绝**新 Execution（fail closed）；已在途用 cached short-lived token（若配置） |

---

## 5. 身份与访问控制

### 5.1 认证模式

| 模式 | 用途 | 阶段 |
|------|------|------|
| **API Key** | 自动化、CI、Connector、Runner 回调 | MVP |
| **OIDC** | 企业 IdP（Okta、Keycloak、Azure AD） | 企业版 P2+ |
| **mTLS** | 服务间（api ↔ runner 内网） | 生产推荐 |

```toml
[auth]
mode = "oidc"                    # api_key | oidc | hybrid

[auth.oidc]
issuer = "https://idp.example.com"
client_id = "${VAULT:secret/cortex/oidc_client_id}"
audience = "stormcortex-api"
role_claim = "groups"            # JWT claim → Role 映射

[auth.api_keys]
# 文件或 PG 表；支持 rotation、expires_at、scopes
```

**MVP：** `mode = api_key`，flat admin/operator/viewer 三角色。  
**企业版：** 启用 OIDC + RBAC backend（`internal/auth/rbac`）。

### 5.2 RBAC 模型

对齐 ST2 `PermissionType` 粒度，简化为 StormCortex 资源：

```
Role → []Permission → ResourcePattern
```

| 资源类型 | 权限 | 示例 |
|----------|------|------|
| `pack` | list, view, install, register, delete | `pack:core:*` |
| `action` | list, view, execute | `action:core:restart_*` |
| `rule` | list, view, modify, enable | `rule:myops:*` |
| `workflow` | list, view, execute | `workflow:myops:disk_cleanup` |
| `execution` | list, view | `execution:*` |
| `agent_session` | create, view, decide | `agent_session:*` |
| `approval` | view, decide | `approval:*` |
| `audit` | view, export | `audit:*` |
| `system` | pack_reload, maintenance | `system:admin` |

**内置角色（企业版默认）：**

| 角色 | 权限概要 |
|------|----------|
| `viewer` | 只读 execution、audit、pack list |
| `operator` | execute action/workflow；agent create；prod 只读 pack |
| `pack_author` | staging 环境 pack install/register |
| `admin` | 全权限；prod pack register 需双人审批（可选） |

### 5.3 环境级权限

| 环境 | prod 写操作 | prod execute 高危 action |
|------|-------------|--------------------------|
| dev | pack_author+ | operator+ |
| staging | pack_author+ | operator+ |
| prod | admin 或 approval workflow | operator + Approval FSM |

高危 action 匹配 `[profiles.*].require_approval_prefix`（见 SC-ISSUE-010 §5.1）。

### 5.4 接口约定（`internal/auth`）

```go
type Authenticator interface {
    Authenticate(ctx context.Context, cred Credentials) (Principal, error)
}

type Authorizer interface {
    Authorize(ctx context.Context, p Principal, perm Permission, resource ResourceRef) error
}

type Principal struct {
    ID       string
    Type     string   // user | service_account
    Roles    []string
    Env      string   // dev|staging|prod
}
```

所有 API handler **必须**在业务逻辑前调用 `Authorizer`；审计写入 `Principal.ID`。

**Web Console 集成：** 路由/按钮/环境三维 RBAC、403 体验、`GET /v1/auth/me` 见 **[SC-ISSUE-012 §3](./012-web-console-design.md)**。

---

## 6. 安全基线

### 6.1 Secret 管理

| 规则 | 说明 |
|------|------|
| Pack 内**禁止**明文密钥 | 使用 `${VAULT:path}` 或 K8s Secret 引用 |
| LLM prompt **脱敏** | 执行前 mask 已知 secret pattern（对齐 ST2 `mask_secrets`） |
| API 响应 | execution output 中 secret 字段 redact |
| 轮换 | Vault 动态 secret；API Key `expires_at` + 重叠轮换窗口 |

### 6.2 Pack 签名与来源

| 阶段 | 要求 |
|------|------|
| dev | 无签名，本地路径 |
| staging | 可选签名验证 |
| prod | **必须**验证 Pack 签名 + catalog 白名单 |

```
pack.yaml:
  signature:
    algorithm: ed25519
    public_key_id: "acme-pack-signing-2026"
    digest: sha256:...
```

- **Catalog：** `packs/catalog.yaml` 列出允许的 pack@version + pubkey。
- **Agent 生成 Pack：** 见 SC-ISSUE-004；prod register **必须**人审 + 签名。

### 6.3 审批链（prod 变更）

```
Pack PR (Git) → staging deploy → automated test
  → approval ticket (change mgmt)
  → prod pack register (admin + second approver)
  → audit_log 记录 pack_version、approvers
```

Workflow `human_gate` 与 Agent `ApprovalRequest` 共用 `approval_requests` 表。

### 6.4 审计日志

**append-only** `audit_log` 表；禁止 UPDATE/DELETE（仅 retention 归档）。

| 字段 | 说明 |
|------|------|
| `id` | UUID |
| `occurred_at` | UTC |
| `environment` | dev/staging/prod |
| `actor_id` | user 或 service_account |
| `actor_type` | user \| service \| system |
| `action` | e.g. `action.execute`, `pack.register`, `approval.decide` |
| `resource_type` | pack \| action \| execution \| ... |
| `resource_ref` | 资源标识 |
| `request_id` | `X-Request-ID` 链路 |
| `trace_id` | OpenTelemetry trace |
| `outcome` | success \| failure \| denied |
| `metadata` | JSON（脱敏后参数摘要） |

**导出：** `GET /v1/audit/export?since=&until=&format=ndjson` — 供 SIEM；需 `audit:export` 权限。

### 6.5 Agent / LLM 治理

| 控制 | 实现 |
|------|------|
| 模型 allowlist | `[profiles.*].model` 仅允许配置列表 |
| Token 预算 | 每 session `max_turns` + 每日 org 级 token counter（Redis） |
| Tool 边界 | Skill `allowed_tools` + RBAC `action:execute` 交集 |
| 内容过滤 | 可选 outbound filter hook（企业插件） |

---

## 7. 可观测性

### 7.1 分布式追踪

OpenTelemetry 贯穿：

```
trigger_id → rule_ref → execution_id → workflow_run_id → agent_session_id
```

| Span | 组件 |
|------|------|
| `ingest.receive` | ingest |
| `reactor.match` / `reactor.enforce` | reactor |
| `flow.task` | flow |
| `runner.execute` | runner |
| `agent.turn` / `agent.tool_call` | agent |
| `llm.completion` | llm |

**传播：** HTTP `traceparent`；NSQ message header 携带 trace context。

### 7.2 Prometheus 指标（核心）

| 指标 | 类型 | 说明 |
|------|------|------|
| `cortex_triggers_total` | counter | 按 trigger_type |
| `cortex_rules_matched_total` | counter | 按 rule_ref |
| `cortex_executions_total` | counter | 按 status, action_ref |
| `cortex_execution_duration_seconds` | histogram | Runner 耗时 |
| `cortex_nsq_depth` | gauge | topic/channel |
| `cortex_runner_in_flight` | gauge | 当前执行数 |
| `cortex_agent_sessions_active` | gauge | |
| `cortex_llm_requests_total` | counter | 按 model, outcome |
| `cortex_llm_tokens_total` | counter | input/output |
| `cortex_approval_pending` | gauge | |
| `cortex_api_requests_total` | counter | 按 route, status |

### 7.3 结构化日志

每行 JSON，必填字段：

```json
{
  "ts": "2026-06-24T12:00:00Z",
  "level": "info",
  "msg": "execution completed",
  "service": "cortex-runner",
  "environment": "prod",
  "request_id": "req-uuid",
  "trace_id": "abc123",
  "execution_id": "exec-uuid",
  "action_ref": "core.notify_slack"
}
```

**禁止** log 明文 secret；使用 `masked_fields`.

### 7.4 告警规则（建议）

| 告警 | 条件 | 严重度 |
|------|------|--------|
| NSQDepthHigh | `cortex_nsq_depth > 1000` 5min | warning |
| RunnerFailureRate | failed/total > 5% 10min | critical |
| LLMLatencyHigh | p99 > 60s | warning |
| ApprovalStale | pending > 30min | warning |
| AuditExportFailed | export job failed | warning |
| PGReplicationLag | lag > 60s | critical |

### 7.5 Health 端点

| 路径 | 说明 |
|------|------|
| `GET /health/live` | 进程存活 |
| `GET /health/ready` | PG + Redis + NSQ 连通 |
| `GET /health/deps` | 各依赖详情（admin only） |

---

## 8. 配额与韧性

### 8.1 Rate Limiting（Redis）

Key 模式：`ratelimit:{env}:{principal}:{api}` 滑动窗口。

| 限流对象 | 默认 |
|----------|------|
| API 全局 | 1000 req/min per IP |
| `POST /v1/executions` | 100/min per principal |
| `POST /v1/agent/sessions` | 20/min per principal |
| Webhook ingest | 500/min per hook name |
| LLM provider | 按 profile 配置 QPS |

### 8.2 Runner 并发

```toml
[runner]
max_in_flight = 60          # 每 runner 进程
global_max_concurrent = 200 # Redis 全局计数
per_action_limit = { "myops.heavy_job" = 2 }
```

### 8.3 Backpressure

- NSQ `max_in_flight` 与 Runner 进程数联动。
- reactor 在 queue depth > 阈值时拒绝新 trigger（503 + Retry-After）。
- Agent 队列满时 Chat 回复「系统繁忙，已转硬路径工单」（可配置）。

### 8.4 LLM Circuit Breaker

```
失败率 > 50%（1min）→ open 30s → half-open 探测
open 期间：agent Rule 走 Fallback workflow
```

成本预算：Redis `llm:budget:{env}:{day}` 超限 → 拒绝新 agent session，硬路径不受影响。

---

## 9. Pack 与变更治理

### 9.1 环境晋升流程

```mermaid
flowchart LR
  DEV[dev_Git_branch] --> STG[staging_register]
  STG --> TEST[automated_validation]
  TEST --> APR[change_approval]
  APR --> PROD[prod_register_signed]
```

| 步骤 | 动作 |
|------|------|
| 1 | Pack 变更仅在 Git；`cortex pack validate` CI 门禁 |
| 2 | staging `pack register` + smoke execution |
| 3 | 变更票关联 audit id |
| 4 | prod 注册 signed pack；`pack_version` immutable |
| 5 | 回滚：`pack register --version previous` |

### 9.2 Agent 生成内容

遵循 [SC-ISSUE-004](./004-agent-generated-content.md)：

- 生成 → validate → **人审** → staging → prod
- Agent **无** prod `pack.register` 权限

### 9.3 回滚

| 对象 | 策略 |
|------|------|
| Pack | 注册上一 signed version |
| Config | Git revert + rolling restart |
| Schema | 仅 forward migration；rollback 用兼容旧代码 |

---

## 10. 运维手册纲要

### 10.1 备份与恢复

| 组件 | 频率 | 保留 | 恢复优先级 |
|------|------|------|------------|
| PostgreSQL | 连续 WAL + 日 snapshot | 30d | P0 |
| Pack Git | 实时 remote | 永久 | P0 |
| Redis | 不备份（可重建） | — | P2 |
| NSQ | 不长期备份 | — | P2 |
| Vault | 按 Vault 策略 | — | P0 |

**恢复 Runbook 概要：**

1. 声明 incident；只读 mode（可选）
2. Restore PG 到目标时间点
3. 启动 Redis、NSQ 集群
4. 滚动启动 cortex-*；`cortex doctor`
5. `pack reload`；验证 sample execution
6. 恢复 ingest webhook

### 10.2 版本升级

- 阅读 release notes 与 migration 脚本
- staging 全量回归（硬路径 + agent smoke）
- prod 维护窗口或滚动升级（§4.5）
- 保留 N-1 版本镜像 7 天

### 10.3 密钥轮换

| 密钥 | 周期 | 步骤 |
|------|------|------|
| API Key | 90d | 双 key 重叠 → 撤销旧 key |
| OIDC client secret | 按 IdP 策略 | Vault 更新 → 滚动 api |
| Pack signing key | 年 | 新 key 并行验证 → 切换 catalog |
| TLS cert | 自动 ACME 或 年 | Ingress 滚动 |

### 10.4 Incident 响应

1. **Detect：** 告警 / 用户报告
2. **Triage：** queue depth、error rate、PG lag
3. **Mitigate：** 降级 agent、限流 ingest、扩容 runner
4. **Resolve：** root cause + patch
5. **Postmortem：** audit_log + trace 取证；更新 runbook

---

## 11. Community / Enterprise 能力矩阵

| 能力 | Community (OSS) | Enterprise |
|------|:---------------:|:----------:|
| 硬路径 Trigger/Rule/Action/Flow | ✅ | ✅ |
| Agent + Rulebook + Approval | ✅ | ✅ |
| `cortexd` 单机 | ✅ | ✅ |
| API Key 认证 | ✅ | ✅ |
| 基础 audit_log | ✅ | ✅ |
| OIDC / SSO | — | ✅ |
| 完整 RBAC + 环境权限 | 简化 3 角色 | ✅ |
| Pack 签名验证 | — | ✅ |
| prod 变更审批工作流 | — | ✅ |
| HA 参考部署 + Helm | 文档 + stub | ✅ 完整 chart |
| OTel + 企业 dashboard 模板 | 基础指标 | ✅ |
| Audit SIEM export | 只读 API | ✅ + 保留策略 |
| LLM 成本预算 / circuit breaker | 基础 | ✅ |
| 专业服务 / SLA | — | 可选 |

---

## 附录 A：SaaS 多租户（非本期）

若未来提供托管 SaaS：

- 全链路 `tenant_id`（store、cache key、NSQ topic 前缀）
- 行级 RLS 或 schema-per-tenant
- 强隔离 Runner 网络（tenant namespace）

私有化客户**无需**实现上述；仅作架构预留说明。

---

## 附录 B：上游参考

| 能力 | 参考 |
|------|------|
| RBAC PermissionType | ST2 `st2common/rbac/types.py` |
| HA 配置样例 | ST2 `conf/HA/st2.conf.sample` |
| Secret mask | ST2 `[api] mask_secrets` |
| Action retry policy | ST2 `st2common/policies/meta/retry.yaml` |
| Tool approval | Stakpak `approval` FSM |

---

## 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿；私有化单租户企业级架构 |
| 0.2 | 2026-06-24 | §5.4 增加 Web Console RBAC 交叉引用 → SC-ISSUE-012 |

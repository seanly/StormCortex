# 客户部署与扩展能力模型

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-008 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **关联** | [SC-ISSUE-002 架构](./002-minimal-architecture.md) |

---

## 1. 目标

StormCortex 部署到客户环境后，需支持：

1. **快速配置** — 环境、凭证、通知渠道、LLM，小时级可跑通
2. **低代码扩展** — Pack（Rule / Action / CortexFlow / Rulebook），无需改平台
3. **Skill 开发** — 可复用的 Agent 能力包（工具子集 + SOP + 触发条件）
4. **系统对接** — 对接客户现有监控、CMDB、工单、CI/CD、Chat
5. **深度扩展** — Go Connector 插件、MCP 出站、自定义 Runner（伙伴/原厂）

设计原则：**配置 < Pack < Skill < Connector < Go Plugin**，越往上越灵活、越需要工程能力。

---

## 2. 扩展能力分层

```mermaid
flowchart TB
    subgraph L1["L1 配置层 — 分钟级"]
        CFG[cortex.toml / Profile / Secrets]
        ENV[环境变量 / Vault 引用]
    end

    subgraph L2["L2 Pack 层 — 小时级"]
        RULE[Rules]
        FLOW[CortexFlow]
        ACT[Actions]
        RB[Rulebooks]
    end

    subgraph L3["L3 Skill 层 — 天级"]
        SK[Skill 包]
    end

    subgraph L4["L4 Connector 层 — 天~周"]
        ING[Ingest 适配器]
        OUT[Outbound 集成]
        MCP[MCP 客户端]
    end

    subgraph L5["L5 平台插件 — 周级+"]
        GO[Go Plugin SDK]
        RUN[Custom Runner]
    end

    L1 --> L2 --> L3 --> L4 --> L5
```

| 层级 | 谁来做 | 产物 | 是否重启平台 |
|------|--------|------|:------------:|
| **L1 配置** | 实施 / 客户运维 | `profiles`, webhook URL, API key | 否（热加载） |
| **L2 Pack** | 实施 / SRE | YAML + markdown | 否（pack reload） |
| **L3 Skill** | 实施 / 高级 SRE | `SKILL.md` + 可选 Pack 引用 | 否 |
| **L4 Connector** | 实施 / 集成工程师 | Connector 配置或 Go 模块 | Connector 进程 |
| **L5 Go Plugin** | 原厂 / 伙伴 | `.so` 或内置模块 | 视情况 |

---

## 3. L1 — 快速配置（客户 onboarding）

### 3.1 部署形态回顾

| 形态 | 客户场景 |
|------|----------|
| `cortexd` 单节点 | PoC、中小团队 |
| Docker Compose | 标准私有化 |
| K8s Helm | 大型客户 / 多环境 |

### 3.2 配置结构（建议）

```toml
# /etc/cortex/cortex.toml
[environment]
name = "acme-prod"
region = "cn-east-1"

[store]
postgres_url = "${VAULT:secret/cortex/pg}"

[cache]
driver = "redis"
url = "redis://redis:6379"
key_prefix = "cortex:"
session_ttl = "24h"

[bus]
driver = "nsq"   # nsq | nats

[bus.nsq]
nsqd_tcp_addresses = ["nsqd:4150"]
# nsqlookupd_http_addresses = ["nsqlookupd:4161"]  # K8s 动态部署时启用
max_in_flight = 60
msg_timeout = "15m"

[llm]
default_profile = "ops"
# BYOK — 客户自有 Key
[llm.providers.anthropic]
api_key = "${VAULT:secret/cortex/anthropic}"

[ingest]
enabled = ["alertmanager", "webhook", "scheduler"]

[gateway]
slack_bot_token = "${VAULT:secret/cortex/slack}"
default_channel = "#ops"

[packs]
paths = ["/opt/cortex/packs", "/opt/cortex/customer-packs"]
auto_reload = true
```

### 3.3 实施 CLI（规划）

```bash
# 交互式环境探测 + 配置生成
cortex init --interactive

# 校验依赖与连通性
cortex doctor

# 从模板生成客户 Pack 骨架
cortex pack scaffold --customer acme --templates monitoring,incident,chatops

# 导入客户 Alertmanager / Grafana webhook 模板
cortex ingest configure alertmanager --endpoint /hooks/am --labels service,severity

# 测试 LLM + 只读 Action
cortex agent test --profile readonly --prompt "列出可用工具"
```

**「快速配置」** = `cortex init` + 标准 Pack 模板 + Connector 配置模板，**不涉及写 Go**。

---

## 4. L2 — Pack 扩展（对接逻辑的主通道）

Pack 是客户级扩展的 **默认单元**（继承 ST2 思想）：

```
packs/customer-acme/
├── pack.yaml
├── connectors.yaml      # 引用 L4 Connector 实例
├── rules/               # 硬路径
├── workflows/
├── actions/             # shell/http — 调客户 API
├── rulebooks/           # 软路径 — Agent SOP
├── profiles/            # 客户专用 profile 片段
└── skills/              # L3，见下节
```

### 4.1 对接客户系统的典型 Action 模式

| 客户系统 | Action 实现 | Runner |
|----------|-------------|--------|
| 内部 REST API | `http` runner + Vault 凭证 | `http` |
| Kubernetes | `kubectl` / client-go 封装 | `shell` / `grpc` |
| Jenkins | HTTP 触发 build | `http` |
| 工单系统 | 创建 ticket API | `http` |
| 现有脚本 | 包装存量脚本 | `shell` |

凭证 **不进 LLM**：`${VAULT:...}` 或 Runner 侧 Secret Store 注入。

### 4.2 实施交付物清单

| 交付物 | 内容 |
|--------|------|
| **基础 Pack** | 监控 ingest Rule + 只读诊断 Flow |
| **客户 Pack** | 命名空间/服务/Runbook 定制 |
| **Profile 集** | readonly / monitoring / ops / change |
| **Approval 策略** | 生产变更人机矩阵 |

---

## 5. L3 — Skill 扩展（Agent 能力包）

### 5.1 Skill 是什么

**Skill** = 面向 Agent 的 **可发现、可组合能力单元**，介于 Rulebook（纯文本 SOP）与 Pack（全量自动化）之间。

借鉴 Stakpak `SKILL.md` 模式，StormCortex 定义：

```
packs/customer-acme/skills/k8s-incident/
├── SKILL.md
├── rulebooks/           # 可选，Skill 私有 SOP
└── pack_refs/           # 可选，引用的 action/workflow 列表
```

**SKILL.md 示例：**

```markdown
---
name: k8s-incident
description: Investigate and remediate Kubernetes incidents for ACME clusters
tags: [kubernetes, incident, acme]
allowed_tools:
  - acme_k8s_describe_pod
  - acme_k8s_logs
  - acme_k8s_restart_deployment
  - notify_slack
requires_profile: ops
rulebooks:
  - rulebooks/k8s-sop.md
triggers:
  - rule: rules/k8s_crashloop.yaml   # 可选：绑定硬路径 Rule
---

# Kubernetes Incident Skill

When investigating CrashLoopBackOff:
1. Always describe pod and fetch last 200 log lines first.
2. Never delete pods in namespace `payment-prod` without human_gate.
3. Prefer rollout restart over delete for Deployments.
```

### 5.2 Skill vs Rulebook vs Pack

| | Rulebook | Skill | Pack (full) |
|--|----------|-------|-------------|
| **目的** | 指导 Agent 怎么想 | **可发现的能力包** | 完整自动化 |
| **工具范围** | 无限制（靠 Profile） | **`allowed_tools` 子集** | Action 全集 |
| **触发** | 被动注入 | Rule / Chat / Schedule 可绑 | Rule 主动 |
| **开发门槛** | 低（markdown） | 低~中 | 中（YAML 全家桶） |
| **适合** | SOP 片段 | **产品化能力模块** | 客户整包交付 |

### 5.3 Skill 开发流程（给客户/伙伴）

```bash
# 创建 Skill 骨架
cortex skill init k8s-incident --pack customer-acme

# 校验 allowed_tools 与 Pack action 一致
cortex skill validate

# 本地试跑（不触发硬路径 Rule）
cortex agent run --skill k8s-incident --prompt "payment pod 一直重启"

# 发布到客户 Pack 仓库
cortex pack publish ./packs/customer-acme --registry customer.local
```

### 5.4 Skill 运行时

Agent 启动时：

1. 加载 Profile `allowed_tools`
2. 若指定 `--skill` 或 Rule `skill: k8s-incident` → **与 Skill 取交集**
3. 注入 Skill 内 Rulebook + SKILL.md body
4. Approval 仍走全局 Profile + Skill 内约束

---

## 6. L4 — Connector 扩展（对接现有系统）

Connector 是 **Ingress / Egress 适配器**，独立于 Pack，可被多个 Pack 引用。

### 6.1 Connector 类型

| 类型 | 方向 | 示例 |
|------|------|------|
| **Ingest** | 外 → Trigger | Alertmanager, PagerDuty, GitHub webhook, CMDB 变更事件 |
| **Outbound** | 平台 → 外 | Slack, 钉钉, 飞书, ServiceNow, JIRA |
| **Bridge** | 双向 | MCP Server（客户自建工具服务） |
| **Identity** | 认证 | OIDC, 客户 LDAP（二期） |

### 6.2 配置驱动 Connector（内置）

```yaml
# connectors/acme-alertmanager.yaml
apiVersion: cortex.io/v1
kind: Connector
metadata:
  name: acme-alertmanager
spec:
  type: ingest.alertmanager
  config:
    listen_path: /hooks/am/acme
    label_map:
      service: service
      severity: severity
    default_trigger: alertmanager.webhook
```

```yaml
# connectors/acme-servicenow.yaml
spec:
  type: outbound.servicenow
  config:
    instance: acme.service-now.com
    credentials: "${VAULT:secret/cortex/snow}"
    default_table: incident
```

### 6.3 MCP 对接客户现有工具

客户已有内部 MCP Server（文档库、CMDB、发布系统）：

```yaml
# connectors/acme-internal-mcp.yaml
spec:
  type: bridge.mcp
  config:
    url: https://mcp.internal.acme.com
    headers:
      Authorization: "${VAULT:secret/cortex/mcp-token}"
    tool_prefix: acme_          # 避免与客户 Pack action 重名
    expose_to: [agent, runner]  # agent 可推理；runner 可同步调
```

Agent Tool 列表 = **Pack Actions** ∪ **MCP Tools（经 prefix）**，受 Profile / Skill 过滤。

### 6.4 Go Connector SDK（L4+）

客户有私有协议时，实现 Go 接口：

```go
type IngestConnector interface {
    Name() string
    Start(ctx context.Context, emit TriggerEmitFunc) error
}

type OutboundConnector interface {
    Name() string
    Send(ctx context.Context, msg OutboundMessage) error
}
```

注册：`cortex connector register --plugin /opt/cortex/plugins/acme-cmdb.so`

---

## 7. L5 — Go 平台插件（原厂 / 伙伴）

| 插件类型 | 接口 | 用途 |
|----------|------|------|
| **Runner** | `Runner.Execute` | 特殊执行环境（Mainframe、SAP RFC） |
| **Ingest** | `IngestConnector` | 私有消息中间件 |
| **Criteria** | `CriteriaEvaluator` | 客户定制 Rule 匹配 |
| **LLM Provider** | `LLMClient` | 私有化模型 endpoint |
| **Secret Backend** | `SecretResolver` | 客户 Vault / 国密 KMS |

插件签名 + RBAC：仅 `pack-admin` 可安装插件。

---

## 8. 客户实施方法论（推荐）

### 8.1 阶段 0 — Discovery（1–3 天）

| 输入 | 输出 |
|------|------|
| 监控栈、Chat、工单、CI/CD、K8s/VM | 《集成清单》 |
| 现有 Runbook / 脚本 | Rulebook 迁移列表 |
| 变更审批流程 | Profile + human_gate 矩阵 |

### 8.2 阶段 1 — 基线（1 周）

- 部署 StormCortex + `cortex doctor`
- 接入 Alertmanager Ingest + Slack Outbound
- 安装 **baseline Pack**：只读 triage + 通知
- Profile：`monitoring`（只读 Agent）

### 8.3 阶段 2 — 客户 Pack（2–4 周）

- 客户命名空间 / 服务 Rule + CortexFlow
- Action 包装存量脚本与 API
- Rulebook + **Skills**（按场景：K8s / DB / 网络）

### 8.4 阶段 3 — 智能路径（2 周）

- Hybrid Router：未覆盖告警 → Agent
- Approval 与 Chat Gateway
- Scheduler 巡检

### 8.5 阶段 4 — 持续扩展

- Agent 生成 Pack 草稿 → 人审（SC-ISSUE-004）
- 新 Skill 上架内部 catalog
- MCP 对接客户新系统

---

## 9. 私有化多环境与隔离

> 企业生产级 HA、Secret、审计与 Pack 签名见 **[SC-ISSUE-011](./011-enterprise-architecture.md)**。

| 模式 | 说明 |
|------|------|
| **单客户多环境** | `dev/staging/prod` 三套独立实例 + Profile + Pack overlay（**主交付形态**） |
| **Pack overlay** | `packs/base` + `packs/acme-prod` 合并 |
| **配置分离** | Secret 全走 Vault；Pack 无密钥 |
| **多租户 SaaS**（可选） | `tenant_id` 全链路隔离（二期，见 SC-ISSUE-011 附录 A） |

```toml
[packs.overlays]
base = "/opt/cortex/packs/base"
env = "/opt/cortex/packs/acme-prod"
merge_strategy = "env_wins"
```

---

## 10. 扩展能力对照表

| 客户需求 | 推荐层级 | 交付时间 |
|----------|----------|----------|
| 改 LLM 模型 / 审批策略 | L1 Profile | 分钟 |
| 新告警规则 + 固定处理 | L2 Pack Rule + Flow | 小时 |
| 对接客户 REST API | L2 Action (http) | 小时 |
| 新 Chat 频道 | L1 Gateway 配置 | 小时 |
| 标准化「K8s 排障」Agent 能力 | L3 Skill | 1–2 天 |
| 对接客户 CMDB 事件流 | L4 Ingest Connector | 3–5 天 |
| 客户内部 MCP 工具 | L4 MCP Bridge | 1–3 天 |
| 私有二进制协议 | L5 Go Plugin | 1–3 周 |

---

## 11. 与上游概念映射

| StormCortex | 类似 |
|-------------|------|
| Pack | ST2 Pack |
| Rulebook | Stakpak Rulebook |
| Skill | Stakpak SKILL.md + allowed_tools |
| Connector | ST2 Sensor + ChatOps + Stakpak MCP proxy |
| Go Plugin | ST2 Runner 插件 + Stakpak plugin 提案 |
| `cortex init` | Stakpak onboarding + ST2 install |

---

## 12. 开放问题

1. Skill 是否进入独立 **Skill Registry**（跨 Pack 引用）？
2. MCP tool 与 Pack action 命名冲突策略 — `prefix` 是否强制？
3. ~~客户自助 **Pack/Skill 编辑器** — Web UI 还是 CLI + GitOps？~~ → **已决：** UI 只读浏览 + Git 深链；编辑走 GitOps（[SC-ISSUE-012 §5.6](./012-web-console-design.md)）
4. 实施伙伴 **认证计划**（Partner Pack 签名）？
5. **Pack 签名算法与 catalog 格式** — ed25519 + `packs/catalog.yaml` 是否作为企业版默认？（见 SC-ISSUE-011 §6.2）

---

## 13. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.3 | 2026-06-24 | `[cache]` 固定 Redis；与 `[bus]` NSQ 分离 |
| 0.4 | 2026-06-24 | §9 私有化多环境为主；指向 SC-ISSUE-011；§12 Pack 签名开放问题 |
| 0.5 | 2026-06-24 | §12 #3 Pack 编辑策略：GitOps + UI 只读（SC-ISSUE-012） |

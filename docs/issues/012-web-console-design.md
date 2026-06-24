# StormCortex Web Console 设计

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-012 |
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |
| **参考** | SC-ISSUE-002、010、011、008、004；ST2 st2web |

---

## 1. 目标与原则

### 1.1 定位

StormCortex Web Console 替代 StackStorm **st2web**，作为平台的**控制面 + 取证 + 治理**界面：

| 能力 | Console | 其他入口 |
|------|:-------:|----------|
| Execution / Workflow 审计 | ✅ | — |
| Agent Session / Approval | ✅ | Gateway（Slack）仅 Chat |
| Pack 浏览与 GitOps 链接 | ✅ | CLI `cortex pack` |
| 运维 Dashboard | ✅ | Grafana（外链） |
| 自然语言 Chat | ❌ | `cortex-gateway` |

### 1.2 设计原则

1. **GitOps-first Pack 变更** — UI 只读浏览 Pack 内容；编辑走 Git PR + CLI，不在 Console 内置 YAML 编辑器。
2. **后端 RBAC 唯一裁决** — UI 做路由/按钮/环境体验层防护；403 由 API 返回。
3. **实时优先** — Execution stdout、Agent 事件走 SSE，对齐 [010 §5.13](./010-detailed-module-design.md)。
4. **环境可见** — 全局 Environment Selector（dev/staging/prod）；请求带 `X-Cortex-Environment`。
5. **Secret 不可见** — input/output 展示服务端已 redact 字段；UI 不做二次 mask 逻辑复制。

### 1.3 与 Phase 4 关系

Web Console 属 [002 §12 Phase 4](./002-minimal-architecture.md) 平台化交付；分阶段见本文 §10。

---

## 2. 用户与角色

对齐 [SC-ISSUE-011 §5.2](./011-enterprise-architecture.md) 内置角色：

| 角色 | 典型用户 | 默认 Landing |
|------|----------|--------------|
| **viewer** | 审计、管理层 | Dashboard |
| **operator** | On-call SRE | Dashboard → Executions |
| **pack_author** | 平台工程师 | Packs |
| **admin** | 平台 Owner | Admin / Audit |

MVP 简化为三角色 flat mapping（admin / operator / viewer）；企业版启用完整 RBAC backend + OIDC。

---

## 3. RBAC 与 UI 权限

### 3.1 三层控制

```mermaid
flowchart TB
  subgraph ui [Web_Console]
    ROUTE[RouteGuard]
    BTN[PermissionGate]
    ENV[EnvironmentScope]
  end
  subgraph api [cortex_api]
    AUTH[Authorizer]
    AUDIT[audit_log]
  end
  ROUTE --> AUTH
  BTN --> AUTH
  ENV --> AUTH
  AUTH --> AUDIT
```

| 层级 | 机制 | 示例 |
|------|------|------|
| **路由级** | `RequirePermission` 包裹 `<Route>` | 无 `audit:view` → `/audit` 403 页 |
| **组件级** | `<PermissionGate perm="..." resource="...">` | 隐藏「Run action」 |
| **环境级** | `Principal.env` + Environment Selector | prod 无 `pack:register` → Reload 禁用 |

**原则：** UI 隐藏按钮不等于授权；所有写操作 API 必须再次 `Authorize`。

### 3.2 登录会话

```
GET /v1/auth/me
Authorization: Bearer <token> | X-API-Key: <key>
```

响应（企业版）：

```json
{
  "id": "user@acme.com",
  "type": "user",
  "roles": ["operator"],
  "permissions": [
    "execution:list",
    "execution:view",
    "action:execute:action:myops:*",
    "approval:decide"
  ],
  "environment": "prod",
  "env_access": ["dev", "staging", "prod"]
}
```

MVP 可简化为 `{ "role": "operator" }`；前端 `permissions.ts` 提供 role → permission 默认映射 fallback。

### 3.3 Permission 常量（与 011 一致）

| Permission | 说明 | UI 触发点 |
|------------|------|-----------|
| `execution:list` | 列表 | `/executions` |
| `execution:view` | 详情 | `/executions/:id` |
| `action:execute` | 执行 action | Run action 表单 |
| `workflow:execute` | 执行 flow | Run workflow |
| `rule:list` / `rule:view` | 只读 | Automation / Rules |
| `agent_session:create` | 新建会话 | Agent 入口（可选） |
| `agent_session:view` | 查看会话 | `/agent/sessions/:id` |
| `approval:view` | 待办列表 | `/approvals` |
| `approval:decide` | 审批 | Approve / Reject |
| `pack:list` / `pack:view` | 浏览 | `/packs` |
| `pack:register` | reload / register | Pack Reload 按钮 |
| `audit:view` | 审计列表 | `/audit` |
| `audit:export` | 导出 | Export 按钮 |
| `system:admin` | 系统管理 | `/admin/*` |

资源 glob 示例：`action:execute:action:core:restart_*` — 前端 `can('action:execute', 'action:core:restart_pod')` 做 glob 匹配。

### 3.4 内置角色 × 功能矩阵

| 导航 / 动作 | viewer | operator | pack_author | admin |
|-------------|:------:|:--------:|:-----------:|:-----:|
| Dashboard | ✅ | ✅ | ✅ | ✅ |
| Executions 列表/详情 | view | view | view | view |
| Run action / workflow | — | execute* | — | execute* |
| Agent Session | view | create+view | view | 全部 |
| Approvals decide | — | decide* | — | decide |
| Automation 只读 | ✅ | ✅ | ✅ | ✅ |
| Packs 浏览 | list+view | list+view | list+view | 全部 |
| Pack validate | — | — | staging | 全部 |
| Pack reload | — | — | staging | prod 需审批 |
| Audit 列表 | view | view | view | view+export |
| Admin | — | — | — | ✅ |

`*` 匹配 `require_approval_prefix` 的高危 action：UI 显示「需审批」，提交后进入 Approval 队列而非直接执行。

### 3.5 环境级 UI 规则

对齐 [011 §5.3](./011-enterprise-architecture.md)：

| 场景 | UI 行为 |
|------|---------|
| 仅有 staging `pack:register` | 默认环境 staging；切 prod 时 Pack 操作区 grey out + tooltip |
| prod 写操作 | Banner「需变更审批」；Reload 需 change ticket id |
| viewer @ prod | 全站只读；隐藏所有 CTA |
| 跨环境 | 列表/详情仅当前 `X-Cortex-Environment` 数据 |

### 3.6 403 与 Denied 体验

- **403 页：** 说明缺少的 permission、联系 admin；**不**暗示资源是否存在（与 API 一致）。
- **Denied 审计：** 后端 `audit_log outcome=denied`；UI 不重复写审计。
- **API Key（MVP）：** Settings 粘贴 Key → `sessionStorage`；未配置 role 时默认 `operator`。

### 3.7 前端 auth 模块

```
web/src/auth/
├── AuthProvider.tsx       # OIDC silent renew / API Key
├── useAuth.ts             # principal, roles, env_access
├── usePermission.ts       # can(perm, resourceRef?)
├── PermissionGate.tsx     # 条件渲染 children
├── RequirePermission.tsx  # Route guard → 403
└── permissions.ts         # Permission 常量 + MVP role fallback
```

---

## 4. 信息架构

### 4.1 主导航

```mermaid
flowchart TB
  subgraph nav [Primary_Navigation]
    HOME[Dashboard]
    EXEC[Executions]
    AGENT[Agent_Sessions]
    APPR[Approvals]
    AUTO[Automation]
    PACKS[Packs]
    AUDIT[Audit]
    ADMIN[Admin]
  end
  subgraph auto [Automation_Sub]
    RULES[Rules]
    ACTIONS[Actions]
    FLOWS[CortexFlows]
    TRIG[Triggers]
  end
  AUTO --> RULES
  AUTO --> ACTIONS
  AUTO --> FLOWS
  AUTO --> TRIG
```

### 4.2 路由表

| 模块 | 路由 | Permission（路由级） | MVP |
|------|------|----------------------|:---:|
| Dashboard | `/` | — | ✅ |
| Executions | `/executions` | `execution:list` | ✅ |
| Execution 详情 | `/executions/:id` | `execution:view` | ✅ |
| Agent Sessions | `/agent/sessions` | `agent_session:view` | P2 |
| Agent 详情 | `/agent/sessions/:id` | `agent_session:view` | P2 |
| Approvals | `/approvals` | `approval:view` | P2 |
| Rules | `/automation/rules` | `rule:list` | P1 |
| Actions | `/automation/actions` | `action:list` | P1 |
| Flows | `/automation/flows` | `workflow:list` | P1 |
| Triggers | `/automation/triggers` | — | P1 |
| Packs | `/packs` | `pack:list` | P1 |
| Pack 详情 | `/packs/:pack/*` | `pack:view` | P1 |
| Audit | `/audit` | `audit:view` | P3 |
| Admin | `/admin/*` | `system:admin` | P3 |
| Settings | `/settings` | — | ✅ |
| Forbidden | `/403` | — | ✅ |

### 4.3 全局 Layout

```
┌─────────────────────────────────────────────────────────┐
│ Logo │ Env: [prod ▼] │ Maintenance banner (optional)    │
├──────────┬──────────────────────────────────────────────┤
│ Nav      │  Breadcrumb                                │
│          │  ─────────────────────────────────────────  │
│ Dashboard│  Page content                              │
│ Exec...  │                                              │
│ ...      │                                              │
├──────────┴──────────────────────────────────────────────┤
│ User menu │ Settings │ Logout                          │
└─────────────────────────────────────────────────────────┘
```

- **Environment Selector：** 写入 React context + 所有 API `X-Cortex-Environment` header。
- **Maintenance mode：** `system:admin` 可开启；非 admin 见只读 banner。

---

## 5. 页面设计

### 5.1 Dashboard `/`

**权限：** 全员（数据范围按 role 过滤）

**布局：**

| 区域 | 内容 | 数据源 |
|------|------|--------|
| 指标卡片 | 24h 成功率、failed 数、pending approvals、active agent sessions | `GET /v1/dashboard/summary` |
| 表格 | 最近 failed executions（10 条） | `GET /v1/executions?status=failed&limit=10` |
| 快捷入口 | 待审批 badge → `/approvals` | summary |

**交互：** 点击 execution 行 → 详情；环境切换刷新全部 widget。

---

### 5.2 Executions

#### 列表 `/executions`

**权限：** `execution:list`

| 列 | 说明 |
|----|------|
| ID / 时间 | 可排序 |
| Action ref | 链接到 Automation action |
| Status | badge：running / succeeded / failed |
| Rule / Trigger | 关联 ref |
| Duration | |

**过滤器：** status、action_ref、时间范围、rule_ref。  
**分页：** cursor 或 offset；TanStack Query `keepPreviousData`。

#### 详情 `/executions/:id`

**权限：** `execution:view`

| 区块 | 内容 |
|------|------|
| Header | status timeline、action_ref、started/finished |
| Input / Output | JSON  viewer（secret 已 redact） |
| 关联 | rule_ref、workflow_run_id、trigger_instance_id、agent_session_id（链接） |
| Live log | SSE `GET /v1/executions/{id}/stream` |
| Trace | 外链 Grafana/Jaeger（`trace_id` query param） |

**组件级权限：** 无写操作（只读页）。

---

### 5.3 Agent Sessions

#### 列表 `/agent/sessions`

**权限：** `agent_session:view`

列：session id、profile、status、source（chat/rule/api）、turn_count、created_at。

#### 详情 `/agent/sessions/:id`

**权限：** `agent_session:view`；Approval 按钮需 `approval:decide`

| 区块 | 内容 |
|------|------|
| 消息时间线 | user / assistant / tool_call 气泡 |
| Tool call 展开 | parameters、result、链接 execution_id |
| Pending approval | 内联 Approve/Reject → `POST /v1/agent/sessions/{id}/decisions` |
| 实时 | SSE `GET /v1/agent/sessions/{id}/events` |

**新建会话（可选 P3）：** `POST /v1/agent/sessions` — 需 `agent_session:create`。

---

### 5.4 Approvals `/approvals`

**权限：** 列表 `approval:view`；操作 `approval:decide`

| 列 | 说明 |
|----|------|
| Risk | low / medium / high badge |
| Action ref | |
| Session | 链接 agent session |
| Requester | principal |
| TTL | 超时倒计时 |
| Actions | Approve / Reject |

**批量：** admin 可配置 enable；operator 默认单笔。  
**高危：** high risk 二次确认 modal。

---

### 5.5 Automation（只读 + 触发）

**权限：** 列表 `rule:list` / `action:list` / `workflow:list`；Run 需 `action:execute` / `workflow:execute`

#### Rules / Actions / Flows / Triggers

- 表格 + 详情侧栏或独立页
- 内容来自 Pack 注册表（只读 YAML 预览，`react-syntax-highlighter`）
- **Run action：** 动态表单（JSON Schema → React Hook Form + Zod）→ `POST /v1/executions`
- **Run workflow：** 同上 → workflow start API（待 `POST /v1/workflows/runs`）
- **Flow 可视化：** MVP 步骤列表 + YAML；DAG 图非 MVP

`<PermissionGate perm="action:execute" resource={actionRef}>` 包裹 Run 按钮。

---

### 5.6 Packs（GitOps）

**权限：** `pack:list` / `pack:view`；validate/reload 见 §3.4 矩阵

#### 列表 `/packs`

| 列 | 说明 |
|----|------|
| Name / Version | |
| Signed | ✅ / ⚠️ unsigned |
| Environment overlay | badge |
| Git | 外链 icon |

#### 详情 `/packs/:pack`

**Tabs：** Overview | Rules | Actions | Flows | Rulebooks | Skills

| Tab | 内容 |
|-----|------|
| Overview | pack.yaml 元数据、repository URL、version、签名状态 |
| 各资源 Tab | 文件树 + 只读预览（`GET /v1/packs/{pack}/contents`） |

**CTA 区：**

| 按钮 | Permission | 行为 |
|------|------------|------|
| 在 Git 中编辑 | — | 打开 `pack.yaml` repository.url + path |
| Validate | pack_author @ staging | `POST /v1/packs/validate` |
| Reload | pack:register | `POST /v1/packs/reload`；prod 需 ticket modal |

**不做：** Monaco 编辑、在线 save。

---

### 5.7 Audit `/audit`

**权限：** `audit:view`；Export 需 `audit:export`

- 过滤器：时间、actor、action、resource_type、outcome
- 表格 + 分页
- 行点击 → 跳转 execution / session / pack
- Export → `GET /v1/audit/export?since=&until=&format=ndjson`

---

### 5.8 Admin `/admin`

**权限：** `system:admin`

| 子页 | 内容 |
|------|------|
| `/admin/keys` | API Key CRUD、expires_at、scopes（Enterprise） |
| `/admin/roles` | 角色只读；Enterprise 编辑 → `GET /v1/auth/permissions` |
| `/admin/health` | `/health/deps` 依赖状态 |
| `/admin/maintenance` | 开启只读 maintenance mode |

---

### 5.9 Settings `/settings`

- API Key 配置（MVP 登录）
- 主题：light / dark / system
- 默认 environment（若 `env_access` 允许多环境）

---

## 6. React 技术栈

| 层 | 选型 | 理由 |
|----|------|------|
| 框架 | **React 18** + **TypeScript** | 类型安全、生态 |
| 构建 | **Vite** | 快、可 embed 到 Go release |
| 路由 | **React Router v6** | 嵌套 layout、RBAC guard |
| 数据 | **TanStack Query v5** | 缓存、pagination、retry |
| 实时 | **EventSource** + `useSSE` hook | execution / agent stream |
| 表单 | **React Hook Form** + **Zod** | Run action 动态 schema |
| UI | **shadcn/ui** + **Tailwind CSS** | 一致、暗色模式 |
| 代码预览 | **react-syntax-highlighter** | Pack 只读 YAML/MD |
| 图表 | **Recharts** | Dashboard 轻量指标 |
| 认证 | **oidc-client-ts** 或 BFF cookie | 对齐 011 OIDC |
| 测试 | **Vitest** + **Testing Library** + **MSW** | 组件与 API mock |
| i18n | **react-i18next**（P3 可选） | 企业客户 |

### 6.1 仓库布局

```
web/
├── README.md
├── package.json
├── vite.config.ts
├── src/
│   ├── app/              # router, providers, AppShell layout
│   ├── features/
│   │   ├── dashboard/
│   │   ├── executions/
│   │   ├── agent/
│   │   ├── approvals/
│   │   ├── automation/
│   │   ├── packs/
│   │   ├── audit/
│   │   └── admin/
│   ├── components/       # shared: DataTable, StatusBadge, JsonViewer
│   ├── api/              # client, hooks, types
│   ├── auth/             # §3.7
│   └── lib/              # sse, format, env context
└── public/
```

### 6.2 部署

- 构建产物 `web/dist/` 由 nginx sidecar 或 Ingress 静态托管
- 开发：`pnpm dev` + Vite proxy `/v1` → `cortex-api:8080`
- 生产：同源 `/` + `/v1`，避免 CORS；OIDC redirect 同域

---

## 7. API 集成

### 7.1 已有 API（010 §5.13）

| Method | Path | UI 用途 |
|--------|------|---------|
| POST | `/v1/executions` | Run action |
| GET | `/v1/executions/{id}` | 详情 |
| GET | `/v1/executions/{id}/stream` | SSE log |
| POST | `/v1/agent/sessions` | 新建 agent |
| GET | `/v1/agent/sessions/{id}/events` | SSE events |
| POST | `/v1/agent/sessions/{id}/decisions` | Approval |
| POST | `/v1/packs/reload` | Reload |
| GET | `/v1/audit/export` | Audit export |
| GET/POST | `/v1/rules` | Automation |

### 7.2 待补充 API（Console 依赖）

| Method | Path | UI 用途 |
|--------|------|---------|
| GET | `/v1/auth/me` | 登录会话 + permissions |
| GET | `/v1/auth/permissions` | Admin 角色定义 |
| POST | `/v1/auth/check` | 可选：批量按钮预检 |
| GET | `/v1/executions` | 列表 + filter |
| GET | `/v1/packs` | Pack 列表 |
| GET | `/v1/packs/{pack}/contents` | 只读文件树 + 内容 |
| POST | `/v1/packs/validate` | GitOps PR 前校验 |
| GET | `/v1/approvals` | Approvals 队列 |
| GET | `/v1/agent/sessions` | Session 列表 |
| GET | `/v1/dashboard/summary` | Dashboard 聚合 |
| POST | `/v1/workflows/runs` | Run workflow（P2） |

### 7.3 请求约定

| Header | 说明 |
|--------|------|
| `Authorization` | Bearer（OIDC）或省略用 API Key |
| `X-API-Key` | MVP 自动化 / Settings 配置 |
| `X-Request-ID` | 客户端生成 UUID；响应回传 |
| `X-Cortex-Environment` | dev / staging / prod |

### 7.4 错误处理

| Status | UI |
|--------|-----|
| 401 | 跳转登录 / Settings |
| 403 | `/403` 或 inline「无权限」 |
| 404 | 不区分「不存在」与「无权限」（与 API 一致） |
| 429 | Toast + Retry-After |
| 5xx | 错误边界 + 重试 |

---

## 8. 实时与通知

### 8.1 SSE

```typescript
// web/src/lib/useSSE.ts
function useSSE(url: string, onMessage: (ev: MessageEvent) => void)
```

- Execution log：详情页 mount 连接，unmount 关闭
- Agent events：同上；event type 区分 message / tool_call / approval

### 8.2 通知

| 场景 | MVP | 后期 |
|------|-----|------|
| 新 Approval | 轮询 `/v1/approvals?status=pending` 60s | WebSocket / SSE hub |
| Execution failed | Dashboard 刷新 | Browser Notification（opt-in） |

Header **Approvals** nav item 显示 pending count badge。

---

## 9. 企业特性

| 特性 | 说明 |
|------|------|
| **OIDC 登录** | Authorization Code + PKCE；logout 清 session |
| **Audit 只读** | viewer 可看不可 export |
| **SIEM export** | Audit 页 Export → NDJSON 下载 |
| **Maintenance banner** | 全站只读；admin 可关闭 |
| **Pack 签名 badge** | unsigned pack @ prod 红色警告 |
| **双人审批** | prod reload modal 第二 approver 字段（Enterprise） |

详见 [SC-ISSUE-011](./011-enterprise-architecture.md)。

---

## 10. 分阶段交付

| 阶段 | 范围 | 周期参考 |
|------|------|----------|
| **UI-MVP** | API Key 登录、Dashboard、Executions 列表/详情+SSE、Automation 只读、Settings | 4–6 周 |
| **UI-Agent** | Agent Session、Approvals、SSE events | 3–4 周 |
| **UI-Governance** | Packs 浏览、Git 链接、validate/reload + RBAC | 3–4 周 |
| **UI-Enterprise** | Audit、Admin、OIDC、环境权限、maintenance | 4–6 周 |

**依赖后端 Phase：** UI-MVP 需 P1 API（executions list）；UI-Agent 需 P3 agent；UI-Enterprise 需 P2 auth/audit。

---

## 11. 非目标

- Pack / CortexFlow **在线 YAML 编辑**（Monaco）— 走 GitOps
- **Slack 替代品** — Chat 仍用 Gateway
- **CortexFlow DAG 可视化编辑器**
- **内嵌 Grafana** — 仅外链 trace
- **OpenAPI codegen 脚本**（本阶段）

---

## 12. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿；React + RBAC 三维权限 + GitOps Pack 浏览 |

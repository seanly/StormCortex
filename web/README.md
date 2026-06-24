# StormCortex Web Console

React + TypeScript 前端（设计阶段骨架，尚未初始化应用代码）。

完整 UI 设计见 **[SC-ISSUE-012](../docs/issues/012-web-console-design.md)**。

## 技术栈（规划）

| 层 | 选型 |
|----|------|
| 框架 | React 18 + TypeScript |
| 构建 | Vite |
| 路由 | React Router v6 + RBAC route guards |
| 数据 | TanStack Query v5 |
| UI | shadcn/ui + Tailwind CSS |
| 认证 | OIDC（企业）/ API Key（MVP） |

## 目录结构（规划）

```
web/src/
├── app/              # router, AppShell, providers
├── features/
│   ├── dashboard/
│   ├── executions/
│   ├── agent/
│   ├── approvals/
│   ├── automation/
│   ├── packs/
│   ├── audit/
│   └── admin/
├── components/       # DataTable, StatusBadge, JsonViewer, ...
├── api/              # typed client + React Query hooks
├── auth/             # AuthProvider, PermissionGate, usePermission
└── lib/              # useSSE, environment context, formatters
```

## RBAC

- 后端 `Authorizer` 为唯一裁决；UI 做路由/按钮/环境体验层防护
- `web/src/auth/` — 见 SC-ISSUE-012 §3.7
- 登录会话：`GET /v1/auth/me`
- 环境头：`X-Cortex-Environment: dev|staging|prod`

## 开发（待 P4 实现）

```bash
cd web
pnpm install
pnpm dev          # Vite → proxy /v1 → cortex-api:8080
pnpm build        # dist/ 供 nginx / Go embed
pnpm test         # Vitest + Testing Library
```

## 部署

- 构建产物 `web/dist/` 由 Ingress 或 `cortex-api` nginx sidecar 静态托管
- 生产同源：`/`（UI）+ `/v1`（API）

## 分阶段

| 阶段 | 范围 |
|------|------|
| UI-MVP | Dashboard、Executions、Automation 只读、API Key |
| UI-Agent | Agent Session、Approvals、SSE |
| UI-Governance | Packs 只读 + Git 链接、validate/reload |
| UI-Enterprise | Audit、Admin、OIDC、环境权限 |

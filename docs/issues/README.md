# Design Issues & Proposals

StormCortex 架构与设计讨论文档（非用户手册）。

**Go Module：** `github.com/seanly/stormcortex`

## 阅读顺序

1. [SC-ISSUE-001 — 系统总览](./001-system-overview.md)
2. [SC-ISSUE-002 — 最小功能最全架构](./002-minimal-architecture.md)
3. **[SC-ISSUE-011 — 企业级架构](./011-enterprise-architecture.md)** ⭐ 生产部署必读
4. **[SC-ISSUE-010 — 详细模块设计](./010-detailed-module-design.md)** ⭐ 实现必读
5. **[SC-ISSUE-012 — Web Console 设计](./012-web-console-design.md)** ⭐ 前端必读
6. [SC-ISSUE-006 — 术语与概念](./006-glossary-and-concepts.md)

## 文档列表

| 编号 | 文档 | 说明 |
|------|------|------|
| [SC-ISSUE-001](./001-system-overview.md) | 系统总览 | 独立平台定位 |
| [SC-ISSUE-002](./002-minimal-architecture.md) | 最小功能最全架构 | PG + Redis + NSQ |
| [SC-ISSUE-003](./003-application-scenarios.md) | 应用场景集 | SRE 场景 |
| [SC-ISSUE-004](./004-agent-generated-content.md) | Agent 生成 Pack | 内容 authoring |
| [SC-ISSUE-005](./005-upstream-reference.md) | 上游参考 | st2 / stakpak |
| [SC-ISSUE-006](./006-glossary-and-concepts.md) | 术语与概念 | Pack / Skill 关系 |
| [SC-ISSUE-007](./007-go-implementation-feasibility.md) | Go 可行性 | 工作量 |
| [SC-ISSUE-008](./008-customer-extensibility.md) | 客户扩展 | Pack / Skill / Connector |
| **[SC-ISSUE-010](./010-detailed-module-design.md)** | **详细模块设计** | **包结构、接口、领域模型、API** |
| **[SC-ISSUE-011](./011-enterprise-architecture.md)** | **企业级架构** | **HA/RBAC/审计/可观测/运维/Pack 治理** |
| **[SC-ISSUE-012](./012-web-console-design.md)** | **Web Console 设计** | **React UI、RBAC、页面、API 映射** |

## 讨论溯源

部分内容整理自 `../st2/docs/issues/` 早期讨论，已按独立 Go 系统重写。

## 状态

| 项目 | 状态 |
|------|------|
| 设计文档 | Draft |
| 代码实现 | 未开始 |

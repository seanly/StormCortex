# Go 全栈实现可行性

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-007 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |

---

## 1. 问题

StormCortex 用 Go 实现 **整套系统**（借 ST2 + Stakpak 概念，非扩展 ST2），是否可行？

**结论：可行，且比「Go 复刻完整 ST2」更合理。** 因 deliberately 缩小范围、不兼容 Orquesta/Python Pack。

---

## 2. 为何可行

| 因素 | 说明 |
|------|------|
| **范围可控** | 最小功能全集（SC-ISSUE-002）≈ 8–10 个 Go 模块 |
| **无 Python 包袱** | 不实现 pack venv / Orquesta |
| **Agent 模式成熟** | Stakpak agent-core 契约可 port 到 Go |
| **Rule 引擎简单** | criteria 匹配 + 分发，无 YAQL |
| **Go 优势** | 单二进制、并发、K8s 友好 |
| **存储简化** | PostgreSQL 替代 MongoDB |

---

## 3. 工作量粗估（小团队 3–5 人）

| 阶段 | 周期 | 产出 |
|------|------|------|
| Phase 1 骨架 | 8–10 周 | Trigger/Rule/Action/Audit/API |
| Phase 2 硬路径 | 6–8 周 | CortexFlow + Pack + human_gate |
| Phase 3 软路径 | 8–10 周 | Agent + Approval + Hybrid Router |
| Phase 4 平台 | 持续 | Gateway、Scheduler、Console |

**总计 MVP+：** 约 **6–9 个月** 到可生产试点。

对比：**Go 1:1 复刻 ST2** 需 2–4 年且仍缺 Python 生态。

---

## 4. 技术风险

| 风险 | 缓解 |
|------|------|
| CortexFlow 能力膨胀 | 首期仅 sequential + when + retry |
| Agent 成本 | Hybrid Router；硬路径优先 |
| 无 Exchange Pack | 内置 core pack + 迁移 CLI |
| LLM 多 provider | 抽象 `LLMClient`；首期 OpenAI + Anthropic |
| SSH/远程执行安全 | Profile + Approval + 审计 |

---

## 5. 与「ST2 扩展方案」对比

| | ST2 扩展 StormCortex | 独立 Go StormCortex |
|--|---------------------|---------------------|
| 开发量 | 小（Bridge + Agent） | 中（全平台） |
| 部署 | ST2 依赖 | 独立 |
| Pack 生态 | 直接用 Exchange | 新建 |
| 长期维护 | 双栈 Python+Go | 单栈 Go |
| 定位 | 增强 | **独立产品** ✓ |

当前选择：**独立 Go 产品**。

---

## 6. 不建议的方向

- Go 嵌入 Python 跑 ST2 Pack（复杂度接近维护双系统）
- 首期实现 Orquesta 兼容层
- 无 Rule 引擎、纯 Stakpak 式 shell Agent（失去 ST2 核心价值）

---

## 7. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 初稿 |

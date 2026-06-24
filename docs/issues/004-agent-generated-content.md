# Agent 生成 Pack 内容

| 字段 | 内容 |
|------|------|
| **文档编号** | SC-ISSUE-004 |
| **状态** | Draft |
| **创建日期** | 2026-06-24 |

---

## 1. 摘要

StormCortex Pack 含 **Rule、Action、CortexFlow、Rulebook**。均可由 Agent 生成草稿，流程：

```
生成 → schema 校验 → 人审 PR → pack register
```

Agent 是 **作者助手**，不是 **无人发布流水线**。

---

## 2. 与 Rulebook / Workflow 区别

| 类型 | 格式 | 约束 |
|------|------|------|
| **Rulebook** | Markdown SOP | 软 — 指导 Agent |
| **CortexFlow** | YAML workflow | 硬 — 机器执行 |
| **Rule** | YAML | 硬 — 路由 |
| **Action** | YAML | 硬 — 执行单元 |

闭环：Incident → Agent 探索 → 生成 Pack 草稿 → 人审 → 下次走硬路径。

---

## 3. 生成难度

| 类型 | 难度 | Agent 适用 |
|------|:----:|:----------:|
| Action 元数据 | ⭐ | ✅ |
| Rule | ⭐⭐ | ✅ |
| CortexFlow | ⭐⭐⭐ | ⚠️ 需校验 |
| Rulebook | ⭐⭐ | ✅ |
| Go plugin action | ⭐⭐⭐⭐ | ❌ 需人写 |

---

## 4. content-author Profile

```toml
[profiles.content-author]
allowed_tools = ["pack_validate_*", "pack_draft_*", "pack_list_*"]
auto_approve = false
# 只能写 packs/_drafts/ 或开 PR，不能 register prod
```

---

## 5. 校验

1. Pack JSON Schema（`pack.yaml`, rule, action, workflow）
2. Action ref 存在性
3. CortexFlow CEL/模板静态检查
4. CI：`cortex pack validate`

---

## 6. 修订历史

| 版本 | 日期 | 说明 |
|------|------|------|
| 0.1 | 2026-06-24 | 自 ST2 讨论迁移；ST2 YAML → StormCortex Pack |

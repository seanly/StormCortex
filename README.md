# StormCortex

**Event-driven SRE automation platform with native LLM Agent runtime.**

| 项 | 值 |
|----|-----|
| **Go Module** | `github.com/seanly/stormcortex` |
| **状态** | Design phase |

StormCortex 是**独立系统**（非 StackStorm 扩展），借用：

- **StackStorm 核心概念**：Trigger → Rule → Action / Workflow → Audit
- **Stakpak Agent 核心运行时**：Agent 循环、Approval、Rulebook、Gateway

实现语言：**Go**。标准依赖：**PostgreSQL** + **Redis**（缓存）+ **NSQ**（消息）。

## 设计文档

| 文档 | 说明 |
|------|------|
| [docs/issues/README.md](docs/issues/README.md) | 索引 |
| **[SC-ISSUE-010](docs/issues/010-detailed-module-design.md)** | **详细模块设计（module + 包 + 接口）** |
| [SC-ISSUE-012](docs/issues/012-web-console-design.md) | Web Console 设计（React + RBAC） |
| [SC-ISSUE-002](docs/issues/002-minimal-architecture.md) | 最小功能最全架构 |

## 仓库布局

```
github.com/seanly/stormcortex/
├── cmd/           # cortexd, cortex-api, cortex-runner, ...
├── internal/      # reactor, runner, agent, store, cache, bus, ...
├── pkg/           # cortexflow, packschema
├── web/           # React Web Console（SC-ISSUE-012）
├── packs/         # 内置 Pack
└── docs/issues/   # 设计文档
```

## 参考

- [StackStorm/st2](../st2)
- [stakpak/agent](../stakpak-agent)

## License

TBD（建议 Apache-2.0）

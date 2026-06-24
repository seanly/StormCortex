# cmd

StormCortex 可执行入口。Module：`github.com/seanly/stormcortex`.

| 命令 | 说明 |
|------|------|
| `cortexd` | All-in-one（PostgreSQL + Redis + NSQ） |
| `cortex` | CLI：init、doctor、pack、agent |
| `cortex-api` | HTTP + SSE |
| `cortex-reactor` | Ingest + Rule Engine |
| `cortex-runner` | NSQ consumer，执行 Action |
| `cortex-agent` | Agent 运行时（可嵌入 cortexd） |
| `cortex-gateway` | Slack / Discord / Telegram |
| `cortex-scheduler` | Cron 调度 |

详见 [SC-ISSUE-010](../docs/issues/010-detailed-module-design.md).

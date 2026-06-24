# PoC 单节点 Compose

用于开发、演示与 E2E 测试的**单节点**部署参考。

## 目标

- 一台主机运行 `cortexd` + PostgreSQL + Redis + NSQ（单 nsqd）
- 不适用于生产 HA

## 预期服务（待实现）

| 服务 | 镜像/构建 | 端口 |
|------|-----------|------|
| `cortexd` | `stormcortex/cortexd` | 8080 |
| `postgres` | `postgres:16` | 5432 |
| `redis` | `redis:7` | 6379 |
| `nsqd` | `nsqio/nsq` | 4150, 4151 |
| `nsqlookupd` | `nsqio/nsq` | 4160, 4161 |

## 配置

- 挂载 `/etc/cortex/cortex.toml`（`[environment] name = dev`）
- Pack 路径：`./packs` 或 `packs/examples`

## 相关文档

- [SC-ISSUE-002 — 最小架构](../../docs/issues/002-minimal-architecture.md)
- [SC-ISSUE-011 §2.3](../../docs/issues/011-enterprise-architecture.md#23-部署参考)

> `docker-compose.yml` 将在 P0 实现阶段补充。

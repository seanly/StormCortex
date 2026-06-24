# Helm Chart（骨架）

Kubernetes 部署 StormCortex 微服务的 Chart 骨架。完整 Chart 属 Enterprise 交付范围；本文档定义 **values 关键字段** 与组件映射。

## Chart 结构（规划）

```
deploy/helm/stormcortex/
├── Chart.yaml
├── values.yaml          # 见本目录 values.yaml
├── templates/
│   ├── deployment-api.yaml
│   ├── deployment-runner.yaml
│   ├── deployment-reactor.yaml
│   ├── deployment-agent.yaml
│   ├── deployment-gateway.yaml
│   ├── deployment-scheduler.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap-cortex.toml.yaml
│   ├── servicemonitor.yaml   # Prometheus Operator
│   └── hpa.yaml
└── README.md
```

## 组件与副本

| values 键 | 默认 replicas | 说明 |
|-----------|---------------|------|
| `api.replicas` | 2 | 无状态 |
| `runner.replicas` | 3 | HPA 按 queue depth |
| `reactor.replicas` | 2 | |
| `agent.replicas` | 2 | |
| `gateway.replicas` | 2 | DMZ namespace 可选 |
| `scheduler.replicas` | 1 | `leaderElection: true` |

## 外部依赖

Chart **不包含** PG/Redis/NSQ 生产集群时，通过 values 引用：

```yaml
postgresql:
  enabled: false
  externalUrl: "postgres://..."

redis:
  enabled: false
  sentinelUrls: ["redis-sentinel:26379"]

nsq:
  enabled: false
  lookupd: ["nsqlookupd:4161"]
  nsqd: ["nsqd:4150"]
```

## 探针

对齐 SC-ISSUE-010 / SC-ISSUE-011：

- `livenessProbe`: `GET /health/live`
- `readinessProbe`: `GET /health/ready`

## 可观测

```yaml
otel:
  enabled: true
  endpoint: "http://otel-collector:4317"

metrics:
  serviceMonitor:
    enabled: true
```

## 滚动升级

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 0
    maxSurge: 1
```

## 相关文档

- [values.yaml](./values.yaml) — 注释版默认值
- [SC-ISSUE-011 §3–§4](../../docs/issues/011-enterprise-architecture.md)

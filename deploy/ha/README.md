# 生产 HA 参考拓扑

私有化单租户、**拆分微服务**的 VM / 裸金属部署参考。详见 [SC-ISSUE-011 §3](../../docs/issues/011-enterprise-architecture.md#3-参考拓扑生产-ha)。

## 节点角色

```mermaid
flowchart LR
  subgraph lb [Load_Balancer]
    ING[TLS_Ingress]
  end
  subgraph app1 [App_Node_1]
    API1[cortex_api]
    RUN1[cortex_runner]
  end
  subgraph app2 [App_Node_2]
    API2[cortex_api]
    RUN2[cortex_runner]
    AG1[cortex_agent]
  end
  subgraph app3 [App_Node_3]
    RE1[cortex_reactor]
    GW1[cortex_gateway]
    SCH1[cortex_scheduler]
  end
  subgraph data [Data_Cluster]
    PG[(PG_Primary_Replica)]
    RD[(Redis_Sentinel)]
    NSQ[(NSQ_3x_nsqd_lookupd)]
  end
  ING --> API1
  ING --> API2
  ING --> GW1
  app1 --> NSQ
  app2 --> NSQ
  app3 --> NSQ
  app1 --> PG
  app2 --> PG
  app1 --> RD
```

## 最小生产清单

| 层级 | 组件 | 数量 |
|------|------|------|
| LB | TLS 终结（nginx / HAProxy / 云 LB） | 2 |
| App | cortex-api | ≥2 |
| App | cortex-runner | ≥3 |
| App | cortex-reactor | ≥2 |
| App | cortex-agent | ≥2 |
| App | cortex-gateway | ≥2 |
| App | cortex-scheduler | 1（leader） |
| Data | PostgreSQL 主 + 从 | 1+1 |
| Data | Redis Sentinel | 3 sentinel + 1主2从 |
| Data | nsqlookupd | 3 |
| Data | nsqd | ≥3 |
| Secret | Vault 或等价 | HA 集群 |

## 网络分区

- **DMZ：** gateway、公网 webhook（仅 HTTPS）
- **App：** 全部 cortex-*（内网）
- **Data：** PG、Redis、NSQ、Vault（最小 SG）

## 灾备

- PG：WAL 归档 + 日 snapshot（RPO ≤15min 设计目标）
- Redis / NSQ：见 SC-ISSUE-011 §4.3–§4.4

## 配置文件

每节点 `/etc/cortex/cortex.toml`：

```toml
[environment]
name = "prod"
org_id = "customer-id"

[store.postgres]
url = "${VAULT:secret/cortex/pg}"

[cache.redis]
url = "redis-sentinel://..."

[bus.nsq]
nsqd_tcp_addresses = ["nsqd1:4150", "nsqd2:4150", "nsqd3:4150"]
```

> 多节点 compose 或 systemd unit 模板将在 Enterprise 交付阶段补充。

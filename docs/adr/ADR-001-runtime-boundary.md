# ADR-001: Runtime Boundary Between Java, Python, and Frontend

## Status

Accepted

## Context

系统需要同时支持后台管理、流程编排和节点可视化。若三端边界不清，后续在接入 GitLab、飞书、Jenkins 和 RAG 时会出现状态不一致、前端多源依赖和审计链断裂的问题。

## Decision

1. Spring Boot 后台作为系统事实中心，持久化任务、节点事件、审批记录和发布记录。
2. Python 编排器只负责任务状态机执行、节点事件上报和中断恢复。
3. 前端管理台只通过 Java API 与 WebSocket 获取数据，不直接访问 Python 编排器。
4. 所有跨服务状态枚举、节点编号和示例 payload 放在 `shared-contracts/` 统一维护。

## Consequences

### Positive

- 状态一致性更好，适合审计和回放。
- 前端接入简单，避免双后端协议耦合。
- Python 可独立替换编排策略，不影响前端。
- Java 更容易承接权限、审批、回调和通知。

### Negative

- Java 会成为首阶段的集成中心，初期工作量更大。
- Python 每次状态变化都需要回写，接口设计必须稳定。
- 需要维护共享契约，避免三端各自演化。

## Follow-up

1. 在 `shared-contracts/` 中落地任务状态、节点状态和事件样例。
2. 在 Java 中优先建立任务表和节点事件表。
3. 在 Python 中以 mock 节点打通事件回写。

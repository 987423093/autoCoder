# admin-platform

Spring Boot 后台管理服务。

负责范围：

- 任务创建、查询、持久化
- 节点事件接收与落库
- WebSocket 实时推送
- 审批回调与权限控制
- 发布记录与审计

不负责：

- LLM 编排决策
- 代码检索与补丁生成
- 直接面向前端暴露 Python 编排器能力

建议首批模块：

- `task`
- `task_event`
- `approval`
- `deploy`
- `websocket`
- `integration.orchestrator`

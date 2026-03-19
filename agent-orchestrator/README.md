# agent-orchestrator

Python 编排器，建议基于 FastAPI + LangGraph。

负责范围：

- 任务状态机定义
- 节点执行与重试
- interrupt / resume
- 工具调用封装
- 向 Java 后台回写任务快照和节点事件

不负责：

- 审批权限判定
- 前端查询接口
- 作为系统主数据源

第一阶段建议全部使用 mock 节点，优先打通流程与状态回写。

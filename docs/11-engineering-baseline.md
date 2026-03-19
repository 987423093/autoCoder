# 工程落地基线

本文件用于把现有方案文档收敛成一套可直接开工的工程基线，目标是支持 Java 后台、Python 编排器、前端管理台并行开发，同时保证接口、状态流转和职责边界一致。

## 1. 产品最小闭环

第一版先交付一个能跑通的后台管理系统闭环：

1. 用户在后台创建任务，输入需求或故障描述。
2. 后台创建任务记录并启动 Python 编排流程。
3. 编排器按节点执行，持续回写节点状态。
4. 前端实时展示任务详情、流程图、节点日志和审批状态。
5. 涉及人工审批时流程暂停，审批通过后继续。

第一版不追求“真正自动修复代码”，先确保“任务创建 -> 节点流转 -> 状态可视化 -> 中断恢复”这条主链路稳定。

## 2. 仓库建议结构

建议当前仓库按单仓多应用模式组织：

```text
admin-platform/        Spring Boot 后台
agent-orchestrator/    Python LangGraph 编排器
frontend-console/      前端管理台
shared-contracts/      跨服务共享契约、示例 payload、状态枚举说明
docs/                  方案、ADR、实施计划
```

约束如下：

- `admin-platform` 负责任务、审批、发布、权限、WebSocket 推送，不承载 LLM 编排逻辑。
- `agent-orchestrator` 只负责流程编排、节点执行和工具调用，不做最终权限判定。
- `frontend-console` 只通过后台 API/WebSocket 获取状态，不直接调用 Python 服务。
- `shared-contracts` 作为跨语言协作的单一真源，所有状态枚举、节点编号、事件字段都先改这里。

## 3. 核心状态模型

建议区分两层状态，避免前后端和编排器混用概念：

### 3.1 任务总状态

```text
CREATED
RUNNING
WAITING_APPROVAL
APPROVED
REJECTED
DEPLOYING
SUCCEEDED
FAILED
CANCELLED
```

### 3.2 节点执行状态

```text
PENDING
RUNNING
SUCCESS
FAILED
SKIPPED
WAITING
```

### 3.3 标准节点编号

```text
task_created
classify_task
retrieve_repo_candidates
collect_context
plan_change
apply_patch
verify_locally
create_mr
request_approval
ordered_deploy
learn_from_result
```

要求：

- 节点编号在 Java、Python、前端三侧完全一致。
- 前端流程图渲染只依赖 `nodeCode`、`nodeStatus`、`startedAt`、`finishedAt`、`message`。
- 编排器内部可以拆更多子步骤，但对外暴露的主节点编号必须稳定。

## 4. 推荐事件协议

后台和编排器不要直接以“覆盖整个任务对象”的方式同步，统一改为“任务快照 + 节点事件”双轨制。

### 4.1 任务快照

用于详情页首屏查询，字段建议如下：

```json
{
  "taskId": "TASK-20260319-001",
  "taskType": "auto",
  "overallStatus": "RUNNING",
  "currentNode": "plan_change",
  "title": "订单服务空指针修复",
  "description": "根据日志分析并生成修复方案",
  "riskLevel": "medium",
  "targetEnv": "dev",
  "targetRepos": ["order-service"],
  "mrUrl": null,
  "createdAt": "2026-03-19T12:00:00+08:00",
  "updatedAt": "2026-03-19T12:05:00+08:00"
}
```

### 4.2 节点事件

用于时间线、流程图动画和审计：

```json
{
  "eventId": "evt_001",
  "taskId": "TASK-20260319-001",
  "nodeCode": "plan_change",
  "nodeStatus": "RUNNING",
  "message": "正在生成改动计划",
  "progress": 65,
  "operatorType": "SYSTEM",
  "payload": {
    "candidateRepos": ["order-service", "account-service"]
  },
  "occurredAt": "2026-03-19T12:05:00+08:00"
}
```

原则：

- Python 只负责上报事件和任务结果，不负责前端展示模型拼装。
- Java 落库后再通过 WebSocket 推给前端，保证可追溯和可补发。
- 所有事件都追加写入，不做原地覆盖。

## 5. 三端分工

### 5.1 Java 后台

优先完成：

1. 任务创建 API
2. 任务详情/列表 API
3. 编排器启动接口适配
4. 编排器状态回写接口
5. WebSocket 推送
6. 审批回调入口

后台是系统事实中心，需要最先稳定。

### 5.2 Python 编排器

优先完成：

1. LangGraph state 定义
2. 最小工作流图
3. 状态回写客户端
4. interrupt / resume 能力
5. mock 节点实现

第一阶段所有外部工具都可以 mock，重点验证流程编排和状态恢复。

### 5.3 前端管理台

优先完成：

1. 任务列表页
2. 任务详情页
3. 流程图组件
4. 节点时间线组件
5. 审批状态面板
6. WebSocket 实时刷新

前端首版不追求复杂设计，先把“节点流转可看清”做好。

## 6. 推荐开发顺序

建议采用下面的并行顺序：

1. Java 先定义任务表、节点事件表和 API。
2. Python 按共享契约对接状态回写。
3. 前端基于 Java 提供的 mock 数据先完成列表页和详情页。
4. 三端联调 WebSocket 和流程图高亮。
5. 再逐步接入 GitLab、飞书、Jenkins、RAG。

这比一开始就碰真实 GitLab/Jenkins 更稳，因为你的核心产品价值首先是“后台里能下发需求并观察完整流转”。

## 7. 当前必须先定死的四个决策

### 决策一：Java 为系统事实中心

任务主记录、节点事件、审批记录、发布记录全部以 Java 后台数据库为准。

### 决策二：Python 只负责编排，不直接服务前端

否则前端会同时依赖两个后端，后面状态一致性一定会失控。

### 决策三：节点流转采用事件驱动展示

前端如果只看“当前节点”会丢失历史轨迹，无法满足你要的“看流程中节点的流转”。

### 决策四：第一阶段全部外部集成可 mock

不先把主链路跑通，后面接 GitLab、飞书、Jenkins 时问题会被放大且难定位。

## 8. 联调验收口径

准备工作完成后，第一批联调必须达到以下标准：

1. 后台可创建一条任务。
2. Python 收到任务后依次推送至少 5 个节点事件。
3. 前端详情页能实时看到节点状态从 `PENDING` 变为 `RUNNING/SUCCESS`。
4. 流程中可模拟一个 `WAITING_APPROVAL` 中断状态并恢复。
5. 页面能查看每个节点的开始时间、结束时间、消息和附加数据。

只要这五条通了，后续扩展真实工具节点就是工程问题，不再是架构不清问题。

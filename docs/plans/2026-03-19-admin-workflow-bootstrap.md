# Admin Workflow Bootstrap Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 搭建一个可运行的后台任务流转基线，让用户能在管理系统中提交需求并看到流程节点流转。

**Architecture:** 采用单仓多应用结构，Spring Boot 作为事实中心，Python LangGraph 作为流程编排器，前端只依赖 Java API 和 WebSocket。第一阶段全部使用 mock 节点和 mock 外部集成，优先打通任务创建、状态回写、流程可视化和审批中断恢复。

**Tech Stack:** Spring Boot, MySQL, Redis, Python FastAPI, LangGraph, React, WebSocket, Docker Compose

---

### Task 1: 初始化仓库骨架

**Files:**
- Create: `admin-platform/`
- Create: `agent-orchestrator/`
- Create: `frontend-console/`
- Create: `shared-contracts/`

**Step 1: 创建 Java、Python、前端、共享契约目录**

Run: `mkdir -p admin-platform agent-orchestrator frontend-console shared-contracts`
Expected: 目录创建成功

**Step 2: 为每个目录补充 README 和职责说明**

Expected: 新同事进入任一目录能立刻知道职责边界

**Step 3: 提交骨架**

Run: `git add admin-platform agent-orchestrator frontend-console shared-contracts && git commit -m "chore: add monorepo app skeleton"`

### Task 2: 定义共享契约

**Files:**
- Create: `shared-contracts/task-status.md`
- Create: `shared-contracts/node-events.md`
- Create: `shared-contracts/examples/create-task.json`
- Create: `shared-contracts/examples/node-event.json`

**Step 1: 写任务状态枚举和节点状态枚举**

Expected: Java、Python、前端使用同一份状态定义

**Step 2: 写标准节点编号**

Expected: 流程图节点 ID 稳定，不因内部重构改变

**Step 3: 写任务创建与节点事件样例 payload**

Expected: 联调时可以直接拿样例文件 mock

**Step 4: 提交共享契约**

Run: `git add shared-contracts && git commit -m "docs: add shared task contracts"`

### Task 3: 搭建 Java 后台最小闭环

**Files:**
- Create: `admin-platform/src/main/java/...`
- Create: `admin-platform/src/main/resources/...`
- Create: `admin-platform/src/test/java/...`

**Step 1: 创建 Spring Boot 工程**

Expected: 应用可启动并暴露健康检查接口

**Step 2: 定义 `Task` 和 `TaskNodeEvent` 表结构**

Expected: 能持久化任务和节点事件

**Step 3: 实现 `POST /api/tasks`**

Expected: 可创建任务并返回 `taskId`

**Step 4: 实现 `POST /api/tasks/{taskId}/status`**

Expected: 编排器可回写节点事件

**Step 5: 实现 `GET /api/tasks` 与 `GET /api/tasks/{taskId}`**

Expected: 前端可查询任务列表和详情

**Step 6: 实现 WebSocket 推送**

Expected: 新节点事件写入后能实时推送

### Task 4: 搭建 Python 编排器最小闭环

**Files:**
- Create: `agent-orchestrator/app/...`
- Create: `agent-orchestrator/tests/...`
- Create: `agent-orchestrator/requirements.txt`

**Step 1: 创建 FastAPI + LangGraph 工程**

Expected: 提供启动任务接口

**Step 2: 定义 TaskState**

Expected: 至少包含任务标识、当前节点、整体状态、节点事件列表

**Step 3: 实现 mock 工作流**

Expected: 顺序执行 `classify_task -> retrieve_repo_candidates -> plan_change -> request_approval -> ordered_deploy`

**Step 4: 实现状态回写客户端**

Expected: 每个节点开始和完成时向 Java 回写

**Step 5: 实现 interrupt / resume**

Expected: 在审批节点暂停并在收到恢复信号后继续

### Task 5: 搭建前端管理台最小闭环

**Files:**
- Create: `frontend-console/src/...`
- Create: `frontend-console/package.json`
- Create: `frontend-console/tests/...`

**Step 1: 创建 React 工程**

Expected: 应用可启动

**Step 2: 实现任务列表页**

Expected: 展示任务编号、标题、整体状态、当前节点、更新时间

**Step 3: 实现任务详情页**

Expected: 展示任务基本信息、流程图、节点时间线

**Step 4: 实现流程图组件**

Expected: 能根据节点事件高亮当前节点与历史状态

**Step 5: 实现 WebSocket 订阅**

Expected: 收到新事件后自动刷新详情页

### Task 6: 打通本地联调

**Files:**
- Create: `docker-compose.yml`
- Create: `.env.example`
- Create: `README.md`

**Step 1: 编写本地启动说明**

Expected: 新同事 10 分钟内能跑起系统

**Step 2: 配置 Java、Python、前端三服务联调**

Expected: 一条命令可启动基础依赖和应用

**Step 3: 设计联调脚本或手工流程**

Expected: 能演示创建任务、节点推进、审批中断和恢复

**Step 4: 提交联调基线**

Run: `git add . && git commit -m "feat: bootstrap admin workflow baseline"`

### Task 7: 第一阶段验收

**Files:**
- Create: `docs/acceptance/phase-1.md`

**Step 1: 编写验收脚本**

Expected: 覆盖创建任务、回写节点、WebSocket 推送、审批暂停、审批恢复

**Step 2: 编写问题排查手册**

Expected: 明确 Java、Python、前端三侧常见联调故障

**Step 3: 验收通过后冻结共享契约**

Expected: 后续接 GitLab、飞书、Jenkins 时不随意破坏基础模型

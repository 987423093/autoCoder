# 接口契约

本节定义各服务之间的主要接口和数据模型，以便在前后端以及不同语言间协作时保持一致。接口使用 REST/JSON 风格，数据传输格式统一为 UTF‑8 编码的 JSON。开发时应为每个接口编写适当的请求/响应模型校验，必要时使用 gRPC 以提升性能和规范性。

## 1. Java 后台与 Python 编排器

后台作为管理中心与编排器通信，发送任务请求并接收状态更新。第一版固定采用 `REST + WebHook`，后续如有性能或跨语言治理需求再演进到 gRPC。以下是推荐的主要接口：

### 1.1 创建任务

`POST /api/tasks`

| 字段 | 类型 | 是否必填 | 描述 |
| --- | --- | --- | --- |
| `type` | string | Y | 任务类型：`bug` 或 `simple_change`；如果不确定可传 `auto` 由编排器判断。 |
| `description` | string | Y | 问题描述或需求描述，自然语言；可包含错误提示。 |
| `logs` | array&lt;string&gt; | N | 日志片段列表，通常为一条或多条异常堆栈或 traceId。 |
| `env` | string | Y | 目标环境，初期固定为 `dev`。 |
| `assignee` | string | N | 默认责任人或任务发起人 ID，用于通知。 |
| `approvers` | array&lt;string&gt; | N | 需要审批的人，飞书 open_id 列表。 |
| `watchers` | array&lt;string&gt; | N | 观察者列表。 |
| `metadata` | object | N | 其他自定义字段，例如来源系统、优先级等。 |

**返回：**

```json
{
  "taskId": "123456",
  "status": "CREATED"
}
```

后台创建任务后，须异步调用 Python 编排器以启动任务流程。可采用以下方式之一：

1. **REST 调用**：后台调用 `POST /internal/tasks/{taskId}/start`，传递任务 ID 和必要参数，编排器返回接收状态或错误信息。
2. **消息队列**：后台向队列发布任务消息，编排器订阅队列启动处理。

第一版固定使用 REST 调用，避免在基础阶段引入额外消息基础设施。

### 1.1.1 启动编排任务

`POST /internal/tasks/{taskId}/start`

```json
{
  "taskId": "123456",
  "type": "auto",
  "description": "订单模块报错：NullPointerException",
  "logs": ["trace-id-xx"],
  "env": "dev",
  "assignee": "u_1",
  "approvers": ["ou_xxx"],
  "watchers": ["ou_yyy"],
  "manualTargetRepo": "order-service",
  "callbackBaseUrl": "https://admin.example.com"
}
```

说明：

- `manualTargetRepo` 为第一版推荐的兜底字段。当自动定位尚未稳定或任务发起人已知目标仓库时，可直接指定主仓库。
- `callbackBaseUrl` 用于编排器拼接状态回写和审批恢复调用地址。

返回：

```json
{
  "accepted": true,
  "runId": "run-123456-1"
}
```


### 1.2 状态回写

`POST /api/tasks/{taskId}/status`

由编排器回调后台，用于更新当前任务节点状态及附加信息。后台应验证签名和任务 ID 合法性。回调数据示例如下：

```json
{
  "nodeId": "nodes_patch",
  "status": "SUCCESS", // or RUNNING/FAILED/WAITING_APPROVAL
  "message": "Applied patch and created branch bugfix-123",
  "timestamp": "2026-03-19T08:35:22Z",
  "extra": {
    "branch": "bugfix-123",
    "diff": "--- diff summary ---",
    "mrUrl": "https://gitlab.example.com/projects/1/merge_requests/42"
  }
}
```

后台收到状态回调后应更新数据库，并通过 WebSocket 等推送给前端。同时根据节点和状态触发相应业务逻辑，例如记录审批信息或发布信息。

约束：

- `taskId + nodeId + timestamp` 不能作为幂等键，后台需使用编排器生成的 `eventId` 去重。
- 同一节点允许多次回写，例如 `RUNNING -> FAILED -> RETRYING -> SUCCESS`，后台应按事件顺序落库为节点运行历史，而不是只覆盖当前值。

### 1.3 审批结果回注编排器

`POST /internal/tasks/{taskId}/approval-result`

由后台在收到飞书审批回调并完成权限校验、去重、审批记录落库后调用，用于恢复编排器执行。

```json
{
  "taskId": "123",
  "nodeId": "request_approval",
  "approvalId": "appr-1",
  "action": "approve",
  "comment": "可以发 dev",
  "operator": "ou_f91eccede8f09537827a",
  "eventId": "feishu-event-001"
}
```

返回：

```json
{
  "accepted": true
}
```

约束：

- 后台是审批判定的唯一入口。编排器不直接暴露给飞书。
- `eventId` 必须用于审批回调幂等。
- 编排器收到 `approve` 后，先检查风险策略是否允许自动 merge/deploy；不允许时仅将任务状态推进到 `APPROVED_NO_AUTO_DEPLOY`。

### 1.4 取消任务

`POST /internal/tasks/{taskId}/cancel`

用于后台人工终止任务。编排器收到后应将图状态标记为 `CANCELLED`，并停止未开始的后续节点。


## 2. 后台与飞书（审批与通知）

飞书集成包含消息卡片发送和回调处理。推荐使用飞书机器人发送卡片，并在后台配置回调 URL 处理用户操作。

### 2.1 发送审批卡片

后台调用飞书 API 发送消息卡片。卡片 JSON 会嵌入审批按钮以及自定义数据标识（taskId, nodeId, action）。卡片示例结构：

```json
{
  "msg_type": "interactive",
  "card": {
    "config": {
      "wide_screen_mode": true
    },
    "header": {
      "title": {
        "tag": "plain_text",
        "content": "[审批] Bug 修复任务"
      }
    },
    "elements": [
      {
        "tag": "markdown",
        "content": "**任务摘要：** 在订单服务中出现 NPE，已生成 MR，请审核并确认发布"
      },
      {
        "tag": "action",
        "actions": [
          {
            "tag": "button",
            "text": {"tag": "plain_text", "content": "通过"},
            "type": "primary",
            "value": {"taskId": "123", "action": "approve"}
          },
          {
            "tag": "button",
            "text": {"tag": "plain_text", "content": "驳回"},
            "type": "danger",
            "value": {"taskId": "123", "action": "reject"}
          },
          {
            "tag": "button",
            "text": {"tag": "plain_text", "content": "退回修改"},
            "value": {"taskId": "123", "action": "redo"}
          }
        ]
      }
    ]
  }
}
```


### 2.2 回调处理

飞书在用户点击卡片按钮后会回调后台指定的 URL，回调消息包含 `value` 字段中自定义参数。回调接口示例：

`POST /api/feishu/callback`

```json
{
  "open_id": "ou_f91eccede8f09537827a",
  "user_key": "ab12x",
  "type": "interactive",
  "token": "verify_token",
  "challenge": "...",
  "data": {
    "value": {"taskId": "123", "action": "approve"},
    "open_id": "...",
    "tenant_key": "..."
  }
}
```

后台收到后应根据 `action` 将审批结果写入数据库并通知编排器继续执行或终止。

第一版审批语义固定如下：

- `approve`：同意当前 MR 方案。若风险策略允许，则由后台先调用 GitLab merge MR，再通知编排器进入发布节点。
- `reject`：终止任务，不再继续生成新方案。
- `redo`：保留任务和 MR 历史，回到 `plan_change` 重新生成方案。


## 3. 编排器与 GitLab/Jenkins/SLS

编排器调用工具层封装，实际 HTTP 协议由工具层实现。这里描述工具层对外暴露的核心方法和返回结构，以便编排器正确使用。

### 3.1 SLS 查询接口（工具层）

```python
def query_logs(trace_id: str, start_time: str, end_time: str) -> List[Dict]:
    """根据 traceId 或时间范围查询日志并聚合异常信息。返回一个列表，每条包含服务名、接口名、错误堆栈等。"""
```

### 3.2 GitLab 工具接口

```python
def clone_repo(repo_url: str, branch: str, dest_dir: str) -> None
def search_code(repo_url: str, keyword: str) -> List[str]
def apply_patch(repo_url: str, branch: str, files: Dict[str, str], commit_message: str) -> str  # 返回提交 sha
def create_mr(repo_id: int, source_branch: str, target_branch: str, title: str, description: str) -> Dict[str, Any]  # 返回 MR ID 和 URL
```

### 3.3 Jenkins 工具接口

```python
def trigger_job(job_name: str, params: Dict[str, str]) -> int  # 返回构建编号 build_number
def get_build_status(job_name: str, build_number: int) -> Dict[str, Any]  # 返回状态、结果、日志链接
```

工具层内部根据公司安全策略保存鉴权信息，接口调用由编排器传递必要参数即可。

第一版发布参数约束：

- Jenkins 使用 `repo`, `targetBranch`, `mergedCommitSha`, `env`, `taskId` 作为标准参数。
- 不直接使用 `sourceBranch` 作为发布输入。
- 若 Jenkins 只能按分支发布，则仍需记录本次发布对应的 `mergedCommitSha` 用于审计。


## 4. 数据模型

为保证系统内外信息一致，需要定义统一的数据模型。以下为部分核心模型示例：

```json
// 任务实体（Task）
{
  "taskId": "123",
  "type": "bug",
  "status": "RUNNING", // CREATED/RUNNING/WAITING_APPROVAL/APPROVED/REJECTED/DEPLOYING/SUCCESS/FAILED
  "currentNode": "nodes_patch",
  "description": "订单模块报错：NullPointerException",
  "logs": ["trace-id-xx"],
  "repoCandidates": ["order-service", "account-service"],
  "targetRepo": "order-service",
  "patchBranch": "bugfix-123",
  "mrId": 42,
  "mrUrl": "https://gitlab.example.com/...",
  "riskLevel": "medium",
  "approvers": ["feishu_open_id"],
  "deploySteps": ["foundation-service", "order-service"],
  "createTime": "2026-03-19T08:30:00Z",
  "updateTime": "2026-03-19T08:35:30Z"
}
```

以上模型可根据业务需要扩展，但应保持字段语义明确和版本可扩展性。

第一版建议至少落以下实体表：

1. `task`
   - 存任务主状态、当前节点、任务输入、主仓库、风险等级、当前 runId。
2. `task_node_run`
   - 存每个节点的执行历史：开始时间、结束时间、状态、重试次数、摘要、eventId。
3. `approval_record`
   - 存审批人、动作、批注、回调事件 ID、审批轮次。
4. `deploy_run`
   - 存每个服务的发布顺序、Jenkins job、build number、结果、日志链接、回滚结果。
5. `dependency_config`
   - 存服务依赖图和规则配置的版本化内容，不允许编排器直接改生产生效版本。
6. `memory_suggestion`
   - 存学习层生成的规则更新建议及审核状态。

## 5. 状态机约定

任务主状态建议固定为：

- `CREATED`
- `RUNNING`
- `WAITING_APPROVAL`
- `APPROVED_NO_AUTO_DEPLOY`
- `DEPLOYING`
- `SUCCESS`
- `FAILED`
- `REJECTED`
- `CANCELLED`

节点状态建议固定为：

- `PENDING`
- `RUNNING`
- `SUCCESS`
- `FAILED`
- `RETRYING`
- `SKIPPED`
- `WAITING_EXTERNAL_EVENT`

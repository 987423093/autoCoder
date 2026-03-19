# Node Event Contract

## Standard Node Codes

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

## Required Fields

| Field | Type | Description |
| --- | --- | --- |
| `eventId` | string | 事件唯一标识 |
| `taskId` | string | 任务标识 |
| `nodeCode` | string | 标准节点编号 |
| `nodeStatus` | string | 节点状态 |
| `message` | string | 节点说明 |
| `progress` | integer | 0-100 |
| `operatorType` | string | `SYSTEM` / `USER` |
| `payload` | object | 节点附加数据 |
| `occurredAt` | string | ISO-8601 时间 |

## Notes

1. 每次节点状态变化都新增一条事件，不覆盖历史。
2. `payload` 允许按节点扩展，但主字段不能删。
3. 前端流程图只依赖标准节点编号，不依赖 Python 内部函数名。

# Operating Spec

## 1. Task Data Contract

Required fields:
- `taskId`: string
- `title`: string
- `status`: `PENDING | IN_PROGRESS | DONE | CANCELED`
- `priority`: integer `1-5` (5 highest)
- `createdAt`: ISO8601 datetime

Optional fields:
- `dueAt`: ISO8601 datetime or `null`
- `completedAt`: ISO8601 datetime or `null`
- `sourceChannel`: string (for this workflow usually `feishu`)
- `sourceMessageId`: string
- `checklist`: string[]
- `notes`: string

Derived fields:
- `durationMinutes`: integer; compute when `completedAt` exists as `completedAt - createdAt`
- `isOverdue`: boolean; `status != DONE` and `dueAt < now`

## 2. Intent Mapping

- `capture`: create one or more tasks.
- `list_pending`: fetch and rank unfinished tasks.
- `adjust_priority`: update `priority` and rerank.
- `mark_done`: set `status=DONE`, write `completedAt`, compute `durationMinutes`.
- `generate_schedule`: allocate time blocks for today's tasks.

## 3. Ranking Rules for Pending List

Apply in this exact order:
1. `isOverdue=true` first.
2. Tasks with `dueAt` before tasks with `dueAt=null`.
3. For tasks with deadlines: earlier `dueAt` first.
4. Then `priority` descending (`5 -> 1`).
5. Then `createdAt` ascending.

## 4. Parsing Rules

- Support multi-task messages; split by numbered list markers, semicolons, or obvious conjunction boundaries.
- If extraction confidence is low, ask one clarification question.
- Normalize relative time expressions into absolute datetime in `Asia/Shanghai`.

## 5. Scheduled Summary Contract

For `08:30` and `17:30` summary messages, output:
- Header with current timestamp.
- `Overdue` section.
- `Due today/soon` section.
- `No deadline` section.
- Total counts by status.

Message template:

```text
待办汇总（{now}）
- 超期: {overdue_count}
- 今日/近期截止: {due_count}
- 无截止: {no_due_count}

Top 待处理:
1) [{taskId}] {title} | P{priority} | 截止: {dueAt_or_none}
...
```

## 6. Completion Logging and Duration Learning

- On completion signal, match by `taskId` first; fallback to title fuzzy match.
- If multiple matches exist, ask disambiguation.
- Maintain rolling duration stats per category (if category unavailable, use global average).

## 7. Daily Schedule Generation

Inputs:
- Pending tasks ranked by section 3.
- Estimated duration from historical averages.
- Workday windows: `09:00-12:00`, `13:30-18:00`.

Algorithm:
1. Fill overdue tasks first.
2. Fill tasks due today next.
3. Fill remaining time with no-deadline tasks by priority.
4. Use `30-minute` slots; round each estimate up to nearest slot.
5. Keep `10-minute` buffer after every two hours of planned work.

Output template:

```text
今日计划（30分钟粒度）
09:00-09:30  [taskId] 任务标题
09:30-10:30  [taskId] 任务标题
...
17:00-17:30  预留缓冲/收尾
```

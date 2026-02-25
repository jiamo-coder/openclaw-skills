---
name: openclaw-task-daily-organizer
description: Manage personal task capture, pending-task summaries, priority ordering, completion logging, and daily schedule drafting for OpenClaw workflows. Use when users send ad-hoc task messages (especially from Feishu), ask for current unfinished TODOs, request priority adjustments, report completed tasks, or need a day plan generated from historical completion duration.
---

# OpenClaw Task Daily Organizer

## Overview

Use this skill to run a reliable TODO operating loop: capture tasks from incoming chat messages, maintain a prioritized unfinished list, provide fixed-time and on-demand summaries, log completion signals, and generate a realistic daily schedule from historical completion time.

## Workflow

1. Classify user intent as one of: `capture`, `list_pending`, `adjust_priority`, `mark_done`, `generate_schedule`.
2. Apply the matching operation contract in [references/operating-spec.md](references/operating-spec.md).
3. Return a concise confirmation message with normalized task fields and any assumptions.
4. If input is ambiguous (especially date/time), ask one focused clarification before writing state.

## Capability 1: Capture Tasks from Feishu Messages

- Parse one or more task items from a single message.
- For each task, extract title, optional deadline, optional priority hint, and optional checklist.
- If multiple tasks are detected, echo back a numbered confirmation list before final persistence.
- If deadline is missing, keep `dueAt = null` and apply default ranking rules from the reference spec.

## Capability 2: Provide Pending TODO Summaries

- Support scheduled summary windows at `08:30` and `17:30` (Asia/Shanghai).
- Support ad-hoc query such as "还有哪些事项" at any time.
- Return only unfinished items (`PENDING` + `IN_PROGRESS`).
- Sort with deterministic order from the reference spec.

## Capability 3: Handle Priority Adjustments

- Accept user correction commands that raise/lower specific tasks.
- Persist explicit priority (`1-5`) and treat it as authoritative.
- Recompute list order and return the top changed items.

## Capability 4: Record Completion and Learn Duration

- Detect completion messages and resolve target task(s).
- Set status to `DONE`, stamp completion time, and compute duration using `createdAt -> completedAt`.
- Keep per-task-type duration stats for planning fallback.

## Capability 5: Generate Daily Schedule

- Produce a `30-minute` granularity day plan.
- Use task urgency + historical duration estimate to assign time blocks.
- Place overdue/due-soon tasks first, then high-priority no-deadline tasks.
- Return a compact timeline with task id/title and expected finish time.

## Assumptions and Defaults

- Time zone: `Asia/Shanghai`.
- Reminder target: fixed Feishu group chat.
- No-deadline tasks: default `priority=3`, but still scheduled into near-term blocks.
- Missing historical duration: fallback estimate `30 minutes`.

## Response Style

- Keep responses short and operational.
- Always show: `task_id`, `title`, `status`, `priority`, `dueAt` (or `none`).
- When assumptions are used, label them explicitly as `Assumption`.

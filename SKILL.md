---
name: real-demand-closed-loop
description: Use when a user or teammate has a new business, product, workflow, automation, AI-agent, content, operations, or internal-tool idea and needs to clarify the real demand, money-making or cost-saving path, minimum closed loop, owners, acceptance criteria, and writeback before planning or execution. Use before implementation when a request starts from a vague idea, feature wish, page or system proposal, tool request, or "let AI do this" suggestion.
---

# Real Demand Closed Loop

## Goal

Turn a vague idea into:

1. one real demand,
2. one minimum closed loop,
3. one testable next action.

This is a pre-execution calibration skill. Do not turn it into a full PRD, architecture review, implementation plan, or long interview unless the user asks for that next.

## Core Rules

- A task should eventually help make money, save money, reduce risk, or improve decision quality. If that path is unclear, mark it as a gap.
- A closed loop does not mean no humans. It means every link has an owner, input, output, deadline, acceptance standard, result location, and writeback route.
- Start low pressure. Guess first, then ask the user to correct. Prefer choices over blank-page questions.
- Ask one to two questions per round. Escalate to sharper questions only when answers are vague, overly smooth, or action is about to start without evidence.
- Do not expose implementation, repository, schema, model, or architecture language to non-technical users unless they used it first or it is necessary.
- Keep private source material layered. Use internal notes or private context only as reference evidence; do not paste raw private material into the output.

## Workflow

### 1. Lower the Pressure

Open by guessing 2-3 possible meanings and ask the user to choose or correct.

Example:

```text
我先猜一下，这件事更像是在解决：
A. 业务不中断
B. 人工看不过来
C. 反馈和标注回不来

你选最接近的一个就行，不准我来改。
```

If the user is technical and already clear, keep the opening shorter:

```text
我先把它当成一个开工前校准：先确认真实需求、最小闭环和验收口径，再决定怎么做。
```

### 2. Build the Value Card

Clarify why this is worth doing now.

Ask only what is missing:

- Is the primary path making money, saving money, reducing risk, or improving decision quality?
- Who is most affected? Name a role or person, not a broad department.
- What is the current workaround?
- What does the workaround cost in time, money, missed opportunity, rework, or customer trust?
- What happens if this is not done this week or this cycle?

If the answer is abstract, ask for the most recent concrete instance:

```text
最近一次这件事真实发生是什么时候？当时谁被卡住了，最后怎么凑合解决的？
```

### 3. Map the Current Chain

Translate the current process into a simple chain:

```text
trigger -> input -> executor -> output -> receiver -> acceptance -> result location -> writeback
```

Hard slots that must be filled before execution:

- Trigger: what starts the work?
- Executor: who or what does each step?
- Receiver: who uses the output next?
- Accepter: who says this round passed?
- Result location: where is the latest output?
- Writeback: where do data, annotations, issues, decisions, or learnings return?

If a human is assigned work, also clarify:

- Does this person understand the task?
- What input do they need?
- When must they finish?
- Who checks progress?
- What happens if they miss, misunderstand, or produce unusable work?

### 4. Define the Minimum Closed Loop

Compress scope to one loop.

Use this question:

```text
如果本周只保一条链路，从哪里开始，到谁说“这次算过”为止？
```

The minimum loop should include:

- start event,
- required inputs,
- responsible owners,
- human and AI/system tasks,
- acceptance standard,
- output location,
- writeback route,
- first sample size,
- stop or rollback condition.

### 5. Light Pressure Test

Do not grill immediately. First list 2-3 risky assumptions and ask which one would kill the work if wrong.

Example:

```text
我现在看到三个可能误判的地方：
A. 这个需求其实不是 P0
B. 输入材料不稳定
C. 没有明确验收人

哪个如果说错，今天就不该开干？
```

Use sharper questions only when necessary:

- Are we solving the final goal, or forcing a preferred implementation?
- What would prove this is not worth doing?
- Which part is business-critical, and which part is only experience polish?
- If this works once but cannot repeat, does it count?
- What will be different in the next cycle because of the writeback?

### 6. Decide the Light

Return one of three lights:

- Green: real demand and minimum loop are clear enough to plan or execute.
- Yellow: direction is plausible, but owner, input, acceptance, data, or writeback is missing.
- Red: do not start yet; this is still a wish, platform impulse, unclear responsibility chain, or low-priority optimization.

Do not proceed into implementation unless the light is Green or the user explicitly chooses to continue despite Yellow/Red.

## Output Template

Use concise Chinese by default when the user is Chinese; otherwise match the user's language.

```text
需求闭环卡

灯号：Green / Yellow / Red

一句话目标：
这次真正要解决：
为什么现在值钱：
主目标：挣钱 / 省钱 / 降风险 / 提升判断质量
最痛的人：
当前笨办法：
不做的损失：

最小闭环：
触发者：
执行者：
验收者：
验收标准：
成果位置：
问题 / 数据 / 标注回写：

AI tasks：
Human tasks：
暂不做：
关键假设：已知 / 推测 / 待验证
本周下一步：
```

## Test Mode

When the user asks to test this skill, run it on one concrete project idea and score the result.

Score each item 0-2:

1. money-making or cost-saving path is clear,
2. primary user or owner is concrete,
3. current workaround and pain are concrete,
4. P0 is separated from optimization,
5. trigger/executor/accepter are clear,
6. human task understanding and deadline are clear,
7. acceptance standard is observable,
8. output location is clear,
9. writeback route is clear,
10. next action is immediately executable.

Passing guideline:

- average score at least 16/20,
- items 5, 7, and 9 cannot be 0.

If the result fails, do not patch the user with more questions all at once. Pick the single highest-leverage missing slot and ask only that.

## Handoff to Other Skills

- Use office-hours style only for early idea validity and narrow wedge questions.
- Use grill-me style only after the user has a draft loop and wants assumptions pressure-tested.
- After Green, hand off to planning, execution, or project-specific skills. This skill should stop once the intake card is clear.

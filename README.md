# Real Demand Closed Loop Skill

An open-source Codex skill for turning vague business, product, workflow, automation, or AI-agent ideas into a concrete demand, minimum closed loop, and testable next action.

It is designed for the moment before planning or implementation, when an idea still sounds like:

- "We should build a page for this."
- "Let's automate this with AI."
- "Can we make a tool for the team?"
- "I have a workflow idea, but the real owner and acceptance path are fuzzy."

## What It Does

The skill helps an AI assistant:

1. clarify whether the work makes money, saves money, reduces risk, or improves decision quality,
2. identify the real user, current workaround, and cost of the problem,
3. map the current chain from trigger to writeback,
4. compress scope into one minimum closed loop,
5. pressure-test risky assumptions lightly,
6. output a short decision card with a Green / Yellow / Red light.

## Install

Copy `SKILL.md` into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/real-demand-closed-loop
curl -fsSL https://raw.githubusercontent.com/Little-viva1/real-demand-closed-loop-skill/main/SKILL.md \
  -o ~/.codex/skills/real-demand-closed-loop/SKILL.md
```

Then start a new Codex session and ask it to use `real-demand-closed-loop`.

## Example Prompt

```text
Use the real-demand-closed-loop skill.

I have an idea: I want to build a skill that analyzes competitor livestream backgrounds,
identifies useful design patterns, and generates a first background design draft.
Help me clarify the real demand, minimum closed loop, owner, acceptance criteria, and next action.
```

## Privacy

This repository contains only the generic skill workflow. It does not include private project materials, raw private records, credentials, internal paths, customer data, or company-specific source context.

## License

MIT

---
name: gamedev-workflow
description: Workflow for planning and building games with AI agents, from core loop to small prototype, written done rules, role delegation, and honest iteration.
tags: workflow, planning, game-dev, ai-agents
---

# Game Development Workflow

## Core loop first
Define the core loop before anything else. What does the player do, repeat, and enjoy? Build one small playable slice that proves the loop works. Do not add features until the slice feels good.

## Write done rules first
Before coding a task, write a short done checklist. Example: the feature runs without crashes, a screenshot shows it, input works, and QA signed off. Do not call something done without real evidence: it runs, there is a screenshot, or there is a test.

## Keep scope small
Plan small milestones: prototype, vertical slice, polish. Finish one milestone before starting the next. Cut features that do not serve the core loop. Avoid over-engineering. Simple code you can delete is better than complex code you must maintain.

## Delegate roles
Split work by role: game design, pixel art, audio, QA. Give each role clear ownership. Write handoff notes so the next person knows what changed, what is finished, and what still needs work.

## Iterate honestly
Play the build. Record what feels broken. Fix the worst problem first. Iterate from playtest feedback, not from assumptions. Be honest when something does not work.

## Keep files tidy
Use consistent naming. Lowercase, underscores. Group files by type. Delete unused assets. Tidy files make the project easier to hand off.

## Quick start
1. Name the core loop in one sentence.
2. Write the done checklist.
3. Build the smallest playable slice.
4. Play it yourself or show it to QA.
5. Fix the worst problem, then move to the next milestone.

---
description: Save learnings to architecture docs. Args: content to save (optional).
arguments:
  - name: content
    description: Content to save (optional - will auto-extract from conversation if empty)
    required: false
---

# /save - Save Architecture Knowledge

Record knowledge that **impacts future development**.

## What to Save

| Type | Example | Why Save |
|------|---------|----------|
| Architecture decisions | "Events are filtered at the Mode layer" | Understand how system works |
| Knowledge gaps | "git submodule needs separate fetch" | Easy to forget |
| Key code locations | "Entry point is in spawnLoop()" | Know where to look |
| Gotchas | "Don't pass broadcastId or it bypasses filter" | Will make same mistake |
| Data formats | "passes field is updated by AI" | Can't remember without docs |
| Progress | "Phase 1 done, Phase 2 in progress" | Know where we left off |
| Open issues | "Concurrent scenario not tested" | Know what's not done |

## What NOT to Save

- Temporary issues (one-time, won't happen again)
- Play-by-play logs (did A, then B, then C)
- Line numbers (they change)
- Large code blocks (reference files instead)

## Execution

1. **Identify the module** - Which skill file should this go in?
2. **Extract the insight** - What's the reusable knowledge?
3. **Append to skill file** - Add to `.claude/skills/{module}/SKILL.md`
4. **Create if needed** - First save auto-creates `overview` skill

## Skill File Location

```
.claude/skills/
├── overview/SKILL.md      # Project overview (created automatically)
├── backend/SKILL.md       # Backend architecture
├── frontend/SKILL.md      # Frontend architecture
├── {module}/SKILL.md      # Other modules as needed
```

## Skill File Template

```markdown
---
name: module-name
description: One-line description
---

# Module Name

## Overview
What this module does

## Architecture
Core design, key patterns

## Key Details
API behaviors, data formats, important facts

## Gotchas
Problems and solutions
```

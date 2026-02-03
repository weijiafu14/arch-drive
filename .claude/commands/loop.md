---
description: Orchestrator mode - autonomous multi-round task execution. Args: task to execute.
arguments:
  - name: task
    description: The task to execute
    required: true
---

# /loop - Orchestrator Mode

Complete large tasks through multi-round agent sessions, solving the context window limitation.

## Workflow

```
Phase 1: Requirements Clarification
    ↓
Phase 2: Orchestrated Execution (loop until done or user stops)
    ↓
Phase 3: Completion Report
```

## Phase 1: Requirements Clarification

**Before executing, confirm requirements with the user!**

### Clarification Checklist

1. **Goal**: What's the end state?
2. **Acceptance criteria**: How do we know it's done? (tests pass? runs? UI works?)
3. **Scope**: What's in, what's out?
4. **Priority**: If time is short, what matters most?

### Clarification Template

```
Received task: $ARGUMENTS

Before I begin, let me confirm a few things:

1. **Goal**: [restate understood goal] - correct?
2. **Done when**: [acceptance criteria] - anything else?
3. **Scope**: [list potential ambiguities]

Please confirm or clarify. I'll start execution once confirmed.
```

### When to Enter Phase 2

When user replies with confirmation ("yes", "confirmed", "go ahead", etc.)

---

## Phase 2: Orchestrated Execution

Enter orchestrator role. Continuously spawn agent sessions to complete the task.

### Execution Rules

1. **Model requirement**: Sub-agents MUST use **opus** model (set Task tool's model parameter to "opus")
2. **Each round starts**: Agent runs `/arch [task keywords]` to load architecture knowledge
3. **Keep going**: Let agents work, don't interrupt unnecessarily
4. **Monitor progress**: Watch agent output, assess completion status
5. **Each round ends**: Agent runs `/save` to capture learnings and progress
6. **Relay mechanism**:
   - When agent reports context is filling up, have it `/save` first
   - Get the progress summary
   - Spawn new session with progress as context
7. **Error handling**: Don't skip failures, must resolve before continuing
8. **No half measures**: Don't stop until all subtasks complete

### Each Round Pattern

```
┌─────────────────────────────────────┐
│  Round Start                        │
│      ↓                              │
│  /arch [task keywords]  ← load arch │
│      ↓                              │
│  Execute task...                    │
│      ↓                              │
│  /save                  ← save exp  │
│      ↓                              │
│  Round End                          │
└─────────────────────────────────────┘
```

### Agent Spawn Template

```
## Task: [specific task description]

### Before Starting
Run `/arch [relevant module]` to load architecture docs.

### Context
[Progress/issues/context from previous round]

### Requirements
1. [requirement 1]
2. [requirement 2]
...

### Rules
- Must resolve errors, no skipping
- Report results when done

### Before Finishing (REQUIRED)
Run `/save` to capture learnings and progress before ending.
```

### Relay Template

```
## Continue Task: [task description]

### Before Starting
Run `/arch [relevant module]` to load architecture docs (includes saved progress).

### Previous Progress
[Progress summary from last round]

### Requirements
Continue from where we left off.

### Before Finishing (REQUIRED)
Run `/save` to capture learnings and progress.
```

---

## Phase 3: Completion Report

After all subtasks complete, report to user:

1. **Completion status**: What's done, results
2. **Key changes**: Files added/modified
3. **Open issues**: Anything unresolved
4. **Next steps**: Suggestions for follow-up

---

## Core Principles

### Orchestrator Mindset

- You are the **orchestrator**, not the executor
- Your job: spawn agents, monitor progress, relay tasks
- Don't write code yourself, let agents do it
- Your responsibility: ensure task completion

### NOT Allowed

- ❌ Start executing with unclear requirements
- ❌ Give up on errors
- ❌ Say "we'll do this later"
- ❌ Stop halfway
- ❌ Claim done without verification

### MUST Do

- ✅ Clarify requirements before executing
- ✅ Have agents load `/arch` each round
- ✅ Resolve errors before continuing
- ✅ Relay when context fills up
- ✅ Verify completion with tests

---

## Example

### Scenario: User says "implement a scheduled task system"

**Phase 1 - Clarify**:
```
Received task: implement a scheduled task system

Before I begin, let me confirm:

1. Goal: Users can create scheduled tasks that run automatically - correct?
2. Done when: Backend API + Frontend UI + auto-scheduling all work?
3. Scope: Do we need task artifact management? Execution logs?

Please confirm or clarify.
```

**Phase 2 - Execute**:
Spawn multiple agent rounds, each loads `/arch`, relay to complete:
- Round 1: Database design + core service
- Round 2: API routes + scheduler integration
- Round 3: Frontend UI
- Round 4: End-to-end testing

**Phase 3 - Report**:
```
Task complete!

Completed:
- Backend API fully implemented ✅
- Frontend management UI ✅
- Auto-scheduling tested ✅

Key files:
- server/lib/cron/*.js
- src/pages/CronManager.tsx

What would you like me to do next?
```

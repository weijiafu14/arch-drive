# arch-drive

**Give Claude Code persistent project memory and infinite task stamina.**

arch-drive is a pure prompt engineering framework that transforms Claude Code into a self-learning, self-driving AI assistant. No backend code required - just 3 markdown files.

## The Problem

1. **Claude forgets everything** - Each conversation starts fresh. Claude makes the same mistakes repeatedly.
2. **Large tasks fail** - Complex projects exceed the context window. Claude stops mid-way.

## The Solution

### 1. Project Memory System (`/arch` + `/save`)

```
Before coding                     After coding
     ↓                                ↓
 /arch loads knowledge            /save captures learnings
     ↓                                ↓
Claude works with context        Knowledge persists to files
```

Knowledge accumulates in `.claude/skills/` directory. The more you use it, the smarter Claude gets on your project.

### 2. Infinite Stamina Mode (`/loop`)

```
Phase 1: Clarify requirements (prevent wrong direction)
    ↓
Phase 2: Orchestrated execution
    ┌─────────────────────────────────┐
    │ Each round:                     │
    │   /arch → execute → /save       │
    │                                 │
    │ When context runs low:          │
    │   save progress → new agent     │
    └─────────────────────────────────┘
    ↓
Phase 3: Final report
```

User says one sentence, Claude autonomously completes hours of work.

## Key Insight

**Make Claude think like an orchestrator, not an executor.**

In `/loop` mode, Claude becomes a dispatcher:
- Spawns opus-level agents to do actual work
- Monitors progress and handles errors
- Relays tasks when context fills up
- Never gives up until done

## Installation

1. Copy the `.claude/commands/` folder to your project root
2. Create `.claude/skills/overview/SKILL.md` for your project (or let `/save` create it automatically)
3. Start using `/arch`, `/save`, and `/loop`

```bash
# Clone this repo
git clone https://github.com/user/arch-drive.git

# Copy commands to your project
cp -r arch-drive/.claude/commands your-project/.claude/
```

## Usage

### `/arch [question]` - Load Project Knowledge

Before modifying code, load relevant architecture knowledge:

```
/arch how does the authentication work
/arch websocket message format
/arch database schema
```

Claude will load all relevant skill files and answer with full context.

### `/save [content]` - Capture Learnings

After discovering something valuable, save it:

```
/save                    # Auto-extract from conversation
/save the API returns unwrapped data, no need to access .data.data
```

Knowledge is appended to `.claude/skills/{module}/SKILL.md`.

### `/loop [task]` - Autonomous Multi-Round Execution

For large tasks that exceed single-session capacity:

```
/loop implement a complete user authentication system
/loop refactor the entire API layer to use TypeScript
/loop add comprehensive test coverage to all services
```

Claude will:
1. Clarify requirements with you first
2. Break down into manageable chunks
3. Execute round by round, relaying progress
4. Report back when complete

## Skill File Format

```markdown
---
name: module-name
description: One-line description
---

# Module Name

## Overview
What this module does

## Architecture
Core design decisions

## Key Details
API behaviors, data formats, important implementations

## Gotchas
Problems encountered and solutions
```

## Why This Works

### vs. Ralph Mode

Ralph mode requires backend infrastructure (event interception, session management, prd.json/progress.txt orchestration). arch-drive achieves the same goal with **pure prompt engineering**:

| Aspect | Ralph Mode | arch-drive |
|--------|-----------|------------|
| Implementation | Backend code, event filtering, session management | 3 markdown files |
| Complexity | High (prd.json, progress.txt, orchestration layer) | Low (just prompts) |
| Portability | Tied to specific architecture | Any Claude Code user can use |
| Orchestration | Backend program controls | Claude becomes the orchestrator |

**Key insight**: Instead of building infrastructure to control Claude, we teach Claude to control itself.

### vs. Official Claude Memory

Claude's built-in memory is general-purpose. arch-drive is **project-specific**:
- Stores architecture decisions, not preferences
- Captures gotchas and patterns unique to your codebase
- Knowledge is version-controlled with your code

### vs. RAG/Vector Search

arch-drive uses **structured skill files**, not vector embeddings:
- Developers curate what matters
- No retrieval noise or hallucination
- Knowledge is human-readable and editable

### vs. Complex Agent Frameworks

arch-drive is **pure prompt engineering**:
- Zero dependencies
- Works with vanilla Claude Code
- No backend infrastructure needed

## Best Practices

1. **Start with overview** - Create `.claude/skills/overview/SKILL.md` first
2. **Save frequently** - After each significant discovery, run `/save`
3. **Use /arch before coding** - Never modify code without loading context
4. **Trust /loop** - Let it run, don't micro-manage

## Examples

See the `examples/` directory for sample skill files and project setups.

## Contributing

Contributions welcome! Please read our contributing guidelines.

## License

MIT

---

**arch-drive** - Architecture-driven, knowledge-accumulated, infinitely-sustained AI coding.

# arch-drive Design Philosophy

## The Core Problem

AI coding assistants have two fundamental limitations:

1. **No persistent memory** - Each conversation starts fresh
2. **Limited context window** - Large tasks exceed capacity

These aren't bugs - they're architectural constraints. arch-drive works *with* these constraints instead of fighting them.

---

## Design Principle 1: Externalize Memory

### The Insight

Instead of trying to make Claude "remember" things, **write knowledge to files** that Claude can read.

```
Traditional approach:
  Claude's memory ← volatile, lost between sessions

arch-drive approach:
  .claude/skills/*.md ← persistent, version-controlled
```

### Why Files > Vector DB

| Vector DB | Skill Files |
|-----------|-------------|
| Automated retrieval | Developer-curated |
| Can retrieve noise | Always relevant |
| Black box | Human-readable |
| Requires infrastructure | Just markdown |

### Why Structured > Unstructured

Skill files have a consistent format:
- Overview
- Architecture
- Key Details
- Gotchas

This structure means Claude knows where to look for what.

---

## Design Principle 2: Orchestrator Mindset

### The Insight

When context fills up, don't try to compress - **relay to a fresh agent**.

The key breakthrough: Make Claude think of itself as an **orchestrator**, not an executor.

```
Executor mindset:
  "I need to complete this task"
  → Runs out of context
  → Fails or produces garbage

Orchestrator mindset:
  "I need to ensure this task gets completed"
  → Spawns agents to do work
  → Relays progress when context fills
  → Guarantees completion
```

### The Loop Pattern

```
┌─────────────────────────────────┐
│  /arch → execute → /save        │
│           ↓                     │
│  context full?                  │
│    yes → save progress, relay   │
│    no  → continue               │
└─────────────────────────────────┘
```

Each round:
1. Loads architecture knowledge (/arch)
2. Does actual work
3. Saves learnings (/save)

Progress accumulates in skill files, so the next agent can pick up where the last one left off.

---

## Design Principle 3: Zero Infrastructure

### The Insight

The best tool is the one that requires no setup.

arch-drive is pure prompt engineering:
- No backend server
- No database
- No API keys (beyond Claude itself)
- No dependencies

Just copy 3 markdown files and you're done.

### Why This Matters

Complex agent frameworks fail because:
1. Setup friction prevents adoption
2. Infrastructure costs limit experimentation
3. Complexity breeds bugs

arch-drive proves that sophisticated behavior can emerge from well-designed prompts.

---

## Comparison with Alternatives

### vs. Claude's Built-in Memory

| Claude Memory | arch-drive |
|---------------|------------|
| General preferences | Project-specific architecture |
| User controls | AI + User collaborate |
| Single global memory | Per-project skill files |

### vs. RAG Systems

| RAG | arch-drive |
|-----|------------|
| Automatic chunking | Manual curation |
| Retrieval noise | Always relevant |
| Infrastructure required | Zero infra |

### vs. Complex Agent Frameworks (AutoGPT, etc.)

| Complex Frameworks | arch-drive |
|--------------------|------------|
| Multiple AI calls per step | Efficient single calls |
| Custom infrastructure | Vanilla Claude Code |
| Debugging nightmare | Transparent prompts |

---

## The Three Commands

### /arch - Load Before Acting

**Purpose**: Ensure Claude has context before modifying code

**Why it works**: Prevents the #1 cause of AI coding mistakes - acting without understanding

### /save - Capture After Learning

**Purpose**: Convert ephemeral discoveries into persistent knowledge

**Why it works**: Knowledge compounds over time, making future sessions more effective

### /loop - Orchestrate Don't Execute

**Purpose**: Complete tasks that exceed single-session capacity

**Why it works**: Breaks the context window barrier through systematic relay

---

## Future Directions

1. **Cross-project skills** - Share skills between similar projects
2. **Skill inheritance** - Override project skills with team/org defaults
3. **Automated skill discovery** - Let Claude propose new skills to create

---

## Conclusion

arch-drive demonstrates that AI limitations can be addressed through clever prompt engineering rather than complex infrastructure.

The key insights:
1. Externalize memory to files
2. Think orchestrator, not executor
3. Keep it simple

These principles can be applied beyond arch-drive to any AI coding workflow.

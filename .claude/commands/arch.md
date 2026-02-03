---
description: Load project architecture knowledge. Args: question to explore.
arguments:
  - name: question
    description: The question or topic to explore
    required: true
---

# /arch - Load Architecture Knowledge

Load relevant skill files based on the question: `$ARGUMENTS`

## How It Works

1. **Analyze the question** - What modules, features, or concepts are involved?
2. **Find relevant skills** - Check `.claude/skills/` directory for matching skill files
3. **Load ALL relevant skills** - Don't just pick one, load everything related
4. **Answer with context** - Use the loaded knowledge to provide informed responses

## Execution Steps

1. List available skills in `.claude/skills/*/SKILL.md`
2. Match question keywords to skill names and descriptions
3. Read all matching skill files
4. If no skill exists, search the codebase and suggest using `/save` to capture the knowledge

## Multi-Dimensional Analysis

Consider multiple angles when matching skills:

| Dimension | Example |
|-----------|---------|
| **Module** | Which code directories are involved? |
| **Feature** | What functionality is being discussed? |
| **Action** | Is user debugging? Exploring? Building? |

## Examples

| Question | Skills to Load |
|----------|---------------|
| "How does auth work?" | auth, backend, api |
| "Debug the websocket issue" | websocket, debugging |
| "Understand the codebase" | overview |
| "How does A call B?" | A's skill + B's skill |

## If No Skill Exists

1. Search the codebase to answer the question
2. Provide the answer
3. Suggest: "This knowledge could be saved with `/save` for future reference"

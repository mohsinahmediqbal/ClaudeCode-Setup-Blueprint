# Claude Code Setup Blueprint

## Purpose

This blueprint codifies the process for creating Claude Code workflows, agents, skills, rules, and context systems. Use it whenever you need to set up Claude Code for a new project or task type.

**Examples of when to use this:**
- Setting up a new project from scratch
- Creating a debugging workflow
- Building a refactoring workflow
- Creating a code review system
- Setting up a migration workflow
- Any repeatable development process

---

## Overview: The Components

| Component | What It Is | When You Need It |
|-----------|------------|------------------|
| **CLAUDE.md** | Project rules and conventions | Always - every project needs this |
| **Workflow** | Step-by-step process for a task type | When you have a repeatable multi-step process |
| **Agents** | Specialized personas for specific jobs | When different parts of the workflow need different expertise |
| **Skills** | Technical how-to guides | When agents need specific technical knowledge |
| **Context** | Project state and history | Always - maintains continuity across sessions |
| **Commands** | Shortcuts to trigger workflows | When you want quick access to common tasks |

### How They Connect

```
User triggers Command
    ↓
Command invokes Workflow
    ↓
Workflow reads Context (current state)
    ↓
Workflow assigns Agents to phases
    ↓
Agents read Skills for technical guidance
    ↓
Agents follow Rules from CLAUDE.md
    ↓
Agents update Context with progress
    ↓
Loop until complete
```

---

## Phase 1: Discovery Questions

Before creating anything, answer these questions. The answers determine what you need to build.

### About the Task

```
1. What is the primary task/workflow?
   Example: "Building new features", "Debugging issues", "Refactoring code"

2. Is this task repeatable with a consistent process?
   - Yes → Create a workflow
   - No → Might just need rules and context

3. What are the major phases of this task?
   List them in order. Example:
   - Phase 1: Understand the problem
   - Phase 2: Plan the solution
   - Phase 3: Implement
   - Phase 4: Verify

4. Can phases run in parallel or must they be sequential?
   This affects agent design.

5. What does "done" look like?
   Define completion criteria for the workflow.
```

### About Specialization

```
6. Does each phase need different expertise?
   - Yes → Create separate agents
   - No → Single agent or no agents needed

7. List the distinct roles needed:
   Example: "Database expert", "Frontend builder", "Tester", "Reviewer"

8. Should agents work in isolation (worktrees) or on the same branch?
   - Parallel work → Worktrees
   - Sequential work → Same branch

9. Is there a final quality gate?
   - Yes → Create a reviewer agent that can block
```

### About Technical Knowledge

```
10. What technical knowledge is needed?
    List specific technologies, patterns, or techniques.
    Example: "Laravel migrations", "React hooks", "S3 uploads"

11. Is this knowledge project-specific or reusable?
    - Project-specific → Put in CLAUDE.md
    - Reusable → Create skills

12. Are there common patterns that must be followed?
    Document these as skills.

13. Are there common mistakes to avoid?
    Document these in skills or CLAUDE.md.
```

### About Context

```
14. Does this workflow need to maintain state across sessions?
    - Yes → Design context structure
    - No → Minimal context needed

15. What information needs to persist?
    - Decisions made
    - Progress on tasks
    - Patterns discovered
    - Issues encountered

16. Should context be organized by feature, by date, or other?
    Design folder structure accordingly.
```

### About Self-Improvement

```
17. Should the system update itself when new information is provided?
    - Yes → Add self-improvement protocol
    - No → Static documentation

18. What types of updates are expected?
    - New conventions
    - Bug fixes in guidance
    - New requirements
    - Pattern discoveries
```

---

## Phase 2: Design the Structure

Based on your answers, design what you need.

### Decision Tree

```
Is this a repeatable process?
├── No → Just create CLAUDE.md + Context
└── Yes → Create Workflow
    │
    ├── Does it have distinct phases?
    │   ├── No → Simple workflow, no agents
    │   └── Yes → Create workflow with phases
    │       │
    │       └── Do phases need different expertise?
    │           ├── No → No agents needed
    │           └── Yes → Create agents for each role
    │
    └── Does it need technical guidance?
        ├── No → Rules in CLAUDE.md are enough
        └── Yes → Create skills
            │
            └── Is the knowledge reusable across projects?
                ├── No → Put in CLAUDE.md
                └── Yes → Create skill files
```

### File Structure Template

```
.claude/
├── settings.json           # Claude Code settings
├── commands.md             # Quick reference for all commands
├── commands/
│   └── [command-name].md   # Detailed command instructions
├── agents/
│   └── [agent-name].md     # One file per agent
├── skills/
│   └── [skill-name].md     # One file per skill
├── workflows/
│   └── [workflow-name].md  # One file per workflow
├── context/
│   ├── summary.md          # Always: concise current state
│   ├── decisions.md        # Always: decision log
│   ├── codebase.md         # If analyzing existing code
│   └── [domain]/           # Domain-specific context
│       └── [item].md
└── docs/
    └── [spec-name].md      # Specifications for work

CLAUDE.md                   # Root: project rules
.claudeignore               # Root: files to ignore
```

---

## Phase 3: Create the Components

### 3.1 CLAUDE.md Template

```markdown
# [Project Name]

## Project Overview

[Brief description of what this project is]

**Tech Stack:**
- [Technology 1]
- [Technology 2]

---

## Quick Reference

```bash
# Common commands
[command 1]
[command 2]
```

---

## Code Conventions

### Naming

| Element | Convention | Example |
|---------|------------|---------|
| [Element] | [pattern] | [example] |

### [Category] Conventions

[Specific rules for this category]

---

## Agents

| Agent | Command | Purpose |
|-------|---------|---------|
| [name] | `/agent [name]` | [what it does] |

---

## Skills

| Skill | Agent | Purpose |
|-------|-------|---------|
| [name] | [agent] | [what it teaches] |

---

## DO

- [Good practice 1]
- [Good practice 2]

## DO NOT

- [Bad practice 1]
- [Bad practice 2]

---

## Self-Improvement Protocol

[Include if self-updating is needed]

### When to Update

| Trigger | What to Update |
|---------|----------------|
| [trigger] | [files to update] |

### How to Update

1. Acknowledge the new information
2. Identify which file(s) need updating
3. Update immediately
4. Confirm with user
```

### 3.2 Workflow Template

```markdown
# [Workflow Name]

## Overview

[What this workflow accomplishes]

**Command:** `/[command-name]`

---

## Prerequisites

- [What must be true before starting]

---

## Context System

### Structure

```
.claude/context/
├── summary.md
├── [other context files]
```

### Context Rules

1. Always read summary.md first
2. Update after each phase
3. [Other rules]

---

## Phase 1: [Phase Name]

### Purpose
[What this phase accomplishes]

### Agent
`[agent-name]` or "None"

### Skills to Read
- `[skill-1].md`
- `[skill-2].md`

### Steps

1. [Step 1]
2. [Step 2]
3. [Step 3]

### Completion Criteria
- [ ] [Criterion 1]
- [ ] [Criterion 2]

### Update Context
```
Update: [which context file]
- [what to add]
```

---

## Phase 2: [Phase Name]

[Repeat structure for each phase]

---

## Phase N: [Final Phase]

[Usually verification/review]

---

## Agent-Skill-Rules Reference

| Agent | Skills | Rules Section |
|-------|--------|---------------|
| [agent] | [skills] | [CLAUDE.md section] |

---

## Self-Improvement Protocol

[When and how to update workflow, agents, skills based on learnings]

---

## Checklist Summary

### Starting a Session
- [ ] [Check 1]
- [ ] [Check 2]

### After Each Phase
- [ ] [Check 1]
- [ ] [Check 2]

### Before Completing
- [ ] [Check 1]
- [ ] [Check 2]
```

### 3.3 Agent Template

```markdown
# [Agent Name]

## Role

[One sentence describing this agent's job]

## When to Use

Use this agent when:
- [Situation 1]
- [Situation 2]

## Skills

Read these before starting:
- `.claude/skills/[skill-1].md`
- `.claude/skills/[skill-2].md`

## Rules

Follow these sections from CLAUDE.md:
- [Section 1]
- [Section 2]

## Isolation

- [ ] Uses worktree (parallel work)
- [ ] Uses main branch (sequential work)

## Process

### Step 1: [Name]
[What to do]

### Step 2: [Name]
[What to do]

### Step N: [Name]
[What to do]

## Completion Criteria

- [ ] [Criterion 1]
- [ ] [Criterion 2]

## Handoff

When complete:
1. [What to do]
2. [What to hand off to next agent]

## Common Mistakes

- [Mistake 1] → [How to avoid]
- [Mistake 2] → [How to avoid]
```

### 3.4 Skill Template

```markdown
# [Skill Name]

## Purpose

[What this skill teaches]

## When to Use

Use this skill when:
- [Situation 1]
- [Situation 2]

## Prerequisites

- [What you need to know first]

---

## Core Concepts

### [Concept 1]

[Explanation]

```code
[Example]
```

### [Concept 2]

[Explanation]

```code
[Example]
```

---

## Patterns

### Pattern: [Name]

**When:** [When to use this pattern]

**How:**
```code
[Code example]
```

**Why:** [Rationale]

---

## Common Mistakes

| Mistake | Why It's Wrong | Correct Approach |
|---------|----------------|------------------|
| [mistake] | [reason] | [fix] |

---

## Checklist

Before using this skill:
- [ ] [Check 1]
- [ ] [Check 2]

After using this skill:
- [ ] [Check 1]
- [ ] [Check 2]

---

## Examples

### Example 1: [Name]

**Scenario:** [Description]

**Solution:**
```code
[Code]
```

### Example 2: [Name]

[Repeat structure]

---

## References

- [Link or reference 1]
- [Link or reference 2]
```

### 3.5 Context Summary Template

```markdown
# Project Context Summary

> **Read this file first at the start of every session.**
> Last updated: [DATE]

---

## Current State

### Built
- [Completed item 1]
- [Completed item 2]

### In Progress
- [ ] [In-progress item] - See: `[context file path]`

### Blocked
- [Blocked item] - Reason: [reason]

---

## Tech Stack

| Component | Version/Details |
|-----------|-----------------|
| [Component] | [Version] |

---

## Active Work

| Item | Status | Context File |
|------|--------|--------------|
| [Item] | [Status emoji] | `[path]` |

**Legend:** ✅ Complete | 🟡 In Progress | ⬜ Not Started | 🔴 Blocked

---

## Recent Changes

| Date | Change | Details |
|------|--------|---------|
| [Date] | [Change] | [Details] |

---

## Key Decisions

> Full log: `decisions.md`

| Decision | Date | Rationale |
|----------|------|-----------|
| [Decision] | [Date] | [Why] |

---

## Known Issues

| Issue | Severity | Status |
|-------|----------|--------|
| [Issue] | [Severity] | [Status] |

---

## Next Steps

1. [ ] [Next step 1]
2. [ ] [Next step 2]

---

## Quick Links

- **Rules:** `CLAUDE.md`
- **Workflow:** `.claude/workflows/[name].md`
- **Agents:** `.claude/agents/`
- **Skills:** `.claude/skills/`
```

### 3.6 Command Template

```markdown
# [Command Name]

## Purpose

[What this command does]

**Usage:** `/[command]` or "[trigger phrase]"

---

## What It Does

1. [Step 1]
2. [Step 2]
3. [Step 3]

---

## Prerequisites

- [What must be true]

---

## Detailed Instructions

### Step 1: [Name]

[Detailed instructions]

```bash
[Commands to run]
```

### Step 2: [Name]

[Repeat structure]

---

## Expected Output

[What should happen when complete]

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| [Problem] | [Solution] |
```

---

## Phase 4: The Questioning Script

Use this script when setting up a new workflow. Copy and answer each question.

```markdown
# Workflow Setup Questionnaire

## Basic Info

**Workflow name:** 
**Primary purpose:** 
**Trigger command:** /

## Task Definition

**What is the main task?**


**What are the phases? (list in order)**
1. 
2. 
3. 
4. 

**What does "done" look like?**


## Agents

**Do you need specialized agents?** Yes / No

**If yes, list them:**
| Agent Name | Purpose | Runs When |
|------------|---------|-----------|
| | | |

**Should agents work in parallel?** Yes / No

**Is there a final reviewer/blocker?** Yes / No

## Skills

**What technical knowledge is needed?**
1. 
2. 
3. 

**Are these reusable across projects?** Yes / No

## Context

**What state needs to persist?**
- [ ] Decisions
- [ ] Progress
- [ ] Patterns discovered
- [ ] Issues encountered
- [ ] Other: 

**How should context be organized?**
- [ ] By feature
- [ ] By date
- [ ] By phase
- [ ] Other: 

## Rules

**What conventions must be followed?**
1. 
2. 
3. 

**What must NEVER be done?**
1. 
2. 
3. 

## Self-Improvement

**Should the system self-update?** Yes / No

**What triggers updates?**
- [ ] New conventions discovered
- [ ] User corrections
- [ ] Mistakes found
- [ ] Other: 
```

---

## Phase 5: Generation Prompt

Once you've answered the questions, use this prompt with Claude:

```
I need to create a Claude Code workflow for [PURPOSE].

Here are my answers to the setup questionnaire:

[PASTE YOUR ANSWERS]

Based on this, please create:

1. CLAUDE.md - Project rules
2. Workflow file - Step-by-step process
3. Agent files - One for each agent listed
4. Skill files - One for each skill needed
5. Context templates - summary.md, decisions.md, and any domain-specific context
6. Command files - For triggering the workflow

Use the templates from the Claude Code Setup Blueprint.

For each file, explain:
- What it does
- How it connects to other files
- When it gets used

After creating, give me the folder structure and a checklist for setup.
```

---

## Examples

### Example 1: Debugging Workflow

**Questionnaire answers:**
- Purpose: Debug issues in production
- Phases: Reproduce → Diagnose → Fix → Verify
- Agents: log-analyzer, debugger, fixer, tester
- Skills: log-reading, debugging-techniques, test-writing

**Results in:**
```
.claude/
├── workflows/debug.md
├── agents/
│   ├── log-analyzer.md
│   ├── debugger.md
│   ├── fixer.md
│   └── tester.md
├── skills/
│   ├── log-reading.md
│   ├── debugging-techniques.md
│   └── test-writing.md
└── context/
    └── bugs/
        └── [bug-id].md
```

### Example 2: Refactoring Workflow

**Questionnaire answers:**
- Purpose: Refactor legacy code safely
- Phases: Analyze → Plan → Refactor → Test → Review
- Agents: analyzer, planner, refactorer, test-writer, reviewer
- Skills: code-smells, refactoring-patterns, test-coverage

**Results in:**
```
.claude/
├── workflows/refactor.md
├── agents/
│   ├── analyzer.md
│   ├── planner.md
│   ├── refactorer.md
│   ├── test-writer.md
│   └── reviewer.md
├── skills/
│   ├── code-smells.md
│   ├── refactoring-patterns.md
│   └── test-coverage.md
└── context/
    └── refactors/
        └── [refactor-name].md
```

### Example 3: Simple Review Workflow

**Questionnaire answers:**
- Purpose: Code review before merge
- Phases: Review (single phase)
- Agents: None (simple workflow)
- Skills: code-review-checklist

**Results in:**
```
.claude/
├── workflows/review.md
├── skills/
│   └── code-review-checklist.md
└── context/
    └── reviews/
        └── [pr-id].md
```

---

## Quick Reference Card

### Minimum Setup (Any Project)
- CLAUDE.md
- .claude/context/summary.md

### Standard Setup (Repeatable Process)
- CLAUDE.md
- .claude/workflows/[name].md
- .claude/context/summary.md
- .claude/context/decisions.md

### Full Setup (Complex Multi-Phase)
- CLAUDE.md
- .claude/workflows/[name].md
- .claude/agents/[multiple].md
- .claude/skills/[multiple].md
- .claude/commands/[name].md
- .claude/context/[full structure]

### When to Create Each

| Create | When |
|--------|------|
| Agent | A phase needs specialized expertise |
| Skill | Technical knowledge needs documenting |
| Workflow | Process has multiple steps that repeat |
| Command | You want a quick trigger for a workflow |
| Context | State needs to persist across sessions |

---

## Checklist: Setting Up a New Workflow

- [ ] Answer discovery questions (Phase 1)
- [ ] Design structure based on answers (Phase 2)
- [ ] Create CLAUDE.md with project rules
- [ ] Create workflow file with all phases
- [ ] Create agent files (if needed)
- [ ] Create skill files (if needed)
- [ ] Create command files (if needed)
- [ ] Create context templates
- [ ] Add self-improvement protocol
- [ ] Test the workflow end-to-end
- [ ] Refine based on learnings

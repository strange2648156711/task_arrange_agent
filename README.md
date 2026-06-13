# Daily Task Analyzer — Claude Code Skill

A Claude Code skill that transforms your daily work task list into a visual execution plan. Paste 3-5 feature-level tasks, and the skill interactively decomposes each into sub-tasks, classifies them as human or AI work, maps dependencies, and renders an ASCII topology graph showing exactly what to do yourself and what to dispatch in parallel.

**Core principle:** Two categories + a dependency graph = you see exactly what to do yourself and what to dispatch in parallel.

## Features

### 🧩 Interactive Task Decomposition

Each feature-level task is broken into 2-5 actionable sub-tasks with short descriptive labels. The skill walks through tasks one at a time, confirming each breakdown before moving on.

### 👤🤖 Two-Category Classification

| Category | Icon | Meaning |
|-----------|------|---------|
| Human-Required | 👤 | Needs human judgment, creativity, or authority — defining specs, confirming requirements, designing UI, approving architecture |
| AI-Executable | 🤖 | Fully automatable by an AI agent — writing code, generating tests, fixing bugs, refactoring, configuring |

Parallelization is a **graph property**, not a third category. The topology diagram makes it visually obvious which AI tasks can run concurrently.

### 🔗 Dependency Inference

Pattern-based rules automatically detect dependencies:
- "Implement X" depends on "Design X"
- "Write tests for X" depends on "Implement X"
- "Deploy X" depends on all implementation and test sub-tasks
- "Fix X" stands alone — bug fixes are independent entry points

Cross-task dependencies are reviewed interactively before the final report is rendered.

### 📊 Three-Section Output Report

1. **Full Task Table** — every sub-task grouped by parent feature, with category and dependency columns
2. **ASCII Dependency Graph** — a topological diagram using descriptive labels, where independent branches are visually separated and parallelizable AI tasks are immediately obvious
3. **Execution Plan** — prioritized human-first ordering: your focus tasks, parallel dispatch waves for AI agents, and the critical path

## Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/daily-task-analyzer.git

# Copy the skill to your Claude Code skills directory
mkdir -p ~/.claude/skills/daily-task-analyzer
cp daily-task-analyzer/SKILL.md ~/.claude/skills/daily-task-analyzer/SKILL.md
```

## Usage

Invoke the skill by typing `/daily-task-analyzer` in Claude Code, or simply describe your daily tasks:

```
/daily-task-analyzer

Today:
1. Add user authentication to the app
2. Fix the payment validation bug
3. Redesign the dashboard with new metrics
```

The skill will:
1. **Decompose** each task into sub-tasks (one at a time)
2. **Classify** each sub-task as 👤 Human-Required or 🤖 AI-Executable
3. **Infer dependencies** between sub-tasks
4. **Present a mini-table** for your confirmation — you can reclassify or adjust dependencies
5. **Review cross-task dependencies** after all tasks are processed
6. **Render the final report** with all three sections

## Example

### Input

```
Today:
1. Add user authentication to the app
2. Fix the payment validation bug
3. Redesign the dashboard with new metrics
```

### Output — Section 1: Full Task Table

```
┌────────────────────┬──────────────────────────────┬──────────┬─────────────────────┐
│ Task               │ Sub-task                     │ Category │ Depends On          │
├────────────────────┼──────────────────────────────┼──────────┼─────────────────────┤
│ Add user auth      │ Define auth requirements     │ 👤 Human │ —                   │
│ Add user auth      │ Implement JWT middleware     │ 🤖 AI   │ Define auth reqs    │
│ Add user auth      │ Write auth unit tests        │ 🤖 AI   │ Implement JWT       │
│ Fix payment bug    │ Fix payment validation       │ 🤖 AI   │ —                   │
│ Fix payment bug    │ Add payment error logging    │ 🤖 AI   │ Fix pymt validation │
│ Dashboard redesign │ Design new dashboard layout  │ 👤 Human │ —                   │
│ Dashboard redesign │ Implement dashboard API      │ 🤖 AI   │ Design dashboard    │
│ Dashboard redesign │ Build dashboard frontend     │ 🤖 AI   │ Dashboard API       │
└────────────────────┴──────────────────────────────┴──────────┴─────────────────────┘
```

### Output — Section 2: ASCII Dependency Graph

```
                    👤 Define auth reqs          🤖 Fix pymt validation       👤 Design dashboard
                           │                            │                          │
                    🤖 Implement JWT               🤖 Add pymt logging      🤖 Implement dashboard API
                           │                            │                          │
                    🤖 Write auth tests                ✅                    🤖 Build dashboard frontend
                           │                                                       │
                           ✅                                                       ✅
```

### Output — Section 3: Execution Plan

```
═══════════════════════════════════════════════════════
EXECUTION PLAN
═══════════════════════════════════════════════════════

YOUR FOCUS — unblock the most AI work first:
  1. 👤 "Define auth requirements" — unblocks 2 AI tasks
  2. 👤 "Design new dashboard layout" — unblocks 2 AI tasks

THEN DISPATCH IN PARALLEL:
  Wave 1 (immediately, no dependencies):
    • Agent: "Fix payment validation bug, then add payment error logging"

  Wave 2 (after Define auth reqs + Design dashboard complete):
    • Agent A: "Implement JWT middleware, then write auth unit tests"
    • Agent B: "Implement dashboard API, then build dashboard frontend"

CRITICAL PATH (longest chain):
  Define auth → Implement JWT → Write auth tests
  Estimated: ~3 human-hours + ~2 AI-hours
═══════════════════════════════════════════════════════
```

## Reading the Dependency Graph

- **👤 Human-Required nodes** — tasks only you can do; do these first to unblock AI work
- **🤖 AI-Executable nodes** — tasks you can dispatch to an AI agent
- **Vertical edges (`│`)** — show dependencies: the child depends on the parent being done first
- **✅ Leaf nodes** — terminal tasks with no dependents; completing these finishes the branch
- **Independent branches** — any two 🤖 nodes with no path between them can run **concurrently** in separate agents
- **Horizontal spacing** — visually separates independent branches so parallelization is obvious at a glance

## Input Rules

| Situation | Behavior |
|-----------|----------|
| Empty input | Prompts: "I don't see any tasks. Paste your daily list and I'll break it down." |
| More than 8 feature-level items | Warns about dense graphs, suggests splitting into two sessions |
| Unclear task description | Asks a clarifying question rather than guessing |
| Circular dependency detected | Flags immediately: "A ↔ B. Please break this cycle." |

## Scope

**This skill does:**
- Decompose feature-level tasks into actionable sub-tasks (2-5 per feature)
- Classify each sub-task as 👤 Human-Required or 🤖 AI-Executable
- Infer dependencies using pattern-based rules
- Walk through each task interactively, accepting corrections
- Build and render a dependency graph with ASCII art
- Identify parallelization opportunities via the topology
- Produce a prioritized execution plan with dispatch waves

**This skill does NOT:**
- Execute any of the AI tasks — it is a planning/reporting tool only
- Estimate precise task durations
- Track task completion status across sessions
- Integrate with project management tools (Jira, Linear, etc.)

## File Structure

```
daily-task-analyzer/
├── SKILL.md       # Complete skill definition (282 lines, 10 sections)
├── README.md      # This file
└── docs/
    └── superpowers/
        ├── specs/
        │   └── 2026-06-13-daily-task-analyzer-design.md   # Design spec
        └── plans/
            └── 2026-06-13-daily-task-analyzer.md           # Implementation plan
```

## License

MIT
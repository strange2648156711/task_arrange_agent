# Daily Task Analyzer — Design Spec

## Overview

A skill that receives a free-text daily work task list (3-5 feature-level items), interactively decomposes each into sub-tasks, classifies each as Human-Required or AI-Executable, infers dependencies, and renders a full topology report with ASCII dependency graphs that reveal parallelization opportunities.

**Core principle:** Two categories + a dependency graph = the human sees exactly what to do themselves and what to dispatch in parallel.

---

## Input

Free-text natural language. Example:

```
Today:
1. Add user authentication to the app
2. Fix the payment validation bug
3. Redesign the dashboard with new metrics
```

The skill accepts any reasonable format — numbered lists, bullet points, plain paragraphs. The only assumption is 3-5 feature-level items per session.

---

## Interactive Walkthrough

The skill processes tasks one at a time. For each feature-level task:

### Step 1: Decompose

Break the feature into 2-5 sub-tasks. Each sub-task gets a short descriptive label (3-6 words) suitable for use in diagrams and dependency references. Labels must be unique enough to distinguish across the entire daily list.

### Step 2: Classify

Each sub-task gets one of two categories:

| Category | Icon | Definition |
|-----------|------|-----------|
| Human-Required | 👤 | Needs human judgment, creativity, or authority: defining specs, confirming requirements, designing UI, approving architecture, making product decisions |
| AI-Executable | 🤖 | Fully automatable by a single AI agent: writing implementation code, generating tests, fixing bugs, refactoring, writing docs, configuration changes |

### Step 3: Infer Dependencies

For each sub-task, determine what it depends on. Dependencies can be:
- **Intra-task:** sub-tasks within the same feature (e.g., "Implement JWT middleware" depends on "Define auth requirements")
- **Cross-task:** sub-tasks across different features (e.g., "Build dashboard frontend" depends on "Implement dashboard API")

Dependencies are expressed using the short descriptive labels of the prerequisite sub-tasks. A sub-task with no dependencies is marked "—".

**Inference rules the skill applies:**
- "Implement X" / "Build X" / "Write X" depends on "Design X" or "Define X" if one exists
- "Write tests for X" depends on "Implement X"
- "Deploy X" / "Ship X" depends on all implementation and test sub-tasks for X
- "Fix X" stands alone (no dependency) unless the user specifies otherwise — bug fixes are typically independent entry points
- If no obvious pattern, default to no dependency and let the user add it during review

### Step 4: Present Breakdown

Show a mini-table for the current task:

```
Task: Add user authentication
┌──────────────────────────────┬──────────┬────────────────┐
│ Sub-task                     │ Category │ Depends On     │
├──────────────────────────────┼──────────┼────────────────┤
│ Define auth requirements     │ 👤 Human │ —              │
│ Implement JWT middleware     │ 🤖 AI   │ Define auth    │
│ Write auth unit tests        │ 🤖 AI   │ JWT middleware │
└──────────────────────────────┴──────────┴────────────────┘

Does this breakdown look correct?
```

### Step 5: Handle Feedback

- **User confirms:** move to next task
- **User disputes a category:** present structured options for the disputed sub-task(s):
  - "Change to 👤 Human-Required"
  - "Change to 🤖 AI-Executable"
  - "Keep as is"
- **User disputes a dependency or label:** accept free-text correction
- After correction, re-present the updated mini-table for confirmation
- Repeat until confirmed, then move to next task

### Step 6: Cross-Task Dependency Review

After all tasks are processed, present the merged dependency table and ask: "Any cross-task dependencies I missed?" This catches dependencies the skill couldn't infer (e.g., "Dashboard API" actually depends on "JWT middleware" because both touch the API layer).

---

## Output Report

After all tasks are confirmed, render three sections:

### Section 1: Full Task Table

A single table covering every sub-task, grouped by parent task:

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

### Section 2: ASCII Dependency Graph

A topological diagram using short descriptive labels. Key design rules:
- 👤 marks Human-Required nodes, 🤖 marks AI-Executable nodes
- Vertical edges show dependencies (child depends on parent)
- Independent branches (no shared ancestor below their divergence) are visually separated
- Parallelizable AI tasks are immediately obvious: any two 🤖 nodes with no path between them can run concurrently
- Wrap labels and use consistent spacing so the diagram stays readable in a terminal

```
                    👤 Define auth reqs          🤖 Fix pymt validation       👤 Design dashboard
                           │                            │                          │
                    🤖 Implement JWT               🤖 Add pymt logging      🤖 Implement dashboard API
                           │                            │                          │
                    🤖 Write auth tests                ✅                    🤖 Build dashboard frontend
                           │                                                       │
                           ✅                                                       ✅
```

### Section 3: Execution Plan

Prioritized, human-first ordering:

1. **Your focus (human gates):** which 👤 tasks to do first, ordered by how many 🤖 tasks they unblock
2. **Dispatch in parallel:** groups of AI tasks that can run concurrently, with suggested agent prompts
3. **Critical path:** the longest chain through the graph (by estimated time), so the human knows the theoretical minimum completion time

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

---

## Key Design Decisions

### Why two categories, not three

Parallelization is a property of the dependency graph, not a category of work. An AI task is parallelizable if nothing else depends on it and it depends on nothing currently blocked. The topology diagram makes this visually obvious — a third category would be redundant and often wrong (a task can be parallelizable in one graph but blocked in another).

### Why short descriptive labels, not IDs

Abstract IDs (A1, B2) force the reader to cross-reference constantly. Descriptive labels make the graph self-documenting. The constraint is that labels must be unique enough to distinguish — "Implement JWT" vs "Implement dashboard API" is clear; "Implement" repeated 4 times is not.

### Why interactive walkthrough

Feature-level tasks are ambiguous. "Add user authentication" could mean OAuth, JWT, session-based, etc. The human must confirm the decomposition because the skill can't read minds about what "add authentication" means in context. Structured options for reclassification keep corrections fast and unambiguous.

### Why cross-task dependency review after all tasks

The skill can infer obvious intra-task chains (implement depends on design), but cross-task dependencies are harder (does the dashboard API need auth middleware?). A final review question catches these before the graph is rendered.

---

## Error Handling

- **Empty input:** "I don't see any tasks. Paste your daily list and I'll break it down."
- **Too many tasks (>8):** Warn that the graph may be dense and suggest splitting into two sessions
- **Unclear task description:** Ask a clarifying question rather than guessing ("By 'fix payments,' do you mean the validation bug from yesterday or the new gateway integration?")
- **Circular dependencies detected:** Flag and ask the user to resolve

---

## Scope Boundaries

**This skill does NOT:**
- Execute any of the AI tasks — it's a planning/reporting tool only
- Estimate task durations (beyond rough relative sizing for critical path)
- Track task completion status across sessions
- Integrate with project management tools

**This skill DOES:**
- Decompose feature-level tasks into actionable sub-tasks
- Classify each sub-task as human or AI work
- Build and render a dependency graph with ASCII art
- Identify parallelization opportunities
- Produce a prioritized execution plan
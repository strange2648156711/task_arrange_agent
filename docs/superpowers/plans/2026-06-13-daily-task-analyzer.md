# Daily Task Analyzer Skill — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a skill (`daily-task-analyzer`) that receives a free-text daily work task list, interactively decomposes features into sub-tasks, classifies each as Human-Required or AI-Executable, infers dependencies, and renders an ASCII dependency graph with a prioritized execution plan.

**Architecture:** A single `SKILL.md` file containing the full skill definition — workflow, classification rules, dependency inference rules, output format templates, and error handling. This is a technique skill (not discipline-enforcing), so it follows a flexible pattern: the skill defines the process and output format, and the implementing agent applies it to the user's specific task list.

**Tech Stack:** Markdown (skill definition), ASCII art (diagrams), unicode box-drawing characters (tables)

---

## File Structure

```
~/.claude/skills/daily-task-analyzer/
  SKILL.md              # Main skill file — everything inline
```

Single file, self-contained. No supporting files needed — all content fits inline, no reusable code tools, no heavy reference material.

---

### Task 1: Create Skill Directory and SKILL.md Skeleton

**Files:**
- Create: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Create the skill directory**

```bash
mkdir -p ~/.claude/skills/daily-task-analyzer
```

- [ ] **Step 2: Write SKILL.md with frontmatter and overview**

Write the file with YAML frontmatter and Overview section:

```markdown
---
name: daily-task-analyzer
description: Use when receiving a daily work task list (3-5 feature-level items) that needs decomposition into sub-tasks, classification into human vs AI work, and dependency analysis to identify parallelization opportunities
---

# Daily Task Analyzer

## Overview

Receives a free-text daily work task list, interactively decomposes each feature into sub-tasks, classifies each as Human-Required or AI-Executable, infers dependencies, and renders a full topology report with ASCII dependency graphs that reveal parallelization opportunities.

**Core principle:** Two categories + a dependency graph = the human sees exactly what to do themselves and what to dispatch in parallel.

**This is a planning/reporting skill only — it does not execute any tasks.**
```

- [ ] **Step 3: Verify file was created**

```bash
ls -la ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 2: Write Input and Classification Rules

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add input format section**

Append to SKILL.md:

```markdown
## Input Format

Free-text natural language. Accepts any reasonable format — numbered lists, bullet points, plain paragraphs. The only assumption is 3-5 feature-level items per session.

Example:
```
Today:
1. Add user authentication to the app
2. Fix the payment validation bug
3. Redesign the dashboard with new metrics
```

If the input is empty, respond: "I don't see any tasks. Paste your daily list and I'll break it down."
If the input has more than 8 feature-level items, warn: "This is a large list. The dependency graph may be dense — consider splitting into two sessions. Want to proceed anyway?"
If a task description is unclear, ask a clarifying question rather than guessing: "By 'fix payments,' do you mean the validation bug from yesterday or the new gateway integration?"
```

- [ ] **Step 2: Add classification rules section**

Append to SKILL.md:

```markdown
## Classification Rules

Each sub-task gets one of two categories:

| Category | Icon | Definition |
|-----------|------|-----------|
| Human-Required | 👤 | Needs human judgment, creativity, or authority: defining specs, confirming requirements, designing UI, approving architecture, making product decisions |
| AI-Executable | 🤖 | Fully automatable by a single AI agent: writing implementation code, generating tests, fixing bugs, refactoring, writing docs, configuration changes |

**Classification guide:**
- "Design", "Define", "Decide", "Approve", "Confirm", "Choose" → 👤 Human-Required
- "Implement", "Build", "Write", "Fix", "Refactor", "Generate", "Configure" → 🤖 AI-Executable
- If a sub-task could go either way (e.g., "Review PR"), default to 👤 Human-Required and let the user correct it
- "Write tests" is 🤖 AI-Executable — test code is code
- "Write docs" is 🤖 AI-Executable — documentation generation is automatable
```

- [ ] **Step 3: Verify the appended content**

```bash
grep -c "Classification Rules" ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 3: Write Dependency Inference Rules

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add dependency inference section**

Append to SKILL.md:

```markdown
## Dependency Inference Rules

Dependencies are expressed using short descriptive labels of prerequisite sub-tasks. A sub-task with no dependencies is marked "—".

**Inference rules — apply these patterns when analyzing sub-tasks:**

| Pattern | Rule |
|---------|------|
| "Implement X" / "Build X" / "Write X" | Depends on "Design X" or "Define X" if one exists in the same feature |
| "Write tests for X" | Depends on "Implement X" |
| "Deploy X" / "Ship X" / "Release X" | Depends on all implementation and test sub-tasks for X |
| "Fix X" | Stands alone — bug fixes are typically independent entry points |
| No obvious pattern | Default to no dependency; user adds during review |

**Dependency scope:**
- **Intra-task:** sub-tasks within the same parent feature (most common)
- **Cross-task:** sub-tasks across different features (e.g., "Build dashboard API" depends on "Implement JWT middleware" because both touch the auth layer)

**Circular dependencies:** If a cycle is detected (A depends on B, B depends on A), flag it immediately: "I detected a circular dependency: A ↔ B. Please break this cycle."

**Labels:** Each sub-task label must be 3-6 words, descriptive enough to be unique across the entire daily list. Use abbreviated forms in the "Depends On" column (e.g., "Define auth reqs" instead of "Define auth requirements").
```

- [ ] **Step 2: Verify the appended content**

```bash
grep -c "Dependency Inference Rules" ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 4: Write Interactive Walkthrough Flow

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add the interactive walkthrough section with flowchart**

Append to SKILL.md:

```markdown
## Interactive Walkthrough

Process tasks one at a time. For each feature-level task, follow this flow:

```dot
digraph walkthrough {
    rankdir=TB;

    "Pick next unprocessed feature task" [shape=box];
    "Decompose into 2-5 sub-tasks\nwith short descriptive labels" [shape=box];
    "Classify each sub-task\n(👤 Human or 🤖 AI)" [shape=box];
    "Infer dependencies\n(intra-task + cross-task)" [shape=box];
    "Present mini-table\nfor this task" [shape=box];
    "User confirms?" [shape=diamond];
    "User disputes category?" [shape=diamond];
    "Present 3 structured options:\n👤 Human / 🤖 AI / Keep as is" [shape=box];
    "Apply correction\n+ re-present table" [shape=box];
    "User disputes label\nor dependency?" [shape=diamond];
    "Accept free-text correction\n+ re-present table" [shape=box];
    "More tasks?" [shape=diamond];
    "Cross-task dependency review\n(merged table)" [shape=box];
    "Render final report\n(3 sections)" [shape=box style=filled fillcolor=lightgreen];

    "Pick next unprocessed feature task" -> "Decompose into 2-5 sub-tasks\nwith short descriptive labels";
    "Decompose into 2-5 sub-tasks\nwith short descriptive labels" -> "Classify each sub-task\n(👤 Human or 🤖 AI)";
    "Classify each sub-task\n(👤 Human or 🤖 AI)" -> "Infer dependencies\n(intra-task + cross-task)";
    "Infer dependencies\n(intra-task + cross-task)" -> "Present mini-table\nfor this task";
    "Present mini-table\nfor this task" -> "User confirms?";
    "User confirms?" -> "More tasks?" [label="yes"];
    "User confirms?" -> "User disputes category?" [label="no"];
    "User disputes category?" -> "Present 3 structured options:\n👤 Human / 🤖 AI / Keep as is" [label="yes"];
    "User disputes category?" -> "User disputes label\nor dependency?" [label="no"];
    "Present 3 structured options:\n👤 Human / 🤖 AI / Keep as is" -> "Apply correction\n+ re-present table";
    "Apply correction\n+ re-present table" -> "Present mini-table\nfor this task";
    "User disputes label\nor dependency?" -> "Accept free-text correction\n+ re-present table" [label="yes"];
    "Accept free-text correction\n+ re-present table" -> "Present mini-table\nfor this task";
    "User disputes label\nor dependency?" -> "Present mini-table\nfor this task" [label="no, re-prompt"];
    "More tasks?" -> "Pick next unprocessed feature task" [label="yes"];
    "More tasks?" -> "Cross-task dependency review\n(merged table)" [label="no"];
    "Cross-task dependency review\n(merged table)" -> "Render final report\n(3 sections)";
}
```
```

- [ ] **Step 2: Add the per-task presentation template**

Append to SKILL.md:

```markdown
### Per-Task Presentation

For each feature task, present a mini-table using unicode box-drawing characters:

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

### Handling Feedback

**Category dispute — always present structured options:**
```
Which category should "Define auth requirements" be?
  1. 👤 Human-Required
  2. 🤖 AI-Executable
  3. Keep as is
```

**Label or dependency dispute — accept free-text:**
User says "JWT middleware should depend on Define auth reqs AND Design API schema" → update the dependency column.

After any correction, re-present the full mini-table for that task and re-confirm.
```

- [ ] **Step 3: Verify the appended content**

```bash
grep -c "Interactive Walkthrough" ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 5: Write Output Report Templates

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add the output report section with all three sections**

Append to SKILL.md:

```markdown
## Output Report

After all tasks are confirmed and cross-task dependencies reviewed, render three sections:

### Section 1: Full Task Table

A single table grouping every sub-task by parent feature:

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

A topological diagram using short descriptive labels. **Design rules (MUST follow):**
- 👤 marks Human-Required nodes, 🤖 marks AI-Executable nodes
- Vertical edges (`│`) show dependencies — child depends on parent
- Independent branches are visually separated with horizontal spacing
- Terminal nodes (no dependents) end with ✅
- Any two 🤖 nodes with no path between them can run concurrently — this is visually obvious
- Labels must fit in the diagram; truncate if needed but keep them distinguishable
- Use consistent column spacing so the diagram aligns in a terminal

```
                    👤 Define auth reqs          🤖 Fix pymt validation       👤 Design dashboard
                           │                            │                          │
                    🤖 Implement JWT               🤖 Add pymt logging      🤖 Implement dashboard API
                           │                            │                          │
                    🤖 Write auth tests                ✅                    🤖 Build dashboard frontend
                           │                                                       │
                           ✅                                                       ✅
```

**Construction algorithm:**
1. Topological sort all sub-tasks
2. Place root nodes (no dependencies) in the top row, evenly spaced
3. For each subsequent row, place nodes whose dependencies are all in prior rows
4. Draw vertical edges from each node to its dependents
5. Terminate leaf nodes with ✅
6. If the graph is too wide, stack branches vertically with horizontal separators

### Section 3: Execution Plan

Prioritized, human-first ordering with three parts:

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

**Construction rules:**
- **Your focus:** List all 👤 Human tasks sorted by how many 🤖 AI tasks they unblock (descending). If a human task unblocks 0 tasks, list it last with "— standalone."
- **Dispatch waves:** Group AI tasks by the wave in which they become unblocked. Wave 1 = no human prerequisites. Wave 2 = blocked by Wave 1 human tasks. Each wave lists which agents can run and what they should do.
- **Critical path:** Find the longest path through the graph (by node count, since we don't estimate durations precisely). A rough time estimate is helpful but optional — use "~N steps" if time is unclear.
```

- [ ] **Step 2: Verify the appended content**

```bash
grep -c "Output Report" ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 6: Write Cross-Task Review and Error Handling

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add cross-task dependency review section**

Append to SKILL.md:

```markdown
## Cross-Task Dependency Review

After all feature tasks are processed individually, present the merged Full Task Table (Section 1) and ask:

> "Here's the merged view of all sub-tasks and their dependencies. Any cross-task dependencies I missed?"

This catches dependencies the inference rules can't detect:
- "Dashboard API depends on JWT middleware" (both touch the API layer)
- "Add payment error logging depends on Implement JWT" (logging needs auth context)

Accept free-text additions. After any changes, re-render the affected sections and re-confirm.

Once confirmed, proceed to render the full output report (Sections 1, 2, 3).
```

- [ ] **Step 2: Add error handling section**

Append to SKILL.md:

```markdown
## Error Handling

| Situation | Response |
|-----------|----------|
| Empty input (no tasks provided) | "I don't see any tasks. Paste your daily list and I'll break it down." |
| More than 8 feature-level items | "This is a large list. The dependency graph may be dense — consider splitting into two sessions. Want to proceed anyway?" |
| Unclear task description | Ask a clarifying question: "By 'fix payments,' do you mean the validation bug from yesterday or the new gateway integration?" |
| Circular dependency detected | "I detected a circular dependency: [A] ↔ [B]. Please break this cycle." — pause and let user resolve before continuing |
| User provides no feedback when asked | Re-prompt once: "Does this breakdown look correct? (yes/no/which sub-tasks need changes?)" |
```

- [ ] **Step 3: Verify the appended content**

```bash
grep -c "Cross-Task Dependency Review" ~/.claude/skills/daily-task-analyzer/SKILL.md
```

---

### Task 7: Write Scope Boundaries and Complete Skill

**Files:**
- Modify: `~/.claude/skills/daily-task-analyzer/SKILL.md`

- [ ] **Step 1: Add scope boundaries section**

Append to SKILL.md:

```markdown
## Scope Boundaries

**This skill does NOT:**
- Execute any of the AI tasks — it is a planning/reporting tool only
- Estimate precise task durations
- Track task completion status across sessions
- Integrate with project management tools (Jira, Linear, etc.)

**This skill DOES:**
- Decompose feature-level tasks into actionable sub-tasks (2-5 per feature)
- Classify each sub-task as 👤 Human-Required or 🤖 AI-Executable
- Infer dependencies using pattern-based rules
- Walk through each task interactively, accepting corrections
- Build and render a dependency graph with ASCII art
- Identify parallelization opportunities via the topology
- Produce a prioritized execution plan with dispatch waves
```

- [ ] **Step 2: Add common mistakes section**

Append to SKILL.md:

```markdown
## Common Mistakes

**❌ Skipping the interactive walkthrough** — rendering the final report without confirming each task's breakdown. The skill MUST confirm each task before proceeding.

**❌ Using abstract IDs in the graph** — "A1 → A2 → A3" is unreadable without cross-referencing. Always use short descriptive labels.

**❌ Creating a third "parallel" category** — parallelization is a graph property, not a task property. Two categories only. The graph shows what's parallel.

**❌ Over-inferring dependencies** — if there's no clear pattern, default to no dependency. Let the user add it during review.

**❌ Not asking about cross-task dependencies** — the final review question is mandatory. Intra-task inference is reliable; cross-task is not.

**❌ Rendering the graph before confirming all tasks** — the graph is the final output, not an intermediate step.
```

- [ ] **Step 3: Verify the complete SKILL.md**

Read back the full file to verify all sections are present and consistent:

```bash
wc -w ~/.claude/skills/daily-task-analyzer/SKILL.md
```

Expected: approximately 800-1000 words (a technique skill with no heavy reference).

- [ ] **Step 4: Verify the complete SKILL.md has all sections**

```bash
grep -c "^## " ~/.claude/skills/daily-task-analyzer/SKILL.md
```
Expected: 10+ sections (Overview, Input Format, Classification Rules, Dependency Inference Rules, Interactive Walkthrough, Output Report, Cross-Task Dependency Review, Error Handling, Scope Boundaries, Common Mistakes)

---
name: create-prd
description: Use when the user wants to create a Product Requirements Document (PRD) for a new feature or project. Guides through interactive brainstorming with multiple-choice questions and produces a structured PRD file.
---

# Create PRD

Guides the user through creating a PRD via interactive brainstorming. All sections are optional — skip what isn't needed.

## Workflow

### 1. Gather Feature Name

Ask the user for the feature/project name. This determines the output file: `docs/prd/<feature-name>.md`.

### 2. Brainstorming (Interactive Phase)

Use the `question` tool for each phase. All questions support **multiple selections** and include a **custom option** so the user can propose their own answer.

**Phase 1 — Discovery (optional)**

| Question | Options |
|---|---|
| Who is the primary user? | A) Logged-in users only B) All visitors C) Admin users D) Internal team E) Custom |
| What problem does this solve? | A) Performance bottleneck B) Missing functionality C) UX improvement D) Compliance/requirements E) Custom |
| What's the core value? | A) Revenue impact B) User retention C) Developer productivity D) Cost reduction E) Custom |

**Phase 2 — Technical Context (optional)**

| Question | Options |
|---|---|
| What's the tech stack? | A) Python (Selenium, Flask, etc.) B) JavaScript/TypeScript (Node, React, etc.) C) Custom |
| Any architecture constraints? | A) Must follow existing patterns B) Greenfield — no constraints C) Custom |
| Key dependencies? | A) External APIs B) Database changes C) Third-party libraries D) None E) Custom |

**Phase 3 — Requirements (optional)**

| Question | Options |
|---|---|
| What edge cases should we handle? | A) Network/timeout errors B) Invalid user input C) Empty states D) Permission/auth failures E) All of the above F) Custom |
| What's explicitly out of scope? | A) Future integrations B) Advanced analytics C) Mobile support D) Custom |

For user stories: ask how many, then loop to collect each one in the format "As a [user], I want [action] so that [value]". For each story, ask for acceptance criteria and technical sub-tasks.

**Phase 4 — Implementation (optional)**

| Question | Options |
|---|---|
| How should we phase the work? | A) Setup → Core → Integration (sequential) B) Parallel tracks C) MVP first, iterate D) Custom |
| Testing approach? | A) Unit tests only B) Unit + integration C) End-to-end D) Manual testing E) Custom |

### 3. Assemble PRD

Use the PRD template structure (see below). Fill in each section from the brainstorming answers. Sections with no answers are omitted or marked as TBD.

### 4. Optional: Review Walkthrough

After generating the draft, ask: "Would you like to walk through each section before saving?" If yes, iterate through each section and allow edits.

### 5. Optional: Check for Existing PRD

Before creating, ask: "A PRD already exists for [feature]. Update it or create new?" if `docs/prd/<feature-name>.md` exists.

### 6. Save

Write the PRD to `docs/prd/<feature-name>.md`. Create `docs/prd/` if it doesn't exist.

## PRD Template

```markdown
# Product Requirements Document (PRD): [Feature/Project Name]

**Last Updated:** YYYY-MM-DD
**Version:** v1.0

## 1. Executive Summary & Objective
* **Goal:** [What we're building and why]
* **Core Value:** [User problem or technical bottleneck]

## 2. Technical Context & Constraints
* **Tech Stack:** [e.g., Python 3.12, FastAPI, PostgreSQL]
* **Architecture Rules:** [e.g., "Must follow MVC pattern"]
* **Dependencies:** [e.g., Package versions, existing database schemas]

## 3. User Stories & Functional Requirements
* **Story 1:** As a [User], I want to [Action], so that [Value/Result].
  * *Acceptance Criteria:* [pass/fail conditions]
  * *Technical Sub-tasks:* [files to modify, endpoints to create]

## 4. Edge Cases & Error Handling
* [What could go wrong]
* [How the system should respond]

## 5. Non-Goals & Out of Scope
* [What we're NOT building]

## 6. Implementation Steps / Plan
* **Phase 1: Setup:** [What needs to be initialized]
* **Phase 2: Core Logic:** [Primary algorithms or views]
* **Phase 3: Integration & Tests:** [Testing strategies or API connections]
```

## Task Delegation Rules

When generating the Implementation Steps / Plan, ensure each task is:

1. **Independent** — no hidden dependencies on other tasks
2. **Clearly scoped** — list exact files to modify and what changes to make
3. **Testable** — each task has concrete acceptance criteria
4. **Parallelizable** — mark which tasks can run concurrently vs. sequentially

Format each task as:

```
### Task: [Short description]
- **Files:** [list of files to create/modify]
- **What to do:** [specific changes]
- **Acceptance criteria:** [pass/fail conditions]
- **Depends on:** [other tasks, or "none"]
```

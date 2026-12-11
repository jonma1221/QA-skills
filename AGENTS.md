# Learning Capture

When the user explicitly accepts a fix or new feature (e.g., says "looks good", "LGTM", "that works", "approved", or similar), **before moving on**, append a structured learning entry to a `learnings.md` file in the current project's root directory.

Each entry follows this format (include optional sections as applicable):

```
## YYYY-MM-DD: <brief title>

### Context
What was the problem or feature request?

### Action Taken
What code changes were made? Which files were modified?

### Key Learnings
- What did you learn about the codebase, domain, or tools?
- Why did the fix work? Any gotchas or quirks?
- Architecture decisions and their rationale.

### Before (if bug fix)
How the code worked before the fix — the incorrect behavior, error, or output. Include a small snippet of the stack trace when applicable.

### After (if bug fix)
How the code works after the fix — the corrected behavior or output.

### Example (if applicable)
A concrete illustration of the learning (code snippet, CLI output, diff, etc.).

### Tags
`<tag1>` `<tag2>`
```

Use tags like `bug`, `feature`, `selenium`, `scraper`, `pom`, etc. to make entries searchable. If `learnings.md` doesn't exist, create it.

Example bug-fix entry:

```
## 2026-07-07: Fixed stale element reference in deal-scraper

### Context
Deal scraper was crashing with `StaleElementReferenceException` after page navigation.

### Action Taken
Added explicit WebDriverWait before interacting with deal elements in `slickdeals/deal-scraper.py:45`.

### Key Learnings
- `StaleElementReferenceException` occurs when the DOM is refreshed between element lookup and interaction.
- Using `WebDriverWait` with `element_to_be_clickable` re-queries the element fresh each time.

### Before
```
StaleElementReferenceException: stale element reference: element is not attached to the page document
```

```python
elements = driver.find_elements(By.CLASS_NAME, "deal")
for el in elements:
    el.click()  # raises above exception if DOM refreshes
```

### After
```python
wait = WebDriverWait(driver, 10)
elements = driver.find_elements(By.CLASS_NAME, "deal")
for el in elements:
    wait.until(EC.element_to_be_clickable(el)).click()
```

### Tags
`bug` `selenium` `stale-element`
```

## Follow-up Q&A

If the user asks follow-up questions about an approach or technology related to the work (e.g., "why did you use Selenium over Playwright?"), capture both the question and your answer as additional context — either appended under the existing entry's **Key Learnings** or as a separate entry if it's a distinct topic.

## PRD Template

When creating or updating a PRD, place it in `docs/prd/<feature-name>.md` and follow this structure:

# Product Requirements Document (PRD): [Feature/Project Name]

**Last Updated:** YYYY-MM-DD
**Version:** v1.0

## 1. Executive Summary & Objective
* **Goal:** A concise 1-2 sentence description of what we are building and why.
* **Core Value:** What user problem or technical bottleneck does this solve?

## 2. Technical Context & Constraints
* **Tech Stack:** [e.g., Python 3.12, FastAPI, PostgreSQL]
* **Architecture Rules:** [e.g., "Must follow MVC pattern," "No external APIs for core logic"]
* **Dependencies:** [e.g., Package versions, existing database schemas]

## 3. User Stories & Functional Requirements
Define clear, actionable stories for the AI to execute.
* **Story 1:** As a [User], I want to [Action], so that [Value/Result].
  * *Acceptance Criteria:* [List specific pass/fail conditions]
  * *Technical Sub-tasks:* [Specific files to modify, endpoints to create]

## 4. Edge Cases & Error Handling
* What could go wrong? (e.g., network timeout, invalid user input, empty states).
* How should the system respond to these failures?

## 5. Non-Goals & Out of Scope
* Explicitly list what the AI should *not* build to prevent scope creep.

## 6. Implementation Steps / Plan
* **Phase 1: Setup:** [What needs to be initialized]
* **Phase 2: Core Logic:** [The primary algorithms or views]
* **Phase 3: Integration & Tests:** [Testing strategies or API connections]

**Audience:** Write for engineers and stakeholders. Avoid jargon without definition.
**Review:** PRDs must be reviewed by at least one other person before implementation begins.
**Linking:** Reference the PRD in the related PR description when implementing the feature.

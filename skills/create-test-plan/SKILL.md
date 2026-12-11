---
name: create-test-plan
description: Use when the user wants to create, draft, review, or improve a software test plan (QA, feature, mobile, web, API). Runs an interactive intake, splits requirements into functional and non-functional, derives scenarios with equivalence partitioning, boundary value analysis, and decision tables, builds a requirements traceability matrix, generates requirement-mapped test cases, then drafts scope/strategy/environment/entry-exit/risks. Also use for requirements analysis of a PRD or spec.
---

# Create Test Plan

Interactive workflow for producing a test plan. A test plan defines *what* is tested, *how*, *where*, *when*, and the pass/fail bar. It does **not** contain detailed test cases — those live in the case suite and are linked from Deliverables. Scenarios produced during requirements analysis are one-line conditions + expected outcomes, not steps.

## Quick start

Trigger the skill by naming the artifact, the feature, and the source material:

```text
Create a test plan for <feature>. Use the PRD at docs/prd/<feature>.md and the
acceptance criteria in <ticket>. Split functional and non-functional requirements,
build the scenario table with EP/BVA/decision-table scenarios, then generate the high-level
test case matrix and detailed requirement-mapped cases.
```

Shorter prompts that also route here:

- `Write a test plan for the coupon redemption feature.`
- `Review this PRD and produce a requirements traceability matrix plus test case matrix.`
- `Do a requirements analysis of this spec: functional vs non-functional, with EP, BVA, and decision-table scenarios.`

The intake will fill any gaps — if a requirement is not stated in the supplied source, expect questions rather than invented details.

## Before you start

1. Read `preferences.md` in this skill directory (next to this file). Apply saved defaults, but let the current project override them.
2. Look for context first: an existing test plan, `docs/prd/`, feature docs, README. Seed answers from what you find instead of re-asking.
3. Never record credentials, tokens, account IDs, or other secrets in the plan or in `preferences.md`.

## Phase 1 — Intake

Use the `question` tool. Ask in rounds of at most ~5 questions, with multiple selections where useful and always a custom option. Adapt the next round to the answers; do not dump every question at once.

**Round 1 — Product context**
- Feature name and one-line objective
- Actors (guest / signed-in / member / admin) and what each can do
- Platforms (Android / iOS / web / API) and supported OS range
- Environment, build/version, devices

**Round 2 — Boundaries**
- What is in scope
- What is explicitly out of scope, and why
- Test data and preconditions (accounts, roles, locations, seeded records)
- External dependencies and feature flags / experiments

**Round 3 — Requirements sources**
- Which requirements exist and where: PRD, tickets, acceptance criteria, API contract, prior behavior
- Which requirements are ambiguous, missing, or contradictory
- Explicit limits and thresholds (amounts, counts, timing, retention) — never invent these

**Round 4 — Strategy**
- Test types: smoke, functional, negative, boundary, regression, exploratory
- Priority scheme and what constitutes exit
- Automation vs manual split
- Non-functional testing (security, accessibility, performance): in or out?

**Round 5 — Delivery**
- Entry and exit criteria
- Risks and assumptions
- Deliverables (case suite link, results, bug reports, RTM)
- Output format and location — ask every run unless `preferences.md` says otherwise

## Phase 2 — Requirements analysis

Read `references/requirements-analysis.md` before this phase. Applies to any feature, even a small one; scale the depth to the size of the change.

1. **Extract** every requirement from the sources as `<actor/trigger> + <condition> + <observable result>`. Each requirement must rest on factual evidence — acceptance criteria, test plan objectives, design documents, API contracts, ticket text, or a direct answer from the user — and must cite where it came from. Do not infer intent, fill gaps with what "usually" happens, or write a requirement the source does not state: stop and ask the user. Missing detail becomes an Open Question, not a requirement.
2. **Classify** each one into the two tables from `references/requirements-analysis.md` §1 (`| ID | Requirement | Priority |`):
   - **§1.1 Identifying Functional Requirements (`FR-01`…)** — what the system does: actions, state changes, rules, permissions, error handling.
   - **§1.2 Identifying Non-Functional Requirements (`NFR-01`…)** — how well it behaves: performance, scalability, reliability, security/privacy, accessibility, compatibility, localization, usability, observability.
   - Split assertions that can fail independently; keep combinations that form one business rule together for the decision table.
3. **Make it testable.** Rewrite vague statements into measurable ones (`fast` → `p95 < 2s at 100 concurrent users on 4G`). If it cannot be measured, mark it `not testable — needs owner input` and ask. Do not invent thresholds.
4. **Design scenarios per requirement** using the technique that fits, and record each one in the scenario table:
   - **Equivalence Partitioning** — every input/actor/state domain; at least one valid and one invalid class each.
   - **Boundary Value Analysis** — ordered, numeric, date/time, count, and length inputs; both sides of each boundary, including timezone/clock ownership.
   - **Decision Table** — requirements whose outcome depends on 2+ conditions; one scenario per collapsed rule column, plus impossible combinations as negatives.
   - Free-form or exploratory behavior: note it as exploratory instead of forcing a technique.
   - **Write one sentence, high level, no steps.** A scenario names the behavior or condition under test; do not include steps, data-entry scripts, or expected-result scripts. Use *condition → expected outcome* only when the outcome is not obvious from the requirement.
   - **Scope narrowly.** A scenario must cover one behavior, not a whole feature area. Broad scenarios collide with adjacent work and cause duplicated test cases.
   - Output the table with these columns only:

     ```
     | ID | Req | Scenario |
     |----|-----|----------|
     | SC-01 | FR-01 | Eligible total (100–500) → coupon issued |
     ```

     Badly scoped: `Check user authentication functionality` — unclear whether it means login, registration, or password reset, so it overlaps all three. Better: `Verify user login functionality`, `Verify user registration functionality`, `Verify password reset functionality` (one scenario each).
5. **Audit coverage** before drafting: every FR/NFR has at least one scenario, every input has valid + invalid classes, every boundary has both sides, every decision-table column is covered, and every NFR names its measurement method. Anything uncovered goes to Open Questions, not silently dropped.

Present the classified requirements and the scenario table for confirmation before drafting the plan. Ask rather than assuming a requirement's intent. The Requirements Traceability Matrix is **not** built here — it is produced in Phase 6 once real test cases exist.

## Phase 3 — Coverage checklist

Probe for these when the feature touches them. Ask, do not assume; record "N/A" when irrelevant.

- **Auth:** signed-out action prompts sign-in; post-sign-in return to the same context; session expiry; account-switch isolation
- **Idempotency:** double/rapid tap, duplicate submission, retry after failure
- **Time:** before / on / after a date boundary; which clock owns it (device vs server/store timezone); cached stale data
- **Failure:** offline, slow network, 4xx/5xx, partial load, retry, error messaging
- **Empty states:** no items in a list, no results, fresh account
- **Data variation:** store / location / role / plan / item-type differences
- **Persistence and sync:** app restart, second device, cross-account leakage
- **Accessibility / localization:** only if declared in scope

Treat each hit as a candidate requirement: classify it, then design its scenarios. If it is a non-functional concern the user put out of scope, record it under Out of Scope instead of testing it.

## Phase 4 — Consistency audit

Run this silently, then present findings as suggestions before saving.

- Feature line, objective, and scope agree with each other (e.g. no checkout in scope if redemption is out)
- Every scope item maps to an FR or NFR, and every FR/NFR has an observable pass/fail expectation
- NFR statements are measurable and state the measurement condition
- Out of Scope covers exclusions implied elsewhere (min OS, search, unclip, non-functional)
- Test data covers every category, store, and type named in scope
- Undefined terms and inconsistent priority labels (e.g. `PO` vs `P0`)
- Typos that change meaning
- Actor names used consistently (signed-in vs users vs members)
- Requirements with no scenarios are visible as open questions
- Every requirement has at least one test case and no case is an orphan (once cases exist)

## Phase 5 — Draft

Use `references/test-plan-template.md`. Keep scenario/area headers only — no steps, data tables, or expected-result scripts. Include the scenario table from Phase 2 (or link it when it is large), and link the case suite under Deliverables.

## Phase 6 — Test cases

Read `references/test-cases.md` and use `references/test-case-template.md` for the layout. Run this after the scenario table is confirmed. Ask whether to generate cases now or link an existing suite; if one exists, map its cases to the requirements instead of duplicating.

- Derive cases from the scenario table: one per scenario by default, split when a scenario has distinct paths, never merging scenarios from different requirements.
- Give every case a `<PREFIX>-<nn>` ID (`CP-01` for Jira project key `CP`; `TC-01` when no Jira project exists) plus `Requirement` and `Scenario` columns — no orphan cases, no requirement without a case.
- Produce the **high-level test case matrix** first (TC ID, Title, Req ID, Type, Priority, Automation; titles only) and confirm it, then expand into detailed cases that reuse the same IDs.
- Include the detail the plan omits: preconditions, test data, ordered steps, one checkable expected result, type (manual/automated), priority.
- Non-functional cases state measurement method and threshold.
- Write cases to a separate file (location per `preferences.md`).
- **Then build the Requirements Traceability Matrix** from the finished cases, mapping each requirement to its test cases and execution status:

  ```text
  ## Requirements Traceability
  | Req ID | Requirement              | Test Cases             | Status  |
  |--------|--------------------------|------------------------|---------|
  | FR-01  | User registration        | TC-01 through TC-04    | Passed  |
  | FR-02  | Confirmation email       | TC-06, TC-07, TC-08    | Failed  |
  | FR-03  | Duplicate email rejection| TC-05                  | Not Run |
  ```

  Every requirement appears exactly once; `Test Cases` lists all cases bound to it (ranges allowed); `Status` is `Passed`, `Failed`, `Not Run`, or `Blocked` (default `Not Run` before execution). Link both the case suite and the RTM in the plan's Deliverables.
- Do not invent scenarios or thresholds while writing cases; if a gap appears, fix the scenario table first.

## Phase 7 — Review

Ask whether to walk through the plan section by section. Apply edits and re-run the consistency audit if scope or requirements change. If a requirement changes, update its scenarios and cases together.

## Phase 8 — Save

Ask for format and location each run unless `preferences.md` specifies a default. Preserve the user's file type and formatting conventions. Create parent directories if missing.

## Phase 9 — Learn

Only after the user accepts the plan, append observed patterns to `preferences.md`:

- Output format/location and detail level
- NFR default (in or out)
- Whether they want the RTM inline or linked
- Whether they want cases generated locally or mapped to an existing suite
- Case format/columns they expect
- Techniques they always want (EP / BVA / decision table) and ones they skip
- Priority scheme and exit bar
- Sections they always want or always drop
- Recurring gaps they care about
- Suggestions they rejected

Skip learning if the plan is rejected or still in flux. Keep entries dated and short.

## Rules

- Ask instead of assuming; flag issues instead of silently changing scope.
- Requirements are evidence-based only: every FR/NFR traces to acceptance criteria, the plan objective, a design doc, a contract, or a user answer. If the source is silent or ambiguous, ask — never invent, infer, or "fill in" a requirement.
- Test cases do not belong in the plan. Scenarios are one-liners; the case suite (separate file) expands them, and every case maps to a requirement.
- Every requirement must reach at least one case; every case must trace to a requirement. No orphans in either direction.
- Never invent requirement limits, thresholds, or legal constraints — ask.
- Do not test out-of-scope non-functional areas; list them explicitly as out of scope.
- Prefer explicit Out of Scope entries over implied exclusions.
- Respect the user's existing template and file format if one exists.

# Test Case Derivation

Test cases are a **separate artifact** from the plan. The plan holds requirements, the scenario table, and the Requirements Traceability Matrix; this file holds the executable detail. Every case must trace back to a requirement.

## 1. Derive

Work row by row through the scenario table (Phase 2, columns `ID / Req / Scenario`):

- One case per scenario is the default: take the scenario's behavior/condition and its expected outcome from the requirement, then add the mechanics.
- If a scenario needs several distinct paths to be proven (e.g. succeeds on iOS and fails on web), split it into cases — one per path — each pointing at the same scenario.
- If one user journey exercises several scenarios of the same requirement without ambiguity, one case may reference several scenario IDs; do not merge scenarios from different requirements, because a failure must identify exactly one requirement.
- Do not invent scenarios. If you find a gap while writing cases, add the scenario to the scenario table first, then the case.
- Requirements marked `not testable — needs owner input` get a placeholder case under Blocked, not a fabricated one.

## 2. High-level test case matrix (required output)

Title-level summary of the whole suite — no steps, no data. Produce this first, confirm it, then expand rows into detailed cases with §3. It goes in the plan (or the suite cover) as the at-a-glance view.

```text
## Test Cases

| TC ID  | Title                           | Req ID | Type | Priority | Automation |
|--------|---------------------------------|--------|------|----------|------------|
| TC-01  | Register with valid data        | FR-01  | E2E  | High     | Yes        |
| TC-02  | Register with missing email     | FR-01  | E2E  | High     | Yes        |
| TC-03  | Register with invalid email     | FR-01  | E2E  | High     | Yes        |
| TC-04  | Register with weak password     | FR-01  | E2E  | Medium   | Yes        |
| TC-05  | Register with duplicate email   | FR-03  | API  | High     | Yes        |
| TC-06  | Email confirmation received     | FR-02  | Int  | High     | Yes        |
| TC-07  | Click confirmation link         | FR-02  | E2E  | High     | Yes        |
| TC-08  | Expired confirmation link       | FR-02  | E2E  | Medium   | Yes        |
```

Rules:

- One row per case. Do not group behaviors into a single title.
- `Title` is the behavior under test, not a step ("Register with invalid email", not "Enter email and submit").
- `Req ID` is mandatory and must exist in the requirements table. A requirement appears on as many rows as it has cases.
- `Type` is the test layer: `E2E`, `API`, `Int` (integration), `UI`, `Unit`, `Perf`, `Sec`.
- `Priority` follows the plan's scheme; if the plan uses P0/P1/P2, map High/Medium/Low consistently or switch the column to P0/P1/P2.
- `Automation` is `Yes`, `No`, or `Partial` — this feeds the plan's Automated/Manual split.
- IDs are chosen once and reused verbatim in the detailed cases. Use `<PREFIX>-<nn>`, where `<PREFIX>` is the abbreviated Jira project key when the work is tracked in Jira (e.g. Coupons project key `CP` → `CP-01`, `CP-02`). When no Jira project exists, default the prefix to `TC` (`TC-01`, `TC-02`). Number sequentially within the suite; requirement and scenario mapping lives in the `Req ID` and `Scenario` columns, not in the ID. Do not mix schemes within one suite.

## 3. Detailed case template

Use `test-case-template.md` — it has a table layout for spreadsheets/test tools and a block layout for Markdown/tickets, with the field rules. Field set:

```
TC ID | Requirement | Scenario | Title | Type | Priority | Preconditions | Test data | Steps | Expected result
```

Example row:

```
| TC-01 | FR-01 | FR-01-EP2 | Eligible total earns coupon | Manual | P0 | Signed in, empty cart | total 100.00, valid coupon | 1. Add items to total 100.00 2. Apply coupon 3. Open checkout | Coupon applied; total reduced |
```

Rules:

- Use the same `TC ID` as the high-level matrix so the two views reconcile.
- Every row has a non-empty `Requirement` and `Scenario`. A case without a requirement is an orphan — delete it or attach it to the requirement it actually proves.
- Steps are concrete and ordered; expected result is single and checkable. No "verify it works".
- Put shared setup in Preconditions rather than repeating steps.
- Non-functional cases state the measurement method (tool, load profile, duration) and the threshold in the expected result.
- Never put credentials in test data; reference the credentials source.

## 4. Requirements Traceability Matrix (RTM) — required output

Build this **after** the cases exist. It proves that every requirement is covered by test case(s) and shows their execution state.

```text
## Requirements Traceability
| Req ID | Requirement              | Test Cases             | Status  |
|--------|--------------------------|------------------------|---------|
| FR-01  | User registration        | TC-01 through TC-04    | Passed  |
| FR-02  | Confirmation email       | TC-06, TC-07, TC-08    | Failed  |
| FR-03  | Duplicate email rejection| TC-05                  | Not Run |
| FR-04  | Password strength rules  | TC-09 through TC-12    | Passed  |
| FR-05  | Post-registration login  | TC-13, TC-14           | Passed  |
```

Rules:

- One row per requirement, using the same `Req ID` and requirement text as the plan.
- `Test Cases` lists every case bound to that requirement; ranges are allowed when contiguous (`TC-01 through TC-04`).
- `Status` is `Passed`, `Failed`, `Not Run`, or `Blocked`; use `Not Run` before execution starts. When a requirement has mixed results, show `Failed` (or `Blocked`) and list the failing IDs in the results link.
- A requirement with no cases must not be silently omitted — add the row and mark it `Blocked` with the reason.

Check before handing over:

- Every FR/NFR has at least one test case in its row.
- Every case maps to a requirement and a scenario that exist upstream.
- No orphan cases; no requirement row without cases.
- Every scenario in the scenario table is covered by at least one case, or explicitly deferred with a reason.
- The counts reconcile: `requirements → scenarios → cases` with no silent drops.

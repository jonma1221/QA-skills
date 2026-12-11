# Requirements Analysis & Scenario Design

Use this when the source material (PRD, ticket, acceptance criteria, interview answers) needs to become testable requirements and scenarios. Scenarios are **one high-level sentence each** naming the behavior or condition under test. They are narrowly scoped and contain no steps, data-entry scripts, or selectors — those belong in the case suite, not here.

## 1. Extract and classify

### 1.0 Evidence only — no assumptions

A requirement may only be written from a factual source:

- Acceptance criteria (ticket, story, PRD)
- Test plan objective and agreed scope
- Design documents, API contracts, schema/message specs
- Existing verified behavior described in docs
- A direct answer from the user

For every requirement, know which source it came from. If the source does not state the behavior — or states it ambiguously, contradicts another source, or omits a threshold — **stop and ask the user**. Do not infer intent from naming, convention, similar features, or what the system "probably" does. Record the gap under Open Questions with an owner; do not promote a guess into an FR/NFR.

Do not proceed past this step until the ambiguity is resolved or the requirement is explicitly marked TBD by the user. An explicit user assumption, once confirmed, is factual input — write it down as such; an assumption you invented is not.

Work through every source statement and write it as: `<actor/trigger> + <condition> + <observable result>`. Then place it in one of the two tables below. When in doubt, ask: does it describe *what the system does*, or *how well it does it*?

### 1.1 Identifying Functional Requirements

Functional requirements describe what the system **does**: actions, state changes, business rules, permissions, and error handling. They have a specific, observable pass/fail result.

Base template:

```
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | <actor + condition + observable result> | P0 |
| FR-02 | <...> | P1 |
```

Example:

```
| ID | Requirement | Priority |
|----|-------------|----------|
| FR-01 | Signed-in user can redeem one coupon per order | P0 |
| FR-02 | Applied coupon is removed when the order total drops below minimum spend | P1 |
```

Look for functional requirements in: user actions, screen transitions, validation messages, data persistence, role/permission rules, integrations and their failure responses.

### 1.2 Identifying Non-Functional Requirements

Non-functional requirements describe **how well or under what constraints** the system behaves. They pass only when a threshold is measured under a stated condition, so each one must be measurable.

Base template:

```
| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-01 | <measurable behavior: threshold + measurement condition> | P0 |
| NFR-02 | <...> | P1 |
```

Example:

```
| ID | Requirement | Priority |
|----|-------------|----------|
| NFR-01 | Redemption responds in p95 < 2s at 100 concurrent users on 4G | P0 |
| NFR-02 | Coupon codes are never exposed in client logs or analytics payloads | P0 |
```

Sweep these categories so none are missed:

- **Performance** — latency, throughput, payload size, cold-start
- **Scalability** — concurrent users, data volume, peak load
- **Reliability** — retry, idempotency under failure, recovery, data integrity
- **Security & privacy** — authz/authn, tampering, injection, PII exposure, secrets
- **Accessibility** — contrast, labels, screen-reader order, touch target size
- **Compatibility** — OS versions, screen sizes, locales, browsers, offline
- **Localization** — timezone, currency, RTL, translated overflow
- **Usability** — error recoverability, tap count, empty-state clarity
- **Observability** — logs/metrics for the behavior, alert coverage
- **Maintainability/operability** — config without release, flag kill-switch

Rules:

- One requirement per assertion. Split "and"s that can fail independently (but keep them together when they are a single business rule — see decision tables).
- Vague NFRs are not testable. Rewrite before designing scenarios: "fast" → "p95 < 2s at 100 concurrent users on 4G". If it cannot be measured, mark `NFR-0X — not testable, needs owner input` and ask.
- Record contradictions between sources instead of picking one silently. Ask which wins.
- Keep a source reference for every requirement (acceptance criteria, design doc, contract, or user answer). If you cannot name the source, the requirement is not ready — ask.
- If the user supplies an assumption, record it in `Assumptions` and treat it as factual input. Never add an assumption of your own.
- Never invent thresholds, limits, or legal requirements. Ask or mark TBD.

## 2. Choose the technique per requirement

| Requirement shape | Technique |
|---|---|
| Input accepts a set of values / categories / roles / types | Equivalence Partitioning |
| Ordered, numeric, date, time, count, or length range | Boundary Value Analysis |
| Outcome depends on a combination of 2+ conditions | Decision Table |
| Free-form or exploratory | Note as exploratory in the plan; no technique matrix |

Most requirements use more than one. A range input gets EP *and* BVA. A rule with a ranged condition inside gets all three.

## 3. Equivalence Partitioning (EP)

1. List every input and every condition the requirement depends on.
2. For each, split the domain into classes that the system should treat the same way.
3. Keep at least one **valid** and one **invalid** class per input.
4. One scenario per class; name the class, not the data value.

```
Requirement: order total between 100 and 500 earns a coupon

total < 100      → invalid (no coupon)      FR-01-EP1
100 ≤ total ≤ 500 → valid (coupon)          FR-01-EP2
total > 500      → invalid (no coupon)      FR-01-EP3
total = null     → invalid (rejected)       FR-01-EP4
```

Also partition by actor, state, and data type when the requirement varies by them (guest vs member, new vs existing account, item type).

## 4. Boundary Value Analysis (BVA)

Apply only to ordered domains. Test each boundary from both sides.

- 3-value: `min-1, min, min+1, max-1, max, max+1`
- 2-value (when min/max are the only meaningful edges): `min, max` plus the invalid side of each
- Dates/times: before / exactly on / after the boundary; include the day/week/month/year rollover
- Collections: 0, 1, 2, max items
- Text: empty, 1 char, max, max+1
- Say which clock owns a time boundary (device, server, store timezone) and test the mismatch explicitly when it matters

```
Requirement: coupon expires at 23:59:59 store-local time
22:59:59 → valid     BVA1
23:59:59 → valid     BVA2
00:00:00 → expired   BVA3
device timezone ≠ store timezone → still uses store time   BVA4
```

## 5. Decision Table

Use when the outcome is a function of several conditions.

1. List conditions (rows) and actions/outcomes (columns).
2. Enumerate combinations. Collapse don't-care cells (mark `—`) and merge columns that produce the same actions.
3. One scenario per surviving rule column; invalid combinations become negative scenarios.
4. Check the table for gaps: every combination of conditions must map to exactly one action.

```
FR-07: apply coupon on checkout

| Condition            | R1  | R2  | R3  | R4  | R5  |
|----------------------|-----|-----|-----|-----|-----|
| signed in            | Y   | Y   | Y   | N   | Y   |
| coupon valid         | Y   | Y   | N   | —   | Y   |
| order ≥ min spend    | Y   | N   | —   | —   | Y   |
| coupon already used  | N   | —   | —   | —   | Y   |
| Action               |     |     |     |     |     |
| apply discount       | ✓   |     |     |     |     |
| show min-spend error |     | ✓   |     |     |     |
| show invalid coupon  |     |     | ✓   |     |     |
| prompt sign-in       |     |     |     | ✓   |     |
| reject as used       |     |     |     |     | ✓   |
```

## 6. Scenario table — required output

Produce one table; it feeds the case suite. Columns are fixed: `ID`, `Req`, `Scenario`.

Each `Scenario` is **one high-level sentence** naming the behavior or condition under test. Do not include steps, data-entry scripts, or expected-result scripts. Use *condition → expected outcome* only when the outcome is not obvious from the requirement.

Scope each scenario to a single behavior. A broad scenario overlaps adjacent behaviors and causes duplicated cases:

```
Badly scoped:  Check user authentication functionality
               (login? registration? password reset? — overlaps all of them)

Better scoped: Verify user login functionality
               Verify user registration functionality
               Verify password reset functionality
```

```
| ID | Req | Scenario |
|----|-----|----------|
| SC-01 | FR-01 | Eligible total (100–500) → coupon issued |
| SC-02 | FR-01 | Total 99.99 (just below min) → no coupon |
| SC-03 | FR-07 | Valid user, expired coupon → invalid-coupon error |
| SC-04 | NFR-02 | 4G profile, 100 users → p95 < 2s |
```

The **Requirements Traceability Matrix** is not produced here. It maps requirements to actual test cases and is built in Phase 6 once the cases exist.

## 7. Coverage audit before drafting

- Every FR and NFR has at least one scenario.
- Every input has a valid and invalid class.
- Every boundary has both sides.
- Every decision-table rule column has a scenario; no two rules share an outcome without a reason.
- Every NFR scenario names its measurement method and threshold.
- Requirements with no scenarios are listed under Open Questions, not silently dropped.

Once the scenario table is confirmed, derive the test cases with `test-cases.md`, then build the Requirements Traceability Matrix there.

# Test Case Template

Copy one of the two layouts below. Use the **table** when cases live in a spreadsheet or test-management tool; use the **block** form when they live in Markdown docs or a tracker. Both carry the same fields — do not drop `Requirement` or `Scenario`. Build the title-level summary in `test-cases.md` §2 first, then expand each row here using the same `TC ID`.

## Suite header

```text
Feature: <one line, matches the plan>
Requirement coverage: <FR-01…FR-0N, NFR-01…>
Environment: <dev / stage / prod-like> · Build: <version (build)>
Case suite: <file name or tracker link>
Last updated: <YYYY-MM-DD>
```

## Layout A — table (spreadsheet / test tool)

```text
| TC ID | Requirement | Scenario | Title | Type | Priority | Preconditions | Test data | Steps | Expected result |
|-------|-------------|----------|-------|------|----------|---------------|-----------|-------|-----------------|
| TC-01 | FR-01 | FR-01-EP2 | Eligible total earns coupon | Manual | P0 | Signed in; empty cart; coupon service up | total 100.00; coupon SAVE10 | 1. Add items to total 100.00<br>2. Apply SAVE10<br>3. Open checkout | Coupon applied; total shows 90.00 |
| TC-02 | FR-01 | FR-01-BVA1 | Total just below minimum earns no coupon | Manual | P0 | Signed in; empty cart | total 99.99; coupon SAVE10 | 1. Add items to total 99.99<br>2. Apply SAVE10 | Coupon rejected; min-spend message shown; total unchanged |
| TC-03 | NFR-01 | NFR-01-EP1 | Redemption latency under load | Automated | P0 | Load generator; 4G network profile | 100 concurrent users, 10 min | 1. Run redemption journey at 100 VUs<br>2. Capture p95 | p95 < 2s for the full run; error rate < 1% |
```

## Layout B — block (Markdown / ticket)

```text
### TC-01 — Eligible total earns coupon

- **Requirement:** FR-01
- **Scenario:** FR-01-EP2
- **Type:** Manual | Automated
- **Priority:** P0

**Preconditions**
- Signed in; empty cart; coupon service reachable

**Test data**
- Cart total: 100.00
- Coupon: SAVE10 (credentials from <source>, never inline)

**Steps**
1. Add items until the cart total is 100.00
2. Apply coupon SAVE10
3. Open checkout

**Expected result**
- Coupon applied and the total shows 90.00

**Postconditions**
- Clear the cart; release the coupon from the test account
```

Non-functional example:

```text
### TC-03 — Redemption latency under load

- **Requirement:** NFR-01
- **Scenario:** NFR-01-EP1
- **Type:** Automated
- **Priority:** P0

**Preconditions**
- Load generator provisioned; 4G network profile; prod-like data

**Measurement**
- Tool: <k6 / JMeter / …>; 100 concurrent users; 10 min ramp-hold

**Steps**
1. Run the redemption journey at 100 VUs for 10 minutes
2. Capture server-side p95 and client error rate

**Expected result**
- p95 < 2s for the full run; error rate < 1%
```

## Field rules

| Field | Rule |
|---|---|
| `TC ID` | `<PREFIX>-<nn>` — `<PREFIX>` is the abbreviated Jira project key (Coupons → `CP-01`), or `TC` when no Jira project exists (`TC-01`) |
| `Requirement` | Mandatory. Must exist in the plan's requirements table; never blank |
| `Scenario` | Mandatory. Must exist in the scenario table; one or more IDs, comma-separated |
| `Title` | Behavior under test, not the step ("Eligible total earns coupon", not "Apply coupon") |
| `Type` | `Manual` or `Automated` — matches the plan's strategy split |
| `Priority` | Same scheme as the requirement (`P0/P1/P2`) |
| `Preconditions` | State and setup needed before step 1; no actions |
| `Test data` | Concrete values; credentials by reference only |
| `Steps` | Ordered, atomic, executable by someone who did not write them |
| `Expected result` | One observable outcome; no "verify it works" |

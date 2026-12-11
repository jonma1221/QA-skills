# Test Plan Template

Starting point, not a mandate. Mirror this section order in the plan; omit sections the user does not need and mark unknowns as TBD rather than inventing facts.

```text
Feature: <one line>
Objective: <what this plan verifies, for which actors>

Scope:
- <capability / behavior>
- <data variation>
- <edge cases>

Out of Scope:
- <excluded behavior> (reason)

Test Strategy:
- <functional / regression / smoke / negative / boundary / exploratory>
- Priorities: <P0, P1, P2>; exit requires <...>
- Automated: <areas / priorities>
- Manual: <areas>

Environment:
- Environment: <dev / stage / prod-like>
- Test data and preconditions:
    - <account states / roles>
    - <existing data variations>
    - <store/location configurations>
    - <type/category/other data dimensions>
    - <boundary data: before / on / after>
- Build version:
    - <version (build number)>
- Platforms:
    - Mobile: <Android / iOS> | Web: <...>
    - max OS: <version>
    - min OS: <version or out of scope>
    - Devices: <...>

Entry/Exit:
- Entry:
    - <feature deployed and test data available>
    - <accounts provisioned and able to reach the feature>
- Exit:
    - <all P0/P1 cases pass; P2 pass or accepted>
    - <no open P0/P1 bugs; deferrals acknowledged and signed off>
    - <regression green>

Risks:
- <data volatility / expiry / feed changes>
- <environment instability / data reset>

Assumptions:
- <behavior owned by a system or team>
- <limits assumed absent — validate with owner>

Deliverables:
- <link to test cases>
- <link to test results for build x.y.z (build number)>
- <links to bug reports if any>

Requirements

Functional Requirements:
| ID    | Requirement                                          | Priority |
|-------|------------------------------------------------------|----------|
| FR-01 | <actor + condition + observable result>              | P0       |
| FR-02 | <...>                                                | P1       |

Non-Functional Requirements (list for completeness when out of scope):
| ID     | Requirement                                              | Status            |
|--------|----------------------------------------------------------|-------------------|
| NFR-01 | <measurable behavior: threshold + measurement condition> | In scope          |
| NFR-02 | <...>                                                    | Out of scope — <reason> |

Open Questions (optional):
- <ambiguous, contradictory, or not testable requirement> (owner)

Scenario Table:
| ID    | Req   | Scenario                              |
|-------|-------|---------------------------------------|
| SC-01 | FR-01 | <high-level scenario sentence>        |
| SC-02 | FR-01 | <high-level scenario sentence>        |
| SC-03 | NFR-01| <load profile → measurable outcome>   |

Test Cases (high-level titles only; detail in the separate suite):
| TC ID       | Title                     | Req ID | Type | Priority | Automation |
|-------------|---------------------------|--------|------|----------|------------|
| TC-01       | <behavior under test>     | FR-01  | E2E  | P0       | Yes        |
| TC-02       | <behavior under test>     | FR-01  | E2E  | P1       | Partial    |

Requirements Traceability (built after the test cases exist):
| Req ID | Requirement              | Test Cases             | Status  |
|--------|--------------------------|------------------------|---------|
| FR-01  | <requirement>            | TC-01, TC-02           | Not Run |
| NFR-01 | <requirement>            | TC-03                  | Not Run |
```

## Notes

- The Scenario Table lists scenarios only (`ID`, `Req`, `Scenario`); it is not the traceability matrix.
- The Requirements Traceability section is built after test cases exist and maps each requirement to its cases and status.
- The Test Cases section holds the high-level matrix only (TC ID, title, requirement, type, priority, automation). Detailed steps, preconditions, and test data go in the separate suite and are linked from Deliverables.
- Keep out-of-scope NFRs visible with a status and reason instead of deleting them.
- Test-case `Type` is the layer: E2E, API, Int, UI, Unit, Perf, Sec. `Automation`: Yes, No, Partial.
- If the user already has a layout or file format, follow it — this is a structure reference, not a required template.

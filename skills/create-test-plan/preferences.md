# Test Plan Preferences

Learned defaults. Newest entry first; current project settings override these.

## 2026-11-02 — Lucky coupons plan

- Output: ask each run; historical default is a `.txt` file in the project root
- Detail level: high-level areas/scenarios only, no step-by-step cases
- Non-functional (security/accessibility/performance): excluded by default unless requested
- Priorities: P0/P1/P2; exit = all P0/P1 pass, no Sev-1/Sev-2 open
- Always includes Test Data & Preconditions and Risks/Assumptions sections
- Recurring gaps to probe: auth transitions, expiry timezone, idempotency/double-tap, empty/error states, store/location variation
- Prefers explicit Out of Scope entries over implied exclusions
- Test plans do not contain test cases; link the case suite under Deliverables

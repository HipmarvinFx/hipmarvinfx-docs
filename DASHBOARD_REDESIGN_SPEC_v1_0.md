# HipMarvinFX - Dashboard Redesign Specification v1.0 (owner decisions applied)

Status: v1.0, owner decisions D1-D5 resolved 5 December 2026. Nothing here is built. Drafted by AI, owner approves, Copilot or the owner implements.
One prerequisite before stage 1: a one-line Pipeline addition for the Zone caution marker (see D2).
Date: 5 December 2026
Governing documents: `PUBLISHING_PIPELINE.md` v1.7 (Website Experience Layers, derivation rules), `STANDING_PROTOCOL` (Rules 1, 5, 20, 21), `EDITORIAL_STANDARD_v1_1.md` (revision method for this spec).

This spec does not restate the Setup / Entry / Action derivation rules. They live once, in `PUBLISHING_PIPELINE.md` under "Layer 1 - Dashboard", per the Document Consolidation Principle. This spec says what the Dashboard must show, where each value comes from, and how we know it is right.

---

## 1. Objective

Replace the current dashboard with the Layer 1 experience defined in the Pipeline: a reader answers "Which trades look best this week, at a glance?" in about ten seconds, and can open a Trade Page (Layer 2) for any pair.

## 2. Non-goals

- No new research-file fields. Every value traces to an existing field (Pipeline, "Governing constraint").
- No new derivation logic. The Pipeline's rules are implemented as written.
- No change to the Research Article layer (Layer 3).
- No star-rating overlay or single "Opportunity" score (rejected in Pipeline v1.6).
- No visual brand redesign beyond the existing navy and gold identity, unless the owner asks.

## 3. What the Dashboard shows

One table, one row per trade idea in the active published cycle.

| Column | Public label | Source |
|---|---|---|
| Pair | Pair | trade idea pair + direction |
| Setup | Setup | derived: Setup Quality rule |
| Entry | Entry | derived: Entry Quality rule (Daily Zone) |
| Action | Action | derived: Suggested Action rule (mechanical from Setup + Entry) |

Badge values and icons are exactly those in the Pipeline example table:
- Setup: Strong, Mixed, Contrarian, Weak, Not Rated
- Entry: Good Buying Area, Good Selling Area, Fair Value, Buying High, Selling Low, Not Rated
- Action: Favorable, Wait for Pullback, Watch, High Risk, Avoid, Insufficient Data

Required elements on the page:
1. Cycle label and "as of" time (the cycle's published time), so a reader can see how fresh the ratings are.
2. The short public disclaimer directly under the table, verbatim from the Pipeline.
3. Each row links to its Trade Page (Layer 2).
4. A note that Entry is shown even when Setup is Not Rated (the two fields are independent by design).
5. For a conditional (dual-trigger) idea, Entry is shown once per side, as the Pipeline states.
6. A **Zone caution** marker on any row whose idea carries a Rule 21B flag (see D2). It never changes the Setup, Entry or Action values.
7. Access: subscriber only, trial users included (D1). Guard with the existing `requireSubscriber`.

## 4. Data contract (inputs per derived value)

| Derived value | Inputs | Where it should come from | State |
|---|---|---|---|
| Entry | Daily Zone % and label, idea direction | `trade_ideas.zone_position_pct`, `zone_label` | Exists (added Week 31) |
| Setup | direction vs Weekly Thesis; Tier; COT supports / actively opposes; Correlation-check flag; Correlation Class | `tier`, `correlation_class` exist. Thesis direction, COT state and correlation flag: to be verified | UNVERIFIED |
| Setup (macro) | Macro Regime, Macro Alignment | Template v3 says columns pending migration | Pending |
| Action | Setup + Entry | computed, never stored independently | n/a |

Implementation rules:
- Compute Setup, Entry and Action once, in one pure function, and reuse the result on the Dashboard and the Trade Page. Never re-derive per page (Pipeline, Layer 2 table).
- If a required input is Pending or not sourced, the output is Not Rated or Insufficient Data per the Pipeline. Never fill a gap with a guess (Rule 1).
- When COT data was not supplied for a cycle (as in Week 34), Setup cannot reach Strong via COT support. The Dashboard shows the honest result, plus a plain note that positioning data was not available.

## 5. Behaviour and states

- Source of truth: only the active, published cycle. A draft or HOLD cycle is never shown.
- Empty state: no published cycle, show a plain "No published setups yet" message, not a stale prior week.
- Staleness: if the newest published cycle is older than the current trading week, show its label prominently rather than implying it is current.
- Fidelity (Publication Fidelity Rule): no hedge becomes a certainty, no risk warning is dropped. Rule 21B and Rule 5 content stays visible on the Trade Page ("Main risks"), never omitted for brevity.
- No internal language on public pages: no "Priority N", no rule numbers, no capture metadata (Pipeline Stage 3).
- Wording: all public text passes the wording gate (`lib/integrity/route-gate-wording.ts`, warn-only today).

## 6. Layer 2 handoff

The Trade Page layout is defined in the Pipeline (badges at top; Why we like it; Main risks; Trading Plan; Next Event; Latest update). This spec only requires that the Dashboard row link to it and that badge values match exactly. Building the Trade Page is a separate stage (see 9).

## 7. Acceptance criteria

1. For every pair in the Pipeline's worked example, the implemented function returns the same Setup, Entry and Action as the example table.
2. The two known bug cases stay fixed: USD/CAD (Tier 1 catalyst does not make Setup Strong when COT actively opposes on both categories) and Gold (Entry shown while Setup is Not Rated).
3. Table-driven tests cover every cell of the Entry table and every row of the Action table, including conditional ideas per side.
4. Boundary tests: the Entry badge at 20% and 80%; the Zone caution marker at 59/60 (Buy) and 40/41 (Sell); per side for conditional ideas.
5. A page test: unpublished cycle never renders; missing COT renders Not Rated or Insufficient Data with the note.
6. The disclaimer text equals the Pipeline's text exactly.
7. Dashboard and Trade Page show identical badges for the same idea.
8. A request without a subscriber session is rejected by `requireSubscriber`; a trial user is accepted (verify the guard treats trial as subscriber).
9. `tsc --noEmit` clean and full test run green before any PR.

## 8. Known issues

- **Threshold mismatch: resolved (D2).** The Generation Prompts' Rule 21B flags a Buy at 60-100% and a Sell at 0-40%, while the Pipeline's Entry badge only reads Buying High / Selling Low at 80-100% / 0-20%. Resolution: keep the Pipeline bands for the badge and add the Zone caution marker so the 60-80% (Buy) and 20-40% (Sell) flags stay visible.
- Macro Regime and Macro Alignment are not in the database yet, so Setup cannot use them. The Pipeline's Setup rule does not use them either, so this is a gap to acknowledge, not a blocker.
- Whether COT state and thesis direction are stored per idea, or only in the research file text, is unverified (verification item, section 11).

## 9. Build stages (each on its own branch, tests first, owner merges)

1. Pure derivation function + table-driven tests. No UI, no database writes.
2. Read path: query the active published cycle's ideas and feed the function (read-only).
3. Dashboard UI + page tests, on a new route built alongside the old one, then switched over (D3).
4. Trade Page (Layer 2) as a separate spec and branch.

## 10. Decisions (resolved)

- **D1 - Audience: subscriber only, trial users included.** Guard: `requireSubscriber`.
- **D2 - Entry threshold: keep the Pipeline's 80/20 bands, add a Zone caution marker.** The marker is derived from existing fields, with no new column: Buy idea with `zone_position_pct` >= 60, or Sell idea with `zone_position_pct` <= 40. It appears on the Dashboard row and under "Main risks" on the Trade Page, per side for conditional ideas. It does not alter Setup, Entry or Action. The Pipeline stays the single home of derivation logic, so it needs one matching line (Pipeline v1.8) before stage 1, made under the Editorial Standard workflow.
- **D3 - Placement: build alongside, then switch.** New route (implementer picks the name), reviewed by the owner, then the old route is redirected. Quickest and fully reversible.
- **D4 - Missing inputs: Not Rated / Insufficient Data.** The row is shown, never hidden.
- **D5 - Scope (AI judgment on the owner's delegation): stages 1-3 now.** The Trade Page is a separate spec and branch (stage 4).

## 11. Verification items for Copilot (read-only, before stage 1)

- Locate the current dashboard route and list what it reads.
- Confirm which `trade_ideas` columns exist today and whether COT state and thesis direction are stored anywhere structured.
- Confirm whether any existing code already derives Setup, Entry or Action.
- Confirm `requireSubscriber` accepts trial users, and what it returns for non-subscribers.
- Report with the standard format (Objective / Existing capability / Evidence inspected / Verified / Unverified or failed / Blockers / Next action / Owner input required / Safety).

---
End of v1.0. File in the docs repo after the Pipeline v1.8 line is added.

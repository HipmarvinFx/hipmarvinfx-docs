# HipMarvinFX - Dashboard Redesign Specification v1.1 (draft)

Status: v1.1 draft. D1-D5 from v1.0 remain as recorded. Stage 0 is a prerequisite; Stages 1-3 are in scope now, with the Trade Page at Stage 4. Nothing here is built. Drafted by AI, owner approves, Copilot or the owner implements.
Stage 0 prerequisite: publish the Pipeline v1.11 Entry Quality update and confirm that the `/api/trade-ideas` list route and ratings adapter select `trend_alignment`, `zone_position_pct`, `zone_label`, `liquidity_flow_regime`, and `zone_flow_relationship`.
Date: 5 December 2026
Governing documents: `PUBLISHING_PIPELINE.md` v1.11 (Website Experience Layers, derivation rules and Zone location marker), `STANDING_PROTOCOL` (Rules 1, 5, 20, 21), `V7_RULE_AMENDMENTS_2026-10-28.md` (Zones), `EDITORIAL_STANDARD_v1_1.md` (revision method for this spec).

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
- Entry: Good Buying Area, Good Selling Area, Fair Value, Buying High, Selling Low, Extended, With Trend, Not Rated
- Action: Favorable, Wait for Pullback, Watch, High Risk, Avoid, Insufficient Data

Required elements on the page:
1. Cycle label and "as of" time (the cycle's published time), so a reader can see how fresh the ratings are.
2. The short public disclaimer directly under the table, verbatim from the Pipeline.
3. Each row links to its Trade Page (Layer 2).
4. A note that Entry is shown even when Setup is Not Rated (the two fields are independent by design).
5. For a conditional (dual-trigger) idea, Entry is shown once per side, as the Pipeline states.
6. A **Zone location marker** per the Pipeline's "Zone location marker" section (see D2). Use its neutral location note when v6 Liquidity/Flow fields are recorded; use its caution wording for `NOT_RECORDED` / v5-and-earlier. It never changes the Setup, Entry or Action values.
7. Access: subscriber only, trial users included (D1). Guard with the existing `requireSubscriber`.

## 4. Data contract (inputs per derived value)

| Derived value | Inputs | Where it should come from | State |
|---|---|---|---|
| Entry | Daily Zone % and label, idea direction, structure alignment | `trade_ideas.zone_position_pct`, `trade_ideas.zone_label`, `trade_ideas.trend_alignment` | Zone fields exist (added Week 31); select all inputs for Stage 1 |
| Zone location marker | Idea direction, zone position, v6 Liquidity/Flow recording state | `trade_ideas.direction`, `trade_ideas.zone_position_pct`, `trade_ideas.liquidity_flow_regime`, `trade_ideas.zone_flow_relationship` | Select all five Stage 1 fields listed above; wording follows the Pipeline "Zone location marker" section |
| Structure-aware Entry Quality | `trend_alignment` mapped to `withTrendStructure`; if absent, preserve legacy behavior | `trade_ideas.trend_alignment` | `With-trend` maps true; other recorded/unknown values do not qualify as with-trend |
| Setup | direction vs Weekly Thesis; Tier; COT supports / actively opposes; Correlation Class | `tier`, `correlation_class` exist. Thesis direction and COT state: to be verified | UNVERIFIED |
| Correlation-check input | Rule 5 correlation-check flag | No selected database field; adapter hardcodes `correlationCheckFlagged=false` because the column was dropped | UNREPRESENTED by the adapter |
| Setup (macro) | Macro Regime, Macro Alignment | Template v3 says columns pending migration | Pending |
| Action | Setup + Entry | computed, never stored independently | n/a |

Implementation rules:
- Compute Setup, Entry and Action once, in one pure function, and reuse the result on the Dashboard and the Trade Page. Never re-derive per page (Pipeline, Layer 2 table).
- If a required input is Pending or not sourced, the output is Not Rated or Insufficient Data per the Pipeline. Never fill a gap with a guess (Rule 1).
- When COT data was not supplied for a cycle (as in Week 34), Setup cannot reach Strong via COT support. The Dashboard shows the honest result, plus a plain note that positioning data was not available.
- The current ratings adapter hardcodes `correlationCheckFlagged=false`; the database column was dropped. This Setup input is therefore not represented by the adapter and its Strong-quality guard is currently inert.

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
4. Boundary tests: Entry Quality at 20% and 80%, including the structure-aware "Extended, With Trend" conditions from Pipeline v1.11; Zone location marker appears at Buy >=60% and Sell <=40%, with boundary tests at Buy 59/60% and Sell 41/40%, per side for conditional ideas.
5. Zone location marker leaves Setup, Entry and Action unchanged; tests cover both Pipeline wordings: neutral location note when v6 Liquidity/Flow fields are recorded, and caution wording for `NOT_RECORDED` / v5-and-earlier.
6. Fixture test: a Buy at 59% shows no Zone location marker.
7. A page test: unpublished cycle never renders; missing COT renders Not Rated or Insufficient Data with the note.
8. The disclaimer text equals the Pipeline's text exactly.
9. Dashboard and Trade Page show identical badges for the same idea.
10. A request without a subscriber session is rejected by `requireSubscriber`; a trial user is accepted (verify the guard treats trial as subscriber).
11. `tsc --noEmit` clean and full test run green before any PR.

## 8. Known issues

- **Threshold mismatch: resolved (D2).** The Generation Prompts' Rule 21B flags a Buy at 60-100% and a Sell at 0-40%; the Pipeline's Zone location marker preserves the location with the appropriate wording. Entry Quality follows the Pipeline v1.11 structure-aware table, including "Extended, With Trend" for with-trend ideas in an extended location.
- Macro Regime and Macro Alignment are not in the database yet, so Setup cannot use them. The Pipeline's Setup rule does not use them either, so this is a gap to acknowledge, not a blocker.
- Whether COT state and thesis direction are stored per idea, or only in the research file text, is unverified (verification item, section 11).

## 9. Build stages (each on its own branch, tests first, owner merges)

0. Prerequisite: the `/api/trade-ideas` list route and ratings adapter must select and pass through all five Stage 1 fields: `trend_alignment`, `zone_position_pct`, `zone_label`, `liquidity_flow_regime`, and `zone_flow_relationship`. The current list route does not select these fields; the current adapter selects only `trend_alignment` and `zone_position_pct` of the five.
1. Pure derivation function + table-driven tests. No UI, no database writes.
2. Read path: query the active published cycle's ideas and feed the function (read-only).
3. Dashboard UI + page tests, on a new route built alongside the old one, then switched over (D3).
4. Trade Page (Layer 2) as a separate spec and branch.

## 10. Decisions (resolved)

- **D1 - Audience: subscriber only, trial users included.** Guard: `requireSubscriber`.
- **D2 - Entry threshold: keep the Pipeline Entry Quality derivation and use its Zone location marker.** The marker is derived from existing fields, with no new column: Buy idea with `zone_position_pct` >= 60, or Sell idea with `zone_position_pct` <= 40. Follow the Pipeline "Zone location marker" section: show "Entry is in the upper part of the recent range." when v6 Liquidity/Flow fields are recorded; show "Entry is in the upper part of the recent range for a buy." (or corresponding sell wording) for `NOT_RECORDED` / v5-and-earlier. It appears on the Dashboard row and under "Main risks" on the Trade Page, per side for conditional ideas. It does not alter Setup, Entry or Action. Pipeline v1.11 records the in-force Entry Quality amendment; complete it under the Editorial Standard workflow before Stage 1.
- **D3 - Placement: build alongside, then switch.** New route (implementer picks the name), reviewed by the owner, then the old route is redirected. Quickest and fully reversible.
- **D4 - Missing inputs: Not Rated / Insufficient Data.** The row is shown, never hidden.
- **D5 - Scope (AI judgment on the owner's delegation): Stages 1-3 now.** The Stage 0 route/adapter prerequisite is not an implementation stage. The Trade Page is a separate spec and branch (Stage 4).

## 11. Verification items for Copilot (read-only, before stage 1)

- Locate the current dashboard route and list what it reads.
- Confirm which `trade_ideas` columns exist today and whether COT state and thesis direction are stored anywhere structured.
- Confirm whether any existing code already derives Setup, Entry or Action.
- Confirm `requireSubscriber` accepts trial users, and what it returns for non-subscribers.
- Report with the standard format (Objective / Existing capability / Evidence inspected / Verified / Unverified or failed / Blockers / Next action / Owner input required / Safety).

---
End of v1.1. v1.0 is preserved unchanged; this v1.1 draft does not authorize implementation.

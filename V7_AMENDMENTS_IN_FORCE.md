# V7 amendments in force

Read this with the current Standing Protocol. Standing Protocol rule text is not edited by amendments (Rule 20). The following apply to every weekly file, daily update and week-end review:

| Document | Effect | Status |
|---|---|---|
| V7_AMENDMENT_003_DAILY_ZONE_LIVE_PRICE.md | Daily Zone on an idea is recorded at the live price (Rule 21 exception), effective Week 45 | In force |
| V7_AMENDMENT_004_CONDITIONAL_IDEAS_AND_TOP5.md | Conditional-Transition ideas (Rules 24, 32), pullback ideas inside a clean Daily trend, up to 5 ranked ideas, no cluster cap, tools advisory (WAIT, UNCLEAR and missing-record flags do not remove an idea that meets Rules 24-35), AI sessions may draft and the owner imports | In force (12 Nov 2026) |
| V7_AMENDMENT_005_BREAKOUT_STOP_RULE_B.md | Stop beyond the origin-candle extreme or swept level, target from a sourced liquidity pool, when the range target is consumed | In force (14 Nov 2026), retrospective record |
| V7_RULE_AMENDMENTS_2026-10-28.md | BLOCK / DISCLOSE / INFO severity model, FALLBACK framework where ABC is absent, zones are context only, trigger is separate from ABC confirmation | In force (28 Oct 2026) |
| V7_AMENDMENT_008_SINGLE_TRADE_BUILDER.md | Trade construction is the only builder of entry, stop and targets (D1-D4, D2a, D3a) | In force (29 Nov 2026). D1-D4 approved 26 Nov 2026, D2a and D3a approved 29 Nov 2026; engine change merged (a6689d5) |
| `V7_AMENDMENT_010_PLAIN_LANGUAGE.md` with `WEEKLY_RESEARCH_TEMPLATE_v5_2.md` | Plain-language published text: scenario branches, driver Analysis lines and idea Reasoning written for readers; the technical chain moves to INTERNAL NOTES | In force (7 Dec 2026, owner decision). Weekly research only; Daily Update and Week-End Review templates not covered yet. The first v5.2 file must pass the parser gate before import |
| `V7_AMENDMENT_010_ADDENDUM_PLAIN_LANGUAGE_ALL_PUBLISHED_TEXT.md` | Plain-language published text extended to Daily Update, Week-End Review and every public page. Internal material goes to INTERNAL NOTES or a companion notes file. A Week-End Review file ends at its last lesson bullet | In force on merge (owner direction, 8 Dec 2026). No amendment number assigned |
| `V7_AMENDMENT_012_ZONE_CHECK_SEVERITY.md` | Zone gap 5/15 points: ALLOWED up to 5, DISCLOSE above 5 up to 15, BLOCK above 15. Daily Zone is never entryLoc. Readings above 100 or below 0 are valid when price is outside the 20-day range and are not clamped. Rule 21 window is the 20 trading days back from the most recent Friday. PATCH re-check applies when the stored status is Waiting or unrecognised. Zone disclosures go to the admin message and import summary (Revision 1). Rule 21B stays a soft flag (Amendment 003, item 3) | In force (approved 15 Dec 2026, Revision 1 approved 17 Dec 2026; implemented 19 Dec 2026 in #71, #72, #74, #78). Not yet implemented: Rule 6 missing-bar reporting, which needs a session calendar |

## Not in force
- `V8_AMENDMENT_001` (ABC primary, QMR diagnostic): DRAFT v0.8, NOT APPROVED. Its proposed guard (READY is not executable without ABC reaction confirmation and validated armed levels) must not gate whether an idea is published.
- `V7_AMENDMENT_007` (C is the rejection from the nearest FVG, IFVG or order block): DRAFT, NOT APPROVED. It takes effect only after owner approval and after the engine change that implements it merges.
- `V7_AMENDMENT_009` (web engine alignment with the Range Sweep ABC indicator, MT5): six decisions APPROVED 29 Nov 2026, NOT IMPLEMENTED. It takes effect only after the engine change that implements it merges. Open points A-D are listed in the file.
- `V7_AMENDMENT_011_SUPPLEMENTARY_MIDWEEK_RUN.md` (one supplementary run per active week, Monday to Wednesday, owner-imported, staleness disclosure): APPROVED 15 Dec 2026 (owner), NOT IMPLEMENTED. Takes effect when the importer change that attaches supplementary ideas to the active cycle merges. Until then a supplementary file may be drafted and validated but must not be imported.
- `V7_AMENDMENT_001` (ABC primary, QMR diagnostic) and `V7_AMENDMENT_002` (COT ranking, fallback POI, cache freshness): status not recorded (owner, 29 Nov 2026). Treat both as not in force until the owner records a status.

## Recorded 4 Dec 2026, none of it in force or implemented
Read this before starting work. Finish open Week 49 tasks first (owner, 4 Dec 2026).

| Item | State |
|---|---|
| `THREE_SECTION_TRADE_IDEAS_SPEC_V1_DRAFT.md` | Three sections and five choices approved (4 Dec); remaining spec text not approved; not built |
| Triggered setups stay visible | APPROVED 4 Dec 2026 ("I approve"); NOT IMPLEMENTED. Rule below |
| Web ABC engine mirroring the MT5 indicator | Port on code branch `feat/abc-v39-port-20261202` (`b5db08a`), untested; that branch's indicator says 4.00, owner's latest is 4.02 |
| Wording rules for published text | On code main (`lib/publishing/reader-language.ts`); not wired into any import, route or database path |
| Admin redesign | Open; no specification |

Approved persistence rule (from the 3 Dec 2026 status addendum):
1. When C first forms, lock A, B, C, DRH, DRL, entry, stop, TP1, TP2.
2. Before entry is touched, it ends on: a close beyond DRL, the stop level traded, or the target reached.
3. After entry is touched, it ends only on: stop hit or TP2 hit.
4. Age limit and auto filters do not apply to a locked setup.

Buy is the mirror. To confirm at implementation: whether "the target" in point 2 means TP1 or TP2.

## Not used
- Number 006: no document has ever existed under this number.

## Current documents (repo root on 20261130)
- CLARIFICATION_approved_status_comp_access.md
- CURRENT_STATE_AND_PRIORITY_OPEN_ITEMS_2026-09-22.md
- CURRENT_STATE_AND_PRIORITY_OPEN_ITEMS_2026-10-24.md
- DAILY_UPDATE_TEMPLATE_v4.md
- DEVELOPMENT_DIRECTIVE_AUTOMATED_MACRO_EVIDENCE_V7.md
- EDITORIAL_STANDARD_v1_1.md
- EVIDENCE_INFRASTRUCTURE_V1.md
- EVIDENCE_PACKET_CONTRACT_V1.md
- EVIDENCE_SOURCE_REGISTRY_V1.md
- HANDOVER_2026-09-12_PROJECT_STATE.md
- HANDOVER_20261129.md
- HipMarvinFX_Generation_Prompts_v7_1.md
- HipMarvinFX_Implementation_Directive.md
- HipMarvinFX_Roadmap_and_Handover_v6.2.md
- HipMarvinFX_Session_Note_ZoneLabel_and_Backlog.md
- ITEM9_HTF_CLAIM_CONTRACT_V1.md
- LIQUIDITY_FLOW_REGIME_V6_MIGRATION.md
- MACRO_ENGINE_SPEC_V1.1.md
- MACRO_ENGINE_SPEC_V1.md
- ONBOARDING_START_HERE.md
- PARSER_FIXTURE_V6.md
- PARSER_IMPLEMENTATION_SPEC_v6.md
- PARSER_TEST_PLAN_v6.md
- PHASE_11_SCOPE_FINDING.md
- POSITION_LEDGER_TEMPLATE_v3.md
- PROPOSED_trade_copier_signal_distribution.md
- PUBLISHING_PIPELINE.md
- QMR_ABC_STATUS_NOTE.md
- QMR_QM_HTF_V7_MIGRATION.md
- RESEARCH_LOG_PUSH_GUIDE.md
- SESSION_HANDOVER_2026-09-14.md
- SHIFT_HANDOVER_2026-09-01_YahooEvidenceAdapter.md
- STANDING_PROTOCOL_v7.md
- START_HERE_IMPLEMENTATION_DIRECTIVE_2026-09-03.md
- SWEEP_SETUPS_SPEC_V1_DRAFT.md
- TEAM_REFERENCE_2026-09-12.md
- V6_WEBSITE_INTEGRATION.md
- V7_2_TIME_REACTIVITY_ABC_IMPLEMENTATION_DIRECTIVE_2026-09-11.md
- V7_AMENDMENT_001_ABC_PRIMARY_QMR_DIAGNOSTIC.md
- V7_AMENDMENT_002_COT_RANKING_FALLBACK_POI_CACHE_FRESHNESS.md
- V7_AMENDMENT_003_DAILY_ZONE_LIVE_PRICE.md
- V7_AMENDMENT_004_CONDITIONAL_IDEAS_AND_TOP5.md
- V7_AMENDMENT_005_BREAKOUT_STOP_RULE_B.md
- V7_AMENDMENT_007_C_REJECTION_FROM_ZONE.md
- V7_AMENDMENT_008_SINGLE_TRADE_BUILDER.md
- V7_AMENDMENT_009_ENGINE_ALIGNMENT_MT5.md
- V7_AMENDMENT_010_PLAIN_LANGUAGE.md
- V7_AMENDMENTS_IN_FORCE.md
- V7_EVIDENCE_ARCHITECTURE_AND_IMPLEMENTATION_DIRECTIVE.md
- V7_INTEGRATION_BOUNDARY_LIFT.md
- V7_QMR_HTF_MASTER_IMPLEMENTATION_BRIEF.md
- V7_RULE_AMENDMENTS_2026-10-28.md
- V8_AMENDMENT_001_ABC_PRIMARY_QMR_DIAGNOSTIC.md
- VERIFICATION_five_flagged_items.md
- WEBSITE_PAGE_SCHEMA_v6.md
- WEBSITE_PARSER_CONTRACT_v6.md
- WEBSITE_TEAM_TRANSFER_NOTE_V6.md
- WEEK_END_REVIEW_TEMPLATE_v1.md
- WEEKLY_DAILY_WEEK_END_WORKFLOW_DIRECTIVE.md
- WEEKLY_OPERATING_RUNBOOK.md
- WEEKLY_RESEARCH_TEMPLATE_v5_1.md (superseded by v5_2 for weekly files from 7 Dec 2026)
- WEEKLY_RESEARCH_TEMPLATE_v5_2.md
- WORKFLOW_EXECUTION_CONTRACT.json
- WORKFLOW_EXECUTION_REPORT.schema.json

Everything under _archive/ is historical. See _archive/superseded-20261123/MANIFEST.md.

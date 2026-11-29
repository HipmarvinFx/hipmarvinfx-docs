# V7 Amendment 008: single trade builder (D1-D4, D2a, D3a)

**Status:** APPROVED by owner decisions; IMPLEMENTED and MERGED.
**Number:** 008, assigned 29 Nov 2026. (007 is "C rejection from zone". No 006 exists in any committed file of either repo.)
**Supersedes:** the local, never-committed draft `AMENDMENT_DRAFT_single-trade-builder_20261127.md` (archived as superseded). That draft's "Not merged. Main untouched." line was wrong from the moment PR #53 merged.

## Code location
- Branch: `fix/single-trade-builder-20261126`, commit `a6689d5`, base `6e479c1`.
- Merged to `main` by PR #53 (merge commit `cac0fa6`). `origin/main` and local `main` were both at `6bcd0f5` on 29 Nov 2026, and `6bcd0f5` contains `a6689d5`.
- The merge date and its authorization are not recorded in any file.

## Decisions
| ID | Decision | Approved |
|---|---|---|
| D1 | Trade construction is the only place entry, stop and targets are built. The permission layer no longer builds levels (`buildArmedSetup` removed). | owner, 26 Nov 2026, as recommended |
| D2 | Entry zone search is limited to the dealing range normally. The limit is lifted only on the Amendment 005 breakout retry (BREAKOUT_B). | owner, 26 Nov 2026, as recommended |
| D3 | The "entry already traded through" check and the W43 gate (R:R >= 1.0, risk <= 2%) run inside construction, so a READY result has passed every check once. | owner, 26 Nov 2026, as recommended |
| D4 | Construction not READY means WAIT, never ARMED, showing construction's own reason. This changes what gets published. | owner, 26 Nov 2026, as recommended |
| D2a | The breakout retry fires whenever price has left the range in the trade's direction, not only on "target consumed". Without it, D2 would block every breakout pair. | owner, **29 Nov 2026** (yes) |
| D3a | Construction agrees with the existing integrity check: a trade under 1R cannot be READY. | owner, **29 Nov 2026** (yes) |

**Order of events (record, not a finding of fault):** D2a and D3a were in the code, merged to `main`, before their explicit approval on 29 Nov 2026. No earlier file records an approval of either.

## Evidence
- tsc exit 0 and full suite 1,271 of 1,271 (180 files) at `a6689d5`, owner machine, as recorded in the 27 Nov draft. Baseline before the change: 1,264.
- tsc exit 0 and full suite 1,282 of 1,282 (183 files) at `32d7d4d`, owner machine, per `STATUS_REPORT_AND_HANDOVER_20261128.md`. Not re-run after PR #55 (`6bcd0f5`), as far as any file shows.
- Tests changed: setups with R:R 0.42-0.75 or 18% risk were given valid stops; two tests that built entries outside the range now assert D2 refuses them; one test that expected ARMED from a PARTIAL construction now expects WAIT; two tests of the deleted builder were replaced; new file `trade-construction-breakout-trigger.test.ts`.
- Rehearsal scan at cutoff 2026-11-23T10:00:00Z (dry run, run twice, 30 rows, identical, 0 fetch failures), per the 28 Nov handover: ARMED AUDUSD, EURAUD, GBPAUD, NZDJPY; EXECUTABLE AUDCHF, CADCHF; VERIFIED but WAIT NZDUSD, AUDNZD, AUDCAD, XAGUSD; the other 20 pairs PENDING and WAIT. Nothing was written. Per-pair detail has not been reviewed (handover item O6).

## Other changes on the same branch (not owner decisions D1-D4; approval status not recorded)
- O3 (`f0888b8`): the entry-location flag is skipped outside the dealing range and `ENTRY_OUTSIDE_DEALING_RANGE` is raised instead.
- O4 (`f0888b8`): a failed stop-rule-B retry records its reason.
- O5 (`dcb05c4`, `32d7d4d`): `buildHtfForPairs` takes an optional as-of time for freshness and the entry trigger; the default is the clock. `scripts/run-htf-as-of.ts` passes it. `confluence-report.ts` and `permission-probe.ts` do not yet pass it.

## Known effects
- The backtest counts fewer TRADE decisions, because setups under 1R no longer count. Intended.

## Out of scope (tracked separately)
- Daily-data divergence counter blind in `--pairs all` mode.
- COT file not passed to `week-run.ps1`.

## Rollback
Revert merge commit `cac0fa6` (PR #53). Later merges (PR #55, `6bcd0f5`) sit on top of it, so check a revert against them first. No merge, revert or deploy without the owner's explicit authorization.

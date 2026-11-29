# V7 Amendment 009: web engine alignment with the Range Sweep ABC indicator (MT5)

**Status:** OWNER DECISIONS APPROVED (29 Nov 2026). **NOT IMPLEMENTED.** No engine code, test or fixture has been written for this amendment.
**Number:** 009, assigned 29 Nov 2026 (008 is the single trade builder).
**Process (QMR/ABC spec section 21 and 24):** specification, then deterministic tests, then implementation, then fixtures, then replay/backtest, then production. Existing tests must not be modified merely to make an implementation pass. No merge or deploy without the owner's explicit authorization.

## Sources of the target rules
- `HMFX_RangeABC_V31.mq5`: file name `V31`, indicator version **3.98**, includes `HMFX_ABC_V37.mqh`. **`HMFX_ABC_V37.mqh` has not been supplied or read.** Inputs read from this file: range mode, entry far/near, stop buffer, TP1 percent, ATR period, filters.
- `HMFX_ABC_EA.mqh`: the engine copy used by `HMFX_Master.mq5` (EA 2.07). Read in full. It **lags V37**: it has no far-edge entry option (entry is the edge of A).
- Where the two differ, this amendment follows the indicator (3.98) and flags it below.

## The six decisions (owner: yes to all six, 29 Nov 2026)
| # | Web engine today | Target (MT5 rule) | Open point |
|---|---|---|---|
| 1 Dealing range | `calculateDealingRange`: DRH/DRL = last confirmed swing high and low of the Daily structure. | CHoCH-based. DRH = top of the leg that ended in the CHoCH (highest high in the 80 candles back from the CHoCH; nothing traded above it since). DRL: **Auto** (indicator default) = moving DRL (lowest low between the CHoCH and B) plus a filter: at most 3 continuation legs, B at most 120 candles after the CHoCH, range at most 15 ATR. **Anchored** = DRL fixed at the first swing low confirmed after a pullback of at least 25% of the leg. **Moving** = no filter. **Owner: use Auto; arm a SELL or BUY setup from whichever range the detection yields.** | See open point A. |
| 2 TP2 | TP2 = the opposite range edge. | TP2 = B, where B is the lowest point since the sweep (highest for a buy). B may overshoot the swept edge by at most 10% of the range height; more makes the ABC INVALID. Extension beyond B = 0. | The web ABC (`abc-formation-v2`) prices B at the DRL level, so its output must change first. |
| 3 Entry | Entry 1 = FVG boundary (+ midpoint when displacement is large), order block as fallback, search limited to the range (D2). | Entry 1 = the C-zone level. Entry 2 = FVG or order block. C zone = 50% to 75% of the range measured from the swept edge. | See open point B. |
| 4 TP1 | 2R if it lies before TP2, else 1R, else withheld. | TP1 = 50% of the way from the entry level to TP2 (`tp1Pct` = 50). | Whether Entry 2 (staged) moves the reference is not defined in the sources read. |
| 5 Stop | DRH (sell) or DRL (buy), exactly. | Beyond DRH (sell) / DRL (buy) plus **0.10 x ATR(14)**. ATR = simple average of true range over the 14 closed candles of the fixed read timeframe (H4 by default). | None. |
| 8 FALLBACK | `permission.ts` lets FALLBACK reach EXECUTABLE on an entry touch, disclosed as `FALLBACK_FRAMEWORK` (PRs #54, #55). | FALLBACK is a watchlist only and never EXECUTABLE. | Reverses merged behaviour: needs a change in `permission.ts` plus tests. Not an MT5 rule (MT5 has no FALLBACK). |

## Open points (must be closed by the owner before specification)
- **A. Definition of Auto.** Indicator 3.98: Auto = moving range plus the continuation filter. The 28 Nov handover described the older V33 Auto as "anchored first, then moving". This amendment adopts the indicator 3.98 definition unless the owner says otherwise.
- **B. Entry 1 level.** Indicator 3.98 default (`InpEntryFar = true`): the far edge of the C zone, the 75% level. With it off, and in the EA copy, Entry 1 is the edge of A (the higher of A and the 50% level). The decision text says "C-zone level"; this amendment reads that as the far edge (75% level) unless the owner says otherwise.
- **C. V37 source.** Needed to confirm that nothing else in the engine differs from the EA copy (for example A, C and reaction handling).
- **D. Range mode disclosure (proposal).** Record the range mode used (AUTO, ANCHORED or MOVING) as a disclosure-only field in the evidence packet, not as a gate. Adding a parser-visible field is deliberate schema evolution under Standing Protocol Rule 20 and must be versioned across the protocol, templates, prompts and parser if it reaches the research record.

## MT5 rules present in the sources but NOT adopted by this amendment
Listed so no later agent assumes otherwise: minimum reward to risk 1.0 to B (equals the existing W43 gate to TP2; MT5 has no 2% risk cap); range at least 2 ATR; a close beyond DRL disarms the setup; A = highest swing high between 50% and 75% of the range; C = first candle above A with its high inside the zone; reaction = first bearish candle after C with a body of at least 10% of its range; EXTERNAL (HTF) labelling; stop modes A and KEY; nested setups (`Abc_FindAll`). The web ABC keeps its own A/B/C definitions until a separate amendment says otherwise.

## Change-control record (spec section 24)
- Affected rules: dealing range (spec section 3), target (section 13), plus construction levels and permission classes.
- Reason: align the published web levels with the approved indicator.
- Supporting evidence: the MT5 files named above (inputs and engine code).
- Deterministic tests, implementation impact, historical backtest impact: **to be written before any implementation.** Baseline for the before/after replay: the 23 Nov rehearsal (4 ARMED, 2 EXECUTABLE), re-run on `main` at `6bcd0f5`.
- Expected effect: published entry, stop, TP1 and TP2 change for every setup; the ARMED/EXECUTABLE set changes.

## Week 49
Recommendation (owner yes/no pending): run the Week 49 scan on current `main` with none of the six changes applied, and disclose that. The six changes then land through the staged replay.

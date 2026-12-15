# V7 Amendment 012 - Zone check severity and Daily Zone measure

**Status:** APPROVED 15 Dec 2026 (owner decision). NOT IMPLEMENTED. It takes effect when the gate change merges. It resolves the Phase 5 note in Amendment 003 by keeping Option A: the Daily Zone field is recorded at the live price and the gate compares it with the live zone.

**Reason:** Week 51. The three published Daily Zone readings (202%, -25%, 10%) equal the engine entry-location figures (entryLoc 201.7%, -25%, 10.1%), not the Rule 21 20-day zone; this is an inference from the engine output, not a confirmed cause. The gate blocked USD/CHF and CHF/JPY correctly, but one hard BLOCK for every gap treats a feed difference like a wrong-measure error, and the blocked ideas were stale before they could be repaired.

## Rules
1. The Daily Zone field is the Rule 21 zone at the live price (Amendment 003). It is never the engine entryLoc or dealing-range figure. An entry-location figure, if quoted, goes in Reasoning and is labelled entry location.
2. Gate severity for the gap between the idea Daily Zone and the fresh live zone (tolerance stays 5 points): gap up to 5 is ALLOWED (INFO); gap above 5 up to 15 is DISCLOSE; gap above 15 is BLOCK. DISCLOSE publishes, shows the gap in the run alert and the repair queue, and the idea Reasoning carries: Zone note: stored X% vs live Y%.
3. BLOCK also applies where the idea zone is missing or unreadable, no live zone is available, or the integrity check could not run (existing behaviour kept).
4. A reading above 100 or below 0 is legitimate only when price is outside the 20-day range. The live zone must then also read outside the range (the gap test covers this) and the Reasoning says above or below the range.
5. Repair loop: every BLOCK and DISCLOSE result becomes a repair-queue item with the engine live zone as the suggested correction. The repair tool proposes and the owner approves; it never edits a research file or a stored row on its own. Rule 21B stays a soft flag.
6. Implementation: one ZONE_TOLERANCE_POINTS constant (today defined in two places) plus a constant for the 15-point limit; the Rule 21 window is the 20 trading days back from the most recent Friday, not slice(-20) of a series with missing bars; missing daily bars are reported, not skipped.
7. Week 51 check: USD/CHF 202 vs live 90.9 is BLOCK, CHF/JPY -25 vs 16.1 is BLOCK, GBP/USD 10 vs about 6 is ALLOWED. The corrected values would all have been ALLOWED.

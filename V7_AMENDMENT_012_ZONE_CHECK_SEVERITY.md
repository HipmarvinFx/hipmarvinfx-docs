# V7 Amendment 012 - Zone check severity and Daily Zone measure

**Status:** APPROVED 15 Dec 2026 (owner decision). IMPLEMENTED 19 Dec 2026 in hipmarvinfx #71, #72, #74 and #78, except Rule 6 missing-bar reporting (see Implementation record). It resolves the Phase 5 note in Amendment 003 by keeping Option A: the Daily Zone field is recorded at the live price and the gate compares it with the live zone.

**Reason:** Week 51. The three published Daily Zone readings (202%, -25%, 10%) equal the engine entry-location figures (entryLoc 201.7%, -25%, 10.1%), not the Rule 21 20-day zone; this is an inference from the engine output, not a confirmed cause. The gate blocked USD/CHF and CHF/JPY correctly, but one hard BLOCK for every gap treats a feed difference like a wrong-measure error, and the blocked ideas were stale before they could be repaired.

## Rules
1. The Daily Zone field is the Rule 21 zone at the live price (Amendment 003). It is never the engine entryLoc or dealing-range figure. An entry-location figure, if quoted, goes in Reasoning and is labelled entry location.
2. Gate severity for the gap between the idea Daily Zone and the fresh live zone (tolerance stays 5 points): gap up to 5 is ALLOWED (INFO); gap above 5 up to 15 is DISCLOSE; gap above 15 is BLOCK. DISCLOSE publishes, shows the gap in the run alert and the repair queue, and the idea Reasoning carries: Zone note: stored X% vs live Y%.
3. BLOCK also applies where the idea zone is missing or unreadable, no live zone is available, or the integrity check could not run (existing behaviour kept).
4. A reading above 100 or below 0 is legitimate only when price is outside the 20-day range. The live zone must then also read outside the range (the gap test covers this) and the Reasoning says above or below the range.
5. Repair loop: every BLOCK and DISCLOSE result becomes a repair-queue item with the engine live zone as the suggested correction. The repair tool proposes and the owner approves; it never edits a research file or a stored row on its own. Rule 21B stays a soft flag.
6. Implementation: one ZONE_TOLERANCE_POINTS constant (today defined in two places) plus a constant for the 15-point limit; the Rule 21 window is the 20 trading days back from the most recent Friday, not slice(-20) of a series with missing bars; missing daily bars are reported, not skipped.
7. Week 51 check: USD/CHF 202 vs live 90.9 is BLOCK, CHF/JPY -25 vs 16.1 is BLOCK, GBP/USD 10 vs about 6 is ALLOWED. The corrected values would all have been ALLOWED.


## Revision 1 (19 Dec 2026; owner-approved 17 Dec 2026)

Code for this revision is merged in hipmarvinfx #71, #72 and #74.

1. **Zone re-check on PATCH.** Every PATCH to /api/trade-ideas that carries a zone value runs the stored-vs-live zone check when the STORED status is Waiting or unrecognised. Triggered, active, TP1 hit and all finished statuses are exempt. The gate reads the stored status, not the status in the request body.
2. **Published sentence.** When the check fires, the published analysis carries this sentence, replacing any earlier copy so it is never duplicated: "Price has moved since this idea was written. Its position in the recent 20-day range was X% when written and Y% when it was published." Readings outside 0 to 100 use below-the-range or above-the-range wording (see lib/integrity/zone-sentence).
3. **Internal detail.** The exact "stored X% vs live Y%" text is shown only in the admin message and the import summary, never in published analysis.
4. **Rule 5 surface (Option 1).** The admin message and the import summary are the surface for zone disclosures. No new table and no stored repair queue.
5. **Unchanged.** The stored-vs-live zone check in data-integrity.ts remains a hard BLOCK.
6. **Supersession.** Revision 1 supersedes the Reasoning text in Rule 2 ("Zone note: stored X% vs live Y%", now internal only, see item 3) and the repair-queue item in Rule 5 (the admin message and the import summary are the surface, see item 4). The gap tolerances and the hard BLOCK above 15 points are unchanged.

7. **Rule 21B.** Unchanged by this amendment. It stays a soft flag (see Amendment 003, item 3) and is judged separately from the stored-vs-live zone gap.


## Implementation record (19 Dec 2026)

- Rules 1-3 and Revision 1 items 1-4 (gate severity, PATCH re-check, published sentence, internal detail, admin message and import summary as the surface): hipmarvinfx #71, #72 and #74. This record does not split the work between the three PRs.
- Rule 6, 20-day window: the window is anchored to the most recent Friday, hipmarvinfx #78 (production deploy confirmed 19 Dec 2026).
- Rule 6, constants: one ZONE_TOLERANCE_POINTS, defined in lib/integrity/data-integrity.ts and imported by idea-check.ts, plus ZONE_DISCLOSE_LIMIT_POINTS for the 15-point limit.
- Rule 4, readings above 100 or below 0: not clamped. Pinned by lib/integrity/idea-check.rule4.test.ts (hipmarvinfx #79). An edge clamp was considered and dropped (owner decision A, 19 Dec 2026).
- Not implemented: Rule 6 missing daily bars reported, not skipped. It needs a session calendar. The gap is stated in the #78 description. Follow-up item.

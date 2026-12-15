# V7 Amendment 011 - Supplementary mid-week run

**Status:** APPROVED 15 Dec 2026 (owner decision). NOT IMPLEMENTED. It takes effect only after the importer change in rule 9 merges. Standing Protocol rule text is not edited (Rule 20).

**Reason:** Week 51 weekend ideas were stale by Monday 14 Dec. USD/CHF and GBP/USD reached TP1 before their entries were touched (Missed); CHF/JPY touched its entry and reached TP1 the same day. The protocol describes one weekend run per cycle and is silent on a second one.

## Rules
1. A Supplementary Run is one additional dated research run inside an active week. At most one per week, published Monday to Wednesday (the week starts on a Sunday). The owner decides whether to run it; it is recommended when fewer than two weekend ideas are still Waiting.
2. It never edits, replaces or re-dates the weekend file (Editorial Standard, Principle 1). It is a separate file named WEEKNN_SUPPLEMENTARY_YYYYMMDD_WEEKLY_RESEARCH.md and uses the current weekly template unchanged. No parser-visible field is added (Rule 20). Its first Notes line reads: Supplementary Run, evidence cutoff <ISO timestamp>.
3. Its ideas are new analysis, because engine classification depends on run time. Nothing from the weekend file is treated as still valid unless the Position Ledger says so.
4. Every idea follows the existing rules unchanged: levels from the single trade builder (Amendment 008); Daily Zone per Rule 21, Amendment 003 and Amendment 012; a stop at creation (Rule 4); a Ledger row at publication (Rule 17); the Rule 5 correlation check across every idea open that week, weekend ideas included; Rule 22 flags.
5. Staleness disclosure (DISCLOSE severity, never a veto, consistent with Amendment 004): each idea Reasoning states the price at the evidence cutoff and how far price already is from the entry and from TP1. If price has travelled more than half of the distance from entry to TP1 without touching the entry, the Reasoning says so in plain words.
6. Weekend ideas keep their recorded Status (Rule 3). The supplementary file points to them (Principle 9) and does not restate or verdict them. Outcomes belong in the Daily Update and the Week-End Review (Principle 7).
7. The Amendment 004 limits apply per run: up to 5 ranked ideas per run, no cluster cap.
8. The Week-End Review covers both files and names any idea from either file that was published already stale.
9. Import. The owner imports (Amendment 004), in a mode that attaches the ideas to the existing active cycle without creating a second cycle or overwriting cycle fields. That importer mode does not exist yet. Until it merges, a supplementary file may be drafted and validated but must not be imported.

## Open points
A. Importer: how ideas are linked to the cycle, and which sections (COT, scenarios, lessons) are skipped.
B. How the Daily Update and public pages label supplementary ideas (Amendment 010 plain-language rules apply to their text).
C. Whether the rule 5 staleness disclosure should also apply to weekend runs (recommended, not decided).

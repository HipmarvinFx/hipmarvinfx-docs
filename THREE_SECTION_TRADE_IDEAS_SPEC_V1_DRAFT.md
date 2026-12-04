# Three-section trade ideas - specification V1 (DRAFT)

**Status:** DRAFT. NOT IMPLEMENTED. The choices listed under "Approved by the owner" are approved; the rest of this text is not yet approved.

## Approved by the owner
- 4 Dec 2026: he had previously approved ideas from the scenario matrix (calendar events), from technical setups (ABC and/or fallback), or both, in three sections, the third where macro and technical agree.
- 4 Dec 2026, "yes to both", answering: (1) a pair in section 3 does not also appear in sections 1 or 2; (2) a macro-only idea shows as "watching" until the chart gives an entry and stop.
- 4 Dec 2026, "yes to all three": (3) "both agree" does not use the scenario base case before the release; it waits for the actual figure and shows "macro pending"; (4) if macro and technical point in opposite directions, each stays in its own section and the conflict is stated; (5) subscribers see imported ideas only; engine suggestions stay in admin (Amendment 004 kept).
- 25 Nov 2026: fallback is not gated by ABC formation, except while an ABC is formed and triggered or inside its trigger zone; where several sources align, state which one produces the trade.

## Current state (read on code main 6bcd0f5)
- `lib/confluence/report.ts` labels pairs ALIGNED, TECH_ONLY, FUND_LED or NONE. It is used by `scripts/confluence-report.ts`; no app route or page was found using the labels.
- Its macro direction comes from release surprises and COT, not from the scenario matrix.
- No idea-generating code in `lib` reads the scenario matrix.

## Sections
| Section | Contents | Levels |
|---|---|---|
| 1. Macro and calendar | Conditional ideas from scenario branches | "Watching" until the chart gives entry and stop |
| 2. Technical | ABC and fallback setups, labelled which | Entry, stop, targets from the single trade builder (Amendment 008) |
| 3. Both agree | Same pair and same direction from macro and technical, stating what produced each | As section 2 |

A pair appears in one section only.

## Constraints that still apply
- Amendment 004: macro ranks and does not gate; no script or AI route writes trade ideas on its own. Generated lists are advisory until the owner imports them.
- Standing Protocol Rule 1 (nothing invented), Rule 2 (inferred reads labelled), Rule 4 (stop required).
- Published text follows the plain-language contract once Amendment 010 is in force.

## Not verified
- Whether `scenario_matrix` has a structured pair and direction per branch. Check the schema first; free text must not be guessed into a direction.

## Build order after approval
Specification, tests, back end, front end. Existing tests are not changed to make code pass.

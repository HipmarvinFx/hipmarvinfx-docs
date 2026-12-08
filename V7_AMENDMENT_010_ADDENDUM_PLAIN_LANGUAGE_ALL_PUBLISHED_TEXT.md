# V7 Amendment 010 Addendum — Plain language for all published text

**Status:** Owner direction recorded 2026-12-08. The owner's words: "this is a far better public framing prose or language that should be adopted for subsequent weeks and public facing pages" and "this should be a standard I shouldnt ask for it". Applied by default in all drafting from 2026-12-08. Recorded in `V7_AMENDMENTS_IN_FORCE.md` when the owner merges this file to docs `main`.
**Numbering:** an addendum to Amendment 010. No new amendment number is assigned (handover rule 6).
**Nature:** deliberate, versioned editorial change (Rule 20). Standing Protocol rule text is not edited. Importer field labels, template headings and order are unchanged.

## Why
Amendment 010 covered weekly research only and said Daily Update and Week-End Review were "not covered yet". The Week 49 Week-End Review showed the gap: the first import published rule numbers, SQL wording and data-conflict notes on the public Lessons Learned tab. The rewritten text (Week 49, 8 Dec 2026) is the reference for the standard below.

## Scope
Every line a reader can see on a page: Weekly Outlook, Daily Update, Week-End Review (results notes, summary, lessons, biggest error), scenario outcomes, calendar notes, trade notes and any later public page. No request is needed; it is the default.

## The standard
1. Write for a reader who has never seen the system behind the page.
2. Say what happened, why it matters and what to watch next.
3. A lesson is about the market or the trading: the situation, what happened, and what we will do differently. Publishing-process lessons are not published.
4. Never name system parts: rules, amendments, files, tables, SQL, audit, parser, importer, evidence statuses (VERIFIED, PENDING, NOT_AVAILABLE) or internal status labels.
5. No source notes in published lines (for example "per FF", "stored", "screenshot", a data vendor).
6. No gap markers ("Not sourced", "Not stated", "TBD"). Leave an unknown out. If the gap changes how far a reader should trust a view, say so in plain words, for example "We had no clear view on the dollar this week." In a table cell with no data use "No clear view" or "—".
7. Keep honesty in plain words: hedges stay, chart levels are "our own reading of the chart", odds are "our estimate", and a judgement call is called one, with its reason ("a judgement, because the low and the release fell inside the same hour").
8. Never invent a figure to fill a gap (Rule 1 is unchanged).

## Where the internal material goes
- Weekly research file: its `## INTERNAL NOTES` section (plain bullet lines only, last part of the file).
- Week-End Review and Daily Update: a companion file `WEEKNN_INTERNAL_NOTES.md` in the week's folder of the research-log repo. It is never imported. It holds sources, data conflicts, verdict corrections, judgement-call detail and open engineering items.

## Week-End Review file layout
- Keep every template v1 heading and field label.
- The file ends at its last lesson bullet. No divider, footer or Sources line after it: the parser reads trailing lines as lessons (a stray `---` appeared as lesson #5 in Week 49).
- The biggest error is one sentence (Rule 16), written as its own sentence in the Honest Week Summary.

## Before and after (Week 49)
| Before (not publishable) | After (published standard) |
|---|---|
| "Resolve each scenario verdict on the day its event closes (Rule 8 ... guarded SQL on 8 Dec)" | Kept in internal notes. Not published. |
| "Not sourced" in every regime cell | "No clear view" |
| "Sources: Cycle 39abe3b7 ... audit ids" | Internal notes only |
| "Buy idea ... sat at least 131 pips below price" with a rule citation | "A buy-on-pullback idea only works if price is likely to pull back to it. Our USD/CHF entry at 0.83132 was at least 131 pips below the market by Wednesday and never filled. Next time we will say how far an entry sits from the current price and check that the targets are not already behind price." |

## Quick scan before any text is published
Search the draft for: Rule, Amendment, SQL, audit, parser, importer, stored, table, row, screenshot, FF, VERIFIED, PENDING, NOT_AVAILABLE, "Not sourced", "TBD", "per ". Any hit in a published line is moved to internal notes or reworded.

## Known importer behaviour (engineering lane; not part of the standard)
- `biggest_error` has no label in template v1; import warns `PARSER_FIELD_NULL` and copies the last lesson item. Until fixed, overwrite `biggest_error` by guarded SQL after each Week-End Review import, with an audit entry.
- Trailing lines after the last lesson bullet become lessons.

## Index entry to add to `V7_AMENDMENTS_IN_FORCE.md` on merge
| 010 addendum | Plain language for all published text (Week-End Review, Daily Update, every public page) | Owner direction 2026-12-08; in force on merge | docs `main` |

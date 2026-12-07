# V7 Amendment 010 - Plain language in published text

**Status:** In force from 2026-12-07 (owner decision). Drafting was approved on 2026-12-04 ("approve plain-language v5.2").
**Nature:** deliberate, versioned schema and editorial change (Rule 20). Standing Protocol rule text is not edited.

## Why
Published pages carried system wording, rule references, source notes and gap markers. A read-only check on 2026-12-04 found blocking wording in stored rows of research_cycles, trade_ideas, calendar_events, scenario_matrix, macro_drivers and daily_game_plan.

## Changes
1. Published text is written for readers, under the contract in Weekly Research Template v5.2.
2. The idea Reasoning line is a plain summary. Exception to the Rule 27 presentation: the reasoning sequence is still followed, and is recorded in INTERNAL NOTES.
3. Scenario branches are plain sentences. Flow regime and liquidity destination move to INTERNAL NOTES.
4. Driver Analysis lines keep only the `FX implication:` label the importer reads.
5. Unknown data is left out of published text. A gap that affects trust in a view is stated in plain words.
6. Inferred chart levels and estimated odds stay labelled, in plain words (Rule 2).

## Not changed
Rules 1-4, the Rule 21B, Rule 5 and Rule 26 disclosures (now in plain words), importer field labels, entry, stop and target requirements.

## Applies to
Weekly research from the first file written after this amendment is in force. Daily Update and Week-End Review templates are not covered yet. Existing published rows are not rewritten by this amendment.

## Takes effect
2026-12-07, by owner decision, in place of the earlier condition that one v5.2 file pass a test import first. The first v5.2 file must pass the parser gate before it is imported. If it fails, the importer-visible parts of this amendment are suspended until the parser or template is fixed, and v5.1 is used meanwhile.

## Not verified
- No v5.2 file has been import-tested. The first v5.2 file (Week 50) is the first test.
- Whether any page shows the Import Status Note or the Sources line.

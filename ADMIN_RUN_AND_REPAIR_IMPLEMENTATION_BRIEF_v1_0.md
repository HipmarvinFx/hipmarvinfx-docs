# HipMarvinFX - Admin Run and Repair: Implementation Brief v1.0

Date: 5 December 2026
Source of the requirements: `HipMarvinFX_Admin_Run_and_Repair_Loop.html` (owner's prototype, two pages: "Run and repair control room" and "Repair packet and fix block formats").
Evidence for the current code: the Copilot read-only audit of 5 December 2026.
Status: brief for owner approval. Nothing is built.

Why Copilot reported "no spec found": it searched Markdown. The spec is an HTML prototype. Recommendation: commit the HTML to `hipmarvinfx-docs` (and, if wanted, a short Markdown pointer) so future audits find it.

The prototype uses Week 47 demo data. Its structure is the requirement; its data, dates and the "Reset the demo" button are placeholders.

---

## 1. Requirements extracted from the prototype

- **R1 Run path.** Every run follows: Run (engine and data pipeline) -> Draft (text to read) -> Pre-check (format and integrity gate) -> You commit (the only step that writes to live data) -> Published (previous version kept).
- **R2 Run steps.** 1 Check data freshness, 2 Build evidence packet, 3 Write draft, 4 Pre-check, 5 Your commit. A failed step stops the run, later steps show Skipped, and the commit step shows "Nothing to commit".
- **R3 Four cards:** Weekly Outlook, Daily Update, Week-End Review, Lessons. Each shows a name, description, status badge, one-line reason, and a run button. Buttons are disabled while blocked. States in the prototype: Blocked (with the reason), Warning, Running, Needs repair, Fix checked, Published, Paste only, Part of review.
- **R4 Repair packet.** Written when a run breaks. Fixed nine lines: title, run, commit, cycle, failed step, error, also, "written to live tables", ask. A failed run writes nothing, and the packet says so. A copy button with a select-and-copy fallback.
- **R5 Fix block.** Returned from the chat. Header of four fixed lines (title, `for:`, `change:`, `verify:`), then `--- draft text starts below ---`, then the corrected draft. The app refuses a block whose `for:` line does not match the failed run. The block never carries code; a code fix arrives as a PowerShell script as usual, and the block only says so.
- **R6 Pre-check list shown to the owner:** fix block format recognised; targets this run; import pre-check passed; integrity gate passed.
- **R7 Commit.** The owner presses Commit. It replaces the live item only (the prototype wires Daily Update) and changes nothing else. The previous version is kept and can be restored.
- **R8 Run log.** Time, run, commit hash, outcome. Cron runs and manual runs in one list.

## 2. Mapping to existing code (from the Copilot audit)

| Requirement | Existing | Status |
|---|---|---|
| R8 run log | `GET /api/admin/runs` reads `job_runs`; one route test exists | EXISTS (read-only) |
| R6 pre-check, integrity gate | `/api/admin/preflight`, `/api/admin/integrity`, `lib/integrity/route-gate*.ts` | PARTIAL. Table effects of preflight unverified. The audit also noted the preflight wrote a local report file although it states it writes nothing to the database |
| R7 commit pattern | `/api/admin/lifecycle` preview/commit, `LifecyclePanel.tsx` (commit f03fc75) | PRECEDENT, lifecycle-specific |
| Published-text gate | `gateWording` is wired to `POST /api/trade-ideas` only; reader-language rules are not wired into import or database paths | PARTIAL |
| R7 "previous version kept, restorable" | not found | UNVERIFIED, likely MISSING |
| R4 packet builder, R5 fix-block parser and validator | not found | MISSING (new pure functions) |
| R1-R3 run state model (failed step, packet, skipped steps) | `job_runs` and `admin_audit_log` exist; fit unverified | UNVERIFIED |
| Week-End Review card | a `week-close-review` route and test exist; the prototype says it has no pre-check and no preview | PARTIAL |
| Admin UI | `app/admin/page.tsx` is a client page with no server-side `requireAdmin` guard; the APIs it calls enforce admin themselves | NOTE: new routes must call `requireAdmin` server-side |
| Tests | only `app/api/admin/runs/route.test.ts`; no admin UI tests | CAPABILITY_GAP |

## 3. Build stages (small, tests first, one branch each, owner merges)

- **A. Packet builder and fix-block validator.** Pure functions plus tests: exact nine-line packet; four-line header; `for:` must equal the failed run; refuse missing separator, empty draft, and any code or script content in the block. No UI and no database.
- **B. Run-state model and run log.** Decide how a manual run records its failed step, error and packet. Schema check first. No migration without approval.
- **C. Pre-check wiring.** Call the existing preflight and integrity checks and the wording gate on published text only, in dry-run form. Writes nothing.
- **D. Commit with version kept.** The riskiest stage: replace the live item, keep the previous version, restore path, audit row. Follows the lifecycle preview/commit precedent. Separate approval.
- **E. Control room UI** (cards, steps, packet, fix box, log), built alongside the existing admin tab and switched over after review.

Start with stage A. It needs no repo knowledge beyond one file location and cannot affect production.

## 4. Defaults chosen by the AI (owner can overrule)

- Commit scope in the first release: Daily Update only, as in the prototype. Weekly Outlook and Week-End Review stay Blocked or Paste only until they have their own pre-check.
- Draft storage between pre-check and commit: a draft status on the existing publication record if its schema supports it; a small new table only if it does not. Copilot verifies before any decision.
- The prototype's "Reset the demo" button is not built.

## 5. Verification items for Copilot (read-only)

- Does `daily_updates` or `derived_publications` support a draft status and a kept previous version? Show the columns.
- Which columns does `job_runs` have, and can a failed step and error text be stored?
- What guard does `/api/cron/daily` use, and does a manual run call the same pipeline function?
- Does `requireSubscriber` accept trial users (needed for the Dashboard spec)?
- Confirm the preflight's local file write is intended.
- Report in the standard format (Objective / Existing capability / Evidence inspected / Verified / Unverified or failed / Blockers / Next action / Owner input required / Safety).

---
End of brief v1.0.

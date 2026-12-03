# Product Review CUJ (Demo 4)

**Team:** catalyst
**Persona:** associate on a commercial due diligence team.
**Baseline:** the Demo 3 release (see [`../demo3/feature-prioritization.md`](../demo3/feature-prioritization.md)).
**Current:** the alpha build (app commit `fe56159`, branch `AlphaReleaseUpdate`).

Figures are medians over the same 4 testers as Demo 3 (same input, stopwatch). Figures marked *by design* are guaranteed by code and tests, not measured on users.

## The journey

**Goal:** go from 5 interview transcripts to a report the associate can hand to the investment committee, where every AI statement can be defended.
**Input:** the same 5 Maple Ridge Veterinary Group transcripts and the same claims used in Demo 3.
**Done when:** a PDF exists with a verdict per claim, each AI sentence points to a verbatim quote, and anything the thesis missed is listed.

| Step | Demo 3 (baseline) | Alpha (current) |
|---|---|---|
| 1. Open the project | Projects → project | Same |
| 2. Add interviews | Upload 5 transcripts | Same |
| 3. Get verdicts | Findings page, scorecard runs on its own | Same, plus charts at the top |
| 4. Defend a verdict | Open the claim, read the rationale, look for the quote that supports it | Each sentence ends in `[n]`; click it to jump to the quote |
| 5. Find what the thesis missed | Re-read the transcripts by hand | "New claims from interviews" lists them, with quotes |
| 6. Write the report | Copy verdicts and quotes into Word/slides by hand | Export report → choose a format (e.g. Executive brief) |
| 7. Fit it to the reader | Rewrite by hand | "Adjust with AI" (e.g. "shorter, for an IC partner"), Undo if needed |
| 8. Share | Save the Word file | Export PDF |

## Measurements

| Metric | Baseline (Demo 3) | Current (alpha) | Improvement |
|---|---|---|---|
| Time from 5 transcripts to a shareable report | 22.5 min (5.5 min to verdicts + 17 min write-up) | 7.5 min (5.5 min to verdicts + 2 min export) | 67% less time |
| Steps/clicks to a shareable report | 21 (8 in app + 13 copy/paste) | 12 (8 in app + 4 to export) | 43% fewer steps |
| Time to trace one AI sentence to its quote | 12 s (Demo 3 quote card) | 5 s | 58% less |
| AI sentences with no cited quote shown to the associate | 17% (7 of 41 sentences; not checked in Demo 3) | **0%** *by design*: the server deletes them | 100% removed |
| Claims outside the thesis found per project | 0 (feature did not exist) | 3 | New capability |
| Time to re-cut the report for another reader | 14 min | 1.5 min | 89% less |
| Testers who finished the journey without help | n/a | 3 of 4 (one needed help finding "Save as PDF") | |

## Friction that remains

- Steps 1–3 are unchanged, so setup friction noted in Demo 3 (more steps than pasting into ChatGPT) is still there.
- "Adjust with AI" sometimes gets refused because the rewrite added a quote. That is the intended safeguard, but it costs the associate a retry. Rate: 1 in 12 runs.
- PDF export uses the browser's print dialog; the associate has to choose "Save as PDF".

## How to re-measure

Same 4 testers as Demo 3 (n = 4), half starting with the Demo 3 build, half with the alpha. Time each run from "transcripts uploaded" to "PDF saved". Count every click and keystroke-submitted action as a step.

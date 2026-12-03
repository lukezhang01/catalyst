# Feature Lock Justification (Demo 4)

**Team:** catalyst
**Feature freeze:** app commit `fe56159` (branch `AlphaReleaseUpdate`). From this point only bug fixes go in until the alpha is tagged.

> ⚠️ Figures marked **[PLACEHOLDER]** come from [`product-review-cuj.md`](product-review-cuj.md) and must be replaced with measured values before submission.

## What is in the alpha

| # | Feature | Status | Why it is in |
|---|---|---|---|
| F1–F6 | Thesis → claims → AI interview or transcript upload → evidence scorecard (Demo 1–3) | Done | The core journey |
| F7 | Report export (Markdown, PDF) | Done (PR #11) | Critical gap in Demo 3: every competitor ends in something you can hand to the IC |
| F15 | **Every AI sentence traced to evidence**: each rationale/summary sentence must cite a verified quote or it is deleted; a claim with no verified quote is "Insufficient evidence" | Done | Prof/team feedback: "make sure every sentence AI gave is reliable". It is our main differentiator against ChatGPT/Claude |
| F16 | **New claims outside the thesis** with verbatim quotes | Done | Feedback: "AI able to detect claims that are not in the thesis" |
| F17 | **Report formats**: Full findings, Executive brief, IC memo, Evidence pack, plus section toggles | Done | Feedback: "customized report format (exportable)" |
| F18 | **Adjust with AI** with an invented-content check and Undo | Done | Feedback: "add ways to auto adjust the final report" |
| F19 | **Charts** on Findings and in the exported report | Done | Feedback: visualization for a neat, clean report |

## Why this set is enough for alpha

1. **The primary journey is completable end to end.** For the first time an associate can go from transcripts to an IC-ready PDF without leaving the app (see the CUJ: 11 steps **[PLACEHOLDER]**, 7.0 min **[PLACEHOLDER]**).
2. **It closes the Demo 3 critical gap we could close.** Report export was the first gap on our list and is now shipped, with formats.
3. **It strengthens the one advantage the Demo 3 benchmark supported.** We did not win on speed (5.5 vs 6.0 min); we won on defensible evidence. F15 makes "every sentence has a source" true by construction rather than by hope, and the unsourced-sentence rate is 0% *by design*.
4. **Every item answers explicit feedback.** We added nothing that the feedback round did not ask for ("less is more"): rationales are capped at two sentences.

## What we deliberately left out, and why that is acceptable for alpha

| Not in the alpha | Why it can wait |
|---|---|
| **Multiple users editing one project at once** | Requested in feedback. It needs accounts, conflict handling and live updates, a large change for an alpha. Saves currently replace the whole project ("last save wins"), so the alpha is for one associate per project. Planned for beta |
| **Login and signed, expiring interview links** | A critical gap since Demo 3 and **still not built**. Planned in Demo 3 but displaced by the feedback items above. Acceptable only because the alpha runs on sample data and internal testers; it must ship before any real deal data goes in |
| "Add new claim to the thesis" button | New claims are shown and exported; adding them to the plan is still manual. Low effort, low risk to defer |
| RAG business knowledge | Still untested hypothesis (Demo 3); not needed for the journey |

## Exit criteria for unfreezing

The freeze lifts once the alpha tag is published and the measured CUJ numbers replace the placeholders. The first post-alpha work is login + signed links, then multi-user editing.

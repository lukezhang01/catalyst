# Demo 4: Alpha Release

**Team:** catalyst
**Product:** AI diligence agent. Associates enter an investment thesis, the AI interviews people through a browser link (or the associate uploads a transcript), and an evidence scorecard shows whether each claim is supported, contradicted or unclear. In the alpha, every AI sentence is traced to a verbatim quote and the findings export as a formatted report.

**Live app:** https://diligence-frontend.dilligence-agent.workers.dev (frontend on Cloudflare Workers, backend on Render). Open **What's new** in the sidebar for a tour of the alpha changes.
**Code repository:** https://github.com/OliviaY1/dilligence-agent
**Release tag:** `v1.1.0-A5`

> ⚠️ Numbers marked **[PLACEHOLDER]** in these documents are estimates awaiting measurement. Test-repeatability results are measured.

## Artifacts

| File | What it contains |
|---|---|
| [`product-review-cuj.md`](product-review-cuj.md) | The transcripts-to-IC-report journey: Demo 3 baseline vs. alpha, with time, step and friction ratios |
| [`feature-lock-justification.md`](feature-lock-justification.md) | What is frozen for alpha, why it is enough, and what was deliberately left out |
| [`alpha-validation-evidence.md`](alpha-validation-evidence.md) | Feature completeness, 5× test-repeatability runs (305/305 passed), stability, security/operations controls, and the criteria not yet met |
| [`evolved-topology.jpg`](evolved-topology.jpg) | The new evidence and report pipeline: verification gate, report builder, AI adjust check |
| [`architectural-rationale.md`](architectural-rationale.md) | Why each change was made, alternatives, technical debt introduced and resolved |

**Not included:** `pivot-contract.md` and `build-trap-postmortem.md`. The checklist requires the pivot contract to be written before the sprint began, and we did not write one in time; we chose to omit both rather than write them after the fact.

## New in the alpha

1. **Every AI sentence traced to evidence.** Each sentence cites the quotes it rests on (`[n]` in the app and report); uncited sentences are deleted by the server. A claim with no verified quote can only be "Insufficient evidence". Rationales are at most two sentences.
2. **Claims outside the thesis.** The AI lists what interviewees said that the thesis does not cover, each with its verbatim quote.
3. **Report formats.** Full findings, Executive brief, IC memo or Evidence pack, or pick sections; export Markdown or PDF.
4. **Adjust with AI.** Rewrite the report for a reader ("shorter, for an IC partner"); a rewrite that adds a quote or changes a chart is refused. Undo restores the previous draft.
5. **Charts.** Claims by assessment and evidence by claim, on the Findings page and in the exported report.

## Audit trail

- Feedback that drove the scope: prof and team review after Demo 3 (reliable sentences, claims outside the thesis, custom exportable reports, auto-adjusting the report, visualization; multi-user editing deferred).
- App PRs: [#11 report export](https://github.com/OliviaY1/dilligence-agent/pull/11), alpha features on branch [`AlphaReleaseUpdate`](https://github.com/OliviaY1/dilligence-agent/tree/AlphaReleaseUpdate) **[PLACEHOLDER: PR link once opened]**.
- Issues: **[PLACEHOLDER: link the GitHub issues for each feedback item]**.

## Known gaps (next sprint)

Login and signed, expiring interview links (still not built since Demo 3); multiple users on one project; "add new claim to thesis" button.

## Sample data

Press **Load samples** on the home page to open the Maple Ridge Veterinary Group demo.

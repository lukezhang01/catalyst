# Architectural Rationale (Demo 4)

**Team:** catalyst
**Compared with:** Demo 3 (see [`../demo3/architectural-rationale.md`](../demo3/architectural-rationale.md)).
**Diagram:** [`evolved-topology.jpg`](evolved-topology.jpg). Blue boxes are new; orange ones cost money.

The hosting is unchanged (Cloudflare Worker frontend, one Render backend, Postgres). What evolved is the path from Claude's reply to what the associate reads: a **verification gate** now sits between the model and the screen, and a **report pipeline** turns verified findings into an exportable document.

## 1. A verification gate on every model reply

**What changed.** Claude now returns each rationale and summary as sentences, each listing the ids of the quotes (or claims) it rests on. `parseValidation` in `server/validation.ts` keeps a quote only if it appears verbatim in one interviewee turn, keeps a sentence only if at least one of its cited quotes survived, and forces "Insufficient evidence" on any claim left with no verified quote. Everything dropped is counted (`droppedQuotes`, `droppedSentences`) and reported in the methodology.

**Why.** Feedback asked that every AI sentence be reliable. Demo 3 only checked quotes; the prose around them was trusted. Asking the model to "be careful" is not a guarantee, but a deterministic filter is.

**Alternatives.** (a) A second model call to fact-check the first: doubles Opus cost and is still probabilistic. (b) Show uncited sentences with a warning: the associate would still paste them into an IC memo. Rejected both.

## 2. New claims share the same gate

Claims the thesis does not cover come back from the same validation call (no extra cost) and are kept only with a verified quote. Stored in `workspace.validation.newClaims`; no schema change.

## 3. Sentence sources get a column

`claims.rationale_sources jsonb` (migration `20261202000000_rationale_sources.sql`, applied on start by the Demo 3 runner). Sources are stored as **quote text**, not evidence indices: deleting a contact removes their evidence rows, which would shift indices and silently re-point citations. A sentence whose quotes are all gone is hidden rather than shown unsourced.

## 4. Report builder and charts in the browser

The report is Markdown built from verified data in the browser, with ten sections and four preset formats. Charts are ```` ```chart ```` blocks the renderer turns into escaped SVG, so they are editable as text, print to PDF, and need no chart library or image server. PDF export stays on the browser's print dialog (no server rendering cost).

## 5. "Adjust with AI" with an invented-content check

`POST /api/report-adjust` sends the draft and the instruction to Opus. Before the rewrite is returned, `inventedContent()` rejects it if it contains a quote not in the original or a changed chart. The associate can Undo any accepted rewrite.

**Alternative.** Let the model regenerate the report from raw findings: more flexible, but it would bypass the gate in section 1.

## Technical debt and remaining limits

- **Introduced:** the adjust check only catches quotes and charts; a rewrite could still reword a sentence's meaning or drop its `[n]` marker. Numbers are not checked.
- **Introduced:** old validation results (pre-Demo 4) have no sentence sources and are labelled "not source-checked" until re-run.
- **Carried over, not resolved:** no login, unsigned interview links, whole-project saves (last save wins, so no multi-user editing), live call sessions in memory.
- **Resolved:** report export (Demo 3 critical gap).
- Chart colours rely on red/green plus a legend and table; colour-blind readers depend on the legend.

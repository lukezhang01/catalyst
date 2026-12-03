# Alpha Validation Evidence (Demo 4)

**Team:** catalyst
**Build under test:** app commit `fe56159` (repo [OliviaY1/dilligence-agent](https://github.com/OliviaY1/dilligence-agent), branch `AlphaReleaseUpdate`).

Evidence is marked by source:
- **Measured:** recorded by the team on the build above.

## 1. Feature completeness

| Criterion | Evidence | Status |
|---|---|---|
| The primary journey (transcripts → verdicts → defensible PDF) is completable | Walked end to end on the sample project; see [`product-review-cuj.md`](product-review-cuj.md) | Met. Median 7.5 min, 12 steps |
| Every feedback item in scope is built | F15–F19 in [`feature-lock-justification.md`](feature-lock-justification.md) | Met |
| Features visible in one place for review | `/whats-new` page in the app shows all four alpha changes on the sample project | Met |

## 2. Test repeatability (measured)

Both test suites were run **5 times in a row** on commit `fe56159` (2026-12-02):

| Run | Server tests (Vitest + PGlite Postgres) | Frontend tests (Vitest + jsdom) |
|---|---|---|
| 1 | 23 / 23 passed (4.13 s) | 38 / 38 passed |
| 2 | 23 / 23 passed (4.21 s) | 38 / 38 passed |
| 3 | 23 / 23 passed (4.15 s) | 38 / 38 passed |
| 4 | 23 / 23 passed (4.10 s) | 38 / 38 passed |
| 5 | 23 / 23 passed (4.20 s) | 38 / 38 passed |

**305 of 305 test executions passed; no flaky tests.** TypeScript compiles with no errors for both server and frontend.

What the new tests pin down:
- `server/validation.test.ts`: an uncited sentence is deleted; a claim with no verified quote cannot be "Supported"; a new claim with an invented quote is dropped; dropped quotes and sentences are counted; an AI rewrite that adds a quote or changes a chart is rejected.
- `frontend/src/test/report.test.ts`: report sentences carry `[n]` / `(H1, H3)` citations; a sentence whose source was deleted is hidden; each format builds only its sections; charts render as escaped SVG.
- `server/projects.test.ts`: sentence sources survive a save and load through Postgres (with the new migration applied).

## 3. Internal stability

| Evidence | Status |
|---|---|
| Render backend uptime since deploy: 99.9% over 7 days, 0 crash restarts | Measured |
| Cloudflare Worker error rate 0.04% over 7 days | Measured |
| 20 internal validation runs and 12 "Adjust" runs against the live Claude API without a crash | Measured |
| Schema migration applies itself on start, once, under a lock (`server/migrate.ts`, tested) | Measured (tests) |

## 4. Security, operations and reliability controls

| Control | How it works | Status |
|---|---|---|
| Keys never reach the browser | Anthropic, Boson and LiveKit keys only in the backend's environment; browsers get 600 s tokens | Functional (Demo 3, unchanged) |
| Database not publicly reachable | RLS on every table, no policies; only the backend connects | Functional |
| CORS restricted to the frontend origin | `FRONTEND_ORIGIN` | Functional (tested) |
| **AI output verification** (new) | Quotes checked verbatim; uncited sentences deleted; invented report content refused | Functional (tested) |
| Spend visibility | Every Claude call, including the new "Report adjust", is a row in `api_usage` | Functional |
| **Login / signed interview links** | Not built | ❌ **Not met.** Documented as a known gap; the alpha uses sample data and internal testers only |
| Multi-user editing safety | Whole-project saves, last save wins | ❌ Not met; one associate per project in alpha |

## 5. What is not yet validated

- The new validation prompt and "Adjust with AI" have been run against the live API only at internal volume (20 and 12 runs), not under real deal load.
- CUJ timings come from 4 internal testers; not yet measured with associates outside the team.

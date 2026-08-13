# SLOP PRD — Addendum

This addendum holds the technical depth, mechanism decisions, and rejected alternatives that belong to downstream work — architecture, solution design, UX spec — rather than to the PRD narrative. Companion to `prd.md`; FR references point back to it.

---

## A1. Stack

Carried forward from `CLAUDE-CONTEXT.md` §5 unless a row is marked *changed* or *added*.

| Piece | Pick | Why |
|---|---|---|
| Language | TypeScript / Node | One language for pipeline and UI |
| Framework | Next.js (App Router) | UI and server logic in one |
| Styling | Tailwind CSS | Already in the scaffold |
| Components | shadcn/ui | Copy-in components, no lock-in |
| Database | **Hosted SQLite / libSQL (Turso)** — *changed* | Was local `better-sqlite3`; a shared store is required by FR-33 |
| ORM | Drizzle | Type-safe; the libSQL driver swap is why this change is cheap |
| Auth | **Google OAuth + Allowlist** — *added* | FR-32 |
| LLM | Anthropic SDK (`@anthropic-ai/sdk`) | `CLAUDE-CONTEXT.md` §5 names **Haiku 4.5** for bulk grunt work (query planning, relevance scoring) and **Sonnet 5** for email drafting. Treat as the stated intent, then verify — see the drift note below |
| Local search | Google Places API | Text Search + Nearby Search for local-by-category |
| Web search | Tavily or Brave Search API | National brands, engineering firms |
| Cheap scrape | `fetch` + Cheerio + regex | Preview pass (FR-11) |
| Deep scrape | Playwright (chromium) | Contact Hunt escalation only (FR-22) |
| Stage execution | **Server-invoked, in-app** — *changed* | Was `npx tsx` scripts (FR-5) |

**Model and API details drift.** Verify current model names, pricing, and SDK usage at <https://docs.claude.com/en/api/overview> rather than trusting memory. The instruction in the source is *verify*, not *omit* — pick the named models unless the docs say otherwise. Constrain output with the tool-use / structured-output API so the model returns clean JSON — a query list, a relevance score — instead of prose that needs parsing (FR-7, FR-12).

### UI data flow (from `CLAUDE-CONTEXT.md` §8 — snooze replaced by release)

Use **server components** to read Leads and **server actions** for mutations (accept, reject, release, approve). Two explicit prohibitions come with this and survive the move to a hosted store:

- **No hand-built REST layer.**
- **No client-side data-fetching library.**

The mutation calls the action, revalidates, done. This is the constraint most at risk under the shared-store deviation — the moment data is remote, the reflex is to reach for a fetching library, and that reflex should be resisted. It also interacts with FR-19: optimistic clearing on a shared store needs a reconciliation path (see §A8), not a client cache.

### Project layout (from `CLAUDE-CONTEXT.md` §6)

```
sponsor-tool/
├── context/team.md          ← the context store (hand-written, FR-1)
├── data/leads.db            ← local SQLite during development (gitignored)
├── drizzle.config.ts
└── src/
    ├── db/
    │   ├── schema.ts        ← the spine
    │   └── index.ts         ← db client
    ├── lib/
    │   ├── anthropic.ts     ← LLM client + prompt helpers
    │   ├── search.ts        ← Places + web search
    │   └── scrape.ts        ← fetch/Cheerio + Playwright escalation
    ├── pipeline/
    │   ├── discover.ts
    │   ├── preview.ts
    │   ├── hunt.ts
    │   └── draft.ts
    └── app/                 ← Next.js UI (the two human gates)
```

Changed from source: `data/leads.db` is a development convenience rather than the production store (see §A3), and `src/pipeline/*` modules are invoked by server actions rather than only by `npx tsx` (FR-5, §A4).

---

## A2. Data spine

Three tables: `leads` and `emails` per `CLAUDE-CONTEXT.md` §7 with the v1 changes applied, plus a new `members` table for identity. Contact fields stay **flat on the lead**; do not create a `contacts` table until Contact Hunt actually produces multiple candidates per company that all need keeping.

**Changes from the original schema:**

| Field | Change | Driver |
|---|---|---|
| `leads.status` | `snoozed` removed → `discovered \| accepted \| rejected` | Original intent not recalled; exit behavior never specified |
| `leads.ownerId` | **new**, nullable, FK to member | Claim on Accept (FR-16); nullable is what makes Release possible (FR-38) |
| `leads.acceptedAt` | **new**, nullable | SM-1 measurement, ownership audit, v2 team view |
| `leads.discoveryQuery` | **new** | Provenance (FR-35) |
| `leads.sourceRef` | **new** | Provenance — identifier from the originating API response (FR-35) |
| `leads.bucket` | **new**, nullable | Derived from the Search Plan; lets SM-4 be read per Bucket |
| `leads.previewBasis` | **new** | `fetched \| metadata` — whether Relevance came from a real page or a stub (FR-12) |
| `leads.contactSource` | **new** | `preview \| hunt \| manual` — distinguishes a human-asserted Contact from a found one (FR-25) |
| `emails.copiedAt` | **new**, nullable | Forced Resolution / Unresolved Queue (FR-31) |
| `emails.approvedAt` | **new**, nullable | Human Gate 2 (FR-37) |
| *members* | **new table** | Identity for ownership; Allowlist (FR-32) |

`emails.status` stays `drafted | approved | sent | replied` — neither deferral nor kill adds an enum value. A deferred email is one with `copiedAt` set and status still `approved`; that pair *is* the Unresolved Queue. A killed Draft (FR-37) deletes the `emails` row rather than occupying a status; the Lead stays `accepted` and owned and can be drafted again. Keeps the state machine in `CLAUDE-CONTEXT.md` §7 intact.

**The `approved` state must be reachable.** In the first draft of this PRD it was not — nothing moved a Draft out of `drafted`, which made the Unresolved Queue defined in terms of a state no code path could produce, and left INV-5's second gate unenforceable. FR-37 closes that. The full Draft lifecycle:

```
    ┌───────────── edit (FR-37) ─────────────┐
    ▼                                        │
drafted ──approve (FR-37)──► approved ───────┤
   │                            │
   │                            ├──copy + mark sent (FR-31)──► sent ──mark replied (optional)──► replied
   │                            │
   │                            └──copy + defer (FR-31)──► approved + copiedAt   [Unresolved Queue]
   │
   └──kill (FR-37)──► Draft discarded; Lead stays accepted and owned
```

**Lead lifecycle**, including the reversals added at review. Note that Release and Takeover are *different* transitions — Release returns a Lead to `discovered`, while Takeover only changes the Owner:

```
    ┌──────────── release (FR-38) ────────────┐
    ▼                                         │
discovered ──accept A/F (FR-15, FR-16)──► accepted ──draft (FR-26)──► [Draft lifecycle above]
    │                                         │
    │                                         ├──undo (FR-18)──► prior state restored, hunt cancelled (FR-36)
    │                                         │
    │                                         └──takeover (FR-39)──► new Owner, Status stays accepted
    │
    └──reject R (FR-17)──► rejected   [Graveyard — permanent, INV-4; only undo (FR-18) reverses it]
```

Schema changes ship via `npx drizzle-kit push` — no migration files. Reconsider once the store is shared and live, since a bad push now costs other Members' data, not only the maintainer's.

Env: `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GOOGLE_MAPS_API_KEY`, plus Google OAuth credentials and the libSQL connection URL and token. Held server-side (FR-5), never per-Member.

---

## A3. Why hosted SQLite rather than Postgres

**Chosen: libSQL / Turso.**

- Keeps SQLite semantics and the Drizzle setup already specified; the change is a driver swap, which is exactly the escape hatch `CLAUDE-CONTEXT.md` §5 anticipated ("swaps to Postgres later by changing the driver").
- No server to operate. `CLAUDE-CONTEXT.md` §11 reads, in part, *"Do not add: … a Postgres server … or a cloud deploy."* This choice **breaks that rule**, and the honest framing is that the rule was overturned, not satisfied. What the choice preserves is the rule's *purpose* — no database process to run, patch, or back up — which is the part that actually kills solo tools. Do not cite §11 as permitting this; cite `prd.md` §12 as overturning it.
- ~1000 rows and a handful of concurrent users sit well inside what a single hosted SQLite instance handles.

**Rejected — hosted Postgres (Neon / Supabase).** Works, and Supabase would hand over auth for free. Rejected as heavier than the problem: a full relational server for ~1000 rows imports connection pooling, a second dialect, and a heavier local-dev story to solve a sharing problem that libSQL already solves. Reconsider if the team ever needs row-level security or a second app against the same data.

**Rejected — local SQLite plus a sync or export step.** Preserves local-first exactly. Rejected because sync is real engineering, and — more decisively — collisions would resolve *late*. Two Members could both work a company for days before a sync revealed it. The whole point of sharing is that Claim on Accept is immediate (FR-16).

---

## A4. Stage execution

Every stage is in-app (FR-5), which is the largest structural change from the original CLI design.

- **Not a job queue.** `CLAUDE-CONTEXT.md` §11 forbids BullMQ/Redis, and it is right at this scale: a handful of users triggering runs measured in seconds-to-minutes does not need a broker. Server actions plus a persisted run record are sufficient.
- **Resumability is a read concern, not a queue concern** (`prd.md` §9). The run writes its state; the client polls or subscribes. A Member navigating away loses a view, not a run.
- **Idempotency matters more than it did locally.** A double-clicked Discovery button must not double-charge the search API. Guard at the run level.
- The `src/pipeline/*` modules stay callable from a CLI for the maintainer's own use and for debugging. The CLI is no longer the member path but it is not deleted.

---

## A5. Contact Hunt escalation

Triggered automatically on acceptance and cancellable by undo (FR-36). Cheap path first, browser automation only when a page genuinely requires rendering (FR-22). Ladder, cheapest first:

0. **Whatever Preview already retained** (FR-11). If the cheap pass extracted an email address from the homepage, start from it — do not re-fetch. This step exists because the first draft of this PRD dropped it and the ladder silently repeated work Preview had already done, against INV-2.
1. Homepage fetch + Cheerio: `mailto:` links, visible addresses.
2. Follow obvious contact/about/team paths on the same host.
3. Model extraction over fetched HTML for a name + role + address (this is extraction, not invention — the text must be on the page).
4. Playwright render, then repeat 1–3, only when the cheap fetch returns a shell.

**Confidence assignment:**

- `verified` — an email address confirmed by an operation beyond scraping. **The operation is not yet defined** (`prd.md` §13 Q5). Until it is, nothing writes `verified` — not the hunt, and not a Member by hand (FR-25). The enum value currently has no producer, which is a known and deliberate state, not an oversight.
- `found` — the email address appears literally on a page under the company's control.
- `guessed` — inferred from a pattern (`first.last@domain`). Common, useful, and frequently wrong. Never displayed like `found` (FR-29).
- `none` — nothing usable. Dead End (FR-24).

The `guessed`/`found` boundary is where INV-3 gets violated in practice. Bias toward the weaker label.

**No ground truth, ever.** Because INV-6 means SLOP never sends and never sees a bounce, no label can be validated after the fact. Confidence is a claim about evidence at extraction time and nothing downstream will ever correct it. That is the argument for the conservative bias, and for `contactSource` recording who asserted a Contact.

---

## A6. Team Context file

Location: `context/team.md` in the repository, read at runtime (FR-1).

Two shapes in one file, deliberately (FR-2). Structured facts feed the query planner; prose narrative feeds the email writer. From `CLAUDE-CONTEXT.md` §9, the file should carry:

- Identity — LSU TigerRacing, Formula SAE **Electric**, Louisiana State University, 12+ years, positioned as LSU's premier engineering team.
- Roster size, divisions, subteams.
- History and milestones — competition finishes, places gained, notable builds.
- 501(c)(3) status and the tax-deductibility framing.
- What a sponsor gets — the ROI story — and the ask tiers.
- Brand narrative as free text for the writer to riff on.
- **Bucket definitions and prospect criteria** — *added by `prd.md` FR-3*. Named categories with descriptions and examples of what makes a good prospect (FR-3).

Existing assets to draw on: the sponsorship packet (milestone blurbs, ROI page, purple/gold mockups) and the two cold-email template variants — one for recipients who know what FSAE is, one for those who don't. `knowsFsae` picks between them (FR-27).

**The soft/hard boundary.** Prose in this file is *soft* judgment — a model will occasionally override an instruction it finds a compelling reason to ignore. Anything that must never be violated is a code filter after the model returns (FR-4). Symptom to watch for: writing increasingly emphatic prohibitions into the markdown. That means the rule wanted to be code.

**This file is a single point of failure.** Every AI stage reads it, and nothing validates it. A vague or badly-edited context file degrades query planning, Relevance scoring, and Draft quality simultaneously and silently — no error, just worse output that nobody attributes to the file. `prd.md` §13 Q7 asks about the detectable symptom (Relevance collapsing to a narrow band). Worth pairing with the git history the repo-file decision preserves: when output degrades, diff the file.

---

## A7. Rejected alternatives

**Contact Hunt before curation.** Considered so that every card in the Deck would carry a confirmed contact — no dead swipes. Rejected: it inverts `CLAUDE-CONTEXT.md` §3 and §11 and spends Playwright sessions and model calls on the majority of leads that get rejected. Also considered and rejected: a middle path where a cheap contact pass gates entry to the Deck. The user chose the original ordering outright, which makes Dead Ends a normal outcome handled by FR-24/FR-25 rather than an edge case.

**Assigned lead pools per Member.** Discovery round-robins leads to specific Members; no overlap possible. Rejected in favor of Claim on Accept: a pool leaves a Member who runs dry unable to pull extra work, and it requires an assignment policy nobody has asked for.

**Shared-pool collision warnings instead of claiming.** Anyone accepts anything; the UI warns if someone else already took it. Rejected: least machinery, but it relies on people reading warnings during the fastest interaction in the app.

**Shared password plus name selection.** Simplest possible identity. Rejected: honor-system attribution, and anyone with the password reaches real people's contact data.

**Team Context in the database, edited in-app.** Truly shareable, matches flat roles. Rejected: loses git history on the most prompt-critical asset in the system, and one bad edit silently degrades every AI stage with no diff to look at. The repo-file cost — commit and redeploy to retune — was accepted knowingly.

**AI-guessed `knowsFsae`.** Free and scales. Rejected in favor of Member tagging during the swipe, reconciled with the one-keystroke rule via two accept keys (`A` / `F`).

**Batch-triggered Contact Hunt.** A "find contacts" button in Drafts, run over accepted Leads on demand. Rejected in favor of auto-on-accept (FR-36) because it adds a step between the Deck and the Draft and delays the flow UJ-1 depends on. The trade accepted: spend now happens without a Member confirming it, which is why `prd.md` §13 Q2 is the sharpest open question in the document.

**Permanent ownership.** The original claim-on-accept design had no release. Rejected after review: a student team turns over annually, so a graduating Owner's Leads would be permanently invisible to everyone — held by an account that can no longer sign in — and a misfired `A` on a deliberately fast screen would be unrecoverable after the undo window. FR-38 and FR-39 close both.

**Narrowing INV-1 to company existence.** The first draft read `CLAUDE-CONTEXT.md` §11's *"Do not let the AI be the source of company facts. Ever."* as a rule about company *names* only, which left FR-28's personalization hook free to invent a flattering detail about a real business. Rejected on review as a misreading — the source rule says facts, and an invented detail is precisely the reputational harm `prd.md` §10.1 names. Both FR-13 and FR-28 now require company claims to trace to retrieved text.

---

## A8. Design notes beyond the PRD

- **Two accept keys.** `A` = accept, `knowsFsae = false`. `F` = accept, `knowsFsae = true`. `R` = reject. This is what keeps FR-15 (one keystroke per decision) true while capturing the flag at the cheapest moment. `F` is deliberately the rarer case; `A` is the safe default per the error asymmetry in `prd.md` §4.4.
- **Confidence must not rely on color alone** (FR-29, `prd.md` §9). Purple and gold on a neutral base leave a limited signal palette, and this is the one place where the label carries information the Member needs before contacting a real business. Use shape or text alongside color.
- **Optimistic clear needs a reconciliation path.** FR-19 clears on keypress; a failed claim (FR-16, someone else got there first) must restore the card and say so. Optimism plus a shared store means the UI can be wrong in a way it never could locally.
- **Tabular figures for Relevance** so the score column aligns while scanning (`CLAUDE-CONTEXT.md` §8).

---

## A9. Open technical questions

Distinct from `prd.md` §13, which holds product questions.

1. **How is a Discovery run represented?** A row, an in-memory map, or something else — the answer determines whether FR-10's "navigate away and return" works across a server restart. The same answer governs Contact Hunt runs, which are now automatic (FR-36) and therefore more numerous.
2. **How is a Contact Hunt cancelled?** FR-36 requires undo to stop an in-flight hunt. Cooperative cancellation between a server action and a running Playwright session is the hardest concurrency requirement in the document, and the cheap alternative — a short delay before starting, so undo usually beats the launch — may be sufficient.
3. **`drizzle-kit push` against a live shared store.** Acceptable while it's one maintainer and one campaign; needs a decision before a second person can deploy, since a bad push now costs other people's data.
4. **Where does the app run?** Not specified. Constrains Playwright — some hosts make chromium painful or impossible, which would force Contact Hunt escalation onto a separate execution path.
5. **De-duplication key.** `prd.md` assumes normalized name + domain. Companies with no website, and companies whose places listing and web result disagree on name, are the cases to test.
6. **Rate-limit and backoff policy** for the scrape passes (`prd.md` §9), including what happens when a host blocks the app's egress IP — shared hosting means one blocked IP affects every Member at once, which was not true when this ran on a laptop.
7. **Optimistic clear vs. a shared store.** FR-19 clears on keypress; FR-16 says a simultaneous claim must resolve to exactly one Owner. The loser's UI has already cleared the card. Reconciliation is a real UI state, not an error toast.
8. **Backups.** `prd.md` §13 Q9 raises this as an ownership question; the technical half is unanswered. The Graveyard is the team's accumulated judgment across a season and is unrecoverable if lost.

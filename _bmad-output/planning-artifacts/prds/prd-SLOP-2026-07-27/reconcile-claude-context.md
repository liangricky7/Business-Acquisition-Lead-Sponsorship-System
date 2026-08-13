# Input Reconciliation — `CLAUDE-CONTEXT.md` → `prd.md` + `addendum.md`

**Source input:** `/Users/rickyliang/Documents/GitHub/SLOP/CLAUDE-CONTEXT.md` (11 sections)
**Derived artifacts:** `prd.md` (14 sections, FR-1…FR-34), `addendum.md` (A1…A9)
**Date:** 2026-07-29
**Method:** full read of all three; every documented deviation in `prd.md` §12 and `addendum.md` §A7 was checked before reporting. Deliberate, reasoned deviations are **not** reported as gaps — they are listed in the final section for completeness.

**Verdict:** coverage is high. All 11 source sections are represented and every locked decision is either carried or explicitly deviated-with-reason. The losses are concentrated in (a) the source's *rhetorical framing* — the two slogans that name the design's identity, both absent; (b) one substantive pipeline behavior silently dropped (Preview email extraction); (c) one structural promise the addendum does not keep (project layout / schema code); and (d) a guardrail that was reworded into a weaker one.

Severity: **HIGH** = changes what gets built or removes a load-bearing constraint · **MEDIUM** = loses reasoning, named facts, or force a downstream reader needs · **LOW** = texture/microcopy, recoverable from source.

---

## §1 — What this is

### 1.1 The core identity framing is gone: "pipeline with a data spine, not a magic email button" / "a lightweight CRM with an AI writer bolted on top" — **HIGH**

**Source (§1):**
> "**The most important framing:** this is a *pipeline with a data spine*, not a magic email button. A company enters as a raw name and crawls through stages until it exits as a drafted email. Underneath, it's a lightweight CRM (a memory of every company and its status) with an AI writer bolted on top."

The source flags this as *the most important framing* in the document. Neither artifact contains "data spine" in `prd.md` at all (only as the title of `addendum.md` §A2), nor "magic email button", nor the CRM-with-a-writer-bolted-on characterization.

`prd.md` §1 Vision substitutes a different metaphor — "SLOP collapses that grind into a triage deck… swipe them the way you'd swipe a dating app". The swipe deck is a genuine discovery output and belongs there, but it describes *one screen*, not the system. The source's point is that the store (memory of every company and its status) is the product and the email is the exit; the PRD's framing makes the deck the product and the store an implementation detail. That inversion is why the next item happens.

**Aggravating:** `prd.md` §6 Non-Goals states "**SLOP is not a CRM for existing sponsors.**" Read against the source this is compatible (prospect CRM ≠ sponsor-relationship CRM), but with the source's positive framing deleted, the only surviving CRM sentence in the PRD is a repudiation. A downstream architect reading only the PRD is told SLOP is *not* a CRM and is never told it *is* one.

**Where it should have landed:** `prd.md` §1 Vision, first or second paragraph — alongside or ahead of the triage-deck metaphor. Optionally reinforced in §5 as the framing that motivates INV-4 (the Graveyard is memory).

---

### 1.2 Usage cadence — "in bursts, during an outreach campaign" — **LOW**

**Source (§1):** "It runs locally on a laptop, in bursts, during an outreach campaign."

The "bursts / campaign" shape survives only obliquely (SM-3 "during a campaign", UJ-3 "between campaigns"). It is never stated as a usage assumption. It matters downstream: it is the reason no always-on availability, no background scheduling, and no idle-cost concern appear in §9 NFRs, and it bounds the §10.3 spend question ("per-campaign cap").

**Where it should have landed:** `prd.md` §9 Cross-Cutting NFRs or §14 Assumptions Index — "usage is episodic, in campaign bursts, not continuous."

---

## §2 — The governing principle

### 2.1 The governing principle's *name* is absent from both artifacts — **HIGH**

**Source (§2), the section heading and its one-line thesis:**
> "## 2. The governing principle (do not violate this)
> **AI at the edges, reliable machinery in the middle.**"

Grep confirms: `"AI at the edges"` appears **0 times in `prd.md` and 0 times in `addendum.md`.**

The *content* survives well — INV-1 (Provenance) states the rule, FR-7/FR-8 make it testable, and `prd.md` §1 ¶3 restates it in prose ("the AI plans the searching and does the writing, but real APIs do the finding"). What is lost is the compressed, quotable form and the architectural shape it encodes: AI at the *front edge* (planning) and the *back edge* (scoring/writing), machinery in the *middle* (finding). INV-1 asserts the prohibition without conveying the topology, so a reader gets the rule but not the mental model that lets them apply it to a stage nobody has specified yet.

Also lost: the parenthetical imperative "(do not violate this)" — the strongest instruction in the source document. `prd.md` §5 preamble does compensate partially ("These are not preferences. They are the constraints the system exists to enforce, and every feature above is subordinate to them"), which is good, but the phrase is attached to six invariants rather than to the one principle the source ranks above everything.

**Where it should have landed:** `prd.md` §5, as the header/preamble to the invariants — the six INVs are *derivations* of it. Also viable in §1.

---

### 2.2 The reasoning for *why* the AI sits at the edges is reduced to an example — **MEDIUM**

**Source (§2):**
> "A language model is a great *writer* and a decent *judge of text*. It is **not a database and not a search engine**. Ask it for 'machine shops in Baton Rouge' and it will invent plausible companies with fake addresses. That's hallucination, and emailing a hallucinated company is the failure mode this whole design exists to prevent."

`prd.md` §1 keeps the Baton Rouge example and the consequence, which is the strongest half. What it drops is the capability model that generates the rule: **writer = good, judge of text = adequate, database = no, search engine = no.** That four-way classification is what tells a future implementer where a *new* AI call is allowed. Without it, INV-1 reads as a single-purpose prohibition about company names rather than a general placement rule.

Also dropped: the word "hallucination" as the named failure mode (`prd.md` uses "hallucinated" as an adjective twice but never names the class), and "decent judge of text" — which is the actual license under which Preview scoring (FR-12) and Contact extraction (FR-23) operate. Those two FRs currently have no stated justification for why AI is permitted there when it is forbidden in Discovery.

**Where it should have landed:** `prd.md` §5 INV-1, as the rationale sentence; the "judge of text" clause specifically as the warrant for FR-12 and the extraction step in FR-22/A5 step 3.

---

## §3 — The flow

### 3.1 Preview's email extraction was dropped from the pipeline — **HIGH**

**Source (§3, stage table):**
> "**Preview** | Cheap pass on every raw lead: fetch site, parse HTML, **regex any listed email**, note category + one-line 'why relevant.' Just enough to be judged."

(Repeated in `CLAUDE.md`: "cheap pass on every raw lead (fetch site, **regex email**, category + one-line 'why relevant')".)

`prd.md` §4.3 Preview: "Fetch the site, parse the HTML, determine a category, and produce a Relevance score and a one-line Why Relevant." FR-11, FR-12, FR-13 — **no mention of email extraction anywhere.** `addendum.md` §A1 retains the stack row "`fetch` + Cheerio + regex" but never says what the regex is *for*, so the mechanism survives with its purpose deleted.

This is not textural — it changes the build. Consequences:
- A `mailto:` sitting in plain HTML on the homepage is fetched, discarded, and then re-fetched later by Contact Hunt (A5 ladder step 1 is *the identical operation*). The cheap pass throws away the exact artifact the expensive pass exists to find. That is a direct efficiency loss against **INV-2 (cheap before expensive)** — the invariant the PRD names as "the system's cost architecture, not an optimization."
- SM-5 (Contact coverage) is measured on Contact Hunt alone; some coverage was already free at Preview.
- It removes a signal the Deck could show (does this company publish an email at all?), which is judgement-relevant at swipe time.

Not listed in `prd.md` §12 and not in `addendum.md` §A7. Nothing in `.memlog.md` records a decision to drop it. This is an undocumented silent loss.

**Where it should have landed:** a consequence bullet under FR-11 (Preview stores any email found by regex, with Confidence `found`), plus a note in A5 that the ladder starts from whatever Preview already captured. Note the design question it raises: a Preview-found email arriving before curation does *not* violate INV-2 (it's the cheap pass, not the hunt), so this is safe to restore.

---

### 3.2 The "~80%" rejection figure is gone — **MEDIUM**

**Source (§3):** "Running it on a noisy pre-curation list wastes effort on the **~80%** that get rejected."

`prd.md` §4.5: "the great majority of Leads are rejected". The qualitative claim survives; the number does not, in either artifact (grep: `80%` → 0 hits in both).

It is load-bearing in two places the PRD leaves unanchored:
- **SM-4 (Deck acceptance rate)** has no expected value. The source supplies one: ~20% accept is *normal*, not a failure. Without it, SM-4's guidance ("a rate near zero means the Buckets need retuning") has no calibration — is 15% near zero?
- It sizes the cost argument for INV-2 (you are avoiding ~4 wasted hunts per 5 leads) and the throughput math in UJ-1 (8 accepts / 20 cards is 40%, *double* the source's baseline — an unremarked inconsistency between the source figure and the PRD's own journey).

**Where it should have landed:** `prd.md` §8 SM-4 as a baseline expectation, and §4.5 Contact Hunt description.

---

### 3.3 CAN-SPAM is never named — **MEDIUM**

**Source (§3):** "bulk-sending from an app wrecks email deliverability and runs into anti-spam law (**CAN-SPAM**)."

Grep: `CAN-SPAM` → 0 hits in `prd.md`, 0 in `addendum.md`. `prd.md` §10.1 says only "**Bulk-sending law.** Manual sending from a Member's own Gmail is the compliance strategy… building automated sending would pull SLOP into obligations it currently has none of."

The reasoning is intact and the guardrail holds. What is lost is the one named, checkable legal fact in the source — the thing a future reader would search for to determine whether a proposed change (a send button, a scheduler, an unsubscribe link) actually crosses the line. §10.1's own closing sentence, "Any future change here requires a deliberate compliance review," is precisely the moment the statute name is needed and is missing.

**Where it should have landed:** `prd.md` §10.1, first bullet.

---

### 3.4 "Deliberately a black box" — force preserved, but the PRD adds instrumentation around send without noting it — **MEDIUM**

**Source (§3, stage table):** "**Send** | User copy-pastes into Gmail and sends manually. **Deliberately a black box.**"

Grep: `black box` → 0 hits in both artifacts. The *intent* — no automated sending, no visibility into the send — is well preserved (INV-6, §6 Non-Goals, §10.1).

But FR-31 introduces **forced Resolution** and the **Unresolved Queue**: after a copy, the Member *must* mark sent or explicitly defer, and `emails.copiedAt` is recorded (A2). That is deliberate bookkeeping wrapped around the exact boundary the source declared opaque. It is a good decision (memlog: "No silent drop"), it is well-motivated in §4.7, and it does not violate INV-6 — but it *is* a divergence from "deliberately a black box" and appears in neither §12 nor A7.

Not a gap in the design; a gap in the divergence ledger. A reader holding the source will notice tracking where the source said there would be none, and find no note explaining it.

**Where it should have landed:** a row in `prd.md` §12 — "§3 send is 'deliberately a black box' → the *transmission* stays opaque, but the *disposition* is tracked (FR-31), because a copied-and-forgotten draft means nobody knows whether the company was contacted."

---

## §4 — Locked decisions

**No undocumented gaps.** All six locked decisions are accounted for:

| Source decision | Disposition | Status |
|---|---|---|
| Single user / no multi-tenancy | Deviated → shared workspace | Documented, §12 row 1; reason holds (a shared Graveyard is only collective knowledge if the store is shared) |
| Team context = one hand-written markdown file | Carried | FR-1, A6 |
| No vector DB / RAG / embeddings, with rationale | Carried **with** rationale | §6 Non-Goals — "The Team Context is one file that fits in a prompt. That tooling addresses thousands of pages." Faithful |
| Sending = copy-paste | Carried | INV-6, FR-30 |
| Drafting = explicit selection | Carried | FR-26, with the source's rationale extended (spending money + training the Member to skim) |
| Local-first, no cloud deploy | Deviated → deployed | Documented, §12 row 2 + A3; reason holds |

---

## §5 — Stack

### 5.1 Named models — "Haiku 4.5" and "Sonnet 5" — generalized away — **MEDIUM**

**Source (§5 stack table):**
> "| LLM | Anthropic SDK (`@anthropic-ai/sdk`) | **Haiku 4.5** for bulk grunt work (query planning, relevance scoring); **Sonnet 5** for email drafting |"

`addendum.md` §A1: "Anthropic SDK | Small fast model for query planning and Preview scoring; stronger model for Draft writing". `prd.md` §10.3: "a small fast model for bulk work… a stronger model for Draft writing". Grep: `Haiku` → 0, `Sonnet` → 0 in both.

The **tiering** survives, correctly. What is lost is the concrete starting point. `addendum.md` is explicitly the technical companion — the place where "which model" belongs — and it substitutes an abstraction for two named facts that were in hand.

The plausible defense is the source's own next line ("Model / API details drift. Verify current model names… rather than trusting memory"), which `addendum.md` faithfully carries. But that instruction says *verify*, not *omit* — it presumes a named default to verify against. Also dropped: the package name `@anthropic-ai/sdk`.

**Where it should have landed:** `addendum.md` §A1 LLM row — "Haiku 4.5 (bulk: query planning, Preview scoring) / Sonnet 5 (Draft writing) — verify current names at docs.claude.com before implementing."

### 5.2 Remaining stack rows — clean

Google Places (Text Search + Nearby Search), Tavily/Brave, fetch+Cheerio+regex, Playwright/chromium, TypeScript/Node, Next.js App Router, Tailwind, shadcn/ui, Drizzle (with the "swaps to Postgres by changing the driver" clause reused as the justification in A3), structured-output instruction, docs.claude.com verification note — all present in `addendum.md` §A1/§A2. The two changed rows (database, stage execution) are marked *changed* with drivers. Good.

---

## §6 — Project layout

### 6.1 The project layout is dropped entirely, and `prd.md` §0 promises it lives in the addendum — **HIGH**

**Source (§6)** gives a complete file tree:
```
context/team.md · data/leads.db (gitignored) · drizzle.config.ts
src/db/{schema.ts ← the spine, index.ts ← db client}
src/lib/{anthropic.ts ← LLM client + prompt helpers, search.ts ← Places + web search,
         scrape.ts ← fetch/Cheerio + Playwright escalation}
src/pipeline/{discover.ts, preview.ts, hunt.ts, draft.ts}
src/app/ ← Next.js UI (the two human gates)
```

Grep: `src/db` → 0 hits in both. `src/lib` → 0. `drizzle.config` → 0. `leads.db` → 0. Only `src/pipeline/*` survives, in one passing sentence in A4 ("The `src/pipeline/*` modules stay callable from a CLI").

**This is a broken internal promise, not just an omission.** `prd.md` §0 Document Purpose states:

> "Technology choices, **schema code**, **project layout**, and rejected alternatives live in `addendum.md` — this document states capabilities, not mechanisms."

`addendum.md` has **no project-layout section** and **no schema code**. A2 "Data spine" is a *delta table* (five changed/added fields) that points back at `CLAUDE-CONTEXT.md` §7 for the actual definition. So a downstream reader following §0's instruction lands on neither artifact having the content, and must go back to the source — which defeats the stated purpose of the split.

The delta-table approach for the schema is defensible on its own (it is precise and avoids duplicating a definition that hasn't changed) **provided §0 doesn't claim otherwise**. The layout has no such defense — it is simply absent.

**Where it should have landed:** a new `addendum.md` section (A2.5 or A10) carrying the tree with the hosting-driven adjustments applied (`data/leads.db` → libSQL connection; `src/app/` grows auth routes and run-status endpoints; the `.env.local` file becomes server-side config). Alternatively, correct `prd.md` §0 to stop promising it.

### 6.2 `.env.local` as the named file — **LOW**

**Source (§6):** "Env vars live in `.env.local`: `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GOOGLE_MAPS_API_KEY`."

All three variable names survive in `addendum.md` §A2, plus the added OAuth and libSQL credentials. The filename `.env.local` is dropped — largely moot under hosted deployment (A2 correctly says "Held server-side… never per-Member"), but it remains the local-dev/CLI path that A4 explicitly preserves ("The CLI is no longer the member path but it is not deleted"). Worth one clause.

### 6.3 `npx drizzle-kit push`, no migration files — carried, and improved

Present in `addendum.md` §A2, with an added caveat ("a bad push now costs other people's data") and escalated to A9 Q2. This is a *gain*, correctly derived from the hosting deviation.

---

## §7 — Data model

### 7.1 Schema code not reproduced — see §6.1 — **HIGH (same finding)**

Covered above. The specific consequence for §7 is that the addendum's change table names five deltas but a reader cannot see the base they apply to without opening the source.

### 7.2 `source` enum values `'places' | 'web'` — **LOW**

**Source (§7):** `source: text('source'), // 'places' | 'web'`

FR-8's consequence reads "Each resulting Lead records which source produced it" — the field survives, the two permitted values do not appear anywhere in either artifact. Minor, but this is exactly the enum-level detail the addendum's delta table format was designed to preserve, and it is the field that makes SM-2 (provenance integrity, 100% traceable to a real API) auditable.

### 7.3 `leads.createdAt` — **LOW**

Present in source schema, unmentioned in the delta table or the FRs. Presumed carried (the table lists only *changes*), but `leads.acceptedAt` was added as a new field for "ownership audit" while the existing `createdAt` — the field that makes "Leads discovered this campaign" answerable — goes unremarked.

### 7.4 State machine, permanent rejection, de-dup-regardless-of-status, no-contacts-table — all faithfully carried

Glossary + INV-4 + FR-9 + FR-17 + §7.2 Out of Scope. The "not before" force on the contacts table is preserved verbatim in `addendum.md` §A2 and `prd.md` §7.2. Good.

---

## §8 — Frontend spec

### 8.1 The server-components / server-actions directive and its two explicit prohibitions are gone — **HIGH**

**Source (§8), stated before either screen and applying to both:**
> "Use **server components** to read leads, and **server actions** for mutations (accept/reject/snooze/approve). There's **no need for a hand-built REST layer or a client-side data-fetching library** — the mutation calls the action, revalidates, done."

Grep: `server component` → 0 hits in both. `server action` → 1 hit, in `addendum.md` §A4 — and that hit is about *stage execution*, not UI data flow: "Server actions plus a persisted run record are sufficient" (an argument against a job queue). The **reads-via-server-components** half is absent, and both prohibitions — no hand-built REST layer, no client-side data-fetching library (React Query / SWR / tRPC) — are absent.

This is a "Do NOT" from the source whose force reached zero. It is directly load-bearing for the architecture document that follows this PRD: without it, the default instinct for a shared multi-user app with optimistic updates (FR-19) and a reconciliation path (A8) is exactly the client-side data-fetching library the source forbids. And the shared-store deviation makes that instinct *stronger* than it was locally, so this is the moment the constraint most needed restating.

`addendum.md` §A8 discusses optimistic clear and its failure path in detail but never says through what mechanism the mutation travels.

**Where it should have landed:** `addendum.md` §A1 as a stack row ("Data flow | Server components for reads, server actions for mutations | No REST layer, no client-side fetching library — `CLAUDE-CONTEXT.md` §8"), and/or §A8 Design notes.

### 8.2 Empty-state microcopy and its intent — **LOW**

**Source (§8):** "Empty state = an invitation to act ('No leads to review. Run discover to find more.'), **not a shrug.**"

FR-20 keeps the behavior ("The empty state offers running Discovery, with the trigger present on the same screen") — good, and arguably stronger since it requires the trigger on-screen. Dropped: the exact copy and the "not a shrug" contrast that tells a designer what *tone* to avoid. Grep: `shrug` → 0, `No leads to review` → 0.

### 8.3 Type rationale — **LOW**

**Source (§8):** "one clean utility face. Tabular figures for the relevance score so columns align. **Type here is a delivery vehicle; that's correct for this brief.**"

`prd.md` §11 keeps the first two sentences verbatim in effect. The third — the explicit permission that unexpressive typography is *right* here, not a shortfall — is dropped. It is the sentence that stops a designer from "improving" the type later.

### 8.4 The rest of §8 — faithfully carried, several parts strengthened

- Curate card fields (name, category, website link, whyRelevant, relevance, source) — all six in §4.4. ✓
- "This screen lives or dies on speed" — carried nearly verbatim into §4.4 and elevated into a §9 NFR ("the one surface where perceived latency is a functional requirement, not polish"). **Strengthened.** ✓
- One keystroke / no confirm dialogs / no modals in the hot path / show shortcuts in UI — FR-15. ✓
- Undo, not confirmation — FR-18. ✓
- Optimistic clear — FR-19, plus a reconciliation path in A8 that the source did not need. **Strengthened.** ✓
- Dense list, "working tool, not a marketing page" — §11. ✓
- Confidence visibly labeled, "a guessed email must never look like a verified one", explicitly tied to confidence-over-certainty — FR-29 + INV-3 linkage. Carried with the linkage intact, plus "by more than color alone" added. **Strengthened.** ✓
- Dead ends flagged not hidden — FR-24, FR-29. ✓
- Copy to clipboard as primary action = "the whole send story" — FR-30. ✓
- "Buttons say what happens… An action keeps the same name through the whole flow" — FR-30, verbatim examples retained. ✓
- Design direction: internal power tool, email client / ticket queue, "restraint is the brief", no hero/gradients/decorative animation, purple+gold as accents and state signals only, "do not wash the UI in purple", calm background so signals read, structure encodes meaning, motion only where it does work, visible focus + reduced motion, mobile a non-goal — **all present in `prd.md` §11 and §9**, mostly verbatim. This section reconciles best of any in the source. ✓

---

## §9 — Team context

**No gaps.** `addendum.md` §A6 reproduces every bullet, including the specifics: LSU TigerRacing / Formula SAE **Electric** / Louisiana State University, 12+ years, "LSU's premier engineering team", roster size and divisions, competition finishes and places gained, **501(c)(3)** status and tax-deductibility framing, ROI story and ask tiers, brand narrative as free text.

The two-shapes argument is carried with its reasoning intact in *both* artifacts (`prd.md` §4.1 and A6): structured facts for the query planner ("electric, Louisiana, motorsport, engineering recruiting" — the source's own example list survives verbatim in §4.1), prose for the writer "to make it sing" → "something with a voice". One shape can't serve both. ✓

Existing assets carried: sponsorship packet (milestone blurbs, ROI page, purple/gold mockups) and the two cold-email template variants keyed by `knowsFsae`. `prd.md` §14 correctly registers the assumption that these exist and need adaptation rather than authoring. ✓

**Addition, correctly marked:** Bucket definitions and prospect criteria, flagged "*added in this PRD*" in A6. Properly attributed.

---

## §10 — Open decision

### 10.1 The source's open decision is answered but not recorded as answered — **LOW (traceability)**

**Source (§10):** "When the deep hunt finds **nothing solid** for an accepted lead… Options: drop the lead, draft to the general inbox anyway, or flag it for manual hunting. **Ask the user before implementing a behavior here.**"

It *was* asked and answered — `.memlog.md` line 8: "§10 resolved: dead-end leads are FLAGGED FOR MANUAL HUNTING… hunt node stays simple." The answer is fully realized: FR-24, FR-25, UJ-2, the Dead End glossary entry, and A5's `none` rung.

But neither `prd.md` §12 nor §13 records that the source's single open question was closed, or how. A reader reconciling source against PRD sees an explicit "ask the user" instruction and no acknowledgement that it happened. Also unrecorded: the source's note that this choice "sizes how sophisticated the hunt node needs to be" — and the answer chosen deliberately keeps it *simple*, which is a real constraint on A5's escalation ladder that A5 never states.

**Where it should have landed:** one line in §12 or a resolved-questions note in §13; and one clause in A5 ("the ladder stays short by decision — dead ends are an accepted outcome, so the hunt does not escalate beyond step 4").

Note the PRD does something better than the source anticipated: because curation precedes the hunt, dead ends become a *primary path* rather than an edge case (memlog line 24), which is why FR-25 (manual contact entry) exists. That elevation is well captured in §4.5 and UJ-2.

---

## §11 — Do NOT

### 11.1 The closing maxim is absent — "Add complexity only when a real need shows up — never in anticipation" — **MEDIUM**

**Source (§11, final line of the document):**
> "Add complexity only when a real need shows up — never in anticipation."

Grep: `anticipation` → 0 hits in `prd.md`, 0 in `addendum.md`.

This is the document's last sentence and its most general rule — repeated verbatim as the closing line of `CLAUDE.md`, i.e. the source treats it as standing policy, not a one-off remark. It is the meta-rule that governs every decision the PRD *doesn't* cover, which is precisely what a PRD handed to downstream architecture and epic work needs.

Its absence is felt at the specific points where the artifacts add machinery: A4's idempotency guard, A9's five open technical questions, §7.2's deferral list. Those are all defensible, and §7.2 is disciplined — but nothing states the principle they are being judged against.

**Where it should have landed:** `prd.md` §5 (after the invariants) or §10 Constraints and Guardrails, as a standing rule.

### 11.2 The rationale for the no-heavy-infrastructure list is flattened — **MEDIUM**

**Source (§11):**
> "Do not add: Docker, Kubernetes, microservices, a job queue (BullMQ/Redis), a Postgres server, a vector database, or a cloud deploy. None are needed at this scale, **and reaching for them is how solo tools die before shipping.**"

`prd.md` §6: "**No Docker, Kubernetes, microservices, job queue, or self-managed database server.** None are warranted at ~1000 rows and a handful of users."

The first half of the reason survives (and is sharpened with a number). The second half — the *stated failure mode*, that over-engineering is what kills tools like this before they ship — is gone from both artifacts. Grep: `solo tool` → 0.

That clause is the one that does the work. "Not warranted at this scale" invites the reply "but it's only a little extra." "This is how these projects die" does not. The source states a **risk**; the PRD states a **sizing judgment**. `addendum.md` §A4 preserves the reasoning for the job-queue case specifically ("it is right at this scale") but likewise without the risk framing.

**Where it should have landed:** `prd.md` §6, appended to that bullet.

### 11.3 The prohibition was reworded from "a Postgres server" to "self-managed database server" — which *widens the permitted set* — **MEDIUM**

**Source (§11):** "Do not add: … **a Postgres server** …"
**`prd.md` §6:** "No Docker, Kubernetes, microservices, job queue, or **self-managed database server**."
**`addendum.md` §A3:** "`CLAUDE-CONTEXT.md` §11 forbids a **self-managed** database server, and this respects the spirit of that: the prohibition is about operational burden, not about SQL dialect."

The rewording is not neutral. The source forbids *a Postgres server*, full stop. The restatement forbids only a *self-managed* one — which **permits hosted Postgres (Neon, Supabase)**, a thing the source's plain text rules out.

Three observations:

1. **The reading is defensible but it is an interpretation, presented as a quotation.** A3 attributes "forbids a self-managed database server" to §11 as though that were the text. §11 does not say "self-managed". The interpretation (burden, not dialect) is reasonable and consistent with the source's overall instinct — but it should be marked as an interpretation, not a citation.
2. **No harm today.** A3 independently rejects hosted Postgres on its own merits ("heavier than the problem… imports connection pooling, a second dialect, and a heavier local-dev story"), and that reasoning holds. The chosen answer, libSQL/Turso, genuinely is the smallest deviation.
3. **The guardrail is weaker going forward.** A future reader hitting friction with libSQL will find, in the PRD's own Non-Goals, a prohibition that Neon satisfies. The source's blanket bar would have forced the conversation; the restatement does not.

This sits in the "documented deviation whose stated reason doesn't fully hold up" category the reconciliation was asked to catch — the *decision* holds up, the *citation* does not.

**Where it should have landed:** `prd.md` §6 should quote the original ("no Postgres server") and let §12/A3 carry the reasoned exception; `addendum.md` §A3 should say "reads §11's prohibition as being about operational burden rather than SQL dialect" instead of asserting §11 says "self-managed".

### 11.4 The remaining six prohibitions — carried

| Source prohibition | Disposition |
|---|---|
| AI as source of company facts. **Ever.** | INV-1 + FR-7 + SM-2. Force fully preserved ("Anything that cannot be traced is a defect, not a metric miss"). ✓ |
| Automated email sending | INV-6 + §6 + §10.1. **Strengthened** (§6 enumerates SMTP, Gmail API send, scheduling, sequences, follow-up automation). ✓ |
| Heavy infrastructure | Carried; see 11.2 and 11.3. Note `BullMQ/Redis` specificity survives only in A4, not in `prd.md` §6. |
| Deep hunt before curation | Carried and explicitly re-litigated: `prd.md` §12 closing note + A7 first entry. This was actively challenged during discovery and the source won. ✓ |
| Guessed ≠ verified | INV-3 + FR-23 + FR-29 + SM-C2 + A5's "Bias toward the weaker label." **Strengthened.** ✓ |
| No contacts table until actually needed | §7.2 + A2, "not before" force retained. ✓ |
| Don't design the UI like a marketing page | §11, verbatim spirit. ✓ |

---

## Documented deviations — verified, not reported as gaps

Checked against `prd.md` §12 and `addendum.md` §A7. Each is recorded with a reason, and each reason holds:

| Deviation | Reason given | Holds? |
|---|---|---|
| Single user → shared workspace (§4) | Team deliverable; shared Graveyard + collision prevention require a shared store | ✓ Yes. Follows from a stakes change recorded in memlog line 20–21 |
| Local file → hosted store; app deployed (§11) | Direct consequence of sharing; mitigated by keeping SQLite semantics | ✓ Yes, with the §11.3 caveat above about how the prohibition was quoted |
| `npx tsx` scripts → in-app triggers (§5) | Members are ME students without clones, Node, or API keys | ✓ Yes. Strong — without it the tool serves only the maintainer |
| `snoozed` dropped from status enum (§7) | No defined behavior and no remembered intent (memlog line 15: user said "forgot original intention, drop it fully") | ✓ Yes. Traced to an explicit user decision |
| Flat contact fields + Owner/Allowlist/Member identity (§7) | Required by Claim on Accept; contacts-table prohibition unchanged | ✓ Yes |
| `S` snooze key → `F` accept-with-knowsFSAE (§8) | Snooze gone; `knowsFsae` needed capture at the cheapest moment without breaking one-keystroke | ✓ Yes. A8 + memlog lines 38–39 |
| Deep hunt stays post-curation (§3, §11) | Raised, considered, rejected — including a middle path | ✓ Correctly *not* deviated. Documented in §12 and A7 |

---

## Summary table

| # | Source § | Gap | Severity |
|---|---|---|---|
| 1.1 | §1 | "pipeline with a data spine, not a magic email button" / "lightweight CRM with an AI writer bolted on top" — the source's self-declared most important framing, absent; §6 leaves only "SLOP is not a CRM" | **HIGH** |
| 1.2 | §1 | "in bursts, during an outreach campaign" usage cadence not stated as an assumption | LOW |
| 2.1 | §2 | **"AI at the edges, reliable machinery in the middle"** — the governing principle's name, 0 occurrences in either artifact; "(do not violate this)" force diffused | **HIGH** |
| 2.2 | §2 | "not a database and not a search engine" / "great writer, decent judge of text" — the capability model that generates the rule, and the warrant for FR-12/FR-23 | MEDIUM |
| 3.1 | §3 | **Preview's "regex any listed email" dropped** from §4.3 and FR-11/12/13 — cheap pass discards the exact artifact the expensive pass hunts for; undocumented; weakens INV-2 | **HIGH** |
| 3.2 | §3 | "~80% that get rejected" — the baseline that calibrates SM-4 and sizes INV-2; UJ-1 implies 40% unremarked | MEDIUM |
| 3.3 | §3 | **CAN-SPAM** never named — the one checkable legal fact, missing exactly where §10.1 calls for a compliance review | MEDIUM |
| 3.4 | §3 | "Deliberately a black box" vs. FR-31's forced Resolution / `copiedAt` / Unresolved Queue — good decision, absent from the divergence ledger | MEDIUM |
| 5.1 | §5 | **Haiku 4.5 / Sonnet 5** and `@anthropic-ai/sdk` generalized to "small fast model" / "stronger model"; source said *verify*, not omit | MEDIUM |
| 6.1 | §6, §7 | **Project layout tree dropped entirely** (`src/db`, `src/lib`, `drizzle.config.ts`, `data/leads.db`) and schema code not reproduced — while `prd.md` §0 promises both live in `addendum.md` | **HIGH** |
| 6.2 | §6 | `.env.local` filename dropped; still the CLI/local-dev path A4 preserves | LOW |
| 7.2 | §7 | `source` enum values `'places' \| 'web'` absent — the field that makes SM-2 auditable | LOW |
| 7.3 | §7 | `leads.createdAt` unmentioned while `acceptedAt` is added | LOW |
| 8.1 | §8 | **Server components for reads + server actions for mutations, and the explicit "no hand-built REST layer, no client-side data-fetching library"** — 0 occurrences; the prohibition most at risk under the shared-store deviation | **HIGH** |
| 8.2 | §8 | Empty-state copy "No leads to review. Run discover to find more." and "not a shrug" | LOW |
| 8.3 | §8 | "Type here is a delivery vehicle; that's correct for this brief" | LOW |
| 10.1 | §10 | The source's sole open decision was resolved but not recorded as resolved; "sizes how sophisticated the hunt node needs to be" → A5 never notes the ladder stays short by decision | LOW |
| 11.1 | §11 | **"Add complexity only when a real need shows up — never in anticipation"** — the document's closing maxim and standing policy, absent | MEDIUM |
| 11.2 | §11 | "reaching for them is how solo tools die before shipping" — a stated *risk* reduced to a *sizing judgment* | MEDIUM |
| 11.3 | §11 | "a Postgres server" restated as "self-managed database server" — presented as a citation, but it widens the permitted set to hosted Postgres | MEDIUM |

**Sections with no undocumented loss:** §4 (Locked decisions), §9 (Team context). §8's design direction reconciles nearly verbatim and is the strongest-preserved passage in the document.

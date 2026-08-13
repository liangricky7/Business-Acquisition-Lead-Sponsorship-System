# Adversarial Review — SLOP PRD (2026-07-27)

Reviewed: `prd.md`, `addendum.md`. Repo state at review time: **zero lines of application code** — no `package.json`, no `src/`, no `context/team.md`. Everything below is judged against that starting line.

Method: hunt for where this fails in reality, not where it reads badly. Stylistic issues are ignored. Where something is genuinely sound it is not mentioned.

**Overall verdict: the reasoning is unusually good and the scope is unusually dishonest.** This is one of the better-argued PRDs of its kind — the invariants are the right invariants, the rejected-alternatives section is real, and §12 documents its own deviations. But it is a full product wearing an MVP label, several of its "testable consequences" cannot be tested, two of its six invariants have no enforcement mechanism, and the single-user→multi-user retrofit left a permanent, one-keystroke, team-wide data-loss path on the fastest surface in the app. The metrics section is largely decorative because nothing in §7.1 can compute it.

---

## 1. Critical findings

### C-1. Accept is a permanent, irreversible, team-wide action bound to a single unconfirmed keystroke

Compose these four requirements and read the result:

- **FR-15** — one keystroke completes one decision, no confirmation dialog, no modal.
- **FR-19** — the row clears optimistically, on keypress.
- **FR-18** — a *brief* undo affordance appears.
- **FR-16** — acceptance sets Owner and removes the Lead from **every other Member's Deck**.

There is no FR anywhere in the document for **releasing a claim, transferring ownership, or un-accepting after the undo toast fades.** §13 Q4 gestures at the graduation case and defers it, but the everyday case is worse and isn't listed at all: on a surface deliberately optimized so that a member processes 20 cards in four minutes (§14 assumption), a misfired `A` permanently removes a company from every other member's reachable universe — FR-33 hides it from their Drafts View, FR-14 hides it from their Deck, and FR-9 prevents Discovery from ever surfacing it again.

The mirror case is acknowledged and left open: **§13 Q7** admits a mis-`R` has no next-day remedy, because INV-4 makes rejection permanent by design. So **both misfire directions are unrecoverable** on the app's highest-velocity, lowest-friction screen. The PRD's own design rationale ("the Member rejects far more than they keep, so every interaction is built for velocity", §4.4) is precisely the argument for why misfires will be frequent.

This is not an edge case to defer. It needs an FR before architecture: an owner-release action, and a supervised un-reject (even if it's just "the maintainer can run a query"). Severity: **Critical** — it is a guaranteed, repeated, silent loss of the team's own prospect pool.

### C-2. Contact Hunt has no trigger requirement

FR-21 through FR-25 specify Contact Hunt's *precondition* (`status = accepted`), its escalation ladder, its output labels, and its dead-end behavior. **No FR states what causes it to run.** UJ-1 says "behind him, contact hunting starts on the eight he kept," implying automatic-on-accept, but that is journey prose, not a requirement, and it directly collides with the document's own cost architecture.

The consequences of leaving this unspecified:

- If it is automatic on accept, then a Playwright browser session and multiple model calls fire with **no human in the loop and no ceiling**, on every accept, forever. That is the most expensive operation in the system running on an unbounded trigger, in a system that §13 Q2 already admits has no spend cap.
- If it is member-triggered, the Drafts View needs a "hunt these" action, a running state, and a progress surface — none of which appear in §7.1, §11, or any FR.
- If it is a background sweep, A9 Q1's "how is a run represented" question becomes load-bearing and the answer changes the architecture.

An entire pipeline stage with a full FR block and no invocation semantics is the largest hole in §4. Severity: **Critical** — architecture cannot proceed past this without guessing.

### C-3. INV-3 is violated by the FR that claims to enforce it

INV-3 says a guessed email is never presented as verified, "in the data or in the UI," and cites FR-23 and FR-29 as its constraints. Three independent breaches:

1. **FR-25** lets the Member set Confidence on a manually entered Contact, with **no constraint whatsoever**. Dana (UJ-2) can type an address she guessed from a LinkedIn profile and mark it `verified`. The invariant is enforced against the machine and left wide open to the human — and the human is the one under quota pressure. There is no FR restricting which labels a manual entry may claim.
2. **`verified` has no definition.** §13 Q6 asks what operation earns it; A5 answers "not yet defined — until it is, nothing should be written as `verified`." So the MVP ships a four-value enum with three reachable values, and FR-29 requires the UI to visually distinguish four states, one of which cannot occur. Either define the operation or cut the label to three values for v1.
3. **A5 admits the failure and offers no mechanism:** "The `guessed`/`found` boundary is where INV-3 gets violated in practice. Bias toward the weaker label." That is an instruction to a developer, not a system property. The same model call that extracts the address assigns its own confidence label — self-assessed confidence from an LLM is a known-unreliable signal and nothing here corrects for it.

Severity: **Critical**, because INV-3 is one of the two invariants the whole design story rests on, and the counter-metric that guards it (SM-C2) is unmeasurable — see M-2.

### C-4. INV-1 protects the company and ignores the human being

"No company enters the Lead Store unless a real search API returned it" is well-enforced: FR-7's "no company name enters the Lead Store from model output" is a construction-level guarantee with a single insert path, and FR-8's source-recording makes it auditable.

But the failure mode the vision section describes — "an email to a company that does not exist" — is not actually the most likely embarrassment. The most likely embarrassment is **an email to a person who does not work there, or does not exist, at a company that does.** And there is no provenance invariant for the Contact at all:

- A5 step 3 has a model extracting a name and role from fetched HTML. Extraction, but from a model, with no verification that the name it returned is on the page.
- A5's `guessed` tier is the model **inventing** an address from a pattern. That is precisely the "AI as source of fact" the governing principle forbids — it is permitted only because it wears a confidence label, and per C-3 that label is self-assessed and human-overridable.

The document is internally consistent (it never claims contact provenance), but the framing in §1 and §10.1 implies a protection the design does not provide. Either add an INV for contact provenance (an extracted name/email must be substring-present in fetched page text — cheap, testable, real teeth) or downgrade the rhetoric in §1 and §10.1.

---

## 2. Requirements that sound testable but aren't

The "Consequences (testable)" heading is doing a lot of unearned work. Several of these can only pass trivially, and a few cannot be evaluated by any process the PRD describes.

| FR | The claim | Why no one can test it |
|---|---|---|
| **FR-13** | "short enough to render on a card without truncation"; "states why *this* company relates to *this* team, not a generic description" | No character budget is given, so the first clause is unfalsifiable until a design exists. The second requires judging LLM output semantics — the only automated implementation is an LLM judge, which is itself unspecified, unbudgeted, and a maintenance burden nobody signed up for. In practice the test asserts `length > 0`. |
| **FR-28** | "contains a hook referencing something specific to that company, not only Bucket-level generality" | Same defect, higher stakes — this is the requirement that makes the email not a mail merge (JTBD #2). It will ship untested and its failure mode is invisible to the member writing 5-10 of these a week. |
| **FR-12** | "Relevance from 0 to 1 against Team Context criteria" | Range and structured-output shape are testable. *Meaningfulness* is not. A model that returns 0.7 for all twenty leads satisfies every stated consequence while destroying the Deck's entire value proposition (best-first sorting). See O-2. |
| **FR-22** | "invoked only after cheap fetch fails on a page that requires rendering" | "Requires rendering" is undefined. Empty `<body>`? Text-density threshold? No email found? Each gives a different escalation rate and a different bill. Without a stated heuristic this is untestable and unimplementable-as-written. |
| **FR-2** | "Search Plan generation receives the facts and Bucket definitions; Draft generation receives the narrative" | **Contradicts §3's own glossary**, which defines Team Context as "inlined into every AI prompt." If the whole file goes into every prompt, FR-2 is vacuously true and its consequence tests nothing. If the file is partitioned, no partition contract exists — A6 lists *content* but specifies no section markers, headings convention, or parse rule. Currently unimplementable without inventing a format. |
| **FR-3** | "Changing prospect criteria requires no code change" | Technically true and practically false. §4.1 and §7.2 both admit it requires **a commit and a redeploy**. "No code change" is a rhetorical dodge for an operation that requires git access, deploy credentials, and a working local toolchain — which §4.2 explicitly states members do not have. See S-2. |
| **FR-23** | "No Contact is stored without a Confidence value" | Testable (NOT NULL), and satisfied by writing `guessed` to everything. The requirement that matters — that the label is *correct* — has no test and no ground truth. |
| **SM-C2** | "Zero mislabeled Contacts is the hard floor" | Not a metric. See M-2. |

**Recommendation:** rename the heading to "Consequences" and mark which are machine-testable, which need a human spot-check protocol, and which are design intent. Three FRs (13, 28, 12) carry the system's entire quality story and none of them can be verified — that deserves an explicit "here is the manual QA ritual" paragraph rather than the word "testable."

---

## 3. The optimistic path

Nowhere in 573 lines does a search API return garbage. This is the document's largest blind spot, and every failure below is the *normal* case, not an edge case.

### O-1. Google Places returns junk, and the junk still costs a swipe

Query "machine shops in Baton Rouge" against Places Text Search returns, reliably: permanently-closed listings, three locations of the same franchise, an auto parts retailer, a residential address with a business registered to it, and several businesses with **no website field at all**. The PRD's handling:

- **FR-12** says a Lead whose site can't be fetched "still receives a score from available search-API metadata." For a no-website lead that metadata is a name and a category string. Scoring relevance from a name is the model guessing — the very thing INV-1 exists to prevent, entering through the side door.
- **A9 Q4** admits the dedup key (normalized name + domain) breaks for exactly these no-website leads.
- Neither FR-9 nor FR-11 has a filter for closed listings, franchise duplicates, or obviously-non-B2B categories. **FR-4** (hard exclusions in code) is the right mechanism, and **§13 Q1 leaves the entire exclusion set undefined.**

Net: the Deck fills with results that are individually cheap but collectively erode the four-minute assumption in §14. Every junk card is a swipe the member paid for with attention.

### O-2. Score collapse has no detection and no mitigation

The Deck's stated value is "sorted best-first" (FR-14, §4.4). That depends entirely on Relevance having variance. A small fast model (per A1) scoring twenty companies against a paragraph of prose criteria will produce a tight cluster — 0.6 to 0.8 — because that is what these models do when asked for a calibrated float against soft criteria.

If that happens, the sort order is noise, and **nothing in the PRD notices.** SM-4 (acceptance rate) would look perfectly healthy. There is no requirement for score distribution monitoring, no calibration step, no forced ranking, no "if stdev < X the scoring is broken" check. The one metric that would catch it doesn't exist.

Cheap fix worth an FR: have the Preview stage rank *within a batch* (forced ordinal) rather than score in absolute terms, or record score distribution per run so it's inspectable.

### O-3. The dead-end rate is unestimated and the whole payoff depends on it

UJ-1 asserts six usable contacts out of eight accepts (75%). Nothing anywhere justifies that number. For the PRD's own primary bucket — local fabrication and machine shops in Louisiana — the realistic picture is a Facebook page or a Wix one-pager with a contact form and no address anywhere. **UJ-2 is written as the exception and is plausibly the mode.**

If contact coverage lands at 30-40%, SLOP's actual output is not "a finished email addressed to a real person" (§1) — it is a to-do list of manual LinkedIn hunting with a drafting assistant attached. That may still be worth building, but it is a different product than the vision paragraph sells, and the PRD should state a floor: *if contact coverage is below X, the Contact Hunt design has failed and needs rework.* SM-5 measures this, but only after everything is built.

### O-4. Playwright may not run at all where this deploys

**A9 Q3** admits the deployment target is unspecified and that "some hosts make chromium painful or impossible." This is filed as an open technical question. It is not — it is a load-bearing unknown that can delete FR-22 entirely. On serverless/edge hosting (the default answer for a Next.js app a student deploys), chromium is either impossible or requires a separate execution path nobody has budgeted.

If the answer is "no chromium," then: the escalation ladder collapses to cheap fetch, INV-2's "escalates when a page requires it" becomes fiction, and the dead-end rate from O-3 gets materially worse. **Resolve this before architecture, not during.**

### O-5. Shared egress IP, real bot protection

**§10.1** commits to well-behaved scraping. **A9 Q5** notes that a blocked IP affects every Member. What neither says: Cloudflare, Akamai, and most small-business site builders block datacenter IPs performing headless-browser renders *by default*, independent of politeness. The PRD's mitigation is "ordinary politeness" (§9 assumption) — that assumption addresses rate-limiting, which is not the mechanism that will block this.

Consequence: Contact Hunt starts working in local dev (residential IP) and degrades sharply on deploy. That is a classic and demoralizing discovery to make in week eight.

### O-6. Nobody wrote the Team Context and nothing checks that they did

**FR-1**'s only quality gate is "missing or empty." A `context/team.md` containing three bullet points passes every stated consequence, and every downstream stage's output quality is a pure function of that file. There is no minimum-content requirement, no schema, no template committed, no startup validation beyond non-emptiness.

Compounding: **§14** assumes "the two email template variants referenced by Knows FSAE already exist as team assets and need adaptation rather than authoring." **FR-27 depends entirely on this.** It is an unverified assumption that takes five minutes to check and would invalidate a whole feature if wrong. Check it now.

### O-7. Nothing about credentials, quotas, or billing

Not mentioned once across either document: whose credit card the Google Places and Anthropic bills land on, what happens when Places billing lapses over the summer, what the app does when a key is revoked or a quota is exhausted, or what a member sees when Discovery 403s. §10.3 discusses cost *architecture* but never cost *ownership* or credential *lifecycle*.

Specific and near-certain: a Google OAuth consent screen left in **testing** mode expires refresh tokens on a 7-day cycle. That is the single most common way a student-built Google-auth app dies, and it will die over the summer with nobody watching. Neither document mentions OAuth app verification.

---

## 4. Student-team reality

### S-1. Owner ownership is permanent, turnover is annual, and the PRD knows it

**§13 Q4** asks what happens when an Owner graduates and leaves the question open. Trace what the current FRs actually do:

- **FR-32** — removing someone from the Allowlist "revokes access without deleting that Member's owned Leads."
- **FR-33** — Drafts View shows only Leads owned by the acting Member.
- **FR-14** — the Deck shows only *unowned* `discovered` Leads.
- **FR-9** — Discovery de-duplicates against the whole store, all statuses.

Every lead a graduating senior accepted becomes **permanently invisible to every human being on the team**, and permanently excluded from re-discovery. Not deleted — worse than deleted, because the graveyard-style dedup guarantees nothing can ever surface them again. They are alive in the store and unreachable from any surface.

This is not a hypothetical. It happens on a known annual schedule, to a team the PRD explicitly describes as having annual turnover. It needs an FR (ownership reassignment, or an "orphaned leads" path), not an open question. Severity: **High**.

### S-2. The one tuning surface that matters requires the one person who's leaving

UJ-3 — retuning buckets between campaigns — is the *only* mechanism in the entire system for correcting its judgment. It requires: a repo clone, a commit, and a redeploy (§4.1, §7.2). §4.2 states plainly that members have none of those.

So the retrofit moved *execution* in-app (FR-5, and correctly so) and left *configuration* on the maintainer's laptop. When Ricky graduates, the Team Context is frozen prose, the buckets slowly stop matching reality, relevance scoring degrades, and the next cohort has no idea why the tool "got worse." A7's rejection of in-app editing is well-argued on git-history grounds — but the mitigation it implies (documented deploy handoff, deploy access for at least two people, a written runbook) appears nowhere in §7.1, §9, or §10.

**Neither document contains the words "runbook," "handoff," "onboarding," or "backup."** §0 addresses the PRD to "the LSU TigerRacing member who builds and maintains SLOP" — singular, present tense. That singular is the whole problem.

### S-3. No backup story for the team's institutional memory

The Graveyard is explicitly framed as **permanent collective memory** (§3, INV-4) and the sent history is framed as the basis for the v2 team view (§7.2). Both live in one hosted libSQL database, on a free tier, with `drizzle-kit push` as the schema workflow (A2), no migration files, and no export, snapshot, or backup requirement anywhere in either document.

A2 half-notices: "Reconsider once the store is shared and live, since a bad push now costs other people's data, not just yours." A9 Q2 says push-against-production is "acceptable while it's one maintainer" — an explicit admission that the workflow assumes a single committed maintainer, which is the exact assumption the org cannot honor.

A season of sponsor relationships is one bad push or one lapsed free tier from gone. A nightly `dump` to a gitignored file, or even a manual export button, is an hour of work.

### S-4. No spend ceiling, flat permissions, and one person's card

Combine: **FR-34** (every member has identical permissions), **FR-6** (batch size is member-adjustable with **no stated ceiling**), **§10.3** (credentials held centrally — "concentrates both the cost and the blast radius"), **§13 Q2** (spend cap deferred, "nothing currently stops repeated Discovery"), and **C-2** (Contact Hunt may fire Playwright automatically on every accept).

A member who sets batch size to 500 and clicks Discovery four times violates no requirement in this document. The counter-metric SM-C1 says "do not optimize batch volume" — that is advice to the developer, not a limit in the system. Add a hard cap on batch size and a daily run cap. This is a ten-line change now and an awkward conversation later.

### S-5. Nobody owns offboarding

**FR-34** makes Allowlist management available to every Member. There is no requirement that anyone *remove* anyone. A graduated member retains full access to the store — including every prospect's name and work email — until someone remembers. Nobody will remember; no requirement asks them to.

Also note: **FR-34 has no UI.** §11 specifies exactly two surfaces (Curate, Drafts), §7.1 lists no allowlist screen, and no FR describes one. So either the allowlist is an env var or a hand-edited DB row — which contradicts FR-34's "available to every Member" and is single-user thinking surviving the retrofit — or there is a missing third screen absent from both scope and IA. See R-4.

---

## 5. The metrics

Two questions for each: *can the system compute it*, and *will anyone ever compute it*. The second question kills most of them.

| Metric | Computable from stored data? | Verdict |
|---|---|---|
| **SM-1** Time to quota (<45 min, one sitting) | **No.** There is no session concept, no `discoveredAt`/`previewedAt`, no interaction timestamps. A2 adds only `acceptedAt` and `copiedAt`. "Marked sent" is a manual action a member may do in a batch hours later, so `acceptedAt → sentAt` is not a sitting. | Unmeasurable as written. This is the **primary** metric — "the whole reason SLOP exists" — and nothing in §7.1 instruments it. Needs either a session/run record or an explicit "we will measure this by stopwatch, once, with one member." |
| **SM-2** Provenance integrity (100%) | Yes, trivially — FR-8 stores the source. | **Decorative.** With a single insert path it is 100% by construction and can never move. The PRD half-admits it: "anything that cannot be traced is a defect, not a metric miss." It is an invariant with a metric costume. Fine to keep, but don't count it as one of three primaries. |
| **SM-3** Throughput (5-10/member/week) | Yes — `emails.status='sent'` + `ownerId` + timestamp. | **Real but self-reported**, and it measures the volunteers' own quota compliance. The incentive runs toward marking sent. Depends entirely on FR-31's Resolution being honored, which is unenforceable — a member who never clicks Copy never triggers a Resolution at all. |
| **SM-4** Deck acceptance rate | Yes — status counts. | Real. But the stated interpretation ("a rate near zero means retune the Team Context") is one of at least four causes: bad buckets, bad search results, collapsed scoring (O-2), or a member being harsh. The metric doesn't discriminate, so "the metric's job is to send you to that file" sends you there whether or not that file is the problem. |
| **SM-5** Contact coverage | Yes — share with confidence `none`. | Real and the most useful number in the list. Should have a stated failure threshold (see O-3). |
| **SM-6** Resolution completeness | Yes — `copiedAt` set, status ≠ `sent`. | Real, and correctly designed (A2's decision to encode the Unresolved Queue as a field pair rather than a new enum value is right). Same self-report caveat as SM-3. |

### M-1. There is no surface on which any of these is computed

§7.2 explicitly cuts the team-wide activity view **and** analytics dashboards. §11 specifies two screens. So computing SM-3 through SM-6 requires someone to open a SQL client against a hosted Turso DB with a token they need to find, and hand-write aggregate queries.

On an unpaid volunteer team with annual turnover, **that will happen zero times per season.** A metrics section whose every entry requires ad-hoc DBA work is aspiration, not instrumentation. One read-only stats page — six numbers, no charts, a day of work — would make the whole section real. Right now §8 is a plan to have opinions, not a plan to have data.

### M-2. Two of three counter-metrics cannot be measured at all

- **SM-C2** — "coverage must never improve because `guessed` got relabeled `found`. Zero mislabeled Contacts is the hard floor." **There is no ground truth and no feedback loop.** You only learn an address was wrong when it bounces, and SLOP never sees bounces: INV-6 keeps sending in the member's own Gmail and §7.2 rules out inbox integration. So the system can *never* detect a mislabeled contact, by design. SM-C2 is a moral instruction to a future developer written in the syntax of a metric. Combined with C-3 (FR-25 lets a human set any label freely), the invariant it guards is unenforced *and* unobservable.
- **SM-C3** — "do not optimize acceptance rate by softening rejection." This describes a design intent, not a quantity. It is indistinguishable in the data from SM-4 rising for legitimate reasons. Unmeasurable.
- **SM-C1** — batch size vs. SM-4 — is the one real counter-metric here. It is checkable and the stated tripwire ("if batch size climbs while SM-4 falls") is a genuine test.

Cut C2 and C3 from §8 and move them to §5 as invariant commentary where they belong, or give C2 a real mechanism (e.g. a manual "this bounced" flag the member ticks — one field, and it's the only bounce signal the design permits).

---

## 6. Scope honesty

### Sc-1. §7.1 is not an MVP

Count the vertically-integrated subsystems §7.1 requires, all of which must work before a single email is drafted end to end:

1. Google OAuth + allowlist + members table + session handling
2. Hosted libSQL, Drizzle schema, deployment, env/secret management
3. An async multi-stage run system with persisted state and client progress polling (FR-10, and A9 Q1 admits its representation is undecided)
4. Four distinct LLM integrations with structured output (query planning, relevance scoring, contact extraction, draft writing) across two model tiers
5. Two external search API integrations with different result shapes, plus a normalizer and a dedup layer
6. A cheap scraper (fetch + Cheerio + regex)
7. A Playwright escalation path — deployment target unresolved (O-4)
8. A keyboard-driven optimistic-UI deck with undo, claim races, and cross-member staleness
9. A drafts editor with clipboard integration and a forced-resolution state machine
10. The graveyard/dedup/provenance logic

That is a small team-quarter of work for paid engineers who already know the stack. It is being handed to unpaid students with a full course load and shop time, starting from **an empty repository**.

### Sc-2. Prediction for end of semester

Best case, one committed student, ~10 hrs/week:

- **Ships:** Discovery → Preview → Deck, running locally, single user, with a hand-tuned Team Context. Roughly FR-1, FR-3, FR-6 through FR-9, FR-11 through FR-15. That's the fun part and it demos well.
- **Half-ships:** Contact Hunt (FR-21 to FR-25). Cheap fetch works, Playwright escalation is stubbed or broken. Dead-end rate is much higher than UJ-1 implies. This is the stage that eats a month and is never "done."
- **Ships late or not at all:** the entire multi-user layer — auth, allowlist, claim-on-accept, deploy (FR-5's real requirements, FR-16, FR-32 to FR-34). It is the least fun, most yak-shaving-dense part, it has no demo value, and it is the first thing cut under schedule pressure.

**Estimate: 40-55% of §7.1 by end of semester, and the cut half is the multi-user retrofit** — which is precisely the part §12 invoked to justify overturning three locked decisions from `CLAUDE-CONTEXT.md`. If the shared store doesn't ship, those deviations bought nothing and the team ends up with a single-user local tool that carries the complexity cost of a shared one.

### Sc-3. Nothing in §7 is sequenced, and an MVP that can't be halved isn't an MVP

§7.1 is a flat list. There is no walking skeleton, no "this is the thin slice that proves the concept," no dependency ordering, no statement of what gets cut first when November arrives.

Concrete ask before epic breakdown: name the **spine** — the smallest set of FRs that produces one real email to one real person — and mark everything else v1.1. My nomination: FR-7, FR-8, FR-9, FR-11, FR-12, FR-14, FR-15, FR-17, FR-21 (cheap path only), FR-23, FR-26, FR-27, FR-30. Single user, local, no auth, no Playwright, no undo, no optimistic clear. That is shippable in weeks and it *proves the governing principle*, which is the actual risk being retired. Auth and multi-user then land as a deliberate second milestone rather than as a tax on the first.

### Sc-4. The deferrals in §7.2 are exactly the multi-user features

Four of the seven deferrals — roles, the team activity view, in-app Team Context editing, and (implicitly, via Q7) un-reject — are all things a second concurrent user wants within the first week. §7.2 flags roles as "the load-bearing deferral" and it is right, but the pattern is broader: this design went hosted *for* multi-user and then deferred most of what multi-user needs. The honest framing is that v1 is a **shared single-user tool** — several people using one store, not a team using a team tool.

---

## 7. Invariants: which ones have teeth

| Invariant | Enforcement | Verdict |
|---|---|---|
| **INV-1** Provenance | FR-7's "no company name from model output" is a construction-level guarantee (single insert path); FR-8 records source. | **Real for companies.** Silent on contacts, where the same risk lives and the model *does* invent (see C-4). Half-enforced. |
| **INV-2** Cheap before expensive | FR-21's status precondition is a simple, testable guard. FR-11 covers the other half. | **Real.** The cheapest of the six to enforce and the best-specified. Caveat: undermined if C-2 resolves to auto-hunt-on-accept with no cap. |
| **INV-3** Confidence over certainty | FR-23 states a rule; FR-25 lets a human bypass it entirely; `verified` is undefined; A5 offers only "bias toward the weaker label." | **Aspirational.** See C-3. The stated invariant and the FRs claiming to enforce it do not match. |
| **INV-4** Permanent rejection | FR-9 dedup + FR-14 filter. | **Probabilistic, stated as absolute.** Enforcement is a normalized string match on name + domain (§14). A9 Q4 already admits no-website companies and Places-vs-web name disagreements break it. "Acme Machine Works" / "Acme Machine Works LLC" / "Acme Machine" from three sources is three rows and a graveyard miss. The invariant should state its tolerance instead of claiming certainty. |
| **INV-5** Human gates are real | Nothing. | **No teeth at all.** "Cannot be automated away" is a promise about *future development*, not a system property. A maintainer next year adding "auto-accept when relevance > 0.9" violates no test and no code. If this matters — and it does, it's the difference between SLOP and a spam cannon — it needs the FR-4 treatment: a code-level assertion, or at minimum a prominent repo-level rule the next maintainer will actually encounter. |
| **INV-6** Sending is manual | Enforced by absence of an SMTP/Gmail-send dependency. | **The only self-enforcing one.** Cheap improvement: a CI check that fails if a mail-sending package appears in `package.json`. Twenty minutes, and it converts a stated intention into an actual guard that survives the author's graduation. |

Score: two real (INV-2, INV-6), two partial (INV-1, INV-4), two aspirational (INV-3, INV-5). The document opens §5 with "these are not preferences" — for a third of them, they currently are.

---

## 8. Multi-user retrofit: where single-user thinking survives

### R-1. Deck freshness is unspecified, so UJ-1's happy path is wrong

UJ-1's edge case claims a teammate-accepted company "never reached his deck at all — claim-on-accept removed it the moment they took it." **No FR requires that.** FR-16 says the Lead "disappears from all other Members' Decks" but nothing specifies *when* — push, poll, or next page load. With no live subscription (and A4 explicitly rules out a queue/broker), a member's deck is a snapshot taken at load time.

So the actual behavior is: it *did* reach his deck, he swipes it, and FR-16's "told the Lead was taken" path fires. Now compose that with **FR-19** (optimistic clear on keypress) and **FR-18** (undo) — the card clears, then un-clears with an error, mid-flow, on the app's fastest surface. A8 spots this ("optimism plus a shared store means the UI can be wrong in a way it never could locally") but treats it as a design note rather than a requirement. Needs an FR for deck staleness, and the journey text in §2.3 should be corrected — it currently describes behavior the requirements don't produce.

### R-2. "Batch" is a single-user concept that no longer means anything

§3 defines Batch as "the set of Leads produced by one Discovery run," FR-6 sizes it at 20, and UJ-1 has Marcus asking for 20 and then clearing them. But **FR-14 defines the Deck as all unowned `discovered` Leads store-wide**, not as a batch. Post-insert, a Batch has no identity, no persistence, and no surface.

So: Marcus pays (his time, the team's API spend) to run Discovery, and the results go into a shared pool that Dana may swipe first. There is no FR granting the triggering member any priority, and no FR preventing two members from running Discovery concurrently against the same buckets — producing overlapping queries, doubled API spend, and a dedup pileup. **A4's idempotency guard covers a double-clicked button by one user, not two users running concurrently**, which is the case that only exists because of the retrofit.

Either give Batch real persistence and meaning, or demote it from the glossary to a run parameter and rewrite UJ-1 to match.

### R-3. Configuration stayed on the laptop while execution moved to the server

§4.2 states the rule that drove the whole retrofit: "Members do not have terminals, repository clones, or API keys, so this stage cannot be a script." Correct, and FR-5 follows from it.

The same argument applies verbatim to the Team Context, and was not followed. The single highest-leverage tuning surface in the system requires exactly a terminal, a clone, and deploy access (§4.1, UJ-3, §7.2). A7's rejection of in-app editing is reasonable on its merits; what's missing is any acknowledgment that this leaves the retrofit half-done, or any mitigation. §4.1's "in practice only the maintainer changes it" is the single-user assumption, stated out loud and accepted without a plan for the maintainer's departure (S-2).

### R-4. Allowlist management is specified as a permission with no surface

FR-32 and FR-34 establish that the Allowlist exists and that every Member can manage it. **No FR describes a management surface**, §11 lists two surfaces, and §7.1 includes no third screen. Resolve one of two ways: (a) admit the allowlist is a maintainer-edited env var or DB row — in which case FR-34's "available to every Member" is false and should be corrected — or (b) add the screen to §7.1 and §11 and cost it. Right now the document claims a capability it hasn't scoped.

### R-5. Draft ownership is inherited and never stated

A2 adds `ownerId` to `leads` but not to `emails`. Draft ownership is implied transitively via the lead. That's a defensible normalization, but it means any future ownership transfer (needed for S-1) silently reassigns drafted emails, including ones already marked `sent` by someone else. Worth one sentence in A2 before it becomes a surprise.

### R-6. The Drafts View grows monotonically all season, with no FR for it

Nothing describes what happens to a Lead after its Draft is marked `sent`. The Lead keeps status `accepted` and its Owner; FR-33 says the Drafts View shows the Member's owned accepted Leads. By March, that's every lead they ever accepted, in one list. No archive, no default filter, no FR. §7.2 cut analytics — fine — but this isn't analytics, it's the second of the two primary surfaces becoming unusable through ordinary success. Also note the **Unresolved Queue** is a glossary term and a bullet inside FR-31's consequences; it is never specified as a surface with its own requirements, despite §7.1 listing it as in-scope.

---

## 9. Smaller but real

- **§4.3 / FR-10 contradiction.** FR-10 requires that a failed Discovery run "does not leave the Lead Store populated with unpreviewed Leads." §9's NFR requires that a failed stage "reports what completed and leaves the Lead Store consistent." These are different behaviors. If Discovery + Preview fails at lead 14 of 20, do you delete the 13 previewed leads (throwing away money already spent) or keep them (violating FR-10)? Unspecified, and it's the most likely source of a half-broken store in practice. It also means Preview is not actually a separable stage — it's coupled into the Discovery run — which contradicts the "stage" framing in §3 and A4. State the transaction boundary explicitly.
- **§10.1's compliance claim is stronger than reality.** "Manual sending from a Member's own Gmail is the compliance strategy... building automated sending would pull SLOP into obligations it currently has none of." CAN-SPAM attaches to the *message* and its commercial purpose, not to the transport mechanism; solicitations may still need a valid physical postal address and an opt-out path, and charitable solicitation by a 501(c)(3) carries its own state-level considerations. Manual sending genuinely helps with **deliverability and sender reputation** — that part is right and load-bearing. The "no obligations" framing is not something a PRD should assert without asking someone. And note: **no FR requires the draft template to contain a postal address or opt-out line**, so whatever compliance posture exists rests on templates §14 assumes already exist and never specifies.
- **§10.2 privacy deferral is false economy.** Storing named individuals' work contact data on a hosted service, under a public university's org, with no retention policy and no removal path (§13 Q5). The practical risk is low; the cost of a delete action is ~an hour. Also worth noting FR-32 revokes access for a *member* and retains data — that addresses the wrong party. There is no path for a *prospect* to be removed.
- **FR-20** ("the empty Deck invites action") is a UX note, not a functional requirement, and its presence next to FR-16's concurrency semantics blurs what the FR list is for. Minor.
- **FR-31's `replied` flag** is correctly justified (accumulate outcome data for v2). But it's optional and unenforced on a volunteer team with no reminder mechanism — realistically it will be near-empty, and the v2 team view it exists to enable will start from close to zero anyway. Keep it (it's one field), but don't plan v2 around having the data.

---

## 10. What to fix before architecture

Ordered by how much downstream work they invalidate.

1. **Specify Contact Hunt's trigger** (C-2). Blocks architecture entirely; determines cost model and whether A9 Q1's run representation is load-bearing.
2. **Add an ownership-release / un-accept FR, and a supervised un-reject** (C-1, §13 Q7, §13 Q4). Cheap now, permanent data loss later.
3. **Resolve the deployment target** (O-4, A9 Q3). It can delete FR-22 and it changes the dead-end rate the whole payoff depends on.
4. **Close the INV-3 holes** (C-3): constrain what Confidence a manual entry may claim (FR-25); either define `verified` or ship three values.
5. **Define the initial hard exclusions** (§13 Q1, FR-4). It is the only mechanism for the junk in O-1 and it is currently empty.
6. **Cap batch size and daily runs** (S-4, §13 Q2). Ten lines.
7. **Name the walking skeleton** (Sc-3). Decide now what gets cut in November, while it's a design decision instead of a panic.
8. **Add a backup requirement** (S-3) and a two-person deploy-access requirement (S-2).
9. **Fix FR-2's contradiction with §3** — decide whether the whole Team Context is inlined or partitioned, and if partitioned, specify the format.
10. **Verify §14's template assumption** (O-6). Five minutes; FR-27 depends on it entirely.

---

*Findings are anchored to FR IDs and section numbers as they appear in `prd.md` (FR-1…FR-34, §1…§14) and `addendum.md` (A1…A9).*

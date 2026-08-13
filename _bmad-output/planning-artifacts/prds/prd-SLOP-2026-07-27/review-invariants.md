# Invariant and Fidelity Compliance Review

**Subject:** `prd.md` + `addendum.md` (prd-SLOP-2026-07-27)
**Checked against:** `CLAUDE-CONTEXT.md` (authoritative source spec)
**Date:** 2026-07-28

**Verdicts**

- **Task A (Invariant enforcement):** PASS WITH MATERIAL GAPS. Four of six invariants have real enforcing FRs. INV-1 is enforced only over a narrowed scope. INV-5 is the weakest — one of its two gates has no enforcing requirement at all and the gate's own action is unspecified. Three FRs actively weaken invariants they are not listed under: FR-28, FR-25, FR-18.
- **Task B (Deviation honesty):** FAIL ON ONE ITEM. §12 correctly declares five deviations with sound reasoning, but **one `Do NOT` from `CLAUDE-CONTEXT.md` §11 is broken without being declared** — "Do not let the AI be the source of company facts. Ever." A second §8/§3 behavior (the approve/kill action at Human Gate 2) is dropped silently. Two §12 rows overstate or mis-frame what they declare.

---

# TASK A — Invariant Enforcement

## INV-1 — Provenance

> **INV-1 — Provenance.** No company enters the Lead Store unless a real search API returned it. A model may propose queries and may score, label, and write; it may never be the source of a company's existence. Constrains FR-7, FR-8.

### Do the named FRs enforce it?

**FR-7 — mostly yes, with one hole.** Its consequences are enforcement statements, not restatements:

> - Search Plan output contains only search query strings grouped by Bucket.
> - No company name enters the Lead Store from model output.
> - Every Lead in the store is traceable to a search API response.

"Traceable to a search API response" is the testable teeth. It is the strongest single line in §4.

**FR-8 — partial.** Its only provenance consequence is:

> - Each resulting Lead records which source produced it.

Per `CLAUDE-CONTEXT.md` §7 the `source` column is `'places' | 'web'` — a *class* of API, not a *record*. Nothing in §4 requires storing the provider's record identifier (a Places `place_id`, a result URL). So FR-7's "every Lead is traceable to a search API response" is asserted but has **no field to be traceable through**. SM-2 ("100% of companies in the Lead Store trace to a real search API response") is therefore unverifiable as specified.

**Gap A1 (medium):** no FR requires a per-Lead provenance record (provider + provider-side identifier + retrieved-at). Without it, INV-1's audit claim and SM-2 are aspirational.

### Does any other FR violate or weaken it?

**FR-28 — YES. This is the most serious finding in Task A.**

> #### FR-28: The Draft is personalized to the specific company
> - The body contains a hook referencing something specific to that company, not only Bucket-level generality.

This FR *requires* the model to produce a company-specific factual claim, and **no consequence anywhere constrains that claim to text the system actually retrieved.** Contrast the addendum, which imposes exactly this constraint on the hunt stage and nowhere else:

> `addendum.md` §A5, step 3: "Model extraction over fetched HTML for a name + role + address (this is extraction, not invention — the text must be on the page)."

There is no equivalent "must be on the page" for FR-28. The Draft prompt receives the Team Context (FR-2) and a Lead row whose company-specific content is a category string and a one-line Why Relevant. To satisfy "something specific to that company," a model with nothing grounded to work from will invent — a plant expansion, a recent contract, a product line. That email goes out under the team's name, which is precisely the harm `prd.md` §10.1 names:

> "**Representation.** Every email goes out under the LSU TigerRacing name. A hallucinated company or a wrong recipient is reputational damage to the team, which is why INV-1 and INV-3 are invariants rather than preferences."

INV-1 does not catch this because INV-1 is scoped to *existence only*: "it may never be the source of a company's **existence**." The source spec is broader — see Task B, Finding B1.

**FR-13 — YES, weaker instance of the same hole.**

> #### FR-13: Preview produces a one-line Why Relevant
> - It states why *this* company relates to *this* team, not a generic description of the company.

Combined with FR-12's degraded path —

> - A Lead whose site cannot be fetched still receives a score from available search-API metadata, and its degraded basis is recorded.

— a Lead whose site could not be fetched still gets a model-authored, company-specific "why this company" line rendered on the card the Member uses to decide. Nothing requires that line to be grounded in retrieved text, and nothing requires the card to disclose that the basis was degraded (see INV-3, Gap A4).

**FR-25 — no.** Manual contact entry concerns a person, not the company's existence. It is an INV-3 problem, not an INV-1 problem.

### Verdict

INV-1 is enforced **for what it says** and under-scoped **for what it should say**. Recommended amendment: extend INV-1 from "the source of a company's existence" to "the source of any asserted fact about a company," and add a consequence to FR-28 and FR-13 requiring every company-specific claim to be traceable to retrieved text (fetched page content or a search-API field), with the model instructed to omit the hook rather than invent one.

---

## INV-2 — Cheap before expensive

> **INV-2 — Cheap before expensive.** Shallow work runs on everything; slow, costly, blockable work runs only on human-curated survivors. Contact Hunt never precedes curation. Constrains FR-11, FR-21.

### Do the named FRs enforce it?

**Yes — these are the best-drafted enforcement consequences in the document.**

FR-11: "Preview uses cheap fetch and parsing only; it never invokes browser automation."
FR-21: "No Lead with Status `discovered` is ever subjected to Contact Hunt. Browser automation is never invoked on an unaccepted Lead."

Both are negative, absolute, and testable. FR-22 adds a second layer (escalation only after cheap fetch fails, and the escalation is recorded so frequency is observable).

### Does any other FR violate or weaken it?

**FR-18 — YES, an unaddressed race.**

> #### FR-18: Every action is undoable immediately after it is taken
> - A brief undo affordance appears after each decision and restores the prior Status and ownership.

UJ-1 establishes that acceptance triggers the hunt automatically: "Behind him, contact hunting starts on the eight he kept." So the sequence `accept → Contact Hunt begins → undo → Status returns to discovered` produces a Lead with Status `discovered` that is, at that moment, being subjected to Contact Hunt — a direct violation of FR-21's first consequence, potentially with a Playwright session already open against it.

**No FR requires undo to cancel or roll back work started by the undone action.** The expensive spend has also already been incurred on a Lead the Member did not keep, which is the exact waste INV-2 exists to prevent.

**Gap A2 (medium-high):** add a consequence to FR-18 — undo aborts any stage invoked by the undone action, and no stage may write Contact data to a Lead whose Status is not `accepted` at write time (re-check status at commit, not only at dispatch).

**Gap A3 (medium): Contact Hunt has a guard but no trigger.** §4.5 constrains *when it may not run* (FR-21) but no FR states *what invokes it*. Compare FR-26, which is explicit for drafting ("The Member selects one or more owned Leads and triggers drafting"). The automatic-on-accept behavior exists only in UJ-1 prose and in FR-26's negative aside ("No Draft is generated as a side effect of acceptance or of a successful Contact Hunt"). Downstream architecture has to infer the trigger. Also relevant to cost: automatic invocation plus `[ASSUMPTION: no hard spend cap]` (§10.3) plus FR-18 undo means expensive work can be spent on Leads that end in `discovered` or `rejected`.

### Verdict

Enforced, with one real hole (FR-18 race) and one specification gap (no trigger FR). The ordering itself is never violated by any FR — no path in §4 moves the hunt before curation, and §12 explicitly reaffirms the ordering.

---

## INV-3 — Confidence over certainty

> **INV-3 — Confidence over certainty.** Where the system is unsure, it labels the uncertainty rather than resolving it. A guessed email is never presented as verified, in the data or in the UI. Constrains FR-23, FR-29.

### Do the named FRs enforce it?

**Yes, and both have teeth — for contacts, in the pipeline path.**

FR-23 (data side): "No Contact is stored without a Confidence value. An email inferred from a name-and-domain pattern is labeled `guessed`, never `found` or `verified`."
FR-29 (UI side): "Each of `verified`, `found`, `guessed`, `none` is visually distinguishable at a glance, by more than color alone. A `guessed` Contact is never rendered identically to a `verified` one."

SM-C2 backs this with a hard floor: "Coverage must never improve because `guessed` Contacts got labeled `found`. Zero mislabeled Contacts is the hard floor."

### Does any other FR violate or weaken it?

**FR-25 — YES. This is the one FR that can put `verified` on an unverified thing.**

> #### FR-25: A Member can enter or correct a Contact manually
> - The Member sets the Confidence for a manually entered Contact.

Unconstrained. A Member who types an email they guessed from a pattern may label it `verified`, and nothing in §4 prevents it. This directly contradicts the addendum's own instruction:

> `addendum.md` §A5: "`verified` — an address confirmed by an operation beyond scraping. **The operation is not yet defined** (`prd.md` §13 Q6). Until it is, nothing should be written as `verified`."

FR-23's pattern-inference rule binds the pipeline; FR-25 binds nobody. UJ-2 shows the good path (Dana marks it `found`) but a journey is not a constraint. Also note that FR-23's guarantee is stated as a property of the *hunt*, not of the *field*, so FR-25 is not textually caught by it either.

**Gap A4 (medium): INV-3 is scoped to Contacts and stops there — Relevance is exempt.** FR-12 has the system record when a score was produced on a degraded basis:

> - A Lead whose site cannot be fetched still receives a score from available search-API metadata, and its degraded basis is recorded.

**Recorded, but never displayed.** FR-14 enumerates the Deck card contents —

> Each card shows only what's needed to judge: name, category, website link, Why Relevant, Relevance, source. (§4.4 description)

— and the degraded basis is not among them. §11 then specifies "Tabular figures for Relevance so columns align," meaning a 0.81 derived from a full site fetch and a 0.81 derived from a Places listing stub render identically. That is the system knowing it is unsure and resolving the uncertainty in the display rather than labeling it — INV-3's literal prohibition, applied to the field the Member is actually acting on 20 times in four minutes. No FR enforces it.

**Gap A5 (low-medium): `found` is unauditable.** A5 defines `found` as "the address appears literally on a page under the company's control," but no FR requires storing the URL the address was found on. There is no way to test SM-C2's "zero mislabeled Contacts" after the fact.

### Verdict

Well enforced for its stated scope; the stated scope is too narrow. Recommended: constrain FR-25 (a manually entered Contact may not be labeled `verified` until §13 Q6 is answered; default it to `found` or a distinct `member-entered` value), add a display consequence to FR-14 for the degraded-basis flag, and add a source-URL consequence to FR-23.

---

## INV-4 — Permanent rejection

> **INV-4 — Permanent rejection.** A rejected company never re-enters a Deck. The Graveyard is memory, not a wastebasket. Constrains FR-9, FR-17.

### Do the named FRs enforce it?

**Yes, and from both directions — the strongest-covered invariant.**

FR-9 covers re-entry via discovery: "A company already present in any Status — including `rejected` — is not inserted again. A rejected company surfaced by a later query never appears in any Deck."
FR-17 covers the record itself: "Status becomes `rejected` and the Lead is never surfaced in a Deck again, by any Member. The Lead remains in the Lead Store for de-duplication."
FR-33 extends it across the shared store: "De-duplication and the Graveyard apply across all Members, not per Member."

This matches `CLAUDE-CONTEXT.md` §7 exactly: "`rejected` is permanent memory — the graveyard... De-duplicate on discovery against everything already in the table, regardless of status."

### Does any other FR violate or weaken it?

**FR-18 — a real, acknowledged-but-undocumented exception.** "restores the prior Status" means an immediate undo pulls a Lead back out of the Graveyard. §13 Q7 shows the authors know:

> 7. **How does a Member un-reject a Lead?** Rejection is permanent by design (INV-4), but a mistaken `R` in a fast deck is inevitable. Undo (FR-18) covers the immediate case; nothing covers the next day.

The problem is only that **INV-4's own text admits no exception** ("A rejected company never re-enters a Deck") while FR-18 creates one. An invariant with a silent exception is an invariant that will be violated by someone reading only §5. Fix is one clause: "…except by the immediate undo affordance of FR-18."

**Known-limits caveat:** FR-9's guarantee is only as strong as its matching key, and the PRD says so — `[ASSUMPTION: matching on normalized name plus website domain is sufficient]`, with A9 Q4 naming the failure cases (no website; Places and web results disagreeing on name). Honestly flagged, not a defect.

### Verdict

Enforced. Amend INV-4's wording to acknowledge FR-18.

---

## INV-5 — Human gates are real

> **INV-5 — Human gates are real.** Two human decisions are mandatory and cannot be automated away: what gets pursued (curation) and what gets sent (approval). Constrains FR-16, FR-26, FR-31.

**This is the weakest invariant in §5. Two of its three named FRs do not enforce what it claims, and the gate it names "approval" has no approval requirement anywhere in the document.**

### Gate 1 — what gets pursued

**FR-16 is a mis-citation.** FR-16 is *Acceptance claims the Lead for the acting Member* — it governs ownership and concurrency, not whether a human decision is required. Its consequences are all about Owner assignment and simultaneous-claim resolution. It would be fully satisfied by a machine that auto-accepted every Lead above relevance 0.7.

The FR that actually gives Gate 1 teeth is **FR-21** ("No Lead with Status `discovered` is ever subjected to Contact Hunt") — nothing expensive happens without a human acceptance. INV-5 does not cite it.

**Gap A6 (low-medium):** nothing in §4 forbids a bulk or automated accept. FR-15 establishes one keystroke per decision but does not forbid an "accept all visible" affordance, and SM-C3 only warns against making rejection feel costly. If Gate 1 is meant to be per-Lead and human, an FR should say so.

### Gate 2 — what gets sent

**Gap A7 (HIGH): there is no approve action.** §4.7 is titled "**Approve** and Hand-off — Human Gate 2." It contains FR-29, FR-30, FR-31. **None of them defines approving a Draft.** Meanwhile:

- The Glossary keeps the state: "**Draft Status** — `drafted`, `approved`, `sent`, or `replied`."
- `addendum.md` §A2 makes the Unresolved Queue *depend* on it: "A deferred email is one with `copiedAt` set and status still `approved`; that pair *is* the Unresolved Queue."

So the addendum's central mechanism for FR-31 is defined in terms of a state that no requirement in §4 can ever produce. Either drafts are silently auto-`approved` on generation — in which case the approval gate INV-5 declares mandatory does not exist — or FR-31's Unresolved Queue is unreachable. Both readings are broken.

FR-31's actual constraint is a *post-copy* one:

> - After a copy, the Member must either mark the Draft sent or explicitly defer it.

Nothing requires the Member to read or approve *before* copying. A Member can copy an unread draft into Gmail and send it; the forced Resolution catches the bookkeeping but not the review. That is a hand-off gate, not an approval gate.

This is also a fidelity break — see Finding B2 in Task B.

**Gap A8 (medium): the "kill" path is missing.** `CLAUDE-CONTEXT.md` §3 specifies Gate 2 as "User edits / approves / **kills**." FR-30 names a button — "Buttons name their effect — 'Copy email', 'Mark sent', '**Reject lead**'" — for an action **no FR defines**. What happens when an accepted, owned Lead is rejected at Gate 2? Does it enter the Graveyard (interacting with INV-4)? Does its Owner clear? Is its Draft discarded? Unspecified.

### Does any other FR violate or weaken INV-5?

FR-26 is genuinely strong on the drafting gate — "No Draft is generated as a side effect of acceptance or of a successful Contact Hunt" — and correctly implements `CLAUDE-CONTEXT.md` §4's locked "Drafting: user explicitly selects which companies get a draft." No FR weakens it.

### Verdict

**Half-toothless.** Gate 1 is enforced by an FR that INV-5 does not name (FR-21) while the FR it does name (FR-16) enforces nothing about human decision-making. Gate 2's approval step does not exist as a requirement, leaving §4.7's title, the `approved` enum value, and the addendum's Unresolved Queue definition all pointing at a hole. Required fixes: add an FR defining approval (and one defining kill/reject-at-Gate-2), and re-point INV-5 at FR-21, FR-26, and the new approval FR.

---

## INV-6 — Sending is manual

> **INV-6 — Sending is manual.** SLOP never transmits email. The Member copies and sends from their own account. Constrains FR-30, FR-31.

### Do the named FRs enforce it?

**They are consistent with it; neither prohibits transmission.** FR-30 makes Copy the primary action and FR-31 records the manual outcome. The actual prohibition lives outside §4:

> §6: "**SLOP does not send email.** No SMTP, no Gmail API send, no scheduling, no sequences, no follow-up automation."
> §10.1: "Manual sending from a Member's own Gmail is the compliance strategy. It is load-bearing, not incidental… Any future change here requires a deliberate compliance review."

**Gap A9 (low):** INV-6 is the only invariant whose enforcement is entirely negative-space — it is guaranteed by the absence of a sending FR plus a Non-Goal, not by any consequence in §4. That is acceptable (you cannot test for code you did not write), but the citation is slightly dishonest: FR-30 and FR-31 *presuppose* INV-6 rather than *constrain* it. Note also that "Marking sent" (FR-31) is an unverifiable self-report — correctly so, since no integration exists, and SM-6 measures resolution completeness rather than actual sending.

### Verdict

Honored throughout. No FR anywhere in §4 introduces a transmission path. Weakest citation of the six, but the weakness is cosmetic.

---

## Task A summary table

| Invariant | Named FRs enforce? | Weakened by | Gaps |
|---|---|---|---|
| INV-1 Provenance | FR-7 yes; FR-8 partial | **FR-28** (ungrounded company hook), FR-13 | No per-Lead provenance record (A1); scope narrowed to "existence" only |
| INV-2 Cheap before expensive | Yes — FR-11, FR-21 both absolute | **FR-18** (undo does not cancel in-flight hunt) | No trigger FR for Contact Hunt (A3) |
| INV-3 Confidence over certainty | Yes — FR-23, FR-29 | **FR-25** (Member sets own Confidence, can write `verified`) | Relevance degraded-basis recorded but not displayed (A4); `found` unauditable (A5) |
| INV-4 Permanent rejection | Yes — FR-9, FR-17, +FR-33 | FR-18 (acknowledged in §13 Q7, unacknowledged in INV-4) | Invariant text admits no exception |
| INV-5 Human gates | **No** — FR-16 is a mis-citation; no approval FR exists | — | **No approve action (A7, high)**; no kill action (A8); nothing forbids bulk accept (A6) |
| INV-6 Sending is manual | Presupposed, not constrained | — | Enforcement lives in §6/§10.1, not §4 (A9, cosmetic) |

---

# TASK B — Deviation Honesty

## B.1 Walk of `CLAUDE-CONTEXT.md` §4 "Locked decisions"

| §4 locked decision | PRD position | Declared in §12? | Verdict |
|---|---|---|---|
| "Scope: LSU TigerRacing only. Single user, single team. No multi-tenancy." | Multi-Member, shared store, ownership (§4.8, FR-32…34) | **Yes**, row 1 | Correctly declared. Note the deviation is narrower than the row implies: *single team* and *no multi-tenancy* remain honored (§6: "Single team, no multi-tenancy"). Only *single user* changed. |
| "Team context: one hand-written markdown file (`context/team.md`), read off disk and inlined into prompts." | Honored — FR-1, FR-2, A6, §7.2 keeps in-app editing out of scope | n/a | Honored. §12 correctly does not list it. |
| "No vector database / RAG / embeddings." | Honored — §6 restates it verbatim in substance | n/a | Honored. |
| "Sending: copy-paste into Gmail. Nothing automated." | Honored — INV-6, §6, §10.1, FR-30 | n/a | Honored. |
| "Drafting: user explicitly selects which companies get a draft." | Honored — FR-26 with a negative consequence | n/a | Honored, and well enforced. |
| "Local-first: runs on a laptop. No cloud deploy needed." | Broken — app is deployed, store is hosted (A1, A3) | **Yes**, row 2 | Correctly declared. |

**§4 result: clean. Both broken locked decisions are declared.**

## B.2 Walk of `CLAUDE-CONTEXT.md` §11 "Do NOT"

### 1. "Do not let the AI be the source of company facts. Ever."

> **FINDING B1 — UNDECLARED BREAK. Highest severity in this review.**

The PRD does not carry this rule forward as written. It restates it as INV-1, narrowed to existence:

> INV-1: "…it may never be the source of a company's **existence**."

and §1 Vision narrows it the same way: "nothing enters the lead store unless a real service returned it."

The word the source spec chose is **facts**, not *existence*, and it is emphasized ("Ever."). Two FRs then require the model to author company facts with no grounding constraint:

- **FR-28**: "The body contains a hook referencing something specific to that company, not only Bucket-level generality." Nothing requires the hook to derive from retrieved text. Nothing forbids inventing one when nothing was retrieved. The output goes to a real business under the team's name.
- **FR-13**: "It states why *this* company relates to *this* team, not a generic description of the company" — combined with FR-12's degraded path, this can be an ungrounded model claim about a company whose site was never fetched, rendered on the card the Member uses to decide.

That the authors understood the rule is clear from `addendum.md` §A5, which applies it correctly to exactly one stage: "*this is extraction, not invention — the text must be on the page*." The rule is enforced for contacts and abandoned for drafting and preview, and **§12 does not record the narrowing.** A downstream reader who trusts §12's completeness will believe §11's first bullet is intact.

This is not a hypothetical: `prd.md` §10.1 identifies the resulting harm ("A hallucinated company or a wrong recipient is reputational damage to the team") and §2.1 makes it a Job To Be Done ("**Don't make me look like an idiot** … A hallucinated company, a wrong contact, or an email that reads like a mail merge costs the team credibility").

**Required:** either (a) restore INV-1 to the full "no AI-sourced company facts" scope and add grounding consequences to FR-28 and FR-13, or (b) if the narrowing is intentional, declare it in §12 as a deviation with its reasoning — but (a) is clearly correct, since nothing about multi-Member deployment motivates weakening it.

### 2. "Do not build automated email sending."

Honored. §6, §10.1, INV-6. No FR introduces a send path. Not a deviation; correctly absent from §12.

### 3. "Do not add: Docker, Kubernetes, microservices, a job queue (BullMQ/Redis), a Postgres server, a vector database, or a cloud deploy."

- **Cloud deploy + hosted store:** broken, **declared** in §12 row 2. See B.3 for an assessment of the reason and a wording concern.
- **Job queue:** honored, and defended on the source spec's own grounds — `addendum.md` §A4: "**Not a job queue.** `CLAUDE-CONTEXT.md` §11 forbids BullMQ/Redis, and it is right at this scale… Server actions plus a persisted run record are sufficient." A persisted run record is not a broker; this is a fair reading, not an evasion.
- **Postgres server:** honored in letter (libSQL, not Postgres) and argued in spirit (A3).
- **Docker/K8s/microservices/vector DB:** honored; §6 restates the prohibition.
- **New infrastructure not on the prohibited list** — Google OAuth provider, a `members` table, an Allowlist — is additive rather than prohibited, and is partially declared in §12 row 5.

### 4. "Do not move the deep hunt before curation."

Honored, and honored *loudly*. §12 closes with an explicit non-deviation note, and `addendum.md` §A7 records that both the inversion and a middle path ("a cheap contact pass gates entry to the Deck") were considered and rejected by the user. FR-21's consequences enforce it. This is the model of how the rest of §12 should read.

### 5. "Do not treat a guessed email as verified."

Honored in the pipeline (FR-23) and the UI (FR-29). **Undermined, though not declared as a deviation, by FR-25** — see Task A, INV-3. I classify this as an invariant hole rather than an undeclared deviation, because there is no sign the authors intended to relax the rule; A5 explicitly says "Until it is [defined], nothing should be written as `verified`." But the effect is that one code path can label a guess `verified`, and the addendum's own warning has no FR behind it.

### 6. "Do not build a `contacts` table until multiple contacts per lead are actually needed."

Honored, twice and in matching language. §7.2: "contact fields stay flat on the Lead. Split only if Contact Hunt starts producing multiple candidates per company that all need keeping. Not before." A2 repeats it. §12 row 5 also notes "The contacts-table prohibition is unchanged."

### 7. "Do not design the UI like a marketing page."

Honored. §11 carries `CLAUDE-CONTEXT.md` §8's design direction almost verbatim — internal power tool, purple/gold as accents only, tabular figures, motion only where it does work, no hero/gradients/ambient animation. §6 keeps "No mobile" as an explicit non-goal per §8's "Mobile responsiveness is a non-goal."

**§11 result: one undeclared break (item 1). One rule (item 5) technically honored but holed.**

## B.3 Are §12's stated reasons sound?

| Row | Reason given | Assessment |
|---|---|---|
| 1. Multi-Member | "The tool is a team deliverable, and a shared Graveyard plus collision prevention only work if the store is shared." | **Sound.** The Graveyard is explicitly collective memory in `CLAUDE-CONTEXT.md` §7 ("so broad search never re-surfaces a company the user already dismissed"), and per-Member graveyards would defeat it. A7 shows three cheaper identity alternatives were considered and rejected on stated grounds. Not a rationalization. |
| 2. Hosted store / deploy | "Direct consequence of sharing. Mitigated by staying on SQLite semantics." | **Sound but under-stated.** The consequence chain is real, and A3 argues the spirit correctly: "the prohibition is about operational burden, not about SQL dialect," leaning on `CLAUDE-CONTEXT.md` §5's own escape hatch ("swaps to Postgres later by changing the driver"). Two concerns: (i) the row's "Change" column says only "Lead Store is hosted rather than a local file; the app is deployed" and never says a third-party managed service and a cloud host are now hard dependencies; (ii) **§6 quietly rewords the prohibition** — `CLAUDE-CONTEXT.md` §11 forbids "a Postgres server," but §6 renders it as "no **self-managed** database server." A reader of §6 alone would not know the rule was altered. The alteration is covered by row 2, but the rewording should be flagged rather than folded in silently. |
| 3. In-app stage execution | "Members are ME students without repository clones, Node, or API keys. Without this the tool is unusable by everyone but the maintainer." | **Sound.** Follows necessarily from row 1. A4 also preserves the CLI path for the maintainer, so nothing is actually lost. |
| 4. Drop `snoozed` | "No defined behavior and no remembered intent behind it." | **Overstated — mild rationalization.** The claim that there was no defined behavior is not accurate: `CLAUDE-CONTEXT.md` §3 defines the Curate stage as "User accepts / rejects / snoozes fast," §8 assigns it a keystroke ("`S` snooze"), and §7 makes it a first-class enum value. What is genuinely absent is any specification of *what happens to a snoozed lead afterward* — no re-surfacing rule, no timer, no queue. The correct reason is "no defined exit behavior, and the Deck plus Discovery-on-demand makes deferral unnecessary," not "no defined behavior and no remembered intent." The decision is defensible; the justification overclaims. |
| 5. Flat contacts + Owner | "Required by Claim on Accept. The contacts-table prohibition is unchanged." | **Sound for the Owner field.** See B.4 for a framing objection. |

## B.4 Does §12 claim a deviation that isn't one?

**Row 5 is half a non-deviation.** Its "Locked decision" column reads "§7 flat contact fields on the Lead" and its "Change" column begins "**Retained**". Declaring that a rule was *kept* inside a deviations table is a category error — it inflates the apparent count of declared deviations and, more practically, it means the row's real content (an added `ownerId`, plus Member identity and an Allowlist) is filed under the wrong heading. Those additions are consequences of row 1 and belong there or in their own row titled for what actually changed. The addendum handles this better: A2 lists `leads.ownerId`, `leads.acceptedAt`, `emails.copiedAt`, and a `members` table as concrete schema changes, and only `emails.copiedAt` has no §12 counterpart at all.

**Row 1 slightly over-claims.** "Single user, single team. No multi-tenancy" is quoted whole, but only "single user" was broken. Reading the row as written suggests multi-tenancy is now on the table, which §6 explicitly denies.

## B.5 Additional undeclared divergences from the source spec (outside §4/§11)

These are not "locked decisions" and therefore not strictly §12's obligation, but two are load-bearing enough to flag.

> **FINDING B2 — the approve/kill actions at Human Gate 2 are dropped without declaration.** Medium-high severity.

`CLAUDE-CONTEXT.md` §3 specifies Gate 2 as: "**Approve** — Human gate #2. User edits / approves / kills." §8 Screen B specifies: "Draft view: editable subject + body, **Copy to clipboard** as the primary action…, **then mark approved/sent**."

The PRD keeps the *title* ("§4.7 Approve and Hand-off — Human Gate 2"), the *invariant* (INV-5, "what gets sent (approval)"), and the *enum value* (`approved`) — but ships **no FR for approving and no FR for killing**. §7.1's in-scope list confirms the omission: "Drafts View with visible Confidence, editable Drafts, Copy email, forced Resolution, Unresolved Queue" — no approve. It is replaced, apparently by accident rather than decision, with the newly invented forced-Resolution mechanism. See Task A Gaps A7 and A8; note especially that `addendum.md` §A2 defines the Unresolved Queue as `copiedAt` set + status `approved`, so the omission breaks the addendum's own mechanism.

If the replacement was deliberate, §12 should carry a row: "§3/§8 explicit approve step → replaced by forced Resolution after copy." If it was not deliberate, an FR is missing.

> **FINDING B3 — `CLAUDE-CONTEXT.md` §10's open decision was resolved; §12 does not record the resolution.** Low severity.

§10 instructs: "When the deep hunt finds **nothing solid**… Options: drop the lead, draft to the general inbox anyway, or flag it for manual hunting. **Ask the user before implementing a behavior here.**" The PRD picks the third option (FR-24, FR-25, UJ-2) and A7 indicates the user was consulted ("The user chose the original ordering outright"). That satisfies the instruction. But §12 records only the *ordering* question in its "Explicitly not changed" note, not the *dead-end* resolution. One line in §12 or §13 would close the loop for a reader who only has these three files.

**Additive machinery not present in the source spec** — forced Resolution, the Unresolved Queue, `emails.copiedAt`, Batch size control, Bucket definitions in the Team Context — is new but motivated (sharing makes "who contacted whom" collective knowledge, per §4.8) and does not contradict `CLAUDE-CONTEXT.md`'s closing rule "Add complexity only when a real need shows up." The one item worth watching is FR-34 + §13 Q3: every Member can add anyone to the Allowlist, which makes FR-32's gate self-modifying by any holder. §7.2 flags it as "a real exposure," which is honest, but there is no invariant covering access control — §5 has nothing corresponding to the privacy commitment in §10.2.

---

# Consolidated Findings, by severity

1. **B1 / INV-1 (HIGHEST) — Undeclared break of `CLAUDE-CONTEXT.md` §11: "Do not let the AI be the source of company facts. Ever."** INV-1 narrows the rule to a company's *existence*; FR-28 then requires an AI-authored company-specific hook and FR-13 an AI-authored company-specific relevance line, neither constrained to retrieved text. Not recorded in §12. Fix: restore INV-1's scope and add grounding consequences to FR-28 and FR-13.
2. **A7 / B2 (HIGH) — Human Gate 2 has no approval requirement.** §4.7 is titled "Approve" and INV-5 declares approval mandatory, but no FR defines approving a Draft. `addendum.md` §A2 defines the Unresolved Queue in terms of the unreachable `approved` state. The "kill" action from `CLAUDE-CONTEXT.md` §3 is likewise undefined despite FR-30 naming its button. INV-5 is the invariant with the least teeth.
3. **A2 (MEDIUM-HIGH) — FR-18 undo vs FR-21.** Undo restores Status `discovered` but nothing cancels the Contact Hunt that acceptance started, so an unaccepted Lead can be under browser automation — violating INV-2 and FR-21's own consequence.
4. **INV-3 / FR-25 (MEDIUM) — a Member may label a hand-entered Contact `verified`,** contradicting `addendum.md` §A5 ("Until it is [defined], nothing should be written as `verified`") and unguarded by FR-23, which binds only the pipeline.
5. **A4 (MEDIUM) — INV-3 does not reach Relevance.** FR-12 records a degraded scoring basis; no FR displays it, and §11's tabular figures make a stub-derived score look identical to a fetched one on the Deck card.
6. **A1 (MEDIUM) — no provenance field.** FR-7 asserts every Lead is "traceable to a search API response" and SM-2 measures it, but FR-8 stores only a coarse `'places' | 'web'` source. Nothing to trace through.
7. **A3 (MEDIUM) — Contact Hunt has a guard (FR-21) but no trigger FR.** Automatic-on-accept exists only in UJ-1 prose.
8. **A5 (LOW-MEDIUM) — `found` is unauditable;** no FR stores the URL an address was found on, so SM-C2's "zero mislabeled Contacts" cannot be tested.
9. **INV-4 wording (LOW-MEDIUM) — the invariant admits no exception while FR-18 creates one.** Known to the authors (§13 Q7) but not reflected in §5.
10. **INV-5 citation (LOW-MEDIUM) — FR-16 does not enforce the human gate**; FR-21 does, and INV-5 does not name it. A6: nothing forbids a bulk-accept affordance.
11. **§12 row 4 (LOW) — the reason for dropping `snoozed` is overstated.** `CLAUDE-CONTEXT.md` §3, §7, and §8 all define snooze; what is missing is exit behavior.
12. **§12 row 5 (LOW) — declares a non-deviation ("Retained") and files a real addition (`ownerId`) under the wrong heading.** Row 1 over-quotes, implying multi-tenancy changed when §6 says it did not.
13. **§6 wording (LOW) — "no self-managed database server" silently rewrites §11's "a Postgres server."** Covered by §12 row 2, but the reworded restatement conceals the change from anyone reading §6 alone.
14. **B3 (LOW) — `CLAUDE-CONTEXT.md` §10's open decision (dead-end handling) was resolved in favor of flagging, but the resolution is not recorded** alongside §12's ordering note.
15. **(LOW, observation) — no invariant covers access control.** FR-34 lets any Member modify the Allowlist that FR-32 depends on; §10.2's privacy commitment has no counterpart in §5.

## What §12 gets right

Five deviations declared with reasoning, four of five reasons sound; the "Explicitly *not* changed" paragraph on hunt ordering is exactly the right instinct; `addendum.md` §A7 records five rejected alternatives with the grounds for rejection, including two that would have violated `CLAUDE-CONTEXT.md` §3/§11 (Contact Hunt before curation, and the cheap-contact-pass middle path). The deviation trail is honest in intent. Its single failure is one of scope-narrowing rather than concealment: the strongest rule in the source spec was quietly made smaller, and that change never reached the table.

---
title: "SLOP — Sponsorship Lead Outreach Pipeline"
status: final
created: 2026-07-27
updated: 2026-07-29
---

# PRD: SLOP — Sponsorship Lead Outreach Pipeline

## 0. Document Purpose

This PRD is for the LSU TigerRacing member who builds and maintains SLOP, and for the downstream architecture, UX, and epic-breakdown work that follows it. It is derived from `CLAUDE-CONTEXT.md`, which remains the authoritative statement of the system's governing principle and locked decisions. Deliberate divergences are recorded in §12.

Vocabulary is fixed in §3 and used verbatim from §3 onward. FRs are numbered globally (FR-1…FR-39) so downstream artifacts get stable references; FR-35…FR-39 were added after review and inserted without renumbering the rest. **§5 states the six data-integrity invariants that constrain every feature — read it alongside §4, since FRs cite invariants before §5 defines them.** Inferences are tagged `[ASSUMPTION]` inline and collected in §14. Technology choices, schema deltas, project layout, and rejected alternatives live in `addendum.md` — this document states capabilities, not mechanisms.

---

## 1. Vision

LSU TigerRacing builds a new Formula SAE Electric car every season, and building it costs money the team has to raise itself. Raising it means cold-emailing companies — which today is a fully manual grind. A member opens a browser, hunts for companies that might plausibly care, digs through each company's site for a human being to address, and writes an email from scratch. Every sponsor-seeking member carries a quota of **5–10 emails per week**, and the bottleneck is not writing the emails. It is everything before the writing.

SLOP collapses that grind into a triage deck. Real search APIs find real companies; a cheap pass makes each one judgeable in a glance; the member swipes through them the way a dating app is swiped — accept, reject, next — and the system does the digging and the drafting behind them. What comes back is a finished email addressed to a real person, staged for the member to read, edit, and approve. The member copies it into their own Gmail and sends it themselves.

The framing that matters most: **this is a pipeline with a data spine, not a magic email button.** A company enters as a raw name and crawls through stages until it exits as a drafted email. Underneath, SLOP is a lightweight CRM — a durable memory of every company the team has ever looked at and what was decided about it — with an AI writer bolted on top. Treating it as a button is how it ends up hallucinating; treating it as a spine is how it stays trustworthy across a season and across the members who inherit it.

The thing SLOP refuses to do is invent. A language model is a great *writer* and a decent *judge of text*. It is **not a database and not a search engine**: asked for "machine shops in Baton Rouge" it will produce plausible companies that do not exist, and an email to a company that does not exist is the failure this entire design is built to prevent. Hence the governing principle — **AI at the edges, reliable machinery in the middle.** The AI plans the searching at the front edge and scores and writes at the back edge; real APIs do the finding in between; and **nothing enters the lead store unless a real service returned it**. Where SLOP is unsure — a guessed email address, a contact it could not confirm — it says so on the card rather than pretending.

---

## 2. Target User

### 2.1 Jobs To Be Done

- **Hit my quota without losing my week.** I owe 5–10 sponsor emails a week on top of a full course load and time in the shop. I need the finding-and-digging part to stop eating my evenings.
- **Don't make me look like an idiot.** I am writing to real businesses under the team's name. A hallucinated company, a wrong contact, or an email that reads like a mail merge costs the team credibility it can't easily rebuild.
- **Tell me who's worth the effort.** I don't know the sponsorship landscape yet. I need the system to put plausible prospects in front of me and let me trust that judgment enough to move fast.
- **Don't let me duplicate a teammate.** Several of us are working the same list. Two of us emailing the same company in the same week is embarrassing in a way that's hard to walk back.
- **Let me keep my own voice.** The draft is a starting point. I need to edit it before it goes out, and I need to be the one who presses send.

### 2.2 Non-Users (v1)

- Other FSAE teams, other student organizations, or anyone outside LSU TigerRacing. This is not a product.
- Sponsors and prospects. They never see SLOP; they receive an ordinary email from a member's Gmail.
- The general public, including anyone with an `lsu.edu` account who is not on the sponsorship subteam.

### 2.3 Key User Journeys

- **UJ-1. Marcus clears his weekly quota in one sitting.**
  Marcus, a sophomore ME on the sponsorship subteam, owes five emails by Friday and it is Wednesday night. He signs in with his LSU Google account and lands on the swipe deck, which is empty because the pool has been picked over. He asks for **20 more companies** and waits while discovery runs, watching progress rather than a frozen screen. The deck fills, sorted best-first. He works down it with one hand: company name, category, a one-line reason it's relevant, a relevance score. `R`, `R`, `A`, `R`, `F` — that last one a regional motorsport supplier that obviously knows what Formula SAE is. Eight accepts, twelve rejects, under four minutes. Behind him, contact hunting starts on the eight he kept. He moves to Drafts, sees six leads with real contacts and two flagged as dead ends, selects the six, and drafts. He reads each one, fixes a sentence in two of them, copies each into Gmail, sends, and marks each sent. Quota cleared in one sitting.
  **Edge case:** if a company he's swiping had already been accepted by a teammate, it never reached his deck at all — claim-on-accept removed it the moment they took it.

- **UJ-2. Dana hits a dead end and doesn't lose the lead.**
  Dana accepted a promising local fabrication shop yesterday. The contact hunt has finished and found nothing usable — the site is a single page with a contact form and no email anywhere. In Drafts, the lead appears **flagged**, not hidden and not silently dropped, labeled with confidence `none`. Dana can see at a glance that this one needs a human: a LinkedIn search, a phone call, a walk-in. She spends two minutes finding the shop owner's email herself, types it into the lead, and marks it `found`. The draft generates against a real person. The system did not pretend, and it did not throw the lead away.

- **UJ-3. Ricky retunes the buckets between campaigns.**
  Ricky maintains SLOP. Last campaign's discovery kept surfacing retail businesses that were never going to sponsor an engineering team, and the two best sponsors came from a category nobody had written down. Between campaigns, Ricky edits the team context file in the repo — sharpening the bucket descriptions, adding the category that worked, adding an exclusion for the one that didn't — commits, and redeploys. The next discovery run plans its searches from the new prose. No code changed.

---

## 3. Glossary

- **Lead** — one company in the store. Has exactly one **Status**, at most one **Owner**, at most one **Contact**, and zero or more **Drafts**. Created only by **Discovery**.
- **Lead Store** — the persistent set of all Leads ever discovered, in every Status, including rejected ones. Sized at roughly 500–1000 Leads per season. De-duplication runs against the entire Lead Store regardless of Status.
- **Status** — a Lead's position in the pipeline: `discovered`, `accepted`, or `rejected`. Every Lead is in exactly one at all times.
- **Graveyard** — the subset of the Lead Store with Status `rejected`. Permanent. Its purpose is to guarantee a rejected company never re-enters a Deck.
- **Member** — a person on the sponsorship subteam, identified by their LSU Google account and present on the **Allowlist**. All Members have identical permissions in v1.
- **Allowlist** — the explicit set of email addresses permitted to use SLOP. Distinct from domain restriction.
- **Owner** — the Member who accepted a Lead. Assigned by **Claim on Accept**. A Lead has at most one Owner. Ownership is exclusive but not permanent — see **Release** and **Takeover**.
- **Claim on Accept** — the rule that accepting a Lead assigns its Owner and removes it from every other Member's Deck and Drafts View.
- **Release** — an Owner returning a Lead to the unowned pool. Status returns to `discovered`; the Lead is not rejected and does not enter the Graveyard.
- **Takeover** — any Member claiming a Lead whose Owner is no longer on the Allowlist. Exists because a graduating Member would otherwise strand their Leads permanently.
- **Provenance** — the record, stored on every Lead, of the query that found it and the identifier of the API response that returned it. What makes INV-1 auditable rather than asserted.
- **Team Context** — the hand-maintained markdown file in the repository holding the team's identity, narrative, sponsorship tiers, ROI story, **Bucket** definitions, and prospect criteria. Inlined into every AI prompt. Single source of truth for what SLOP knows about TigerRacing and what it considers a good prospect.
- **Bucket** — a named category of target company defined in prose in the Team Context (e.g. local fabrication, motorsport supply, engineering firms that recruit graduates). **Search Plans** are organized by Bucket.
- **Search Plan** — the set of search queries the AI generates from the Team Context at the start of Discovery. Contains **queries, never company names**.
- **Discovery** — the stage that executes a Search Plan against real search APIs and normalizes results into Leads. Produces a **Batch**.
- **Batch** — the set of Leads produced by one Discovery run. Default size 20, Member-adjustable.
- **Preview** — the cheap pass over every newly discovered Lead: fetch the site, extract category, assign **Relevance** and **Why Relevant**. Runs on all Leads.
- **Relevance** — a score from 0 to 1 assigned during Preview, judged against the prospect criteria in the Team Context. Sorts the Deck.
- **Why Relevant** — a one-line justification produced during Preview, shown on the card. Exists so the Member can judge without leaving the Deck.
- **Deck** — the curation surface: Leads with Status `discovered`, unowned, sorted by Relevance descending. **Human Gate 1**.
- **Contact Hunt** — the expensive stage that finds a named person and email address for an accepted Lead. Runs **only** on Leads with Status `accepted`. Escalates from cheap fetch to browser automation only when a page requires it.
- **Contact** — the person found by Contact Hunt: name, role, email, and a **Confidence** label.
- **Confidence** — how sure SLOP is about a Contact: `verified`, `found`, `guessed`, or `none`. Always displayed. `none` means no usable Contact exists — whether the Contact Hunt found nothing or a Member marked it so — and the Lead is a **Dead End**.
- **Dead End** — an accepted Lead whose Contact Hunt produced Confidence `none`. Flagged for manual work, never dropped, never hidden.
- **Knows FSAE** — a per-Lead flag set by the Member during curation, selecting which email template the **Draft** uses. Defaults to false.
- **Draft** — an AI-written email for a Lead: subject and body. Has exactly one **Draft Status**.
- **Draft Status** — `drafted`, `approved`, `sent`, or `replied`.
- **Drafts View** — the surface showing a Member's owned accepted Leads and their Drafts. **Human Gate 2**.
- **Resolution** — the forced choice after a Member copies a Draft: mark it sent, or explicitly defer it. There is no third path.
- **Unresolved Queue** — Drafts that were copied and deferred rather than marked sent. Visible so nothing is silently lost.

---

## 4. Features

### 4.1 Team Context

**Description:** A single hand-maintained markdown file in the repository is the only thing SLOP knows about TigerRacing, and it is read at runtime and inlined into every AI prompt. It carries two shapes deliberately: **structured facts** the Search Plan is built from (electric, Louisiana, motorsport, engineering recruiting, sponsorship tiers, 501(c)(3) status) and a **prose narrative** the Draft writer riffs on. One shape cannot serve both consumers — the query planner needs clean facts, the email writer needs something with a voice.

Bucket definitions and prospect criteria live here as prose, so retuning what SLOP considers a good prospect means editing sentences, not weights. This is the right trade for judgment that drifts every season. It has a boundary: prose gives *soft* judgment, and a model will occasionally override an instruction it finds a compelling reason to ignore. Rules that must never be violated are implemented as filters in the pipeline, not written into the file. Realizes UJ-3.

Because SLOP is deployed rather than run from a laptop, editing this file requires a commit and a redeploy. In practice only the maintainer changes it, even though v1 grants all Members identical permissions. This is accepted for v1 and revisited with roles in v2.

**Functional Requirements:**

#### FR-1: Team Context is read at runtime

The system reads the Team Context file at the start of every AI-invoking stage.

**Consequences (testable):**
- Discovery, Preview, Contact Hunt, and Draft each read the file at invocation; none embed a cached copy.
- If the file is missing or empty, the invoking stage fails with an explicit error naming the file, and does not proceed with an empty prompt.

#### FR-2: Team Context carries both structured facts and prose narrative

**Consequences (testable):**
- Search Plan generation receives the facts and Bucket definitions.
- Draft generation receives the narrative, sponsorship tiers, and ROI framing.

#### FR-3: Prospect criteria are defined in prose in the Team Context

**Consequences (testable):**
- Changing prospect criteria requires no code change.
- Relevance scoring prompts include the current criteria text verbatim.

#### FR-4: Hard exclusions are enforced in code, not prose

Rules that must never be violated are enforced by the pipeline after the model returns, independent of prompt text.

**Consequences (testable):**
- A company matching a hard exclusion is discarded even if the model scored it highly.
- Hard exclusions are enumerable and testable without invoking a model.

**Notes:** `[NOTE FOR PM]` The initial hard-exclusion set is not yet defined. See §13 Q1.

---

### 4.2 Discovery

**Description:** A Member asks for more companies. The AI reads the Team Context and writes a Search Plan — **queries organized by Bucket, never company names**. Those queries fire at real search APIs: a places/local API for geographically-scoped categories, a web search API for national brands and engineering firms. Results are normalized into Leads and written to the Lead Store. The AI never contributes a company; it only contributes the questions asked. Realizes UJ-1, UJ-3.

Every result is de-duplicated against the entire Lead Store before insert, across every Status. A company in the Graveyard never returns to a Deck no matter how many times a query surfaces it — that permanence is the whole point of keeping rejects.

Discovery is Member-triggered from the app. Members do not have terminals, repository clones, or API keys, so this stage cannot be a script.

**Functional Requirements:**

#### FR-5: A Member triggers Discovery from the application

Any Member can request a new Batch from the UI without using a command line. Realizes UJ-1.

**Consequences (testable):**
- Discovery is invocable with no local environment, no repository clone, and no API keys held by the Member.
- API credentials are held server-side and are never exposed to the client.

#### FR-6: Batch size defaults to 20 and is Member-adjustable

**Consequences (testable):**
- Absent input, Discovery targets 20 new Leads.
- The Member can set a different target before running.
- Discovery may return fewer than the target when queries are exhausted or everything found was a duplicate; the shortfall is reported, not silently padded.

#### FR-7: The AI produces a Search Plan of queries, never companies

**Consequences (testable):**
- Search Plan output contains only search query strings grouped by Bucket.
- No company name enters the Lead Store from model output.
- Every Lead in the store is traceable to a search API response.
- Model output is obtained via structured output so it parses as data, not prose.

#### FR-8: Queries execute against real search APIs

**Consequences (testable):**
- Local and geographic Buckets execute against the places API; national and firm Buckets execute against the web search API.
- Each resulting Lead records which source produced it.

#### FR-9: Discovery de-duplicates against the entire Lead Store

**Consequences (testable):**
- A company already present in any Status — including `rejected` — is not inserted again.
- A rejected company surfaced by a later query never appears in any Deck.
- De-duplication is resilient to trivial name variance. `[ASSUMPTION: matching on normalized name plus website domain is sufficient at this scale; no fuzzy-matching service is warranted for ~1000 rows.]`

#### FR-10: The Member sees progress while Discovery runs

**Consequences (testable):**
- The UI shows that Discovery is running and reports completion with a count of new Leads.
- The Member can navigate away and return without losing the run.
- A failed run reports the failure and does not leave the Lead Store populated with unpreviewed Leads.

#### FR-35: Every Lead records the provenance of its discovery

Each Lead stores the query that produced it, an identifier from the originating API response, the source API, and the Bucket the query came from.

**Consequences (testable):**
- Given any Lead, the query and the API record that produced it can be retrieved.
- A Lead with no retrievable provenance is detectable by inspection, which is what makes SM-2 auditable rather than merely asserted (INV-1).
- Bucket attribution is stored, so SM-4 *can* be read per Bucket if someone asks. No reporting surface is built for it (§7.2).

---

### 4.3 Preview

**Description:** The cheap pass, run over every Lead in a new Batch. Fetch the site, parse the HTML, regex out any email address the page already lists, determine a category, and produce a Relevance score and a one-line Why Relevant judged against the prospect criteria in the Team Context. This is deliberately shallow — it exists only to make a Lead judgeable in a glance, because the Member is about to decide its fate in roughly a second.

Preview runs on everything. The expensive work runs only on survivors. That ordering is the system's cost architecture, not an optimization — which is also why anything Preview already has in hand is kept rather than rediscovered: an email visible on the homepage should not be fetched twice.

**Functional Requirements:**

#### FR-11: Preview runs on every newly discovered Lead

**Consequences (testable):**
- Every Lead reaching a Deck has a Relevance score and a Why Relevant line.
- Preview uses cheap fetch and parsing only; it never invokes browser automation.
- Any email address plainly listed on the fetched page is extracted and retained on the Lead as a candidate, so Contact Hunt does not repeat the fetch (INV-2).
- Any Contact later built from a Preview-retained address is labeled no stronger than `found`, and never `verified`.

#### FR-12: Preview assigns Relevance from 0 to 1 against Team Context criteria

**Consequences (testable):**
- The score is produced via structured output, not parsed from prose.
- A Lead whose site cannot be fetched still receives a score from available search-API metadata, and its degraded basis is recorded.
- A score derived from a degraded basis is visually marked wherever it is displayed, so a stub-derived score never renders identically to one backed by a fetched page (INV-3).

#### FR-13: Preview produces a one-line Why Relevant

**Consequences (testable):**
- The line is short enough to render on a card without truncation or expansion.
- It states why *this* company relates to *this* team, not a generic description of the company.
- **Every company-specific claim in the line traces to retrieved text** — the fetched page or the search-API record. The model may summarize and phrase; it may not supply a fact about the company that was not retrieved (INV-1).

---

### 4.4 Curate — Human Gate 1

**Description:** The swipe Deck, and the screen the whole tool lives or dies on. It shows unowned Leads with Status `discovered`, sorted by Relevance descending so the best land first. Each card shows only what's needed to judge: name, category, website link, Why Relevant, Relevance, source. The Member rejects far more than they keep, so every interaction is built for velocity — keyboard-first, one keystroke per decision, no confirmation dialogs, no modals in the hot path, undo instead of "are you sure," and the row clearing instantly rather than after a round trip. Realizes UJ-1.

The Member also sets **Knows FSAE** here, because they are already looking at the company and it is the cheapest moment to know. This is reconciled with the one-keystroke rule by giving accept two keys rather than adding a step: `A` accepts with Knows FSAE false, `F` accepts with Knows FSAE true. The default is false because the error is asymmetric: an insider email to someone who has never heard of Formula SAE can't be evaluated and won't be answered, while over-explaining to someone who already knows costs a skimmed paragraph.

Accepting claims the Lead. It leaves every other Member's Deck at that moment, which is how two Members never work the same company.

**Functional Requirements:**

#### FR-14: The Deck shows unowned `discovered` Leads sorted by Relevance descending

**Consequences (testable):**
- Leads with Status `accepted` or `rejected` never appear.
- A Lead owned by another Member never appears. Realizes UJ-1 edge case.
- Higher Relevance appears earlier.

#### FR-15: One keystroke completes one decision

`A` accepts (Knows FSAE false), `F` accepts (Knows FSAE true), `R` rejects, `J`/`K` and arrow keys navigate.

**Consequences (testable):**
- No decision requires a confirmation dialog or opens a modal.
- Shortcuts are visible in the UI, not hidden knowledge.
- Every action is also reachable by mouse.

#### FR-16: Acceptance claims the Lead for the acting Member

**Consequences (testable):**
- Status becomes `accepted`, Owner is set to the acting Member, and the time of acceptance is recorded.
- The Lead disappears from all other Members' Decks.
- If two Members act on the same Lead simultaneously, exactly one claim succeeds and the other is told the Lead was taken — never a silent failure, never a double claim.
- Acceptance is the pursuit gate of INV-5: no Lead reaches Contact Hunt or Draft without one.

#### FR-17: Rejection is permanent and enters the Graveyard

**Consequences (testable):**
- Status becomes `rejected` and the Lead is never surfaced in a Deck again, by any Member.
- The Lead remains in the Lead Store for de-duplication.

#### FR-18: Every action is undoable immediately after it is taken

**Consequences (testable):**
- A brief undo affordance appears after each decision and restores the prior Status and ownership.
- Undo is available without leaving the Deck.

#### FR-19: The row clears optimistically

**Consequences (testable):**
- The card clears on keypress, not on server response.
- A failed mutation restores the card and tells the Member, rather than leaving the UI and the store disagreeing.

#### FR-20: The empty Deck invites action

**Consequences (testable):**
- The empty state offers running Discovery, with the trigger present on the same screen.

---

### 4.5 Contact Hunt

**Description:** Runs **only** on accepted Leads — never before curation. Deep hunting is slow, costly, and gets blocked, and the great majority of Leads are rejected, so running it earlier would spend the expensive budget on companies headed for the Graveyard. It starts from whatever Preview already retained (FR-11), tries the cheap path next, and escalates to browser automation only when a page genuinely requires rendering.

Acceptance starts the hunt automatically, so the work happens behind the Member while they keep swiping. That makes the undo in FR-18 a cancellation as well as a state reversal — a Lead that is no longer accepted must not still be under browser automation, or INV-2 is violated by a race rather than by a design choice.

What it produces is a Contact with a **Confidence** label, and the label is the point. A `guessed` email — a pattern inferred from a name and a domain — is useful and is also frequently wrong, and it must never be presented as though it were confirmed. Where SLOP doesn't know, it says so.

When the hunt finds nothing usable, the Lead becomes a **Dead End**: Confidence `none`, kept, and flagged for manual work. It is not dropped and it is not hidden. Because the Deck does not require a confirmed contact before a Member swipes, dead ends are a normal outcome rather than an edge case. Realizes UJ-2.

**Functional Requirements:**

#### FR-21: Contact Hunt runs only on Leads with Status `accepted`

**Consequences (testable):**
- No fetch, model call, or browser automation is issued on behalf of a Lead whose Status is not `accepted` (INV-2, INV-5).

#### FR-22: The hunt escalates from cheap fetch to browser automation only on demand

**Consequences (testable):**
- Browser automation is invoked only after cheap fetch fails on a page that requires rendering.
- The escalation is recorded so its frequency is observable.

#### FR-23: Every Contact carries a Confidence label

Confidence is one of `verified`, `found`, `guessed`, `none`.

**Consequences (testable):**
- No Contact is stored without a Confidence value.
- An email inferred from a name-and-domain pattern is labeled `guessed`, never `found` or `verified`.

#### FR-24: A Lead with no usable Contact becomes a flagged Dead End

**Consequences (testable):**
- Confidence is set to `none`; the Lead retains Status `accepted` and its Owner.
- The Lead appears in the Drafts View with a visible Dead End flag.
- The Lead is neither deleted nor hidden from its Owner. Realizes UJ-2.

#### FR-25: A Member can enter or correct a Contact manually

**Consequences (testable):**
- The Owner can supply name, role, and email for any owned Lead, including a Dead End.
- The Member sets the Confidence for a manually entered Contact, choosing from `found`, `guessed`, or `none`. Realizes UJ-2.
- `verified` is not selectable by a Member. No path — automatic or manual — may write `verified` until the operation that earns it is defined (§13 Q5). This keeps INV-3 from being defeated by the one path that bypasses the hunt.
- A manually entered Contact is distinguishable from a hunted one, so a Member reviewing later knows which claims a human made.

#### FR-36: Contact Hunt starts on acceptance and stops when acceptance is withdrawn

**Consequences (testable):**
- Accepting a Lead (FR-16) queues its Contact Hunt without further Member action. Realizes UJ-1.
- Undo (FR-18) cancels any Contact Hunt already started for that Lead; no browser automation continues against a Lead whose Status is not `accepted` (INV-2).
- A cancelled hunt leaves no partial Contact on the Lead.
- No Contact Hunt is triggered by any event other than acceptance.

**Feature-specific NFRs:**
- Hunts run concurrently with continued swiping; a Member is never blocked waiting for one (UJ-1).

**Notes:** `[NOTE FOR PM]` Automatic triggering means the expensive stage fires without a Member ever confirming spend. This is the single largest cost exposure in the design and it interacts directly with §13 Q2.

---

### 4.6 Draft

**Description:** The payoff. For Leads the Member explicitly selects, the AI writes a tailored email — subject and body — choosing its template from the Knows FSAE flag, weaving in the team narrative and sponsorship framing from the Team Context, and adding a hook specific to that company. Drafting is never automatic: the Member chooses which Leads get one. That is a locked decision, and it exists because generating drafts nobody asked for spends money and trains the Member to skim.

**Functional Requirements:**

#### FR-26: Drafting requires explicit Member selection

**Consequences (testable):**
- No Draft is generated as a side effect of acceptance or of a successful Contact Hunt (INV-5).

#### FR-27: The template is chosen by the Knows FSAE flag

**Consequences (testable):**
- `true` produces the variant that assumes familiarity with Formula SAE.
- `false` produces the variant that establishes what Formula SAE is before making the ask.

#### FR-28: The Draft is personalized to the specific company, from retrieved facts only

**Consequences (testable):**
- The body contains a hook referencing something specific to that company, not only Bucket-level generality.
- **Every company-specific claim in the hook traces to retrieved text** — a page fetched from that company or its search-API record. The model composes and phrases; it does not supply facts about the company (INV-1). An invented detail about a real business is the reputational failure §10.1 names, and it is not made acceptable by being flattering or plausible.
- Where no retrieved fact supports a hook, the Draft falls back to Bucket-level framing rather than inventing one.
- The body draws its team narrative and sponsorship framing from the Team Context.
- The Draft addresses the Contact by name when one is known.

**Notes:** `[NOTE FOR PM]` FR-13 and FR-28 carry the product's entire quality argument — whether the output reads as researched rather than mail-merged — and neither has a defined evaluation method. See §13 Q8.

---

### 4.7 Approve and Hand-off — Human Gate 2

**Description:** The Drafts View shows a Member's owned accepted Leads and their staged Drafts. Confidence is **visibly labeled on every one** — a `guessed` email must never look like a `verified` one, because the Member is about to decide whether to trust it in front of a real business. Dead Ends are flagged rather than hidden.

Drafts are fully editable. Before a Draft can be handed off it must be **approved** — this is Human Gate 2, and it is the decision INV-5 makes mandatory. Approving is a deliberate act, not a side effect of reading or editing.

The primary action is **Copy email** — that is the entire send story. The Member pastes into their own Gmail and sends it themselves, which keeps sender reputation with a real human and keeps SLOP clear of the obligations that attach to bulk automated sending. This is deliberate and is not an unfinished feature.

Copying forces a **Resolution**: mark it sent, or explicitly defer. There is no silent third path, because the failure mode without it is an email that was copied and then vanished from everyone's knowledge — nobody knows whether the company was contacted. Deferred Drafts land in the Unresolved Queue where they stay visible.

A Member may also **kill** a Draft outright, and may reject the underlying Lead from this screen — a company can look worth pursuing at the Deck and stop looking that way once you read what you'd actually be sending them.

**Functional Requirements:**

#### FR-29: Confidence is visibly labeled on every Lead in the Drafts View

**Consequences (testable):**
- Each of `verified`, `found`, `guessed`, `none` is visually distinguishable at a glance, by more than color alone.
- A `guessed` Contact is never rendered identically to a `verified` one.
- Dead Ends are flagged in the list, not filtered out of it.

#### FR-30: Drafts are editable, and Copy email is the primary action

**Consequences (testable):**
- Subject and body are editable and edits persist.
- Copy places the current edited content on the clipboard, not the original generation.
- The Owner can reject the underlying Lead from this screen; the Lead enters the Graveyard (INV-4) and its Draft is discarded. A company can look worth pursuing on the Deck and stop looking that way once you read what you would actually be sending.
- Buttons name their effect — "Copy email", "Mark sent", "Reject Lead" — and an action keeps the same name across the whole flow.

#### FR-37: A Draft must be approved before it can be handed off

Approval is an explicit Member action moving Draft Status from `drafted` to `approved`. It is Human Gate 2.

**Consequences (testable):**
- Copy email is unavailable while Draft Status is `drafted`; approval is a precondition (INV-5).
- Approval cannot be defaulted, batched across multiple Drafts, or applied automatically on generation.
- Editing an approved Draft returns its Draft Status to `drafted`, so the approved text is always the text that was read.
- A Member can kill a Draft instead of approving it. The Draft is discarded rather than moved to a status; its Lead stays `accepted` and owned and can be drafted again.

#### FR-31: Copying forces a Resolution

**Consequences (testable):**
- After a copy, the Member must either mark the Draft sent or explicitly defer it.
- A deferred Draft appears in the Unresolved Queue — Draft Status still `approved`, copy recorded — and is not lost.
- Marking sent records the time and moves Draft Status to `sent`.
- A Member can later mark a sent Draft `replied`. This is optional and unenforced; it exists so outcome data accumulates from day one for the v2 team view.

---

### 4.8 Shared Workspace

**Description:** SLOP is shared by the sponsorship subteam, which is a departure from the original single-user framing and the reason the Lead Store is hosted rather than a local file. Sharing is what makes the Graveyard and the sent history collective knowledge instead of several private opinions — and it is also what creates the collision risk that Claim on Accept exists to close.

Entry is two gates: LSU Google sign-in proves *who* someone is, and an explicit Allowlist decides *whether they are in*. Domain restriction alone is insufficient — roughly thirty thousand people hold an `lsu.edu` account, and behind this door are real people's names, work emails, and the team's sponsor strategy.

Ownership is exclusive but **not permanent**. A student team turns over every year, and a Lead whose Owner has graduated would otherwise be invisible to everyone forever — held by someone who can no longer sign in. Claiming has to be reversible for the same reason a fast Deck needs undo: the interaction is deliberately quick, so misfires are a design consequence rather than user error.

All Members have identical permissions in v1. Roles are deferred.

**Functional Requirements:**

#### FR-32: Access requires LSU Google sign-in **and** Allowlist membership

**Consequences (testable):**
- An authenticated `lsu.edu` account not on the Allowlist is denied access and sees no Lead data.
- Removing an address from the Allowlist revokes access without deleting that Member's owned Leads or their history.

#### FR-33: The Lead Store is collective, not per-Member

**Consequences (testable):**
- De-duplication (FR-9) and the Graveyard (FR-17) apply across all Members. A company one Member rejected is not re-discovered for another.
- There is exactly one Lead Store; no Member has a private view of the data beyond the ownership scoping in FR-14 and FR-29.

#### FR-34: All Members have identical permissions in v1

**Consequences (testable):**
- No action is gated on a role.
- Allowlist management is available to every Member. `[NOTE FOR PM]` A known consequence of deferring roles; see §13 Q3.

#### FR-38: An Owner can release a Lead back to the pool

**Consequences (testable):**
- The Owner of an accepted Lead can release it: Owner is cleared and Status returns to `discovered`.
- A released Lead reappears in every Member's Deck, retaining its Relevance, Why Relevant, and any Contact already found.
- Releasing does not enter the Graveyard — release and reject are different actions with different buttons.
- A Lead with a `sent` Draft cannot be released, because the company has already been contacted.

#### FR-39: A Lead whose Owner has left can be taken over

**Consequences (testable):**
- When a Lead's Owner is no longer on the Allowlist, any Member can take ownership of it.
- Stranded Leads appear in a dedicated list, so a Member does not have to already know one exists in order to find it.
- Removing a Member from the Allowlist (FR-32) never deletes their Leads or their sent history; it makes their unfinished work claimable.

---

## 5. Data Integrity Invariants

These are not preferences. They are the constraints the system exists to enforce, and every feature above is subordinate to them. All six descend from one governing principle, stated in `CLAUDE-CONTEXT.md` §2 and reproduced here because it is the reason SLOP is shaped the way it is:

> **AI at the edges, reliable machinery in the middle.**
> The AI plans searches at the front edge and scores, extracts, and writes at the back edge. Real APIs do the finding in between. A model is a great writer and a decent judge of text; it is not a database and not a search engine.

- **INV-1 — Provenance.** Company facts come from retrieved sources, never from a model. This covers both a company's **existence** — no company enters the Lead Store unless a real search API returned it — and any **claim made about a company**, which must trace to text actually retrieved from that company's pages or its search-API record. A model may propose queries and may score, label, summarize, and phrase; it may never originate a fact about a company. Constrains FR-7, FR-8, FR-13, FR-28, FR-35.
- **INV-2 — Cheap before expensive.** Shallow work runs on everything; slow, costly, blockable work runs only on human-curated survivors. Contact Hunt never precedes curation, and never continues on a Lead that is no longer accepted. Constrains FR-11, FR-21, FR-36.
- **INV-3 — Confidence over certainty.** Where the system is unsure, it labels the uncertainty rather than resolving it. A guessed email is never presented as verified, in the data or in the UI, and no path — automatic or manual — may assert a confidence the system cannot justify. Constrains FR-12, FR-23, FR-25, FR-29.
- **INV-4 — Permanent rejection.** A rejected company never re-enters a Deck. The Graveyard is memory, not a wastebasket. The sole exception is the immediate undo in FR-18, which reverses an action the Member did not intend. Constrains FR-9, FR-17.
- **INV-5 — Human gates are real.** Two human decisions are mandatory and cannot be automated away: **what gets pursued** — no Lead reaches the expensive stages without a Member accepting it — and **what gets sent** — no Draft leaves the system without a Member approving it. Neither gate may be defaulted, batched past, or auto-confirmed. Constrains FR-16, FR-21, FR-26, FR-37.
- **INV-6 — Sending is manual.** SLOP never transmits email. The Member copies and sends from their own account. Enforced by absence: no requirement in this document authorizes transmission, and §6 forbids adding one. Constrains FR-30, FR-31.

---

## 6. Non-Goals (Explicit)

- **SLOP does not send email.** No SMTP, no Gmail API send, no scheduling, no sequences, no follow-up automation. Automated bulk sending damages deliverability and attracts obligations the copy-paste boundary keeps SLOP entirely clear of.
- **SLOP is not a product.** Single team, no multi-tenancy, no other FSAE teams, no sale, no public sign-up.
- **SLOP does not decide who to email.** It ranks and drafts; a Member decides. Neither human gate is optional.
- **SLOP is not a CRM for existing sponsors.** It handles cold outreach up to first contact. Renewals, invoicing, deliverable tracking, and sponsor relationship management are elsewhere.
- **SLOP is not a research tool.** It is not for browsing, exploring, or reporting on the sponsorship landscape. It produces emails.
- **No mobile.** Laptop tool. Mobile responsiveness is an explicit non-goal.
- **No vector database, RAG, or embeddings.** The Team Context is one file that fits in a prompt. That tooling addresses thousands of pages.
- **No Docker, Kubernetes, microservices, or job queue.** None are warranted at ~1000 rows and a handful of users. `CLAUDE-CONTEXT.md` §11 also forbids a Postgres server; the hosted store in §12 is a deliberate overturn of that item, not an exemption from it.

**Add complexity only when a real need shows up — never in anticipation.** Every deferral in §7.2 is an application of that rule, and it is the standard any future addition to this document should be held to.

---

## 7. MVP Scope

### 7.1 In Scope

All eight features in §4, complete:

- Team Context — FR-1…FR-4
- Discovery, with Provenance — FR-5…FR-10, FR-35
- Preview — FR-11…FR-13
- Curate / Human Gate 1 — FR-14…FR-20
- Contact Hunt — FR-21…FR-25, FR-36
- Draft — FR-26…FR-28
- Approve and Hand-off / Human Gate 2 — FR-29…FR-31, FR-37
- Shared Workspace — FR-32…FR-34, FR-38, FR-39

**Walking skeleton.** If the semester runs short, the thinnest end-to-end slice that is still *SLOP* rather than a demo is: Discovery with Provenance → Preview → single-user Deck → Contact Hunt → Draft → Copy. Sharing (FR-32…FR-34, FR-38, FR-39) is the layer to cut last, not first — it is the justification for overturning three locked decisions in §12, and a build that drops it should revisit those overturns rather than keep them.

### 7.2 Out of Scope for MVP

- **Team-wide activity view** — who accepted and sent what this season. Deferred to v2 by decision; `replied` is kept in v1 specifically so this can be built on real data rather than starting from zero.
- **Roles and permissions** — a subteam lead role distinct from an ordinary Member. Deferred by decision. `[NOTE FOR PM]` This is the load-bearing deferral: retrofitting permissions onto a live shared store is the classic painful migration, and Allowlist management being open to everyone is a real exposure. Revisit before the second campaign.
- **In-app editing of the Team Context** — requires a commit and redeploy in v1.
- **Parent-company collision detection** — Claim on Accept prevents two Members taking the same Lead, but not two Members reaching different subsidiaries of the same parent. Manual awareness for now.
- **Reply tracking beyond a manual flag** — no inbox integration.
- **A separate contacts table** — contact fields stay flat on the Lead. Split only if Contact Hunt starts producing multiple candidates per company that all need keeping. Not before.
- **Snooze** — dropped from the pipeline entirely; a Lead is `discovered`, `accepted`, or `rejected`.
- **Analytics dashboards, per-Bucket conversion reporting, template A/B testing.**

---

## 8. Success Metrics

**How these get measured.** SLOP ships no analytics surface (§7.2), so every metric here must be answerable by a query against the Lead Store using fields the FRs already require — `acceptedAt`, `copiedAt`, `sentAt`, Status, Confidence, Owner, Provenance. A metric that needs a field nobody stores is decoration. That constraint is why the definitions below name their source data rather than stating a target alone.

**Primary**

- **SM-1 — Time to quota.** Elapsed time from a Member's first acceptance to their fifth `sent` Draft within one working session, measured from `acceptedAt` and `sentAt`. Target: under 45 minutes, versus hours of manual work today. This is the whole reason SLOP exists. Validates FR-5, FR-14, FR-15, FR-26, FR-30. `[ASSUMPTION: a gap of more than a few hours between actions marks a session boundary; no explicit session is recorded.]`
- **SM-2 — Provenance integrity.** 100% of Leads carry retrievable Provenance (FR-35), and a sample audited against the originating API confirms the company exists as recorded. Anything that cannot be traced is a defect, not a metric miss. Partly true by construction — no other insertion path exists — so this metric exists to catch a bug that violated the construction. Validates FR-7, FR-8, FR-35; defends INV-1.
- **SM-3 — Throughput.** Count of Drafts reaching `sent` per Member per week during a campaign. Target 5–10. Validates FR-5, FR-31.

**Secondary**

- **SM-4 — Deck acceptance rate.** The share of Leads accepted rather than rejected, as a proxy for whether Discovery and Relevance are aimed correctly. A rate near zero means the Buckets or criteria in the Team Context need retuning — the metric's job is to send you to that file. Validates FR-3, FR-7, FR-12.
- **SM-5 — Contact coverage.** The share of accepted Leads reaching a usable Contact rather than becoming Dead Ends. Sizes how much manual hunting the team is actually absorbing. Validates FR-21…FR-25.
- **SM-6 — Resolution completeness.** The share of copied Drafts resolved to `sent` rather than sitting in the Unresolved Queue. Validates FR-31.

**Counter-metrics (do not optimize)**

- **SM-C1 — Batch volume.** Flooding the Deck with weak Leads raises SM-3 while making triage worse. If Batch size climbs while SM-4 falls, the tool is getting worse, not better.
- **SM-C2 — Acceptance rate.** Raising SM-4 by making rejection feel costly defeats the Deck.
- **SM-C3 — Contact coverage.** SM-5 must never improve because `guessed` Contacts were relabeled `found`. This one has **no automatic measurement**: INV-6 means SLOP never sees a bounce, so there is no ground truth on whether an address was real. It is enforced by review of FR-23 and FR-25, not by a number — and saying so is better than implying a dashboard that will never exist.

---

## 9. Cross-Cutting NFRs

- **Deck latency.** Keystroke to visual clear is immediate and never waits on the server (FR-19). The Deck is the one surface where perceived latency is a functional requirement, not polish.
- **Long-running stages are resumable from the user's side.** Discovery, Contact Hunt, and Draft take real time. A Member can navigate away and return; no stage requires holding a page open.
- **Partial failure is visible and non-corrupting.** A stage that fails partway reports what completed and leaves the Lead Store consistent. No Lead reaches a Deck without a Preview.
- **Scraping is well-behaved.** Requests identify themselves honestly, respect rate limits, and back off rather than hammering. Getting the team's IP blocked is an operational failure with real cost. `[ASSUMPTION: no per-domain crawl budget is needed beyond ordinary politeness at this volume.]`
- **Structured output everywhere.** Every AI stage returns parseable structured data, never prose requiring extraction.
- **Concurrency safety on claims.** Simultaneous claims on one Lead resolve to exactly one Owner (FR-16).
- **Accessibility floor.** Visible keyboard focus throughout, reduced motion respected, Confidence distinguished by more than color alone. Not a feature to announce — a baseline.

---

## 10. Constraints and Guardrails

### 10.1 Legal and Safety

- **Bulk-sending law.** Manual sending from a Member's own Gmail is the compliance strategy. It is load-bearing, not incidental — building automated sending would pull SLOP into obligations it currently has none of. Any future change here requires a deliberate compliance review.
- **Sender reputation.** Emails originate from real individual accounts, which is what keeps them out of spam folders.
- **Scraping conduct.** SLOP reads publicly available business contact information. It does not attempt to bypass access controls, paywalls, or bot protection.
- **Representation.** Every email goes out under the LSU TigerRacing name. A hallucinated company or a wrong recipient is reputational damage to the team, which is why INV-1 and INV-3 are invariants rather than preferences.

### 10.2 Privacy

- SLOP stores **named real people's** work contact details. Going from a laptop to a hosted store means that data now sits off-device and behind a shared login, which is why the Allowlist exists (FR-32).
- Only business contact information is collected — no personal addresses, no phone numbers beyond what a company publishes, no enrichment from data brokers.
- `[ASSUMPTION: no formal retention policy is required for v1; contact data persists for the life of the Lead Store. A removal path on request has not been specified — see §13 Q4.]`

### 10.3 Cost

- Two metered services carry the bill: search APIs (per query) and the model provider (per token). The cheap-before-expensive ordering (INV-2) *is* the cost control — Preview runs on everything and is cheap; Contact Hunt and Draft run only on survivors.
- Model selection is tiered: a small fast model for bulk work (query planning, Preview scoring), a stronger model for Draft writing, where quality is the product.
- Credentials are held centrally rather than per Member, which concentrates both the cost and the blast radius of a leak.
- `[ASSUMPTION: no hard per-Member or per-campaign spend cap is required for v1. At ~500–1000 Leads per season this is expected to be a small bill — but nothing in the current design stops a Member from triggering Discovery repeatedly. See §13 Q2.]`

---

## 11. Information Architecture and Design Direction

Two primary surfaces, matching the two human gates: **Curate** (the Deck) and **Drafts**. Sign-in fronts both. Discovery is triggered from Curate, drafting from Drafts.

SLOP is an **internal power tool** — dense, fast, legible, utilitarian, closer to an email client or a ticket queue than a landing page. Restraint is the brief. No hero, no gradients, no ambient animation.

- **Palette.** LSU purple and gold appear as **accents and state signals only** — selection, Confidence labels, status chips — against a neutral base. A triage surface needs a calm background so the signals read. Do not wash the UI in purple.
- **Type.** One clean utility face. Tabular figures for Relevance so columns align.
- **Structure encodes meaning.** Confidence labels and status chips carry real information; they are not decoration. Nothing else competes with them for attention.
- **Motion.** Only where it does work — a row clearing, an undo toast. Nothing ambient.
- **Density.** Many rows visible at once on Curate. Scanning is the primary activity.

---

## 12. Deviations from `CLAUDE-CONTEXT.md`

Recorded explicitly so downstream readers know these were decided, not drifted into.

Every `§N` in the left column refers to `CLAUDE-CONTEXT.md`, not to this document.

| Locked decision (`CLAUDE-CONTEXT.md`) | Change | Reason |
|---|---|---|
| §4 "Single user, single team. No multi-tenancy." | Shared by all sponsor-seeking Members, with identity and ownership. | The tool is a team deliverable, and a shared Graveyard plus collision prevention only work if the store is shared. |
| §11 "Do not add… a Postgres server… or a cloud deploy." | Lead Store is hosted rather than a local file; the app is deployed. | Direct consequence of sharing. Overturns the rule outright — see the note below and `addendum.md` §A3. |
| §5–§6 pipeline stages run via `npx tsx` | Every stage is triggered in-app. | Members are ME students without repository clones, Node, or API keys. Without this the tool is unusable by everyone but the maintainer. |
| §7–§8 `status` enum includes `snoozed`, `S` snoozes on the Deck | Dropped; `discovered \| accepted \| rejected`. | Not because it was undefined — the source defines both the enum value and the keystroke. The exit behavior was never specified, and the original intent behind it was no longer remembered, so it was dropped rather than invented. |
| §7 lead ownership (none — single user) | `Owner` added to the Lead, with Release and Takeover; Allowlist and Member identity added. | Required by Claim on Accept. Contact fields stay flat and the contacts-table prohibition is unchanged. |
| §2 "nothing enters the lead store unless a real API returned it" | Widened: no company **fact** originates with the model either, not only no company **name**. | Not a relaxation. The source's §11 rule is "Do not let the AI be the source of company facts. Ever." — an AI-invented hook about a real company breaks it as surely as an invented company does. FR-13 and FR-28 are constrained accordingly. |

**On the hosting overturn.** The honest reading is that this breaks the cloud-deploy prohibition, not that it satisfies a narrower version of it. What the choice preserves is the rule's *purpose* — no database process to run, patch, or back up. Cite this table as overturning §11, never §11 as permitting the change.

**Explicitly *not* changed**, though it was raised and considered: Contact Hunt still runs **after** curation (`CLAUDE-CONTEXT.md` §3, §11). An earlier framing would have required a confirmed contact before a Lead reached the Deck; that was rejected in favor of the original ordering, which is why Dead Ends are a normal outcome (FR-24) rather than an edge case.

---

## 13. Open Questions

1. **What are the initial hard exclusions?** (FR-4) Which rules must the pipeline enforce in code regardless of what the model thinks — geographic bounds, company size floors, categories that never sponsor, companies already pitched this season?
2. **Is there a spend ceiling?** (§10.3, FR-36) The sharpest remaining question, and it got sharper: Contact Hunt now fires automatically on acceptance, so a fast swipe session spends money with no Member ever confirming it, and nothing caps repeated Discovery runs. Does v1 need a per-Member or per-campaign cap, or is monitoring enough?
3. **Who maintains the Allowlist, given flat roles?** (FR-34) Every Member can currently add anyone. Acceptable for one campaign, or does it force roles earlier than v2?
4. **Is there a contact-data removal path?** (§10.2) If a person asks to be removed from the store, what is the process?
5. **What operation earns `verified`?** (FR-23, FR-25) Nothing may write `verified` until this is answered, which means the enum currently has a value no path can produce. Is it an email validation service, an address appearing next to the person's name on a page, or should the value be dropped?
6. **How does a Member un-reject a Lead?** Rejection is permanent by design (INV-4), but a mistaken `R` in a fast Deck is inevitable. Undo (FR-18) covers the immediate case; FR-38 gives accepts a second chance but rejects have none. Does the Graveyard need a review surface?
7. **What happens when Preview scores everything the same?** If the model returns a narrow band around 0.5, sorting by Relevance (FR-14) stops carrying information and the Deck degrades to arbitrary order without anyone noticing. Is there a check for this, and what does it do?
8. **How is Draft quality evaluated?** (FR-13, FR-28) These two carry the entire quality argument — whether output reads as researched rather than mail-merged — and nothing measures it. Human spot-check, a rubric, or accepted as unmeasured?
9. **Who owns SLOP over the summer?** Nothing in this document names a maintainer, a backup procedure, or a handoff ritual, and the team turns over annually. `[NOTE FOR PM]` This is an organizational answer, not a software one, but it determines whether the tool survives its first year.

---

## 14. Assumptions Index

- **§4.2 / FR-9** — De-duplication on normalized name plus website domain is sufficient at ~1000 rows; no fuzzy-matching service warranted. Companies with no website, and disagreement between a places listing and a web result on the same company's name, are the untested cases.
- **§9** — Ordinary rate-limit politeness suffices; no per-domain crawl budget needed at this volume.
- **§10.2** — No formal data retention policy required for v1; no specified removal path.
- **§10.3** — No hard spend cap required for v1.
- **§8 / SM-1** — A gap of more than a few hours between a Member's actions marks a session boundary; no explicit session is recorded.
- **§2.3 / UJ-1** — A Member can complete a 20-card Deck in roughly four minutes. This is the design target that justifies the keyboard-first requirements; it is not yet measured.
- **§7.1** — The two email template variants referenced by Knows FSAE already exist as team assets (`CLAUDE-CONTEXT.md` §9) and need adaptation rather than authoring.

# PRD Quality Review — SLOP (Sponsorship Lead Outreach Pipeline)

## Overall verdict

This is a genuinely good PRD. It has a thesis ("AI at the edges, reliable machinery in the middle"), hardens that thesis into six named invariants that every feature is explicitly subordinate to, and is unusually honest about what it changed, what it rejected, and what it does not yet know. The prose is earned rather than decorative — there are no personas, no differentiation section, no NFR boilerplate, and the addendum split keeps mechanism out of the requirements.

What is at risk is done-ness at the seams. The Draft state machine has a dangling `approved` state that no FR produces; ownership can become orphaned by two documented paths (FR-32 allowlist revocation, §13 Q4 graduation) with no specified behavior; and the two FRs that govern AI output quality (FR-13, FR-28) assert testable-sounding consequences that carry no evaluation method. None of these are structural — they are gaps an architect will hit in week one and have to invent past.

Recommended action: fix the `approved` transition and the orphaned-ownership behavior before epic breakdown, and mark which of the 12 open questions are build-blocking. Everything else can proceed.

---

## Decision-readiness — strong

Decisions read as decisions. §12 is a five-row table of deviations from the locked spec, each naming the original constraint verbatim, the change, and the reason — and it ends with an explicitly *not* changed row ("Contact Hunt still runs **after** curation… that was rejected in favor of the original ordering"), which is the harder and more useful half. Addendum §A7 names four rejected alternatives with what each would have bought and what it cost: assigned lead pools rejected because "a Member who runs dry cannot pull extra work"; shared-pool collision warnings rejected because "it relies on people reading warnings during the fastest interaction in the app." That is a trade-off stated with the thing given up, not a balance-everything smoothing.

Trade-offs are named at the points where they actually bite. §4.1 concedes the boundary of its own central mechanism: "prose gives *soft* judgment, and a model will occasionally override an instruction it finds a compelling reason to ignore," and routes the hard cases to FR-4 code filters. §4.4 justifies the Knows FSAE default by asymmetry of error rather than by preference. §10.3 admits that centralizing credentials "concentrates both the cost and the blast radius of a leak."

The seven Open Questions in §13 are all genuinely open — none is answered in the following sentence, and several (Q1 hard exclusions, Q6 what earns `verified`) are admissions that a shipped FR is currently unimplementable at its edges. The three `[NOTE FOR PM]` callouts sit at real tensions (FR-4's undefined exclusion set, FR-34's open allowlist, §7.2's roles deferral) rather than at safe checkpoints. §7.2 goes further and self-identifies its own worst deferral: "This is the load-bearing deferral: retrofitting permissions onto a live shared store is the classic painful migration."

The one place the PRD under-presses is the maintainer dependency, below.

### Findings

- **medium** Single-maintainer dependency is acknowledged but not treated as a risk (§4.1, UJ-3, §7.2) — §4.1 notes "In practice only the maintainer changes it, even though v1 grants all Members identical permissions," and UJ-3 has Ricky "commits, and redeploys." Every tuning loop in the system (buckets, prospect criteria, hard exclusions, templates) therefore runs through one person with a repo clone and deploy access. §13 asks what happens when a Lead's *Owner* leaves (Q4) but never asks what happens when the *maintainer* leaves — which, for a tool that must survive handoff to next year's team, is the larger exposure. *Fix:* add an Open Question on maintainer succession, or state in §4.1 the minimum bar for handoff (who else holds deploy access, where the runbook lives).

---

## Substance over theater — strong

Nothing here reads as furniture. There is no personas section — §2.1 is five first-person Jobs To Be Done, each of which drives a specific mechanism ("Don't let me duplicate a teammate" → Claim on Accept; "Let me keep my own voice" → FR-30 editable drafts + INV-6). There is no differentiation or market section, correctly, because none would say anything. The Vision (§1) could not be swapped into another PRD: its center is a concrete failure mode — "A language model asked for 'machine shops in Baton Rouge' will produce plausible companies that do not exist" — and the whole architecture is visibly derived from it.

The NFRs in §9 are the strongest test and they pass. Not one is a copied adjective. "Deck latency. Keystroke to visual clear is immediate and never waits on the server (FR-19). The Deck is the one surface where perceived latency is a functional requirement, not polish" names *which* surface and *why*. "Scraping is well-behaved… Getting the team's IP blocked is an operational failure with real cost" gives the consequence rather than the platitude. §10.1's compliance position is stated as load-bearing rather than incidental: "building automated sending would pull SLOP into obligations it currently has none of."

The counter-metrics (SM-C1…C3) are the place I expected theater at this scale and did not find it. SM-C2 — "Coverage must never improve because `guessed` Contacts got labeled `found`" — is a direct guard on INV-3 and on the exact gaming path a downstream implementer would take to make SM-5 look better. It earns its place.

### Findings

- **low** "Partial failure is visible and non-corrupting" is the one soft NFR (§9) — "leaves the Lead Store consistent" has no definition, and the bullet's only concrete bound is the trailing "No Lead reaches a Deck without a Preview." Everything else in §9 has teeth; this one is the exception. *Fix:* replace "consistent" with the two or three states that must not be reachable (e.g. a Lead with Status `discovered` and no Relevance; a Batch counted as complete with un-previewed rows).

---

## Strategic coherence — strong

The PRD has a thesis and it is load-bearing rather than decorative. §5 promotes it into six invariants, each of which names the FRs it constrains ("INV-2 — Cheap before expensive… Constrains FR-11, FR-21"), and the framing sentence — "These are not preferences. They are the constraints the system exists to enforce, and every feature above is subordinate to them" — is honored in practice: §4.3 refuses to describe the Preview/Hunt ordering as a performance choice ("That ordering is the system's cost architecture, not an optimization"), and §10.3 reuses the same invariant as the cost-control story rather than inventing a second one.

Prioritization follows the thesis rather than ease. The expensive stage sits behind the human gate specifically because it is expensive, and §A7 records that the more convenient ordering (contact-first, so no dead swipes) was considered and rejected. MVP scope kind is coherently problem-solving: §7.1 is the minimum path from raw name to copied email, and §7.2's cuts are all things that would be nice rather than things the arc needs.

Success metrics validate the thesis instead of measuring activity. SM-1 is time-to-quota, which is the stated reason the tool exists; SM-2 is provenance integrity, which defends INV-1 and is framed correctly as a defect gate rather than a target ("Anything that cannot be traced is a defect, not a metric miss"). SM-4 is the best-designed one — it names its own remediation: "the metric's job is to send you to that file."

### Findings

- **low** No metric would detect "fast emails that nobody answers" (§8) — every SM measures throughput, coverage, or hygiene. SM-C1 guards against flooding the Deck with weak leads, but nothing guards against the Draft stage degrading: SLOP could hit SM-1, SM-3, SM-5 and SM-6 perfectly while producing drafts that read like a mail merge, which §2.1 names as a top-two failure ("Don't make me look like an idiot"). The PRD half-anticipates this — FR-31 retains `replied` "so outcome data accumulates from day one" — but stops short of making it a metric. *Fix:* add a secondary SM or counter-metric anchored on `replied`, explicitly labeled as unenforced/directional for v1.
- **low** SM-1's baseline is unquantified (§8) — "under 45 minutes, versus hours of manual work today." The 45 is a target; "hours" is not a measurement, so the improvement claim cannot be evaluated after the fact. Related: §14 concedes the four-minute deck figure "is not yet measured." *Fix:* record one timed manual run before build starts, or restate SM-1 as an absolute target and drop the comparison.

---

## Done-ness clarity — adequate

The FR consequence format does most of what it needs to. The majority of the 34 FRs carry at least one genuinely verifiable condition, and several are exemplary: FR-16 specifies the race explicitly ("If two Members act on the same Lead simultaneously, exactly one claim succeeds and the other is told the Lead was taken — never a silent failure, never a double claim"); FR-12 specifies the degraded path and requires it be recorded; FR-6 forbids the tempting wrong behavior ("the shortfall is reported, not silently padded"); FR-19 converts a latency adjective into a mechanism ("clears on keypress, not on server response"). §5's invariant-to-FR mapping gives an implementer a second, orthogonal checklist.

But this is the dimension to be unforgiving on, and there are four places where an engineer would have to invent a decision the PRD should have made. Two of them are state-machine holes rather than vagueness, which is worse: they are states the v1 system can actually reach with no specified behavior. The third is the pair of FRs governing LLM output quality, which read testable but have no evaluation procedure attached — and those are exactly the FRs that decide whether the product works. The fourth is a capability (allowlist management) that §4.8 assumes exists and no FR describes.

The `verified` situation deserves separate mention: §13 Q6 admits the earning operation is undefined, addendum §A5 concludes "Until it is, nothing should be written as `verified`" — and yet FR-25 hands Confidence assignment to the Member with no constraint, so a hand-entered `verified` is reachable on day one. That is INV-3 leaking through the one door the PRD left unlocked.

### Findings

- **high** Draft Status `approved` has no producing transition (§3 Glossary, §4.7, FR-31) — the glossary defines Draft Status as `drafted | approved | sent | replied`, and addendum §A2 relies on it ("A deferred email is one with `copiedAt` set and status still `approved`; that pair *is* the Unresolved Queue"). But §4.7 is titled "Approve and Hand-off" and contains no FR that performs an approval: FR-30 covers editing and copying, FR-31 covers copy → sent or defer. Nothing moves a Draft from `drafted` to `approved`. An architect building the state machine gets a state with inbound edges required by the Unresolved Queue and no edge that creates it. *Fix:* add an FR for the approve action (what it means, whether copy implies it, whether it is required before copy), or collapse `approved` out of the enum and define the Unresolved Queue on `drafted` + `copiedAt`.
- **high** Orphaned ownership is reachable in v1 with no defined behavior (FR-32, §13 Q4) — FR-32 states removal from the Allowlist "revokes access without deleting that Member's owned Leads or their history," and Q4 asks what happens when an Owner graduates. Both paths produce accepted Leads with an Owner who can never act on them. Because FR-33 scopes the Drafts View to "only Leads owned by the acting Member" and FR-14 excludes owned Leads from every Deck, those Leads become permanently invisible to everyone — not rejected, not in the Graveyard, not workable. For a tool explicitly required to survive member turnover, this is not an edge case; it happens every May. *Fix:* specify a release/reassign path (an FR for un-claiming, or a rule that revocation returns unsent Leads to the Deck), even if the v1 implementation is a manual admin action.
- **high** FR-13 and FR-28 state quality consequences with no evaluation method (§4.3, §4.6) — FR-13 requires the Why Relevant line to state "why *this* company relates to *this* team, not a generic description of the company"; FR-28 requires the body to contain "a hook referencing something specific to that company, not only Bucket-level generality." Both are correct product requirements and neither is testable as written: there is no rubric, no eval set, no sampling procedure, no failure threshold. These two FRs carry the entire quality argument of the product (they are what separates SLOP from a mail merge, per §2.1), and they are the two an implementer can most easily declare done. *Fix:* attach an acceptance procedure — e.g. a fixed set of 10 known companies with hand-written pass/fail examples, checked whenever the prompt changes.
- **medium** FR-18's undo window is unspecified while being the sole recovery from an irreversible action (§4.4) — "A brief undo affordance appears after each decision." INV-4 makes rejection permanent, §13 Q7 confirms "Undo (FR-18) covers the immediate case; nothing covers the next day," and FR-15 optimizes for one-keystroke speed, which guarantees misfires. The duration of that window is therefore the entire mis-reject mitigation, and it is left to whoever writes the toast. *Fix:* state a duration (or "until the next N decisions"), and state whether undo survives navigation away from the Deck.
- **medium** FR-22's escalation trigger is undefined (§4.5) — "Browser automation is invoked only after cheap fetch fails on a page that requires rendering." There is no detectable signal for "requires rendering"; addendum §A5 offers "only when the cheap fetch returns a shell," which is equally undefined. This gates the most expensive and most blockable operation in the system, and INV-2 depends on it not over-firing. *Fix:* name the heuristic (e.g. fetched HTML under N bytes of text, zero `mailto:` and zero contact-path links, or a known SPA root marker) even if provisional.
- **medium** FR-25 can produce a `verified` Contact that nothing earns (§4.5, §13 Q6, addendum §A5) — "The Member sets the Confidence for a manually entered Contact," with no constraint on which values are selectable. Meanwhile Q6 leaves `verified` undefined and §A5 concludes nothing should be written as `verified` yet. UJ-2 has Dana correctly choosing `found`, but nothing in the FR requires that. *Fix:* until Q6 resolves, restrict manual entry to `found` / `guessed` / `none`, and say so in FR-25's consequences.
- **medium** Allowlist management has no FR (§4.8, FR-32, FR-34) — FR-34 states "Allowlist management is available to every Member," and FR-32 describes what removal does, but no FR specifies that a management surface exists, where it lives, or what actions it supports. §11's information architecture names only two surfaces (Curate, Drafts) plus sign-in, so a UX or story pass sourcing from this PRD would produce no screen for it. *Fix:* add an FR under §4.8 covering add/remove/list, or explicitly scope v1 allowlist management to a config file or environment variable and move FR-34's claim accordingly.
- **low** "Deck latency… is immediate" carries no numeric budget (§9) — mitigated in practice by FR-19's mechanism (clear on keypress, not on response), which is the testable form of the same requirement. Noted only because it is the PRD's one remaining performance adjective. *Fix:* optional; cite FR-19 from the NFR bullet so the mechanism is the acceptance criterion.

---

## Scope honesty — strong

Omissions are explicit almost everywhere the reader could otherwise infer them. §6 Non-Goals does real work — eight entries, each with a reason rather than a bare "not doing this," and several closing off directions an implementer would otherwise drift into ("No vector database, RAG, or embeddings. The Team Context is one file that fits in a prompt. That tooling addresses thousands of pages"). §7.2 does the harder version: it lists what was cut with the cost named, including the parent-company collision gap that Claim on Accept does *not* cover ("not two Members reaching different subsidiaries of the same parent. Manual awareness for now") — an omission almost no PRD would surface unprompted.

De-scoping is done openly rather than silently. `snoozed` did not quietly vanish; §12 records its removal against the locked spec with the reason ("No defined behavior and no remembered intent behind it"), and addendum §A2 traces the schema consequence. The contacts-table prohibition is restated with its unlock condition. §14's Assumptions Index makes the inferences inspectable, and each is scoped rather than hand-waved ("sufficient at this scale; no fuzzy-matching service is warranted for ~1000 rows").

Open-items density is high in absolute terms — 7 product questions (§13), 6 assumptions (§14), 3 `[NOTE FOR PM]` callouts, and 5 open technical questions (addendum §A9), totaling 21. For an internal tool at this stakes that is proportionate, and most are the kind that resolve during build. The problem is not the count; it is that nothing distinguishes the two that block implementation from the nineteen that do not.

### Findings

- **medium** Open items are not ranked by whether they block the build (§13, addendum §A9) — Q1 ("What are the initial hard exclusions?") means FR-4 currently specifies a filter mechanism with an empty rule set; a story written from it produces plumbing and no behavior. Q6 leaves one of FR-23's four enum values unearnable. Addendum §A9 Q3 ("Where does the app run? Not specified") constrains whether FR-22's Playwright escalation is possible at all. These sit undifferentiated alongside genuinely deferrable items like Q5 (removal path) and A9 Q4 (de-dup key edge cases). A downstream planner has no signal about which to chase first. *Fix:* tag each open question blocking / pre-build / deferrable, and note in §7.1 that FR-4 ships as a mechanism with a to-be-populated rule set.

---

## Downstream usability — strong

This PRD is built to be source-extracted and says so: §0 states the numbering contract up front ("numbered globally (FR-1…FR-34) so downstream artifacts get stable references even if features get reorganized"). The Glossary (§3) is the best section in the document — 24 terms, each defined by its relationships and constraints rather than restated ("**Lead** — one company in the store. Has exactly one **Status**, at most one **Owner**, at most one **Contact**, and zero or more **Drafts**. Created only by **Discovery**"). Those terms are then used verbatim and capitalized consistently across features, invariants, metrics, NFRs and the addendum; I found no synonym drift for Lead, Deck, Batch, Confidence, Dead End, Owner, or Team Context.

Traceability runs in every direction a downstream workflow needs. Features declare which UJs they realize; invariants name the FRs they constrain; success metrics name the FRs they validate; the addendum's every technical decision cites the FR that drove it (§A1's table annotates changed rows with "FR-33", "FR-32", "FR-5"). Cross-references resolve — I checked the §12 quotations against `CLAUDE-CONTEXT.md` and all five locked-decision quotes are accurate, as is §A3's quote of the driver-swap escape hatch. Sections stand alone: §4.5 is comprehensible pulled out by itself because it refers to Glossary terms rather than "as described above."

The one structural gap is the `approved` state (reported under Done-ness), which will surface as a dangling reference the moment anyone builds the state machine from §3 + §4.7 + §A2.

*No additional findings.*

---

## Shape fit — strong

The shape matches the product. This is an internal tool for a handful of operators in one role, and the PRD is written as a capability spec with FRs grouped under features — not as a consumer product PRD with a persona gallery bolted on. It carries three UJs rather than a dozen, each with a named protagonist and each doing distinct work: UJ-1 (Marcus) establishes the velocity target that justifies every keyboard requirement in §4.4 and carries the claim-on-accept edge case inline; UJ-2 (Dana) is the entire specification of Dead End behavior in narrative form and is cited by FR-24 and FR-25; UJ-3 (Ricky) covers the maintenance loop that no FR-level requirement would otherwise capture. None is floating, none is decoration.

Success metrics are operational rather than user-facing funnel metrics — time-to-quota, throughput per member, contact coverage, resolution completeness — which is correct for a tool with five users and no acquisition surface. There is no ROI model, no SLA table, no stakeholder matrix, no rollout plan, and their absence is right rather than a gap. Equally, the PRD does not under-formalize: it is chain-top (§0: "for the downstream architecture, UX, and epic-breakdown work that follows it") and its traceability apparatus is proportionate to that.

The mechanism/requirement split between `prd.md` and `addendum.md` is the clearest signal of shape awareness. §0 states the rule ("this document states capabilities, not mechanisms") and it holds: schema deltas, the libSQL-vs-Postgres argument, the escalation ladder, and the rejected alternatives all live in the addendum where architecture will look for them, while the PRD stays readable by a team member who will never open a terminal.

*No additional findings.*

---

## Mechanical notes

- **Assumptions Index roundtrip incomplete (§14).** Four of six index entries have matching inline `[ASSUMPTION: …]` tags (FR-9, §9 scraping, §10.2 retention, §10.3 spend cap). Two do not: the "§2.3 / UJ-1 — four minutes" entry appears in UJ-1 only as untagged narrative ("Eight accepts, twelve rejects, under four minutes"), and the "§7.1 — two email template variants already exist" entry has no inline counterpart anywhere in §7.1. The second is the more consequential of the two — if the templates need authoring rather than adapting, FR-27 grows a dependency nobody has scheduled.
- **`approved` Draft Status is defined in §3 and consumed by addendum §A2 but produced by no FR.** Reported as a high finding above; repeated here because it will read as a broken cross-reference to anyone building the state machine.
- **§12 row 3 cites the wrong source section.** "§5 pipeline stages run via `npx tsx`" — in `CLAUDE-CONTEXT.md`, `npx tsx` appears at line 109 under §6 Project layout, not §5 Stack. (It does appear under a "Stack" heading in `CLAUDE.md`, which may be the source of the slip.) All other §12 citations verify exactly.
- **ID continuity is clean.** FR-1…FR-34 contiguous and unique with no gaps or duplicates; UJ-1…UJ-3, INV-1…INV-6, SM-1…SM-6, SM-C1…SM-C3 all contiguous. Every `Realizes UJ-n`, `Constrains FR-n`, and `Validates FR-n` reference resolves to an existing ID.
- **Minor casing drift.** FR-30 quotes a button label "Reject lead" against the Glossary's capitalized **Lead** used everywhere else. Cosmetic; noted only because FR-30 also requires that "an action keeps the same name across the whole flow," so the label set is worth fixing once.
- **Required sections for these stakes are all present.** Vision, users, glossary, features with FRs, invariants, non-goals, MVP scope in/out, metrics with counter-metrics, NFRs, constraints, IA/design direction, deviations, open questions, assumptions index. Nothing expected at this scale is missing.

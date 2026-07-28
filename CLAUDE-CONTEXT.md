# Sponsorship Tool — Project Context

**Hand this file to any Claude instance before asking it to work on this project.** It contains the full picture: what's being built, why, the stack, the data model, the UI spec, and the rules to follow.

---

## 1. What this is

An internal tool that finds companies who might sponsor **LSU TigerRacing** (a Formula SAE Electric team at Louisiana State University) and drafts personalized cold outreach emails to them.

**One user.** The team's Software/PR lead. Not a SaaS, not multi-tenant, not public. It runs locally on a laptop, in bursts, during an outreach campaign.

**The most important framing:** this is a *pipeline with a data spine*, not a magic email button. A company enters as a raw name and crawls through stages until it exits as a drafted email. Underneath, it's a lightweight CRM (a memory of every company and its status) with an AI writer bolted on top.

---

## 2. The governing principle (do not violate this)

**AI at the edges, reliable machinery in the middle.**

A language model is a great *writer* and a decent *judge of text*. It is **not a database and not a search engine**. Ask it for "machine shops in Baton Rouge" and it will invent plausible companies with fake addresses. That's hallucination, and emailing a hallucinated company is the failure mode this whole design exists to prevent.

Therefore:
- The AI **plans** searches (front edge) and **scores/writes** (back edge).
- Real APIs (Google Places, a web search API) do the actual **finding** in the middle.
- **Nothing enters the lead store unless a real API returned it.** An AI suggestion is not data until a real service confirms it exists.

Two supporting rules that follow from the same instinct:
- **Cheap pass before expensive pass.** Do fast shallow work on everything; spend slow costly work only on survivors of human curation.
- **Confidence over certainty.** When something might be wrong (a guessed email address), label how sure we are rather than pretending it's fact.

---

## 3. The flow

```
   context/team.md  (who we are — feeds every AI step)
        │
        ▼
  Discover ─► Preview ─► [ HUMAN: Curate ] ─► Deep hunt ─► Draft ─► [ HUMAN: Approve ] ─► Send
                                                                                            (manual)
```

| Stage | What it does | AI? |
|---|---|---|
| **Discover** | AI reads team context → writes a bucketed *search plan* (queries, not companies). Queries fire at Google Places (local) + web search API (national brands, engineering firms). Results normalize into leads. | Plans + scores only |
| **Preview** | Cheap pass on every raw lead: fetch site, parse HTML, regex any listed email, note category + one-line "why relevant." Just enough to be judged. | Cheap scoring |
| **Curate** | **Human gate #1.** User accepts / rejects / snoozes fast. Rejects go to a graveyard so broad search never resurfaces them. | No |
| **Deep hunt** | *Only on accepted leads.* Find the right person + real email. Try cheap fetch first; escalate to Playwright only for JS-rendered sites. AI extracts the contact and assigns a confidence label. | Extraction |
| **Draft** | AI writes a tailored email: picks template by tag, weaves in team story, adds a company-specific hook. | Yes — the payoff |
| **Approve** | **Human gate #2.** User edits / approves / kills. | No |
| **Send** | User copy-pastes into Gmail and sends manually. Deliberately a black box. | No |

**Why the deep hunt comes AFTER curation:** deep hunting is slow, costly, and gets blocked. Running it on a noisy pre-curation list wastes effort on the ~80% that get rejected. This ordering is intentional — do not "helpfully" move it earlier.

**Why send is manual:** bulk-sending from an app wrecks email deliverability and runs into anti-spam law (CAN-SPAM). Sending from the user's own Gmail preserves sender reputation and control. This is a deliberate simplification, not an oversight. Do not build automated sending.

---

## 4. Locked decisions

These forks are already decided. Don't reopen them without being asked.

- **Scope:** LSU TigerRacing only. Single user, single team. No multi-tenancy.
- **Team context:** one hand-written markdown file (`context/team.md`), read off disk and inlined into prompts.
- **No vector database / RAG / embeddings.** The team context is small enough to fit in a single prompt. That tooling is for thousands of pages; there's one file. Using it here is over-engineering.
- **Sending:** copy-paste into Gmail. Nothing automated.
- **Drafting:** user explicitly selects which companies get a draft.
- **Local-first:** runs on a laptop. No cloud deploy needed.

---

## 5. Stack

| Piece | Pick | Why |
|---|---|---|
| Language | TypeScript / Node | One language for pipeline *and* UI |
| Framework | Next.js (App Router) | UI + server logic in one; it's React |
| Styling | Tailwind CSS | Already in the scaffold |
| Components | shadcn/ui | Copy-in components the user owns; no lock-in |
| Database | SQLite (`better-sqlite3`) | One file, zero server, right-sized |
| ORM | Drizzle | Type-safe; swaps to Postgres later by changing the driver |
| LLM | Anthropic SDK (`@anthropic-ai/sdk`) | Haiku 4.5 for bulk grunt work (query planning, relevance scoring); Sonnet 5 for email drafting |
| Local search | Google Places API | Text Search + Nearby Search for local-by-category |
| Web search | Tavily or Brave Search API | Programmatic results for national brands / firms |
| Cheap scrape | `fetch` + Cheerio + regex | Fast, disposable preview pass |
| Deep scrape | Playwright (chromium) | Only for JS-rendered pages |
| Scripts | `tsx` | Run pipeline stages directly |

**Model / API details drift.** Verify current model names, pricing, and SDK usage at <https://docs.claude.com/en/api/overview> rather than trusting memory. Use **tool use / structured output** so the model returns clean JSON (a query list, a relevance score) instead of prose that needs parsing.

---

## 6. Project layout

```
sponsor-tool/
├── context/team.md          ← the context store (hand-written)
├── data/leads.db            ← SQLite file (gitignored)
├── drizzle.config.ts
└── src/
    ├── db/
    │   ├── schema.ts        ← the spine
    │   └── index.ts         ← db client
    ├── lib/
    │   ├── anthropic.ts     ← LLM client + prompt helpers
    │   ├── search.ts        ← Places + web search
    │   └── scrape.ts        ← fetch/Cheerio + Playwright escalation
    ├── pipeline/            ← run via `npx tsx --env-file=.env.local src/pipeline/<x>.ts`
    │   ├── discover.ts
    │   ├── preview.ts
    │   ├── hunt.ts
    │   └── draft.ts
    └── app/                 ← Next.js UI (the two human gates)
```

Env vars live in `.env.local`: `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GOOGLE_MAPS_API_KEY`.

Schema changes ship via `npx drizzle-kit push` (no migration files — it's a solo tool).

---

## 7. Data model

Two tables. This is the spine; everything hangs off it.

```ts
// src/db/schema.ts
import { sqliteTable, integer, text, real } from 'drizzle-orm/sqlite-core';

export const leads = sqliteTable('leads', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  name: text('name').notNull(),
  website: text('website'),
  category: text('category'),
  source: text('source'),                       // 'places' | 'web'
  status: text('status', {
    enum: ['discovered', 'accepted', 'rejected', 'snoozed'],
  }).notNull().default('discovered'),
  relevance: real('relevance'),                 // 0..1, from the cheap AI pass
  whyRelevant: text('why_relevant'),
  knowsFsae: integer('knows_fsae', { mode: 'boolean' }),  // picks the email template
  contactEmail: text('contact_email'),
  contactName: text('contact_name'),
  contactRole: text('contact_role'),
  contactConfidence: text('contact_confidence', {
    enum: ['verified', 'found', 'guessed', 'none'],
  }),
  createdAt: integer('created_at', { mode: 'timestamp' })
    .notNull().$defaultFn(() => new Date()),
});

export const emails = sqliteTable('emails', {
  id: integer('id').primaryKey({ autoIncrement: true }),
  leadId: integer('lead_id').notNull().references(() => leads.id),
  subject: text('subject'),
  body: text('body'),
  status: text('status', {
    enum: ['drafted', 'approved', 'sent', 'replied'],
  }).notNull().default('drafted'),
  createdAt: integer('created_at', { mode: 'timestamp' })
    .notNull().$defaultFn(() => new Date()),
  sentAt: integer('sent_at', { mode: 'timestamp' }),
});
```

**State machine.** Every lead is always in exactly one `status` and moves on defined events. `rejected` is permanent memory — the graveyard — so broad search never re-surfaces a company the user already dismissed. De-duplicate on discovery against everything already in the table, regardless of status.

**Contact fields are flat on the lead** for v1 (simple). If the deep hunt starts finding *multiple* candidate contacts per company and they all need keeping, split them into a `contacts` table then — **not before**.

---

## 8. Frontend spec

Two screens. Both read and write the same SQLite file the pipeline uses.

Use **server components** to read leads, and **server actions** for mutations (accept/reject/snooze/approve). There's no need for a hand-built REST layer or a client-side data-fetching library — the mutation calls the action, revalidates, done.

### Screen A — Curate (`/curate`) — human gate #1

The high-volume triage inbox. Shows `status = 'discovered'` leads, **sorted by `relevance` descending** so the best land first.

Per lead, show only what's needed to judge: name, category, website link, the one-line `whyRelevant`, relevance score, source.

**This screen lives or dies on speed.** The user rejects far more than they keep.
- **Keyboard-first:** `A` accept, `R` reject, `S` snooze, `J`/`K` or arrows to move. Show the shortcuts in the UI.
- **One action = one keystroke.** No confirm dialogs, no modals in the hot path.
- **Undo, not confirmation.** A brief undo affordance after each action beats an "are you sure?" on every one.
- Optimistic UI — the row should clear instantly, not after a round trip.
- Dense list. Many rows visible at once. This is a working tool, not a marketing page.
- Empty state = an invitation to act ("No leads to review. Run discover to find more."), not a shrug.

### Screen B — Drafts (`/drafts`) — human gate #2

Shows accepted leads and their staged emails.

- List of accepted leads with their `contactConfidence` **visibly labeled** — a `guessed` email must never look like a `verified` one. This is the confidence-over-certainty rule made visual. Color/label it clearly; the user needs to decide whether to trust it before sending.
- Leads the deep hunt found nothing for should be visibly flagged, not silently hidden.
- User selects which leads to draft for (explicit selection — this is a locked decision), triggers drafting.
- Draft view: editable subject + body, **Copy to clipboard** as the primary action (that's the whole send story), then mark approved/sent.
- Buttons say what happens: "Copy email", "Mark sent", "Reject lead". An action keeps the same name through the whole flow.

### Design direction

This is an **internal power tool**, not a marketing site. Ground it in that: dense, fast, legible, utilitarian — closer to an email client or a ticket queue than a landing page. Restraint is the brief. Do not add a hero, gradients, or decorative animation.

- **Palette:** LSU TigerRacing is purple and gold. Use them as *accents and state signals only* (selection, confidence labels, status chips) against a neutral base. Do not wash the UI in purple — a triage tool needs a calm background so the signals read.
- **Type:** one clean utility face. Tabular figures for the relevance score so columns align. Type here is a delivery vehicle; that's correct for this brief.
- **Structure encodes meaning:** confidence labels and status chips carry real information — they are not decoration. Nothing else should compete with them for attention.
- **Motion:** only where it does work (row clearing on action, undo toast). Nothing ambient.
- **Quality floor, unannounced:** visible keyboard focus, respects reduced motion. Mobile responsiveness is a non-goal — this is a laptop tool.

---

## 9. Team context (`context/team.md`)

Hand-written, the single source of truth every AI step reads. Should contain:

- Identity: LSU TigerRacing, Formula SAE **Electric**, Louisiana State University; operating 12+ years; positioned as LSU's premier engineering team.
- Roster size and divisions/subteams.
- History and milestones (competition finishes, places gained, notable builds).
- 501(c)(3) status and the tax-deductibility framing.
- What a sponsor actually gets — the ROI story — and the ask tiers.
- Brand narrative: a free-text blob the email writer can riff on.

**Keep both shapes: structured facts + a prose narrative.** They serve two different consumers — the search planner needs clean facts to build queries from ("electric, Louisiana, motorsport, engineering recruiting"); the email writer needs prose to make it sing. One shape can't serve both well.

Existing assets to draw on: a sponsorship packet (milestone blurbs, ROI page, purple/gold mockups) and two cold email template variants — one for recipients who **know** what FSAE is, one for those who **don't**. The `knowsFsae` tag on a lead picks between them.

---

## 10. Open decision (not yet made)

When the deep hunt finds **nothing solid** for an accepted lead — dead end, only a generic `info@` — what happens? Options: drop the lead, draft to the general inbox anyway, or flag it for manual hunting. **Ask the user before implementing a behavior here.** This choice sizes how sophisticated the hunt node needs to be.

---

## 11. Do NOT

- Do not let the AI be the source of company facts. Ever.
- Do not build automated email sending.
- Do not add: Docker, Kubernetes, microservices, a job queue (BullMQ/Redis), a Postgres server, a vector database, or a cloud deploy. None are needed at this scale, and reaching for them is how solo tools die before shipping.
- Do not move the deep hunt before curation.
- Do not treat a guessed email as verified.
- Do not build a `contacts` table until multiple contacts per lead are actually needed.
- Do not design the UI like a marketing page.

Add complexity only when a real need shows up — never in anticipation.

# CLAUDE.md

Working guide for this repo. The full spec lives in **`CLAUDE-CONTEXT.md`** — read it before any non-trivial work. This file is the short version plus current state.

## What this is

An internal tool for **LSU TigerRacing** (Formula SAE Electric team) that finds potential sponsor companies and drafts personalized cold outreach emails. **Single user** (the team's Software/PR lead), runs locally on a laptop. It's a **CRM pipeline with a data spine**, not a "magic email button": a company enters as a raw name and moves through stages until it exits as a drafted email.

## Governing principle — do not violate

**AI at the edges, reliable machinery in the middle.** The LLM *plans* searches and *scores/writes*. Real APIs (Google Places, web search) do the actual *finding*. **Nothing enters the lead store unless a real API returned it** — an AI suggestion is not data until a real service confirms it exists. Emailing a hallucinated company is the failure mode this whole design prevents.

Corollaries:
- **Cheap pass before expensive pass** — shallow work on everything, slow/costly work only on human-curated survivors.
- **Confidence over certainty** — label how sure we are (e.g. a guessed email) instead of pretending it's fact.

## The flow

`Discover → Preview → [HUMAN: Curate] → Deep hunt → Draft → [HUMAN: Approve] → Send (manual)`

- **Discover** — AI writes a bucketed *search plan* (queries, not companies) → fires at Google Places + web search → normalize into leads.
- **Preview** — cheap pass on every raw lead (fetch site, regex email, category + one-line "why relevant").
- **Curate** — human gate #1. Accept/reject/snooze fast. Rejects go to a permanent graveyard.
- **Deep hunt** — *only on accepted leads.* Find the right person + real email; escalate to Playwright only for JS-rendered sites. Assign a confidence label.
- **Draft** — AI writes a tailored email (template chosen by `knowsFsae` tag).
- **Approve** — human gate #2. Edit/approve/kill.
- **Send** — user copy-pastes into Gmail manually. Deliberately a black box.

Deep hunt comes **after** curation on purpose (it's slow/costly/blockable). Send is manual on purpose (deliverability + CAN-SPAM). Don't "helpfully" reorder or automate these.

## Stack

- **TypeScript / Node**, **Next.js** (App Router), **Tailwind**, **shadcn/ui**
- **SQLite** via `better-sqlite3`, **Drizzle** ORM (schema pushed with `npx drizzle-kit push`, no migration files)
- **Anthropic SDK** — Haiku 4.5 for bulk grunt work (query planning, relevance scoring); Sonnet 5 for email drafting
- **Google Places API** (local search), **Tavily/Brave** (web search)
- **fetch + Cheerio + regex** (cheap scrape), **Playwright/chromium** (deep scrape only)
- **tsx** to run pipeline stages: `npx tsx --env-file=.env.local src/pipeline/<x>.ts`
- Env in `.env.local`: `ANTHROPIC_API_KEY`, `TAVILY_API_KEY`, `GOOGLE_MAPS_API_KEY`
- Use **tool use / structured output** so the model returns clean JSON, not prose. Verify current model names/pricing/SDK at https://docs.claude.com/en/api/overview — don't trust memory.

## Layout (target)

```
context/team.md      ← hand-written context store, inlined into every AI prompt
data/leads.db        ← SQLite (gitignored)
src/db/{schema.ts,index.ts}
src/lib/{anthropic.ts,search.ts,scrape.ts}
src/pipeline/{discover,preview,hunt,draft}.ts
src/app/             ← Next.js UI (the two human gates)
```

## Data model

Two tables, `leads` and `emails` (full definition in `CLAUDE-CONTEXT.md` §7). Notes:
- `leads.status`: `discovered | accepted | rejected | snoozed`. `rejected` is permanent memory. **De-dup on discovery against all rows regardless of status.**
- `contactConfidence`: `verified | found | guessed | none`.
- Contact fields are **flat on the lead** for v1. Only split into a `contacts` table if multiple contacts per company actually need keeping — not before.
- `emails.status`: `drafted | approved | sent | replied`.

## Frontend

Two screens, both read/write the same SQLite file. Use **server components** to read, **server actions** for mutations — no hand-built REST layer, no client data-fetching library.

- **`/curate`** (gate #1) — high-volume triage of `status='discovered'`, sorted by `relevance` desc. Keyboard-first (`A`/`R`/`S`, `J`/`K`/arrows), one keystroke = one action, optimistic clear, undo-not-confirm, dense list. Lives or dies on speed.
- **`/drafts`** (gate #2) — accepted leads + staged emails. `contactConfidence` **visibly labeled** (a `guessed` email must never look `verified`). Dead-end leads flagged, not hidden. Explicit user selection to draft. Draft view: editable subject/body, **Copy to clipboard** as primary action, then mark approved/sent.

**Design:** internal power tool, not a marketing page. Dense, fast, legible, utilitarian. Purple/gold (LSU) as *accents and state signals only* against a neutral base. Tabular figures for the score. Visible focus, respects reduced motion. No hero, gradients, or ambient animation. Mobile is a non-goal.

## Locked decisions (don't reopen unasked)

LSU TigerRacing only, single user. Team context = one markdown file. **No** vector DB / RAG / embeddings. Sending = manual copy-paste. Drafting = explicit user selection. Local-first, no cloud deploy.

## Do NOT

- Let the AI be the source of company facts. Ever.
- Build automated email sending.
- Add Docker, K8s, microservices, a job queue, Postgres, a vector DB, or a cloud deploy.
- Move the deep hunt before curation.
- Treat a guessed email as verified.
- Build a `contacts` table before multiple contacts per lead are actually needed.
- Design the UI like a marketing page.

Add complexity only when a real need shows up — never in anticipation.

## Open question (ask before implementing)

When deep hunt finds nothing solid for an accepted lead (dead end / only generic `info@`): drop it, draft to the general inbox anyway, or flag for manual hunting? **Ask the user** — this sizes how sophisticated the hunt node must be.

## Current state (2026-07-22)

Repo is a fresh scaffold: only `CLAUDE-CONTEXT.md`, `README.md`, this file. **No code, no package.json, no Next.js app yet.** First build steps: scaffold Next.js + Tailwind + shadcn, set up Drizzle schema + SQLite client, write `context/team.md`, then build pipeline stages and the two UI screens.

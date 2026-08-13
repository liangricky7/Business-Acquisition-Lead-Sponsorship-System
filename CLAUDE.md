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

## The spreadsheet (outreach history)

The team already tracks outreach in a shared OneDrive workbook. It is the **source of prior contact** and stays the team's human-readable artifact — but it is **not** the store.

```
~/Library/CloudStorage/OneDrive-LouisianaStateUniversity/MIE Global-TigerRacing - 2027/
  Administration/Finances + Sponsorships/Sponsorship Forms/
  Sponsorships Excel + Packet/26-27 Sponsorships.xlsx
```

Sheet **`Potentail Sponsors`** — note the typo, it's in the real file; match it exactly, never "fix" it (teammates have links and references into this workbook). 336 companies, headers in row 1, columns A–N. Column AG + the `Misc.` sheet are a data-validation dropdown source. Other sheets (`Sponsor Care Packages`, `Misc.`) are out of scope — never touch them.

**SQLite is the engine; the workbook is an interface.** Import on the way in, explicit sync on the way out.

`Status` → the spine (case is inconsistent in the sheet — normalize on read):

| Sheet status | → lead | + email row |
|---|---|---|
| `Need to reach out` (172) | `accepted` | — (vetted, skips `/curate`, goes to deep hunt) |
| `Reaching out` (148) | `accepted` | `sent`, `sentAt` = Date column |
| `Accepted` (8) | `accepted` | `sent` — current sponsor, **never cold-email** |
| `Rejected` (8) | `rejected` | — permanent graveyard |

**Sync rules — all three are load-bearing:**
1. **Sync is an explicit command, never per-mutation.** `/curate` writes only to SQLite. Batched writes are what stop OneDrive spawning conflicted copies.
2. **Refuse to write while the file is open.** Excel leaves a `~$26-27 Sponsorships.xlsx` lock file beside it — detect it and abort with "close the sheet first" rather than race.
3. **Modify cells in place, write via temp file + atomic rename.** Never regenerate the workbook — that destroys the dropdown validation, formatting, and every column we don't model.

**Only model what the pipeline uses.** Columns we don't read (`Team Contact`, `Address`, `City`, …) survive because we never touch those cells — that's the rule that keeps the schema lean instead of mirroring 14 columns. We write back only: `Status`, `Date`, `Primary Contact Information`, `Website`.

Row identity: first sync writes the lead id into free column **O**; after that, matching is exact. Before it exists, fall back to normalized company name (lowercase, strip punctuation and `Inc`/`LLC`/`Co`).

## Stack

- **TypeScript / Node**, **Next.js** (App Router), **Tailwind**, **shadcn/ui**
- **SQLite** via `better-sqlite3`, **Drizzle** ORM (schema pushed with `npx drizzle-kit push`, no migration files)
- **Anthropic SDK** — Haiku 4.5 for bulk grunt work (query planning, relevance scoring); Sonnet 5 for email drafting
- **Google Places API** (local search), **Tavily/Brave** (web search)
- **fetch + Cheerio + regex** (cheap scrape), **Playwright/chromium** (deep scrape only)
- **tsx** to run pipeline stages: `npx tsx --env-file=.env.local src/pipeline/<x>.ts`
- Env in `.env.local`: `TAVILY_API_KEY`, `GOOGLE_MAPS_API_KEY`. **The Anthropic key is never in env** — see *API key gate* below.
- Use **tool use / structured output** so the model returns clean JSON, not prose. Verify current model names/pricing/SDK at https://docs.claude.com/en/api/overview — don't trust memory.

## API key gate

**Nothing runs until the user types an Anthropic API key, and the key dies with the process.** It is never written to disk, never inserted into SQLite, never logged, never returned to the browser, and never read from the environment.

- `src/lib/keys.ts` — the store. Holds the key on `globalThis` (survives Next.js HMR) and **deletes `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` from `process.env` at load**. Without that, a stray `.env.local` entry or an `ant auth login` profile on disk would silently satisfy the gate.
- `src/lib/anthropic.ts` — builds a client per call with an explicit `apiKey`. **Never cache the client in a module singleton** — it would keep the key alive past `clearKey()`.
- `src/app/layout.tsx` — checks `hasKey()` per request in the *root* layout, so the gate covers every route including ones added later.
- `src/lib/key-prompt.ts` — `boot()` prompts on stdin with echo off. Call it at the top of every pipeline script.

**Each process holds its own key.** The Next.js server and each `npx tsx` run are separate processes with separate memory, so each prompts independently. That's the design, not a bug — there is nowhere shared to put it that isn't disk.

Tavily and Google Places keys stay in `.env.local` for now; they're service-account-ish and not the user's personal credential. Say the word if they should get the same treatment.

## Layout (target)

```
context/team.md      ← hand-written context store, inlined into every AI prompt
data/leads.db        ← SQLite (gitignored)
src/db/{schema.ts,index.ts}
src/lib/{keys.ts,key-prompt.ts}          ← in-memory API key gate
src/lib/{anthropic.ts,search.ts,scrape.ts}
src/pipeline/{discover,preview,hunt,draft}.ts
src/pipeline/{import-sheet,sync-sheet}.ts   ← OneDrive workbook in / out
src/app/             ← Next.js UI (the two human gates)
```

## Data model

Two tables, `leads` and `emails` (full definition in `CLAUDE-CONTEXT.md` §7). Notes:
- `leads.status`: `discovered | accepted | rejected | snoozed`. `rejected` is permanent memory. **De-dup on discovery against all rows regardless of status.**
- `contactConfidence`: `verified | found | guessed | none`.
- Contact fields are **flat on the lead** for v1. Only split into a `contacts` table if multiple contacts per company actually need keeping — not before.
- `emails.status`: `drafted | approved | sent | replied`.

Five columns added to `leads` for the workbook — each earns its place from real data in the sheet, not anticipation:
- `sheetRow` (int, nullable) — row identity for round-trip sync.
- `notes` (text) — sheet `Notes`, 147/336 filled. Real context for drafting.
- `sponsorAsk` (text) — sheet `Value` ("300$ power sensor", "decrease weight of car"). What we want *from* them; the single best drafting input in the file.
- `contactMethod` (text) — sheet `Contact Method`. **Load-bearing:** ~100 of these are `Contact form`, which can't be cold-emailed at all. Drafting must branch on it.
- `locality` (text) — `Local` / `National`. Local shops and national suppliers are different pitches.

## Frontend

Two screens, both read/write the same SQLite file. Use **server components** to read, **server actions** for mutations — no hand-built REST layer, no client data-fetching library.

- **`/curate`** (gate #1) — high-volume triage of `status='discovered'`, sorted by `relevance` desc. Keyboard-first (`A`/`R`/`S`, `J`/`K`/arrows), one keystroke = one action, optimistic clear, undo-not-confirm, dense list. Lives or dies on speed.
- **`/drafts`** (gate #2) — accepted leads + staged emails. `contactConfidence` **visibly labeled** (a `guessed` email must never look `verified`). Dead-end leads flagged, not hidden. Explicit user selection to draft. Draft view: editable subject/body, **Copy to clipboard** as primary action, then mark approved/sent.

**Design:** internal power tool, not a marketing page. Dense, fast, legible, utilitarian. Purple/gold (LSU) as *accents and state signals only* against a neutral base. Tabular figures for the score. Visible focus, respects reduced motion. No hero, gradients, or ambient animation. Mobile is a non-goal.

## Locked decisions (don't reopen unasked)

LSU TigerRacing only, single user. Team context = one markdown file. **No** vector DB / RAG / embeddings. Sending = manual copy-paste. Drafting = explicit user selection. Local-first, no cloud deploy. **SQLite is the store; the OneDrive workbook is an import source and a sync target, never the database.** **The Anthropic key is entered per process and held in memory only** — never persisted, never read from env. `Need to reach out` rows are pre-vetted — they import as `accepted` and skip `/curate`.

## Do NOT

- Let the AI be the source of company facts. Ever.
- Build automated email sending.
- Add Docker, K8s, microservices, a job queue, Postgres, a vector DB, or a cloud deploy.
- Move the deep hunt before curation.
- Treat a guessed email as verified.
- Build a `contacts` table before multiple contacts per lead are actually needed.
- Design the UI like a marketing page.
- Persist the Anthropic API key anywhere — env file, SQLite, cookie, session, localStorage, log line, or error message. In memory, for one process lifetime, or not at all.
- Cache the Anthropic client in a module singleton (it outlives `clearKey()`), or construct one without an explicit `apiKey` (the SDK falls back to env and on-disk profiles).
- Read or write the workbook on every mutation. Sync is an explicit, batched command.
- Regenerate the workbook, rename the `Potentail Sponsors` sheet, reorder columns, or touch `Sponsor Care Packages` / `Misc.`.
- Cold-email a company whose sheet status was `Accepted` — that's a current sponsor.

Add complexity only when a real need shows up — never in anticipation.

## Open question (ask before implementing)

When deep hunt finds nothing solid for an accepted lead (dead end / only generic `info@`): drop it, draft to the general inbox anyway, or flag for manual hunting? **Ask the user** — this sizes how sophisticated the hunt node must be.

## Current state (2026-08-13)

First code landed: the API key gate (`src/lib/keys.ts`, `key-prompt.ts`, `anthropic.ts`, `src/app/{layout,key-gate}.tsx`, `src/app/actions/key.ts`). **Still no `package.json`, no Tailwind config, no `globals.css`** — these files are written against the target stack and don't run until the scaffold exists.

Design settled this session: the OneDrive workbook becomes import + sync (see *The spreadsheet* above). Build order:
1. Scaffold Next.js + Tailwind + shadcn; Drizzle schema + SQLite client. This is what makes the gate files above runnable.
2. `import-sheet.ts` — 336 companies of real history in, de-dup seeded from day one. Do this **before** any discovery run, or discovery burns Places calls re-finding companies already in the sheet.
3. `context/team.md`.
4. Pipeline stages, then the two UI screens.
5. `sync-sheet.ts` last — nothing to sync back until the pipeline produces changes.

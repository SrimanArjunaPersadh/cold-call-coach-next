# COLD CALL COACH + CRM — MIGRATION MASTER PLAN
## Next.js Translation Spec & Design System · v1.0 · 2026-07-29

> **What this document is.** The single source of truth for migrating the Cold Call
> Coach + CRM from vanilla single-file to Next.js + TypeScript + Tailwind + shadcn/ui
> on Vercel. Claude Code reads this fresh every session. It survives context loss.
> It is a TRANSLATION SPEC of a frozen, verified feature set — not a redesign brief.
> STATUS.md in the old repo describes what exists; this document describes what it
> becomes. Where they conflict, this document wins.
>
> **What Claude Code may never do under this plan:** invent features, reopen the
> scoring schema, let the model do arithmetic, restyle beyond the design system
> below, or build ahead of the current phase.

---

## 0. TWO DEFAULT RULINGS — OVERRIDABLE

Two decisions were resolved by recommended default, not explicit adjudication.
Either can be reversed with a one-line instruction before its build phase starts.

1. **Score trend: KEEP, GATED.** Below 5 scored calls, the trend slot renders the
   honest empty state: `Trend unlocks at 5 scored calls · you have {n}`. At ≥5,
   the line renders. Rationale: a line through 3 points is noise; at 5+ it is the
   point of a coaching tool.
2. ~~**CSV import: CUT for this migration.** Not translated. Google Maps scraper
   remains the sole lead-acquisition path. Logged in §12 as deferred re-add if a
   real external lead list ever materialises.~~ **REVERSED 2026-09-15 by the
   owner**, which is what this section says either ruling is for. §12's trigger
   fired — a real lead list arrived from outside Google Maps. Built as Phase 8c
   (§11); the terms of the re-add, including what did NOT come back with it, are
   in §3's third amendment. The struck text stays because the reasoning was
   correct when it was written, and a reversal is only legible next to it.

---

## 1. DESIGN PHILOSOPHY — RULES FOR EVERY SCREEN

These are the owner's rules, in the owner's voice. Claude Code obeys them on
every screen, every component, every empty state.

1. **Less is more.** Every element earns its place or it doesn't ship. When in
   doubt, leave it out — a missing element is a one-line follow-up; a noisy
   screen is a redesign.
2. **Data is the product.** This is a solo instrument, not a marketing surface.
   Numbers, scores, evidence, and next actions — nothing decorative.
3. **Readable by a stranger.** Someone who has never seen this tool should parse
   any screen in under ten seconds: what is this, what's the score, what do I do
   next. Kindo's scorecard passes this test; every screen here must too.
4. **Light exposes, so nothing hides.** The light palette was chosen because it
   makes sloppy spacing visible. If a layout only looks acceptable because
   spacing is ambiguous, fix the spacing.
5. **Colour is semantic or absent.** Cyan is the interaction accent, capped at
   ≤5% of any viewport. Green/red/amber mean pass/fail/warn and nothing else.
   No colour is ever decoration.
6. **One person, low volume, honest numbers.** No metric renders as signal when
   the underlying n makes it noise. Gates and empty states over fake trends.
7. **The model never does arithmetic.** Non-negotiable. See §6.

> **AMENDED 2026-08-02, before Phase 8b, by the owner.** Rule 4 stands and light
> remains the DEFAULT — but it is no longer the only skin. The owner asked for a
> dark mode ("as it stands, it's a bit bright"), toggled from the nav. What rule
> 4 actually defends survives intact: spacing and layout are still audited in
> the light skin, where ambiguity has nowhere to hide. Dark is the same §4 token
> names with §4.5's values behind them, and every other rule on this list —
> cyan ≤5%, semantic colour only, honest numbers — is graded in BOTH skins.
> §4.1's "identity break from NutriSA" is likewise unbroken: the identity is the
> navy/cyan terminal palette, not the lightness of the page behind it.

---

## 2. BUILD TARGET & STACK

| Concern | Decision |
|---|---|
| Framework | Next.js (App Router) + TypeScript, strict mode |
| Styling | Tailwind CSS + shadcn/ui primitives, themed by the tokens in §4 |
| Repo | **New GitHub repo**, new Vercel project. Not a branch of the old repo — `create-next-app` owns the root and collides with the existing `index.html` + `api/` tree, and the Phase 9 side-by-side cutover only works cleanly as two real deployments. |
| Hosting | Vercel, new project, same env vars re-added once |
| API | Next.js Route Handlers translating the existing serverless functions 1:1 (§9) |
| Runtime | Node runtime, NOT Edge — deliberate, carried over from the old app |
| Data | Same Supabase project: Postgres + private Storage bucket. No schema changes. **Lifted for Phases 11a–11d only (§3's fifth amendment):** new tables are allowed there; `leads` and `calls` columns stay untouched. |
| Env vars | Identical set: `ANTHROPIC_API_KEY`, `DEEPGRAM_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `APP_SECRET`, `SUPABASE_RECORDINGS_BUCKET`, Apify token. Optional, with code defaults: `ANTHROPIC_MODEL` (→ `claude-haiku-4-5`), `PHASE1_USER_ID` (→ `solo`). **The `APIFY_TOKEN` (spec) vs `APIFY_API_TOKEN` (code) naming inconsistency is KNOWN and PRESERVED — do not fix.** *Corrected 2026-07-29: this row previously read `SUPABASE_ANON_KEY`, which no code path uses — `api/_supabase.js` reads `SUPABASE_SERVICE_ROLE_KEY`, and §9's private-bucket access and server-side clamps require service-role. Verified live against the project. The anon key is not used by this app and must not be added.* **Added for Phases 11a–11d (§3's fifth amendment):** `SERPER_API_KEY`, `EMAIL_VERIFIER_KEY`, `JINA_API_KEY` (optional), and `MONTHLY_SPEND_CAP_ZAR` (code default R540, about $30). The existing Apify token covers the Facebook actor. |
| Auth | Shared-secret `x-app-secret` gate, fail-closed, `requireSecret` first line of every handler. Real auth belongs to the multi-user phase, not this one. |
| Old app | Stays live and untouched until the cutover checklist (§11, Phase 9) passes. *Corrected 2026-12-04: this row said "Phase 10", but the cutover has been Phase 9 since §11 was written. It mattered once §11 gained a real Phase 10 (the Run Sheet redesign).* |

---

## 3. FEATURE INVENTORY — KEEP / REFINE / CUT

Adjudicated 2026-07-29. This table is closed. Nothing may be added to it.

> **AMENDED 2026-07-30, during Phase 6, by the owner.** One addition, and it is
> logged here precisely because this table is closed: the scraper's **location
> field gained a suggestion list** (`SA_LOCATIONS` in `lib/scrape.ts`, rendered
> as a native `<datalist>`). The owner asked for it after the first Phase 6
> build — typing "Durban, South Africa" in full every run, with a mistyped area
> costing a real Apify run before it announces itself. **A future session must
> not strip this as an invented feature.** Three things bound it: the input stays
> free text, so the list can only save keystrokes and can never refuse a search;
> the list is hardcoded, so no new dependency, env var or per-keystroke cost
> enters the app; and every entry carries its region, because the actor geocodes
> the string as typed and Berea and Morningside each exist in both Durban and
> Johannesburg. **Google Places Autocomplete was considered and rejected** for
> this migration — it wants a second paid dependency, a `GOOGLE_PLACES_KEY`, a
> new §9 route and per-keystroke billing on a tool whose only other cost is one
> Apify run. Logged in §12 as the re-add if the calling ever leaves KwaZulu-Natal.

> **AMENDED AGAIN 2026-08-02, before Phase 8b, by the owner.** Second addition:
> **dark mode** — a light/dark toggle in the nav. Logged here because this table
> is closed and an unrecorded control is a control a future session strips as
> invented. Three things bound it: **light stays the default** (§1.4 chose it
> deliberately; dark is opt-in and remembered in `localStorage`, and the app
> never follows `prefers-color-scheme` — an app that flips skin because the
> phone's clock crossed sunset is a surprise, not a feature); **it is one
> control in the nav, not a settings screen** (this app has no settings surface
> and does not grow one for a toggle); and **it is tokens only** — components
> are untouched, the dark values live behind §4's existing token names (§4.5),
> so no screen can drift dark-only or light-only. Built as Phase 8b (§11).

> **AMENDED A THIRD TIME 2026-09-15, before Phase 8c, by the owner.** Three
> additions, and the first is not really an addition at all — it is §0 ruling 2
> being exercised. The owner: *"I want to add an import/export feature that
> allows me to either import or export the lead list that I've created outside
> of the web app itself"*, and, separately, *"a multi-lead selector… as it
> stands, I have to delete each one individually, which is time-consuming, very
> manual, and labor-intensive."*
>
> **1 — CSV import: UNCUT.** §0 said either default ruling "can be reversed with
> a one-line instruction before its build phase starts", and §12's trigger for
> this one was "if a real lead list ever arrives from outside Google Maps
> (bought list, GHL export, collaborator's spreadsheet)". One did. The CUT row
> in the table below stays struck rather than deleted, because the reasoning in
> it was correct at the time and the record of WHY it was cut is what makes the
> re-add legible. What came back is the auto-mapper and the mapping UI; what did
> NOT is the garbage-file guard, and that is a deliberate subtraction — a
> heuristic deciding a file "is not really a lead list" can refuse a file that is
> fine, and the preview replaces it without that failure mode. **Excel is not
> read.** `.xlsx` is a ZIP of XML and reading it costs either a ~400KB
> dependency or a hand-rolled inflate; the modal detects a workbook by its magic
> bytes and says `File → Save As → CSV UTF-8`. That is the Google Places ruling
> applied again — see §12 for the trigger to revisit.
>
> **2 — CSV export: NEW, and the only genuinely invented thing in this phase.**
> Nothing in this document anticipated it. Three things bound it: it writes the
> IMPORTER'S OWN column keys, so export → edit in Excel → import round-trips and
> there is no second schema to keep in step; it carries **no `id`** (an export is
> a lead list, not a backup — ids would invite a re-import to mean "update these
> rows", which is a sync feature nobody asked for); and **no email column**, same
> as everything else here. It is a client-side `Blob` off the rows already in
> state, so it adds no route and cannot fail on the network.
>
> **3 — Multi-select + bulk delete: NEW.** A MODE, not a permanent control, and
> that is the whole of its bounding. §7 closed the card face at four things, so a
> checkbox on every card forever — to serve an action taken about once a month —
> was rejected, as was long-press, which competes directly with the 5px drag
> threshold. In select mode the card is a checkbox, the drag is off, and the
> stage count in each header becomes select-all-in-this-column. Bulk delete is
> `?ids=` on the EXISTING `DELETE /api/leads`, not a sixth route: same verb, same
> resource, same `user_id` clamp, and it mirrors POST, which has taken
> `{ leads: [...] }` alongside a single lead since Phase 1. **§9's table still
> has exactly five rows.**
>
> One thing the owner did not ask for and got anyway, recorded so it is not
> mistaken for drift: **the bulk-insert branch of `POST /api/leads` now dedupes**,
> by exactly the rule `/api/scrape` has used since Phase 6 (moved to
> `lib/lead-dedupe.ts`, unchanged, and tested for the first time). The old app's
> importer did not dedupe because when it was written the scraper did not exist.
> Today the spreadsheet being imported is very likely to overlap last week's
> scrape of the same suburb, and two acquisition paths with two opinions about
> what a duplicate is means the same number gets called twice.

> **AMENDED A FOURTH TIME 2026-12-04, by the owner: the Run Sheet redesign.**
> Not a new feature. It is a re-presentation of what this table already keeps,
> and §4.6 is the spec. Logged here because it changes which screen is home: `/`
> becomes the Run Sheet (call queue plus brief), the Kanban board stays as a full
> view, and the dashboard's surviving numbers, **including the stale-leads
> hygiene counts KEPT below**, move into a one-line ledger. Nothing in KEEP is
> cut by it. **It does NOT admit the lead engine** (discovery, enrichment, ICP
> config, pipeline monitor, cost tracking). That came the same day as a separate
> amendment, the fifth (below). The research is in
> `reports/SA logistics lead engine.md`. Built as Phase 10 (§11), after the
> cutover.

> **AMENDED A FIFTH TIME 2026-12-04, by the owner: the lead engine.** Modelled
> on about 60% of a reference "AI SDR" build, studied in session on 2026-12-04
> from its transcript and 11 screen captures. The engine keeps that build's
> spine: discover → dedupe → score → threshold → enrich → brief → monitor. **It
> drops the other 40% outright: no email sending, no sequences, no LinkedIn
> actions, no CRM sync, no team seats.** The owner sells ad services to KZN
> logistics companies, phone-first, on a data budget under ~$30/month. Four
> additions, each bounded:
>
> 1. **ICP config + deterministic scorer.** One versioned ICP made of criteria,
>    weights, knock-outs and a threshold. The model returns only
>    `pass | fail | unknown` per criterion, with a verbatim quote and a source
>    id. **Code** checks every quote against its stored source (a quote not
>    found downgrades to `unknown`) and sums the points. It also computes
>    coverage, the ceiling (best score if every unknown passed), the trigger
>    decay and the band (Hot / Warm / Nurture). The tool schema has no score,
>    points or weight field, and the model never sees the weights. §6's second
>    contract is the spec.
> 2. **Enrichment, cheapest first, stopping when the lead is complete:**
>    1. Company team/contact pages via plain fetch, with Jina Reader as the
>       fallback.
>    2. Serper search snippets: `site:linkedin.com/in` and Freight News. These
>       are search-result snippets only; **LinkedIn itself is never fetched.**
>    3. Email address patterns plus a third-party verifier.
>    4. Free code signals: Meta Pixel, GTM/GA4, the Google Ads tag, HTTPS, and
>       PageSpeed via the free API.
>    5. Facebook page/ad status via one Apify actor, spot-checked on 20 SA pages
>       before it is trusted. The official Meta Ad Library API returns no SA
>       commercial ads.
> 3. **The brief.** Why call, the opener, three questions, landmines, then
>    company and person, then the ICP receipt (§4.6's receipt layout). Every
>    claim carries a source chip. A missing field says "Not found"; it is never
>    invented.
> 4. **Pipeline monitor + cost.** Runs with stage counters and a quiet log.
>    `cost_events` records every paid call. The monitor shows cost per lead and
>    per qualified lead, and spend by provider. A cost preview comes before each
>    run. **A server-side monthly cap refuses any paid route once recorded spend
>    reaches it.**
>
> **Email: stored, never sent** (the owner's call). The pre-merge rule "no email
> fields" becomes **"no email sending"** (§9, §10). A decision-maker's email may
> be stored with its source and verification status. No dependency that can
> send mail enters the repo, and no route sends one.
>
> **The compliance layer was researched and ruled out of scope by the owner the
> same day.** That covers the consent gate, NCC opt-out registry cleansing, the
> calling-hours check, the recording notice and a suppression list. Recorded in
> §12 so a future session neither builds it unasked nor mistakes its absence for
> an oversight.
>
> **Rules this lifts on purpose:**
> - §2's "no schema changes", for Phases 11a–11d only.
> - §9's five-route table, which becomes seven.
>
> Each is recorded where it lives. Built as Phases 11a–11d (§11), after
> Phase 10.

### KEEP (translate as-is, behaviour identical)
| Feature | Notes |
|---|---|
| Coach loop: record → upload → Deepgram Nova-3 diarised → Claude Haiku forced-tool-use scoring → persist | The spine. Behaviour-identical translation. |
| Six Hormozi scoring dimensions + forced-tool-use JSON schema | **FROZEN.** See §5. |
| JS-computed metrics: talk share, longest monologue (1.5s gap-merge), filler count | Ported as a pure typed function **with unit tests — its first ever**. See §6. Filler count explicitly survived a cut review: it names a behaviour fixable on the next call. |
| Speaker swap (manual cycle, full metric recompute, debounced persist) | Behaviour-identical. |
| Call ↔ lead linking (`lead_id` FK, `ON DELETE SET NULL`, per-lead call history with metrics strip) | Behaviour-identical. |
| Call delete (storage-first ordering, 404-from-Storage = success, skip `pending/`, `user_id='solo'` clamp) | Behaviour-identical. `confirm()` may become a shadcn AlertDialog — sanctioned upgrade. |
| Apify Google Maps scraper (25-result server clamp, phone-first dedup, minReviews default 5, neutral zero-outcome toast) | Behaviour-identical, **plus the location suggestion list added 2026-07-30 — see the amendment above.** |
| Lead add/edit/delete modal | shadcn Dialog + Form. |
| Drag-drop with edge autoscroll | Mobile necessity. Library choice free (dnd-kit suggested); behaviour must match. |
| Stale-leads hygiene counts (never called / quiet 7+ days) | The one dashboard element that improves at low volume. Dashboard tile — see §8. |

### REFINE (layout/presentation changes only — data model untouched)
| Feature | Refinement |
|---|---|
| Scorecard display | Adopt Kindo's `category → criteria → score → evidence` layout. §5. |
| Kanban terminal stage(s) | ~~Collapse `not_interested` into a count-chip / collapsed rail, expand on tap.~~ **REVERSED 2026-07-29 during Phase 4 — see §7.** All six stages are full columns; the board takes the full viewport instead of the shell's 1152px measure, and that is what reclaims the room. Layout only, either way. |
| Score trend | Gated at 5 scored calls (default ruling, §0). |
| Talk metric label | `Talk share — X% of spoken time` (already fixed in old app; carry forward). |

### CUT (do not translate; log in §12)
| Feature | Reason |
|---|---|
| Funnel visualisation | Conversion rates need volume; at 6 leads every segment is an anecdote the owner knows by name. Cheap to cut, cheap to re-add later inside component architecture, expensive only to keep. |
| Week-over-week delta | Percentage deltas on single-digit denominators are noise wearing a suit. Raw weekly count survives inside `4 / 25` (§8). |
| Average overall score | A manager's number. The practitioner's numbers are the last call and the weakest dimension. |
| ~~CSV import (incl. garbage-file guard, auto-mapper, mapping UI)~~ | ~~Struck 2026-07-29. Scraper is the real acquisition path; CSV was disproportionately complex to translate for a rarely-used surface. Deferred, not deleted from history — see §12.~~ **UNCUT 2026-09-15** — §0 ruling 2 reversed, built as Phase 8c. The auto-mapper and mapping UI came back; the garbage-file guard did not. See the third amendment above. |

### NEVER BUILD (ruled out permanently for this product)
- AI roleplay / training mode, or anything resembling it.
- Teams, multi-user, team benchmarks, seat management, org hierarchy — enterprise
  surface this solo tool does not sell to.

---

## 4. DESIGN SYSTEM — LIGHT TERMINAL

The target mood: **premium developer instrument / financial terminal.** Clinical
clarity, professional density, technical precision. The Kindo screenshots are the
taste reference for restraint and hierarchy. The navy/cyan "Neural Core" mockup
is the **anti-reference** — if any screen starts resembling it (glowing accents,
sci-fi labels, decoration posing as data), stop and strip.

> **AMENDED 2026-08-02, before Phase 8b, by the owner.** "Light Terminal" is now
> the default skin rather than the whole system: §4.5 adds an opt-in dark skin
> behind the same token names. Everything else in this section — type, geometry,
> the one-shadow rule, the four states — is skin-independent and unchanged. The
> anti-reference warning above applies with MORE force in dark, not less: dark
> ground plus glowing cyan is precisely the Neural Core failure mode, which is
> why dark's cyan budget is the same ≤5% and why nothing else in the dark
> palette saturates.

> **AMENDED AGAIN 2026-12-04, by the owner: §4.6, the Run Sheet system.** The
> owner asked for a *"fully usable"* tool and a UI that reads as *"more
> professional"*. Asked what that meant, the owner chose a **full redesign that
> keeps the identity**: navy ink, one cyan accent, and green/amber/red as
> semantic colours only. The redesign has to answer one question for a stranger
> in ten seconds: **who to call, and why.** The direction was approved on a
> rendered preview with all four proposed risks accepted: receipt scorecards,
> serif prose, condensed caps for names, and a ledger line with 2px corners.
> **§4.1–§4.5 stay in force until Phase 10 ships.** Where §4.6 disagrees with
> them, §4.6 is the target state, not current law. Lines it supersedes are named
> at the end of §4.6 rather than struck here, because the app running today
> still obeys them.

### 4.1 Palette
Deliberate identity break from the owner's dark-themed NutriSA — separate
instrument, separate skin. Define as CSS variables / Tailwind theme tokens; shadcn
components consume these, never raw hex in components.

| Token | Hex | Role |
|---|---|---|
| `--bg` | `#F7F9FC` | App background (light frost) |
| `--surface` | `#FFFFFF` | Cards, panels, modals |
| `--surface-2` | `#EFF3F9` | Insets, table header rows, collapsed rail |
| `--border` | `#E2E8F0` | All borders, 1px, no exceptions |
| `--text` | `#0A1128` | Primary text (midnight navy) |
| `--text-2` | `#3E4C66` | Secondary text |
| `--text-3` | `#64748B` | Muted / labels / timestamps (slate) |
| `--accent` | `#0891B2` | Cyan, disciplined. Interactive states ONLY: focus rings, active nav, primary buttons, links. **≤5% of any viewport. Never backgrounds, never headings, never charts-as-decoration.** |
| `--pass` | `#16A34A` | Pass / success / score ≥4 |
| `--warn` | `#D97706` | Warnings / neutral-outcome toasts / score 3 |
| `--fail` | `#DC2626` | Miss / errors / destructive / score ≤2 |

Score badge mapping (everywhere a /5 score renders): 1–2 → `--fail`, 3 → `--warn`,
4–5 → `--pass`. Badge = tinted background (10% opacity of the semantic colour) +
solid semantic text. Identical treatment in Coach panel, lead history, dashboard.

### 4.2 Typography
**Plus Jakarta Sans** for everything (via `next/font`, self-hosted). Replaces
Barlow for this app only. Numbers in data contexts always get `font-variant-numeric:
tabular-nums` so columns of scores and durations align.

App-scale type ramp (the brief's 72px hero is marketing-site scale; in-app, the
largest element is a stat):

| Role | Spec |
|---|---|
| Hero stat (dashboard numbers, overall score) | 44px / 700 / -0.02em / tabular-nums |
| Page title | 24px / 600 / -0.01em |
| Section header | 18px / 600 |
| Card header / criterion name | 15px / 600 |
| Body / evidence text | 15px / 400 / 1.6 line-height |
| Label / meta / eyebrow | 12px / 500 / +0.04em / uppercase / `--text-3` |

### 4.3 Geometry & elevation
- Spacing scale: **8 / 16 / 32 / 64 only.** No 12s, no 20s, no eyeballed values.
  (4px permitted solely for icon-to-text gaps.)
- Border-radius: **8px** cards/modals/inputs, **6px** buttons/badges/chips.
  Never pill-rounded, never 0px-sharp.
- Shadow, one and only: `box-shadow: 0 4px 20px -2px rgba(10,17,40,0.05)` on
  floating surfaces (modals, popovers, drag ghosts). Resting cards use border
  only — no shadow. No other shadow values exist.
- Datagrids over decoration: structured grids, 1px `--border` lines, generous
  whitespace, crisp type. No zebra striping, no icon soup, no illustration.
- Every interactive element: visible hover state + 2px `--accent` focus ring.
  Keyboard focus always visible.
- **Modals — sized to their contents, and the shell never scrolls.** *Added
  2026-07-30 during Phase 5; this section previously said nothing about modal
  width, and the default 512px was inherited from shadcn rather than chosen.*
  A modal that carries only a form stays narrow (512px). A modal that carries a
  **scorecard** takes 1024px — at 512px the audit grid, metrics strip and
  transcript could only be read sideways, through a letterbox, which is how the
  lead modal shipped in Phase 5 and was rejected on sight. Two structural rules
  come with it, and both are behaviour, not decoration:
  - **The panel does not scroll; a region inside it does.** The close control is
    positioned against the panel, so if the panel is the scrolling box the close
    control scrolls away — and reading a call's score at the bottom of a lead
    leaves no way out but scrolling back to the top. Wrong, and fixed.
  - **The content column is `1fr`, never `auto`.** An auto-sized column takes the
    width of its widest child, so a single long URL or a wide grid makes the
    whole modal scroll horizontally instead of the content wrapping inside it.

### 4.4 The four states — acceptance rule
Every surface ships all four states or it does not ship:
- **Empty** — an invitation to act, in interface voice (`No calls yet. Record
  your first call to see it scored here.`). Never a blank void.
- **Loading** — skeleton in `--surface-2`, no spinners-as-personality.
- **Error** — states what happened and what to do. Never apologises, never vague,
  never a silent revert. Failed optimistic updates roll back visibly + toast.
- **Happy** — the spec'd layout.

~~The four-states matrix in STATUS.md is the acceptance checklist per phase.~~
**The four-states matrix in §13 is the acceptance checklist per phase.** *Moved
2026-08-02 during Phase 8: the matrix was in the OLD repo's STATUS.md, which
Phase 9 archives, so the checklist this migration is graded against would have
been switched off with the thing it grades. §13 is that matrix rewritten for what
this app renders; the old one stays where it is as the record of what was
translated from.*

### 4.5 Dark skin — added 2026-08-02, Phase 8b

Same token names, different values, behind a `.dark` class on `<html>`. Light is
the default; dark is opt-in from the nav toggle and remembered in
`localStorage("theme")`. An inline script — first child of `<body>`, so it runs
before anything paints — re-applies the stored choice, which is what prevents a
white flash on every load of a dark-mode tab. The app never reads
`prefers-color-scheme`; §3's second amendment records why.

| Token | Dark hex | Note |
|---|---|---|
| `--bg` | `#0B1220` | Near-black navy — same family as light's `--text`, not grey |
| `--surface` | `#101A2E` | Cards, panels, modals. Also the `theme-color` meta in dark. |
| `--surface-2` | `#18233A` | Insets, table headers, skeletons |
| `--border` | `#263248` | Still 1px, no exceptions |
| `--text` | `#E7ECF5` | |
| `--text-2` | `#AEBACE` | |
| `--text-3` | `#7E8CA6` | |
| `--accent` | `#22D3EE` | Brighter cyan — `#0891B2` silts into a dark ground. Same ≤5% cap, same interaction-only rule. |
| `--pass` | `#22C55E` | One step brighter than light's, for contrast on dark surfaces |
| `--warn` | `#F59E0B` | 〃 |
| `--fail` | `#F87171` | Two steps. Red is the darkest of the three hues at equal nominal lightness, so it needs the extra lift — see the measurements below. |

**These values were measured, not eyeballed** (WCAG relative luminance; the
script is throwaway but the numbers are in the commit message). The score badge
is the app's core output and its treatment is a 10% tint of the semantic colour
carrying solid semantic text, so that pairing is the one that had to clear the
bar:

| Badge tint, text on 10%-over-`--surface` | Light | Dark |
|---|---|---|
| pass | 2.95 | **6.49** |
| warn | 2.86 | **6.92** |
| fail | 4.14 | **5.52** (at `#EF4444` it was only 4.25) |

Five things change that are not §4.1 tokens, each recorded so a future session
does not "fix" one:

- **Solid semantic backgrounds take NAVY text on the dark skin.** One rule,
  applied twice: `--primary-foreground` and `--destructive-foreground` both flip
  to `#0A1128`. White on the brighter cyan is **1.81:1** and white on the
  brighter red is **2.77:1** — both unreadable; navy is **10.34:1** and
  **6.76:1**. This is why `#0A1128` appears in a dark palette at all.
- **`--destructive-foreground` is a new token.** The destructive button
  hardcoded `text-white`, which is correct on light (4.83:1) and fails on dark.
  A hardcoded colour cannot have two skins, so it became a token — the same
  reason §4.1 bans raw hex in components.
- **The scrim became a token.** Modal overlays were `--text` at 20%, which in
  dark mode is a WHITE fog over a dark page. `--scrim` now exists in its own
  right (`rgba(10,17,40,0.2)` light / `rgba(0,0,0,0.5)` dark) and the overlays
  use `bg-scrim`. Dimming means darker in both skins.
- **The one shadow gets a dark value** — same geometry, `rgba(0,0,0,0.5)`. A 5%
  navy shadow is invisible on `#0B1220`. Still exactly one shadow.
- **`color-scheme: dark`** on `.dark`, so UA widgets (scrollbars, native form
  controls) follow the skin.

Chrome separation is at parity with light or slightly better — `--surface`
against `--bg` is 1.08 dark vs 1.05 light, and `--border` on `--surface` is 1.35
dark vs 1.23 light. Cards read as raised and borders stay visible without
becoming lines that shout.

**A finding this phase surfaced and deliberately did NOT fix.** Sweeping every
rendered text node on `/styleguide` in Chrome against its composited background:
**light fails on 108 of them, dark on none.** The light failures are almost
entirely the score badges — `tint-warn` at 2.41:1 and `tint-pass` at 2.50:1 on
the table's `--surface-2` rows — plus the primary button's white-on-cyan at
3.68:1. That is pre-existing, shipped since Phase 0, and fixing it means
reopening §4.1's palette, which is a different decision from the one that was
asked for. It is logged in §12. The dark skin is not permitted to inherit the
problem, which is why its numbers above clear the bar; but this phase does not
quietly restyle the light app while adding a dark one. **Light is unchanged by
this phase** — `--scrim` in light is `rgba(10,17,40,0.2)`, the exact value
`bg-foreground/20` already computed to, and the `lg` button's fix moved it from
inheriting `--text` to the navy it was always meant to have.

Score badge mapping, the 10% tint treatment, the type ramp, radii and spacing
are untouched — they are skin-independent. `/styleguide` prints BOTH hexes per
token, and the toggle is the acceptance test: flip it and every swatch must
match its dark column, or the file has drifted from this table.

### 4.6 The Run Sheet system — added 2026-12-04, built in Phase 10

**The target state, not current law.** It takes effect when Phase 10 ships, and
§4.1–§4.5 govern until then (see the amendment at the top of §4). Approved on a
rendered preview, kept outside the repo at
`~/.gstack/projects/SrimanArjunaPersadh-cold-call-coach-next/designs/design-system-20261204/preview.html`.

**Home screen.** `/` becomes the **Run Sheet**: a numbered call queue on the
left and the selected lead's brief on the right. Row 01 prints as a solid band
(`--band-bg`), the strongest element on screen, and costs nothing from the cyan
budget. **Ranking is computed in JavaScript, never by the model (§6).** Without
the lead engine, the queue ranks on data the app already has: by stage, then
never-called, then days since last touch. That is §8's stale-leads hygiene rule
turned into an order. The dashboard's surviving numbers collapse into a
one-line **ledger** across the top, and **the stale-leads counts §3 KEEPs live
there**, not cut.

**Shell.** A dimmed 184px sidebar (Run sheet · Leads · Board · Coach, with
letter shortcuts) plus `⌘K`. The phone gets a bottom tab bar with Record in the
centre. The Kanban board (§7) stays a full view; it is no longer the home
screen.

**Type — replaces §4.2's single family.** Each face has one job, and all four
are self-hosted via `next/font`:

| Role | Face |
|---|---|
| UI, labels, buttons | IBM Plex Sans 400–600 |
| Every number: phones, scores, rands, times, row numbers | IBM Plex Mono, tabular |
| Prose: why-call text, evidence quotes, coaching notes | Source Serif 4 |
| Lead and company names, page titles only | Archivo ExtraCondensed 800, uppercase |

Archivo Condensed never sets a sentence. Inputs stay ≥16px, the iOS zoom floor
§12 records.

**Palette — same token names; light values change only where measured.** The
neutrals become tints of the navy ink instead of slate. WCAG ratios below were
computed on 2026-12-04:

| Token | Was | Now (light) | Measured |
|---|---|---|---|
| `--text-2` | `#3E4C66` | `#4F5464` | 7.54:1 on surface |
| `--text-3` | `#64748B` | `#676B7A` | 5.30 surface · 5.03 bg · 4.76 surface-2 |
| `--border` | `#E2E8F0` | `#DDDEE1` | — |
| `--accent` | `#0891B2` | `#0E7490` | white text **5.36:1** (was 3.68) |
| `--pass` | `#16A34A` | `#15803D` | 5.02 surface · 4.50 surface-2 |
| `--warn` | `#D97706` | `#B45309` | 5.02 surface · 4.51 surface-2 |
| `--fail` | `#DC2626` | `#B91C1C` | 6.47 surface · 5.81 surface-2 |
| `--band-bg` / `--band-fg` | new | `#0A1128` / `#FFFFFF` | band text 10.25:1 |

**Dark skin.** §4.5's dark values are unchanged; they already clear the bar
(text-3 5.12, pass 7.62, warn 8.09, fail 6.28, navy on accent 10.34). Dark adds
`--band-bg` `#E7ECF5` / `--band-fg` `#0B1220`, so the band inverts with the
skin.

**Score badges become stamps.** A 1px border in semantic ink, with **no tinted
fill**. This retires §4.1's 10% tint, which is what §12's light-skin contrast
failures were made of.

**Temperature uses weight, never colour.** Hot is a solid ink chip, Warm an
outlined chip, Nurture plain muted text. Green, amber and red stay pass, warn
and fail, and nothing else (§1.5).

**Scorecards become receipts.** This changes §5.2's layout only; §5.1's data is
untouched. Each line reads: criterion, dotted leader, score, stamp. The quoted
evidence sits underneath in serif, the fix in mono, and a ruled total closes
it. The same layout will render the lead engine's ICP receipt if that is ever
admitted (model verdicts, code points), which makes §6's contract visible on
screen.

**Geometry — replaces §4.3's spacing and radius lines.**
- **Spacing:** a 4px grid. 12 and 20 are now permitted.
- **Rows:** tables 40px; queue rows ≥56px, on two lines (name, then reason).
- **Radius:** 2px everywhere.
- **Unchanged:** the one-shadow rule, 1px borders, §4.3's modal rules, the 2px
  focus ring, and touch targets ≥44px.

**Motion.** One animation only: a logged call strikes its queue row through in
180ms, then the row folds away. Everything else is an instant state change.

**Unchanged:**
- Token names.
- Cyan ≤5% of any viewport and interaction-only: the Call button, focus ring,
  active-nav tick and selected-row edge.
- The four states (§4.4).
- Light as default, dark opt-in, `prefers-color-scheme` never read.
- The anti-reference: logs and insets are quiet `--surface-2`, never a black
  glowing terminal.

**Superseded when Phase 10 ships:**
- §4.1's slate neutral and accent hexes, and its 10% tint badge rule.
- §4.2's Plus Jakarta Sans and type ramp.
- §4.3's "8 / 16 / 32 / 64 only" spacing and its 8px/6px radii.
- §5.2's grid layout (the receipt replaces it).
- §8's tile layout (the ledger replaces it).

---

## 5. SCORECARD SPEC

### 5.1 The frozen brain
The six Hormozi-derived dimensions, the Claude Haiku forced-tool-use JSON schema,
the scoring prompt, and every field it returns (per-dimension score /5 + evidence
quote + fix, overall score, top_fix) are **FROZEN. Copy them verbatim from the
old app. Zero changes — not "improvements," not renames, not reorderings.**
A scoring-logic change is its own future planning pass with its own test calls.

### 5.2 The new layout (this is the REFINE)
Adopt Kindo's audit-table structure — readable by someone who has never seen the
tool:

```
┌─ Call header ────────────────────────────────────────────────┐
│  [overall badge 44px]   date · duration · linked lead        │
│  TOP FIX: {top_fix}                        ← the hero line   │
├─ Metrics strip ──────────────────────────────────────────────┤
│  Talk share        Longest monologue        Fillers          │
│  58% of spoken time      42s                  14             │
│  (disclosed-estimates note, 12px, --text-3)                  │
├─ Review audit ───────────────────────────────────────────────┤
│  STATUS   CRITERION            SCORE    EVIDENCE · FIX       │
│  [3/5]    Dimension name       3/5      "verbatim quote…"    │
│                                         Fix: {fix text}      │
│  … × 6 dimensions                                            │
├─ Transcript (collapsed by default) ──────────────────────────┤
│  Diarised turns, rep-relative labels, speaker-swap control   │
└──────────────────────────────────────────────────────────────┘
```

Rules: evidence is a verbatim quote in `--text-2`; the fix is the emphasised
line (the actionable thing); dimension rows are a strict grid — badge column,
name column, evidence/fix column; identical component renders in the Coach
panel and in lead call history (single source, no forked markup).

### 5.3 Deferred, named, out of scope: required-miss semantics
Kindo's strongest structural idea — binary criteria with pass/miss status and
`Required` flags, surfacing `Required misses: 1`. **Explicitly deferred.**
One-line placeholder spec for the future pass: *extend the tool-use schema with
an optional array of hard pass/fail criteria (e.g. "confirmed prospect's web
presence before claiming they lack one"), each flagged required or optional,
rendered as a status column above the scored dimensions.* Touches the frozen
brain → needs its own planning pass + its own test call. Not a rider on this
migration.

---

## 6. DETERMINISTIC ENGINE CONTRACT

**The model never does arithmetic. JavaScript computes; the model transcribes
(Deepgram) and judges (Haiku scoring). Any figure displayed as a number was
computed in code.**

Port `computeMetrics` as a pure, typed, dependency-free function:

```
computeMetrics(turns: DiarisedTurn[], repSpeaker: number): {
  talkSharePct: number      // rep turn-duration ÷ Σ all turn-durations.
                            // Share of SPOKEN time, not wall clock — the label
                            // must say "of spoken time".
  longestMonologueS: number // longest merged rep span; gaps <1.5s merge.
  fillerCount: number       // regex estimate incl. so|like|right — disclosed
                            // in UI as estimate. Tightening deferred (§12).
}
```

- **First unit tests in this codebase land here** (Vitest): known-turns fixtures
  covering gap-merge boundaries (1.4s merges / 1.6s doesn't), swap symmetry
  (metrics for speaker A + B are consistent), single-speaker degenerate case,
  empty turns.
- Speaker swap recomputes all three from reassigned turns and persists
  (debounced PATCH) — never a display relabel.
- Scoring returns judgments and quotes only. If any prompt change would make the
  model return a computed number, that change is forbidden.

### 6.1 The second contract: lead verdicts (added 2026-12-04, built in 11a)

The same rule, applied to leads (§3's fifth amendment).

**Model output: verdicts only.** For each ICP criterion the model returns one of
`pass`, `fail` or `unknown`, plus a verbatim quote and the id of the numbered
source snippet it came from. The schema has no score, points or weight field,
and the model never sees the weights.

**Code does everything else, in this order:**
1. **Quote check.** Every quote is checked against its stored source; a quote
   that isn't found downgrades the verdict to `unknown`.
2. **Unknowns.** An `unknown` scores 0 and is never treated as `fail`.
3. **Knock-outs.** A knock-out fires only on a `fail` backed by evidence.
4. **Scores.** Fit is the sum of the weights that passed. Code also computes
   coverage (the share of criteria known), the ceiling (fit if every unknown
   passed), trigger points with their decay, and the band.

**Fit and trigger stay separate.** A strong trigger never lifts a poor-fit lead
out of Nurture.

**Scores are never stored.** A pure function recomputes them from stored
verdicts, so re-weighting costs no model calls.

**Tests.**
- **Unit and property tests (Vitest)** cover bounds (0–100), monotonicity
  (another pass never lowers fit), order-independence, the decay curve, and
  each band boundary.
- **Model agreement** against a labelled golden set of 30–50 real leads is a
  script, not CI.

**Call shape.** `tool_choice: auto` with a strict schema. Forced `tool_choice`
was flagged by research as possibly rejected on newer Sonnet/Opus models.
**That is unverified, so check the current Anthropic docs in 11a.**
`/api/analyze` is not touched.

---

## 7. KANBAN SPEC

> **AMENDED 2026-07-29, during Phase 4, by the owner.** This section originally
> specified five live columns plus a collapsed count-chip rail for
> `not_interested`. The rail was built, reviewed on screen, and rejected: every
> CRM the owner actually uses — HubSpot, Pipedrive, GoHighLevel — shows its
> lost/dead stage as a permanent full column, and the rail was the one place
> this board asked its owner to learn a control their existing tools do not
> have. **All six stages are full columns.** The width that pays for the sixth
> came out of the same review and is now a rule of its own, below. The rail's
> implementation — a `terminal` flag, `partitionStages`, the collapsed drop
> zone, the remembered open/closed state — was **deleted, not disabled**, so
> nothing carries machinery for a mode that no longer exists. Superseded text is
> struck through. The idea is captured in §12 in case the stage list ever grows.

> **AMENDED AGAIN 2026-07-30, during Phase 5, by the owner.** The width rule
> below said the columns flex above **1280px** and hold 272px under it. That
> threshold was wrong in practice and the reason is worth writing down: a
> 1920×1080 laptop at Windows' default 150% display scaling reports about
> **1150 CSS px**, so the breakpoint never fired, the columns stayed at 272px,
> the row demanded ~1776px, and the owner had to run the browser at **65% zoom
> to see all six columns.** That is precisely the failure the terminal rail was
> invented to prevent — two stages effectively hidden — arriving through a
> media query instead of a container. **The threshold is now `lg` (1024px)**,
> which is the real floor for six readable columns, and the inter-column gap
> drops from 16px to 8px (both on §4.3's scale) to buy back 40px of it. Below
> 1024px the columns hold 256px and the row scrolls, which is the phone case
> edge autoscroll exists for. Lesson recorded, not just the fix: **CSS pixels
> are not hardware pixels, and a breakpoint chosen against a spec sheet will be
> wrong on the machine the tool is actually used on.**
>
> One label changed with it. At ~174px, `Call back requested` was the only column
> header that truncated, so it is now **`Call back`**; the other five fit. Shorter
> is also the better header — a kanban column names the state its cards are in,
> and "Call back" is that state. **Stage keys are untouched** (`callback`), so
> this is a display change only and no stored row is affected.

> **AMENDED A THIRD TIME 2026-07-30, during Phase 6, by the owner.** The stage
> headers are **pinned**, and the board is a **pane rather than a page**. The
> report: with a long column, moving a card at the bottom of it meant dragging
> that card all the way up to the top of the page just to read which stage was
> which — the labels had scrolled away, so the one thing a drag needs to know was
> the one thing not on screen. Three changes, and the first is the only one that
> is really a decision:
> - **The board owns its vertical scroll.** `/leads` no longer scrolls the
>   document; the board scrolls inside a viewport-height pane (`--board-h` =
>   `100dvh` − nav − `<main>`'s padding, in `globals.css` where those numbers
>   meet exactly once). This was not a preference: `overflow-x: auto` already
>   made the board a scroll container in **both** axes — CSS computes
>   `overflow-y: visible` to `auto` when the other axis is not `visible` — so a
>   `sticky` header inside it could only ever pin against the board's own
>   scrollport. It had no height to scroll within, so nothing pinned. **A pinned
>   header is not available without this.** The app shell is deliberately NOT
>   touched: Coach and Dashboard are reading surfaces, still scroll the document,
>   and Phase 5's `router.push` scroll-to-top keeps working because of it.
> - **Edge autoscroll gained the vertical axis**, which is the cost of the pane,
>   not a new feature. The drag could never scroll the document, so a slot below
>   the fold was already unreachable; now that the board scrolls, the drag has to
>   be able to scroll it — and the pane's fold is closer than the page's was.
> - **The drop target is the whole column, header included.** It was the card area
>   only, so a card dropped on a pinned header — the largest and now the only
>   always-visible part of a column — landed nowhere and silently kept the
>   previous target. Dropping on a header resolves to index 0 with no special
>   case, because the pointer is above every card's midpoint, and "top of that
>   stage" is the right meaning anyway.
>
> **The first cut of this shipped two bugs, both caught on screen by the owner
> within minutes, and the lesson is worth more than the fix.** Five columns ended
> halfway down the board and, one screen further down, the headers, the borders
> and every empty column vanished, leaving loose cards on the page background.
> Cause: `align-items: stretch` sizes items to the **flex line**, and in a
> fixed-height scroller the line is the scrollport — one screen. So each column's
> box was one screen tall while the longest column's cards overflowed it, and a
> sticky header is constrained to its **containing block**, so once you scrolled
> past that box the header had nothing left to pin inside. The scroller and the
> flex row are now two elements: the row is `min-h-full`, so its height is
> `max(one screen, tallest column)` and the columns stretch to the ROW. Second
> bug, same session: the nav is `4rem` **plus a 1px border**, so the pane was 1px
> too tall, the document grew a scrollbar it should never have had, and scrolling
> that 1px took the pinned headers off screen with it. `--nav-h` now sits on the
> `<header>` so the border is inside the number. **The lesson, and it rhymes with
> the second amendment's: a pane layout is only as correct as the box you measured
> against. `stretch` measures the scrollport, `sticky` measures its containing
> block, and a border you forgot measures itself.**
>
> Not on `/styleguide`, and that is not an omission: the header's rendering is
> byte-identical (same `bg-muted`, same border, same eyebrow). What changed is
> scroll behaviour, which a short static gallery cannot show and which §4 does not
> govern.

- **Six columns**, one per stage, in this order: `new · no_answer · callback ·
  interested · booked · not_interested`. ~~Five live columns at full width; the
  terminal stage collapses to a count-chip rail — `Not interested (12)` —
  expanding on tap to a simple list, not a full column.~~ Data model untouched
  either way: same stage values, same rows, and `/api/leads` is unaware of how
  the board lays them out.
- **Board width — the kanban does NOT take the app shell's measure.** It is a
  datagrid and spans the full viewport; Coach and Dashboard keep the 1152px cap
  because they are reading surfaces and prose wants a measure. This is not
  cosmetic: six columns need more width than the shell has, so a capped
  container silently hid two of them, which is exactly what the rail had been
  invented to avoid. ~~Above 1280px the columns flex to fill the viewport; below
  it they hold 272px and the row scrolls horizontally — which is what edge
  autoscroll is for.~~ **Above 1024px (`lg`) the columns flex to fill the
  viewport, at an 8px gap; below it they hold 256px and the row scrolls
  horizontally — which is what edge autoscroll is for.** Corrected 2026-07-30,
  see the second amendment note above. **The board is also a fixed-height pane
  that owns its own vertical scroll, and the stage headers pin to its top** —
  third amendment, same date.
- Drag-drop: optimistic move, edge autoscroll on mobile **in both axes** (§7's
  third amendment), failed persist rolls
  back position AND stage visibly + error toast (behaviour identical to old
  app's verified offline handling). **Pointer events, never HTML5 drag-and-drop**
  — native DnD failed on link-bearing cards, could not autoscroll the
  overflowing board, and never fires on touch.
- Card face: business name, phone, maps rating, website link
  (`stopPropagation` behaviour preserved). Nothing else. The maps rating is the
  **number** (tabular-nums, one decimal, no chip when null), where the old card
  carried a Maps *link*. The old card's "No website" flag, industry chip, notes
  flag and Call button are all cut; the Call button is Phase 5, not hidden.
- Empty column state: `Drop leads here`.
- Deferred (§12): stale-indicator on cards + never-called sort/filter.

---

## 8. DASHBOARD-FOR-ONE SPEC

The screen answers exactly three questions for one person. Three groups, top to
bottom. Nothing else.

**1 — Am I doing the work?**
`Calls this week: 4 / 25` — hero stat vs target. Target is a **hardcoded
constant** (`WEEKLY_CALL_TARGET = 25`) in the codebase, changeable only by
commit. No settings UI. Subtle progress bar beneath (bar `--text-3`-tinted;
`--pass` at ≥100%; **not** cyan — progress is state, not interaction). No
week-over-week comparison exists.

**2 — Am I getting better?**
- **Hero: most recent scored call** — its overall badge + its `top_fix`, tap →
  full scorecard. The single most actionable datum for a solo practitioner.
- **Secondary: weakest dimension across all scored calls** — lowest mean
  dimension as a labelled bar: `Discovery is your floor — drill it.` (computed
  in JS, per §6).
- **Trend: gated per §0** — under 5 scored calls, the unlock message; at ≥5, a
  minimal line (navy stroke, no gradient fill, no dots-per-point decoration).
  *"Navy" here means `--text`, not the literal hex.* The line is
  `stroke-foreground`, so on §4.5's dark skin it inverts to frost (measured at
  14.65:1) instead of disappearing into the ground. A future session must not
  "correct" it to a hardcoded navy — that would make the trend invisible in dark
  and put a raw hex in a component, which §4.1 bans.
- No average overall score anywhere.

**3 — Who do I call next?**
Hygiene tile: `5 leads never called · 6 quiet for 7+ days`, each count tapping
through to the kanban filtered accordingly. This is the call queue. (Kanban-side
integration deferred, §12.)

---

## 9. API TRANSLATION CONTRACT

Each existing serverless function becomes a Next.js Route Handler.
**Semantics are behaviour-identical; only module syntax changes.**

| Route | Methods | Preserved semantics |
|---|---|---|
| `/api/calls` | GET, PATCH, DELETE | GET by `lead_id` includes `metrics` in select. PATCH persists analysis + metrics + rep_speaker (save-analysis stays folded in — no separate route). DELETE: `?id=` → fetch scoped `id AND user_id='solo'` → Storage object first (skip `pending/`, 404 = success, other Storage error = 500 with row intact = retryable) → then row → `{deleted, storage: 'deleted'|'skipped'|'missing'}`. |
| `/api/create-upload` | POST | Row creation + signed direct-PUT to private Storage. |
| `/api/analyze` | POST | Deepgram Nova-3 diarised → Claude Haiku forced-tool-use vs frozen schema. Returns turns + scores; **client** computes metrics. |
| `/api/leads` | GET, POST, PATCH, DELETE | CRUD, stage moves. Server clamps preserved. |
| `/api/scrape` | POST | Apify Maps: 25-result server clamp, phone-first dedup, minReviews default 5. |
| `/api/icp` | GET, PUT | *New in 11a (§3's fifth amendment).* The versioned ICP config. PUT writes a new version and never edits an old one, so every stored verdict still names the config it was judged against. |
| `/api/runs` | GET, POST | *New in 11b.* POST starts a run; POST `?id=&step` advances it by a bounded batch inside the function time limit; GET returns status, counters and the log. Resumable: a closed tab pauses a run and never corrupts it. Every paid step writes `cost_events` and refuses once the month's recorded spend reaches `MONTHLY_SPEND_CAP_ZAR`. Enrich and judge are steps of a run, not routes of their own. A queue service was considered and rejected for one user at this volume. |

*Amended 2026-12-04: five rows became seven, deliberately (§3's fifth
amendment). Phase 8c's "§9 still has five" was true when it was written.*

**Universal handler rules:** `requireSecret` is line one, fail-closed (503),
every route. `user_id='solo'` clamp on every query. ~~No email fields.~~ **No
email sending** (amended 2026-12-04: emails may be stored, never sent). No stack
traces or storage paths in error bodies. Service-role client exists server-side
only; zero frontend lines carry any token.

---

## 10. HOW THE OWNER WORKS — BAKE INTO EVERY SESSION

- One phase per branch. Fresh Claude Code session per phase. Plan approved in
  Claude.ai before build.
- Gates: `/office-hours` to plan · `/review` before every commit · manual git
  only · never `/ship`.
- Code-delivery standard, every change: (a) the change, (b) exact test/verify
  steps, (c) exact git commands (`git add .` / `git commit -m "…"` / `git push`).
- Pre-merge checklist: `requireSecret` line one ✓ · no email sending ✓ ·
  server-side clamps ✓ · zero frontend token lines ✓ · four states present ✓ ·
  cyan ≤5% ✓.
- Live Server / `vercel dev` + real-phone verification is the OWNER'S job.
  Claude Code cannot reach the local server and must always state exactly what
  to verify.
- Dropdown/menu items: `onmousedown` + `preventDefault` semantics (or shadcn
  primitives that handle blur-before-click correctly). Touch targets ≥44px.

### 10.1 The git loop — the exact commands, every time

*Added 2026-07-30 at the owner's request, so this stops being re-derived every
session. Claude Code: these are the commands to hand over; do not invent
variations, and do not chain them with `&&`.*

**The shell is PowerShell 5.1.** It has no `&&` — `A && B` is a parser error, not
a chain. Every block below is one command per line for that reason. Paste the
whole block; PowerShell runs the lines in order. (`git` itself is identical on
Windows; only the chaining differs.)

**Repo facts:** remote is `origin`
(`github.com/SrimanArjunaPersadh/cold-call-coach-next`), `main` tracks
`origin/main`, `gh` is installed and authenticated.

**① Start a phase** — one phase, one branch (§10). Uncommitted work follows you
onto the new branch, so this is also the recovery when you started on `main` by
mistake.

```
git checkout main
git pull --ff-only
git checkout -b phase-N-shortname
```

**② Commit** — after the gates pass and after `/review`. Never before.

```
npm test
npx tsc --noEmit
npm run lint
npm run build
git add .
git commit -m "Phase N: what it does"
git push -u origin phase-N-shortname
```

`-u` only on the first push of a branch; plain `git push` after that.

**③ Land it on `main`** — the default is a fast-forward, which is how Phase 5
landed.

```
git checkout main
git pull --ff-only
git merge --ff-only phase-N-shortname
git push
git branch -d phase-N-shortname
git push origin --delete phase-N-shortname
```

`--ff-only` on both is deliberate: it **fails loudly** rather than silently
inventing a merge commit. If `git merge --ff-only` refuses, `main` has moved since
the branch started. Rebase the branch onto it and land again:

```
git checkout phase-N-shortname
git fetch origin
git rebase origin/main
git push --force-with-lease
git checkout main
git merge --ff-only phase-N-shortname
git push
```

`--force-with-lease`, never plain `--force`: it refuses if the remote moved under
you instead of overwriting whatever is there.

**③b Land it as a PR instead** — when the diff is worth reading on GitHub, which
is how Phase 4 landed (PR #4). Same ① and ②, then:

```
gh pr create --fill
gh pr view --web
gh pr merge --merge --delete-branch
git checkout main
git pull --ff-only
```

This one DOES create a merge commit; that is the trade for the reviewable diff.

**③c Land it as a SQUASH instead** — one commit on `main` per phase, with the
reviewable diff on GitHub. This is how Phase 8 landed (`bbde089`, PR #5). *Added
2026-08-02, after Phase 8, because this variant breaks the housekeeping command
below and nothing said so.*

```
gh pr create --fill
gh pr view --web
gh pr merge --squash --delete-branch
git checkout main
git pull --ff-only
```

**The catch, and it is the whole reason this variant is written down.** A squash
writes a NEW commit containing your branch's changes; your branch's own commit is
not an ancestor of it. Git therefore does not know the branch was merged, and
`git branch -d` **refuses** — the exact check the housekeeping note calls "the
check you want" reports a false alarm here, on a branch that is fully landed.

Do NOT reach straight for `-D`. Prove the content landed first, then override:

```
git checkout main
git pull --ff-only
git diff main phase-N-shortname --stat
git branch -D phase-N-shortname
git push origin --delete phase-N-shortname
```

**The `git diff` line must print nothing.** Empty means every byte of the branch
is already on `main` and there is nothing to lose. `-D` deletes unmerged work
without asking, so that empty diff is doing the job `-d` normally does for you.
If it prints anything at all, STOP — something did not land, and deleting the
branch destroys the only copy.

Also note `--delete-branch` above only removes the REMOTE branch. The local one
survives on this machine either way, which is how `phase-1-api` and
`phase-2-metrics` outlived their merges.

**④ Start of any session, or after landing anything** — get level before you
touch code:

```
git checkout main
git pull --ff-only
git status
```

**⑤ Record the phase in §11.** A phase is not done when it merges, it is done when
§11 says what actually got verified. State plainly which phone gates ran and which
did not — three phases already carry unrun gates because that note was honest.

```
git add MIGRATION-MASTER-PLAN.md
git commit -m "docs: record Phase N merged, gates run/unrun"
git push
```

**Housekeeping.** As of 2026-08-03 this machine is clean — `git branch -vv`
prints `main` alone, so the `phase-1-api` and `phase-2-metrics` strays this
paragraph was written about have since been deleted. The rule stays, because the
strays come back: `--delete-branch` in ③b/③c removes only the REMOTE branch, and
the local one survives every landing. Delete a merged local branch with
`git branch -d <name>` —
lowercase `-d` refuses if it is not merged, which is the check you want. **That
check only works after ③ or ③b.** After a squash (③c) it refuses on branches that
ARE merged, and the diff-then-`-D` sequence in ③c is the replacement. Know which
way the phase landed before you delete its branch.

---

## 11. PHASED BUILD CHECKLIST

One phase = one branch = one fresh session = independently verifiable. Old app
stays live throughout. Do not start a phase until the previous one is merged.

- [x] **Phase 0 — New repo, scaffold & tokens.** Create a new GitHub repo
      (e.g. `cold-call-coach-next`) and a new Vercel project pointed at it —
      the old repo and its `main` are untouched. Same Supabase project, same
      env vars re-added in the new Vercel project. `create-next-app` (TS
      strict) + Tailwind + shadcn/ui. Encode §4 completely: theme tokens, Plus Jakarta Sans via
      `next/font`, type ramp, radius, the one shadow. Build a `/styleguide`
      route rendering every token, type role, badge colour, and button state —
      the visual acceptance test for the whole system. App shell: top nav
      (Coach · Leads · Dashboard — horizontal, left-to-right). Env vars into
      Vercel. **Verify:** styleguide matches §4 on laptop + phone; cyan audit
      passes.
      *Ticked 2026-08-03, on Phase 8b's gate rather than its own.* This phase
      predates the ticking convention Phase 6 set, so the box was never marked
      either way. **8b's gate is a strict superset of this one**: it puts
      `/styleguide` on the owner's phone and requires every swatch to match its
      printed hex and the cyan audit to pass — in BOTH skins, where this asked
      for one. A separate re-run would be the same screen, twice, with fewer
      checks.
      **One thing this box does NOT cover, so it is not mistaken for covered:**
      §12's light-skin contrast row. The light palette's badge tints measure
      2.86–4.14:1 and its primary button 3.68:1, under WCAG AA. That is a §4.1
      question, not a cyan-audit one — the cyan audit asks how MUCH cyan there
      is, not whether the colours are legible against their backgrounds. It stays
      deferred with its own trigger.
- [x] **Phase 1 — API translation.** All Route Handlers per §9 against the SAME
      Supabase project. **Verify:** curl each route with/without `x-app-secret`
      (fail-closed), diff GET responses against the old app's byte-for-byte on
      the real data.
      **Gate run 2026-08-03 against the live deployment**
      (`cold-call-coach-next.vercel.app`), nine curls, all nine as expected:
      `/api/leads` and `/api/calls` return **401 with no header, 401 with a wrong
      key, 200 with the real one**; `/api/create-upload`, `/api/analyze` and
      `/api/scrape` return **401 to an unauthenticated POST**, dying at the gate
      rather than parsing a body first; and **`PUT /api/leads` with no header
      returns 401, not 405** — the unsupported-method tail refuses for lack of a
      key before admitting which methods exist. Confirms in production what the
      code review below could only assert about the source: the deployed
      `APP_SECRET` is set and matches, so the app is neither open nor dead.
      **Of the three unmarked early phases, this was the one that had genuinely
      never run.** Phases 0 and 2 were merely unmarked.
      **There are no route tests at all** — all 13 Vitest files live in `lib/`,
      none in `app/api/`, so nothing anywhere exercises a handler end to end.
      What IS verified, statically, by reading every handler on this branch:
      `requireSecret(req)` is the first statement of all sixteen exported
      handlers across the five routes, **including every `405 + Allow` tail** —
      so an unauthenticated OPTIONS or PUT cannot learn which methods a route
      supports. `lib/api/auth.ts` fails closed on a missing `APP_SECRET` (503,
      not "serve open"), compares with `timingSafeEqual` behind a length check,
      and logs neither the secret nor the provided value. That satisfies §10's
      pre-merge "requireSecret line one" — it does not satisfy this Verify line,
      which asks what the deployment actually returns.
      **The box is ticked on ONE of this line's two halves, deliberately.**
      - *The fail-closed curls* — **ran, above.** The security-critical half, and
        the only one reading the source cannot answer, since no amount of code
        review tells you which env vars Vercel actually holds.
      - *The byte-for-byte GET diff against the old app* — **retired unrun, and
        should not be restored.** It existed to catch field-shape drift before
        any UI depended on it. Since then Phases 3–7 have driven every one of
        these routes with real data through the real UI, and Phase 5's
        fresh-recording gate is strictly stronger than a diff: it proves a row
        written by the NEW stack reads back correctly, which comparing OLD rows
        never could. Recorded rather than deleted so a future session does not
        "restore" a verification step that was dropped on purpose.
      **The gap this phase leaves behind, named so Phase 9 can decide about it:
      there are no route tests.** All 13 Vitest files live in `lib/`, none in
      `app/api/` — nothing in the suite exercises a handler end to end. The curls
      above are a snapshot of one deployment on one day, not a fence like Phase
      2's golden fixture: nothing fails if a future edit moves `requireSecret`
      below a body parse. What holds the line today is §10's pre-merge checklist
      and the fact that `requireSecret(req)` is the first statement of all
      sixteen exported handlers across the five routes, every `405 + Allow` tail
      included, with `lib/api/auth.ts` failing closed on a missing `APP_SECRET`
      (503, never open), comparing with `timingSafeEqual` behind a length check,
      and logging neither value. That is a convention, held by review. It is not
      a test.
- [x] **Phase 2 — Metrics engine + first tests.** `computeMetrics` as pure typed
      function + Vitest suite per §6. **Verify:** tests green; function output
      for the surviving 69s call matches the old app's stored metrics exactly.
      *Merged as `8d4e9f2` via PR #2. **Ticked 2026-08-03 after confirming the
      gate is not just run but PERMANENT.***
      Both halves are machine-checked on every commit, which makes this the one
      phase whose gate cannot silently rot:
      - *Tests green* — 236 passing on `9ab02a8`, re-run 2026-08-03.
      - *The 69s call* — `src/lib/__fixtures__/golden-call.ts` holds row
        `6c9e53d4…938e4f` verbatim, with `GOLDEN_STORED_METRICS` being what the
        OLD app computed and persisted for that transcript. `metrics.test.ts`
        asserts `computeMetrics(GOLDEN_TRANSCRIPT, GOLDEN_REP_SPEAKER)` equals it
        exactly. The fixture's own header carries the rule that matters: **do not
        regenerate it from the new code** — the moment it is regenerated it stops
        being the old app's answer and starts being a mirror.
      This is the shape every other gate wishes it had, and worth naming for
      Phase 9: a phone gate proves the app worked once, on one device, on one
      day. This one proves it still works, on every commit, forever.
- [x] **Phase 3 — Coach loop.** Record → upload → analyze → scorecard (§5.2
      layout) → speaker swap → debounced persist. **Verify:** one real 30s+
      recording end-to-end on the phone; swap recomputes all three metrics and
      persists; four states (mic denied = error state).
      *Merged 2026-07-29 as PR #3 (`5d3bed1`). **Gate run on the owner's device
      2026-08-03** — reported working end-to-end, in the same sweep that cleared
      Phases 4, 5 and 8b.*
- [x] **Phase 4 — CRM kanban.** Six stage columns (§7 as amended), drag-drop +
      autoscroll, lead modal. **Verify:** phone drag with autoscroll;
      airplane-mode drag rolls back + toasts; empty column state.
      *Merged 2026-07-29 as PR #4 (`89e27ba`). The phone verification was not run
      before merge; it **ran 2026-08-03** and the board works.*
      **One finding, and it is a viewport fact rather than a bug.** A phone in
      portrait shows **one column and a sliver of the next**; landscape shows
      three. Six columns at §7's card width simply do not fit a phone, and no
      amount of drag polish changes that. Logged in §12 rather than fixed,
      because the owner works on a laptop and the honest fix is the collapsible
      column already sitting in that table — adding a second, narrower phone
      layout would be a second board to keep in sync for a screen this app is
      not primarily used on.
- [x] **Phase 5 — Linking & history.** Call↔lead linking UI, per-lead history
      (same scorecard component as Coach), metrics strip, call delete with
      AlertDialog. **Verify:** link → history renders identically to Coach
      panel; delete removes row + Storage object; retry-safety test (bad bucket
      env → 500, row survives).
      *Merged 2026-07-30 straight into `main` (`694ea86`), fast-forward, no PR.
      The verification was not run before merge; it **ran 2026-08-03** and the
      owner reported it working. The checklist it ran against put the trap below
      — a fresh recording compared against the lead history, not the 15 July row
      — as the step, which is the only version of this gate that proves
      anything.*
      **The trap in this phase's verification, recorded so it is not forgotten:**
      the only call with real stored metrics is the 15 July row, and it was
      written by the OLD app. Phase 5's history renders that row correctly even
      if the NEW persist path is broken — so "history looks right" proves
      nothing. The gate is a **fresh ~40s two-voice recording** whose metrics
      strip in the lead history matches what the Coach panel showed. Until that
      specific check runs, call↔lead linking is unproven, not verified.
      Static checks that DID pass on `694ea86`: 148 Vitest tests, `tsc`,
      `eslint`, `next build`. None of them touch a microphone, Supabase Storage,
      or a phone.
- [x] **Phase 6 — Scraper.** Apify flow + neutral zero-outcome toast.
      **Verify:** one real scrape; one all-filtered scrape shows amber toast.
      *Merged 2026-07-30 into `main` (`d8a739e`), fast-forward, no PR.*
      **The box is ticked because the gate actually ran** — the owner scraped for
      real and verified on a real phone, and reported it working. That is the
      convention from here: a ticked box means the phase's own Verify line
      happened on the owner's device. Phases 3, 4 and 5 stay unticked for exactly
      that reason and **this phase does not clear them** — their gates are still
      outstanding, and §8's four-states sweep is the last place to clear them
      before the Phase 9 cutover.
      *(Written 2026-07-30. Those three cleared on 2026-08-03, in a sweep that
      also took Phase 7 and 8b — see their entries. The paragraph stands as
      written because the convention it set is the point, and it held: the sweep
      happened because four boxes were sitting there unticked, saying so.)*
      **Three things landed with this phase that its Verify line never mentioned,
      because the owner asked for them mid-phase.** Recorded so the scope is
      honest rather than tidy:
      - **A loading panel** for the search, reusing the Coach recording indicator
        (live dot, the query being run, an elapsed clock). The greyed-out
        disabled form it replaced said "you can't", never "something is
        happening", and for 30–90 seconds of silence that reads as broken.
      - **A location suggestion list** — §3 amended, since that table is closed
        and the addition had to be recorded or a future session would strip it.
        Google Places was considered and logged in §12 instead.
      - **Pinned stage headers**, which is §7's third amendment and the largest
        of the three: the board became a fixed-height pane that owns its vertical
        scroll, edge autoscroll gained the vertical axis, and the whole column
        became the drop target. Its first cut shipped two layout bugs the owner
        caught on screen; both are recorded in §7 with their causes.
      The pinned-header change is the part worth one deliberate pass if it has
      not had one: **drop a card onto another column's pinned header** (it should
      land at the top of that stage), **hold a dragged card at the board's bottom
      edge** (it should autoscroll), and **scroll to the very bottom** (all six
      columns still bordered and headed, exactly one scrollbar on the page).
      Static checks that passed on `d8a739e`: 164 Vitest tests, `tsc`, `eslint`,
      `next build`.
- [x] **Phase 7 — Dashboard.** §8 exactly: 4/25 hero, last-call hero + weakest
      dimension, gated trend, hygiene tile with filtered kanban tap-throughs.
      **Verify:** with <5 scored calls the gate message renders; counts match
      SQL run by hand.
      *Merged 2026-07-31 into `main` (`f124d97`), fast-forward, no PR.*
      **Gate run in two halves, both on 2026-08-03.** The gate message first:
      with 3 scored calls the dashboard prints "Your floor unlocks at 5 scored
      calls · you have 3" and "Trend unlocks at 5 scored calls · you have 3" —
      `SCORED_GATE` holding BOTH the trend and the weakest dimension, which is
      §0's ruling as adjudicated this phase rather than two separate thresholds.
      Then the SQL: the owner ran the four queries by hand against Supabase and
      **reported the counts matching**. That is the half that could actually have
      been wrong — the gate message is one comparison, the hygiene counts are two
      different definitions joined across two tables.
      **The queries, kept because the next person to doubt a count should not
      have to re-derive them.** All four clamp to `user_id = 'solo'`
      (`DEFAULT_USER_ID`, `lib/api/supabase.ts`) and all four mirror a decision
      in `lib/dashboard.ts` rather than the plain-English tile copy:
      - *Calls this week* — `status is distinct from 'error'` (not `<> 'error'`,
        which is NULL for a NULL status and drops rows the app counts), and
        `created_at at time zone 'Africa/Johannesburg' >= date_trunc('week', now()
        at time zone 'Africa/Johannesburg')`. **The timezone conversion is the
        whole trick**: `startOfWeek` is local by construction, so in SAST the
        week starts 22:00 Sunday UTC and a naive UTC query disagrees with the
        screen for two hours every Sunday night.
      - *Scored calls* — `jsonb_typeof(rubric_scores->'dimensions') = 'array'`
        AND `jsonb_typeof(rubric_scores->'overall_score') = 'number'`, which is
        `scoredCalls`' two deviations from the old app's `isScored` written in
        SQL: a null overall is not a zero.
      - *Never called* — `not exists` against `calls`, **no status filter**.
      - *Quiet 7+ days* — `greatest(max(call.created_at), coalesce(l.updated_at,
        l.created_at)) <= now() - interval '7 days'`, also no status filter.
      **The asymmetry in those last two is real and inherited**: an errored call
      still marks a lead "called", while the weekly count excludes it. Do not
      make the SQL tidier than the app — a query that filters status on the
      hygiene counts will disagree with a correct dashboard.
      **The owner asked the right question at the same time, and the answer is
      already in the code: dragging a card DOES move the "quiet 7+ days" count,
      with no call involved.** `PATCH /api/leads` stamps `updated_at` on every
      write and a kanban drag is a write, so a stage move resets the lead's quiet
      clock. "Never called" is unaffected — it asks only whether a call row
      carries the lead's id. This is the old app's behaviour in the same two
      places and §3 KEEPs these counts as "behaviour identical", so it was not
      quietly changed; the reasoning and the argument for narrowing "activity" to
      content-only edits sit on `hygieneCounts` in `lib/dashboard.ts`. **It is
      also the one way to make the SQL check above disagree with a correct
      dashboard**: tidy the board between running the queries and loading the
      page and the quiet count legitimately drops. Re-run, do not debug.
      **One deliberate divergence from §8, and it is a decision rather than a
      gap.** §8 says the hygiene counts tap through to a filtered kanban. **They
      do not tap through**, because §12 defers the kanban-side filter: a link
      that lands on an unfiltered board reads as "show me those 5" and shows all
      of them, which is the silent wrong answer §4.4 exists to prevent. The
      tap-through arrives with the filter or not at all. The comment carrying
      this sits on `HygieneTile` in `dashboard-view.tsx` so a future session does
      not "finish" it by adding the link alone.
      **The last-call hero DOES tap through, and it reuses rather than adds.**
      No route returns one call with its transcript and metrics — `GET
      /api/calls` without `lead_id` is deliberately lean and there is no
      GET-by-call-id, and §9's table has exactly five routes. Phase 5 already
      renders the full scorecard inside the lead modal, so the tap navigates to
      that lead: a one-field `sessionStorage` handoff (`lib/open-lead.ts`), the
      same read-and-clear contract as Phase 5's `lib/pending-call.ts`, not a
      sixth route and not a `?lead=` URL that would outlive the lead and pull
      `useSearchParams` into the board.
      **Three things landed that the Verify line never mentioned.** Recorded so
      the scope is honest rather than tidy:
      - **A concurrency deadlock in `ensureSecret`, found in `/review` and
        fixed.** `<SecretModal />` keeps one resolver in one ref, so a second
        `prompt()` overwrote the first and its promise never settled. Nothing hit
        it until the dashboard issued two `apiFetch` calls in one
        `Promise.allSettled`: a cold tab opened straight on `/dashboard` would
        take the passphrase, resolve one request, and sit on loading skeletons
        for the lifetime of the tab with no way to retry. Concurrent callers now
        share one prompt, cleared on failure too so the 401 re-prompt still asks.
      - **The tap-through intent survives a failed load.** Taking the key and
        returning down the board's error path consumed it: tap the hero on a bad
        connection, hit Refresh, and the rows arrive with no modal and nothing on
        screen explaining why. It is held in a ref until a load actually lands.
      - **`Lead.created_at` / `updated_at` declared** in `lib/board.ts`. Both are
        `timestamptz not null` and `GET /api/leads` selects `*`, so both were
        always there; nothing before §8's "quiet for 7+ days" read them. Type-only
        — no route, no query, no board behaviour.
      **On `/styleguide` before shipping, per AGENTS.md**: the progress bar and
      the trend line are new treatments, so they went up as `DashboardDemo`
      (§8 · §0 · §4.1). Neither is cyan — progress is state, not interaction, so
      the fill is `--text-3` and turns `--pass` only at 100%; the
      weakest-dimension bar takes §4.1's existing badge mapping because a
      dimension mean is a /5 score, not a new colour.
      Static checks that passed on `f124d97`: 224 Vitest tests, `tsc`, `eslint`,
      `next build`.
- [ ] **Phase 8 — Four-states sweep & polish.** Audit every surface against
      §4.4; fix gaps; full phone pass.
      *Merged 2026-08-02 as PR #5 (`bbde089`), **squashed** — the landing that
      produced §10.1's ③c variant and its `git branch -d` catch. This entry was
      written 2026-08-03, a day late: the phase landed and the next one started
      without §11 recording it at all, which is the exact failure ⑤ exists to
      prevent and is worth seeing once.*
      **What it produced.** §13 — the four-states matrix, moved into this
      document because §4.4 had always pointed at a `STATUS.md` living in the OLD
      repo, the one Phase 9 archives. A migration cannot be graded against a
      checklist inside the deployment being switched off. Plus the three
      route-level states that did not exist before it (`app/error.tsx`,
      `app/global-error.tsx`, `app/not-found.tsx`) and two live-region fixes in
      `coach-panel`; all five are described in §13 rather than repeated here.
      **The finding worth carrying into Phase 9**, in §13's words: a four-states
      audit that only walks components will pass an app whose ROUTES have no
      states at all. Six phases of component work never surfaced it because every
      one of them was inside a component.
      **The box is unticked because "full phone pass" has not happened as one
      pass.** The 2026-08-03 sweep cleared Phases 3, 4, 5, 7 and 8b on the
      owner's device, which covers the happy paths of most §13 rows —
      but the sweep §4.4 actually asks for is the FAILURE column: airplane-mode
      on the board, a rejected passphrase, a bad URL, a validation error that
      keeps your typing. Those are what this phase built and they remain unwalked
      end-to-end. It ticks after that walk, which is also the natural rehearsal
      for Phase 9's one-complete-workflow gate.
- [x] **Phase 8b — Dark mode.** Owner-requested addition, 2026-08-02, on branch
      `phase-8b-dark-mode` (§1, §3 and §4 amended the same day; §4.5 is the
      spec). *Merged 2026-08-02 as PR #6 (`9ab02a8`). **Gate run on the owner's
      device 2026-08-03** — reported working, including the address-bar tint that
      is the only part of this phase a laptop cannot show you.* `.dark` token block in `globals.css`; nav toggle (sun/moon, ≥44px,
      ghost variant); no-flash inline script as `<body>`'s first child;
      `theme-color` meta follows the skin by reading `--surface` off the live
      styles, never a hex in a component; `--scrim` token replaces the
      `--text`-at-20% overlays in dialog, alert-dialog and the secret modal;
      `/styleguide` prints light + dark hex per token.
      **Two bugs this phase found rather than caused, both recorded because
      neither is in the Verify line.**
      - **The `theme-color` meta reset on every client-side navigation.** Next
        owns that tag through the `viewport` export and re-renders it per route,
        so the tint went back to light's white while the page stayed dark —
        invisible on a laptop, and on a phone the address bar flashing white on
        every screen change. `ThemeToggle` re-applies it on `usePathname()`
        change. Found in Chrome, not by reading: `/styleguide` → `/dashboard`
        put it back to `#ffffff` with `.dark` still on `<html>`.
      - **The Record button had no text colour, in either skin.** `cn` runs
        `tailwind-merge`, which reads §4.2's `text-body` as a text COLOUR; cva
        emits the size class after the variant, so `text-body` won and stripped
        `text-primary-foreground`. The button then inherited `--text` — navy on
        cyan in light, which is legible by luck, and **frost on cyan at 1.52:1
        in dark**, which is not. `size="lg"` has exactly one call site and it is
        Record, the app's primary action. The `lg` size no longer carries a type
        utility; it never rendered at 15px anyway, since the base `text-sm`
        outranked it. The systemic fix is in §12 — it would resize every input
        below iOS's 16px zoom threshold and needs a phone pass this phase did
        not have.
      **Verify:** on
      `/styleguide`, flip the toggle — every swatch matches its dark hex, the
      flattened modal demo dims rather than fogs, and the cyan audit passes in
      dark; reload — the choice holds with no white flash; phone — browser
      chrome tint follows the skin; airplane-mode-style storage check is not
      needed (blocked storage degrades to per-tab toggle, §13 note).
      Static checks re-run on `9ab02a8` 2026-08-03: **236 Vitest tests**, `tsc`,
      `eslint`. `next build` was NOT re-run — it rewrites `.next` and leaves the
      dev server 404ing real routes until the directory is deleted, which is a
      worse trade than an unverified build on a commit that already passed ② once.
- [ ] **Phase 8c — The lead list as a list: import, export, select.**
      Owner-requested addition, 2026-09-15, on branch `phase-8c-lead-io` (§0's
      ruling 2 reversed and §3 amended a third time the same day; §3's third
      amendment is the spec). **Built as ONE phase on one branch deliberately**:
      export-selected is a selection feature and a file feature at once, so
      splitting them would have landed an Export button whose "selected" mode
      did not exist yet.
      **What it produced.** Three pure libs with tests —
      `lib/delimited.ts` (a hand-written RFC 4180 reader/writer, no dependency),
      `lib/lead-io.ts` (the field list, the auto-mapper, the stage aliases, the
      export columns and the outcome copy) and `lib/lead-dedupe.ts` (Phase 6's
      rule, MOVED out of `api/scrape/route.ts` unchanged and tested for the
      first time). Plus `import-modal.tsx`, select mode in `leads-board.tsx` and
      `lead-card.tsx`, and the three new treatments on `/styleguide`.
      **Two server changes, and neither adds a route (§9 still has five).**
      `POST /api/leads`' bulk branch — translated in Phase 1, then unreachable
      for seven phases because §3 had cut its UI — now dedupes and reports
      `duplicates` apart from `skipped`, because those mean different things to
      the person reading the toast. `DELETE /api/leads` takes `?ids=` alongside
      `?id=`, capped at 500, each id refused unless it matches
      `^[A-Za-z0-9_-]{1,64}$` before it reaches a PostgREST `in.(…)` list. The
      single-id `{ ok: true }` response is untouched — `lead-modal.tsx` has read
      it since Phase 4.
      **One old behaviour was corrected rather than translated, and it is worth
      seeing.** The bulk branch answered a batch it could insert nothing from
      with `400 "No valid leads to import (each row needs a name)"`. With dedupe
      in front of it, the commonest way to reach that line is now a file whose
      every row is ALREADY on the board — a completely correct import — and a
      400 turns it into an error that is both wrong and alarming. It returns 200
      with the counts; the neutral-amber toast (`imported === 0` → `--warn`,
      exactly `scrapeOutcome`'s ruling) is what reports it.
      **Three decisions that will look like omissions later.**
      - **No Excel.** `.xlsx` is a ZIP of XML. The modal detects a workbook by
        its magic bytes — so a `.xlsx` renamed `.csv` is still caught — and says
        `File → Save As → CSV UTF-8`. §12 has the trigger.
      - **No garbage-file guard**, which §3 had listed as part of what was cut.
        The preview is the guard: it shows exactly what will land, and unlike a
        heuristic it cannot refuse a file that is fine.
      - **Bulk delete is not optimistic**, unlike a drag. A failed move rolls
        back to a slot that still exists; a failed delete has nothing to roll
        back TO. The board waits, the button says "Deleting…", and the rows leave
        only when the server says they are gone — and it removes exactly the ids
        the server names, not the ids the client asked about.
      **On `/styleguide` before shipping, per AGENTS.md**: select mode, the
      selection bar and the import preview table all went up (§7 · §4.4 · §3).
      The select-mode demo is LIVE rather than static, so the cyan audit is done
      on a real number of ticked boxes — a ticked box is the one cyan thing
      there, at ~0.8% of a laptop viewport, and the section's copy says why
      selection is interaction where a drop target is state.
      **Verify:** see the session's hand-over. Static checks passed locally:
      **328 Vitest tests** (236 → 328; 92 of them new), `tsc`, `eslint`,
      `next build` — five routes, unchanged. **The phone gate has NOT been run.**
      The box ticks after import, export, select-all-in-a-column and a bulk
      delete have each been walked on the owner's device, including the failure
      column: a workbook dropped on the modal, an import interrupted mid-file,
      and a bulk delete in airplane mode.
- [ ] **Phase 9 — Cutover.** Side-by-side week: same Supabase, both apps live.
      Then: point primary usage at the new app; old app archived (repo kept,
      deployment paused) only after one full week of real use with zero
      regressions. **Verify:** one complete real workflow — scrape → call →
      score → link → dashboard reflects it — done entirely in the new app.
- [ ] **Phase 10 — Run Sheet redesign.** Owner-requested 2026-12-04, with §3
      and §4 amended the same day; §4.6 is the spec. **Starts only after Phase 9
      has ticked.** No data-model change (§2).
      **Order:**
      1. `/styleguide` first: the tokens, the four faces, stamps, temperature
         chips, the band, a receipt, the ledger and queue rows, in light and
         dark, with the cyan audit in both skins.
      2. The shell and sidebar.
      3. The Run Sheet at `/`.
      4. A table view for leads (the board stays).
      5. The receipt scorecard.
      6. The phone tab bar and Record screen.
      7. §12's `tailwind-merge` type-scale fix lands here, because the ramp is
         rewritten anyway.
      **Settle before building** (raised with the draft, unanswered when this
      was written):
      - (a) ~~"Permission & framing" is already a frozen §5.1 dimension, so a
        permission-first opener should score well with no schema change.
        Confirm that reading.~~ **Closed 2026-12-04:** the owner ruled the
        compliance layer out (§3's fifth amendment). There is no
        permission-first opener, and the call script and §5.1 are unchanged.
      - (b) Four faces is more font weight than one family. Keep Source Serif 4,
        or set prose in Plex Sans?
      **Verify:**
      - A stranger opens `/` and names the next call and its reason within ten
        seconds.
      - A contrast sweep of `/styleguide` passes in both skins. The light skin
        failed on 108 text nodes; the target is zero.
      - Cyan stays ≤5% in both skins.
      - The phone pass walks the record flow end to end, including the four
        states' failure column.
- [ ] **Phase 11a — ICP + scorer over existing leads.** §3's fifth amendment,
      with §6.1 as the spec. Starts after Phase 10. New tables `icp_configs`,
      `verdicts` and `sources` (§2's lift); route `/api/icp`.
      **What it builds:**
      - An ICP config screen with a live "N of your leads would qualify" count,
        computed in JS from stored verdicts.
      - First-pass verdicts from Maps fields and the homepage only.
      - The ICP receipt, in §4.6's layout.
      - The Run Sheet ranking by fit, then band.

      **Verify:**
      - Re-weighting re-scores every lead with zero model calls.
      - A planted fabricated quote downgrades to `unknown`.
      - §6.1's property tests pass.
- [ ] **Phase 11b — Enrichment + signals.** The enrichment steps in §3's fifth
      amendment, behind `cost_events` and the monthly cap. Adds tables
      `contacts`, `signals`, `runs` and `cost_events`, and route `/api/runs`.
      **The first 50 leads are measurement, not production.** Record in this
      entry:
      - the Maps-to-finished-lead yield;
      - the share of sites that name a decision-maker;
      - the Facebook ad flag's accuracy on 20 hand-checked SA pages;
      - Haiku's agreement with the golden set.

      Then tune the weights. Every number the research assumed is checked here.
      **Verify:** a closed tab mid-run resumes cleanly, and LinkedIn is never
      fetched (search snippets only).
- [ ] **Phase 11c — Brief.** It replaces the Run Sheet's right panel: why call,
      opener, three questions, landmines, company and person, then the receipt.
      **Verify:** every sentence traces to a source chip or reads "Not found";
      nothing is invented.
- [ ] **Phase 11d — Pipeline monitor + cost.**
      - Stage counters and a quiet `--surface-2` log.
      - Spend by provider, cost per lead and per qualified lead, and a cost
        preview before each run.
      - The cap: a warning at 85% and refusal at 100%.

      **Verify:** with `MONTHLY_SPEND_CAP_ZAR=1`, the next paid step refuses
      with a plain-English error and charges nothing.

---

## 12. DEFERRED LOG — CAPTURED, NOT IN SCOPE

| Item | Trigger to revisit |
|---|---|
| Required-miss scorecard semantics (§5.3) | Own planning pass + own test call, post-migration |
| Filler regex tightening (`so\|like\|right` inflate) | Any scoring-quality pass |
| Kanban stale-indicators + never-called sort/filter | If the dashboard hygiene tile proves insufficient in use |
| Collapsible kanban columns (the §7 rail, reversed) | If the stage list ever grows past what a viewport fits. The pattern is real — Trello, Jira and Linear all collapse a column to a vertical strip — it was simply the wrong trade at six columns on a full-width board. Re-add as a per-column toggle the owner controls, remembered across visits, NOT hardcoded to one stage. |
| Google Places Autocomplete for the scraper's location field (§3 amendment, 2026-07-30) | If the calling ever leaves KwaZulu-Natal, or a hand-typed area wastes a real Apify run twice. Costs a `GOOGLE_PLACES_KEY`, a §9 route and per-keystroke billing; the hardcoded `SA_LOCATIONS` list is the standing answer until then. |
| **Kanban on a phone in portrait** (Phase 4's gate, 2026-08-03) | Six columns at §7's card width fit a laptop, not a phone: portrait shows one column and a sliver, landscape three. Horizontal scrolling to reach `won` is a lot of thumb. Deferred, not broken — the owner works on a laptop and the drag, autoscroll and drop targets all verified fine. **The fix is the collapsible column already in this table, not a second phone-only layout**; a parallel board is two boards to keep in sync forever, for the screen this app is used on least. Revisit if the phone ever becomes the primary surface for triage rather than for recording. **→ Eased 2026-12-04 by §4.6: the home screen becomes the Run Sheet queue, which is a single column on a phone, so the board is no longer what a phone opens to.** |
| ~~CSV import re-add~~ | ~~If a real lead list ever arrives from outside Google Maps (bought list, GHL export, collaborator's spreadsheet)~~ **FIRED 2026-09-15.** One did. §0 ruling 2 reversed, built as Phase 8c. |
| **Reading `.xlsx` directly** (Phase 8c's ruling, 2026-09-15) | If `File → Save As → CSV UTF-8` becomes a step the owner resents, or a file arrives that Excel cannot export cleanly (multi-sheet workbooks, merged cells). Costs either SheetJS at ~400KB on the client or a hand-rolled ZIP inflate over `DecompressionStream`; the second is real and about 200 lines, and the sane trigger for it is the first time a conversion actually loses data rather than merely costs three clicks. Until then the modal detects a workbook by its magic bytes and names the three clicks. |
| **Undo for a bulk delete** (Phase 8c, 2026-09-15) | If a bulk delete is ever regretted. Today the guard is the AlertDialog carrying the COUNT in its title plus the Export button one row above it, which is a real backup and takes one tap. A true undo means either a soft-delete column (a schema change, which §2 forbids in this migration) or holding the deleted rows in memory and re-POSTing them, which would give them new ids and silently break every call already linked to them. Both are worse than the confirm until the confirm actually fails someone. |
| **Import mapping remembered between files** (Phase 8c, 2026-09-15) | If the same supplier's spreadsheet is imported more than about three times and the same three dropdowns get re-pointed every time. It is `localStorage` keyed on the header row, which is cheap — but it is also a preference this app has no surface for (§3's dark-mode amendment: "it is one control in the nav, not a settings screen"), and a remembered mapping that is silently wrong for a NEW file is worse than pointing two dropdowns. |
| Funnel visualisation re-add | ~50+ leads flowing through stages |
| **Teach `tailwind-merge` §4.2's type scale** (Phase 8b's finding, 2026-08-02) | `cn` runs `twMerge`, which does not know `text-stat/title/section/subhead/body/label` are font sizes and classifies them as text COLOURS. Wherever a component writes `text-body` before a colour class — input, textarea, select, card, and the three dialog descriptions — the *font size* is silently dropped and the element inherits 16px instead of §4.2's 15px. Phase 8b fixed only the one case where the casualty was the colour instead (the `lg` button; see §11). The general fix is `extendTailwindMerge` registering the scale as `font-size`. **It is deferred because it drops every input from 16px to 15px, and under 16px iOS Safari zooms the page on focus** — a phone-first tool cannot take that change without a real phone pass. Revisit with one. **→ Scheduled 2026-12-04 into Phase 10, which rewrites the ramp anyway. Inputs stay ≥16px.** |
| **Light-skin contrast pass** (§4.5's finding, 2026-08-02) | The light palette's badge tints measure 2.86–4.14:1 and its primary button 3.68:1, all under WCAG AA's 4.5. Phase 8b measured this while choosing dark values and left light alone — fixing it reopens §4.1, which is its own decision with its own on-screen review. Revisit if the app is ever read on a phone in sunlight and a score badge is the thing that cannot be read, or if anyone but the owner uses it. **→ Scheduled 2026-12-04: §4.6 reopens §4.1 deliberately. Stamps replace the tints, and every new light value is measured ≥4.5:1. It closes when Phase 10's contrast sweep passes.** |
| Multi-user, real auth, RLS, POPIA, Sentry, VoIP | The "last 20%" — when anyone else uses this |
| Custom domain | With the above |
| **Compliance layer** (§3's fifth amendment, 2026-12-04) | Consent gate before dialling, NCC opt-out registry cleansing, calling-hours check, recording notice, permanent suppression list. Researched 2026-12-04 (`reports/SA logistics lead engine.md`: the Information Regulator reads live sales calls as POPIA s69 "electronic communication", and NCC direct-marketer registration closes 2026-12-31) and **ruled out of scope by the owner the same day**. Revisit if the Information Regulator or the NCC ever contacts the owner, or if anyone else starts calling from this app. |
| Lead-engine extras (§3's fifth amendment) | Email sending and sequences · LinkedIn anything · CRM sync · Apollo or other paid enrichment · CIPC director lookups (R30–R100 each; top accounts by hand) · Google Ads Transparency screening beyond a monthly batch · learned (not rule-based) scoring. Revisit learned scoring after 50+ closed deals; the rest only if the owner asks. |

---

## 13. FOUR-STATES MATRIX — THE ACCEPTANCE CHECKLIST

*Added 2026-08-02 during Phase 8. §4.4 has always named "the four-states matrix
in STATUS.md" as the acceptance checklist per phase — but that file lives in the
OLD repo, which Phase 9 archives. The checklist this migration is graded against
cannot live in the deployment being switched off, so it moves here, rewritten for
what the new app actually renders. The old §4 matrix stays where it is as the
record of what was translated FROM.*

**"Verified" means read in the source on this branch** — the states exist in
code. Runtime confirmation is the owner's (dev server in Chrome + a real phone);
Claude Code cannot reach that server. A row's file reference is where to look.

| Surface | Empty | Loading | Error | Happy |
|---|---|---|---|---|
| Mic / Record `coach-panel` | "No recording yet." | `checking`, Record disabled | `insecure` / `unsupported` / `denied` (3-step fix list) / `no-device`, + Retry | `prompt` / `granted`, Record enabled |
| Recorder `coach-panel` | hidden when idle | pulsing dot, mm:ss, RMS meter | `onerror` → "Recorder error — try again." | playback + meta + Analyze enabled |
| Upload / Analyze `coach-panel` | region mounted, text empty | "Creating upload slot…" → "Uploading audio to private storage…" → "Transcribing & scoring… (10–60s)" | `--fail` status, local blob kept so Analyze retries | "Transcript and coaching scores ready" |
| Scorecard `scorecard` | `ScorecardEmpty` — one card, not the old app's three panels | `ScorecardSkeleton`, `aria-busy` — **closes the old app's ⚠ transcript gap** | "No transcript returned." / "No scores returned." | §5.2 layout: header, metrics strip, six dimension rows, collapsed transcript |
| Metrics strip `scorecard` | "No metrics yet.", or omitted entirely in lead history | save note "Saving speaker & metrics…" | single-speaker warn block; save-note error variant | 3 tiles + estimate disclosure |
| Attach-to-lead `coach-panel` · `lead-combobox` | "No leads match."; hint text when idle | "Linking…" | `--fail` status carrying the server message | "Linked to {business}." |
| Leads board `leads-board` | per-column "Drop leads here" | six columns × 2 `CardSkeleton`, counts render `·` not `0`, `aria-busy`, **all four toolbar buttons disabled** | board replaced by the message; **Refresh stays live — it is the retry**, the two mutating controls do not | six stage columns with counts |
| Lead modal `lead-modal` | Add mode — empty form, "Business and phone are required." | "Saving…" / "Deleting…" on the pending button | toast; **modal stays open with everything typed still in it** | Edit mode with Delete + "Call this lead" |
| Lead modal → Calls `lead-calls` | "No calls yet. Record one from Coach and link it here." | "Loading calls…" | placeholder carries the message, list not cleared | collapsed per-call rows: score, metrics, transcript, Delete |
| Delete call `lead-calls` | — | AlertDialog + "Deleting…" — **closes the old app's ⚠ no-text gap** | toast; row's dialog stays open, button live, row survives | "Call deleted" toast, list re-reads |
| Find leads (Apify) `scrape-modal` | zero-outcome **amber** toast, never green | live-dot panel: query being run + elapsed clock, not a greyed form | distinct copy per `code`: `no_token`, `timeout`, generic | toast "N added, M duplicates skipped…" |
| Dashboard `dashboard-view` | per-tile: "No calls logged this week yet." · "No call scored yet." · "No dimension scores available yet." · "No leads yet." · §0's trend gate | per-tile skeleton bars in `--surface-2` | per-tile `Failed` + "Try again" — **never a silent zero**, since 0 and "could not load" look identical | §8's three groups: 4/25, last-call hero + floor + trend, hygiene counts |
| Import `import-modal` | drop zone: "Drop a .csv here, or choose one."; after a load with nothing mappable, the preview says which two dropdowns fix it | live-dot panel: `Importing  n / total`, plus the batch note above 500 | a workbook → the `File → Save As → CSV UTF-8` line; a headerless file, an empty file and an unreadable file each get their own; a mid-file failure reports what DID land, then the error | mapping list, 3-row preview, `n to import · m skipped` and the outcome toast |
| Select mode `leads-board` · `lead-card` | bar reads "Tap cards to select them."; Export selected and Delete both dead at zero | — (the mode is instant; the board's own loading state disables Select) | bulk delete failure toasts and the AlertDialog **stays open with the button live** — the retry is where you already are | `n selected`, per-column select-all on the stage count, Export selected, Delete |
| Export `leads-board` | Export is dead with an empty board; in select mode, dead until something is ticked | — (no request; it is the rows already in state) | no failure path exists, which is the point of not asking the server for what the client has | "n leads exported" toast, file on the disk |
| Unlock `secret-modal` | modal on first API call | — | "That passphrase was rejected. Try again." | stored in `sessionStorage`, request retried once |
| Route error `app/error.tsx` | — | — | §4-styled panel, Try again (`unstable_retry`) + Go to Coach; message and digest to the console, never to the screen | — |
| Global error `app/global-error.tsx` | — | — | same panel, own `<html>`/`<body>`/font; escape is a plain `<a>`, since client routing is what broke | — |
| 404 `app/not-found.tsx` | — | — | "That page doesn't exist." + the three real destinations | — |

**No ⚠ rows.** The old app carried three; two were closed in Phase 8 and the
third was CSV import, which §3 CUT — and which came BACK in Phase 8c (§0's
ruling 2, reversed 2026-09-15). It returns with four states rather than the ⚠ it
left with, and its Error column is the widest on this table, because a file
somebody else made is the one input to this app that nobody here controls.
Nothing in this app ships happy-path-only.

**One row is deliberately thin: Export.** It has no loading state and no error
state, and that is a property of the design rather than a gap — it serialises
rows the client already has, so there is no request to be pending on and nothing
to fail. The alternative (an `/api/leads/export` route) would have invented both
states in order to have something to render.

**One row does not exist, deliberately: the theme toggle (Phase 8b).** It is a
control, not a data surface — it has nothing to load, nothing to be empty of,
and its only failure (storage blocked) degrades to a toggle that works for the
tab and forgets on reload, which needs no copy.

**The three route-level rows are Phase 8's own finding.** Before it, none of the
three files existed: a render throw fell through to Next's built-in screen and an
unmatched URL to its 404 — no nav, no §4 tokens, and the OS colour scheme on an
app §4 declares light-only. Six phases of component work never surfaced it
because every one of them was inside a component. The lesson worth keeping: **a
four-states audit that only walks components will pass an app whose routes have
no states at all.**

**Two live regions were fixed in the same sweep** (`coach-panel`, both). Each
mounted `role="status"` together with its message, and the attach status swapped
between a live paragraph and a plain one. A region that appears with its text is
often never announced — the rule `toast.tsx` and `scrape-modal.tsx` already
carried in comments, from Phases 4 and 6. Phase 3 predates it. The upload ladder
is the longest blind wait in the app, so it was the worst place to be silent.

---

*End of master plan. Claude Code: re-read §1, §6, and §10 at the start of every
session. When this document and improvisation disagree, this document wins.*

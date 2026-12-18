# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Local Law Explorer — a free, non-commercial static site that turns the open
**LOCUS-v1** local-ordinance corpus into plain, readable city/county law for
ordinary people. Live at https://locallaw.nickberk.com. The **homepage** leads with
**"find your town"** (`FindMyTown`) as the hero — the core job-to-be-done is
"what are the local laws where I live?" — the finder sits **at the top**
(headline "Know your local laws." + `FindMyTown`), so the interactive action is
above-the-fold and the prose is out of the way. Below it: three
**featured-topic cards** (dangerous dogs, fireworks, backyard chickens) that link
into the `/patterns` explorer (added 2026-06-26, replacing the old "the dataset,
in numbers" stats grid), then the **dataset explainer** at `#about`, and last of
all the **"not legal advice"** disclaimer box. Each jurisdiction page opens
with a **prominent search box** (`TopSearch`, inside `JurisdictionModules`: a
clearly-labeled "Search <place>'s laws" bar at the very top so it's obvious up
front that every rule is searchable — it doesn't search itself, it forwards the
term to the full `LawBrowser` below via a `seed` prop, which prefills the query
and scrolls the browse into view), then a plain-English **report card**
(`PlacePortrait`: a one-line summary plus
three spelled-out **static spectrum bars** — Plain↔Dense, Hands-off↔Regulates-
conduct, Bright-line↔Left-to-officials — a filled gradient with a caret pointer,
deliberately NOT a slider since it isn't draggable; each has a worked explanation
of what the dimension means and an expander to the real laws), then everyday "Can I…?"
questions as **collapsible cards** (`CommonQuestions`: each question is a one-line
row showing how many local rules mention it; opening it reveals those rules with
the full law text inline — collapsed by default so a code with thousands of laws
stays scannable), then the full searchable browse ("dig deeper", `LawBrowser`,
the site's only free-text search), and finally the topic mix (`TopicFingerprint`)
demoted to the **bottom**. (A "Notable rules" section — a text-only
distinctiveness heuristic — was **removed on 2026-06-25** as not meaningful; the
pipeline still emits a `notable` array but nothing displays it, and the
`NotableRules` component + `NOTABLE_REASON_LABEL`/`NotableRef` were deleted.) Each
town page also closes with a **"The bigger picture"** strip (in `JurisdictionModules`):
chips for the `/patterns` topics that town actually regulates (title-matched
client-side), linking out to `/patterns#<topic>`. Site-level surfaces:
**`/patterns`** (the cross-jurisdiction "field notes" explorer — see below) and
**`/map`** ("Explore cities" — the
national map plus the search-first `JurisdictionPicker`). (A `/spectrum` ("How
laws differ") page with two `SpectrumExplorer` islands was **removed on
2026-06-25** — see `docs/remove-spectrum.md`.) Not legal
advice; the text is
OCR'd, every label/score is a machine estimate, and plain-language translations
are AI paraphrases, not the law.

**Full rollout (in progress, see `docs/full-rollout.md`):** the code now supports
rendering **every city and county in LOCUS** (~1,644 cities + ~345 counties), not
just the original 19. The large per-jurisdiction JSON (~4.6 GB at full scale)
lives in **Cloudflare R2**, fetched on demand from `PUBLIC_DATA_BASE_URL`; only
the small `index.json` manifest + showcase files stay committed in `public/data/`.
The committed data is still the 19 pilots until the one-time full build + R2
upload is run (the "coordinate later" step). The homepage picker is search-first
and "find my town" returns the nearest **city and county**.

**Patterns explorer (`/patterns`, added 2026-06-26 — see
`docs/patterns-integration.md`):** a cross-jurisdiction "field notes" view. The
town pages are the *vertical* layer ("what are the laws in MY town?"); this is the
*horizontal* layer ("how does local law work across towns?"). Three sections, all
React islands sharing one memoized fetch of the committed
`public/data/patterns.json` (built by `scripts/build_patterns.py` /
`bun run data:patterns`): **§01 the breadth** (`BreadthExplorer` — 47 subjects
ranked by how many city codes carry a rule, tiered + category-filtered; tap a row
for example towns, and each town tile links to `/{state}/{city}?q=<term>` —
`JurisdictionModules` reads that `?q=` on mount to seed `LawBrowser`, so you land
on the relevant law); **§02 patterns of approaches** (`ApproachExplorer` — topic
tabs + a horizontal **swipe rail** of real ordinances, each a plain-English AI
paraphrase with a "show actual law" toggle to verbatim OCR text; deep-links like
`/patterns#noise` preselect a topic); **§03 regional** (`RegionalExplorer` — a US
**choropleth map** as hero over `public/data/us-state-paths.json`, precomputed by
`scripts/build-map-paths.mjs` / `bun run data:map` so no map lib ships to the
client, plus a sample-weighted four-region rollup). Shared types/loaders live in
`src/lib/patternsData.ts`. `build_patterns.py` resolves each example-town name to
its LOCUS id against `index.json` (99% resolve; the rest stay plain text). The
explorer and the town-page "bigger picture" strip form a **loop** between the two
layers. Build-only devDeps `d3-geo`, `topojson-client`, `us-atlas` exist solely
for the map precompute.

## Commands

```bash
bun install                 # deps (always use bun, not npm/yarn)
bun run dev                 # dev server at http://localhost:4321 (binds 0.0.0.0)
bun run build               # static output → dist/
bun run preview             # serve the built dist/
bun run data:build          # regenerate per-jurisdiction JSON (see pipeline below)
bun run data:geo            # rebuild the ZIP→coords table for "Find my town" (needs: pip install certifi)
bun run data:geocode        # write lat/lon onto each jurisdiction + ZIP→county (needs: pip install certifi)
bun run data:patterns       # rebuild public/data/patterns.json (the /patterns explorer data)
bun run data:map            # rebuild public/data/us-state-paths.json (the regional choropleth paths)
bun run reel:studio         # open Remotion Studio to preview/tweak the social sizzle reel
bun run reel                # render the sizzle reel → out/sizzle-square.mp4 (see docs/sizzle-reel.md)
```

**Full-rollout build (all cities + counties — see `docs/full-rollout.md`):** read
from a LOCAL parquet copy (streaming `hf://` is far too slow to materialize ~2,000
jurisdictions). Download once with `huggingface_hub`
(`LocalLaws/LOCUS-v1` → `./locus-data`, gitignored), then:

```bash
# rehearse on a slice first (writes ONLY per-jurisdiction files to data-build/;
# committed showcase files are left untouched):
python3 pipeline/build.py --source 'locus-data/data/*.parquet' --limit 50
# full run (regenerates index/baselines/spectrum + all per-juris files):
python3 pipeline/build.py --source 'locus-data/data/*.parquet'
bun run data:geocode        # adds lat/lon to index.json + exact ZIP→county
# then upload data-build/ to R2 (see Deploy) and commit the small files.
```

`build.py` flags: `--limit N` (first N largest, slice rehearsal), `--only state/slug`
(single jurisdiction), `--juris-out` (per-jurisdiction dir, default gitignored
`data-build/`). Per-jurisdiction files go to `data-build/`, NEVER `public/data/`.
A single file is capped at ~24 MB (content truncated past that).

There is no test suite, linter, or typecheck script. `bun run build` (Astro's
build) is the closest thing to a correctness gate — it fails on type errors in
`.astro`/`.ts` and on broken static paths, so run it before committing.

The dev server intentionally binds `0.0.0.0` (in `astro.config.mjs`) so the
Claude preview headless browser (which hits `127.0.0.1`) can connect.

## Architecture: two halves, one flat-file contract

The app is a **build pipeline** and a **static site** that never talk directly —
they meet only at JSON files in `public/data/`.

1. **Pipeline** (`pipeline/build.py`, Python + DuckDB) — queries LOCUS-v1 parquet
   over HuggingFace's `hf://` protocol (no download; `--source '/path/*.parquet'`
   for local files). Two stages:
   - **National baselines** (`fetch_baselines`): one cheap `GROUP BY` over the
     *whole* corpus (~2,300 jurisdictions) computing per-jurisdiction mean of the
     four score dimensions + per-topic shares. Only the small aggregate streams
     down (never the `content` column). Emits `public/data/baselines.json` (101
     percentile breakpoints per dimension and per topic-share).
   - **Per jurisdiction** (queried one at a time — equality predicates let DuckDB
     push down to the right parquet row groups; a combined `IN` defeats pushdown):
     filter to `is_substantive`, clean each header into `(title, section)`, tag
     lenses, then synthesize three views — `build_portrait` (places this town's
     means/topic-mix against the baselines → plain-language comparative sentences
     + percentiles + `lowConfidence`/`limitedCoverage` flags), `match_questions`
     (the "Can I…?" lens), `notable_rules` (distinctiveness heuristic). Writes
     `public/data/<state>/<slug>.json` (portrait + questions + notable + laws) plus
     an `index.json` manifest entry (counts, size, `portraitTeaser`). (The build
     also still emits a per-dimension `dimensions` percentile block per entry,
     now unused after the rankings page was removed — harmless dead data until
     the next data rebuild drops it.)
   - **Spectrum explorers** (`build_spectrum`, in the dependency-free
     `pipeline/spectrum.py` so the selection rule is shared, not duplicated):
     picks ~20 legible laws evenly spaced across each of opacity/paternalism, one
     per jurisdiction where possible, and emits `public/data/spectrum.json`. The
     `plain` (plain-language translation) field is **hand-authored** and lives
     only in that committed file; `build_spectrum` reads the prior file and
     carries translations forward (keyed by `jurisId|section|title`) so a rebuild
     never clobbers them — only newly-selected laws come back with `plain: null`.

2. **Static site** (Astro 6 + React islands + Tailwind v4) — at build time
   `src/lib/data.ts` reads `index.json`/`baselines.json`/etc. (`loadIndex`,
   `loadBaselines`) and `src/pages/[state]/[city].astro`
   statically generates one page per jurisdiction via `getStaticPaths`.
   **Build-cost rule:** pages use only **summary** fields from `index.json`;
   `loadJurisdiction()` is gone — never read a per-jurisdiction file at build time
   (at ~2,000 places that would read the whole ~4.6 GB during `astro build`). In
   the browser, a **single** `JurisdictionModules` island `fetch`es that
   jurisdiction's file **once** from `` `${DATA_BASE_URL}/${id}.json` `` (R2 in
   prod; `/data` locally — see `src/lib/clientData.ts`) and shares the parsed
   document across `TopSearch`, `PlacePortrait`, `CommonQuestions`, and the
   `LawBrowser` browse tail (avoiding a 4× refetch of a multi-MB file). The place
   **name** shown by those modules is passed in as a prop from the page
   (`j.name`, from `index.json`, where the geocoder repairs OCR-glued names —
   see "Find my town"), **not** read from the fetched doc's `data.name`, so a
   name fix in the manifest shows without re-uploading the per-jurisdiction file. The
   `index.json` manifest is **client-fetched** (`loadIndexClient`, memoized), not
   SSR-inlined, so a ~2,000-entry array never bloats every page's HTML — the
   homepage islands (`JurisdictionPicker`, `FindMyTown`) fetch
   it on mount.

   Site-level surfaces sit on top of the per-jurisdiction pages: the **homepage**
   hero is `FindMyTown` (the primary "what are the laws where I live?" action,
   above the fold), then the `#about` dataset explainer,
   then the **stats** grid, and the **disclaimer box last of all**. The `/map`
   page is still reached from the header's "Explore cities" link (the homepage
   "or explore" card row was removed 2026-06-25). The
   **search-first** `JurisdictionPicker` (a largest-first
   shortlist until you type, then name/state filtering capped at ~60 results — it
   must not render ~2,000 cards) lives on **`/map`** ("Explore cities") under the
   national map. (The `/spectrum` "How laws differ" page — two `SpectrumExplorer`
   islands over `spectrum.json` plus `src/lib/readability.ts` — was **removed on
   2026-06-25**; `spectrum.json` and `build_spectrum` are kept but now feed
   nothing on the site, so the hand-authored plain-language translations have no
   display surface. See `docs/remove-spectrum.md`.)
   There is no global free-text search surface; search is an in-town action in
   `LawBrowser`. (A `/rankings` page that placed covered jurisdictions on the
   national distribution per dimension was **removed on 2026-06-25** along with
   its `RankingsTable` + `NationalPositionBar` islands — see
   `docs/remove-rankings.md`.) **State directory pages** live at `/[state]`
   (`src/pages/[state]/index.astro`, one per state via `getStaticPaths`): fully
   server-rendered from `index.json` summary fields, they list every covered city
   + county in that state (grouped, largest-first, with a vanilla-JS name filter)
   and are reached by clicking the state in a place page's breadcrumb. Inside a
   place page, the topic mix renders as
   `TopicFingerprint` (`.astro`, server-rendered, pure SVG: a **donut** of this
   town's topic composition with the count in the hole, beside a **legend** that
   lays the comparison a donut can't carry onto each row — the town's share, an
   over/under cue vs. a typical U.S. town, and that typical share) and is
   **demoted to the bottom of the page**; each `PlacePortrait` spectrum expands into
   `DimensionLaws` — the town's own laws
   ranked by that raw z-score.
   `LawBrowser` shows place-aware starter chips (`BROWSE_SUGGESTIONS`, filtered to
   terms that actually match locally). Shared dimension labels/direction live in
   `DIMENSION_META` (`topics.ts`).

The **small** files in `public/data/` are **committed** (`index.json`,
`baselines.json`, `spectrum.json`, `geo/`; the 19
pilot per-jurisdiction files remain too as an offline-dev fallback) so the site
builds and deploys without running the pipeline; CI never runs it. The **large**
per-jurisdiction files are NOT committed — at full scale they live in R2 and are
written to gitignored `data-build/` by the pipeline. Re-run `bun run data:build`
only when changing jurisdictions or the data shape — it needs `python3` + `duckdb`
(`pip install duckdb`) and, for the full set, a local parquet copy (see Commands).

**Local dev after the rollout:** per-jurisdiction files for non-pilot places are
not committed, so either set `PUBLIC_DATA_BASE_URL` to the R2 URL in `.env`, or
copy a `data-build/` slice into `public/data/`. The default `PUBLIC_DATA_BASE_URL`
is `/data`, which serves the committed pilots offline.

### Search (in-town only)

There is **no global cross-jurisdiction search**. A broken global semantic-search
stack (`/search`, `GlobalSearch.tsx`, `searchWorker.ts`, `src/lib/search.ts`,
`functions/api/search.ts`, `pipeline/build_search.py`) was **removed on
2026-06-24** — its index files (`public/data/search/*`) were never actually
committed, so the page was a dead end (see `docs/homepage-declutter-search.md`).
Search now lives **inside a place page**: `LawBrowser` searches that town's loaded
laws (title-prefix > title > section > body), which needs no index infra and
works at full rollout. The decision was "direction A: in-town search," with
plain-language translation kept **hand-authored only** (in `spectrum.json`) — no
runtime model call over law text. **Those translations currently have no display
surface**: the only page that showed them, `/spectrum`, was removed 2026-06-25
(`docs/remove-spectrum.md`); the data + pipeline step are retained so a future
surface can use them. If a global semantic search is ever revived (direction B),
it returns to the git history.

### Find my town (homepage geolocation)

`FindMyTown.tsx` learns the user's rough location three ways (zero-click IP geo via
`functions/api/where.ts` → precise browser Geolocation on click → manual ZIP/city)
and shows **two cards — the nearest city and the nearest county** (both layers of
local law apply to one spot), each with its own honest distance + a "we don't cover
your town yet" caveat when far. `nearestByType()` in `src/lib/geo.ts` computes
nearest-of-each over the `lat`/`lon` on every `JurisdictionSummary` (skipping
null-coord entries). Coordinates are no longer hardcoded: `pipeline/geocode_jurisdictions.py`
fills them in (cities → GeoNames populated places; counties → US Census Gazetteer
internal points; townships/towns/boroughs → US Census Gazetteer **county
subdivisions**, disambiguated by the county hint LOCUS appends to township names,
e.g. "Bedford Township, (Monroe Co.)") — LOCUS has no coordinates, a deliberate
exception to "data comes from the pipeline". Accent-folding + glued-suffix degluing
handle OCR-mangled slugs ("ogdencity"→Ogden, "Española"→Espanola); a small
`_OVERRIDES` table supplies *verified names* (never raw coords) for the few slugs
LOCUS garbled past repair ("aurel"→Aurelia, "hempstead bzo"→Town of Hempstead).
Coverage is **100%** (2287/2287) — every place appears in "find my town".

**The geocoder is also the display-name fixer.** OCR-glued slugs produce broken
`name`s from `build.py`'s naive `display_name` ("newyorkcity"→"Newyorkcity",
"grandisland"→"Grandisland") — there is no string rule that splits these without
also breaking real single-word names ("chattanooga"). So when a city matches a
GeoNames populated place, `geocode_jurisdictions.py` writes that record's
**canonical name** back onto `index.json`'s `name`, but **only when it is provably
the same place** — i.e. `squash(canonical) == squash(current)` (accent-folded,
lowercased, alphanumerics only). That reformats spacing/casing/punctuation ("New
York City", "Coeur d'Alene", "McMinnville", "Cañon City") while making it
impossible to rename to a *different* word (a deglue match like Jamestown→"James"
squashes differently and is rejected). `_OVERRIDES` names are trusted outright.
~118 names are repaired; coords are unchanged. The fix lands in `index.json` only
(the manifest is authoritative for names); the per-jurisdiction R2 files keep
their stale build-time `name` (unused — see below), so a name fix needs only
`data:geocode`, not a full `data:build` + R2 re-upload. See `docs/name-repair.md`.
ZIP→coords uses `public/data/geo/zip-centroids.json` (built by
`pipeline/build_geo.py` from GeoNames), entries now `[lat, lon, countyId?]` so a
ZIP returns the **exact** containing county (added by `data:geocode`); device/IP
geo still use nearest-centroid. Precise coords never leave the browser.

## Domain model (shared types + constants in `src/lib/topics.ts`)

- **Topics** (`Zoning`, `Nuisance`, `Buildings`, `Business`, `Other`) are model
  predictions, not official categories. `Other` is the classifier's junk drawer
  (code mechanics, penalties, ceremonial provisions) and it sometimes mislabels
  (e.g. "Municipal flag" tagged `Nuisance`). Treat topics as noisy.
- **Lenses** (`everyday`, `business`, `renting`) are *our own* keyword groupings
  (`lenses_for()` in the pipeline). `everyday` = **every** law; `business` = topic
  Business or a business keyword; `renting` = topic Nuisance or a housing keyword.
- **Scores** (`opacity`, `paternalism`, `enforcement_discretion`,
  `problem_salience`) come from the LOCUS models. `opacity` drives the "densely
  worded" badge (`LawCard`, z ≥ `OPACITY_FLAG`) and the portrait's plainness line.
  **`problem_salience` is a social-problem axis (skews to crime/loitering), NOT a
  relevance score** — it's deliberately omitted from visible portrait copy
  (`verifyCopy` flag) until its meaning is verified against the paper; never sort
  the browse by it, and it is excluded from the dimension explorer and city
  ranking (`DIMENSION_META` lists only the three verified dimensions).
- **Synthesized views** (precomputed in the pipeline, rendered client-side):
  `portrait` (comparative percentiles + sentences, all labeled estimates) and
  `questions` (`{id, matches[]}`; `QUESTIONS_META` ids ↔ `QUESTIONS` in the
  pipeline — surfaces "rules that mention this," never a yes/no). These carry
  only law ids, resolved client-side against `Jurisdiction.laws`. (The pipeline
  also emits a `notable` view, but its display surface was removed 2026-06-25, so
  the site no longer reads it.)

## Result ordering & search (`src/components/LawBrowser.tsx`)

The browse tail is where the subtlest logic lives, because the corpus has no clean
"resident-relevant" signal:

- **Search** ranks by where the term hits: title-prefix > title > section > body
  (an incidental body mention must not outrank the on-topic law).
- **Default (unsearched) browse** sinks administrative boilerplate via
  `isBoilerplate()` = topic `Other` OR the shared `BOILERPLATE` regex, keeping
  source order otherwise. A **UI-side stopgap**; the real fix is a build-time
  `rank` field (plan doc §13).
- `BOILERPLATE` is the single source of truth in `topics.ts`, **mirrored in
  `pipeline/build.py` as `_BOILERPLATE`** — keep them in sync. The pipeline does
  NOT also treat `Other` as boilerplate, because many genuinely notable rules
  (parades, curfews) are labeled `Other`.

Tailwind is v4 via `@tailwindcss/vite` (no `tailwind.config`). Topic badge/color
classes in `topics.ts` are **literal strings** so Tailwind's scanner finds them —
don't refactor them into computed names.

The `size` field (`>=1000` laws = "large") is **law-count, not city size** — so
San Francisco is "small" because its LOCUS entry is only ~580 charter/admin
provisions (its portrait also flags `limitedCoverage` when `Other`-share ≥ 0.65).
The search-first picker no longer buckets on `size`; it orders by law count
(`index.json` is sorted that way) for the largest-first shortlist.

## Deploy & CI

- Hosting: Cloudflare Pages project **`locallaw`** (account "Berk Labs"),
  production branch **`main`** → canonical custom domain `locallaw.nickberk.com`
  (served on top of the Pages project URL `locallaw.pages.dev`).
- **Native Cloudflare Pages Git integration** — every push to `main` triggers a
  build + deploy; PRs get preview URLs. No GitHub Actions, no API token.
- Build config (set in the CF dashboard, not in-repo): build command
  `bun install && bun run build`, output dir `dist`, env var `BUN_VERSION`
  (currently `1.3.11`). The explicit `bun install` + pinned `BUN_VERSION` are
  **required** because Cloudflare doesn't auto-detect the text `bun.lock` (only
  the legacy binary `bun.lockb`) and otherwise falls back to npm.
- Deploys are Git-driven; there is no manual `wrangler pages deploy` step.
- **R2 (full rollout)** — large per-jurisdiction JSON lives in a public R2 bucket
  (planned name `locallaw-data`, prefix `data/`), set on the Pages project as the
  build env var **`PUBLIC_DATA_BASE_URL`** (the bucket's public `r2.dev`/custom
  URL). Bucket created via `wrangler r2 bucket create`; **CORS** must allow `GET`
  from every origin the site is served on + `http://localhost:4321`. The data
  lives on a *different origin* (`pub-….r2.dev`) than the site, so every new site
  domain (a Pages custom domain, an apex, a vanity host) is a fresh cross-origin
  source that R2 must be told to trust — adding the Pages custom domain does **not**
  update R2 CORS. The canonical allowlist is committed at **`r2-cors.json`**; edit
  it and re-apply with `bunx wrangler r2 bucket cors set locallaw-data --file
  r2-cors.json` (wrangler OAuth, no token needed). A missing origin looks like
  "Could not load this jurisdiction's data" on *every* place (the per-jurisdiction
  fetch is CORS-blocked) while the HTML loads fine. Current origins: `locallaw.pages.dev`
  + `*.locallaw.pages.dev` (preview deploys) + `locallaw.nick-berk.com` + `locallaw.nickberk.com` +
  `locallaw.nickberkconsulting.com` + localhost. Bulk upload with
  `aws s3 sync data-build/ s3://locallaw-data/data/ --endpoint-url
  https://<account>.r2.cloudflarestorage.com` (wrangler has no bulk sync). The R2
  S3 token is an **operator secret** — keep it in the macOS Keychain
  (`security find-generic-password -s r2-locallaw -w`), never the repo/`.env`. Free
  tier: 10 GB storage (≈4.6 GB used), egress free, Class-B reads 10M/mo. *(Bucket
  + env var are provisioned during the one-time rollout — see `docs/full-rollout.md`.)*
- **Pages Functions** live in `functions/` (repo root) and deploy automatically
  alongside the static `dist/` — no build-config change. The only function is
  `functions/api/where.ts` (IP geo), which needs **no binding** (the former
  Workers-AI-backed `functions/api/search.ts` was removed with the global-search
  retirement). `astro dev` does **not** run Functions — use
  `bunx wrangler pages dev dist` (with CF login) to test the IP-geo path locally;
  the browser-geo + ZIP paths work under plain `astro dev`.

## Constraints to preserve

- **Licensing:** code is MIT (`LICENSE`); data in `public/data/` is LOCUS-v1 under
  **CC BY-NC 4.0**. Keep the site non-commercial (no ads/paywall); keep
  attribution in the footer, `/about`, and `ATTRIBUTION.md`.
- **Disclaimers are load-bearing.** "Not legal advice" + OCR/machine-label caveats
  appear on every view by design. Never present topics/lenses/scores/portrait as
  authoritative.
- **Honesty guardrails (don't weaken):** portrait dimensions are labeled machine
  estimates and phrased as percentiles ("plainer than 70% of towns"), never
  verdicts; `problem_salience` stays out of visible copy until verified; questions
  surface "rules that mention this," not yes/no answers; in-town search
  (`LawBrowser`) ranks the town's own laws by keyword match and never writes an
  answer.
- **Plain-language translations: allowed, but always labeled and secondary.** The
  old "original text only" guardrail (plan doc D1) was **lifted (2026-06-23)** at
  the user's direction. We may publish plain-language translations of laws, but:
  they appear *alongside* the verbatim text (never replacing it), are labeled "AI
  paraphrase, not the law — verify before relying on it," and live only in
  `public/data/spectrum.json`. They are **hand-authored and committed**, never
  generated at build time. (Since the `/spectrum` page was removed 2026-06-25 they
  are not currently displayed anywhere — the data is retained for a future
  surface.) Nothing on the site makes a model call over law text
  at build time or runtime — portrait, questions, in-town search, and
  the translations are all precomputed or hand-written.

## Deeper context

`docs/locus-tools-plan.md` is the full design record: the v2 "portrait, not a
list" reframe (top of the doc), the original product plan, the UX testing pass
(§12), and planned/not-yet-built upgrades — build-time relevance `rank` (§13), an
LLM pass for Notable Rules, and verifying `problem_salience` against the paper.
`docs/homepage-redesign.md` records the 2026-06-23 pass: the spectrum-explorer
homepage, the D1 plain-language reversal, and the `TopicFingerprint` /
`NationalPositionBar` data-viz upgrades.
`docs/full-rollout.md` records the 2026-06-24 scale-up to all cities + counties:
the R2 data store, the `data-build/` split, client-fetched `index.json`, the
geocoding step, the search-first picker, and the nearest-city-and-county geo.
`docs/remove-rankings.md` records the 2026-06-25 removal of the `/rankings` page
(and its `RankingsTable` + `NationalPositionBar` islands) and the nav/homepage
links to it.
`docs/remove-spectrum.md` records the 2026-06-25 removal of the `/spectrum` "How
laws differ" page (its `SpectrumExplorer`/`readability.ts`/`loadSpectrum`).
`docs/name-repair.md` records the geocoder-based fix for OCR-glued jurisdiction
names ("Newyorkcity" → "New York City").
`docs/sizzle-reel.md` documents the Remotion social promo video under `remotion/`
(`bun run reel`), a stand-alone asset that doesn't touch the Astro site.
`docs/patterns-integration.md` records the 2026-06-26 build of the `/patterns`
cross-jurisdiction explorer (breadth, swipe-rail approaches, regional map +
rollup), the homepage featured-topics hook, the `?q=` town deep-links, and the
`build_patterns.py` / `build-map-paths.mjs` data builders.

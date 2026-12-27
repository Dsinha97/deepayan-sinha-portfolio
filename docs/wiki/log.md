# Wiki log

One line per action, newest at the bottom.

- 2026-09-10 — Initial build. Created the wiki from `docs/sources/` (two research documents plus
  the paper and certificate link files) and a dated snapshot of the MBA Brain vault in
  `private/sources/mba-brain/`. Fifteen pages: the guardrails and operating contract, four
  profile pages, three case studies, five build references, and the research synthesis.
  Recorded that the two research documents are factually fabricated about Deepayan and are
  structure-only sources — see `research-synthesis.md`.
- 2026-09-10 — Linear project filled: description, dates, five external links, seven milestones
  (M0 foundation through M6 beyond launch), and 37 issues each carrying its gate and its doc
  link. Wrote `docs/linear.md` as the join. Tightened the Fort Monroe guidance so the
  mis-migrated benchmark figure is never printed on the site — the catch is the story, and
  printing the number beside the client's name is how it propagates again.
- 2026-09-10 — M0 closed. Pushed to the public repo (37 files, no `private/` path in any commit)
  and set a scheduled `/linear-sync` drift check for Monday mornings. DSI-78, DSI-79 and DSI-80
  moved to the Shipped table.
- 2026-09-11 — M2 opened with DSI-115, added to the backlog by the owner after M1 closed: a
  kintsugi theme. Scoped with him to an accent layer rather than a repalette — purple and teal
  keep every role, the grounds become ceramic (warm paper light, indigo dark) and gold appears
  only as a seam. `src/styles/global.css` regained its whole contrast table, since moving light
  mode off pure white cost every light pair about 0.3 of a ratio point and pushed `--fg-muted`
  and light `--teal` below AA on `--surface-2`; both were darkened off-scale. Added
  `src/components/Seam.astro`, the one component that carries the metaphor. The gold rule is
  asymmetric on purpose and `design-system.md` says so: the seam is 2.26:1 on paper and 8.78:1
  on indigo, so gold text is forbidden in light mode and fine in dark.
- 2026-09-11 — DSI-89, the mark. No vector original survives, so `images/logo.jpg` was traced
  rather than redrawn: colour masks, marching-squares contours, RDP, refitted as Catmull-Rom
  splines, all in `scripts/trace-logo.py`, which is a developer tool and not part of the build.
  The owner asked for gold in the mark too, so the kintsugi seam is clipped to the letterforms
  and shows only where the break crosses a stroke. Three findings worth keeping: colour must
  come from CSS rather than a fill attribute or dark mode reinvents the white-box problem; the
  favicon has to be a *different drawing* from the mark, with its dilation stroke capped at 0.6
  because browser UI sometimes renders it at 128px where a heavier stroke closes the counters;
  and two purples ship, the brand one where we own the ground and a mid purple where we do not.
- 2026-09-11 — DSI-88, typography. Inter and JetBrains Mono, latin weight-axis subsets, copied
  out of `@fontsource-variable/*` into `public/fonts/` and committed with their OFL licences;
  the packages stay as devDependencies for provenance only and nothing imports their stylesheets,
  which would register every subset and defeat the preload. The metric-adjusted Arial fallback
  was **measured** rather than copied — canvas `fontBoundingBox*` and mean advance width at
  100px, against the file that actually ships — giving size-adjust 104.55%, ascent 92.78%,
  descent 22.96%. Published Inter numbers assume the full font. The fluid steps became Tailwind
  theme entries carrying their own line-height and tracking, so a component cannot use the
  display size and forget its tracking. Built output: zero external origins, CSS 6.0KB gzipped.
- 2026-09-11 — DSI-86, the shell. BaseLayout with skip link, Head, sticky Header, Footer, plus
  `404.astro` so the error route is navigable. The header's underside is a seam rather than a
  rule, which is the one place the kintsugi idea is structural. Notes worth keeping: nav entries
  are two kinds (a hash is a position, a path is a route) and only the second can be compared at
  build time; the classes `header.js` toggles exist in the stylesheet only because they appear
  as whole literals in a scanned file, so they were verified in the *built* CSS; `<main>` needs
  `tabindex="-1"` or the skip link scrolls without moving focus. The header shrink animates
  padding, which the motion rule forbids — recorded in `design-system.md` as a single argued
  exception rather than left silent.

  Also caught in passing: `LogoMark.astro` had been written with the Windows ANSI codepage
  instead of UTF-8, so its em dashes were mojibake. Re-encoded, every text file in the repo
  audited, and the component is now generated from `scripts/logo-mark.astro.tpl` by the trace
  script so the inline mark and the standalone file cannot drift.
- 2026-09-11 — DSI-131, the reference folder. 9 style teardowns, 20 component specs and 3
  profile-product screenshots, reviewed and gitignored under both spellings before anything else.
  Four decisions with the owner: port ideas rather than React code; restructure the homepage to a
  sticky identity rail beside a bento column; keep kintsugi as the spine and take no palette from
  any reference; add a display serif with body staying Inter.

  The arithmetic that settled the React question is worth keeping: the site ships 769 bytes of
  JavaScript, and framer-motion alone is ~35KB gzipped — more than double the whole budget,
  before React. Instrument Serif was chosen over Fraunces and Newsreader at 21KB versus 37 and
  58; Fraunces' character lives in SOFT/WONK axes that only exist in a 121KB file. Its fallback
  needed a 76.47% size-adjust, which is large and is documented as such rather than smoothed
  over. `motion.css` holds only primitives with a live consumer; the rest are listed in
  `design-references.md` against the issue that will need them, so it never fills with CSS
  nothing renders.
- 2026-09-11 — DSI-87, the theme toggle and the CSP pipeline, which are one problem: the init
  script must run before first paint, so it is inline, so the policy has to allow it by hash.
  `headers.template` plus `generate-headers.mjs` and `check-dist.mjs` now run as build steps and
  both exit non-zero.

  Two departures from the written plan, both improvements and both recorded in
  `security-headers.md`. The hash is taken from the **built HTML** rather than the source file,
  because that is what the browser hashes, and it is cross-checked against the source so a
  transformed script stops the build instead of shipping a policy that blocks itself. And a
  `Cache-Control` in the `/*` block turned out to *append* to the immutable rules rather than be
  overridden by them — `max-age=0, must-revalidate, public, max-age=31536000, immutable`, of
  which a browser honours the first — silently dropping every font and hashed asset to no-cache.
  Found by curling the asset URLs under `wrangler dev`, not by reading the file.

  The guards were verified by deliberately breaking the output: an injected `style=""`, an
  injected inline script and a fake phone number were all caught, exit 1. Editing the theme
  script changed the emitted hash, which is the whole point of generating it.
- 2026-09-11 — DSI-90, the responsive pass. Ported `responsive-check` from the FPL App project
  with one change: that version was screenshot-only, and this one measures first and looks
  second. The probe reports `scrollWidth` against `innerWidth` and **names the outermost
  offending element**, because a page can scroll sideways by 12px without anything looking
  wrong, and this pane's screenshots are unreliable anyway (`document.hidden` is true, which
  throttles animation).

  Twelve homepage combinations plus the 404 came back clean on horizontal scroll — including
  with the mobile menu open. The two real findings both came from looking at what the probe
  could not see:

  * The mobile menu left a **237px dead zone** under the header, making it 314px tall on every
    mobile load. Swapping `hidden` for the panel primitive traded `display: none` for
    `visibility: hidden`, which still occupies its box. Fixed by taking the panel out of flow.
    No overflow check would ever have caught it.
  * The bento reflowed to four columns from `sm`, giving 136px tiles at 1024 with a title
    wrapping to three lines — because the grid sits beside a 304px rail and has far less width
    than the viewport suggests. Now one column, two at `sm`, four at `xl`, which is what
    DSI-102 specified in the first place.
- 2026-09-11 — M2 committed (`e8603a5`) and ingested. Placeholder copy reduced to "Coming soon."
  after the first pass shipped section stubs naming their Linear issues in reader-visible text;
  that is now a rule in `CLAUDE.md` rather than a one-off fix. Ingest found no source drift —
  every file in `.manifest.json` still matches its hash, so nothing new arrived in
  `docs/sources/` or the vault snapshot. Tidy pass linked `content-guardrails.md` to the build
  guard that now actually enforces the phone-number rule, and recorded in `seo-and-metadata.md`
  that the OG base asset exists while the typographic cards wait for a generator.
- 2026-09-11 — M2 pushed and live. First production load surfaced something no local run could:
  Cloudflare injects its Web Analytics beacon at the edge, the strict `script-src` refuses it,
  and every page view logs a violation (DSI-132, owner action, blocks DSI-105). Recorded in
  `security-headers.md` as the general lesson — a clean `wrangler dev` CSP run tests the policy
  against our own output only, never against what the platform adds on top.
- 2026-09-11 — DSI-90 closed on a real device. The owner walked the live site on an Android
  handset: both themes, the mobile menu, the 404 route and landscape, and reported no horizontal
  scroll. A screen recording corroborated the layout — tiles single-column, menu overlaying
  rather than pushing, mark correct in both themes — though a recording cannot evidence the
  *absence* of sideways scroll, since a failed swipe looks identical to no swipe. That
  distinction is now in the responsive-check skill.

  Landscape resolved a question raised before the check: content is inset away from the camera
  cutout with no `env(safe-area-inset-*)` handling, because the viewport meta omits
  `viewport-fit=cover`. Recorded in `CLAUDE.md` as a rule — going edge-to-edge later means
  taking on safe-area padding in the same change.

- **2026-09-11** — DSI-132 closed, and M2 with it. Cloudflare's automatic Web Analytics beacon
  injection was disabled in the dashboard (account home → Analytics & Logs → Web Analytics →
  Manage site → Disable), so `static.cloudflareinsights.com/beacon.min.js` is no longer sent
  rather than sent-and-blocked. The CSP was not widened: production still serves
  `script-src 'self' 'sha256-…'` and `connect-src 'self'` byte-identical to `headers.template`.
  Verified against the live site — zero `cloudflareinsights` references in the served HTML,
  console clean on `/`, `/404/` and an unmatched path, `www` 301 and `immutable` font caching
  intact.

  Two notes recorded in [security-headers.md](security-headers.md): a browser's own cached copy
  will keep showing the violation and a cache-busting query does not defeat it, so a negative
  result needs a fresh fetch before it is believed; and there is a header-only alternative
  (`Cache-Control: public, no-transform` blocks the edge transform) that was deliberately not
  taken, because it uses a caching header as a feature switch.

  This unblocks DSI-105 and preserves DSI-106's no-third-party-request budget.

- **2026-09-11** — M3 shipped: the homepage carries real content. Hero with the owner's own
  headline (DSI-91), proof strip and About (DSI-92), experience timeline (DSI-93), education and
  credentials (DSI-94), skills (DSI-95), contact with copy-to-clipboard (DSI-96), and a markdown
  resume at `/resume/` (DSI-97). Copy drafted from the MBA Brain vault and corrected by the
  owner.

  **The headline changed on his instruction.** "Product and analytics leader who builds" was
  rejected as overclaiming — his Wipro title was Project Engineer, and "leader" is a word he
  would have had to defend in an interview for a gain the site does not need. It is now
  "Building products with an analytical approach" / "Not afraid to get my hands dirty", his
  wording, split across the hero's two slots. Recorded in [profile.md](profile.md).

  **Repetition was the main editing problem.** The MBA appeared in the headline area, the proof
  strip, About and education; the survey figure appeared three times. The proof strip now has no
  MBA tile and About carries no numbers at all — every figure in it would have been its third
  appearance on one page.

  **The phone-number guard was measured and found broken in both directions** — see
  [content-guardrails.md](content-guardrails.md). It scanned a PDF's raw bytes, so it could not
  see text inside FlateDecode streams (the real resume carries four phone-shaped strings only
  visible after inflating) while matching binary font data 131 times in the same file, which
  would have made any PDF fail with unreadable noise. It now inflates streams and scans decoded
  text. Verified by copying the unredacted resume into `dist/`, confirming exit 1 with precise
  hits, then deleting it. Images are still not scanned and that is now written down.

  **The resume is markdown, not a PDF** (DSI-97). `src/pages/resume.md` is the resume; printing
  the page produces the document, which keeps a headless browser out of the build. The new
  resume also drops the personal Gmail address in favour of `contact@`, and marks the three
  self-reported Wipro figures, neither of which the original PDF did.

  **Visa status and work authorization are never published** — a new guardrail. A peer site
  reviewed for structure states all three; that is a legitimate choice and explicitly not this
  site's.

  A live peer site was reviewed for structure only and recorded in
  [design-references.md](design-references.md): stat tiles, one-line role summaries, tool chips.
  No copy, claims, palette or typography taken.

- **2026-09-12** — The resume PDF is a real download at `/resume.pdf`, at the owner's request:
  asking a reader to email for a copy is friction on the one artifact a recruiter actually wants.
  `scripts/build-resume-pdf.mjs` generates it during the build from `src/pages/resume.md`, so the
  page and the file cannot disagree — neither is a copy of the other.

  **No dependency was added.** The generator emits base-14 Helvetica text objects directly. A
  headless browser would have meant ~200MB of Chromium in a build that installs in 90 seconds,
  and base-14 needs no font embedding, which keeps the file at ~4KB with real selectable text —
  what an applicant tracking system needs to read it at all.

  **The phone guard caught its own output**, correctly. A PDF cross-reference table is a column
  of zero-padded 10-digit byte offsets, which match the bare-10-digit phone form exactly, so the
  first generated PDF failed the build on its own structure. The guard now strips the exact xref
  shape (`\d{10} \d{5} [nf]`) before scanning document structure — a narrow exclusion that a real
  number cannot be laundered through, since none is followed by " 00000 n ". Re-verified in both
  directions: our PDF passes, the unredacted resume still fails with precise hits.

  **Rendering the PDF exposed a content bug in the markdown that also affected the web page.**
  The two education entries put the degree and the date on consecutive lines *inside one
  paragraph*, so both renderers merged them into a single run of metadata. Education entries now
  follow the same shape as the experience ones — `### <award>` then a meta line carrying school,
  dates and location. Fixed at the source, so both outputs corrected together.

  Also removed a dead pass in the generator that set a `bold` flag the layout never read.

- 2026-09-14 — Repository visibility flipped to **private** (owner decision). The site itself is
  unaffected: `src/data/site.ts` and the resume link to the GitHub *profile*, never to this repo,
  so no published link breaks. The trade accepted is that the portfolio's own source stops being
  readable as a work sample. Cloudflare Workers Builds keeps deploying `main` — the GitHub App's
  access is granted per repo and survives the change; verified by a real push, not assumed.
  `CLAUDE.md` updated; the 2026-09-10 "pushed to the public repo" line above is history and stays.

- 2026-09-14 — Graft (`@nanonets/graft` 0.18.0) wired into Claude Code as a context graph:
  `.claude/settings.json` (statusline + hooks), `.claude/helpers/*.cjs`, `.claude/skills/graft/`,
  `.mcp.json`, and `.ignore` (re-admits the gitignored `graft/` cards to ripgrep). `graft/` itself
  is a regenerable cache and is gitignored — run `graft build` in a fresh clone.

  **Three things a future agent should know.** The graph covers **12 files, 47 nodes** — the
  `.mjs` build scripts, `src/data/*.ts`, `src/content.config.ts`, `src/scripts/*.js` and
  `scripts/trace-logo.py`. Graft's grammars are JS/TS/Python/Go/Java, so **no `.astro` component
  is in it**; the components' authority stays this wiki and the source. Second, the default build
  is deterministic tree-sitter — no key, no network, nothing leaves the machine. `--deep` would
  send source to an LLM provider and has deliberately not been run. Third, `graft init` writes
  **user-level hooks affecting every repo on the machine** unless you pass `--no-global`; this
  install used `--no-global --no-agents`, so the wiring is repo-scoped and Claude Code only.

  The `tree-sitter-kotlin` native binding fails to compile on this machine (no Visual Studio C++
  workload). It is not needed and no toolchain was installed — the CLI works regardless.

- 2026-09-17 — A five-skill design audit (`/find-animation-opportunities`,
  `/improve-animations`, `/better-interface`, `/emil-design-eng`, `/landing-page-design`) ran
  against the M2 shell and filed 19 issues under a new Linear milestone, "Design Improvements"
  (DSI-157–DSI-175). Nothing shipped from it yet — every issue is still in Backlog. Four motion
  findings came with full implementation plans, moved into
  [docs/sources/animation-plans/](../sources/animation-plans/README.md) and referenced from
  `design-system.md`'s Motion section as planned deltas against its documented composite-only
  rule and its one argued exception (DSI-159 proposes retiring the header-padding exception
  itself, on the grounds that the logo's `transform` shrink already carries the cue alone).

  Two of the five audits independently found the same bug: the case-study `<h1>` silently
  renders at body size because `text-h1` is referenced in `work/[slug].astro` but never defined
  in the `@theme` block (DSI-157) — not a wiki-documented rule, so no page needed correcting, but
  worth recording here since it is the highest-confidence finding of the run. A second
  independently-found bug, `bg-mark-plate` applied to the homepage's own project thumbnails
  instead of `bg-surface-2` (DSI-165), is exactly the misuse the wiki's
  [`--mark-plate` section](design-system.md#--mark-plate-a-ground-for-other-peoples-logos)
  already warns against for third-party marks — the rule was already correctly stated, the code
  just didn't follow it.

- 2026-09-24 — **The redesign.** The owner asked for a redesign from the reference folder plus
  six fixes. It was mocked on a Design canvas (rail and top-row hero variants, light and dark, the
  case study, the certificate viewer), revised through a dozen canvas comments, and built with
  the rail. The six fixes: covers fill their frames (`object-cover`, `coverFocus`, `image()`
  covers); the FPL case study corrected against the FPL repo and given a build-time synced
  Recent updates panel; the Fort Monroe cover replaced with `fort-monroe-cover.jpg`;
  certificates shown as images with a viewer (rendered from `private/` by
  `scripts/render-certs.py`, an owner-approved exception now in content-guardrails); tool logos
  for every tool in `images/Platforms/`; the university marks made crisp with 1x/2x/3x lossless
  output. Canvas comments added employer logos, experience cards with dialogs, course cards with
  previews, one merged certifications grid, an expandable Recognition tile with the BGS
  certificate and the paper's abstract, and the gold seam under the header.

  Found on the way: long decimal runs in logo SVG path data tripped the phone-number guard,
  fixed by rounding coordinates (the guard stays strict); the snapshot fallback silently
  rendered nothing because a path relative to `import.meta.url` points nowhere once bundled,
  fixed by importing the JSON; and the header overflowed at 768px once the nav had five
  entries, so the full nav now starts at `lg`. Pages updated: design-system, design-references,
  content-guardrails, education-and-credentials, skills, site-architecture,
  case-study-fpl-decision.
- 2026-09-24 — M5 closed; the site is launched. DSI-103 (Open Graph/Twitter tags, a `Person`
  node referenced by `@id` from each case study's `Article`, `robots.txt`) and DSI-104 (build-time
  social cards from the site's own fonts and tokens) passed on production — the LinkedIn Post
  Inspector pass found LinkedIn's own blurry 160px thumbnails and no author or date, fixed with a
  content-hashed `?v=` on every card and git-sourced `published`/`updated` dates. DSI-105: A+
  headers, zero CSP violations. DSI-106: homepage LCP was gated on bytes, so theme-paired covers
  went lazy and the mono face became a static weight-400 instance (40KB to 21KB) — the mono now
  has one weight. DSI-107: zero broken links. DSI-108: 51 gate checks against production in one
  sitting, all passing; homepage dark-mode Lighthouse reads 93–96 around the 95 line, accepted by
  the owner as noise. Pages updated: seo-and-metadata (now `built`), security-headers,
  design-system.
- 2026-09-25 — Owner polish, DSI-198/199/200. The Recognition tile's click-anywhere overlay was
  defeated by `active:scale` on its own button (a scaled element becomes the overlay's containing
  block mid-press); press feedback moved to the tile. Contact band pills gained LinkedIn and GitHub
  logos, and the copy control became an icon inside the email pill, sized to fit one row at 360px.
  Pages updated: design-system, site-architecture.
- 2026-09-25 — DSI-111: Cloudflare Web Analytics via the manual snippet, with `script-src` and
  `connect-src` widened in the same change; gate confirmed on production by the beacon's POST and a
  200 CORS preflight for the apex. The launch audits' "zero third-party requests" no longer holds.
  Pages updated (in the PR itself): security-headers, site-architecture.
- 2026-09-25 — DSI-112: command palette (Ctrl/⌘+K or `/`), 1.2KB gzipped; whole-site JavaScript
  about 13.5KB against the ~15KB budget, of which the analytics beacon is 10.1KB. Page updated (in
  the PR itself): site-architecture.
- 2026-09-25 — DSI-109: GitHub profile README published under the same content guardrails as the
  site (no self-reported Wipro figures, no client or platform names); three repos given
  descriptions and topics, six old repos archived. No page change — the profile lives outside this
  repo; recorded in docs/linear.md.
- 2026-09-26 — PRs now require an ingest: a `PreToolUse` hook blocks `gh pr create` when a branch
  changes files outside `docs/` without touching this log. Added because two fpl-app PRs merged
  without a timeline row, leaving the FPL case study's Recent Updates panel stale. Rule added to
  CLAUDE.md.
- 2026-09-26 — Search registration recorded, since it lives only in dashboards: Google Search
  Console (sitemap-0.xml read Success with 5 pages; the index lagged at "Couldn't fetch" with a
  blank Last read, which is queueing, not failure), Bing via import, and Cloudflare Crawler Hints
  for IndexNow. The homepage About and the FPL case study's STAR Result now link fpldecision.com
  instead of naming it as text, through a small `InlineLinks.astro` that renders only
  `[label](href)` inside data-file copy strings. Page updated: seo-and-metadata.
- 2026-09-26 — The FPL Recent Updates panel now rebuilds when fpl-app's timeline changes: a
  workflow in fpl-app POSTs this Worker's Workers Builds deploy hook (secret
  `PORTFOLIO_DEPLOY_HOOK` there). Found when the day's fpl-app ingest missed the last portfolio
  deploy by six minutes. Page updated: case-study-fpl-decision.
- 2026-09-27 — The FPL Decision case study gained an app showcase (DSI-208): a screen-by-screen
  tour with theme-matched screenshots, a "where the analytics fits" pipeline, and an engine ×
  screen matrix, all driven by `src/data/fpl-app.ts` through a new `showcase` schema field. It
  was designed on a Design canvas and revised through the owner's comments first. Copy was
  sourced from fpl-app's code rather than its docs, three of which are stale. New reusable
  pieces: `ThemeImage.astro`, `JumpLink.astro`. Also found that `sr-only` text inside a
  horizontal scroller escapes it unless the wrapper is `relative`. Pages updated:
  case-study-fpl-decision, design-system, site-architecture.
- 2026-09-27 — Interface review of the FPL page (better-interface). All five findings are fixed:
  short accessible names and per-screenshot dialog titles (a `label` on each shot); one
  zoom control per screenshot instead of an `aria-hidden` duplicate; the Effective ownership
  lane item now names the Leagues screen; off-scale sizes moved onto the scale plus a new
  `text-h3-display` token; JumpLink matches the page's 100ms timing and 0.97 press feedback.
  Page updated: design-system.
- 2026-09-27 — Site-wide interface review (better-interface) across `/`, `/resume/`, `/404` and
  the other two case studies. Seven findings, all fixed:
  - The nav's current state no longer relies on colour alone.
  - The email tooltip is no longer clipped at the viewport edge.
  - The credentials tooltip, which a tap could not open, is replaced by visible text.
  - The palette input has a focus indicator.
  - Theme switches snap instead of smearing.
  - The About heading's number is hidden from screen readers.
  - The palette's empty state names the query.

  Page updated: design-system.
- 2026-09-27 — Animation review (review-animations): six fixes. Presses and tooltip settles
  were dead transitions under Tailwind 4 (`transform` listed, but `scale`/`translate` set), so
  the lists now name those properties, across 11 files. The command palette no longer animates,
  since it is keyboard-triggered. `.t-disclosure` uses transitions, not keyframes. Reduced
  motion drops movement but keeps fades. The copy button presses to 0.97. The theme-switch
  class is cleared by a timer. Page updated: design-system.
- 2026-09-28 — Closed Linear issues are now archived, run from fpl-app's
  `scripts/linear-archive.ts`, which sweeps the whole workspace to stay under the free plan's
  250-issue cap. This project's Done issues went in the first sweep. `/linear-sync` now lists
  with `includeArchived`, since without it every Shipped row reads as drift, and
  `docs/linear.md` records where the pre-archive export lives (fpl-app's gitignored
  `linear-export/`, deliberately not committed here). No wiki page changed.
- 2026-10-01 — Apex submitted to the HSTS preload list (DSI-201 closed). hstspreload.org
  reported eligible with no errors, then "pending submission" after the owner submitted.
  `deployment-domain.md` gains an HSTS preload section: what is now binding (every subdomain
  must serve HTTPS, keep the header's `preload`) and where to re-check. `linear.md` moves the
  item from Open to Shipped. Page updated: deployment-domain.
- 2026-10-20 — Google Machine Learning Crash Course (11 badges, 8 Sep – 20 Oct 2026) added as a
  studied-not-applied credential: a text-only card linking his public profile (g.dev/deepayansinha; lists 10 badges against the
  vault's 11, so no module count is shown), a skills item, and a resume certifications line. Wording is
  "completed", never applied; note content stays unpublished. Pages updated:
  education-and-credentials, skills.
- 2026-10-20 — Fort Monroe case study: the mis-migrated benchmark catch is now worded as surfacing
  after the engagement, not before delivery (owner correction). Page updated: case-study-fort-monroe.
- 2026-10-20 — ML Crash Course card gains the Neural networks badge artwork from the public Google profile (gstatic badge SVG rasterised to a 360px PNG, because check-dist rejects the SVG's inline <style>). Page updated: education-and-credentials.
- 2026-10-20 — ML Crash Course filed after the fact as DSI-220 (PRs #19, #20, #21) and added to `linear.md`'s Shipped table. The private vault snapshot gained the vault's updated `deepayan-sinha.md` and `job-search-brief.md` and a new `machine-learning-fundamentals.md`; manifest hashes refreshed. No wiki page changed.
- 2026-11-06 — Planning agents added under `.claude/agents/` (wiki, history and code retrievers, plus a planner) with a `/plan-build` skill that runs them. They restate CLAUDE.md and the content guardrails rather than holding any rule of their own, so a rule change goes to those pages first. Rule recorded in CLAUDE.md. No wiki page changed; manifest unchanged (no source files processed).
- 2026-11-09 — Research section added (DSI-222): two co-authored Apart Research sprint reports, *Quiet Suppression* (AI Collusion Research Sprint, Oct 2026) and *Laundered Consensus* (Swarm Alignment Sprint, Nov 2026), each with its own case-study page, listed in a new homepage section between Selected work and Experience. The `work` collection gains `section` (`work` or `research`) and a third `claimScope`, `team-research`, with its own footnote; `WorkGrid` takes a `section` prop. Owner decisions: two pages not one, a separate section, co-authors named (both are public authors and posted about the sprints with him tagged), covers taken from the companion sites, reports linked not rehosted, no Experience role. Skills gain LLM evaluation and model fine-tuning; the resume gains a Research section. New guardrails section "Co-authored research". A third sprint is filed as DSI-223, blocked until it is public. Pages updated: content-guardrails, site-architecture, skills, index. New page: research-sprints. Manifest unchanged (no file under `docs/sources/` or `private/` processed).
- 2026-11-09 — Toolkit gains six AI entries from the research sprints, with owner-supplied logos: Modal, Claude Console, Google AI Studio, OpenRouter, Ollama and Model fine-tuning (a generic badge, like Prompt engineering). Model fine-tuning moved from the Product chips to the toolkit so it is not listed twice. All six ship as 128px PNGs, the Modal and OpenRouter lockups cropped to their marks; the two supplied SVGs would fail the dist guard (a `<style>` block, integer path coordinates). The two research case-study stacks name the APIs each sprint used. Page updated: skills.
- 2026-11-09 — Recognition tile retired (owner request). The ICPAT-19 paper moved to the Research section as a full-width tile with its abstract shown; Beta Gamma Sigma moved to Credentials as a card directly under the William & Mary degree, its certificate opening the usual viewer. The Research heading became generic ("Research and publications") instead of naming AI safety. Fort Monroe went from a `tall` tile to an ordinary one so the work grid still tiles. The disclosure pattern (`disclosure.js`, `.t-disclosure`) was deleted with its only user. Pages updated: education-and-credentials, site-architecture, design-system, research-sprints.
- 2026-11-09 — DSI-222 shipped in PR #24 (merged and verified live the same day): `linear.md` moves it from Open to Shipped. DSI-223, the third sprint, stays blocked. No wiki page changed.
- 2026-11-13 — Design audit applied (design-system.md, new "Design audit" section): a filled "Get in touch" in the identity rail, the email pill at 44px, a solid sticky header with no backdrop blur, off-scale radii moved onto the tokens, and the certificates and tools lists collapsed into a native `Collapsible` with a data-built summary tile. 12-13px text checked on a phone window and left alone. No guardrail changed.
- 2026-11-19 — Agent setup landed on `chore/agent-setup` (tooling only: no page, copy, guardrail or data changed, and no wiki topic page). A root `AGENTS.md` and two `CLAUDE.md` sections ("Agents" and "Decisions and learning") set the lanes (agents other than Claude may not edit `profile.ts`, `headers.template`, `theme-init.js`, `docs/`, `.claude/` or `private/`, and never write copy), the never-open list and the content rules agents restate. `.claude/agents/` gains `worker` and `reviewer` (the reviewer checks changes against `content-guardrails.md` and runs the build guards). `scripts/agents/` holds a status helper, a trimmed harness and a decision-register helper with 131 tests. `.claude/settings.json` gains SessionStart and Stop hooks that run the digest, the status check and the log scan; each is silent without the local register. `.gitignore` ignores `plans-private/`, where briefs, handoffs and the register stay local because the repo is public.
- 2026-11-19 — Third research entry drafted (DSI-223, branch `content/epistemics-sprint`, not merged): *Phantom Witnesses* (AI x Epistemics Sprint, 13–15 Nov 2026) at `/work/phantom-witnesses/`, `order: 6`, `team-research`; homepage lead and resume say three sprints. The report has no Author Contributions section, so the owner chose (2026-11-19) to draft from the companion site's team-page lines, recorded in research-sprints.md. Decision (Claude): the page never uses the words "Author Contributions"; it cites the LLM usage statement instead. DSI-223 stays open in Linear and docs/linear.md until the owner reviews and merges. Also: the ICPAT-19 paper tile is now a half-width card with a three-line abstract that opens a Dialog (full abstract and ResearchGate link), like Experience (owner request); `WorkGrid.astro` now filters on `(data.section ?? 'work') === section`, because the dev server's content store came back without the schema default for the three older entries and the Selected work grid rendered empty in dev (the production build was unaffected).
- 2026-11-20 — DSI-223 closed after PR #28 merged: `linear.md` moves it from Open to Shipped. The Phantom Witnesses page is live; the role follows the companion site's team-page lines because the report has no Author Contributions section (see research-sprints.md).
- 2026-11-20 — Agent setup dry run (local ticket T01, no tracked file changed beyond this line): planner, worker and reviewer ran once on a draft of descriptive alt text for the six case-study covers. The reviewer passed all seven checks; the main session recomputed the six character counts. The planner caught two ambiguities in the ticket (output path, seven cover files for six rows), fixed before the worker started. The draft is not applied: it needs a schema and template change and the owner's review. Open note: the FPL alt says "homepage", which is inferred from the screenshot.
- 2026-11-20 — Aha! AI Builder Day credential (DSI-224, branch `content/aha-builder-day`): the owner decided to publish the honorable mention (category *Most innovative user interface*, confirmed by the owner) as one certificate card and one resume line, not a case study. New "Competitions" section in the guardrails: say "honorable mention", never "won" or "prize"; the entry may be named and called a team of three; no teammate names, no role copy; pre-window prototype, support ticket, equipment failure and the LinkedIn short link are not published. The 2026-09-24 image exception is extended to this certificate, after an eye review of the render. The research "no ranking" row is reworded rather than deleted: its old reason ("outcomes are not known") went stale, so it now says a result is published only when the owner clears it and a public source can be cited; one sprint's result is held back and tracked in Linear (DSI-225), with no figure, entry count or reviewer text written anywhere in the repo. Snapshot `private/sources/mba-brain/` refreshed with four files (`deepayan-sinha.md`, `job-search-brief.md`, `machine-learning-fundamentals.md`, new `tabshare-aha-builder-day.md`; manifest updated, other vault pages deliberately not copied) and the certificate PDF copied to `private/Certificates/`. Certificate count corrected to eleven in `site-architecture.md` (it said nine; the data held ten). Page updated: content-guardrails, education-and-credentials, research-sprints, site-architecture.
- 2026-11-21 — DSI-224 closed after PR #31 merged: `linear.md` moves it from Open to Shipped, and DSI-225 (a held research-sprint result line) is listed under Open as Blocked, gated on the guardrails row rather than restating it. The AI Application Builder card is live on the homepage. Page updated: none.
- 2026-11-20 — Aha! Builder added to the toolkit's AI group (`src/data/tools.ts`, owner's call): the AI app builder the Aha! AI Builder Day entry was built in, so it is applied use. The supplied logo was opaque on white; white was converted to alpha and the mark capped at 128px as `src/assets/tools/aha-builder.png`, shown on the fixed mark plate like the others. Page updated: skills.
- 2026-11-20 — Proof strip: the "4 in 7 wks, consulting deliverables" tile is replaced by "3, co-authored research reports" (owner's call, `src/data/profile.ts`); the other three tiles are unchanged. Reasoning and the accepted repeat with the Research section's intro are in profile.md. Page updated: profile.
- 2026-11-20 — Proof strip, second pass (owner's call): the research tile counts four, the three Apart reports plus the ICPAT-19 paper, labelled "co-authored research papers & reports"; the 226 tile now reads "client survey responses, questionnaire to findings". The paper's co-authorship is the owner's statement: the Google Scholar page returned a bot check and no author list is recorded, so none is published. Page updated: profile, education-and-credentials.
- 2026-11-20 — ICPAT-19 paper co-authorship confirmed from the owner's screenshot of its Google Scholar entry: five authors, Deepayan fourth; co-authors left unnamed (no rule yet covers naming them). Replaces the earlier "owner's statement, author list not recorded" wording. Page updated: profile, education-and-credentials.
- 2026-11-22 — DSI-225 reconciled by the weekly drift check: Linear had it Done (2026-11-21) while `linear.md` still listed it Open as Blocked. Moved to Shipped. The issue carries no comment recording the decision, so the row says only that it was decided; the owner's verdict on the result line is not written here. Page updated: none.
- [claude] project-brain adopted: modules agents (equal model), claims, map; antigravity set co-equal; AGENTS.md top section and GEMINI.md rewritten for equal agents; CLAUDE.md trimmed to under 200 lines
- 2026-12-17 — FPL Recent updates panel stuck on 9 Nov: `parseTimeline` required three table cells and silently dropped fpl-app's two-cell 2026-11-20 row. Parser now needs only date plus one text cell, tolerates date suffixes, and warns at build time on any unparsed dated line. The rebuild hook was not at fault (already documented). Page updated: case-study-fpl-decision.
- 2026-12-27 — DSI-225 row in `linear.md` corrected (weekly drift check, fix approved by the owner): the issue description does record the decision, so the row now says the result line is held and not published for now. Supersedes the 2026-11-22 entry's note that nothing on the issue recorded it. Page updated: none.

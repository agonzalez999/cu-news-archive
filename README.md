# CU News (latest.html) — update procedure

Built Dec 13, 2026 at Anthony's word ("Go"; then "CU News?"; nav placement confirmed by Anthony).
File: `latest.html` in the canonical site source. Nav label, page title, and heading: **CU News**.
Nav position: after Blog, before Updates (Blog → CU News → Updates → FAQ → I.T. → Ask Sparky),
uniform on all 69 nav pages, `aria-current="page"` on latest.html itself.
Builder: `build.py` in this folder (idempotent; regenerates latest.html and re-applies
nav/brain/footer/homepage/blog wiring). Verifier: `verify.py`. Brain routing tests: `test_brain.js`.

## Adding an entry (daily 7 AM CU News job publishes; Anthony authorized Dec 13, 2026)

**Anthony tasked the daily update himself** (Dec 13, 2026: "Task the news page update daily
7 am find more outlet sources we need graphics too"), so the 7 AM `cu-news-daily-update` job
researches, adds, and publishes the day's entries without waiting for a fresh go each morning.
That authorization covers CU News entries and their real photographs only — nothing beyond
them. Any other refresh or restructuring still waits for Anthony's word, and the daily 8 AM
Academy/hardware/accessories check only *proposes*.

1. Research real news only. Primary source first (company / university / agency / journal
   announcement), reputable reporting second. No invented items, numbers, or dates.
2. Classify honestly: **Confirmed** (announced/documented/peer-reviewed), **Reported**
   (credible reporting, not officially confirmed), or **Forecast** (projection, not a result).
   Signed-but-not-closed deals and groundbreakings-not-production must say so.
3. Voice: CU voice, Synthetic Intelligence terminology (preserve "AI" only in proper names,
   regulatory/third-party wording, and quoted titles). 2–3 sentence summary, honest limits.
4. Add the entry to the `COMPUTERS` or `ACADEMICS` list at the **top** of its section in
   `build.py` (newest first): `(date_label, iso_date, status, headline, summary_html,
   source_name, source_url)`. Source URL must be the exact URL returned by search/research —
   never guessed or reconstructed. Research starts from the vetted roster in
   `SOURCES.md` (this folder; abridged version published on the page as "Sources we
   watch") — primary feeds first, then trade/technical, then science; cross-check
   numbers in a second source or label the entry Reported.
4b. **Real photographs per entry (Anthony, Dec 13, 2026: "I meant real pictures they
   exist we just have to seek").** Every entry carries a REAL photograph in `news-art/` —
   never generated/line art, never outlet news photos without a license, never hotlinked.
   Seek in order: Wikimedia Commons, NASA, U.S. government (ed.gov, DOL, DOE, national labs),
   university/vendor press kits with clear reuse terms, Openverse. Accept only CC0, CC BY,
   CC BY-SA, or public domain; check the license on the file page itself. If no usable photo
   of the exact subject exists, use a real related photo (lab, wafer, cleanroom, classroom).
   Download it, resize/crop locally (entry thumbs 640×400, banners 1200×300, hero 1200×420,
   JPEG quality ~82), save under `news-art/`, write descriptive alt text, and register
   headline → (file, alt text, credit line) in `ART` in `build.py`. The credit line
   ("Photo: <photographer>, <license>, via Wikimedia Commons", linked to the source file
   page) renders under every image. Record every image — source URL, license, attribution —
   in `IMAGE-CREDITS.md` in this folder. Section pool photos follow the same rule; the masthead is the branding exception below.
4c. **New photo every story, never reused (Anthony, Dec 22, 2026: "I've seen the same
   photos before we need new ones daily").** Every new entry gets a real licensed
   photograph that has NEVER been used before on CU News — not the same file, not a
   copy under a new name, not the same source image re-cropped. Before publishing,
   check each new photo against the full archive: its source file/URL must not appear
   in build.py ART, SECTION_POOLS, or IMAGE-CREDITS.md, and its file hash must not
   match any existing news-art/ file. If the only usable photo is one already used,
   keep seeking (related subject, different angle) — never reuse to fill the slot.
5. Re-run `python3 build.py`, then `python3 verify.py` and `node test_brain.js`.
   All must pass: exactly 1 distinct normalized nav, all staged files parse,
   stage == canonical, manifest MD5s verify.
6. Upload staged files from `hidden_files/publish-latest-neocities/` via signed-in desktop
   Chrome (Neocities dashboard), in batches of at most 64 files (see BATCHES.txt there),
   then MD5-verify every file live (cache-busted, sequential with pauses — Neocities
   rate-limits parallel sweeps with 403s), then close the task tabs.
7. Archive: entries are never deleted to make room; older entries simply sit lower.
   If a section grows unwieldy (roughly 25+ entries), propose an archive split to Anthony
   before restructuring. After each daily update, refresh
   `~/workspace/your_files/cu-news-archive.zip` (latest.html, archive.json, news-art/,
   README.md, SOURCES.md, IMAGE-CREDITS.md) and send it to Anthony with the report — he uploads it to
   his Atomic Drive (3 GB) himself ("I will handle the uploads," Dec 13, 2026); do not
   attempt to access Atomic Drive.

## Monthly tie-in

The Bench Letter (newsletter.html, monthly, first Tuesday) draws its news picks from the
month's CU News entries. When drafting an issue, scan the entries dated since the last issue
and pick the best one or two; link back to latest.html.

## Page invariants (do not regress)

- Black text backgrounds (`section.tool>h1/h2/p` and `.panel` solid `#000`), no bright links
  (muted slate `#A9BCCB`, dim volt underline; chips/buttons toned via `cu-toned-links`,
  preserved in `build.py` — regenerating must never regress it).
- **Breaking-news ticker — CU News page ONLY (Anthony, Dec 26, 2026).** Volt/black strip
  under the CU News heading (`#cuBreaking`, `BREAKING_TICKER` in `build.py`, emitted into
  `main` right after the `<h1>`). Headlines **auto-derive at runtime** from the page's own
  `.cu-news-entry[data-date]` `h3` elements — newest date first, topping up from the prior
  date when the newest day has fewer than 5 headlines, capped at 12 — so the daily 7 AM
  rebuild keeps it current with **no extra step and no baked headlines**. Pause on
  hover/focus/touch plus a pause button; `prefers-reduced-motion` shows a static wrapped
  list. 7 AM builds must preserve the block exactly (it is in `build.py`, so regenerating
  keeps it); never copy it to any other page, and never confuse it with the stock ticker
  (removed from latest.html Dec 26, 2026; stock ticker lives only on the CU Home pages).
- Graphics: permanent generated newsroom masthead (branding only) + daily-rotating
  Computers/Academics section photos + one REAL licensed photograph per entry
  (`news-art/`, Wikimedia Commons CC0/CC BY/CC BY-SA/public domain, credited on-page and in
  `IMAGE-CREDITS.md`; never generated news imagery, never unlicensed outlet photos, never hotlinked);
  "Sources we watch" panel lists the roster.
- Standard shell/nav (incl. I.T.), chip style, nav-top, copy/paste fix, Ask Sparky brain.
- Nav wraps gracefully at ≤1150px (`cu-news-nav-wrap` style) rather than crowding or
  dropping items; mobile column menu unchanged.
- Ask Sparky taught "CU News" on all brain pages (routing rule before the newsletter rule;
  BRAIN_SYSTEM sentence). Footer CU News link on all brain pages; homepage panel;
  Blog (hardware.html) topic-chip cross-link.
- No diamond clause, no family nicknames, no invented counts anywhere on the page.

## Searchable archive + GitHub (Anthony, Dec 14, 2026)

Anthony: "upload archive to GitHub so it can be a searchable archive with ask sparky ai
on news page too help with research."

- Structured data: `archive.json` in this folder (schema `cu-news-archive/1`), generated
  by `build.py` from the COMPUTERS/ACADEMICS lists + ART — never hand-edit it; add the
  entry in `build.py` and re-run. Fields per entry: date, date_label, section, headline,
  summary (plain text), source, source_url, status, status_category
  (confirmed/reported/forecast), image, image_alt, credit, credit_url.
- Daily 7 AM job: after adding entries and re-running `build.py`, ALSO push the updated
  `archive.json`, `latest.html` snapshot, `README.md`, `SOURCES.md`, `IMAGE-CREDITS.md`
  to the public GitHub repo `agonzalez999/cu-news-archive`
  (https://github.com/agonzalez999/cu-news-archive) via the GitHub connector
  (`github push-files`, batches ≤30 files; each batch is an Anthony allow tap).
  Binary photos cannot go through the connector's text-only push — they live on the
  site under `news-art/` and in Anthony's Atomic Drive zip; the repo records their
  paths, alt text, and credits in archive.json / IMAGE-CREDITS.md.
- Page search: `#cu-news-search` on latest.html — word-by-word, any order,
  punctuation/accent-insensitive, section + status filters, instant count; entries are
  server-rendered HTML (SEO/no-JS fallback) with the same archive embedded as JSON.
- Ask Sparky research help: brain rule on all brain pages answers archive questions
  from exact entries, suggests primary sources + watch-list outlets, distinguishes
  confirmed/reported/forecast, never invents news. News-page drawer chips:
  "What happened with TSMC?", "Search the CU News archive", "Help me research a
  news topic", "What is confirmed vs forecast on CU News?".

## Compact cards + coverage overhaul (Anthony, Dec 14, 2026)

Anthony: "Computers needs to cover what we have in academy examples gaming software
all topics yeah academia is slow so don't stay local go global even if it needs to
translated to save space we can do picture headline the credits and read more button
with direct link to story site"

- **Compact card format:** each entry displays ONLY real photo + headline + credit
  line (under the photo) + small date/section/status line + source name + a
  summary on the card, then a **Read the full story** button linking DIRECTLY to the story site (exact source URL,
  `target="_blank"`). The 2–3 sentence summary is no longer displayed on the page;
  it is still written for every entry and kept in `archive.json` + `data-search`
  so page search and Ask Sparky research keep working. Never skip writing it.
- **Computers coverage = Academy topics:** hardware, software, gaming, SI,
  robotics & drones, data entry/office tech, education technology, health
  computing, foundations/theory, cybersecurity, programming, networking. Gaming
  and software are explicitly in — a day with only chips is a narrow day.
- **Academics goes global:** worldwide education news (UNESCO, OECD, World Bank,
  THE, University World News, PIE News, national ministries). Alabama stays
  included, not exclusive. Non-English sources welcome: headline translated to
  English, original language + outlet country noted in the source line,
  Read more direct to the original story. See SOURCES.md global roster.
- Search panel stays at the bottom under Sources we watch. Black backgrounds,
  muted links, Read more button toned volt like site chips.
- **Two scrolling windows (Anthony, Dec 14, 2026):** Computers left, Academics
  right, each column its own vertically scrolling window
  (`height:min(78vh,860px)`, sticky section header inside the scroll area,
  muted scrollbar). At ≤900px the columns stack (Computers first), each window
  `height:min(70vh,640px)`. Regeneration via build.py preserves this; search
  filtering works across both windows (hidden cards collapse).
- **Wide layout (Anthony, Dec 14, 2026):** the page fills the laptop screen —
  `section.tool` max-width `min(1600px,98vw)` so the two windows flex wide;
  text panels (lead, standards, sources, search) capped at 1200px (lead
  1100px) for readable lines. Cards scale up: photo flex `min(340px,42%)`,
  headline `clamp(20px,1.5vw,24px)`. Mobile ≤900px unchanged stacking.

## Newsroom masthead + daily section photos (Anthony, Dec 14, 2026)

Anthony: "The main photos underneath computers and academics need to change daily
and for the main picture on the top of the page that always stays we need it like
the courses page a live newsroom cu on the wall windows showing the city give me
a feeling of dang this is a legitimate site for breaking news"

- **Permanent masthead:** `news-art/newsroom-hero.jpg` (1600×686) at the top of
  latest.html, always stays — generated CU branding art (live newsroom at night,
  CU / COMPUTERS UNLIMITED wall sign, city windows, monitor desks, navy/black +
  volt). It is the ONLY generated image on the page and illustrates no story;
  Editorial standards says so. Never rotate or replace it without Anthony's word.
- **Daily section photos:** the main photo under the Computers header and under
  the Academics header rotates daily from `SECTION_POOLS` in build.py
  (Computers 12, Academics 8 real licensed photographs, credits in
  IMAGE-CREDITS.md). Pick is deterministic: day-of-year (America/Chicago)
  modulo pool size, computed at regeneration — the 7 AM daily job changes both
  automatically just by re-running build.py. Banners render 4:1
  (`aspect-ratio:4/1;object-fit:cover`) so any pool photo fits the window.
- To grow a pool: add a real licensed photo to news-art/ (1200×300 crop),
  append (file, alt, credit) to the pool in build.py, document it in
  IMAGE-CREDITS.md, upload the new image with latest.html.

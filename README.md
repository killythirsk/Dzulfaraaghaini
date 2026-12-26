# Dzulfaraaghaini — author site

A static site: plain HTML, one CSS file, one small JS file, no build step,
no CMS. Every page works if you just double-click it and open it in a
browser — no server required, locally or once it's live.

**Working with an AI on this project?** Point it at `AI-HANDOFF.md` first —
it has the full technical and story context so you don't have to re-explain
the project from scratch each time.

## Where things stand

Nine books are live. The first four: *The Sword of Valeria* (Case 0000) — real cover,
synopsis, a full cast of 10 characters, an 8-image scene gallery, and
working "View on Google Books" / "Read on Royal Road" links — *The Ledger
of a Single Sweetness* (Case 4099) — real cover, synopsis, a full cast of
28 characters, a 19-image scene gallery, a confirmed page count (99) and
genre, and a working "View on Google Books" link — *The Stolen Prince
War* (Case 0157) — real cover, synopsis, a full cast of 35 characters, a
19-image scene gallery, a confirmed page count (96), and a working "View
on Google Books" link — and *The Iron Stiletto War* (Case 4417) — real
cover, synopsis, a full cast of 13 characters, a 4-image
scene gallery, and a working "View on Google Books" link, and a confirmed page count (109). Five more are live but not described in detail here: *The Vessel of the Betrayed Host* (Case 4420), *The Vessel
of Unmediated Grace* (Case 4555), *The Heavenly Thunder-Serpent* (Case
4438 — real cover, synopsis, a full cast of 19 characters, a 15-image scene
gallery, a working "View on Google Books" link and a confirmed page count of 82) and *The Decree of Luminescence* (Case 2365 — real cover, a full cast of 24 characters, a 15-image scene gallery, 15 records, a working "View on Google Books" link and a confirmed page count of 88 and a genre of Fiction / Fantasy / Historical) and *The Second Hand* (Case 1153 — real cover, a full cast of 19 subjects, 13 records, a working "Read on Google Books" link, 77 pages, genre Fiction / Fantasy / Epic and a synopsis). Seventeen further books, 0156 (*The Purging of Charsianon*), 0188, 2140, 3115,
0000B, 2231 (*The Stone of the Clean Hand*, with 58 subjects and 14 records), 0247 (*The Tear of the Dragon*, with 17 subjects and 11 records) and 1268
(*Independent Observation*, with 11 subjects, 15 records and a cover), 0202 (*Fossa*, with 26 subjects of its own and 10 records) and 3001
(*The Uncounted Dinar*, with 13 subjects and a cover) 4181 (*The Sable Skin*, with 54 subjects, 15 records, a cover and a gazetteer) 0277 (*The Uncounted Variable*, with 21 subjects, 15 records and a cover) 0113 (*The Dog Is Not in It*, with 42 subjects, a cover and a description) 0233 (*Only a Little*, with 44 subjects, 14 records and a cover) 3312 (*The Unclouded*, with 34 subjects, a catalyst record, a cover and a gazetteer) 0333 (*The Choir Beyond the Last Lamp*, with 42 subjects, 15 records and a cover) and 4467 (*The Mouthless Knight*, with 48 subjects, 15 records and a cover), are
marked coming-soon but already carry character rosters, and three
more (3887, 4442, 2114) are cover-only coming-soon entries. The
Lore glossary has eight entries: Cultivator (listing every Envoy) and
Catalyst (listing every Catalyst), each built automatically from the
books' own data, plus three religions — the Faith of Ardwen, the
Threefold Crown, and the Decree of Luminescence — under their own
Religion heading, and nineteen gazetteers (maps, each with a note on every place) —
Illumaria, shared by Cases 2365 and 4555, the Iron Stiletto War
(Case 4417), the Vessel of the Betrayed Host (Case 4420), the Sable Skin (Case 4181)
and fifteen more added with Case 0000B's last subject — which live on their own Gazetteers page (`gazetteers.html`, reached from the Archive and the home page; searchable, filterable by case, 24 shown at a time), so the Archive stays a short glossary however many cases add a map; a case page links to its map. Every page's footer shows when the site was last built
(GMT+7), stamped automatically each time `tools/build_site.py` runs. Images
enlarge on click, and you can step between them without closing the view;
a book's Scenes gallery (when it has one) slides sideways, its Characters
list scrolls normally. Images are protected against casual saving (right-click
and dragging are blocked, and full-size files aren't linked directly) — a
deterrent, not a lock: anything a browser can display can still be captured.

Still open:
- Nine of "more than a dozen" novels are live — more can be added the
  same way these were.

## Making changes

**The HTML pages are generated, not hand-written.** `tools/build_site.py`
holds all the page content — including each book's own characters and
scenes, nested right inside that book's entry — and produces every
`.html` file when run:

```
cd tools
python3 build_site.py
```

Run it from inside the `tools/` folder specifically — it figures out
where the rest of the project lives relative to its own location, and
running a copy of it from somewhere else will write files to the wrong
place.

Edit the content inside the script (a character's bio, a synopsis, nav
labels, whatever), then re-run it — don't edit the `.html` files directly,
since the next regeneration will overwrite those edits. If you don't have
a way to run Python, hand-editing the HTML files is still possible (it's
plain HTML), just know the script will be out of sync afterward.

## Folder structure

```
author-site/
├── index.html          Homepage
├── cases.html           All cases (books.html is a redirect stub)
├── subjects.html         Every subject (characters.html is a redirect stub)
├── principals.html       The recurring principal figures, one card each
├── records.html          Every record (scenes.html is a redirect stub)
├── timeline.html         The cases in fifty-year bands, each with its cover (from the TIMELINE list in build_site.py)
├── archive.html          Glossary of setting terms/systems (lore.html is a redirect stub)
├── gazetteers.html       Every gazetteer (map) as a searchable thumbnail list, filterable by case
├── about.html             Biography
├── contact.html
├── AI-HANDOFF.md          Full context for an AI continuing this project
├── css/style.css        The only stylesheet — see "Customizing" below
├── js/site.js             Lightbox, scene slider, scroll animation
├── js/search.js           Site-wide search page logic (hand-written)
├── js/search-index.js     Search data, generated by the build script (do not edit)
├── search.html            Site-wide search (generated)
├── images/
│   ├── covers/           Book cover art
│   ├── characters/        Character portraits (full + small "-thumb" size)
│   ├── scenes/             Gallery art (full + smaller "-grid" size)
│   └── backgrounds/       Optional hero background images (unused so far)
├── cases/                One page per case
├── books/ characters/ lore/   Redirect stubs only (old addresses; see the 2026-11-03 entry)
├── archive/               One page per glossary term
├── subjects/              One page per subject (character), across every case
├── records/                One page per record (scene), 212 so far; the share target for a record
├── sitemap.xml / robots.txt   Generated by the build; see "Link previews" below
├── tools/build_site.py     The generator — see "Making changes" above
└── assets/                 favicon.svg / favicon.ico
```

Note on images: everything you upload gets resized and re-compressed
before it's used (originals often run several MB; site copies run well
under 1MB) so the site stays fast. Keep your original files somewhere of
your own — they aren't kept in this project.

## Adding a new book, character, or lore entry

Open `tools/build_site.py`. Books live in the `BOOKS` list near the top —
each book is its own entry with its own nested `"characters"` and
`"scenes"` lists right inside it (a character or scene belongs to one
book, not to the whole site). To add a new book, copy the shape of an
existing entry in `BOOKS`, including its own character/scene lists. To add
a character or scene to a book that already exists, add an entry to that
specific book's `"characters"` or `"scenes"` list. Lore terms are
separate — they live in their own `LORE` list, since they're meant to
apply across books. Regenerate afterward; every page, and every link
between pages, gets created automatically — you don't need to touch any
HTML by hand.

For images: drop the new cover/portrait/scene file into the matching
`images/` subfolder first (resized per the note above), then reference its
filename in the script entry.

## Updating navigation

The header and footer repeat at the top and bottom of every generated
page, but since they're produced by one function in `build_site.py`
(`header_html` / `footer_html`), changing the nav means editing that one
function and regenerating — not hunting through every file by hand.

## Customizing colors and fonts

Everything visual is controlled from the top of `css/style.css`, in the
`:root { ... }` block. Change a color there and it updates everywhere it's
used. The palette is deliberately cool/grey rather than warm parchment, so
illustrated covers with warm, aged-paper tones (like all four current
ones) read as distinct objects against the page instead of blending into it —
keep that contrast in mind if you retheme it later. The site loads one
Google Font (Fraunces, for headings only) and uses your system fonts for
body text; the link is in the `<head>` of every page if you'd rather
remove it and go fully dependency-free.

## Previewing locally

Just open `index.html` in a browser. Every link and asset uses a relative
path, so this works identically whether you're opening the file directly,
serving it locally, or viewing it live on the web.

## Deploying to GitHub Pages

1. Create a repository named exactly `<your-username>.github.io`.
2. Upload the **contents** of this folder — `index.html`, `css/`,
   `images/`, `books/`, `lore/`, `characters/`, `js/`, `tools/`, etc. —
   directly into the root of that repository. **Not** this folder nested
   one level deeper.
   - If you're using GitHub's "Add file → Upload files" button in the
     browser: drag in the individual top-level files and folders so they
     land side by side at the repo root. Dragging a single outer folder
     that contains all of these is what causes things to end up nested one
     level too deep and not load.
   - After uploading, open the repo on GitHub.com and confirm `index.html`
     and the `css` folder are sitting at the same level — if you see an
     extra folder wrapping everything, open it and move its contents up to
     the repo root instead.
3. GitHub Pages usually turns itself on automatically for a repo named this
   way. If it doesn't, go to the repo's Settings → Pages and set the source
   to the main branch, root folder.
4. The site will be live at `https://<your-username>.github.io`.

A `.nojekyll` file is already included at the root — it tells GitHub Pages
to serve the files exactly as they are, skipping its default Jekyll
processing, which this site doesn't need.

## Moving to Cloudflare Pages later

Nothing about this structure is GitHub-specific, so the move is just a
hosting change: connect this same repository to Cloudflare Pages, leave the
build command empty, and set the output directory to the repo root. No
files need to move or change.

## Change Log

One entry per part: `[PENDING] Part NNNN` while it exists only in a slave's zip, `[MERGED]` once the master has appended it.

### [MERGED] Part 3115 — Case 3115, *The Listening Water*: 24-character roster

Added:
- `characters/` — 24 pages: cao, chunhui, duan, huairen, huaiyu, jian, meilan, mingxuan, observer-471, peizhi, rao, suyin, the-custodian, the-herald, the-kitchen-boy, the-listening-water, the-physician, the-scribes-apprentice, the-soldier-who-killed-huaiyu, the-under-steward, xiaobao, yancheng, yanshuis-third-son, zhuo
- `images/characters/` — 48 files: a portrait and a `-thumb` for each of those 24 slugs

Edited (re-applied to master's own copies; nothing overwritten from the part):
- `tools/build_site.py` — Case 3115's `BOOKS` entry replaced (catalyst *The Listening Water*, envoy Observer 471 "the Salt-Root Woman", 24 characters; `pages`, `genre`, `synopsis_html` and `status` untouched, so the book stays coming-soon); one sentence added to the Cultivator lore text and one to the Catalyst lore text
- `books/3115.html`, `index.html`, `lore/cultivator.html`, `lore/catalyst.html` — regenerated from the script
- `AI-HANDOFF.md` — the slave's 3115 notes carried in (Book write-up in §6, open-items bullet in §7, merge note in §8); site-map character total, lore-roster paragraph and merge labels updated to match
- `README.md` — this entry
- every other page — footer "Site last built" stamp only

Totals: cases 12 -> 12, characters 132 -> 156, scenes 90 -> 90. A recount from the merged site gives the same figures.

Merged: 2026-09-30, 04:36PM GMT+7 - as logged, except: (1) this part's README carried no `[PENDING] Part 3115` entry (first run of the change-log process), so the log was taken from the 3115 write-up in the part's own `AI-HANDOFF.md`, on the author's instruction; (2) that write-up itemises only the generated pages, not `tools/build_site.py`, `AI-HANDOFF.md`, `README.md` or the footer stamp; (3) its "existing 107 characters" was stale (the part was built on 105, master held 132) and reads 132 in master's copy, with the slug-collision check re-run against those 132 (none).

### [MERGED] Part 4438 — Case 4438, *The Heavenly Thunder-Serpent*, plus Cases 0000B and 2114 and a new Case 4420 cover

Added:
- `books/4438.html`, `books/0000b.html`, `books/2114.html` — new book pages
- `characters/` — 19 pages: yue, yongkang-emperor, physician-kao, zheng-kui, zhou-xuan, du-heng, elder-peng, fu-baishi, meng-kuo, sun-lin, mei-suwen, kang-yi, ren-duo, the-heavenly-thunder-serpent, wan-er, pei-rong, yun-wei, master-bai, zhuo-sheng
- `images/characters/` — 38 files: a sheet and a `-thumb` for each of those 19 slugs
- `images/scenes/` — 30 files: a full image and a `-grid` for each of 15 scenes
- `images/covers/` — `4438.jpg`, `0000b.jpg`, `2114.jpg`

Edited:
- `images/covers/4420.jpg` — replaced with the new cover (same name, same 900x1350)
- `tools/build_site.py` — Case 4438's `BOOKS` entry added after 4555 (catalyst, envoy Observer 403, 19 characters, 15 scenes, Google Books link; `pages` left as the placeholder); `0000b` and `2114` stubs appended after 4442; `HOME_SCENES` gained `the-solstice-ascension`; one sentence each added to the Cultivator and Catalyst lore prose
- `books.html`, `index.html`, `lore/cultivator.html`, `lore/catalyst.html` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 4438 and the two stubs in §6, open items in §7, merge note in §8; site-map counts and lore-roster paragraph updated
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp only

Totals: cases 12 -> 15, characters 156 -> 175, scenes 90 -> 105. A recount from the rebuilt site gives the same figures.

Merged: 2026-10-01, straight into master at the author's request (no staging copy, so no `[PENDING]` entry existed).

### [MERGED] Redesign — archive theme (dark ink / parchment / gold)

Edited: `css/style.css` (palette, fonts, new section 12), `tools/build_site.py` (fonts link, header star mark, home hero + counts, footer quote), `AI-HANDOFF.md` (§3 note), `README.md` (this entry); all pages regenerated. Added: `images/backgrounds/hero.jpg`.
Also added: `characters.html`, `scenes.html` (new top-level index pages with search and case filters), a Featured Case block on the home page, and a mobile menu; nav is now Home / Books / Characters / Scenes / Lore / About / Contact.
Also: CSS and JS links now carry `?v=<build time>` so browsers and the GitHub Pages cache cannot serve a stale stylesheet after a deploy.
Also: the star mark is replaced by the author's calligraphy logo — `assets/logo-gold.png` (hero) and `assets/logo-gold-sm.png` (header) are gold-on-transparent for the dark UI; `assets/logo.png` is the same logo in its original ink colours, transparent, for light backgrounds.
Fixed: the home page Featured Case no longer reuses `.entry-fileno` (the cover-less placeholder box); it has its own `.featured-label` / `.featured-title`.

### [MERGED] Case-archive pass — Cases / Subjects / Records / Archive

Edited: `tools/build_site.py` (nav + labels, `PRINCIPALS`, `RELATED_THEMES`, case grids, READ buttons, subject split, related-cases logic, page templates), `css/style.css` (section 14), `js/site.js` (mobile "see more", `?case=` filter link), `AI-HANDOFF.md` (§3 note), `README.md` (this entry); all pages regenerated.
Changed: nav and headings now read Cases / Subjects / Records / Archive (file names and URLs unchanged); the hero button is centred; published and awaiting-release cases are separate sections; every case page has a READ button at the top and bottom, principal subjects with the rest folded away, and Related Cases; subject and archive pages gained related blocks; long segments fold behind "See more" on phones.
Totals unchanged: cases 15, characters 175, scenes 105.

### [MERGED] Update — Case 4438 page count, Case 0000B cast, new Case 0156 (*The Purging of Charsianon*)

Added:
- `books/0156.html` — new book page (awaiting release)
- `characters/` — 45 pages: 19 for Case 0000B (the-anchorite, aveline, halvard, vasarion, aimeric, ganeth, kest, massinen, berant, dorenzo, corse-0000b, wendrics-wife, wendrics-son, yorbulan, branimir, coren, verrin, the-wounded-archer, the-vault-guard) and 26 for Case 0156 (bardas, theodora, the-carbon-echo, the-quiet-one, keeper-photios, lord-leo, kyr-symeon, kyr-niketas, kyr-andronikos, loukas, melias, brother-ignatios, georgios, petros, basileios, artavasdos, marina, zoe, stephanos, ioannes, theoktistos, kassia, isidoros, lord-constantine, lady-anastasia, ardwen-0156)
- `images/characters/` — 90 files: a sheet and a `-thumb` for each of those 45 slugs
- `images/scenes/` — 28 files: a full image and a `-grid` for each of 14 scenes
- `images/covers/` — `0156.jpg`

Edited:
- `tools/build_site.py` — Case 4438's `pages` set to 82; 19 characters added to the `0000b` stub; Case 0156's `BOOKS` entry added after 3115 (catalyst *The Carbon Echo*, envoy The Quiet One, 26 characters, 14 scenes; `pages`, `genre` and `synopsis_html` left as placeholders, so the book stays awaiting-release); `PRINCIPALS` gained `0156` and `0000b`; one sentence each added to the Cultivator and Catalyst lore prose and one to the Faith of Ardwen's appearances
- `books/4438.html`, `books/0000b.html`, `books.html`, `index.html`, `characters.html`, `scenes.html`, `lore/cultivator.html`, `lore/catalyst.html`, `lore/faith-of-ardwen.html` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 0156 and the 0000B cast in §6, §7 bullets, merge note in §8; counts updated
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp only

Totals: cases 15 -> 16, characters 175 -> 220, scenes 105 -> 119. A recount from the rebuilt site gives the same figures, and every local link resolves.

Merged: 2026-10-07, straight into master at the author's request (no staging copy, so no `[PENDING]` entry existed).

### [MERGED] Update — where to begin, record lines, share buttons, link previews

Added:
- Home page **Where to begin** block (`#begin`, the last section of the page, linked from the hero button; merged into the home **Published Cases** section on 2026-12-21, see the end of this file): says there is no first book, each case stands alone and all are connected, then lists the seven published cases by their hook with case and genre. Published case pages carry a one-line "Stands alone" note; the Cases page says the same under its intro.
- Every record (scene) now has a descriptive line, `Subject / Archive` (e.g. *Subject* The Principal Handmaid / *Archive* Case 4099), on the case page, the Records index and its own page. Subjects come from the characters the record's caption links to, or from an optional `"subjects": [slugs]` list on the scene; 36 of 119 records name no subject because their captions link to no one.
- `records/<slug>.html` — 119 new pages, one per record, so a shared record link has its own preview. Each shows the image, the Subject/Archive line, previous/next record and a link to read the case.
- One **Share** button on every case page, subject page and record (case page slider, Records index, record page). Uses the device share sheet where there is one, otherwise copies the link; hidden until `js/site.js` runs.
- Canonical link, Open Graph and Twitter tags on every page except the old redirect stub (case page: cover; subject page: reference sheet; record: the record image; everything else: `images/backgrounds/hero.jpg`). Descriptions for About, Contact, Home, Cases, subject and record pages were rewritten to read well in a preview.
- `sitemap.xml` (367 pages) and `robots.txt`, written by the build.

Edited: `tools/build_site.py` (new `SITE_URL` constant, `head_html`/`page` take `path`/`image`, new helpers `share_btn`, `record_*`, `begin_html`, `record_detail_body`, sitemap/robots writers), `css/style.css` (section 15), `js/site.js` (share buttons), `AI-HANDOFF.md`, `README.md`; every page regenerated.

**Link previews.** All absolute addresses come from `SITE_URL` at the top of `tools/build_site.py` (currently `https://killythirsk.github.io/Dzulfaraaghaini/`). If the site moves to a custom domain or Cloudflare Pages, change that one line and rebuild. Crawlers read `robots.txt` only at the root of a host, so on the current project address it is ignored; submit `sitemap.xml` in Google Search Console instead (it works as written on a custom domain). The art is portrait, so previews use the small "summary" card; landscape 1200x630 images would give larger previews on X and Facebook.

Totals: cases 16, characters 220, records 119; pages in sitemap 367.

### [MERGED] Update — Case 2365 (*The Decree of Luminescence*): 24-subject cast and 15 records

On branch `case-2365-stub`.

Added:
- `characters/` — 24 pages: piero, severin, marcello, livia, faustin, sigrid, arne, ragnvald, fulvio, rufio, nardo, costanza, aldo, lino, nina, tito, the-goldsmith, anselmo, the-granary-physician, the-tanners-widow, the-nameless-girl, the-senior-clerk-of-the-hall, the-interpreter, the-herald-2365
- `images/characters/` — 48 files: a sheet and a `-thumb` for each of those 24 slugs
- `images/scenes/` — 30 files: a full image and a `-grid` for each of 15 scenes
- `records/` — 15 pages, one per scene, generated from the script
- `images/covers/2365.jpg` (cover-only entry, committed earlier on the branch)

Edited:
- `tools/build_site.py` — Case 2365's `BOOKS` entry filled in (cast, scenes, `catalyst` *The Round-Bed*, `envoy` Observer 117 "the Reckoner"); `pages`, `genre` and `synopsis_html` left as the placeholders, so the case stays awaiting release; `PRINCIPALS` gained `2365`; one sentence each added to the Cultivator and Catalyst lore prose; the Decree of Luminescence `appears_html` now names the case
- `books/2365.html`, `books.html`, `index.html`, `characters.html`, `scenes.html`, `lore/cultivator.html`, `lore/catalyst.html`, `lore/decree-of-luminescence.html`, `sitemap.xml` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 2365 in §6, §7 bullet, merge note in §8; counts updated
- `README.md` — this entry, the "Where things stand" paragraph and the records count
- every other page — footer "Site last built" stamp only

Totals: cases 16 -> 17, characters 220 -> 244, scenes 119 -> 134; pages in sitemap 367 -> 407. A recount from the rebuilt site gives the same figures, and every local link resolves.

Merged: 2026-10-09, 10:22AM GMT+7, via pull request #1 (`case-2365-stub`). The case was merged as coming-soon; it was published by the next entry below.

### [MERGED] Update — Case 2231 (*The Stone of the Clean Hand*): new 18-subject case, plus Case 2365 published

Straight into `main` at the author's request (no staging copy, so no `[PENDING]` entry existed). The author sent the cover, the manuscript (`Case_2231_The_Stone_of_the_Clean_Hand_2026-10-08_1630PM_GMT+7.md`) and 18 character-dossier sheets; then, for Case 2365, the Google Play Books link (`https://play.google.com/store/books/details?id=spIXEgAAQBAJ`) and a page count of 88.

Added:
- `books/2231.html` — Case 2231, coming-soon (no purchase link was supplied)
- `characters/` — 18 pages: observer-618, shizuka, jokei, sadamune, kanemichi, kurige, bureau-officers, bertran, gersenda, bernat, brunissen, villagers-of-vilarnau, masons-of-castelmaur, castelmaur-men-at-arms, folquet, odilo, guilhem, jaume
- `images/characters/` — 36 files: a sheet and a `-thumb` for each of those 18 slugs
- `images/covers/2231.jpg` (900x1350) and `images/covers/2231-stone-thumb.jpg` (first the Catalyst's roster image, a crop of the cover; since 2026-10-22 the Catalyst uses the Kiyote Pair's own sheet thumb and this file is unused)

Edited:
- `tools/build_site.py` — a full `2231` `BOOKS` entry (18 characters, `catalyst` *The Kiyote Pair*, `envoy` Observer 618 "the Dumb Mason"; `pages`, `genre` and `synopsis_html` left as the placeholders; no scenes); `PRINCIPALS` gained `2231`; one `RELATED_THEMES` row linking 2231 to 4099; one sentence each added to the Cultivator and Catalyst lore prose; the Threefold Crown `appears_html` now names the case. Case 2365: `status` set to published + google-books, `pages` "88", `google_books_url` set (its `genre` and `synopsis_html` are still placeholders)
- `books.html`, `index.html`, `characters.html`, `sitemap.xml`, `lore/cultivator.html`, `lore/catalyst.html`, `lore/threefold-crown.html`, `lore/decree-of-luminescence.html`, `books/2365.html`, `books/4099.html` (related-case line), and the character and record pages of Case 2365 — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 2231 in §6, the 2365 write-up and §7 bullets, §8 entry; counts updated
- `README.md` — this entry, the previous entry's status, and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp only

Totals: cases 17 -> 18, characters 244 -> 262, records 134 unchanged; pages in sitemap 407 -> 426. A recount from the rebuilt site gives the same figures, and every local link resolves (15,393 checked).

### [PENDING] Update — Case 0247 (*The Tear of the Dragon*): new 17-subject case

On branch `case-0247`, opened as a pull request rather than pushed to `main`, because another session may be working on the repo (no staging copy, so no `[PENDING]` entry existed). The author sent the cover, the manuscript (`Case_0247_The_Tear_of_the_Dragon_2026-10-07_0411AM_GMT_7.md`, not committed), 17 reference sheets and then 11 record paintings.

Added:
- `books/0247.html` — Case 0247, coming-soon (no purchase link was supplied)
- `characters/` — 17 pages: the-hollow-hermit, the-dragons-tear, kuang-zhi, shen-lie, bai-rong, xuanwu-kai, chen-wu, fang, widow-bai, deputy-song, old-cao, xuanwu-kais-son, wei-bo, the-mourning-cord, chen-rui, old-fen, bo
- `images/characters/` — 34 files: a sheet and a `-thumb` for each of those 17 slugs
- `images/covers/0247.jpg` (900x1350)
- `records/` — 11 pages, one per record, generated from the script: not-the-first, three-shepherds-at-the-southern-bank, shen-lie-finds-the-body, bai-rong-at-the-gate, widow-bai-watches-his-hands, old-cao-counts-the-coins, the-fire-in-the-hollow, the-shepherds-reckoning, the-oath-is-invoked, back-up-the-mountain, the-second-emptying
- `images/scenes/` — 22 files: a full image and a `-grid` for each of those 11 records

Edited:
- `tools/build_site.py` — a full `0247` `BOOKS` entry (17 characters, 11 scenes, `catalyst` *The Dragon's Tear*, `envoy` The Hollow Hermit; `pages`, `genre` and `synopsis_html` left as the placeholders); `PRINCIPALS` gained `0247`; one `RELATED_THEMES` row linking 0247 to 4438 through the Xuanwu Sect's founder, Kang Yi; one sentence each added to the Cultivator and Catalyst lore prose
- `books.html`, `index.html`, `characters.html`, `sitemap.xml`, `lore/cultivator.html`, `lore/catalyst.html` — regenerated from the script, as were the related-case lines of `books/0000.html`, `books/0156.html`, `books/0188.html` and `books/4438.html`
- `AI-HANDOFF.md` — Book write-up for 0247 in §6, §7 bullet, §8 entry; counts updated
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp only

Totals: cases 18 -> 19, characters (subjects) 262 -> 279, records 134 -> 145; pages in sitemap 426 -> 455. A recount from the rebuilt site gives the same figures, and every local link resolves (16,582 checked).

### [PENDING] Update — Case 1153 (*The Second Hand*): new 19-subject case with 13 records, two gazetteers, and the 2365 / 4555 link

On branch `case-1153`, as a pull request rather than straight into `main`; `main` moved (Case 0247 was merged) while it was open, so it was merged forward and every generated page was rebuilt from the script. The author sent the cover, the manuscript (`Case_1153_The_Eleven-Fingered_Mercy_2026-10-07_1737PM_GMT_7.md`), 20 character-dossier sheets (19 used), 13 scene paintings, a re-send of the Case 2365 manuscript (the same revision 3 the repo already follows, so nothing changed there) and two gazetteer maps (Illumaria for Cases 2365 and 4555, and the Iron Stiletto War for Case 4417). The author also said Cases 2365 and 4555 are the same kingdom, 2365 the founding of its religion and 4555 many years after it.

Added:
- `books/1153.html` — Case 1153, coming-soon (no purchase link, page count, genre or synopsis yet; those stay placeholders)
- `characters/` — 19 pages: levan, bagrat, guram, vazha, demna, observer-419-1153, the-eleven-fingered-hand, the-doctrine-of-the-unbroken-hand, sandro, otar, eka, sulqan, dato, gia, beso, amets, xu-lian, anchorite-of-ardenwake, the-founding-wielder
- `records/` — 13 pages: the-proving-strap-gives, the-king-on-the-northern-wall, the-clockmaker-at-his-stall, the-graft-over-three-nights, levan-counts-his-fingers, demna-before-the-ruling, the-vashtir-snow, the-king-in-the-corridor, the-outer-wall-falls, the-eastern-breach, the-keeper-meets-the-stranger, levan-at-the-workbench-in-otsane, one-attempt-on-valeria
- `lore/illumaria.html`, `lore/iron-stiletto-war.html` — the two gazetteers
- `images/covers/1153.jpg`; `images/characters/` — 38 files (a sheet and a `-thumb` for each of the 19 slugs); `images/scenes/` — 26 files (a full image and a `-grid` for each of 13); `images/maps/` — `illumaria` and `iron-stiletto-war`, each with a `-thumb`

Edited:
- `tools/build_site.py` — a full `1153` `BOOKS` entry (catalyst *The Eleven-Fingered Hand*, envoy Observer 419); `PRINCIPALS` gained `1153`; four `RELATED_THEMES` rows (2365 with 4555, 1153 with 2140, with 0000B and with 0000); two new `LORE` entries with a `map` and a `places` list, a map layout for them (`gazetteer_body`), and a "Gazetteer" card on the case pages that share a map (`gazetteer_cards_html`); the Cultivator lore now allows one Envoy posted to two cases, the Catalyst lore names the eleven-fingered hand, and the Faith of Ardwen, Threefold Crown and Decree of Luminescence entries name the new case or map; the 0000B Anchorite bio, the 0000 Boy bio and the 2140 Observer 419 bio link across to the 1153 pages
- `css/style.css` — a "Gazetteers" section (`.gazetteer`, `.map-figure`, `.places`, `.gz-card`)
- `AI-HANDOFF.md` — Book write-up for 1153 and the gazetteer feature in §6, the "Same Observer" note in §3, site map in §4, open items in §7, §8 entry; counts updated
- `README.md` — this entry and the "Where things stand" paragraph
- `books.html`, `index.html`, `characters.html`, `sitemap.xml`, the lore pages and every case page that gained a link or card — regenerated from the script
- every other page — footer "Site last built" stamp only

Totals (counted against `main` after Case 0247 was merged): cases 19 -> 20, characters 279 -> 298, records 145 -> 158; pages in sitemap 455 -> 490. A recount from the rebuilt site gives the same figures, and every local link resolves (16,945 checked).

### [PENDING] Update — Case 2231 (*The Stone of the Clean Hand*): 25 more subjects and 14 records

On branch `case-2231-records-v2`, as a pull request rather than straight into `main`, because other sessions work on the repo: `main` moved twice while this was prepared (Cases 0247 and 1153 were merged, then the Case 2365 synopsis), so the branch was brought up to date before the final rebuild and the counts below were measured after that. The author sent 14 scene paintings and 25 character sheets (in two messages) and said the manuscript (`Case_2231_The_Stone_of_the_Clean_Hand_2026-10-08_1630PM_GMT_7.md`, revision 7) was context for the GitHub site, not something to edit; it is not committed (the repo is public). The bios and captions were written after reading it in full, and facts that appear only on a sheet are labelled as the sheet's.

Added:
- `characters/` — 25 pages, in roster order: the-kiyote-pair, tsuru, three-senior-priests, sukenori, deputy-minister-of-the-left, bureau-clerk, kaneyoshi, kiyomaro, azuki, kinji, rider-from-the-north, old-master-one-eye, new-left-minister, boy-sovereign-of-himuro, bertrans-sister, ermengarda, smiths-son, weighers-widow, gaucelm, sicard, arnaut, aimeric-2231, ors, count-raimon, basque-guard-of-rocafort. The Baron of Castelmaur is `aimeric-2231` (display name "Aimeric of Castelmaur") because `aimeric` is already Case 0000B's Duke of Vosmark
- `images/characters/` — 50 files (a sheet and a `-thumb` for each of those 25 slugs)
- `records/` — 14 pages, in story order: the-cat-at-the-starting-line, was-my-thumb-right, the-warmed-cushion, the-sparrow-examiner, the-night-before, dawn-at-mikusa, the-stranger-at-the-doorstone, the-weighing, solans-fire, the-barn, the-stone-holds-a-man, the-bridge-at-the-lower-race, the-quarry-gate, the-eleven-sheets
- `images/scenes/` — 28 files: a full image and a `-grid` for each of those 14 records

Edited:
- `tools/build_site.py` — the `2231` dict: 25 new `characters` entries placed in story order among the existing 18, 14 `scenes` (it had none), and the Catalyst roster row's `page` repointed from `books/2231.html` to the new `characters/the-kiyote-pair.html` (its `img` is unchanged); `PRINCIPALS`, `RELATED_THEMES` and `HOME_SCENES` untouched
- `books/2231.html`, `characters.html`, `scenes.html`, `index.html`, `sitemap.xml`, `lore/catalyst.html` and the 15 existing 2231 character pages that gained related subjects or records — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 2231 in §6, §7 bullet, §8 entry; counts updated
- `README.md` — this entry, the "Where things stand" paragraph and the `records/` count
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after the branch was brought up to date with `main`): cases 20 -> 20, characters 298 -> 323, records 158 -> 172; pages in sitemap 490 -> 529. A recount from the rebuilt site gives the same figures, and every local link resolves (18,419 checked).

### [PENDING] Update — Case 1268 (*Independent Observation*): new 11-subject case, plus Case 1153 published

On branch `case-1268`, as a pull request rather than straight into `main`, because other sessions work on the repo (`origin/main` was at `ca8c808`, the merge of PR #6, when the work started). The author sent the cover (titled *Independent Observation*), the manuscript (`Case_1268_The_Eleventh_Astral_Dream_2026-10-01_0518AM_GMT_7.md`, revision 1; its own title is *The Eleventh Astral Dream*), and 11 character sheets, and said Case 1153 is live on Google Books (`https://play.google.com/store/books/details?id=3IYZEgAAQBAJ`). No scene paintings came, so Case 1268 has no records yet. The manuscript is not committed (the repo is public); the bios were written after reading it in full and every number and quoted phrase in them was checked against it by script, with facts that appear only on a sheet labelled as the sheet's.

Added:
- `books/1268.html` — Case 1268, coming-soon (no purchase link, page count, genre, synopsis or records yet; those stay placeholders)
- `characters/` — 11 pages, in roster order: hraban, anchorite-of-ardwen, otker, adaltrude, ansovald, sigward, ymma, the-probe-network, cultivator-observer, solan, elara
- `images/covers/1268.jpg`; `images/characters/` — 22 files (a sheet and a `-thumb` for each of those 11 slugs)

Edited:
- `tools/build_site.py` — Case 1153 `status` is now `["published", "google-books"]` with its `google_books_url`; a full `1268` `BOOKS` entry (catalyst *The Probe Network*, envoy Cultivator Observer, no scenes; `pages`, `genre` and `synopsis_html` left as the placeholders); `PRINCIPALS` gained `1268`; one `RELATED_THEMES` row relating 1268 to 0000; one sentence each added to the Cultivator, Catalyst, Threefold Crown and Faith of Ardwen lore (the Cultivator lore now says "Nearly every case has its own" Envoy, since 1268 has none posted in person)
- `books/1153.html`, its 19 character pages and 13 record pages — regenerated (the case is no longer muted and the record pages gain a Google Books link); `books/0000.html`, `0000b`, `0156`, `0157`, `2140`, `2231` and `4417` (related-case blocks); `books.html`, `index.html`, `characters.html`, `sitemap.xml`, `lore/cultivator.html`, `lore/catalyst.html`, `lore/faith-of-ardwen.html`, `lore/threefold-crown.html` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 1268 in §6 (with the judgment calls), 1153 marked published, counts, §7 bullets, §8 entry
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals: cases 20 -> 21, characters (subjects) 323 -> 334, records 172 (unchanged); pages in sitemap 529 -> 541. A recount from the rebuilt site gives the same figures, and every local link resolves (18,881 checked).

### [PENDING] Update — Case 1268 records (15), Case 4420 gazetteer, gazetteer sharing and square link previews

On branch `case-1268-records-4420-gazetteer`, as a pull request. The author sent 15 scene paintings for Case 1268 and one map for Case 4420, and asked for the 1268 records, the 4420 gazetteer, the gazetteers to be shareable like subjects, and book and gazetteer links to show a thumbnail on other platforms the way subject links do. The 4420 map's printed banner still reads the old title, *The Thermal Vessel War*; the site names the gazetteer *The Vessel of the Betrayed Host* and the image was filed as sent (see `AI-HANDOFF.md` §6).

Added:
- `records/` — 15 pages for Case 1268 (`ymma-wakes-before-dawn` ... `hraban-finds-the-anchorite`); `images/scenes/` — 30 files, a full image and a `-grid` for each
- `lore/vessel-of-the-betrayed-host.html` — the Case 4420 gazetteer; `images/maps/vessel-of-the-betrayed-host.jpg` and its `-thumb`
- `images/share/` — 24 square (1200x1200) link-preview images, one per cover and per map, made by the new `tools/make_share_images.py`

Edited:
- `tools/build_site.py` — 15 `scenes` on the `1268` dict; the new `LORE` entry; a Share button on gazetteer pages; `share_image()` so case and gazetteer pages preview with the square image (falling back to the original art); an optional scene `"title"` (the record's own page then prints the full caption as a paragraph)
- the 21 case pages and the three gazetteer pages (new preview image), the 1268 subject pages (related records), `books/4420.html` (Gazetteer card), `index.html`, `lore.html`, `scenes.html`, `sitemap.xml` — regenerated from the script
- `AI-HANDOFF.md` and `README.md` — this entry, the 1268 records and 4420 gazetteer write-ups, the link-preview note in §3
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals: cases 21 (unchanged), characters (subjects) 334 (unchanged), records 172 -> 187; pages in sitemap 541 -> 557. Every local link resolves. Link previews were checked in the generated HTML only; a link shared before this change keeps its cached preview until the platform re-fetches it.

### [PENDING] Update — Case 0202 (*Fossa*): new 27-subject case with 10 records

On branch `case-0202-fossa`, as a pull request rather than straight into `main`, because other sessions work on the repo: `main` moved twice while this was prepared (Case 1268, then the Case 1268 records and the Case 4420 gazetteer), so the branch was rebased onto it before the final rebuild and the counts below were measured after that. The author asked for "Case 0202 : Fossa", a publication for the characters, said some of them also appear in Case 2231, and sent the cover, the manuscript (`Case_0202_The_Sun-Turned_Harvest_2026-10-08_1035AM_GMT_7.md`, revision 4; its own title is *The Sun-Turned Harvest*), a publication package, 27 character sheets (17 in a "first batch", then 10 more) and 10 scene paintings. The manuscript and package are not committed (the repo is public). The bios and captions were written after reading the manuscript in full and every number and quoted phrase was checked against it by script; facts that appear only on a sheet are labelled as the sheet's. More characters are expected.

Added:
- `books/0202.html` — Case 0202, coming-soon (no purchase link; `pages`, `genre` and `synopsis_html` stay placeholders)
- `characters/` — 27 pages, in roster order: observer-551, strain-h-202, the-accord-of-montclar, king-ramon-iii, pons, ibrahim-ibn-nasr, ottavio-brandi, matteo, alazais, joan, paciencia, bertran-0202, baron-of-saint-aventin, the-provosts-daughter, the-provosts-sister, smith-of-vilarnau, smiths-wife, arnal, bernat-the-younger, bernat-the-youngers-wife, sergeant-of-the-levy, corporal-of-the-order, goose, elis-mother, vara, genzo, yo-su. `bertran-0202` is a separate page for the man Case 2231 calls `bertran`, because the two manuscripts give him different ages (41 and 38); the pages cross-link
- `images/covers/0202.jpg` and its square link preview `images/share/cover-0202.jpg`; `images/characters/` — 54 files (a sheet and a `-thumb` for each of those 27 slugs)
- `records/` — 10 pages, in manuscript order: the-news-from-the-south, the-stone-at-mikusa, the-bowl-on-the-green, the-lesson-at-the-mill, what-the-tavern-knew, the-fire-in-the-ditch, the-dawn-wall, the-long-graves, the-cairn-on-the-ridge, the-hermit-of-val-muta
- `images/scenes/` — 20 files: a full image and a `-grid` for each of those 10 records

Edited:
- `tools/build_site.py` — a full `0202` `BOOKS` entry (catalyst *Strain H-202*, envoy *Observer 551*, 10 `scenes` each with a short `"title"`); `PRINCIPALS` gained `0202`; one `RELATED_THEMES` row relating 0202 to 2231; one sentence each added to the Cultivator, Catalyst, Faith of Ardwen, Threefold Crown and Decree of Luminescence lore; five reciprocal sentences on the 2231 pages `bertran`, `observer-618`, `villagers-of-vilarnau`, `the-kiyote-pair` and `kaneyoshi`
- `books.html`, `index.html`, `characters.html`, `scenes.html`, `sitemap.xml`, `lore/catalyst.html`, `lore/cultivator.html`, `lore/decree-of-luminescence.html`, `lore/faith-of-ardwen.html`, `lore/threefold-crown.html`, `characters/bertran.html`, `characters/kaneyoshi.html`, `characters/observer-618.html`, `characters/the-kiyote-pair.html`, `characters/villagers-of-vilarnau.html`, and the related-case blocks of `books/0157.html`, `1153`, `1268`, `2140`, `2231`, `2365` and `4555` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 0202 in §6 (with the judgment calls), counts, §7 bullet, §8 entry
- `README.md` — this entry, the "Where things stand" paragraph and the `records/` count
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after the rebase onto `main`): cases 21 -> 22, characters (subjects) 334 -> 361, records 187 -> 197; pages in sitemap 557 -> 595. A recount from the rebuilt site gives the same figures, and every local link resolves (20,865 checked).

### [PENDING] Update — Case 3001 (*The Uncounted Dinar*): new 13-subject case

On branch `case-3001`, as a pull request rather than straight into `main`, because other sessions work on the repo. The author sent the cover (`30010_5x.jpg`, 1717x2576), the manuscript (`Case_3001_The_Uncounted_Dinar_2026-10-14_1712PM_GMT_7.md`, revision 6) and 13 character sheets, with "read repo, add 3001". The manuscript was read for the bios only and is **not committed** (the repo is public).

Added:
- `books/3001.html` — Case 3001, coming-soon (no purchase link, page count, genre, synopsis or records; those stay placeholders)
- `characters/` — 13 pages, in roster order: malik-ibn-sabir, amina-bint-rashid, sulayman-ibn-ghanim, nur, qasim-al-fahmi, the-dinar, observer-1140, hammad, maliks-cousin, the-smith-of-the-dunes, the-sentry-of-banu-kathir, the-witnessed-akad, the-provincial-archive-clerk
- `images/covers/3001.jpg`; `images/characters/` — 26 files (a sheet and a `-thumb` for each of those 13 slugs); `images/share/cover-3001.jpg` (square link preview, made by `tools/make_share_images.py`)

Edited:
- `tools/build_site.py` — a full `3001` `BOOKS` entry (catalyst *The Dinar*, envoy Observer 1140, no scenes; `pages`, `genre` and `synopsis_html` left as the placeholders) a `PRINCIPALS` entry and one `RELATED_THEMES` row (3001 with 0202: the trader Ibrahim ibn Nasr appears in both)
- `books.html`, `books/3115.html` (a Related Cases card: both cases are "High-Concept, Cultural and Social"), `characters.html`, `index.html` (counts and cast wall), `lore/catalyst.html`, `lore/cultivator.html`, `sitemap.xml` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 3001 in §6 (with the judgment calls), counts, §7 bullet, §8 entry
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after the rebase onto `main`, which now holds Case 0202): cases 22 -> 23, characters (subjects) 361 -> 374, records 197 (unchanged); pages in sitemap 595 -> 609. Every local link resolves (21,391 checked), and the new and changed pages were opened in Chromium at desktop and phone width with no broken images. **Open questions for the author** are listed in the Case 3001 write-up in `AI-HANDOFF.md` §6; the first is that the cover's tagline reads "RICE." where the manuscript's word is probably "Price". Also flagged there: Ibrahim ibn Nasr's age is 38 on Case 0202's sheet but about 55 by the 3001 manuscript, and `books/0202.html` does not list 3001 as a related case because of the existing six-card cap.

### [PENDING] Update — Case 4181 (*The Sable Skin*): new 17-subject case and a gazetteer, linked to Case 2231 through Higaide

On branch `case-4181-sable-skin`, as a pull request rather than straight into `main`, because other sessions work on the repo. The author sent the cover (`41810_5x.jpg`), the manuscript (`Case_4181_The_Sable_Skin_2026-10-13_1415PM_GMT_7.md`), one map and 17 character sheets, asking to add 4181, a gazetteer, and to link Higaide (the main character, carried over from Case 2231) to 4181 "and vice versa". The manuscript was read for the bios only and is **not committed** (the repo is public); neither are the original images.

Added:
- `books/4181.html` — Case 4181, coming-soon (no purchase link, page count, genre, synopsis, records, catalyst or envoy; the last two because no sheet came for Observer 614 or the sack)
- `characters/` — 17 pages, the six principals first and then the rest in story order: ansbert, wolfram, brun, wido, sigebert-marl, theudebald, rich-merchants-son, carters-wife, old-sot-by-the-fire, ruodhard, waldradas-nephew, ricbert, nailer, boy-with-the-basin, the-dukes-pages, sexton, gerold
- `lore/sable-skin.html` — Gazetteer of the Sable Skin (11 labelled places; its card shows on both the 4181 and 2231 case pages)
- `images/covers/4181.jpg`; `images/characters/` — 34 files (a sheet and a `-thumb` for each of those 17 slugs); `images/maps/sable-skin.jpg` and `sable-skin-thumb.jpg`; `images/share/cover-4181.jpg` and `map-sable-skin.jpg` (square link previews, made by `tools/make_share_images.py`)

Edited:
- `tools/build_site.py` — a full `4181` `BOOKS` entry, a `PRINCIPALS` entry, a `RELATED_THEMES` row (4181 with 2231: Higaide), the `sable-skin` `LORE` entry, a 4181 sentence in the Threefold Crown lore, and reciprocal sentences on the 2231 `observer-618` and `the-kiyote-pair` bios
- `books.html`, `books/2231.html` (a gazetteer card and a Related Cases card), `characters.html`, `characters/observer-618.html`, `characters/the-kiyote-pair.html`, `index.html` (counts and cast wall), `lore.html`, `lore/threefold-crown.html`, `sitemap.xml` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 4181 in §6 (with the judgment calls), counts, §7 bullet, §8 entry
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebuilding on `main`): cases 23 -> 24, characters (subjects) 374 -> 391, records 197 (unchanged); pages in sitemap 609 -> 628. Every local link resolves (22,086 checked), and the new and changed pages were opened in Chromium at desktop and phone width with no horizontal overflow. **Open questions for the author** are listed in the Case 4181 write-up in `AI-HANDOFF.md` §6; the first is whether Higaide gets a sheet of his own (he has no page, so the link is case-level). Also flagged there: Brun's sheet age does not fit the manuscript, the copper penny is told two ways, and the map's Marnholt differs from the manuscript's.

### [PENDING] Update — Case 4181 (*The Sable Skin*): 37 more subjects and 15 records

On branch `case-4181-more-subjects`, as a pull request. The author sent 20 and then 17 more character sheets for 4181, then 15 scene paintings and the case's publication-prep file (`The_Sable_Skin_publication.MD`, used for context on the bios). The publication file and the original images are **not committed** (the repo is public).

Added:
- `characters/` — 37 pages: hiltrude, gisalbert, journeyman-cooper, waldrada, girl-behind-the-bar, donkey, abbess-of-the-vineyard-convent, the-mended-stirrup, sunnhild, one-eyed-lombard, ragnulf, berthar, young-levy-archer, nurse-of-waldo, eschwin-aunt, carpenter, sacristan, rothari, theodard-of-lorrenne, chlodio, adalgund, waldo, gundobad-rotger, lantfrid, hagen-brandt, odilo-4181, aldemar, ebbo-of-eschwin, peire, landings-priest, prior, berthars-two-sons, sentry-at-the-river-gate, boy-with-the-cracked-knife, barge-hand, carter, drover-from-the-north
- `records/` — 15 pages, in chapter order: the-black-salt-peddlers-trestle, one-hundred-and-forty-four-heaps, the-man-who-bowed-to-the-ox, the-broom-and-the-crucible, the-third-stroke-in-the-proof-hall, prior-and-the-bow, what-the-taverns-called-it, the-end-of-the-shingle, yoake-breaks, the-doorless-armory, the-bedchamber-with-no-door, thirteen-strokes-at-the-altar-of-oaths, we-are-nobodys-and-we-are-sitting, the-nine-arches, the-sable-skin-in-the-hall
- `images/characters/` — 74 files (a sheet and a `-thumb` for each new slug); `images/scenes/` — 30 files (a 1000 px picture and a `-grid` for each record)

Edited:
- `tools/build_site.py` — the 37 characters and 15 scenes in the `4181` entry, about 45 cross-link edits in the older 4181 bios, and links in the `sable-skin` and `threefold-crown` lore
- `books/4181.html`, `characters.html`, `scenes.html`, `index.html`, `lore/sable-skin.html`, `lore/threefold-crown.html`, the 17 older 4181 character pages, `sitemap.xml` — regenerated from the script
- `AI-HANDOFF.md` — the "37 + 15" block in §6, counts, §7 bullet, §8 entry
- `README.md` — this entry, the "Where things stand" paragraph and the records count
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebuilding): cases 24 (unchanged), characters (subjects) 391 -> 428, records 197 -> 212; pages in sitemap 628 -> 680. Every local link resolves (25,901 checked), and the new and changed pages were opened in Chromium at desktop and phone width. `pages`, `genre` and `synopsis_html` are still placeholders. **Open questions for the author** are in `AI-HANDOFF.md` §6 ("37 + 15" block): the Eschwin Aunt's sheet draws the Countess as a fair young woman in blue, against Adalgund's own sheet; Brun's age; Rothari's bedding stair; and a few identifications the pages still hedge.

### [PENDING] Update — Case 0277 (*The Uncounted Variable*): new 21-subject case with 15 records

On branch `case-0277`, as a pull request rather than straight into `main`, because other sessions work on the repo. The author sent the cover (`02770.5x.jpg`), the manuscript (`Case_0277_The_Uncounted_Variable_2026-10-17_0648AM_GMT7.md`, revision 4) and 18 character sheets ("ADD CASE 0277 : THE UNCOUNTED VARIABLE"), then four more sheets (Emmerich, The Hush, Rosalind and a re-rendered Vara), 12 scene paintings and a character-reference file ("more character dossier for 0277 and scene / add MD file for context / continue"), then 5 more scene paintings ("second batch of the scene, continue"). The manuscript, the character-reference file and the original images are **not committed** (the repo is public). The reference file was used for context only.

Added:
- `books/0277.html` — Case 0277, coming-soon (no purchase link, page count, genre or synopsis)
- `characters/` — 21 pages: hildegund, vara-0277, otwin, reinolt, frida, ulrich, sigward-0277, gero, adalger, hagen, gertrud, oderic, osgerd, baldric, the-under-cook, emmerich, rosalind, erchanbald, the-hush, the-hereditary-marker (the Catalyst), the-auditor (the Cultivator Envoy)
- `records/` — 15 pages, in chapter order: the-second-stair, the-corridor-at-vahlreth, the-second-river, the-low-table, a-bowl-of-unshelled-peas, twenty-men-at-the-ford, the-gate-of-hartenmark, before-the-questions, tea-before-chairs, twelve-who-did-not-walk-back, a-wrongness-in-the-wine, the-window-three-floors-up, behind-the-old-armory, a-cup-of-hot-water, are-you-the-queen-now
- `images/covers/0277.jpg`; `images/share/cover-0277.jpg` (square link preview, made by `tools/make_share_images.py`); `images/characters/` — 42 files (a sheet and a `-thumb` for each of those 21 slugs); `images/scenes/` — 30 files (a 1000 px picture and a `-grid` for each record)

Edited:
- `tools/build_site.py` — a full `0277` `BOOKS` entry (21 characters, 15 scenes, `catalyst`, `envoy`), a `PRINCIPALS` entry, a `RELATED_THEMES` row (0277 with 0202: Vara), one sentence each in the Cultivator, Catalyst, Faith of Ardwen and Threefold Crown lore, and a reciprocal paragraph on the 0202 `vara` bio
- `books.html`, `characters.html`, `scenes.html`, `index.html`, `sitemap.xml`, `characters/vara.html`, `lore/cultivator.html`, `lore/catalyst.html`, `lore/faith-of-ardwen.html`, `lore/threefold-crown.html`, and the Related Cases cards on `books/0000.html`, `0156`, `0157`, `0188`, `0202`, `0247`, `1153` and `1268` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 0277 in §6 (with the judgment calls), counts, §7 bullet, §8 entry
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebasing onto `main`, which now holds the extra Case 4181 subjects): cases 24 -> 25, characters (subjects) 428 -> 449, records 212 -> 227; pages in sitemap 680 -> 717. Every local link resolves (26,007 checked), there are no duplicate character slugs, every quoted or italicised phrase in the new bios and captions was checked against the manuscript by script, and the new and changed pages were opened in Chromium at desktop and phone width with no broken images and no horizontal overflow. A separate reader then checked every bio and caption against the manuscript and found 15 slips (for example "four working notes" where the manuscript has three plus the closing log, and Otwin credited with the Unbroken Blood "on his side" when it is his obstacle); all were fixed. `pages`, `genre` and `synopsis_html` are still placeholders. **Open questions for the author** are in the Case 0277 write-up in `AI-HANDOFF.md` §6; the first, whether the Vara of this case and the Vara of Case 0202 are one person, was answered on 2026-11-04: they are.

### [PENDING] Update — Case 2231 (*The Stone of the Clean Hand*): 15 more subjects and a new Catalyst thumbnail

On branch `case-2231-more-subjects`, as a pull request, after the Case 4181 and Case 0277 pull requests had merged (this branch merges `main` in, so Higaide's new page can be linked from the Case 4181 text). The author said the Kiyote Pair's thumbnail on the Catalyst page "is not right" and sent 15 more character sheets for 2231, with the manuscript (revision 7) for context. The manuscript and the original images are **not committed** (the repo is public).

Added:
- `characters/` — 15 pages, in roster order: higaide, priests-boys-of-mikusa, arikuni, yasutsugu, tamenaga, the-examiners-report, soroku, plum-gate-patrons, narimune, miller-of-vilarnau, peire-2231, lo-rog, guiraut, adalais, elis (`peire-2231` because `peire` is Case 4181's)
- `images/characters/` — 30 files (a sheet and a `-thumb` for each new slug)

Edited:
- `tools/build_site.py` — the 15 characters in the `2231` entry; the Catalyst roster image now `characters/the-kiyote-pair-thumb.jpg`; `higaide` first in `PRINCIPALS["2231"]`; the new names linked at first mention in the 2231 and 0202 text; Higaide's links in the 4181 text repointed from `books/2231.html` to his page; a rewritten 4181 `peire` second paragraph; Lo Rog links in Brun's bio and the bowing record; the Gazetteer's Castelmaur, Vilarnau and Lasserra links
- `books/2231.html`, `books/0202.html`, `books/4181.html`, `characters.html`, `scenes.html`, `index.html`, `lore/catalyst.html`, `lore/sable-skin.html`, `sitemap.xml`, and the 2231, 0202 and 4181 character and record pages that gained a link or a related subject (112 HTML files in all) — regenerated from the script
- `AI-HANDOFF.md` — a 15-subject block in §6 (and the wrong "no sheet" sentences in the 4181 block corrected), counts, §7 bullets, §8 entry
- `README.md` — this entry, the "Where things stand" paragraph and the `2231-stone-thumb.jpg` note
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after merging `main`, which now holds Case 0277, and rebuilding): cases 25 (unchanged), characters (subjects) 449 -> 464, records 227 (unchanged); pages in sitemap 717 -> 732. Every local link resolves (26,870 checked), and the new and changed pages were opened in Chromium at desktop and phone width. `pages`, `genre` and `synopsis_html` are still placeholders. **Open questions for the author** are in `AI-HANDOFF.md` §6 (the 2231 "15 more Subjects" block): Higaide's departure year (twentieth on his sheet, nineteenth in the manuscript), Peire's two sheets (grey eyes and no scar in 4181, hazel eyes and a scar in 2231), which woman of Ermengarda's line is Elis's great-grandmother, the Examiner's report's shelf-time, the unnamed second man on Sōroku's sheet and fourth man on the Plum Gate sheet, and the Priests' Boys count.

### [PENDING] Update — Higaide listed in Fossa and The Sable Skin, and his page shows all three cases

On branch `higaide-across-three-cases`, as a pull request, because other sessions work on the repo. The author asked that Higaide exist in Fossa (0202), The Stone of the Clean Hand (2231) and The Sable Skin (4181), and that his character page show the related novels. He already had one page, filed under Case 2231, and was only named in prose in the other two. A subject still has **one page and one portrait** (the generator keys every character slug to a single case), so nothing was duplicated or invented: a new `ALSO_IN` table in `tools/build_site.py` lists the other cases a subject appears in.

Edited:
- `tools/build_site.py` — the `ALSO_IN` table (Higaide: 0202 and 4181, each with a short role line for his page's case card and a one-sentence note for that case's roster, written only from what the existing 2231, 0202 and 4181 pages already say); `roster_of()` (a case's own subjects plus the shared ones); `principals_of`, `subjects_section_html` and `_check_principals` use it, and the check also verifies every `ALSO_IN` entry; `character_entry_html` takes the case it is shown in and then uses that case's note and says "filed under Case 2231"; `character_detail_body` draws one "Appears In" card per case with its role line (2231 "Protagonist", 0202 "Carried over from Case 2231", 4181 "Main character, carried over from Case 2231"); `characters_page_body` gives his single entry every case slug and tag, so `characters.html?case=0202` and `?case=4181` find him; `higaide` added to `PRINCIPALS["0202"]` (last) and `PRINCIPALS["4181"]` (first, since the author calls him its main character); one `RELATED_THEMES` row linking 0202 and 4181 through him
- `js/site.js` — the Subjects/Records filter matches a case by token, so one entry can belong to several cases
- `characters/higaide.html`, `books/0202.html`, `books/4181.html`, `characters.html` — regenerated from the script
- `characters/abbess-of-the-vineyard-convent.html`, `barge-hand.html`, `carpenter.html`, `donkey.html`, `eschwin-aunt.html`, `king-ramon-iii.html`, `nailer.html`, `strain-h-202.html` — each shows Higaide among its Related Subjects, because that list falls back to the case's principals and he is now one; on 4181 pages he is first, so the seventh principal drops off the six
- `AI-HANDOFF.md` — §2 note on shared subjects and a §3 update
- `README.md` — this entry
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebuilding on `main` at "Case 3001: set genre to Fiction / Fantasy / Epic"): cases 25, characters (subjects) 464 and records 227, all unchanged (a shared subject is counted once, under its home case); pages in sitemap 732 (unchanged). Case rosters: 0202 now lists 28 (27 own and Higaide), 4181 lists 55 (54 and Higaide), 2231 stays 58. Every local link resolves (28,476 checked), there are no duplicate character or scene slugs, and Higaide's page, the two case pages and the Subjects index (including `?case=` for 0202, 4181, 2231 and a control, and a search for "fossa") were opened in Chromium at desktop and phone width with no horizontal overflow. **Judgment calls for the author:** (1) Higaide is a *principal* in Fossa as well as in The Sable Skin; his role in Fossa is taken from its records (he learns the dialect, holds the Throat with Sir Bertran, lays out the famine trench), so move him to the folded list if he should not lead there. (2) On the Related Cases panels, Fossa and The Sable Skin now name each other ("Same stranger"); the panel shows six cards at most, so one older card on each page (Case 0000 on Fossa's, Case 1268 on The Sable Skin's) no longer fits. (3) Cases 1414, 0333 and 0456, where the manuscripts say he returns, are not on the site, so they are not listed.

### [PENDING] Update — Case 0113 (*The Dog Is Not in It*): new 42-subject case

On branch `case-0113-the-dog-is-not-in-it`, as a pull request rather than straight into `main`, because other sessions work on the repo (`main` was fetched before the work and before the push). The author sent the cover, the manuscript (`Case_0113_The_War_the_Dog_Never_Fought_2026-10-11_1705PM_GMT_7.md`) and the publication-prep file (`The_War_the_Dog_Never_Fought_publication.MD`) "for context", and 42 character sheets in three batches, with "include the description on the page too". The manuscript and the publication file were used for the bios and the description and are **not committed** (the repo is public), nor are the original images. The manuscript and the publication file are titled *The War the Dog Never Fought*; the page uses the cover's title, *The Dog Is Not in It*.

Added:
- `books/0113.html` — Case 0113, coming-soon (no purchase link or page count; the description and a Fiction / Fantasy / Historical genre are set)
- `characters/` — 42 pages, the six principals first, then roughly story order: kolo, fode, doni, sana, sekou, alassane, founding-ancestor, caravan-master, soriba, damba, tiemoko, household-recounter, balla, sitting-elders, treasury-clerk-first-entry, awa, binta, sata, bakary, hawa, dembele, bantaran-horse-lords, wardens-of-the-road-stations, treasury-clerk-household-accounts, nyeleni, bantaran-poet, mansa, tuma, boy-at-the-market-gate, kassa, kassas-servant, mory, spear-thrower, ghelo-pan-workers, captains-council, awas-riders, bocar, bocars-daughter, hawas-delivery-boy, sira, awas-nephew, hawas-granddaughter
- `images/covers/0113.jpg`; `images/share/cover-0113.jpg` (square link preview, made by `tools/make_share_images.py`); `images/characters/` — 84 files (a sheet and a `-thumb` for each of those 42 slugs)

Edited:
- `tools/build_site.py` — a full `0113` `BOOKS` entry (42 characters, `catalyst` The Immortal Cell, `envoy` Observer 640, no scenes) and a `PRINCIPALS` entry
- `books.html`, `characters.html`, `index.html`, `sitemap.xml`, `lore/cultivator.html`, `lore/catalyst.html`, and the Related Cases card on `books/0188.html` (same Mythic catalyst class) — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 0113 in §6 (with the judgment calls), the §1 count, a §7 bullet, a §8 entry
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebuilding on `main` at "Merge pull request #18 from killythirsk/higaide-across-three-cases"): cases 25 -> 26, characters (subjects) 464 -> 506, records 227 (unchanged); pages in sitemap 732 -> 775; cases awaiting release 15 -> 16. Every local link resolves (28,428 checked), there are no duplicate character slugs, every quoted phrase attributed to the manuscript was checked against it by script, all 42 bios were read against the manuscript (17 slips found and fixed), and the new and changed pages were opened in Chromium at desktop and phone width. `pages` is still a placeholder. **Open questions for the author** are in `AI-HANDOFF.md` §6 (the Case 0113 block): the title shown (cover title, not the manuscript's), the omitted closing line of the description ("Case 0113 in the Case Study archive."), the genre (FIC009030 chosen; the file also lists Science Fiction / General and Fantasy / General), the page count, Observer 1,451 (Yandé) and Queen Yarissa having no sheet and so no page, and a few date slips in the manuscript (Sekou's "thirty-one months" against a war of two years and five months; "the twenty-sixth of Mavren" in Chapter Fifteen against the Uncounted Day; Kolo's age). An independent reader has not yet checked the bios against the manuscript.

### [PENDING] Update — Yield Score explained on the Cultivator page

On branch `yield-score-explainer`, as a pull request, because other sessions work on the repo. The author is adding a scoring system to every case and asked for readers to be taught it on the lore / Cultivator page; each case's own score will be added to its manuscript and its page later. The explanation is taken from Section 2.6 of the Master Canon Guide (2026-11-02) and shown on `lore/cultivator.html` between the definition and the Envoy list: what the casualty line counts, the four layers and their weights, how each is scored, the six classes with their case-number ranges (they set the Disproportion weights), the mythologization rungs, the four bands, and a worked example with **invented figures** that belongs to no case.

Edited:
- `tools/build_site.py` — a `scoring_html` key on the Cultivator `LORE` entry; `lore_detail_body()` renders it as `<section id="yield-score">`; `search_index()` includes it; the Cultivator teaser mentions it
- `css/style.css` — section 17, the site's first table styles (`.table-wrap`, `.score-table`, plus the formula and log blocks)
- `lore/cultivator.html`, `lore.html`, `js/search-index.js` — regenerated from the script
- `AI-HANDOFF.md` — a §3 update and the §7 note on the tier system
- `README.md` — this entry
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals are unchanged (no case, subject or record was added). Every local link resolves (29,223 checked), there are no duplicate character slugs, the printed figures were recomputed from the canon formula (including the worked example, which comes to exactly 58), and the page was opened in Chromium at desktop and phone width with no horizontal overflow at either. **Judgment calls for the author:** (1) the page stops at mythologization rung 6, "Founding", and leaves out the top rung and its clause, the guide's provisional calibration scores, every named case, and the reason the Cultivators keep a score, all of which the guide treats as secret canon or not yet a score of record; (2) the page lists the six catalyst classes with their number ranges, which the site had not documented before (the earlier rename from "Catalyst Tier" moved that off the Catalyst page); (3) the section sits above the Envoy list, so the list starts further down the page and can be moved above it if preferred. No per-case score is shown anywhere yet; the page says a case without one has not been scored yet.

### [PENDING] Update — URLs renamed: books -> cases, characters -> subjects, scenes -> records, lore -> archive

On branch `rename-urls-cases-subjects-records-archive`, opened as a pull request, because the change touches every generated page and other sessions work on the repo. The author asked for the links to follow the headings the pages already used (Cases / Subjects / Records / Archive) and said "Change the link".

Changed:
- `cases.html`, `subjects.html`, `records.html`, `archive.html` replace `books.html`, `characters.html`, `scenes.html`, `lore.html`; `cases/`, `subjects/`, `archive/` replace `books/`, `characters/`, `lore/`. `records/<slug>.html` was already named that way and did not move.
- Every old address is now a small redirect stub (26 cases, 506 subjects, 9 archive pages, the four index pages and the old `lore/catalyst-tier.html` stub), so links already shared keep working, including `characters.html?case=4099` and `books.html#awaiting`. Stubs are `noindex`, point a canonical link at the new address and are not in `sitemap.xml`. The old folders hold stubs only.
- `tools/build_site.py` — every page address, the nav list, canonical / Open Graph / JSON-LD / share URLs, the search index, the sitemap and the in-text cross-links; a new `REDIRECTS` block that writes the stubs. Not renamed: the `"characters"` / `"scenes"` keys in the book data, and all `images/` folders.
- `js/site.js` — one comment. `AI-HANDOFF.md` — §2, §3 (new update), §4 and §10 brought up to date. `README.md` — the folder list and this entry.
- every page — regenerated (nav links and the footer build stamp).

Totals unchanged: cases 26, subjects 506, records 227; pages in sitemap 775. After the rebuild every local link resolves (31,395 checked), no real page links to an old address, and every file in the old folders is a stub. After it is deployed, resubmit `sitemap.xml` in Search Console: all its addresses changed.

### [PENDING] Update — Principals page (`principals.html`, nav item after Subjects)

On branch `principals-tab`, as a pull request, because the nav item touches every generated page. The author asked for a tab for her recurring main characters, figures who appear in more than one novel and sometimes clash with each other.

Changed:
- `principals.html` (new): one card per figure, in this order: Vara, Higaide, Hildegund, Soren, Aurelia. A card has the lead subject's portrait, name, epithets and teaser, an **Appears in** row of case cards (the same markup as a subject page, with the `ALSO_IN` role line where there is one), a computed **Shares a case with** line (Vara and Higaide share Case 0202; Vara and Hildegund share Case 0277), and links to the subject page(s). The cases are derived from the subject data, never typed.
- **Vara is one person**, as the author confirmed on 2026-11-04, and her card says so: the Vara of Case 0202 and the Vara of Case 0277 are the same man. The two pages were first left as they were (`vara`, `vara-0277`); later the same day they were folded into one page, see the next entry.
- `tools/build_site.py` — `NAV`, the `PRINCIPAL_FIGURES` list (under `ALSO_IN`), the card and page builders, a longer `_check_principals()` (the build fails on an unknown or repeated slug, or on a multi-page figure with no note), and the sitemap entry through `page(path=...)`. `css/style.css` — new section 18, and a small spacing change to the nav in section 16 so nine items still fit one row from about 955px up. `AI-HANDOFF.md` — a §3 update, §4 nav list and site map. Every other page — regenerated (nav item and footer build stamp).

Not done: the page is not in the site search (a new result type needs edits in `js/search.js`); Egle has no subject page, so she has no card; Soren and Aurelia show only their one on-site case each; no clash or rivalry is written anywhere, because no page on the site documents one. Totals unchanged: 26 cases, 506 subjects, 227 records; sitemap 776 addresses. **Open questions for the author:** (the two Vara pages, one person as confirmed 2026-11-04, were folded into one afterwards, see the next entry); which documented clashes between Vara, Higaide, Hildegund and the others may be written; where Egle appears and whether she needs a page; which other cases Soren and Aurelia appear in.

### [PENDING] Update — the two Vara pages folded into one

On branch `principals-tab`, with the Principals pull request. The author confirmed on 2026-11-04 that the Vara of Case 0202 (the hermit of Val Muta) and the Vara of Case 0277 are one person, and chose the Case 0277 portrait for him. A subject who appears in several cases has one page plus an `ALSO_IN` row on this site (Higaide is the model), so the two pages are now one.

Changed:
- **`subjects/vara.html` is the one page, filed under Case 0277** (portrait, epithets, teaser and quote from the 0277 sheet), and shows Case 0277 and Case 0202 in **Appears in**. Case 0202's page lists him as a shared subject, and `subjects.html?case=0202` and `?case=0277` both find him. His Principals card lists both cases and still shows "Shares a case with" Higaide (Case 0202) and Hildegund (Case 0277).
- **Bio:** the Case 0277 bio first, then an "In Case 0202: the hermit of Val Muta" heading and the Case 0202 account. **Dropped:** both "Another file has the same hermit ... each case keeps its own page and sheet" cross-references (no longer true), and one sentence, the 0202 sheet's drawn appearance ("The sheet's slim five-foot-ten frame ... sheepskin vest are its own."), because that portrait is no longer shown. Everything the manuscripts say stays; nothing was added or reworded.
- **The old address `subjects/vara-0277.html` is now a redirect stub** to `subjects/vara.html` (same kind as the stubs from the URL rename: `noindex`, canonical link, JavaScript redirect that keeps `?` and `#`, noscript refresh), and so is `characters/vara-0277.html`. Neither is in `sitemap.xml` or the search index, and no page links to them. Unlike `books/`, `characters/` and `lore/`, `subjects/` also holds real pages, so the slug `vara-0277` must never be given to a new subject (the build now checks).
- **Orphaned images, left in place:** `images/characters/vara.jpg` and `images/characters/vara-thumb.jpg` (the Case 0202 sheet). The page uses the existing `vara-0277.jpg` and `vara-0277-thumb.jpg`, which were not renamed; a subject dict can now carry an `"image_stem"` for a portrait whose file is not named after its slug.
- `tools/build_site.py` — the `vara` dict moved into Case 0277, `ALSO_IN["vara"]`, `PRINCIPAL_FIGURES`, `PRINCIPALS["0277"]`, the 0277/0202 `RELATED_THEMES` reason ("Same hermit: Vara appears in both cases"), fourteen links from `vara-0277.html` to `vara.html`, `img_stem()`, and `RETIRED_SUBJECTS` for the stubs. `AI-HANDOFF.md` — §2, §3 (new update, and the earlier 2026-11-04 notes that said the pages were not merged), §4 and §6. Regenerated pages with real changes were committed; footer-stamp-only pages were not.

Totals: 26 cases, **505 subjects (was 506)**, 227 records; sitemap 775 addresses (was 776). **Not fixed, for the author to decide:** Vara's row on Case 0202's page and his Principals card show the Case 0277 epithets ("for nearly the whole of the case, named once"), which read as Case 0277 wording; his page's Related Records are the Case 0277 ones only; the hair-colour question (0202 sheet vs. the publication package's notes) is still open.

### [PENDING] Update — Yield Score and Casualties on Case 0000, and a Casualties count on the home page

On branch `yield-casualties-case-0000`, as a pull request. The author sent the Case 0000 manuscript, revision 3 (`Case_0000_Sword_of_Valeria_2026-11-14_1339PM_GMT_7.md`, not committed; the repo is public), whose header and closing Archival Log now carry a Yield Score and a casualty line, and said to follow the manuscript and not compute the figures. Each case that is scored from now on shows its own Yield Score and Casualties, and the home page counts casualties across the scored cases.

Changed:
- **Case 0000's page** lists **Yield Score: 95 (Reference)** and **Casualties: 2,300 direct / 3,800 total** in its Case File, both copied from the manuscript and each linking to the Yield Score explainer on the Cultivator page.
- **The home counter** has a fourth item after Records: **3,800 Casualties**, with the note "only from 1 case" under it. It is the sum of every scored case's Total, so it grows by itself as more cases get their figures, and the note then reads "from N cases". It links to the explainer. On phones the four counts sit two by two.
- `tools/build_site.py` — optional `"yield_score"` and `"casualties"` fields on a book dict (only Case 0000 has them), `score_items_html()`, `casualty_counter_html()`, and `_check_scores()`, which fails the build on a mismatched or malformed score and never works one out. `css/style.css` — the counter note and the phone layout. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0000.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. No other case page changed, and the Cultivator page is unchanged. **Open questions for the author:** (a) the counter adds up Total (3,800), not Direct (2,300); (b) the layer line the log prints (C, I, D, M and rung) is not shown, because its M names a rung beyond the table on the Cultivator page, and because with those figures the formula there gives about 70, not 95, so the page and the manuscript disagree until one is reconciled.

### [PENDING] Update — Yield Score and Casualties on Case 0000B, and the home count

On branch `yield-casualties-case-0000b`, as a pull request. The author sent the *Pax Aldrovana* manuscript, revision 2 (`Pax_Aldrovana_2026-11-14_1340PM_GMT_7.md`, not committed; the repo is public), whose header and closing ledger print a Yield Score and a casualty line, and asked for the Yield Score and the Casualties counter to be updated.

Changed:
- **Case 0000B's page** lists **Yield Score: 61 (Standard)** and **Casualties: 7,500 direct / 14,000 total** in its Case File, copied as printed, each linking to the Yield Score explainer.
- **The home counter** now reads **17,800 Casualties**, with the note "from 2 cases" (Case 0000's 3,800 plus Case 0000B's 14,000, both Totals).
- `tools/build_site.py` — two fields on the `0000b` dict, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0000b.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. **Open questions for the author:** (a) the manuscript's header says "Case 0000" and calls itself a continuation of the Sword of Valeria, while the site files it as Case 0000B; the figures went on 0000B because Case 0000 already has its own from a different manuscript; (b) Case 0000B is still awaiting release but is counted, since the counter counts any scored case.

### [PENDING] Update — Yield Score and Casualties on Case 0113, and the home count

On branch `yield-casualties-case-0113`, as a pull request. The author sent the *The War the Dog Never Fought* manuscript, revision 4 (`Case_0113_The_War_the_Dog_Never_Fought_2026-11-07_1753PM_GMT_7.md`, not committed; the repo is public), whose header and closing Archival Log print a Yield Score and a casualty line, and asked for the Yield Score and the Casualties counter to be updated.

Changed:
- **Case 0113's page** lists **Yield Score: 69 (Standard)** and **Casualties: 11,900 direct / 45,200 total** in its Case File, copied as printed, each linking to the Yield Score explainer.
- **The home counter** now reads **63,000 Casualties**, with the note "from 3 cases" (Case 0000's 3,800, Case 0000B's 14,000 and Case 0113's 45,200, all Totals).
- `tools/build_site.py` — two fields on the `0113` dict, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0113.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. **Open question for the author:** the site still calls this case *The Dog Is Not in It*, while the manuscript's own title is now *The War the Dog Never Fought*; no rename was made.

### [PENDING] Update — Yield Score and Casualties on Case 0157, and the home count

On branch `yield-casualties-case-0157`, as a pull request. The author sent the *The Golden Catacomb* manuscript, revision 3 (`Case_0157_The_Golden_Catacomb_2026-11-14_1940PM_GMT_7.md`, not committed; the repo is public), whose header and closing Archival Log print a Yield Score and a casualty line, and asked for the Yield Score and the Casualties counter to be updated.

Changed:
- **Case 0157's page** lists **Yield Score: 63 (Standard)** and **Casualties: 11,044 direct / 16,544 total** in its Case File, copied as printed, each linking to the Yield Score explainer.
- **The home counter** now reads **79,544 Casualties**, with the note "from 4 cases" (Case 0000's 3,800, Case 0000B's 14,000, Case 0113's 45,200 and Case 0157's 16,544, all Totals).
- `tools/build_site.py` — two fields on the `0157` dict, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0157.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. **Open question for the author:** the site still calls this case *The Stolen Prince War*, while the manuscript's own title is now *The Golden Catacomb*; no rename was made, and the site's synopsis and roster were not compared with revision 3.

### [PENDING] Update — Yield Score and Casualties on Case 0156, and the home count

On branch `yield-casualties-case-0156`, as a pull request. The author sent the *The Vault of the Carbon Echo* manuscript, revision 6 (`Case_0156_The_Vault_of_the_Carbon_Echo_2026-11-02_1718PM_GMT_7.md`, not committed; the repo is public), whose header and closing Archival Log print a Yield Score and a casualty line, and asked for the Yield Score and the Casualties counter to be updated.

Changed:
- **Case 0156's page** lists **Yield Score: 46 (Marginal)** and **Casualties: 40 direct / 54 total** in its Case File, copied as printed, each linking to the Yield Score explainer.
- **The home counter** now reads **79,598 Casualties**, with the note "from 5 cases" (Case 0000's 3,800, Case 0000B's 14,000, Case 0113's 45,200, Case 0157's 16,544 and Case 0156's 54, all Totals).
- `tools/build_site.py` — two fields on the `0156` dict, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0156.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. **Open questions for the author:** (a) the site still calls this case *The Purging of Charsianon*, while the manuscript's own title is now *The Vault of the Carbon Echo*; no rename was made, and the site's roster and records were not compared with revision 6; (b) Case 0156 is still awaiting release but is counted, since the counter counts any scored case.

### [PENDING] Update — Yield Score and Casualties on Cases 0188, 0202, 0247 and 0277, and the home count

On branch `yield-casualties-cases-0188-0202-0247-0277`, as a pull request. The author sent four manuscripts (`Case_0188_The_Undying_Vow_2026-11-06_0710AM_GMT_7.md`, revision 7; `Case_0202_The_Sun-Turned_Harvest_2026-11-10_0433AM_GMT_7.md`, revision 7; `Case_0247_The_Tear_of_the_Dragon_2026-11-07_1651PM_GMT_7.md`, revision 5; `Case_0277_The_Uncounted_Variable_2026-11-08_2031PM_GMT_7.md`, revision 5; none committed, the repo is public), whose headers and closing Archival Logs print a Yield Score and a casualty line, and asked for the Yield Score and the Casualties counter to be updated.

Changed:
- **Case pages** list, in their Case File and copied as printed, each linking to the Yield Score explainer: **0188** Yield Score 61 (Standard), Casualties 150,000 direct / 380,000 total; **0202** 66 (Standard), 6,400 direct / 8,500 total; **0247** 41 (Marginal), 65 direct / 65 total; **0277** 45 (Marginal), 27 direct / 27 total.
- **The home counter** now reads **468,190 Casualties**, with the note "from 9 cases" (the five cases already scored, 79,598 in all, plus 380,000, 8,500, 65 and 27, all Totals).
- `tools/build_site.py` — two fields on each of the `0188`, `0202`, `0247` and `0277` dicts, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/0188.html`, `cases/0202.html`, `cases/0247.html`, `cases/0277.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 505 subjects, 227 records. **Open questions for the author:** (a) the site still calls Case 0188 *The Songs Never Mention the Cats* and Case 0202 *Fossa*, while the manuscripts' own titles are now *The Undying Vow* and *The Sun-Turned Harvest*; no rename was made, and the site's rosters and records were not compared with these revisions; (b) all four cases are awaiting release but are counted, since the counter counts any scored case; (c) Case 0188's 380,000 is about four fifths of the counter, so the counter is now mostly one case.

### [PENDING] Update — Case 3001: 18 more subjects, and the home Subjects count

On branch `case-3001-more-subjects`, as a pull request. The author sent the case's publication pack (`The_Uncounted_Dinar_publication.MD`, not committed, the repo is public) with its character list, and 19 character sheets, and asked for the new dossiers to be added and the main counter updated.

Changed:
- **18 new subjects on Case 3001**: Sabir, Rashid, Ghanim, Amina's Uncles, the Keeper of the Well, the Caravan's Chief Factor, the Market Children, the Trader Who Carried the News, the Rumor-Chain Woman, Cousin and Trader, the Household Whose Grain Burned, the Provincial Governor, the Garrison Captain, the Courier, Malik's Second Wife, Malik's Children and Malik's Grandchildren. Each page says what the manuscript gives, then what the sheet draws, and marks the age and the visual details as the sheet's. Each has a portrait and thumbnail (36 images) and a redirect stub.
- **The home counter** now reads **523 Subjects** (was 505); the Search and Subjects pages show the same. Case 3001 lists 31 subjects, 25 of them under "additional subjects documented". The Casualties counter is unchanged (468,190, from 9 cases), because the pack has no Yield Score or casualty line for Case 3001.
- **Links:** thirteen phrases in the existing Case 3001 bios that already named these figures now link to them. No wording changed.
- `tools/build_site.py` — 18 subject dicts in Case 3001's list, plus the link edits. `AI-HANDOFF.md` — §3 update and §4 counts. Regenerated pages with real changes were committed; footer-stamp-only pages were not.

Totals: 26 cases, 523 subjects, 227 records; sitemap 793 addresses. **Open questions for the author:** (a) the new Malik's Cousin sheet was not used, because the site already has a different sheet for him; say which should stay; (b) the chief factor's sheet says "Ahmad al-Sa'id" but the character list gives no name, so the page keeps the role as its title and flags the name as the sheet's; (c) sixteen characters in the list have no sheet yet, among them Zaid, so the thief is still not on the site; (d) Case 3001's Yield Score and casualty figures, when its manuscript carries them, can be added the way Case 0000's were.

### [PENDING] Update — Yield Score and Casualties on Case 4099, and the home count

On branch `yield-casualties-case-4099`, as a pull request. The author sent the *The Ledger of a Single Sweetness* manuscript, revision 1 (`Case_4099_The_Ledger_of_a_Single_Sweetness_2026-11-15_1659PM_GMT_7.md`, not committed; the repo is public), whose header and closing Archival Log print a Yield Score and a casualty line, and asked for the Yield Score, the Casualties and the main counter to be updated.

Changed:
- **Case 4099's page** lists **Yield Score: 53 (Standard)** and **Casualties: 43 direct / 43 total** in its Case File, copied as printed, each linking to the Yield Score explainer.
- **The home counter** now reads **468,233 Casualties**, with the note "from 10 cases" (the nine cases already scored, 468,190 in all, plus Case 4099's 43, all Totals).
- `tools/build_site.py` — two fields on the `4099` dict, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/4099.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 523 subjects, 227 records. **Open questions for the author:** (a) the manuscript's Revision Log says revision 1 added a Cast List of 26, a Fibonacci clue in the Sukeko entry of *The Names the Ledger Owed* and a tavern-gossip paragraph at the end of Part Three, Chapter Ten; the site's Case 4099 synopsis, roster and records were not compared with it, and only the two score fields were touched; (b) the log's 43 counts the primary subject (42 collateral and 1 primary), while the site's hook for this case speaks of forty-two names; both are as the manuscript has them.

### [PENDING] Update — Yield Score and Casualties on ten cases (4417, 4420, 2365, 1153, 3001, 2140, 3312, 3887, 4442, 2114), and the home count

On branch `yield-casualties-ten-cases-v2`, as a pull request. The author sent fourteen manuscripts (none committed; the repo is public) and asked for the Yield Score and the Casualties counter to be updated for ten of them: 4417 (*The Iron Stiletto War*, 2026-11-14), 4420 (*The Thermal Vessel War*, 2026-11-14), 2365 (*The Decree of Luminescence*, 2026-11-04), 1153 (*The Eleven-Fingered Mercy*, 2026-11-04), 3001 (*The Uncounted Dinar*, 2026-11-04), 2140 (*The Divine Mill*, 2026-11-03), 3312 (*The Unclouded*, 2026-11-04), 3887 (*The Star Beneath the Mountain*, 2026-11-04), 4442 (*The Ghost-Pick*, 2026-11-15) and 2114 (*The Empty Crown*, 2026-11-03). Each prints a header Yield Score line and a closing Archival Log, which agree.

Changed:
- **Case pages** list, in their Case File and copied as printed, each linking to the Yield Score explainer: **4417** Yield Score 57 (Standard), Casualties 4,008 direct / 6,008 total; **4420** 72 (Strong), 5,824 direct / 5,828 total; **2365** 71 (Strong), 2,310 direct / 3,494 total; **1153** 54 (Standard), 1,974 direct / 1,974 total; **3001** 48 (Marginal), 313 direct / 354 total; **2140** 64 (Standard), 5,870 direct / 18,420 total; **3312** 45 (Marginal), 10 direct / 193 total; **3887** 72 (Strong), 40,000 direct / 90,000 total; **4442** 52 (Standard), 480 direct / 600 total; **2114** 52 (Standard), 338 direct / 353 total.
- **The home counter** now reads **595,457 Casualties**, with the note "from 20 cases" (the ten cases already scored, 468,233 in all, plus 6,008, 5,828, 3,494, 1,974, 354, 18,420, 193, 90,000, 600 and 353, all Totals).
- `tools/build_site.py` — two fields on each of the ten dicts, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (the ten `cases/<slug>.html` pages and `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 523 subjects, 227 records. **Open questions for the author:** (a) the site still calls 4420 *The Vessel of the Betrayed Host*, 1153 *The Second Hand*, 2140 *The Third Grain*, 3312 *The Debt Is Settled*, 3887 *The Sin of Small Proof* and 2114 *A Fraction of an Inch*, while the manuscripts' own titles are now *The Thermal Vessel War*, *The Eleven-Fingered Mercy*, *The Divine Mill*, *The Unclouded*, *The Star Beneath the Mountain* and *The Empty Crown*; no rename was made, and the site's synopses, rosters and records were not compared with these revisions; (b) 2140, 3312, 3887, 4442 and 2114 are awaiting release (the last four are cover-only) but are counted, since the counter counts any scored case; (c) Cases 0188 (380,000) and 3887 (90,000) together are about 79% of the counter; (d) the upload also held manuscripts for 3115, 2231, 1268 and 4181, which were not asked for and stay unscored.

### [PENDING] Update — Yield Score and Casualties on Cases 4555 and 4438, and the home count

On branch `yield-casualties-cases-4555-4438`, as a pull request. The author sent the *The Vessel of Unmediated Grace* manuscript, revision 1 (`Case_4555_The_Vessel_of_Unmediated_Grace_2026-11-15_1716PM_GMT_7.md`), and the *The Heavenly Thunder-Serpent* manuscript, revision 7 (`Case_4438_The_Heavenly_Thunder-Serpent_2026-11-15_1728PM_GMT_7.md`), neither committed (the repo is public), and asked for the Yield Score and Casualties to be added for both. Each prints a header Yield Score line and a closing Archival Log, which agree.

Changed:
- **Case pages** list, in their Case File and copied as printed, each linking to the Yield Score explainer: **4555** Yield Score 78 (Strong), Casualties 3,000 direct / 3,000 total; **4438** Yield Score 73 (Strong), Casualties 1,019 direct / 3,019 total.
- **The home counter** now reads **601,476 Casualties**, with the note "from 22 cases" (the twenty cases already scored, 595,457 in all, plus 3,000 and 3,019, both Totals).
- `tools/build_site.py` — two fields on each of the two dicts, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (`cases/4555.html`, `cases/4438.html`, `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 523 subjects, 227 records. **Open questions for the author:** (a) the site's rosters, records and synopses for 4555 and 4438 were not compared with these revisions (4555's revision 1 added a Cast List of 20 and a Fibonacci clue; 4438's revision 7 added a Cast List of 21 and describing paragraphs); only the two score fields were touched; (b) 4438's Total (3,019) is 2,000 above its Direct (1,019); the manuscript's Revision 7 note says the total adds a flagged figure for the unnumbered siege to the stated deaths. Both are copied as printed.

### [PENDING] Update — Yield Score and Casualties on Cases 3115, 2231, 1268 and 4181, and the home count

On branch `yield-casualties-cases-3115-2231-1268-4181`, as a pull request. The author asked which cases still had no Yield Score and no Casualties (these four), then sent the manuscripts (`Case_3115_The_Listening_Water_2026-11-04_1353PM_GMT_7.md`, `Case_2231_The_Stone_of_the_Clean_Hand_2026-11-09_1034AM_GMT_7.md`, `Case_1268_The_Eleventh_Astral_Dream_2026-11-03_1416PM_GMT_7.md` and `Case_4181_The_Sable_Skin_2026-11-14_1333PM_GMT_7.md`), none committed (the repo is public), and asked for the counter to be updated. Each prints a header Yield Score line and a closing Archival Log, which agree.

Changed:
- **Case pages** list, in their Case File and copied as printed, each linking to the Yield Score explainer: **3115** Yield Score 54 (Standard), Casualties 1,200 direct / 1,200 total; **2231** Yield Score 68 (Standard), Casualties 4,188 direct / 4,196 total; **1268** Yield Score 57 (Standard), Casualties 1,211 direct / 1,511 total; **4181** Yield Score 75 (Strong), Casualties 1,400 direct / 38,000 total.
- **The home counter** now reads **646,383 Casualties**, with the note "from 26 cases" (the twenty-two cases already scored, 601,476 in all, plus 1,200, 4,196, 1,511 and 38,000, all Totals). Every case on the site is now scored.
- `tools/build_site.py` — two fields on each of the four dicts, nothing else. `AI-HANDOFF.md` — §3 update. Regenerated pages with real changes were committed (the four `cases/<slug>.html` pages and `index.html`); footer-stamp-only pages were not.

Totals unchanged: 26 cases, 523 subjects, 227 records. **Open questions for the author:** (a) the site still calls 1268 *Independent Observation*, while the manuscript's own title is *The Eleventh Astral Dream*; no rename was made, and the site's synopses, rosters and records for all four cases were not compared with these revisions; (b) all four are awaiting release but are counted, since the counter counts any scored case; (c) Case 0188 (380,000) is about 59% of the counter and 3887 (90,000) another 14%; (d) the layer lines the logs print reconcile with the formula on the Cultivator page and were not added to the site.

### [PENDING] Update — Case 3001: 16 more subjects, and the home Subjects count

On branch `case-3001-last-16-subjects`, as a pull request. The author sent 16 more character sheets ("add more"). I read the character list in `The_Uncounted_Dinar_publication.MD` this time (still not committed, the repo is public); the 16 sheets are exactly the characters the Case 3001 entry above listed as having no sheet, so Case 3001 now has a page for every character in the list. Built on top of the Yield Score and Casualties updates already on `main`.

Changed:
- **16 new subjects on Case 3001**: Malik's Mother, the Traveler of Amina's Childhood, the Trader's Assistant, the Banu Harith Rider, Sulayman's Nephews, Salim, Zaid, Zaid's Mother, the Retired Caravan-Master, the Spice-Factor, the Wine-House Boy, the Wine-House Owner, Sulayman's Youngest Granddaughter, the Banu Harith Guard, the Village Well-Keeper and the Passing Grain-Merchant. Same pattern as before: what the manuscript gives, then what the sheet draws, with age and visuals marked as the sheet's. 32 images and 16 redirect stubs.
- **The home counter** now reads **539 Subjects** (was 523); Search and Subjects show the same. Case 3001 lists 47 subjects, 41 of them under "additional subjects documented". The Casualties counter is untouched (646,383, from 26 cases).
- **Links:** twenty-two phrases in existing Case 3001 bios now link to the new pages. One changes wording: Nur's page now says the wine-house's own boy finds Zaid, as the character list states.
- `tools/build_site.py`, `AI-HANDOFF.md` (§3 update, §4 counts) and this file. In `AI-HANDOFF.md` I also put back together the Case 3001 entry above, whose first line and place had been lost when other updates were merged around it. Footer-stamp-only pages were not committed.

Totals: 26 cases, 539 subjects, 227 records; sitemap 809 addresses. **Open questions for the author:** (a) the earlier open questions about the Malik's Cousin sheet and the chief factor's name still stand; the question about Case 3001's Yield Score is settled, since it is on `main`; (b) the manuscript makes the sentry half the rider's age, but the rider's sheet says 25 and the sentry's says 15 to 17, so one of the sheets (or the manuscript's wording) needs to give; the rider's page says the sheets disagree; (c) the retired caravan-master and the spice-factor are placed in Zaid's wine-house because the pack's wine-house image prompt (Chapter VIIB) puts them there, not because their one-line entries say so; say if that is wrong; (d) the village well-keeper and the passing grain-merchant are new pages, separate from the earlier Keeper of the Well at Malik and Amina's wedding; (e) Qasim's sealed account, the pack's second key story element, has no page and no sheet.

### [PENDING] Update — Case 0000B: 18 more subjects, and the home Subjects count

On branch `case-0000b-new-subjects`, as a pull request. The author sent the *Pax Aldrovana* publication pack (`Pax_Aldrovana_publication.MD`), the manuscript (`Pax_Aldrovana_2026-11-14_1340PM_GMT_7.md`, revision 2) and 18 character sheets, and asked for "new dossier for 0000B". Neither text file is committed, since the repo is public. Case 0000B already had 19 subjects and its Yield Score and casualty figures; this adds the new sheets to its roster.

Changed:
- **18 new subjects on Case 0000B**: Ardenwake Children, Ardenwake Mothers, the Dying Kam, Branimir's Great-Grandmother, Branimir's Sons, Adouma, the Aldrovan Princess (Dorenzo's Refusal), the Foreign Ambassador, the Dowager Queen, the two Betrothed Pilgrims (groom and bride), the Aldrovan Noble, the Court Fool, the Corvane Soldiers, the Corvane Officer, the Corvane Archer, the Aldrovan Defenders (the Three Hundred) and the Junior Corvane Auditor. What the manuscript gives first, then what the sheet draws, with ages and looks marked as the sheet's. 36 images and 18 redirect stubs.
- **The home counter** now reads **557 Subjects** (was 539); Search and Subjects show the same. Case 0000B lists 37 subjects. The Casualties counter is untouched.
- **Links:** Yorbulan's and Branimir's bios now link to the Dying Kam and to Branimir's Great-Grandmother.
- `tools/build_site.py`, `AI-HANDOFF.md` (§3 update, §4 count) and this file. Footer-stamp-only pages were not committed.

Totals: 26 cases, 557 subjects, 227 records; sitemap 827 addresses. **Open questions for the author:** (a) ages: the nine older 0000B pages now follow the pack (Vasarion 58, Aimeric 41, Ganeth 55, Kest 40, Massinen 76, Dorenzo 46, Branimir 53, Coren 49, Verrin 46), but their sheet images still print the old ages and looks and need redrawing; (b) the manuscript's archer is a man ("the men around him"), so check the sheet matches the intent; (c) the pack's Part 2 calls the manuscript's case "Case 000", while the manuscript and the site read Case 0000; (d) 0000B's `pages`, `genre` and `synopsis_html` are still placeholders (the pack has a description and genre codes but no page count); (e) Xu Lian has no 0000B sheet and is not in the roster, and about 25 more Part 2 characters still have none (listed in `AI-HANDOFF.md`).

### [PENDING] Update — Case 0233 (*Only a Little*): new 17-subject case

On branch `case-0233-only-a-little`, as a pull request. The author sent the manuscript (`Case_0233_The_Obliging_Sky_2026-11-08_0659AM_GMT_7.md`, revision 6), the publication-prep file (`The_Obliging_Sky_publication.MD`, "for context"), the cover and 17 character sheets, with "add Case 0233 : Only a Little". Neither text file is committed, nor are the original images (the repo is public). The manuscript and the publication file are titled *The Obliging Sky*; the page uses the cover's title, *Only a Little*. Built on `main` after PR #36 (Case 0000B's 18 subjects).

Added:
- `cases/0233.html` — Case 0233, coming-soon (no purchase link, page count, genre or description; the Yield Score and Casualties are on the page)
- `subjects/` — 17 pages, the six principals first, then roughly story order: ketevan, observer-506, mzia, zurab, guaram, lomi, orvan, tinatin, levan-0233, rati, the-old-bow-tender, bakar, otia, gela, ioseb, nakuri-pilgrim-woman, mesvana-mill-shrine-keeper (`levan` was taken, so Levan of Kharzeni is `levan-0233`), plus 17 redirect stubs in `characters/`
- `images/covers/0233.jpg`, `images/covers/0233-bow-thumb.jpg` (a crop of the cover, for the Catalyst card); `images/share/cover-0233.jpg` (square link preview, made by `tools/make_share_images.py`); `images/characters/` — 34 files (a sheet and a `-thumb` for each of the 17 slugs)

Edited:
- `tools/build_site.py` — a full `0233` `BOOKS` entry (17 characters, `catalyst` The Thirteen-Arrow Bow, `envoy` Observer 506, no scenes, **Yield Score 73 (Strong)** and **Casualties 7,360 direct / 156,360 total**, copied as printed in the manuscript), a `PRINCIPALS` row, and one sentence each in the Cultivator, Catalyst and Threefold Crown lore texts
- `cases.html`, `subjects.html`, `index.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `archive/cultivator.html`, `archive/catalyst.html`, `archive/threefold-crown.html` — regenerated from the script
- `AI-HANDOFF.md` — Book write-up for 0233 in §6 (with the judgment calls), a §3 update, a §7 bullet, and the §1 and §4 counts
- `README.md` — this entry and the "Where things stand" paragraph
- every other page — footer "Site last built" stamp and cache-bust query only, deliberately not committed

Totals (counted after rebuilding on `main` at "Merge pull request #36 from killythirsk/case-0000b-new-subjects"): cases 26 -> 27, subjects 557 -> 574, records 227 (unchanged); pages in sitemap 827 -> 845; the home Casualties counter 646,383 -> 802,743, "from 27 cases". Every local link resolves (33,342 checked), there are no duplicate character slugs in the new entry, every bio was read against the manuscript (several slips found and fixed), and the new case page, a subject page and the Threefold Crown page were opened in Chromium. `pages`, `genre` and the description are still placeholders. **Open questions for the author:** (a) the title shown (cover title, not the manuscript's *The Obliging Sky*); *Only a little* is the closing phrase of the rite and the Epilogue's Fourth-Cup formula; (b) the page count, genre and description (the publication file lists Fiction / Fantasy / Epic, Historical, Dark Fantasy; none was entered); (c) sixteen named characters (Nestan, Medea, Mirdat, Gurgen, Otar and others) have no sheet, so no page; (d) several sheets differ from the manuscript, each said on its page: Mzia's age line, Zurab's throne scene, Ioseb's fee schedule and many shafts, the Nakuri woman's child and snow, Otia's death at his wheel, Guaram's paper-handing king; (e) the manuscript says both the first request and the three burned arrows are "the only" things that cost nothing; the pages follow the Closing Note, which names both; (f) the `PRINCIPALS` row (Ketevan, Observer 506, Mzia, Zurab, Guaram, Lomi) is a first pass.

### [PENDING] Update — Case 0000B batch two: 18 more subjects, a redrawn Verrin and the Plinth Hall

On branch `case-0000b-batch-two`, as a pull request, built on `main` after PR #36 (the first 0000B batch) and PR #37 (Case 0233). The author sent 20 more sheets ("Batch two, continue"). The manuscript and publication pack from the first batch were reused; neither is committed, since the repo is public.

Changed:
- **18 new subjects on Case 0000B**: Yorbulan's Sons, the Senior Priest (Second Century), the Knight of the Eastern Gate, the Girl Not Quite Three and her Mother, the Thief, the Grieving Mother, the Soldier of the Ninth Siege, the Scholar of the Vigil, the Three Keepers (Who Shared Rations), the Keeper Who Pressed Gently, the Earliest-Rotation Keeper, the Keeper of the Wedding-Loaf, the Newly Assigned Keeper, the Senior Keeper (After the Rout), the Founder of the Vigil, the Keeper Who Found Her and the Junior Observer. What the manuscript gives first, then what the sheet draws. 36 images and 18 redirect stubs.
- **Verrin** has a redrawn sheet at 46 (the pack's age): new image, and a bio that now tells what the manuscript says about him as well as what the sheet draws.
- **The Plinth Hall of Ardenwake**, a place sheet, is a new **Gazetteer** in the Archive (not a subject), listed on Case 0000B's page. Twelve places, each drawn from the manuscript. A gazetteer can now label its image a sheet instead of a map. *(Superseded 2026-11-23: the author said it is a subject of Case 0000B, and it is one now; see the last entry in this log.)*
- **The home counter** now reads **592 Subjects** (was 574). Case 0000B lists 55 subjects. The Casualties counter is untouched.
- Yorbulan's bio links to his sons. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Gazetteers note, the §4 count) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 592 subjects, 227 records; sitemap 845 -> 864 addresses. **Open questions for the author:** (a) five sheets disagree with the manuscript: the Keeper Who Found Her is "he" in the text but drawn as an old woman, the Junior Observer is "she" but reads as a young man, the Newly Assigned Keeper's anchorite panel draws a bearded man, the Wedding-Loaf panel draws the Anchorite out at a festival instead of enclosed, and the Thief's panels say "Keep" where the text has the cathedral; (b) eight of the nine older sheets (Vasarion, Aimeric, Ganeth, Kest, Massinen, Dorenzo, Branimir, Coren) still print the old ages and looks; (c) the Old Keeper, the Senior Keeper (Aveline's Visit) and the Original Filer still have no sheet, and neither does Xu Lian; (d) the earlier open items on 0000B (the archer's sex, "Case 000" in the pack, placeholder pages/genre/synopsis) still stand.

### [PENDING] Update — Case 0233 batches two and three: 27 more subjects, and the Bow gets a page

On branch `case-0233-batch-2`, as a pull request, built on `main` after PR #38 (Case 0000B batch two). The author sent 27 more sheets for Case 0233 in two lots ("this is batch 2 for 0233, add to repo", 20 sheets; then "this is final batch", 7 sheets). The manuscript and publication file from the first lot were reused; neither is committed, since the repo is public.

Changed:
- **27 new subjects on Case 0233**, appended after `mesvana-mill-shrine-keeper` in groups (Council, Wardens, Ormeli, priests, court): Gurgen, Otar (`otar-0233`), Sandro (`sandro-0233`), Archil, Tamaz, Revaz, Shalva, Bidzina, Giorgi, Nestan, Tsitela, the Yellow Dog of Tsitela's Line, Davit, Medea, the Potboy of the Fourth Cup, the Steward of Ormeli, Ketevan's Ledger, the Archivist of Ormeli, Eliso, Vache, Shio, Mirdat, the Palace Cook, the Corps Clerk, **The Thirteen-Arrow Bow**, the Vintner of Mesvana and Mesvana's Hound. Same pattern as the first lot: the story from the manuscript, then what the sheet draws, with ages, looks, panel names, scene captions and printed lines marked as the sheet's. 54 images and 27 redirect stubs. `otar` and `sandro` were taken by other cases, hence the `-0233` slugs.
- **The Bow now has its own page.** Its Catalyst card on the case page links to `subjects/the-thirteen-arrow-bow.html` with the new sheet's thumbnail, instead of `cases/0233.html` with the cover crop (`images/covers/0233-bow-thumb.jpg`, now unused and left in place).
- **The Vintner of Mesvana and Mesvana's Hound exist only on their sheets.** The manuscript has no vintner with a dog and no such meeting; their pages say so and tie themselves only to what the manuscript does give (the Elara host's survivors going home by the mule roads, the mill-shrine at Mesvana).
- **Older bios relinked.** Names that were plain text with "has no sheet in this case and so no page here" (Nestan, Mirdat, Gurgen, Otar, Shio, Medea, Giorgi, Shalva, Archil, Tamaz, Davit) are now links, and the nine "no page here" sentences are gone; the Threefold Crown lore page links Gurgen and Otar.
- **Home counter** now reads **619 Subjects** (was 592). Casualties unchanged. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the §4 count, the Case 0233 write-up and the §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 619 subjects, 227 records; sitemap 864 -> 891 addresses. Every local link resolves (35,103 checked), every quoted or italicised phrase in the new bios was checked against the manuscript by script (the few that were spliced across narration, or that were really the sheet's wording, were fixed or relabelled), a separate reader then checked every bio's story claims against the manuscript (13 slips found and fixed: a wrong "that night", a mislabelled log, "centuries" for "a century", over-specific dates), one older error was corrected (Tinatin's death in the first week of Averin is of the fourteenth year, not the thirteenth, so her epithet changed), and all 27 pages were opened in Chromium at desktop and phone width with no broken images and no horizontal overflow. **Open questions for the author:** (a) the Vintner and the Hound: are they meant to be in the manuscript, or are they sheet-only extras? (b) the Case 0233 Principals row is still the first six (Ketevan, Observer 506, Mzia, Zurab, Guaram, Lomi); Mirdat and Nestan may belong there now; (c) the Steward of Ormeli, Ketevan's steward across forty years in the manuscript, is drawn as one man of 50; the manuscript never says it is one man; (d) sheets print lines the manuscript does not have (Vache, the Potboy, the Bow's "Thirteen for the world. One for the Receiver.", Otar) and say so on their pages; (e) Shio's sheet has him killed by the first stones, the manuscript by the second; (f) Case 0233's `pages`, `genre` and `synopsis_html` are still placeholders.


### [PENDING] Update — Case 0233 records: 14 paintings added

On branch `case-0233-batch-2`, in the same pull request as the 27 extra subjects (PR #39). The author sent 14 painted scene images with "this is the records, continue". They arrived unnamed and unordered, so **the slugs, titles, order and captions are mine and not the author's**: each painting was matched to a scene by reading it against the manuscript, and the captions follow the manuscript (dates, numbers and quoted phrases are its own); where a painting differs, the difference is only in the image's alt text.

Added:
- **14 records on Case 0233**, in manuscript order: `a-fletcher-who-asked-only-for-bread`, `a-rain-for-tsitela`, `asked-a-little-given-a-little`, `the-unclaimed-cup`, `the-smallest-ladle`, `the-mercy-vote`, `the-king-on-the-wall`, `picked-by-the-sky`, `the-best-sleep-of-his-life`, `otias-bread`, `three-arrows-not-asked`, `counting-them-in`, `the-loveliest-sky-in-orvaneti`, `a-plain-arrow-at-noon`. Each has its own page under `records/`, a card in the case page's Records carousel, an entry in the Records index and the search index, and a link to the subjects it shows (Ketevan, Nestan, Tsitela, Mirdat, Sandro, Medea, Tinatin, Lomi, Shio, Gela, Otia, Levan, Shalva, Archil, Observer 506 and the Bow).
- `images/scenes/` — 28 files (`<slug>.jpg`, 1000 px long edge, and `<slug>-grid.jpg`, 450 px). The original PNGs are not committed.

Changed: `tools/build_site.py` (Case 0233's `"scenes"`), `AI-HANDOFF.md` (a §3 update, the Case 0233 write-up and the §7 bullet), this file; regenerated `cases/0233.html`, `records.html`, `index.html`, `search.html`, `js/search-index.js`, `sitemap.xml` and the 17 subject pages that now list a record. Footer-stamp-only pages were not committed.

Totals: 27 cases, 619 subjects, **records 227 -> 241**; sitemap 891 -> 905 addresses. Every local link resolves (35,769 checked), there are no duplicate record slugs, all 14 are in the sitemap and the search index, and the case page and six record pages were opened in Chromium at desktop and phone width with no broken images and no horizontal overflow. **Open questions for the author:** (a) are the titles and the order right? (b) should any record carry more subjects (Lomi at the Mercy Vote, Guaram on the wall and Nestan in `counting-them-in` appear in the paintings but are not named in the captions)? (c) the paintings differ from the manuscript in small ways (a round sack for the fletcher's long bundle, feathered arrows in the forge, an adult Medea, a mastiff beside the king at the vote); are they meant to stand?

### [PENDING] Update — Case 3312: 19 subjects, and the home Subjects count

On branch `case-3312-dossiers`, as a pull request, built on `main` after PR #39 (Case 0233 batches two and three). The author sent 19 character sheets and the publication package `The_Unclouded_publication.MD` with "read repo, add this dossier of 3312". The package is not committed, since the repo is public. Case 3312 was a cover-only stub; it is now a coming-soon case with a roster.

Changed:
- **19 new subjects on Case 3312**: Moritane, Norimasa, Ennen, Sadatomo, the Observer (`observer-3312`), Genzo's Eldest Son, the Head Gardener of Kagetani, the Drummer Boy of Takashiro, the Man Who Laid the First Notched Stick, the Older Brother of the Boy at the Field Shrine, the Junior Brother of Jakuen-ji, the Steward Who Announces the Extension, the Man from a Neighboring Village, Sachi's Brother, the Magistrate Sent by the Overlord, the Overlord Three Provinces Off, and the Minister of the Left, the Minister of the Right and the Boy-Sovereign of Himuro (each `-3312`). What the manuscript's character bible gives first, then what the sheet draws, with ages, looks, panel names, scene captions and printed lines marked as the sheet's. 38 images and 19 redirect stubs.
- **The roster row** (`PRINCIPALS["3312"]`) is new: Moritane, Norimasa, Ennen, Sadatomo, the Observer and Genzo's Eldest Son. That choice is mine.
- **The Himuro court stays separate from Case 2231's.** The three Himuro pages say so and point at Arikuni, Sukenori and the 2231 Boy-Sovereign, since the ages differ and nothing in the pack says they are the same people.
- **The home counter** now reads **638 Subjects** (was 619). Case 3312 lists 19 subjects. The Casualties counter and 3312's Yield and Casualties are untouched. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the §7 bullet and the headline counts) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 638 subjects, 241 records; sitemap 905 -> 924 addresses. Every local link on the changed pages resolves (2,374 checked), every quoted or italicised phrase presented as the book's own was run against the package by script, the story claims were checked by hand against the character bible (slips found and fixed, among them an epithet that said "not the steward Isamu met before" where the text says only "a steward he did not recognize", and Sachi's gender, which is the pack's choice and now said so), and all 19 pages plus the case page were opened in Chromium at phone and desktop width with no broken images and no horizontal overflow. **Open questions for the author:** (a) are 3312's Ministers of the Left and Right and its Boy-Sovereign the same people as 2231's Arikuni, Sukenori and Boy-Sovereign? (b) the site calls the case *The Debt Is Settled* with the hook "Eleven. Collateral. Recalculated. Unfalling. Cold.", while the manuscript is *The Unclouded* and the package's cover words are "doubt. debt. blossom. eleven. ash."; which should stand? (c) 13 characters still have no sheet (Isamu, Chiyo, Kiyo, Tadaie, Genzo, Sachi, the Boy at the field shrine, the Carter, Moritane's Grandmother, Father and Nearest Cousin, the Steward who closes the accounts, the Widowed sake-house keeper), and the package's Part 7 (the cartographer's gazetteer and map brief) was not attached; (d) two sheet-only lines are labelled on their pages, "Himuro no Miya" and "The garden remembers."; (e) the Notched-Stick man's last scene shows the pile already built where the manuscript has him start it; (f) pages, genre and synopsis for 3312 are still placeholders.

### [PENDING] Update — Case 0000B's last subject and fifteen gazetteers

On branch `case-0000b-last-and-gazetteers`, as a pull request, built on `main` after PR #40 (Case 3312). The author sent 16 images with "the last dossier 0000B / gazetter of 0113 0157 0188 0233 0277 1153 1268 2114 2140 3001 3115 3312 3887 4099 4438": one character sheet for Case 0000B and fifteen maps. The manuscript and pack from the earlier 0000B batches were reused; neither is committed, since the repo is public.

Changed:
- **1 new subject on Case 0000B**: the Senior Keeper (Aveline's Visit), the keeper who writes one line about Empress Aveline's visit in his private journal. The sheet gives him 55; the manuscript gives the visit, the line and the Empress's words. 2 images and 1 redirect stub. The Senior Keeper (After the Rout) now says, in one sentence, that the manuscript does not say whether he is this man and that the sheets draw two different men.
- **15 new gazetteers** in the Archive, one per map, in the author's order: Danjeri (0113), the Golden Catacomb (0157), Amritavana (0188), the Obliging Sky (0233), the Uncounted Variable (0277), the Eleven-Fingered Mercy (1153), Aldemark (1268), Evaren (2114), the Divine Mill (2140), the Uncounted Dinar (3001), Qinghe (3115), the Unclouded (3312), the Star Beneath the Mountain (3887), the Ledger of a Single Sweetness (4099) and the Yan Empire (4438). Each has the map, an "About the Map" note, a note on every place the map labels drawn from that case's files, and a Gazetteer card on the case page. 30 map images and 15 `lore/` redirect stubs.
- **Where the files are silent, the page says so** ("Marked on the map; no case file describes it yet"), and each page lists what the map draws without a label. Where a case has no subjects on the site yet (2114 and 3887) its gazetteer is a list of the map's places and says so.
- **The map's title is not always the site's.** Six maps carry the manuscript's own title, which the site does not show (the Divine Mill is Case 2140, which the site calls *The Third Grain*; the Unclouded is 3312, *The Debt Is Settled*; the Golden Catacomb, the Obliging Sky, the Eleven-Fingered Mercy and the Star Beneath the Mountain are 0157, 0233, 1153 and 3887); each gazetteer says which is which.
- **The home counter** now reads **639 Subjects** (was 638). The "additional subjects" count on Case 0000B's page goes from 49 to 50. The Casualties counter is untouched. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 639 subjects, 241 records, 20 gazetteers; sitemap 924 -> 940 addresses. Every local link on the site resolves (39,005 checked), every subject linked from a gazetteer belongs to that gazetteer's case, and the new pages were opened in Chromium at phone and desktop width with no broken images and no horizontal overflow. **Open questions for the author:** (a) the Obliging Sky map prints *Nakuru*, the files write *Nakuri*; the gazetteer follows the map and says so. (b) Small map-versus-files differences, each stated on the gazetteer page and listed in `AI-HANDOFF.md`: the Obliging Sky map prints Ormeli twice; the Yan Empire map puts "the salt marshes" in the north-east where the files put Du Heng's Southern Salt Marshes to the south; it also prints "Shonavati River" and "Govinda's Barley Field", which echo Case 0188's Shonavati and the farmer Govinda, and the gazetteers say only that the names match; Shuang is a bridge on the Qinghe map and a ford in the files; the Aldemark map is not in the files' order of the ten villages. (c) Gazetteers for 2114 and 3887 are place lists until those cases have subjects. (d) Three 0000B sheets still have no image (the Old Keeper, the Original Filer, and Xu Lian), and eight of the nine older 0000B sheets still print the old ages and looks. (e) The earlier open items on 0000B (the archer's sex, "Case 000" in the pack, placeholder pages/genre/synopsis) and stale PR #31 still stand.

### [PENDING] Update — Case 3312: the other 13 characters, the Grey Stone and the Garden of Kagetani

On branch `case-3312-dossiers-2`, as a pull request, built on `main` after PR #41 (Case 0000B's last subject and fifteen gazetteers). The author sent 15 more sheets with "additional dossier for 3312": the 13 characters still missing, the Grey Stone (marked "A Catalyst") and the Garden of Kagetani. The package `The_Unclouded_publication.MD` from the first batch was reused; it is not committed, since the repo is public.

Changed:
- **15 new subjects on Case 3312**: Isamu, Chiyo (`chiyo-3312`), Kiyo, Genzo (`genzo-3312`), Tadaie, Sachi, the Boy at the Field Shrine, the Sake-House Keeper, the Carter from the Far Valley, Moritane's Grandmother, Moritane's Father, Moritane's Nearest Cousin, the Steward Who Closes the Accounts, the Grey Stone and the Garden of Kagetani. All 32 of the manuscript's catalogued characters now have sheets, and the case has 34 subjects. What the manuscript gives comes first, then what the sheet draws, with ages, looks, panel names, scene captions and printed lines marked as the sheet's. 30 images and 15 redirect stubs. `chiyo` (Case 4099's wet-nurse) and `genzo` (Case 0202's steward) are other people, so the 3312 pages carry `-3312` slugs and say so.
- **The Grey Stone is Case 3312's Catalyst.** A new `catalyst` record in the class "High-Concept, Cultural and Social", which is the class the manuscript says the Archival Log files it under. It now appears on the Lore Catalyst page, and Cases 3001 and 3115 gain a "same catalyst class" Related Case link to 3312. There is no envoy record: the Observer's sheet gives no terrarium number.
- **Plain-text names in the first 19 bios are now links.** The Steward Who Announces the Extension no longer calls the other steward "not yet drawn". The Gazetteer of the Unclouded (PR #41) said Isamu, Genzo, Chiyo, Kiyo, Sachi and Tadaie had no sheets; its notes now link them, the stone and the garden.
- **The roster row** (`PRINCIPALS["3312"]`) is now Moritane, Norimasa, Ennen, Isamu, the Grey Stone and the Observer. That choice is mine. Sadatomo and Genzo's Eldest Son move down to Additional Case Records; the case's home wall is unchanged.
- **The home counter** now reads **654 Subjects** (was 639). The Casualties counter and 3312's Yield and Casualties are untouched. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the §7 bullet and the Lore rosters note) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 654 subjects, 241 records, 20 gazetteers; sitemap 940 -> 955 addresses. Every local link on the changed pages resolves (3,407 checked), every subject linked from the Gazetteer of the Unclouded belongs to Case 3312, every claim about the story, the prompt numbers and the part titles was checked against the package (slips found and fixed before commit), and the case page, the new pages and the Lore Catalyst page were opened in Chromium at phone and desktop width with no broken images and no horizontal overflow (the home page already scrolls 13px sideways at phone width on `main`, which is not from this change). **Open questions for the author:** (a) the Grey Stone sheet's gift scene and its three small scenes do not match the characters' own sheets: a bare-headed recipient where Tadaie wears a tall black cap, a bearded Ennen with a topknot where his sheet is shaven, a helmeted, weaponed Isamu where his sheet has a hoe, a slim Moritane where his sheet is soft and stout; the Stone's page says so, and should any be redrawn? (b) the Garden sheet's subtitle reads "ca. 20th year of Moritane's reign", while the manuscript has the garden commissioned in his twenty-second year; the page does not reconcile them. (c) Sachi holds a sheet of paper in both cart scenes, although the caption and the manuscript have her reading from memory. (d) Which steward the junior brother fetches is still unsettled, and the manuscript has the Steward Who Closes the Accounts "take Kiyo as well" while Kiyo's entry says she was taken with Chiyo; both pages say what the text says and no more. (e) Moritane's Grandmother is drawn kneeling beside the boy where the caption says unsupervised, and Moritane's Father's sheet draws the handover where the manuscript has only the portrait. (f) Should the Observer get an envoy record? (g) The earlier open items on 3312 still stand: whether the Himuro court is the same as Case 2231's, the site's title and hook against the manuscript's, the placeholder pages, genre and synopsis, and the package's Part 7 text, which was not attached.

### [PENDING] Update — Gazetteers get their own page, and the Plinth Hall becomes a Case 0000B subject

On branch `gazetteers-index-plinth-subject`, as a pull request, built on `main` after PR #42 (Case 3312's dossiers). The author said the gazetteer list was already long and would be too long if every manuscript added its own, and that the Plinth Hall of Ardenwake "is not a gazetteer, it's a subject for 0000B". No new content from the author; everything below is existing content moved.

Changed:
- **A new Gazetteers page, `gazetteers.html`.** One row per gazetteer: a map thumbnail, the name, its case tag(s) and the teaser. It uses the same search box, case chips, `?case=` deep link and "show more" cap as Subjects and Records (24 shown at a time), so it keeps working at 100 maps. It highlights Archive in the nav. A gazetteer's own page keeps its address (`archive/<slug>.html`) and now backs out to this page ("← Gazetteers") instead of the Archive; its breadcrumb gains a Gazetteers level.
- **The Archive page and the home page's Archive list no longer name every gazetteer.** The Archive keeps the glossary (Cultivator, Catalyst, the three faiths) and ends with one Gazetteers line linking the new page; the home list shows the same glossary entries plus "Gazetteers (19 maps)". Adding the next gazetteer therefore changes only the new page, its own page, the sitemap and the counts.
- **The Plinth Hall of Ardenwake is now a Case 0000B subject** (`subjects/plinth-hall-of-ardenwake.html`, last in the case's cast). Its sheet is the portrait (`images/characters/plinth-hall-of-ardenwake.jpg` 980w and `-thumb.jpg` 320w, made from the old map image, which was removed from `images/maps/`), and its twelve place notes are kept on the page unchanged, with the "filed here as a gazetteer" paragraph removed. The old addresses `archive/plinth-hall-of-ardenwake.html` and `lore/plinth-hall-of-ardenwake.html` redirect to it (`RETIRED_ARCHIVE` in the script). Case 0000B no longer shows a Gazetteer card. Eight bios that its notes link to now list it as a Related Subject, each dropping its sixth entry (Aimeric on four, Ganeth on four); that is the site's existing rule for the six-slot list.
- `tools/build_site.py`, `css/style.css`, `AI-HANDOFF.md` (an update note, the Gazetteers section, the site map) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 655 subjects (was 654), 241 records, **19 gazetteers (was 20)**; sitemap +1 address (`gazetteers.html`; the Plinth Hall moves from `archive/` to `subjects/`). Every local link on the changed pages resolves; the new pages were opened in Chromium at 1280 and 390 px wide with no broken images, no horizontal overflow and no script errors. **Open question for the author:** the Plinth Hall is last in Case 0000B's cast; say if it should sit elsewhere.

### [PENDING] Update — Case 4417: 19 more subjects

On branch `case-4417-dossier`, as a pull request, built on `main` after PR #43 (the Gazetteers page); `main` had not moved when this was finished. The author sent 19 character sheets and the publication package `The_Iron_Stiletto_War_publication.MD` with "added dossier for 4417". The package is not committed, since the repo is public. Case 4417 had 13 subjects; it now has 32.

Changed:
- **19 new subjects on Case 4417**, in the package's alphabetical order: Aldric, the Captain Who Held the Fire, the Clerk, Corvin's Cousin, Costa, the Crowned Cousin, the Dismissed Cobbler, the Envoy (`the-envoy-4417`, so he is not mistaken for a Cultivator Envoy), the Gate Guard, the Jailer, the Junior Cleric, the Kitchen Girl, the Miller's Wife, Perrin, the Plaster-Dust Captain, the Quarryman, the Quartermaster, Rathmore and the Second Scalded Soldier. Each bio gives what the package's role notes and chapter references say, then what the sheet draws, with ages, looks and panel names marked as the sheet's. The package itself says the source gives no physical description for most of them and the details were invented for consistency; the pages say so. 38 images and 19 redirect stubs. The sheets arrived as unnamed images; each was matched to its character by the name printed on it, and the match was checked on a contact sheet. Only the Captain has a printed quote ("That house had children."), taken from his sheet and the role note.
- **Existing bios now link the new ones**: Corvin (the cobbler, the clerk, his cousin), Vane (the miller's wife and the quarryman), Ambrose (the cobbler's burning, the clerk, the junior cleric), Osric (the gate guard), Aldous (Rathmore, the quartermaster) and Aurelia (a second paragraph: the kitchen girl, Aldric, the envoy, the jailer, the crowned cousin). Iset's "a cobbler" is not linked, because the package does not say her network's cobbler is the Dismissed Cobbler.
- **The Gazetteer of the Iron Stiletto War** now has notes for the Stonewic Hills (Rathmore; it said "No case file describes them"), Ironhold, Solis and the eastern marches that name the new subjects.
- **`PRINCIPALS["4417"]`** is unchanged (Aurelia, Beatrice, Vane, Corvin, Wren), so the case page's top row and the home wall look the same. The 19 join the other 8 under Additional Case Records, 27 in all.
- **The home counter** now reads **674 Subjects** (was 655). The Casualties counter and 4417's Yield and Casualties are untouched. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Book 4 note and the Gazetteers note) and this file. Footer-stamp-only pages were not committed.

Totals: 27 cases, 674 subjects, 241 records, 19 gazetteers; sitemap 956 -> 975 addresses. Every local link and image on the new and changed pages resolves, and the 19 pages, their redirect stubs, the case page, nine relinked pages and the gazetteer were opened in Chromium at phone and desktop width with no missing images, no script errors and no horizontal overflow (the home page already scrolls sideways at phone width on `main`, which is not from this change). **Open questions for the author:** (a) four sheets disagree with the text: the Envoy's scene draws Aurelia with long white hair where the package gives her a chestnut crown-braid; the Kitchen Girl is drawn lifting the lid of a chest where the text has her report the box untouched; the Quarryman's listener has short brown hair where his listener is Vane; the Clerk's scene draws Ambrose in a mitre and dark embroidered vestments where the package dresses him in a pale-grey cassock. The Captain's sheet also draws no iron cap and a burning street, and Costa's doorway panel draws the two soldiers in plate where their own sheets have quilted jerkins. The pages say so; should any be redrawn? (b) the package puts the Stonewic Hills on the same ridge as Ironhold, but the map prints them in the south; the gazetteer repeats both. (c) the site's bios give Aldous as 56 and say Wren served three monarchs, while the package says 58 and two monarchs and buried one; this predates the change and was not touched. (d) the package's "eleven years" for Wren is ambiguous between the regency and his service. (e) 12 of the package's characters still have no sheet: Aldous's Guard, Colm, Corvin's Steward, Halric, the Laundry Spy, Nella, the Priest Who Resigned, Sera, the Third Rider, the Vanguard Captain, Vell and the Wool Merchant. (f) the Junior Cleric's scene shows him before an unnamed tall figure in dark embroidered robes; who is it?

### [PENDING] Update — Case 0333 (*The Choir Beyond the Last Lamp*): new case with 42 subjects and 15 records

On branch `case-0333-choir-beyond-the-last-lamp`, as a pull request, built on `main` after PR #44 (Case 4417). The author sent the manuscript (`Case_0333_The_Choir_Beyond_the_Last_Lamp_2026-11-19_0444AM_GMT_7.md`, revision 15), the publication-prep file, the cover, 42 character sheets in three lots and 15 painted scenes. The two text files are not committed, since the repo is public.

Changed:
- **`cases/0333.html`**: Case 0333, coming-soon (no purchase link, page count, genre or description; the Yield Score 68 (Standard) and Casualties 46,300 direct / 108,200 total, copied as printed from the manuscript, are on the page), with the Responsorial Bloom as its Catalyst and Ubaldo, the sexton and Custodian, as its Envoy.
- **42 new subjects**: the six principals first (Agata Bellarmina, Nico, Gaudenzio Ferrante, Ilario Sartor, Ubaldo, the Responsorial Bloom), then 36 more in roughly story order. Each bio gives the manuscript's story with verbatim phrases, then what the sheet draws and where it differs. 84 images and 42 redirect stubs. `piero-0333` has a suffix because `piero` belongs to Case 2365.
- **15 records**, in manuscript order: Ten slow breaths, The column on the right, Halos on the water, Wayfarers, The last eleven lamps, Thirty-one seconds, A bowl on the sill, For whoever is passing, Four hundred barrels, Wet string, A very fine thing to see, Lit from a hundred kitchens, Six hundred and forty-one, The flower lets go and A cup at the bend. The paintings arrived unnamed, so the titles, captions and order are Claude's.
- **One sentence each** added to the Cultivator, Catalyst and Decree of Luminescence pages. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Case 0333 write-up, the §7 bullet and counts) and this file; the home counters now read 28 cases, 716 subjects, 256 records and 910,943 Casualties. `images/covers/0333.jpg` and `images/share/cover-0333.jpg` are new. Footer-stamp-only pages were not committed.

Totals: 28 cases, 716 subjects, 256 records; sitemap 975 -> 1,033 addresses. Every local link resolves (40,907 checked) and there are no duplicate subject or record slugs. **Open questions for the author:** (a) several paintings differ from the manuscript (the Bloom's scene puts Higaide on a ridge and the Listeners as hatted men; Gaudenzio plays a pipe the manuscript does not give him that night; Corbelli is young and at dusk where the manuscript has him about fifty, in the morning; a winged-lion banner and a quay the manuscript lacks); each is flagged in the record or the handoff. (b) Should Higaide, who has a page in Cases 2231, 0202 and 4181, be linked from these pages and added to Case 0333's cross-case list? (c) `pages`, `genre` and the description are placeholders: the publication file has a description and genre lines if you want them entered.


### [PENDING] Update — Case 4417: the last 12 sheets (the Catalyst and the Great Concord included)

On branch `case-4417-dossier-2`, built on `main` after PR #45 (Case 0333). The author sent 12 character sheets with "Add this character dossier to 4417" and the publication package `The_Iron_Stiletto_War_publication.MD` (not committed, since the repo is public). Case 4417 had 32 subjects; it now has 44.

Changed:
- **12 new subjects on Case 4417**: Aldous's Guard, Corvin's Steward, the Laundry Spy, Nella, the Priest Who Resigned, Sera, the Third Rider, the Vanguard Captain, Vell, the Wool Merchant, **the Chrome Heels** (the Catalyst) and **the Great Concord** (the second key element). 24 images and 12 redirect stubs. Each bio gives the package's facts with chapter references, then what the sheet draws and where it differs.
- **The Catalyst now points at a subject page** (`subjects/the-chrome-heels.html`), the way Case 3312's Grey Stone does, and the heels are the sixth principal of Case 4417 (**a judgment call; delete the last item of `PRINCIPALS["4417"]` to undo**). The `the-chrome-heels` record's caption links the new page.
- **Existing bios now link the new ones**: Isolde, Aldous, Corvin, Aurelia, Beatrice, Vane, Ambrose, the Gate Guard, and the Great Hall, House Vell, Eastern Marches and Ironhold notes in the Gazetteer of the Iron Stiletto War.
- **The home counter** now reads **728 Subjects** (was 716). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Book 4 note and the §7 bullets) and this file. Footer-stamp-only pages were not committed.

Totals: 28 cases, 728 subjects, 256 records; sitemap 1,033 -> 1,045 addresses. Every local link resolves (41,415 checked) and there are no duplicate subject slugs; the heels, Nella, the case page and the Catalyst page were opened in Chromium at 1280 px with no missing images. **Open questions for the author:** (a) the package says the heels' note is six words, but its own line and the sheet's card run to ten; (b) older pages (Vane's, the Catalyst entry) say the heels vanish when the study closes, the package says they remain with Aurelia; (c) Colm and Halric still have no sheets, and the package leaves unresolved whether Vell's "cousin" (Chapter Ten-C) is Halric; (d) should the heels be a principal?

### [PENDING] Update — Case 4420: 18 new subjects and a redrawn Soren

On branch `case-4420-dossier`, built on `main` after PR #46 (Case 4417). The author sent 19 character sheets with "add this character dossier to 4420" and the manuscript `THE_THERMAL_VESSEL_WAR_2026-11-14_1938PM_GMT_7.md` (not committed, since the repo is public). Case 4420 had 7 subjects; it now has 25.

Changed:
- **18 new subjects on Case 4420**, in story order: **the Thermal Vessel** (the Catalyst), the Cook of House Skarth, the Young Conscript, Vane's Physician, Corvus's Servant, the Chancellor to the King, Halden, the Varga Elder, the Tolvin Elder, the Surviving Guard, Osvard, Vane's Steward, the Kettish Elder, Maros's Courier, Maros's Wife, Thornfield's Lord, Aefre and the Herald (`the-herald-4420`). 36 images and 18 redirect stubs. Each bio gives the manuscript's facts with chapter references, then what the sheet draws and where it differs.
- **Soren was redrawn**: the 19th sheet replaces his portrait, and his page now follows the new sheet (42, Ostavian city-guild culture) instead of the old "38 · of Byzantium", per the "latest update wins" rule. **Restore the two `soren` images and the epithets from git to undo.**
- **The Catalyst now points at a subject page** (`subjects/the-thermal-vessel.html`) and is named The Thermal Vessel (was "The Steel Flask"), as the manuscript and sheet name it. Case 4420 now has a `PRINCIPALS` entry: the seven existing subjects plus the vessel (**a judgment call; delete the last item to undo**).
- **Existing pages now link the new ones**: Kaelen, Yvaine, Maros, Vane, Corvus, Observer 814 and Soren; the records `soren-with-the-flask` and `the-herald-and-the-coin`; and seven places in the Gazetteer of the Vessel of the Betrayed Host (Kettish, House Varga, House Tolvin, Cindale, Thornfield, the western march, the lowlands), six of which had no case-file text before.
- **The home counter** now reads **746 Subjects** (was 728). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Book 5 note and the §7 gazetteer bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 28 cases, 746 subjects, 256 records; sitemap 1,045 -> 1,063 addresses. Every local link on the changed and new pages resolves (4,875 checked) and there are no duplicate subject slugs; the case page, the vessel, Osvard, Soren, the herald and the gazetteer were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling. **Open questions for the author:** (a) should the new Soren sheet replace the old one everywhere? (b) several scenes differ from the manuscript and are flagged on their pages (Osvard's burning Cindale, Maros's wife reading a letter that was burned, the Tolvin handshake with a crowned man); (c) the Kettish elder's sheet line "as Aldous kept his word" reads against the story and is not used as his quote; (d) should the vessel be a principal?

### [PENDING] Update — Case 4467 (*The Mouthless Knight*): new case with 35 subjects

On branch `case-4467-the-mouthless-knight`, as a pull request, built on `main` after PR #47 (Case 4420). The author sent the manuscript `Case_4467_The_Breath_of_the_Grove_2026-11-04_1847PM_GMT_7.md` (revision 6), the publication-prep file `The_Breath_of_the_Grove_publication.MD` (revision 4), the cover and 36 character sheets in two lots with "read repo / add new case 4467" and "Batch 2 Continue". Neither text file nor the original images is committed, since the repo is public. The site had no Case 4467; it now has a case page, a book page and 35 subjects.

Changed:
- **New case 4467, *The Mouthless Knight*** (coming soon; no page count, genre, synopsis or purchase link yet, so the `pages`, `genre` and `synopsis_html` fields are still placeholders). Cover `images/covers/4467.jpg`, a square share image, the tagline "Oath. Smoke. Mask. Count. Rain." as the hook, Yield Score 64 (Standard) and Casualties 812 direct / 1,799 total copied as printed from the manuscript. The Catalyst is **The Refusal** (the respiratory mask, Mundane Class) and the Envoy is **Observer 526**.
- **35 subjects**: Skirmantas, Gedimas, Daumantas, Laimute, King Tautvilas and Vilija (the principals, **a judgment call; edit the `PRINCIPALS["4467"]` row to change**), then Observer 526, the Fourth King, the Lintel of the Oath-Hall, Pelenas, Egle and Vaidas's Mother, Mantas, Rasa, the Horn-Blowing Boy, the Marshal's Daughter, Ruta, the Charcoal-Burners, the Bucket-Man, the One-Eyed Tavern-Keeper, the King's Daughter, the Reeve, the Cooper of Smilgai, the Young Mother, Mantas's Mother, Kestas, the Roll-Clerk, the Northern Reeve, the Novice, Gudas, the Marshal's Clerk, the Quartermaster (`the-quartermaster-4467`), the Quartermaster's Boy, the Drover, the Keeper of the Gate at Ardenwake and the Gatewarden's Daughter. 70 images and 35 redirect stubs. Each bio gives the manuscript's facts, with verbatim phrases checked by script, then what the sheet draws and where it differs.
- **One sentence each** added to the Cultivator, Catalyst, Faith of Ardwen and Threefold Crown pages; cases 1268, 4099, 4417, 4420 and 4438 gain a 4467 card in their automatic Related Cases panel (each loses one older card, because the panel holds six).
- **The home counters** now read **29 cases, 781 Subjects** (was 28 and 746) and **912,742 Casualties** (was 910,943). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Case 4467 write-up, the §1 count and a §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 29 cases, 781 subjects, 256 records; sitemap 1,063 -> 1,099 addresses. Every local link resolves (43,532 checked) and there are no duplicate subject slugs; the case page, the Subjects page, Observer 526, the Reeve and the Gatewarden's Daughter were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling. **Open questions for the author:** (a) the cover says *The Mouthless Knight* and the manuscript *The Breath of the Grove*; the site uses the cover's; (b) Egle, Vaidas, Zigmas, Granny Ona, Tomas and the hermit have no sheets, and the Revision-4 sheet "The Woman Who Nursed Egle" was left out because Revision 5 and later replace her with an unnamed hermit; (c) many sheets differ from the manuscript and are flagged on their pages (the King's Daughter holds the king's lark, Ruta carries Vaidas's bucket, the Novice is drawn as a boy of 17, Kestas is drawn walking though he was carried, the Reeve's church has a spire where Smilgai has a wooden shrine, and more); (d) the manuscript itself has small wrinkles, flagged and left alone (Ruta's "one exception", Mantas's mother's house, Kestas's "four words" that are five, Egle's cord called her mother's); (e) should the six principals be these?

### [PENDING] Update — Case 4467 records: 15 painted scenes

On branch `case-4467-records`, as a pull request, built on `main` after PR #48 (Case 4467). The author sent 15 painted scenes, unnamed and unordered, with "add the records". The original images are not committed, since the repo is public. Case 4467 had no records; it now has 15.

Changed:
- **15 records on Case 4467**, in manuscript order: For the dust of the road, Every one of them had, A fish's face, The horn of the Wood, Identical oak chairs, Nine hundred pitchers, The same air twice, Let no hearth be left unkept, Absent, A mouthful of brown fire, Fifty-five small tight knots, It had not marked, The smoke was smoke, He counted them and The loaf through the slot. The paintings arrived unnamed, so the titles, captions and order are Claude's: each caption follows the manuscript and quotes it, while the alt text describes only what the painting shows. 30 images (`images/scenes/<slug>.jpg` and `-grid.jpg`) and 15 generated `records/<slug>.html` pages.
- **The case page** now shows the record gallery, and **16 subject pages** (Observer 526, Pelenas, Rasa, the Horn-Blowing Boy, Gedimas, Daumantas, Laimute, Vilija, King Tautvilas, the King's Daughter, the Bucket-Man, the One-Eyed Tavern-Keeper, the Reeve, Skirmantas, the Keeper of the Gate at Ardenwake and the Gatewarden's Daughter) gain a "Related Records" block. The home Records counter, the Records page, the search page and index and the sitemap are updated. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the §6 entry and the §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 29 cases, 781 subjects, 271 records (was 256); sitemap 1,099 -> 1,114 addresses. Every local link resolves (44,185 checked) and there are no duplicate record slugs; 22 changed and new pages were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling. **Open questions for the author:** (a) are the titles, captions and order right? They are Claude's. (b) Several paintings differ from the manuscript, and the captions follow the manuscript: the pilgrim guide wears a grey mask, about nine bells hang on the birch where the text has seven, the horn-blower is drawn as a curly-haired young man about 20 (his sheet is a 15-year-old with fair hair), the bucket-man holds a cup while the tavern-keeper stands in the doorway instead of refilling it, Vaidas wears the mask while carrying a child in front of a village with a church tower, the prisoner has no visible chains, Laimute sits where the text has her stand, and the lintel carries the numerals I to XI; the full list is in `AI-HANDOFF.md` §3. (c) Some people in the paintings are identified from the sheets, not the text (the grey-cloaked man at the hearing is taken as Skirmantas, the white-robed reader as Gedimas, the dark-cloaked reader in Smilgai as the Reeve), so those subject links could be wrong.

### [PENDING] Update — Case 4467: the remaining 13 character sheets, and the 15 records linked to them

On branch `case-4467-dossier-2`, as a pull request, built on `main` after PR #49 (the 15 records). The author sent 13 more character sheets and Revision 7 of the manuscript (`Case_4467_The_Breath_of_the_Grove_2026-12-01_1154AM_GMT_7.md`, not committed) with "add the rest of the dossier to 4467". On 2026-12-04 he sent the 15 scene paintings again with the publication file ("add the scene too"); they were already on `main` from PR #49, so only the links below were added.

Changed:
- **13 new subjects** for Case 4467: Vaidas, Egle, **The Refusal** (the Catalyst), the Eleven Pilgrims, the Young Lieutenant, the Third King, Zigmas, Granny Ona, Tomas, the Reeve's Youngest Son, the Woman Whose Husband Died, the Reeve's Wife and the King's Rider, with 26 images. The case now has 48 subjects; only the hermit has no sheet.
- **The Catalyst card now opens the Refusal's own subject page** (it opened the case page before), and the case's Principal Subjects row is now nine: Vaidas, Egle, the original six and the Refusal (**a judgment call; edit the `PRINCIPALS["4467"]` row to change**).
- **Links into the new pages** were added at the first mention in 21 existing 4467 bios; the Related Subjects lists of 12 more follow from them. Revision 7's header scores are unchanged (64, Standard; 812 / 1,799 Casualties).
- **The 15 records now link to the new subjects.** Ten captions link Vaidas, Egle, Zigmas, the Refusal and the Eleven Pilgrims at their first plain-text mention, and the records' subject lists include the people the paintings show; the five new subject pages gain a "Related Records" block. No record text was changed beyond those links.
- **The home counter** now reads **794 Subjects** (was 781). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Case 4467 write-up and a §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 29 cases, 794 subjects, 271 records; sitemap 1,114 -> 1,127 addresses. Every local link resolves (44,890 checked) and there are no duplicate subject slugs; the case page, the Records page, five of the new subject pages and two record pages were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling. **Open questions for the author:** (a) Daumantas's page was written from Revision 6 and does not carry Revision 7's four nights of mask tests (the Refusal's page does); (b) the hermit has no sheet; (c) several sheets differ from the manuscript and are flagged on their pages (the gallows, the hilltop and stone-cross graves, the scroll in the King's Rider's hand, Zigmas's hair, Egle's braid, and more); (d) the manuscript has small wrinkles, flagged in `AI-HANDOFF.md` and left alone (the widow's sixteenth day against the knight's 23-day arrival, the third king's 600 years against the law's 380, Egle's cord called her mother's); (e) should the nine principals be these? (f) the old woman on the stool in the birch painting looks like Granny Ona, but the manuscript only puts her at the north door from Chapter 10, so her name is not in that caption; should it be?

### [PENDING] Update — Case 2112 (*The Reclaiming*): new case with 68 subjects

On branch `case-2112-the-reclaiming`, as a pull request, built on `main` after PR #55 (Case 0813, the remaining sheets and records). The author sent the manuscript `Case_2112_The_Bone_of_the_Sky_Serpent_2026-12-01_0547AM_GMT_7.md` (revision 7), the publication-prep file `The_Bone_of_the_Sky_Serpent_publication.MD`, the cover and 68 character sheets in four lots (17, 20, 20 and 11, on 2026-12-10 and 2026-12-11) with "ADD CASE 2112 : The Reclaiming". Neither text file nor the original images are committed, since the repo is public.

Changed:
- **New case 2112, *The Reclaiming*** (coming soon; no page count, genre, synopsis or purchase link yet, so the `pages`, `genre` and `synopsis_html` fields are still placeholders). Cover `images/covers/2112.jpg`, a square share image, the tagline "Custody. Dilution. Blood. Silence. Reclaimed." as the hook, Yield Score 72 (Strong) and Casualties 41,386 direct / 48,186 total copied as printed from the manuscript. The Catalyst is **The Bone of the Sky Serpent** (a 12-meter structural steel H-beam; the manuscript states no class, so the card carries none) and the Envoy is **Observer 574, "the Carver"**.
- **68 subjects**: Kutamok, Chuen, Ah Bʼen, Balam, Tzunun, Ix Kʼab, Ixtal, the Bone of the Sky Serpent and Observer 574 (the principals, **a judgment call; edit the `PRINCIPALS["2112"]` row to change**), then 59 more from the sheets, with 136 images and 68 redirect stubs. Every bio follows the manuscript, with each italic phrase and pull-quote checked against it by script, and ends with what the sheet adds and where it differs.
- **Timeline.** Case 2112 is placed at year 50 ("Years 50-99"), from the author's T.E_v8 workbook (Chronology row 9, GRID).
- **One sentence each** added to the Cultivator and Catalyst pages; no Religion page was added for the Ahkin Synod of Kʼukumal.
- **The home counters** now read **31 cases, 901 Subjects** (was 30 and 833) and **969,828 Casualties** (was 921,642). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Case 2112 write-up and a §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 31 cases, 901 subjects, 286 records; sitemap 1,183 -> 1,252 addresses. Every local link on the changed and new pages resolves (5,241 checked) and there are no duplicate subject slugs; the case page and two subject pages were opened in Chromium. **Open questions for the author:** (a) the cover says *The Reclaiming*, the manuscript *The Bone of the Sky Serpent*; the site uses the cover's. (b) The Carver's sheet and the publication file say Observer 551; the manuscript (revision 7) says 574, which the site follows. (c) The Catalyst's class is not stated anywhere. (d) The nine principals are Claude's pick. (e) Ix Tuun (Chapter 3) is missing from the manuscript's Cast List. (f) Several sheets differ from the manuscript (listed in `AI-HANDOFF.md` §3); each is flagged on its page and none is resolved.

### [PENDING] Update — Case 2112 records: 15 painted scenes

On branch `case-2112-records`, as a pull request, built on `main` after PR #56 (Case 2112). The author sent 15 painted scenes, unnamed and unordered, with the publication-prep file again (its Part 3 lists the 15 image prompts) and "add record for 2112". The original images and the publication file are not committed, since the repo is public. Case 2112 had no records; it now has 15.

Changed:
- **15 records on Case 2112**, in manuscript order: One of the boys touched it, Look at everything twice, A single, sustained, unmusical note, One shell, and then one more beside it, A river which changes course, Nine volunteers to hold the stair, The metal wept, faintly, By wingbeat alone, Flat, careful, and audibly tired, Ritual consecration of new metal stock, Rang wrong on the second strike, Dozens of small and separate catastrophes, It simply lay where it landed, The metal had broken itself and On foot on the twentieth night. Every title is a verbatim manuscript phrase; the titles, captions and order are Claude's. Each caption follows the manuscript and quotes it (every italic phrase checked against it by script), while the alt text describes only what the painting shows. 30 images (`images/scenes/<slug>.jpg` and `-grid.jpg`) and 15 generated `records/<slug>.html` pages.
- **The case page** now shows the record gallery, and **26 subject pages** gain a "Related Records" block. The home Records counter, the Records page, the search page and index and the sitemap are updated. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update plus the §6 and §7 lines) and this file. Footer-stamp-only pages were not committed.

Totals: 31 cases, 901 subjects, 301 records (was 286); sitemap 1,252 -> 1,267 addresses. Every local link on the changed and new pages resolves and there are no duplicate record slugs; a record page and a subject page were opened in Chromium at 1280 px (the record also at 390 px) with no missing images. **Open questions for the author:** (a) are the titles, captions and order right? They are Claude's. (b) Several paintings differ from the manuscript, and the captions follow the manuscript (a runner waiting in the plaza, the toddler awake at the shell-cord, Tuup at Ixtal's shoulder, Kan Ek at the front of the charge, the king walking alone among the crowd and others); the full list is in `AI-HANDOFF.md` §3. (c) The people in the paintings were identified from the publication file's prompts and the manuscript, not by comparing faces with the character sheets, so a subject link could be wrong. (d) The 15 Case 0813 records show a doubled full stop at the end of their description (their `alt` text already ends in one); not changed here.

### [PENDING] Update — Case 4352 (*The Ball Does Not Lie*): new case with 16 subjects and 1 record

On branch `case-4352-the-ball-does-not-lie`, as a pull request, built on `main` after PR #57 (Case 2112's records). The author sent the manuscript `Case_4352_The_Honest_Ball_2026-12-16_0751AM_GMT_7.md` (revision 9), the publication-prep file `The_Honest_Ball_publication.MD`, the cover, 16 character sheets and one painted scene, with "add 4352 : The Ball Does Not Lie". Neither text file nor the original images are committed, since the repo is public.

Changed:
- **New case 4352, *The Ball Does Not Lie*** (coming soon; no page count, genre, synopsis or purchase link yet, so the `pages`, `genre` and `synopsis_html` fields are still placeholders). Cover `images/covers/4352.jpg`, a square share image, the cover's tagline "Thumbnail. Verdict. Breath. Ledger. Moss." as the hook, Yield Score 78 (Strong) and Casualties 6,200 direct / 27,200 total copied as printed from the manuscript. The Catalyst is **The Honest Ball** (a hollow, pressurized match football; Mundane Class, as the manuscript states). **There is no Envoy card yet**: Observer 318, "the Salt Porter", has no sheet in this lot.
- **16 subjects**: the Honest Ball, Balam Tun, Chuen (filed as `chuen-4352`, since `chuen` is Case 2112's High Ahkin), Ix Sak, Lakam Tokʼ, Chʼak Ekʼ and Yax Pasah (the six principals, **a judgment call; edit the `PRINCIPALS["4352"]` row to change**), then the Weepers, the Jaguar Nine, Kinam, the Maize-Cake Seller, Pop Tun, the Senior Reader, the Oldest Woman of Tiʼ Haʼ, Chak and the Palm-Ball Boy, with 32 images and 16 redirect stubs. Every bio follows the manuscript, with each italic phrase and pull-quote checked against it by script, and ends with what the sheet adds and where it differs.
- **1 record**, *A lamp burning in daylight* (Yax Pasah among the stumps of his orchard).
- **Timeline.** Case 4352 is placed at year 200 ("Years 200-249"), from the author's T.E_v8 workbook (Chronology row 79, a PROPOSED row).
- **One sentence** added to the Catalyst page.
- **The home counters** now read **32 cases, 917 Subjects, 302 Records** (was 31, 901 and 301) and **997,028 Casualties** (was 969,828). `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update, the Case 4352 write-up and a §7 bullet) and this file. Footer-stamp-only pages were not committed.

Totals: 32 cases, 917 subjects, 302 records; sitemap 1,267 -> 1,285 addresses. Every local link on the changed and new pages resolves (5,429 checked) and there are no duplicate slugs; the case page, two subject pages and the record were opened in Chromium. **Open questions for the author:** (a) **batch 2** was added afterwards, with a third lot, in a second pull request (see the next entry). (b) The cover says *The Ball Does Not Lie*, the manuscript *The Honest Ball*; the site uses the cover's. (c) The Salt Porter's Envoy card came with batch 2. (d) The principals are Claude's pick (six here, ten after batch 2). (e) The Timeline row is the workbook's proposed placement, and the manuscript's Revision 8 ties to Case 2112 (the Unbroken Coil, Kaybal) are not shown anywhere yet. (f) Several sheets differ from the manuscript (listed in `AI-HANDOFF.md` §3); the bios follow the manuscript and say so.

### [PENDING] Update — Case 4352 batches 2 and 3: 23 more character sheets, the Envoy and the Stair of Tallies

On branch `case-4352-batches-2-3`, as a second pull request, built on `main` after PR #58 (Case 4352's first lot, already merged). The author shared the Google Drive folder "B2" (20 character sheets) with the account connected to Claude and said "That's the dossier batch 2. Add it", then asked for "the batch 3 folder too"; B3 (3 sheets) sits beside B2 in a folder called "char". The sheets themselves are not committed.

Changed:
- **23 new subjects** on Case 4352. From B2: Yuk Chan, Ix Mucuy, Nicte', K'an Kuy, Tz'unun (filed as `tzunun-4352`, since `tzunun` is Case 2112's), Ix Kuk, Och Kan, Kab', Kan Be', **Observer 318 (the Salt Porter, the Envoy)**, the Tappers' Children, the Tapper Who Found Chuen, the Spear-Boy of the Orchard Villages, the Shrine Priests, the Retainers, the Orchard-Lords, the Grandsons of Lakam Tok', the Founder, the Five of Ti' Ha' and **the Stair of Tallies** (an object sheet, treated like the Honest Ball). From B3: **Mex**, **Nicte's Mother** and **the Strangled High Reader** (Balam Tun's great-grandfather). Each has a page, a `characters/` stub and two images (980 px and a 320 px thumbnail). Every italic phrase and quote in the bios was checked against the manuscript by script (212 of 212). With Mex, every name on the manuscript's Cast List now has a page.
- **The Envoy.** Case 4352 now has an Envoy card (Observer 318), his own page and one new sentence on the Cultivator page.
- **Principals** are now ten: the Honest Ball, Ix Mucuy, Yuk Chan, Balam Tun, K'an Kuy, Chuen, Ch'ak Ek', Lakam Tok', Yax Pasah and Observer 318 (**a judgment call; edit the `PRINCIPALS["4352"]` row to change**).
- **26 links** added to the older bios (first mentions of the new names and of "the Stair").
- **Home counter**: Subjects 917 -> **940**. Cases (32), Records (302) and Casualties (997,028) are unchanged. `tools/build_site.py`, `AI-HANDOFF.md` (a §3 update and edits to the §6 and §7 text) and this file. Footer-stamp-only pages were not committed.

Totals: 32 cases, 940 subjects, 302 records; sitemap 1,285 -> 1,308 addresses. Every local link on the changed and new pages resolves (3,969 checked) and there are no duplicate slugs; eight new pages and the case page were opened in Chromium (one at phone width). **Open questions for the author:** (a) The ten principals are Claude's pick. (b) Several sheets differ from the manuscript (the Stair's "A thousand verdicts" against the text's 214, the Grandsons called brothers, the "Burn the Ledger" caption, Nicte's Mother drawn almost wholly from the sheet's own invention and others, listed in `AI-HANDOFF.md` §3); the bios follow the manuscript and say so. (c) The title, the Timeline row and the placeholders (`pages`, `genre`, `synopsis_html`) are unchanged from batch 1.

### [PENDING] Update — Case 4352 records: 12 painted scenes

On branch `case-4352-records`, as a pull request, built on `main` after PR #59 (batches 2 and 3, already merged). The author's message was "Now the record, still in the prompweb folder": the Google Drive folder PROMPTWEB holds a `scene` folder with 12 painted PNGs. The paintings and the publication file are not committed, since the repo is public.

Changed:
- **12 new records** on Case 4352, in manuscript order, each with a title that is a verbatim manuscript phrase (*A ridge-city of white limestone and red stucco*, *The whole of her reply*, *No one saw it arrive but a monkey*, *Picking up a held breath*, *The cold breath of the cenote*, *Off the top of the foot*, *The particular dislike one feels for a witness*, *Like a child drawing itself up*, *The dry rattle of a sudden rain*, *A mechanism failing*, *Upright, with his hands on his knees* and *A field of moving glass*), a caption that follows the manuscript and says where the painting differs, and the subjects it shows. With the record already live, the case has **13 records**.
- **18 subject pages** gain a Related Records block; the old record page now reads "Record 12 of 13".
- **Home counter**: Records 302 -> **314**. Cases (32), Subjects (940) and Casualties (997,028) are unchanged. `tools/build_site.py`, 24 images in `images/scenes/`, `AI-HANDOFF.md` (a §3 update and edits to the §6 and §7 text) and this file. Footer-stamp-only pages were not committed.

Totals: 32 cases, 940 subjects, 314 records; sitemap 1,308 -> 1,320 addresses. Every local link on the changed and new pages resolves (3,915 checked), there are no duplicate slugs, and a record page at two widths, the case page's Records carousel and a subject page were opened in Chromium. **Open questions for the author:** (a) Titles, order and captions are Claude's. (b) **Prompts 8 (the Keeper counting) and 9 (the carver's arch) have no painting**; send them to complete the 15. (c) The people were identified from the publication file's prompts and the manuscript, not from the character sheets, so a subject link could be wrong. (d) Where a painting departs from the manuscript (the vault shelf shows five ledgers where the text has six, the Reader sits on the stair, the sea shows more children than the text counts, and others) the caption says so; none was changed.

### [PENDING] Update — Home page restructure (PR-A)

On branch `pr-a-home-restructure`, as a pull request, built on `main` after PR #60 (the Case 4352 records). The author's message was "Do PR-A": the first of four steps of a plan Claude had brought after reading an outside review of the site. Only the home page changes.

Changed:
- **One cases section.** "Published Cases" and "Where to begin" are now a single section: each of the ten published cards shows the cover, case number, title, one-sentence promise, genres, a **Read** button (Google Books) and **Open case**, under the line "There is no first book...". It is generated from the same data, so a newly published case appears by itself. `#begin` still works.
- **Hero.** A third button, **Read on Royal Road**, goes to the author's Royal Road profile (the only site-wide Royal Road address). "Where to begin" now jumps to the cases section.
- **Subjects** on the home page shows 20 faces (the first two principals of each published case) with "View all 940 subjects →", instead of all 174 thumbnails.
- **Records** on the home page: eight tiles in two even rows, each opening the record itself, with a caption, the case number and proper alt text; only published cases appear (Case 0188's tile was swapped for Case 2365's).
- Home page size: **42,974 -> 23,112 bytes**. `tools/build_site.py`, `css/style.css`, `index.html`, `AI-HANDOFF.md` and this file. Footer-stamp-only pages were not committed.

Totals unchanged: 32 cases, 940 subjects, 314 records. The home page's 133 links resolve and it was opened in Chromium at 1280 px and 390 px. **Open for the author:** what is readable on the Royal Road profile (and whether to say "free"); which faces and records the home page features (a rule and one list, `HOME_SUBJECTS_PER_CASE` and `HOME_SCENES`, both editable).

### [PENDING] Update — Metadata (PR-B): link previews and the second spelling of the name

On branch `pr-b-metadata`, as a pull request, built on `main` after PR #61 (the home restructure). The author's message was "Do PR B", and "Sure do Dzul Faraaghaini" when asked whether that spelling should be tied to the site. Nothing changes on screen except one sentence on About.

Changed:
- **Landscape records share as a large card on X.** The 67 record pages whose painting is 3:2 were just under the 1.5 cut-off and got the small square card; the cut-off is now 1.45. Portrait paintings, covers and subject sheets keep the small card.
- **A proper preview for the site's own pages.** Home, Cases, Subjects, Principals, Records, Timeline, Gazetteers, Contact, About and the Archive pages now share `images/share/site.jpg` (1200x630, cropped from the hero painting) instead of the tall hero image, so they get the large card too.
- **"Dzul Faraaghaini"** is added as an alternate name of the author in the structured data (home, About and all 32 case pages), and About says in one line that it is the same author. About also gets its own structured data.
- `tools/build_site.py`, `tools/make_share_images.py`, the new `images/share/site.jpg`, 122 changed pages in all (67 record pages, 32 case pages, and 23 hub, Archive and About pages), `AI-HANDOFF.md` (§2 and a §3 update) and this file. Footer-stamp-only pages were not committed.

Totals unchanged: 32 cases, 940 subjects, 314 records. On all 1,320 pages the card type matches the image shape, every structured-data block parses (1,312 checked) and the 12,311 local links on the changed pages resolve. **Not tested:** how X, Facebook or WhatsApp actually render the previews (the build environment cannot reach them, and platforms cache old previews by page address until re-fetched). **Open for the author:** the About sentence is Claude's wording.

### [PENDING] Update — Case 0987 (*The Head She Asked For*): new case with 61 subjects and 15 records

On branch `case-0987-the-head-she-asked-for`, as a pull request. The author shared the Google Drive folder PROMPTWEB and said "insert the case into the repo". The manuscript, the publication file and the original images are not committed, since the repo is public.

Added:
- **Case 0987** (coming soon): 61 subject pages, 15 records, a Catalyst card (the Dragon of the Eastern Marches) and an Envoy card (Observer 521). Yield Score 60 (Standard), Casualties 174 direct / 1,597 total.
- **Aurelia and Wren** of Case 4417 are listed on the new case too, keep one page each, and show their Case 0987 sheets there.
- **The cover is a stand-in** cut from the first painting: the cover file was too large to download.
- **Home counters:** 33 cases, 1001 subjects, 329 records, 998,625 casualties. Sitemap 1,320 -> 1,397 addresses.

Open questions for the author are listed in `AI-HANDOFF.md` §3 (2026-12-25).

### [PENDING] Update — Case 0987 cover and Timeline place, and one gazetteer for Cases 4417 and 0987

On branch `case-0987-cover-timeline-gazetteer`, as a pull request, built on `main` after PR #63. The author sent a new cover and a new map in the PROMPTWEB folder and asked for Case 0987 to go on the Timeline and for the new gazetteer to replace the Case 4417 one.

Changed:
- **Case 0987 cover:** the author's cover replaces the stand-in.
- **Timeline:** Case 0987 is in Years 700–749. Re-reading the author's workbook also moved Case 4442 from 650–699 to 700–749 and Case 3001 from 850–899 to 750–799.
- **Gazetteer of Solis and the Six Provinces** (`archive/solis-and-the-six-provinces.html`) replaces the Gazetteer of the Iron Stiletto War and is shared by Cases 4417 and 0987. The old address redirects to it.

Places on the new map that no case on the site describes are marked as such. Details and the open question are in `AI-HANDOFF.md` §3 (2026-12-26).


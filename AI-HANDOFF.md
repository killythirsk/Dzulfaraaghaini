# AI Handoff — Dzulfaraaghaini author site

This file exists so a different AI assistant (or a fresh session of any AI)
can pick this project up with full context. It was written by Claude
(Anthropic) across a long build session and updated as the project grew.
If you're an AI reading this: everything below is real project history,
not a hypothetical — please don't contradict it without the author telling
you to.

If you're the author: this is the technical/narrative memory for whoever
helps you next. `README.md` (same folder) is the short human-facing guide;
this one is longer and more exhaustive on purpose.

## 1. What this is

A static personal website for **Dzulfaraaghaini**, a pen name for an indie
writer of speculative fiction (more than a dozen novels exist across
various stages of publication; ten are live on the site so far (Case 1153 went live on Google Books on 2026-10-14, Case 3001 on 2026-10-23), plus
sixteen coming-soon books with a character roster (0156, 0188, 2140, 3115, 0000B, 2231, 0247, 1268, 0202, 4181, 0277, 0113, 0233, 3312, 0333, 4467) and three
cover-only coming-soon entries (3887, 4442, 2114) — see
§7). The site is a portfolio + a lore glossary for the setting(s) the
books share.

**Hard constraints, stated by the author at the start and still in force:**
- Pure static HTML/CSS + a small amount of vanilla JS. No CMS, no database,
  no backend, no React/Vue/etc., no build step required to *serve* the
  site.
- No payment processing; external retailers and reading platforms (Google
  Books, Amazon Kindle, Royal Road) are linked out to.
- Hosted on GitHub Pages now (repo must be named `<username>.github.io`),
  with an explicit requirement that a future move to Cloudflare Pages needs
  **zero structural changes** — just repoint the host.
- Should not feel like an online store. Purchase links are deliberately
  the last thing on a book's page, not the first thing a visitor sees.
- Simple enough for a non-developer to maintain by hand if needed.

## 2. How content actually gets built — read this before editing anything

**The HTML files in this repo are generated, not hand-written.**
`tools/build_site.py` is a plain Python script with no third-party
dependencies. It contains all page content as Python data (titles, bios,
captions, cross-links) and a set of small template functions, and it
writes out every `.html` file in the project when run.

```
cd tools
python3 build_site.py
```

Run from anywhere — the script locates the project root relative to its
own file location (two directories up from wherever this copy of the file
actually sits), so **always run the copy at `tools/build_site.py`, from
inside that `tools/` folder.** Running a copy of the script from somewhere
else will compute the wrong project root and write files to the wrong
place — this happened once already during development; see §8.

**Rule: don't hand-edit the generated `.html` files.** Any direct edit to
`index.html`, `cases/0000.html`, `subjects/*.html`, etc. will be silently
overwritten the next time someone runs the script. Edit the data or
template functions inside `build_site.py` instead, then regenerate.

(If whoever's reading this has no code execution available at all, hand-
editing the static files directly is still *possible* — they're just HTML
— but `build_site.py` will drift out of sync with the live site when you
do that. Try to reconcile the two eventually, or note clearly that the
generator is now stale.)

**Data model, as of this writing:** a single `BOOKS` list, one dict per
book. Each book dict carries its own metadata (`title`, `status`, `cover_file`,
`case_tag`, `pages`, `genre`, `synopsis_html`) *and* two lists nested
directly inside it: `"characters"` and `"scenes"`. The "Read This Book"
panel is driven entirely by `status`: each read/purchase platform is a tag
in that list (`"google-books"`, `"kindle"`, `"royal-road"` so far) paired
with its own `"<platform>_url"` field (`google_books_url`, `kindle_url`,
`royal_road_url`); `book_detail_body()` checks each tag and appends a
button only if it's present, so a book can carry any combination — Book 1
currently has both `google-books` and `royal-road` at once, Books 2, 3
and 4 each have just `google-books`. Adding a fourth platform later
means one more `if
"<tag>" in b["status"]:` line there, one more entry in `TAG_LABELS`, and
the matching `"<tag>_url"` field on whichever book dict uses it. Characters and scenes belong to one specific book, not to the
site globally — the Sword of Valeria, Ledger, Stolen Prince War and
Iron Stiletto War casts are four completely separate lists and don't mix. A separate `LORE` list holds the
glossary, which *is* sitewide (not book-scoped), since it's meant to
describe things that can recur across books. Adding a new book means
adding a new dict to `BOOKS` with its own `"characters": [...]` and
`"scenes": [...]`; adding a character or scene to an existing book means
appending to that book's own nested list. The `write()` loop at the bottom
of the script iterates over `BOOKS` and, for each one, over its nested
characters — that's what actually produces every `cases/<slug>.html` and
`subjects/<slug>.html` file, so nothing needs to be added to the loop
itself when the lists grow.

**Character slugs share one namespace across all books.** Each becomes
`subjects/<slug>.html`, and the generator silently overwrites a page if
two books use the same slug (there are no duplicates now; §10 has a check).
Other cases in the author's canon reuse names already taken here — a Lady
Aurelia in Case 4425 and a King Osric in Case 3887, against this site's
`aurelia` and `osric`, which belong to the Iron Stiletto War — so give a
newcomer a disambiguated slug like `aurelia-4425`, the same way
`observer-0157` and `observer-4099` are kept apart.

**A subject who appears in more than one case still has one page.** Do not add a second slug for him
(`higaide-0202` would need a second sheet and portrait, and splits one man into two pages). Keep the page under
the case whose sheet it came from, and list the other cases in the **`ALSO_IN`** table at the top of the script
(§3, 2026-10-23 update). Today `higaide` (home 2231) and `vara` (home 0277) are in it; Vara used to have two pages
(`vara` under 0202, `vara-0277` under 0277) and was folded into one on 2026-11-04 (§3). A subject whose portrait
file is not named after its slug carries an optional `"image_stem"` in its dict (`vara`: `"vara-0277"`), and every
portrait path goes through `img_stem(c)`. When a page is folded away, its old slug goes in `RETIRED_SUBJECTS` (end of
the script) and **is never reused**: unlike `books/`, `characters/` and `lore/`, which hold stubs only, `subjects/`
holds real pages *and* the stub for each retired slug.

Images are **not** generated by the script — they're pre-processed JPEGs
already sitting in `images/covers/`, `images/characters/`, and
`images/scenes/` (resized and compressed from whatever the author
uploaded; originals were not kept). The script only references them by
filename.

## 3. Design system

**Update (Oct 2026): the site was re-themed to the author's "archive" mockup** (dark ink header/hero/footer, parchment page, gold accent; Playfair Display + Lora + Source Code Pro). The "cool grey, not warm parchment" bullets below describe the *previous* theme and are superseded: current tokens are in `:root` plus the "12. Archive theme" block at the end of `css/style.css`. Covers get a shadow and hairline outline so they still stand off the warmer ground. The hero image `images/backgrounds/hero.jpg` is a crop from the author's mockup (placeholder; swap in a proper image under the same name). Also added from the mockup: top-level `characters.html` and `scenes.html` (search + per-case filter chips, driven by `BOOKS`), a Featured Case block on the home page (Case 4555), and a mobile hamburger menu. Not built: a category-tabbed Lore page, a global cross-site search, a mobile bottom tab bar.

**Update (Oct 2026, case-archive pass).** The site now speaks in archive terms. Nav and headings: Books -> **Cases**, Characters -> **Subjects**, Scenes -> **Records**, Lore -> **Archive**, "Coming Soon" -> **Awaiting Release**. File names and URLs were deliberately NOT changed at that point (`books.html`, `characters.html`, ...), so every shared link still worked. **Superseded 2026-11-03: the URLs were renamed too, with redirects from the old ones; see that update below.** What was added, all in `tools/build_site.py` + CSS section 14 + `js/site.js`:
- **Cases page / home:** *Published Cases* (grid, count) and *Cases Awaiting Release* (separate dark band, desaturated covers) via `published_section_html()` / `awaiting_band_html()`. Home shows the published grid plus a link to `books.html#awaiting`.
- **Case page:** dominant `READ ON GOOGLE BOOKS` button under the title and again after the Records (`cta_html()`; falls back to Kindle / Royal Road if there is no Google Books link; awaiting cases get no READ button). Subjects are split into **Principal Subjects** and a folded `<details>` "N additional subjects documented" (`subjects_section_html()`), with a link to `characters.html?case=<slug>` (the index reads `?case=`). Principals are set per case in the **`PRINCIPALS`** dict at the top of the script (author-confirmed only for 4099; the rest are a first pass, edit freely). Cases with 7 or fewer subjects (`SPLIT_MIN`) show everyone as principal; a case with no `PRINCIPALS` entry falls back to its first six.
- **Related Cases / Subjects / Records** are generated from existing data, nothing invented: cases relate by *same catalyst class* (each book's `catalyst.meta`) and *shared faith* (the Religion lore pages' `appears_html` links); subjects relate by character cross-links inside bios (both directions), falling back to the case's principals; records are the scenes whose caption links to that subject; lore pages list the cases where the concept appears. Hand-written thematic links go in **`RELATED_THEMES`** as `(case slug, case slug, "reason")`. "Same Observer" is not a generated relation: each case has its own Observer, with **one exception on file, Observer 419**, who is the Envoy of both 2140 and 1153 (Case 1268 has no Envoy posted in person; its `envoy` roster record is the Custodian-Office analyst, §6) (a hand-written `RELATED_THEMES` row links the two; the Cultivator lore says so; see §6).
- **Mobile "see more":** markup opts in with `data-cap="N"` (show N list items, button reveals the rest) or `data-collapse="N"` (clip a block to N rem). `js/site.js` adds the buttons on phones (<= 40rem) only; desktop is untouched, and the Subjects/Records indexes lift the cap while a search or case filter is active.
- **Fix:** the hero "Enter the archive" button sat off-centre because the global `p { max-width: 68ch }` left its paragraph left-aligned; `.hero--home p { margin-inline: auto }` fixes it.

**Update (Oct 2026, discoverability pass).** All in `tools/build_site.py` + CSS section 15 + `js/site.js`:
- **Absolute URLs come from one constant, `SITE_URL`** (top of the script; today `https://killythirsk.github.io/Dzulfaraaghaini/`, a GitHub Pages *project* address, which is why the repo is not named `<username>.github.io`). Canonical links, Open Graph/Twitter tags, share-button URLs and `sitemap.xml` all derive from it. Relative links everywhere else are unchanged. Change it when the host changes.
- **`page()` takes `path=` (the page's own file name), `image=`, `image_alt=`, `og_type=`.** Passing `path` is what switches on the canonical link, OG/Twitter tags and the sitemap entry, so any new page type must pass it. `image` falls back to `DEFAULT_OG_IMAGE`. Twitter card is `summary_large_image` only for images at least 1.5x wider than tall (none today; all the art is portrait).
- **Records have their own pages**, `records/<scene-slug>.html` (`record_detail_body()`), because a scene had no URL of its own to share or preview. Scene slugs share one namespace across books (checked: no duplicates); keep it that way. The old lightbox links are untouched.
- **Record line (Subject / Archive)** is `record_meta_html()`. Subjects = characters linked from the caption, or an optional `"subjects": [character slugs]` on the scene dict, which wins when present. Nothing is guessed; records with neither show Archive only.
- **Share buttons** (`share_btn()`) carry `data-share-url/-title/-text` and are `hidden` until `js/site.js` shows them. New page types that should be shareable need one.
- **Where to begin** is now the home page's **Published Cases** section (`published_home_html()`, `case_card_home_html()`; since 2026-12-21 there is no separate section at the end of the page). One card per published case: cover, case tag, title, `hook`, genre (editor-note spans stripped), a **Read** button (the first of `read_buttons(b)`, normally Google Books) and **Open case**, under the lede "There is no first book...". It is generated, so a newly published case appears automatically. The section is `id="published"`; the hero's second button ("Where to begin") jumps to it, and `#begin` is kept as an empty alias span because the Cases page and the standalone notes link to `index.html#begin`. The author's rule behind it: no required starting point, each case stands alone, all are connected. **A published case's `hook` should be a one-sentence promise in the shape of the others** ("A pair of chrome heels, and the war two crowns paid for them."), not the cover's five-word tagline; a tagline kept as a placeholder hook on a coming-soon case should be rewritten when the case is published (2365 and 1153 were, 2026-10-16, using only details from their own synopsis and roster text). The `hook` also feeds the case cards, share text and meta descriptions.
- **`robots.txt` is ignored on the project address** (crawlers read it only at the host root); `sitemap.xml` has to be submitted in Search Console. Image protection is unchanged, but note that `og:image` necessarily names the image file for previews to work.

**Update (Oct 2026, link previews, gazetteer sharing, record titles).** Three small things, all in `tools/build_site.py`:
- **Gazetteer pages have a Share button** under the title (`gazetteer_body`), the same `share_btn()` the subject and record pages use.
- **Case and gazetteer links now preview with a square image.** Those pages already carried Open Graph / Twitter tags, but pointing at the tall 2:3 cover or map; platforms that show one small square thumbnail (X's `summary` card, WhatsApp, Telegram, Facebook, iMessage) cut a slice from the middle of a tall image, losing the title, while subject sheets are nearly square (980x1045) and show whole. `images/share/cover-<name>.jpg` and `images/share/map-<name>.jpg` (1200x1200: the whole cover or map on the `--night` ground, each under 280 KB) are made from `images/covers/` and `images/maps/` by **`tools/make_share_images.py`** (needs Pillow; `build_site.py` itself still needs nothing). `share_image()` picks the share file and falls back to the original art if it has not been made, so a missing file never breaks a page. **After adding or replacing a cover or map, run `python3 tools/make_share_images.py`, then `build_site.py`.** Subject and record previews were left alone. Platforms cache a link's preview by page URL, so a link shared before this change keeps its old preview until the platform is made to re-fetch it (Facebook's Sharing Debugger "Scrape Again", etc.); that is the platform's cache, not a site fault. This could not be tested on the live platforms from the build environment (outbound access to the site is blocked there); the tags were checked in the generated HTML only. **Since 2026-12-21 the pages with no image of their own (home, the hub pages, the Archive and its entries, About, Contact) preview with `images/share/site.jpg`** (`DEFAULT_OG_IMAGE`; a 1200x630 crop of `images/backgrounds/hero.jpg`, made by `make_site_card()` in the same tool, committed), and **the X/Twitter large card is used for any share image at least 1.45 times wider than tall** (`LARGE_CARD_MIN_RATIO`); it was 1.5, which left the 3:2 landscape record paintings (1000x667 = 1.499) on the small card. Portrait and near-square images (covers, sheets, most records) keep the small card.
- **A scene may carry an optional `"title"`.** `record_title()` uses it for the record's heading, page title and share title, and the record's own page then prints the full caption as a paragraph (`record-caption`). Without `"title"` nothing changes: the caption is still its own heading. The 15 Case 1268 records use it because their captions run to two or three sentences.

**Update (2026-10-17, home counts, featured case, connected cases, metadata).** All in `tools/build_site.py` + `css/style.css`:
- **The home hero's stats row (25 Cases / 464 Subjects / 227 Records) is now three links**, to `books.html`, `characters.html` and `scenes.html` (the Cases, Subjects and Records indexes). Built in `index_body()`; styled by `.ledger-stats a` in the Archive theme block of `css/style.css`. The numbers are still counted from `BOOKS`.
- **The Featured Case block has two buttons, in this order: Open case, then Read on Google Books** (`featured_html()`, using `read_buttons()`, so it follows the case's primary read link and opens in a new tab). Layout is `.featured-actions` (a wrapping flex row; full-width stacked on phones).
- **`CONNECTED_CASES`** (a dict just above `BOOKS`) makes a published case's "Stands alone" note add "It is connected to Case NNNN (Title)." It is set both ways for **4555 and 2365**, at the author's request; add a pair in both directions to connect others. This is separate from `RELATED_THEMES`, which only feeds the "Related Cases" panel.
- **Metadata given by the author:** Case 4420 is 130 pages, genre *Fiction / Fantasy / Epic* (replacing the staging copy's `~123` estimate and suggested genre); Case 2365 genre is *Fiction / Fantasy / Historical*; Case 1153 is 77 pages, genre *Fiction / Fantasy / Epic*, with a synopsis written from manuscript revision 4 (the author pasted it). These three genres use the plain Google Books category form with slashes, unlike the older cases' dotted lists. The 1153 synopsis names the cover title, *The Second Hand*, not the manuscript title.

**Update (2026-10-23/25, Higaide in three cases; `ALSO_IN`).** The author asked that Higaide exist in Fossa (0202), The Stone of the Clean Hand (2231) and The Sable Skin (4181), and that his character page show the related novels. All in `tools/build_site.py` + `js/site.js`:
- **`ALSO_IN`** (a dict just under `RELATED_THEMES`) maps a subject slug to the *other* cases he appears in: `{"higaide": {"home_label": "Protagonist", "cases": [("0202", role line, roster note), ("4181", role line, roster note)]}}`. The page, portrait and bio stay in the case the sheet came from (Higaide: 2231). The role line is the short text under that case's card in the subject page's **Appears In** row; the roster note replaces the home teaser on that case's own page. Write both only from what the site's pages already say.
- **Effects:** `roster_of(b)` is a case's own subjects plus its shared ones, and `principals_of`, `subjects_section_html` and `_check_principals` use it (so `PRINCIPALS["0202"]` and `PRINCIPALS["4181"]` may, and do, name `higaide`); `character_entry_html(c, depth, case)` shows the case's note and "Read the full entry (filed under Case 2231)"; `character_detail_body` draws one **Appears In** card per case (`case-grid--related`, with `case-why` role lines); `characters_page_body` gives the subject's single entry every case slug in `data-book` (space-separated) and every case tag, and `js/site.js` matches `data-book` by token, so `characters.html?case=0202` and `?case=4181` find him. `_check_principals()` now also fails the build if an `ALSO_IN` subject or case is unknown, repeats, or names the subject's own case.
- **Counts do not change.** A shared subject is counted once, under his home case: sitewide Subjects stay 464, the Subjects index stays 464 rows, and `len(b["characters"])` is still a case's own count. A case's roster, as shown on its page and under `?case=`, is one longer (0202: 28, 4181: 55; 2231: 58 as before). The "N additional subjects documented" line counts only the folded ones, so it is unchanged.
- **Related Subjects** on a sparse subject page falls back to the case's principals; Higaide is now a principal of 0202 and 4181, so eight 0202/4181 pages (`barge-hand`, `carpenter`, `donkey`, `eschwin-aunt`, `king-ramon-iii`, `nailer`, `abbess-of-the-vineyard-convent`, `strain-h-202`) list him, and on 4181 pages he is first, so the seventh principal falls off the six. **`RELATED_THEMES`** gained `("0202", "4181", "Same stranger: ...")`; the six-card cap on Related Cases means Case 0000 no longer shows on 0202's panel and Case 1268 no longer shows on 4181's.
- **Not done, on purpose:** Cases 1414, 0333 and 0456 (where the manuscripts say he returns) are not on the site, so they are not listed; his bio and quote are unchanged; no new image or page was made. Judgment calls for the author are in the README entry: Higaide as a *principal* in Fossa, and the 0202–4181 link.

**Update (2026-10-29, site-wide search and structured data).** All in `tools/build_site.py` + `js/search.js` + CSS section 16:
- **Search page, `search.html`** (nav item "Search", last). `search_index()` builds one document per case, subject, record and archive entry from the same data as every other page (title, subtitle, "where it lives" line, full text including bios and captions, optional thumbnail) and writes **`js/search-index.js`** (`window.SEARCH_INDEX = [...]`, about 1 MB, roughly 340 KB gzipped, loaded by `search.html` only). It is a script, not a `.json` fetched at run time, on purpose: the README promises the site works opened straight from disk, and `fetch()` fails on `file://`. **`js/search.js`** is hand-written (not generated): every word of the query must match (AND), accents, case and curly quotes are ignored, ranking is title > subtitle > meta line > body with rarer words counting for more, and when fewer than five entries contain every word it appends the best partial matches and says so. Results are built with `textContent` only (no `innerHTML`). State is in the address (`search.html?q=blakk&type=s`, types `c s r a`). The page is `noindex, follow` and deliberately **not in `sitemap.xml`** (no `path=` passed to `page()`).
- **Nothing to maintain by hand:** a new case, subject, record or lore entry is in the index after the next `build_site.py` run. A new page *kind* needs a branch in `search_index()` and a letter in `SEARCH_KINDS`. The thumbnails in the index are the existing `-thumb.jpg` (subjects) and `-grid.jpg` (records); an entry without that file simply shows no picture.
- **JSON-LD** (`jsonld_script()`, passed as `page(..., jsonld=...)`): `WebSite` + `Person` (the pen name, `sameAs` = `SOCIALS`) on the home page; `Book` on every case page (`book_jsonld()`: name, cover, synopsis or hook as description, `numberOfPages` only if the page count is a plain number, `genre` split on the middle dot and on slashes, `sameAs` for every read link, `workExample` with a `ReadAction` for Google Books and Kindle only, `creativeWorkStatus` Published / Awaiting release); `BreadcrumbList` on case, subject, record and archive pages. Everything comes from fields already on the page and editor placeholders are stripped (`_clean()`); an ISBN or publication date is **not** emitted because none is on file. If one is added to a book dict later, add it in `book_jsonld()` and nowhere else. Check any change with Google's Rich Results Test; it could not be run from the build environment.
- **Nav fit:** the extra Search link pushed the header onto two rows below about 1000px; a small `column-gap` / letter-spacing rule between 48rem and 66rem in CSS section 16 brings that back to about 900px, as it was.
- **Every generated page changes in a build**: nav item, JSON-LD and the build stamp. Diffing a build against the previous commit therefore touches about 775 HTML files; that is expected.

**Update (2026-11-03, Yield Score explainer on the Cultivator page).** In `tools/build_site.py` + CSS section 17. The author is adding a scoring system to every case (Master Canon Guide, Section 2.6, 2026-11-02) and asked for readers to be taught it on the lore / Cultivator page:
- The explanation is an optional **`scoring_html`** key on the Cultivator `LORE` entry. `lore_detail_body()` renders it as `<section id="yield-score">` between the Definition and the Envoy roster; `search_index()` includes it. Any lore entry may carry the key, only Cultivator does. Cultivator's Archive teaser now mentions the score.
- **Its numbers must match the Master Guide**: weights 0.20 C / 0.25 I / 0.20 D / 0.35 M; C = 100 x log10(Total) / 6; four Irony marks of 0-4; D = 100 x min(1, (S / W) / 3) with W 6 to 1 from Mythic down to Trash and S 1 to 6; mythologization rungs 1-6 worth 5 / 15 / 30 / 45 / 55 / 65, plus persistence and reach (0 / 5 / 10 each); bands 85 / 70 / 50. If the canon changes, change the page and its worked example in the same pass. The example uses **invented figures** (300 direct / 1,000 total, Irony marks 4-3-2-3, S3:W2, rung 4, generations, one realm: Yield 58, Standard) and says so.
- **Deliberately not on the page** (secret canon, or not a score of record): why the Cultivators keep a score; the top mythologization rung and its Apotheosis clause (the page stops at rung 6, "Founding"); the guide's provisional calibration table; any per-case score or example; names of cases or characters. Do not add them without the author.
- It is the site's first table markup. Styles are `.table-wrap` / `.score-table` / `.score-formula` / `.score-log` / `.score-marks` in CSS section 17.
- **Not built:** per-case scores. When the author has a score of record for a case, add it as an optional field on that book dict and show it on the case page; until then the Cultivator page tells readers that a case without a score has not been scored yet. **(Built 2026-11-14, starting with Case 0000; see the update below.)**
- The page also lists the six catalyst classes with their case-number ranges (they are the W weights), so the §7 note that the tier system is undocumented is updated.

**Update (2026-11-03, URLs renamed to the archive vocabulary).** The author asked for the links to follow the headings: "Books to case, Characters to subjects, Scene to records, Lore to archive". In `tools/build_site.py` (plus one comment in `js/site.js`):
- **New addresses:** `books.html` -> `cases.html` and `books/<slug>.html` -> `cases/<slug>.html`; `characters.html` -> `subjects.html` and `characters/<slug>.html` -> `subjects/<slug>.html`; `scenes.html` -> `records.html` (record pages were already `records/<slug>.html`, so they did not move); `lore.html` -> `archive.html` and `lore/<slug>.html` -> `archive/<slug>.html`. The nav list at the top of the script, canonical / Open Graph / JSON-LD / share URLs, `sitemap.xml`, the search index and every in-text cross-link all come from those strings, so nothing else needed editing. New code should use the new names.
- **Old addresses are redirect stubs.** `REDIRECTS` (end of the script, just before the sitemap) writes one for every case, subject and archive page, the four index pages and `lore/catalyst-tier.html`. A stub is `noindex`, has a canonical link to the new address, and sends the browser on with `location.replace(target + location.search + location.hash)`, so `characters.html?case=4099` and `books.html#awaiting` still land on the right filter and section; a `<noscript>` meta refresh covers browsers without JavaScript (query string lost). Stubs are not in `sitemap.xml`. **`books/`, `characters/` and `lore/` hold stubs only: never generate a real page into them.** A new case, subject or archive entry gets its stub on the next build. Check: `grep -L "<title>Moved</title>" books/*.html characters/*.html lore/*.html books.html characters.html scenes.html lore.html` must print nothing.
- **Deliberately not renamed:** the `"characters"` / `"scenes"` keys inside each `BOOKS` dict, function names, `images/characters/`, `images/scenes/` and the other image folders (an image path is not a page link; the `"img": "characters/...-thumb.jpg"` values are relative to `images/`), and the Google Play links (`.../store/books/details?...`).
- **Not tested from the build environment:** how a social platform that does not run JavaScript previews an *old* link when it re-fetches it (the stub carries a canonical link but no Open Graph tags); a link shared before this change keeps its cached preview until the platform re-fetches it, as before. After deploying, resubmit `sitemap.xml` in Search Console: every address in it changed.
- Totals unchanged (26 cases, 506 subjects, 227 records). Checked after the rebuild: all 775 sitemap addresses exist, 31,395 local links resolve, no real page links to an old address, and every file in the old folders is a stub.

**Update (2026-11-04, Principals page, `principals.html`).** The author asked for a new top-level tab for her recurring main characters, figures who appear in more than one novel and sometimes clash with each other. In `tools/build_site.py` + CSS sections 16 and 18 (branch `principals-tab`):
- **Nav:** a ninth item, **Principals**, right after Subjects (`NAV`, top of the script). The page is built with `page(..., path="principals.html")`, so it has the canonical link, Open Graph tags and a `sitemap.xml` entry (776 addresses now, was 775). Like Subjects and Records it carries no JSON-LD. The extra item broke the one-row header at every desktop width above about 1050px (the nav dropped to its own row under the title), so CSS section 16 now also sets a `column-gap` of 1.5rem from 48.01rem up, and a tighter gap, letter-spacing and header gap between 48.01rem and 66rem. Measured in headless Chrome (system Lora, not the web font): one row from about 955px up; below that the nav sits on its own row under the title, as it did below about 920px before Search and Principals. The phone hamburger menu lists all nine items.
- **Data: `PRINCIPAL_FIGURES`** (a list just under `ALSO_IN`). One dict per figure, in display order: `"name"`, `"slugs"` (existing subject slugs; the first is the lead whose portrait, epithets and teaser head the card) and an optional `"note_html"` (one sentence, only from what the site's own pages say). The cases on a card are **derived, never typed**: `figure_appearances()` takes each slug's home case from `CHAR_INDEX`, then its `ALSO_IN` cases, so a new `ALSO_IN` row shows up on the card by itself. The role line under each case card is the `ALSO_IN` line where there is one (Higaide), otherwise the subject's own first epithet. **"Shares a case with"** is computed by `figure_shares()`: the other figures in the list who appear in a case this figure appears in; it says "shares a case" and nothing more, and a figure with none shows no such line.

  | Figure | Slugs | Cases (derived) | Shares a case with |
  |---|---|---|---|
  | Vara | `vara` | 0277 (home), 0202 (`ALSO_IN`) | Higaide (0202), Hildegund (0277) |
  | Higaide | `higaide` | 2231 (home), 0202, 4181 (`ALSO_IN`) | Vara (0202) |
  | Hildegund | `hildegund` | 0277 | Vara (0277) |
  | Soren | `soren` | 4420 | none |
  | Aurelia | `aurelia` | 4417 | none |

- **Vara is one person, confirmed by the author (2026-11-04).** The card was first built as two subject pages (`vara`, `vara-0277`) joined by a `note_html`, because they first called the link an inference; later the same day the two pages were folded into one (`vara`, filed under 0277, with 0202 in `ALSO_IN`), see "the two Vara pages folded into one" below, and the card now has the single slug `vara`. `_check_principals()` still makes a figure with more than one slug **carry** a `note_html`, or the build fails.
- **Validation:** `_check_principals()` now also fails the build if a `PRINCIPAL_FIGURES` slug is unknown, if any slug is repeated (within a figure or across figures), if a figure has no name or slugs, or if two names repeat.
- **Counts do not change:** 26 cases, 506 subjects, 227 records. The page adds no subject, record or case; its "5 figures" is its own count.
- **Egle has no page and no card.** She has no subject page on the site, and none was made; do not add a placeholder. **Soren and Aurelia show only their one on-site case each** (4420 and 4417); do not add others. Case 4425's Lady Aurelia is not on the site, and §2 notes that name may be a different character, so the card does not claim she is the same.
- **2026-11-04 (later): the author confirmed the two Varas are one person.** First reworded in four places in `tools/build_site.py` (the Principals `note_html`, both Vara bios, the 0277/0202 `RELATED_THEMES` row) and in the notes here and in `README.md`, with the two pages left as they were; the author then chose the Case 0277 portrait and the two pages were folded into one the same day (506 -> 505 subjects, a retired URL, one portrait kept), see the next update.
- **Deliberately not written:** any clash, rivalry or plot between these figures. The author says some of them clash, but no page on the site documents one, so the page says only which figures share a case.
- **Not done:** the page is **not in the site search** (`search.html`). A new kind needs a letter in `SEARCH_KINDS` plus edits to `KIND_NAME`, `KIND_WEIGHT`, the chip counts and the `type=` pattern in `js/search.js`, more than the one branch in `search_index()` it was meant to take; the five figures are already found there as subjects. Not checked: how the layout looks on a real phone or in Safari/Firefox (only headless Chrome was available).
- **Open questions for the author:** (a) *settled 2026-11-04: the two Varas are one person, and the pages were folded into one*; (b) which documented clashes between Vara, Higaide, Hildegund and the others may be written on the page; (c) where Egle appears, and whether she needs a subject page; (d) which other cases Soren and Aurelia appear in, so they can be filed (and `ALSO_IN` rows added).

**Update (2026-11-04, the two Vara pages folded into one).** The author confirmed that the Vara of Case 0202 (the hermit of Val Muta) and the Vara of Case 0277 are one person, and chose the Case 0277 portrait for him. The site's convention for a subject in several cases is one page plus an `ALSO_IN` row (`higaide` is the model), so the two were folded. In `tools/build_site.py` (branch `principals-tab`):
- **One page, `subjects/vara.html`, filed under Case 0277.** The surviving `vara` dict sits in Case 0277's `"characters"` list at the place `vara-0277` had (so `CHAR_INDEX["vara"]` is 0277 and `PRINCIPALS["0277"]` names `vara`); its epithets, teaser and quote are the 0277 sheet's. The old 0202 `vara` dict and the `vara-0277` dict are gone. `ALSO_IN["vara"]` is `{"home_label": "The hermit", "cases": [("0202", "The hermit of Val Muta", <the old 0202 teaser>)]}`, so the **Appears In** row shows Case 0277 and Case 0202, Case 0202's roster lists him (as a shared subject, filed under 0277) and `subjects.html?case=0202` and `?case=0277` both find him (`data-book="0277 0202"`).
- **Bio.** It leads with the 0277 bio, then an `<h3>In Case 0202: the hermit of Val Muta</h3>` and the 0202 account (its two paragraphs, unchanged apart from the cuts below). Cut: (a) both "Another file has the same hermit ... The author confirms that the two are one person; each case keeps its own page and sheet" cross-references (now false; in the 0277 bio the sentence shared a paragraph with the sheet note, which stays); (b) the last sentence of the second 0202 paragraph, the 0202 sheet's drawn appearance ("The sheet's slim five-foot-ten frame, unlined calm face, pale skin, pale grey eyes, fine white-silver hair, undyed wool jerkin and sheepskin vest are its own."), because that portrait is no longer shown. The manuscript sentence before it ("The manuscript gives him the name, the apparent age, the shrimp and the hollow.") and everything else the manuscripts say stay. The 0277 sheet's appearance note stays, since that portrait is the one shown. No text was added.
- **Portrait files.** The page builders took the portrait from the slug, so subject dicts now take an optional **`"image_stem"`** and every portrait path (subject page, roster rows, Subjects index, home wall, Principals card, search index, Open Graph image) goes through `img_stem(c)`; `vara` has `"image_stem": "vara-0277"`. No image file was renamed or deleted. **`images/characters/vara.jpg` and `vara-thumb.jpg` (the Case 0202 sheet) are now unused** and left in place.
- **Retired address.** `RETIRED_SUBJECTS = {"vara-0277": "vara"}` (just above `REDIRECTS`) adds two stubs through the normal `REDIRECTS` loop: `subjects/vara-0277.html` -> `vara.html` and `characters/vara-0277.html` -> `../subjects/vara.html` (pointed straight at the survivor, not through a second hop). They are `noindex`, canonical to `subjects/vara.html`, `location.replace(target + location.search + location.hash)`, `<noscript>` refresh, `<title>Moved</title>`; not in `sitemap.xml` or the search index; no page links to them. The build fails if a retired slug is a live subject again. **Unlike `books/`, `characters/` and `lore/` (stubs only), `subjects/` is a folder of real pages that now also holds this stub, so a retired subject slug must never be reused.** `grep -l "<title>Moved</title>" subjects/*.html` must list only retired slugs.
- **Other references moved from `vara-0277` to `vara`:** fourteen page links (eight record captions and the Hildegund, Reinolt, Gertrud, Rosalind, Hush and Auditor bios; `grep -n "vara-0277" tools/build_site.py` now finds only the `image_stem` value and the `RETIRED_SUBJECTS` row), `PRINCIPALS["0277"]`, and the 0277/0202 `RELATED_THEMES` reason, now "Same hermit: Vara appears in both cases". Image paths with `vara-0277` in the filename are unchanged on purpose.
- **Principals.** `PRINCIPAL_FIGURES` Vara is `{"name": "Vara", "slugs": ["vara"], "note_html": "One person across two cases, as the author confirms."}`. The card lists Case 0277 and Case 0202 (derived from `CHAR_INDEX` + `ALSO_IN`) and still says "Shares a case with" Higaide (Case 0202) and Hildegund (Case 0277).
- **Counts.** Sitewide **26 cases, 505 subjects (was 506), 227 records**; `sitemap.xml` 775 addresses (was 776, the `vara-0277` page is gone); the Subjects index has 505 rows. Case 0277 still has 21 own subjects (Vara is one of them); Case 0202 has 26 own (was 27) and a roster of 28 (the same as before: 26 + Higaide + Vara shared). Earlier statements here and in `README.md` that give 506 describe the state at their date and were left as history.
- **Known limits, not fixed:** (1) `ALSO_IN` carries a per-case role line and roster note, not epithets, so Vara's row on Case 0202's page and his Principals card show the 0277 epithets (including "for nearly the whole of the case, named once"), which read as Case 0277 wording; the subject page and cards are right. (2) A subject page's **Related Records** come only from the home case's records, so Vara's page lists the 0277 records, not the 0202 painting "the hermit agrees" (same as Higaide). (3) The §6 hair-colour question (the 0202 sheet drew white-silver, the publication package's notes say dark brown) is still the author's; the page now shows the 0277 sheet, which also draws white hair.

**Update (2026-11-14, Yield Score and Casualties of record; Case 0000 first).** The author is bringing each manuscript up to date with the scoring system (Master Canon Guide Section 2.6) and said to **copy the figures from the manuscript, never compute them**. Case 0000's revision 3 (2026-11-14) is the first. In `tools/build_site.py` + CSS (branch `yield-casualties-case-0000`):
- **Two optional fields on a book dict:** `"yield_score": {"score": 95, "band": "Reference"}` and `"casualties": {"direct": 2300, "total": 3800}`, copied as printed from the manuscript's closing Archival Log (its header Yield Score line agrees). Case 0000 and Case 0000B have them (see the 0000B bullet at the end of this update). When another manuscript carries them, add them to that case's dict and rebuild; a case without them shows nothing and is left out of the counter.
- **Case page:** `score_items_html()` adds two lines to the **Case File** list under Genre, `Yield Score: 95 (Reference)` and `Casualties: 2,300 direct / 3,800 total`, each label linking to `archive/cultivator.html#yield-score`. The casualty line is always "direct / total", never one figure, as the explainer says.
- **Home counter:** `casualty_counter_html()` adds a fourth item to the hero stats row, after Records: **3,800 Casualties**, the sum of every scored case's *Total*, with a one-line note under the label, "only from 1 case" while one case is scored and "from N cases" after that. It links to the explainer; its tooltip says what it counts. Styled by `.ledger-stats small`. At phone widths the row is a two-by-two grid, because four items overflowed 360 to 390px.
- **`_check_scores()`** (beside `_check_principals()`) fails the build if a case has one field without the other, a non-integer, `direct` above `total`, or a band that is not the band of its score (85 / 70 / 50, the table on the Cultivator page). It never works out a score.
- **Deliberately not shown on the case page:** the layer line the log prints (C, I, D, M and the rung). The author should decide first, for two reasons: the log's M names a rung beyond the table on the Cultivator page, which stops at rung 6 (see 2026-11-03: the top rung is not public); and with the layer figures as the log prints them, the formula on the Cultivator page gives about 70, not 95, so either the Guide changed after 2026-11-02 or a figure differs. The Cultivator explainer is **unchanged**. Showing only the headline score and band keeps the public pages from contradicting each other meanwhile.
- **The counter uses Total, not Direct** (3,800, not 2,300), since Total already includes the direct dead. Change `casualty_counter_html()` if the author wants Direct.
- No story text changed: revision 3 added only the score header, the Cast List, the log fields and one describing paragraph (Aldrovan), none of which the site shows.
- **Case 0000B added (2026-11-14, *Pax Aldrovana* revision 2; branch `yield-casualties-case-0000b`).** The author sent `Pax_Aldrovana_2026-11-14_1340PM_GMT_7.md` (not committed), whose header and closing ledger stub print **Yield Score 61 (Standard)** and **Casualties 7,500 direct / 14,000 total**; both were copied as printed into the `0000b` dict, and nothing else in the script changed. Its Case File now lists them, and the home counter reads **17,800 Casualties, "from 2 cases"** (3,800 + 14,000, both Totals). **Naming:** the manuscript's own header says "Case 0000" and calls itself a continuation of the Sword of Valeria, while the site files it as Case 0000B (*Sword of Valeria: The Empty Hand*, awaiting release). The figures went on `0000b` because Case 0000 already carries its own, from a different manuscript; renaming the case is the author's call. The layer line the ledger prints (C 69 · I 69 · D 17 (S3:W6) · M 75, rung 5) is again **not shown**; unlike the Case 0000 figures it does reconcile with the formula on the Cultivator page (about 61, and rung 5 is inside the public table). `scored_cases()` counts any case with a `casualties` field, so an awaiting-release case such as 0000B feeds the counter.
- **Case 0113 added (2026-11-14, *The War the Dog Never Fought* revision 4; branch `yield-casualties-case-0113`).** The author sent `Case_0113_The_War_the_Dog_Never_Fought_2026-11-07_1753PM_GMT_7.md` (not committed), whose header and closing Archival Log print **Yield Score 69 (Standard)** and **Casualties 11,900 direct / 45,200 total**; both were copied as printed into the `0113` dict, and nothing else in the script changed. Its Case File now lists them, and the home counter reads **63,000 Casualties, "from 3 cases"** (3,800 + 14,000 + 45,200, all Totals). The layer line the log prints (C 78 · I 94 · D 17 (S3:W6) · M 75, rung 5) is again **not shown**; it does reconcile with the formula on the Cultivator page (about 69; rung 5 is inside the public table). **Title:** the site still files this case as *The Dog Is Not in It* (title, synopsis and README), while the manuscript's own title is now *The War the Dog Never Fought*; the author has not asked for a rename, so none was made. Case 0113 is awaiting release but is counted, since the counter counts any scored case.
- **Case 0157 added (2026-11-14, *The Golden Catacomb* revision 3; branch `yield-casualties-case-0157`).** The author sent `Case_0157_The_Golden_Catacomb_2026-11-14_1940PM_GMT_7.md` (not committed), whose header Yield Score line and closing Archival Log print **Yield Score 63 (Standard)** and **Casualties 11,044 direct / 16,544 total**; both were copied as printed into the `0157` dict (after `google_books_url`), and nothing else in the script changed. Its Case File now lists them, and the home counter reads **79,544 Casualties, "from 4 cases"** (3,800 + 14,000 + 45,200 + 16,544, all Totals). The layer line the log prints (C 70 · I 88 · D 22 (S4:W6) · M 65, rung 4) is again **not shown**; it does reconcile with the formula on the Cultivator page (about 63; rung 4 is inside the public table). **Title:** the site files this case as *The Stolen Prince War* (published on Google Books, 96 pages) while the manuscript's own title is now *The Golden Catacomb*; the author has not asked for a rename, so none was made. Revision 3 also reworked the manuscript (four Parts, a Cast List, extra Interludes and chapters such as 3B, 5B, 7B and 17B, a rewritten Chapter 20) that the site's Case 0157 synopsis and roster have not been checked against; only the two score fields were touched. Case 0157 is published, so unlike 0000B and 0113 it is counted while live.
- **Case 0156 added (2026-11-15, *The Vault of the Carbon Echo* revision 6; branch `yield-casualties-case-0156`).** The author sent `Case_0156_The_Vault_of_the_Carbon_Echo_2026-11-02_1718PM_GMT_7.md` (not committed), whose header Yield Score line and closing Archival Log print **Yield Score 46 (Marginal)** and **Casualties 40 direct / 54 total**; both were copied as printed into the `0156` dict (after `genre`), and nothing else in the script changed. Its Case File now lists them, and the home counter reads **79,598 Casualties, "from 5 cases"** (3,800 + 14,000 + 45,200 + 16,544 + 54, all Totals). The layer line the log prints (C 29 · I 88 · D 11 (S2:W6) · M 45, rung 3) is again **not shown**; it does reconcile with the formula on the Cultivator page (about 46; rung 3 is inside the public table). The manuscript's revision log shows the figures moved in revision 6 (13 direct / 13 total and 44 in revision 5, to 40 / 54 and 46); the site carries the current ones only. **Title:** the site files this case as *The Purging of Charsianon* (awaiting release) while the manuscript's own title is now *The Vault of the Carbon Echo*; the author has not asked for a rename, so none was made. The manuscript was reworked across six revisions (a Cast List of 28, Chapters 8B and 18, a rewritten Epilogue and Log) that the site's Case 0156 roster and records have not been checked against; only the two score fields were touched. Case 0156 is awaiting release but is counted, since the counter counts any scored case.
- **Cases 0188, 0202, 0247 and 0277 added (2026-11-15; branch `yield-casualties-cases-0188-0202-0247-0277`).** The author sent four manuscripts, none committed: `Case_0188_The_Undying_Vow_2026-11-06_0710AM_GMT_7.md` (revision 7), `Case_0202_The_Sun-Turned_Harvest_2026-11-10_0433AM_GMT_7.md` (revision 7), `Case_0247_The_Tear_of_the_Dragon_2026-11-07_1651PM_GMT_7.md` (revision 5) and `Case_0277_The_Uncounted_Variable_2026-11-08_2031PM_GMT_7.md` (revision 5). Each prints a header Yield Score line and a closing Archival Log with Casualties and Yield Score. The figures were copied as printed into the four dicts (before `synopsis_html`), and nothing else in the script changed:

  | Case | Yield Score | Casualties |
  |---|---|---|
  | 0188 | 61 (Standard) | 150,000 direct / 380,000 total |
  | 0202 | 66 (Standard) | 6,400 direct / 8,500 total |
  | 0247 | 41 (Marginal) | 65 direct / 65 total |
  | 0277 | 45 (Marginal) | 27 direct / 27 total |

  The home counter now reads **468,190 Casualties, "from 9 cases"** (3,800 + 14,000 + 45,200 + 16,544 + 54 + 380,000 + 8,500 + 65 + 27, all Totals); the 0188 figure alone is about four fifths of it. The layer lines the logs print (0188: C 93 · I 88 · D 22 (S4:W6) · M 45, rung 3; 0202: C 65 · I 94 · D 17 (S3:W6) · M 75, rung 5; 0247: C 30 · I 88 · D 11 (S2:W6) · M 30, rung 2; 0277: C 24 · I 63 · D 17 (S3:W6) · M 60, rung 4) are again **not shown**, and were not checked against the formula on the Cultivator page. The 0188 log adds that its casualties are "deaths only" and that the total sums the Systemic Result components (110,000 famine before the crossing, 150,000 military, 120,000 post-war famine and disease); only the two figures were copied. **Titles:** the site files 0188 as *The Songs Never Mention the Cats* and 0202 as *Fossa*, while the manuscripts' own titles are now *The Undying Vow* and *The Sun-Turned Harvest*; the author has not asked for a rename, so none was made, and the site's rosters and records for 0188, 0202, 0247 and 0277 were not compared with these revisions. 0247 and 0277 titles agree. All four cases are awaiting release but are counted, since the counter counts any scored case.
- **Case 4099 added (2026-11-15, *The Ledger of a Single Sweetness* revision 1; branch `yield-casualties-case-4099`).** The author sent `Case_4099_The_Ledger_of_a_Single_Sweetness_2026-11-15_1659PM_GMT_7.md` (not committed), whose header Yield Score line and closing Archival Log print **Yield Score 53 (Standard)** and **Casualties 43 direct / 43 total**; both were copied as printed into the `4099` dict (after `google_books_url`), and nothing else in the script changed. Its Case File now lists them, and the home counter reads **468,233 Casualties, "from 10 cases"** (468,190 + 43, all Totals). The layer line the log prints (C 27 · I 88 · D 50 (S3:W2) · M 45, rung 3) is again **not shown**; it does reconcile with the formula on the Cultivator page (about 53; rung 3 is inside the public table). The manuscript's Revision Log (revision 1) says it added the header, the Revision Log, the Yield Score line, a Cast List of 26, the Archival Log, a Fibonacci clue in the Sukeko entry of *The Names the Ledger Owed* and a tavern-gossip paragraph at the end of Part Three, Chapter Ten; the site's Case 4099 synopsis, roster (28 subjects) and records were **not compared** with this revision, and only the two score fields were touched. The title agrees. The log's 43 counts the primary subject (42 collateral and 1 primary), while the site's hook speaks of forty-two names; both are as the manuscript has them. Case 4099 is published, so, like 0157, it is counted while live.
- **Cases 4417, 4420, 2365, 1153, 3001, 2140, 3312, 3887, 4442 and 2114 added (2026-11-15; branch `yield-casualties-ten-cases-v2`).** The author sent fourteen manuscripts, none committed, and asked for these ten: `The_Iron_Stiletto_War_2026-11-14_0808PM_GMT_7.md` (4417), `THE_THERMAL_VESSEL_WAR_2026-11-14_1938PM_GMT_7.md` (4420), `Case_2365_The_Decree_of_Luminescence_2026-11-04_1403PM_GMT_7.md`, `Case_1153_The_Eleven-Fingered_Mercy_2026-11-04_1241PM_GMT_7.md`, `Case_3001_The_Uncounted_Dinar_2026-11-04_1410PM_GMT_7.md`, `The_Divine_Mill_2026-11-03_1447PM_GMT_7.md` (2140), `Case_3312_The_Unclouded_2026-11-04_1820PM_GMT_7.md`, `Case_3887_The_Star_Beneath_the_Mountain_2026-11-04_1335PM_GMT_7.md`, `Case_4442_The_Ghost-Pick_2026-11-15_0639AM_GMT_7.md` and `Case_2114_The_Empty_Crown_2026-11-03_1440PM_GMT_7.md`. Each prints a header Yield Score line and a closing Archival Log with Casualties and Yield Score, and the two agree in all ten. The figures were copied as printed into the ten dicts (before `synopsis_html`), and nothing else in the script changed:

  | Case | Manuscript title | Yield Score | Casualties |
  |---|---|---|---|
  | 4417 | The Iron Stiletto War | 57 (Standard) | 4,008 direct / 6,008 total |
  | 4420 | The Thermal Vessel War | 72 (Strong) | 5,824 direct / 5,828 total |
  | 2365 | The Decree of Luminescence | 71 (Strong) | 2,310 direct / 3,494 total |
  | 1153 | The Eleven-Fingered Mercy | 54 (Standard) | 1,974 direct / 1,974 total |
  | 3001 | The Uncounted Dinar | 48 (Marginal) | 313 direct / 354 total |
  | 2140 | The Divine Mill | 64 (Standard) | 5,870 direct / 18,420 total |
  | 3312 | The Unclouded | 45 (Marginal) | 10 direct / 193 total |
  | 3887 | The Star Beneath the Mountain | 72 (Strong) | 40,000 direct / 90,000 total |
  | 4442 | The Ghost-Pick | 52 (Standard) | 480 direct / 600 total |
  | 2114 | The Empty Crown | 52 (Standard) | 338 direct / 353 total |

  The home counter now reads **595,457 Casualties, "from 20 cases"** (the ten cases already scored, 468,233 in all, plus 6,008, 5,828, 3,494, 1,974, 354, 18,420, 193, 90,000, 600 and 353, all Totals). Case 0188's 380,000 is now about 64% of it, and 3887's 90,000 another 15%. The layer lines the logs print (e.g. 4417: C 63 · I 81 · D 67 (S4:W2) · M 30, rung 2; 2365: C 59 · I 100 · D 33 (S4:W4) · M 80, rung 6A) are again **not shown**, and were not checked against the formula on the Cultivator page; 2365's "rung 6A" is not a row of the public table. **Titles:** the site still files 4420 as *The Vessel of the Betrayed Host*, 1153 as *The Second Hand*, 2140 as *The Third Grain*, 3312 as *The Debt Is Settled*, 3887 as *The Sin of Small Proof* and 2114 as *A Fraction of an Inch*, while the manuscripts' own titles are now the ones in the table; the author has not asked for a rename, so none was made (4417, 2365, 3001 and 4442 agree). 4417, 4420, 2365, 1153 and 3001 are published, so they are counted while live; 2140, 3312, 3887, 4442 and 2114 are awaiting release (the last four are cover-only entries with no synopsis, roster or records) but are counted, since the counter counts any scored case. The same upload also held manuscripts for 3115, 2231, 1268 and 4181; the author did not ask for those, so they stay unscored.
- **Cases 4555 and 4438 added (2026-11-15; branch `yield-casualties-cases-4555-4438`).** The author sent `Case_4555_The_Vessel_of_Unmediated_Grace_2026-11-15_1716PM_GMT_7.md` (revision 1) and `Case_4438_The_Heavenly_Thunder-Serpent_2026-11-15_1728PM_GMT_7.md` (revision 7), none committed. Each prints a header Yield Score line and a closing Archival Log with Casualties and Yield Score, and the two agree in both. The figures were copied as printed into the two dicts (after `google_books_url`), and nothing else in the script changed:

  | Case | Yield Score | Casualties |
  |---|---|---|
  | 4555 | 78 (Strong) | 3,000 direct / 3,000 total |
  | 4438 | 73 (Strong) | 1,019 direct / 3,019 total |

  The home counter now reads **601,476 Casualties, "from 22 cases"** (595,457 + 3,000 + 3,019, all Totals); Case 0188's 380,000 is about 63% of it. The layer lines the logs print (4555: C 58 · I 100 · D 83 (S5:W2) · M 70, rung 5; 4438: C 58 · I 94 · D 83 (S5:W2) · M 60, rung 4) are again **not shown**; unlike most earlier batches they do reconcile with the formula on the Cultivator page (about 78 and 73), and rungs 4 and 5 are inside the public table. The titles agree with the site's. 4438's header, Revision Log and log all agree on 73; its Revision 7 note says the Casualties total is the stated deaths plus a flagged figure for the unnumbered siege, and Total (3,019) is 2,000 above Direct (1,019); only the two figures were copied. The site's rosters, records and synopses for 4555 and 4438 were **not compared** with these revisions (4555 gained a Cast List of 20 and a Fibonacci clue, 4438 a Cast List of 21 and two describing paragraphs); only the two score fields were touched. Both cases are published, so they are counted while live.

- **Cases 3115, 2231, 1268 and 4181 added (2026-11-16; branch `yield-casualties-cases-3115-2231-1268-4181`); every case is now scored.** The author sent `Case_3115_The_Listening_Water_2026-11-04_1353PM_GMT_7.md`, `Case_2231_The_Stone_of_the_Clean_Hand_2026-11-09_1034AM_GMT_7.md`, `Case_1268_The_Eleventh_Astral_Dream_2026-11-03_1416PM_GMT_7.md` and `Case_4181_The_Sable_Skin_2026-11-14_1333PM_GMT_7.md`, none committed, after asking which cases still had no score. Each prints a header Yield Score line and a closing Archival Log, and the two agree in all four. The figures were copied as printed into the four dicts (before `synopsis_html`), and nothing else in the script changed:

  | Case | Manuscript title | Yield Score | Casualties |
  |---|---|---|---|
  | 3115 | The Listening Water | 54 (Standard) | 1,200 direct / 1,200 total |
  | 2231 | The Stone of the Clean Hand | 68 (Standard) | 4,188 direct / 4,196 total |
  | 1268 | The Eleventh Astral Dream | 57 (Standard) | 1,211 direct / 1,511 total |
  | 4181 | The Sable Skin | 75 (Strong) | 1,400 direct / 38,000 total |

  The home counter now reads **646,383 Casualties, "from 26 cases"** (601,476 + 1,200 + 4,196 + 1,511 + 38,000, all Totals), so the note now covers every case on the site; Case 0188's 380,000 is about 59% of it. The layer lines the logs print (3115: C 51 · I 94 · D 33 (S3:W3) · M 40, rung 3; 2231: C 60 · I 100 · D 25 (S3:W4) · M 75, rung 5; 1268: C 53 · I 94 · D 20 (S3:W5) · M 55, rung 4; 4181: C 76 · I 88 · D 83 (S5:W2) · M 60, rung 4) are again **not shown**; they do reconcile with the formula on the Cultivator page (about 54, 68, 57 and 75), and rungs 3 to 5 are inside the public table. The 1268 log counts 300 grain-shortfall deaths in the total as indirect, and the 4181 log gives its 38,000 as the two claimants' joint reckoning, about 1,400 of them by edge; only the two figures were copied. **Titles:** the site files 1268 as *Independent Observation* while the manuscript's own title is *The Eleventh Astral Dream*; the author has not asked for a rename, so none was made (3115, 2231 and 4181 agree). The site's synopses, rosters and records for the four cases were **not compared** with these revisions. All four are awaiting release but are counted, since the counter counts any scored case.

**Update (2026-11-15, Case 3001: 18 more subjects; home Subjects count 505 -> 523).** The author sent the case's publication pack (`The_Uncounted_Dinar_publication.MD`, not committed; its Part 2 is a 46-entry character list) and 19 character sheets, and asked for the new dossiers to be added and the main counter updated. In `tools/build_site.py` + 36 images (branch `case-3001-more-subjects`):
- **18 new subjects** at the end of Case 3001's `"characters"` list, in story order: `sabir`, `rashid`, `ghanim`, `aminas-uncles`, `the-keeper-of-the-well`, `the-caravans-chief-factor`, `the-market-children`, `the-trader-who-carried-the-news`, `the-rumor-chain-woman`, `the-rumor-chain-cousin`, `the-rumor-chain-trader`, `the-household-whose-grain-burned`, `the-provincial-governor`, `the-garrison-captain`, `the-courier`, `maliks-second-wife`, `maliks-children`, `maliks-grandchildren`. Each has epithets, a teaser and a two-paragraph bio in the case's existing pattern: first what the manuscript gives (taken from Part 2's title / role lines and from the site's own 3001 pages, nothing added), then what the sheet draws, with the age, the visual details and any caption the manuscript lacks marked as the sheet's. The sheets were identified from a contact sheet of their title strips. Images: `images/characters/<slug>.jpg` (980w) and `-thumb.jpg` (320w), progressive JPEG Q85, as for every other sheet; the PNG originals are not kept.
- **Skipped on purpose: the Malik's Cousin sheet.** The site already has `maliks-cousin` with an earlier sheet that draws him differently (wiry, charcoal travel cloak, no spear; the new one is stocky, in a rust headcloth, with a spear and a copper-coin pouch). Neither was touched; which one the page should carry is the author's call.
- **Name caveat.** The chief factor's sheet is captioned "Ahmad al-Sa'id", but the case's character list gives him only a role, so the page is titled *The Caravan's Chief Factor*, names the sheet's caption in the epithets and bio, and calls it the sheet's.
- **Thirteen link edits** in existing 3001 bios (Malik, Amina, Sulayman, Hammad, the Sentry and the Archive Clerk) turn phrases that already named these figures (a trader, the garrison captain, her uncles, a family whose grain burned, ...) into links; no wording changed. Related Subjects on the Qasim and Witnessed Akad pages changed as a result.
- **Counts.** Sitewide **26 cases, 523 subjects (was 505), 227 records**; Case 3001 has 31 own subjects (was 13; six principals, "25 additional subjects documented"); `sitemap.xml` 793 addresses (was 775); `characters/` has 18 more redirect stubs. The counts on `index.html`, `search.html` and `subjects.html` come from `BOOKS`, so nothing was typed. **The Casualties counter is unchanged** (468,190, "from 9 cases"): the pack carries no Yield Score or casualty line for Case 3001, and the figures are copied from the manuscript, never computed.
- **Still without a sheet** (Part 2 entries not on the site): the Banu Harith rider, the guard Malik's cousin bribes, Malik's mother, the retired caravan-master, Salim, the spice-factor, Sulayman's nephews, Sulayman's youngest granddaughter, the trader who stood on the sea shore, the trader's assistant, the village grain-merchant, the village well-keeper, the wine-house boy, the wine-house owner, **Zaid** and Zaid's mother, plus Part 2's second key element, Qasim's sealed account. Ibrahim ibn Nasr is on the site, filed under Case 0202. No placeholder pages were made.

**Update (2026-11-17, Case 3001: 16 more subjects, the character list is now complete; home Subjects count 523 -> 539).** The author sent 16 more character sheets ("add more"). I read the pack's Part 2 this time: the 16 are exactly the entries the update above lists as still without a sheet, so Case 3001 now covers all 46 Part 2 characters (45 of its own, plus Ibrahim ibn Nasr, who stays filed under Case 0202). Branch `case-3001-last-16-subjects`. The first version of this batch was pushed to `case-3001-more-subjects` after PR #29 had already merged, so it was rebuilt on the then-current `main` (other sessions had since merged the Yield Score and Casualties updates); nothing from the old branch was merged.
- **16 new subjects**, appended after `maliks-grandchildren` in story order: `maliks-mother`, `the-traveler-of-aminas-childhood`, `the-traders-assistant`, `the-banu-harith-rider`, `sulaymans-nephews`, `salim`, `zaid`, `zaids-mother`, `the-retired-caravan-master`, `the-spice-factor`, `the-wine-house-boy`, `the-wine-house-owner`, `sulaymans-youngest-granddaughter`, `the-banu-harith-guard`, `the-village-well-keeper`, `the-passing-grain-merchant`. Same pattern as before (manuscript first, then what the sheet draws, with age and visuals marked as the sheet's). 32 images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w, progressive Q85) and 16 redirect stubs. The sheets were matched by a contact sheet of their title strips; the file order matched the attachment order.
- **Not the same people as an earlier pair.** `the-village-well-keeper` and `the-passing-grain-merchant` witness the Nur and Qasim akad; `the-keeper-of-the-well` is the Banu Harith witness at Malik and Amina's wedding. The village well-keeper's page says so.
- **Twenty-two link edits** in existing 3001 bios (Malik, Amina, Sulayman, Nur, Qasim, the Witnessed Akad, Malik's Cousin, the Sentry, the three Rumor-Chain pages, the Dinar and the Household Whose Grain Burned) turn phrases that already named these figures into links to Zaid, the guard, the rider, Salim, the two akad witnesses, the nephews, the granddaughter, the wine-house boy and owner, Malik's mother and the traveler. One edit changes wording: Nur's bio now says the wine-house's own boy finds Zaid (the pack's entry for the boy states it). Related Subjects on several existing pages changed as a result.
- **Wording inferred, not stated by the character entries.** The retired caravan-master, the spice-factor and Zaid are placed in the same river-city wine-house; this follows the pack's image prompt 11, *The Wine-House (Chapter VIIB)*, which puts the thief, the caravan-master and the spice-factor in one room, not the one-line character entries. The trader's assistant is linked to the caravan's chief factor with the line "the character list does not say outright that the two serve the same caravan."
- **Age mismatch flagged on the page.** The manuscript makes the sentry half the rider's age. The new rider sheet draws 25, the earlier sentry sheet draws 15 to 17 (the pack says it set the sentry to 12 against the rider's 25), so the rider's bio notes that the sheets do not agree with the manuscript's arithmetic. Fix whichever sheet the author wants to change.
- **Counts.** Sitewide **26 cases, 539 subjects (was 523), 227 records**; Case 3001 has 47 own subjects ("41 additional subjects documented"); `sitemap.xml` 809 addresses (was 793). The **Casualties counter is untouched by this update**: it reads 646,383 "from 26 cases" on `main`, and Case 3001's own Yield Score 48 (Marginal) and 313 direct / 354 total came in with the ten-case update above, which settles the earlier question about Case 3001's figures. The slug `the-physician` appears twice in `BOOKS`; that was already so before this update.

**Update (2026-11-17, Case 0000B: 18 more subjects; home Subjects count 539 -> 557).** The author sent the *Pax Aldrovana* publication pack (`Pax_Aldrovana_publication.MD`), the manuscript again (`Pax_Aldrovana_2026-11-14_1340PM_GMT_7.md`, revision 2, the one the Yield Score update above already follows) and 18 character sheets, and asked for "new dossier for 0000B". I read that as new subject pages in Case 0000B's roster, the way the Case 3001 batches were done. Neither text file is committed (the repo is public). Branch `case-0000b-new-subjects`. In `tools/build_site.py` + 36 images:
- **18 new subjects** appended after `the-vault-guard`, in manuscript order: `ardenwake-children`, `ardenwake-mothers`, `the-dying-kam`, `branimirs-great-grandmother`, `branimirs-sons`, `adouma`, `aldrovan-princess`, `the-foreign-ambassador`, `the-dowager-queen`, `betrothed-pilgrim-groom`, `betrothed-pilgrim-bride`, `aldrovan-noble`, `the-court-fool`, `corvane-soldiers`, `the-corvane-officer`, `the-corvane-archer`, `aldrovan-defenders`, `junior-corvane-auditor`. Same pattern as before: what the manuscript gives first, then what the sheet draws, with ages and looks marked as the sheet's. Images: `images/characters/<slug>.jpg` (980w) and `-thumb.jpg` (320w), progressive Q85; the PNG originals are not kept. The sheets were matched to slugs from a contact sheet of their title strips (four of the attachments were duplicates of upload copies, so there are 18 unique sheets).
- **Naming calls.** Two sheets are both titled just "Betrothed Pilgrim" (24 and 22 years old); they are two subjects, `-groom` and `-bride`, named as the pack's Part 2 names them. The archer's sheet is titled only "Corvane" (its subtitle says "Corvane archer"), so the page is *The Corvane Archer*. The ambassador is *The Foreign Ambassador* after Part 2's "Ambassador, The Foreign". Slugs were checked against every existing slug; none collide.
- **Culture lines.** The sheets print a culture line. The pages quote only the culture name, and say plainly that the ambassador's (Frankish, Vosmark) and the dowager queen's (Lombard, Cassoria) are the sheet's placeholders, because the manuscript names neither court nor kingdom (the pack says so too).
- **Two link edits** in existing 0000B bios: Yorbulan's "a dying kam" and Branimir's "his great-grandmother" now link to the new pages. Related Subjects on the Branimir, Dorenzo, Anchorite, Vasarion and Yorbulan pages changed as a result.
- **Counts.** Sitewide **26 cases, 557 subjects (was 539), 227 records**; Case 0000B has 37 own subjects (was 19); `sitemap.xml` +18 addresses; `characters/` has 18 more redirect stubs. The Casualties counter is untouched (the 0000B Yield Score 61 and 7,500 / 14,000 were already on `main`).
- **Ages follow the pack (author's call, 2026-11-18: "the site should follow the latest update").** The older 0000B pages disagreed with the pack's Part 2 and the new sheets, and the author said the latest update wins. Nine pages changed, in `tools/build_site.py` (epithet, bio and everything the build derives from them: Related Subjects cards, search index, case page): Vasarion 46 -> 58, Aimeric 38 -> 41, Ganeth 49 -> 55, Kest late 30s -> 40, Massinen 67 to 70 -> 76, Dorenzo 32 -> 46, Branimir mid-30s -> 53, Coren early 50s -> 49, Verrin 42 -> 46. Branimir's bio also lost "prematurely" (his face is now just "deeply lined"). The two caveats written into Branimir's Sons and the Aldrovan Princess are gone, since 20 to 32 now fits a 53-year-old father and her 32 sits fourteen years under Dorenzo's 46 (the manuscript says some fifteen). Berant (51 to 54, pack 52) and Halvard (41 to 44, pack 44) already agree and were left alone. **Only the ages were changed.** The pack's Physical Appearance entries for these nine also redescribe the looks (Aimeric 5 ft 10 in with short dark-brown hair rather than 6'0" dark blond, Dorenzo a pointed beard rather than a mustache, Massinen under an indigo turban, and so on), and the nine older sheet images still print the old ages and looks (Aimeric's reads "38 years old"). The bios still describe what those images draw. For the page and the image to agree, the nine sheets need redrawing from the pack's entries and the bios rewritten from the new sheets. (**Update 2026-11-19:** Verrin's redrawn sheet arrived in batch two and is done; eight remain, see the batch-two entry below.)
- **Still open for the author.** (1) **The archer**: the manuscript says "the men around him", so he is a man; the sheet's figure may read otherwise, so check it matches the intent. (2) **The pack calls the manuscript's own case "Case 000"** in Part 2 and in its Interlude summary; revision 2 of the manuscript reads Case 0000, as the site does. (3) **Title**: the site files 0000B as *Sword of Valeria: The Empty Hand* (the cover's title) while the manuscript is *Pax Aldrovana*; the pack's top title option is *The Empty Hand*. No rename was made. (4) `pages`, `genre` and `synopsis_html` for 0000B are still placeholders: the pack has a description and three genre codes (Fantasy / Epic, Military, Historical) but no page count, and the author asked only for dossiers.
- **Still without a sheet** (Part 2 entries not on the site): Yorbulan's Sons, the Girl Not Quite Three and her Mother, the Grieving Mother, the Thief, the Senior Priest (second century), the Knight of the Eastern Gate, the Soldier of the Ninth Siege, the Scholar of the Vigil, the Old Keeper, the keepers (Earliest-Rotation, Newly Assigned, of the Wedding-Loaf, Who Pressed Gently, Who Found Her, the two Senior Keepers, the Three Who Shared Rations), the Founder of the Vigil, the Junior Observer and the Original Filer, plus Part 2's second key element, the Plinth Hall. (**Update 2026-11-19:** batch two supplied all of these except the Old Keeper, the Senior Keeper (Aveline's Visit) and the Original Filer; the Plinth Hall is now a Gazetteer.) **Xu Lian** is the manuscript's second protagonist and has a page under Case 1153 (`xu-lian`), which the Anchorite's and the archer's bios link; he is not in the 0000B roster because no 0000B sheet of him has come. Wendric, Maren, Cadmon, the Boy and Valeria already have Case 0000 pages. No placeholder pages were made.

**Update (2026-11-18, Case 0233 added, *Only a Little*: new 17-subject case; home counts 27 cases, 574 subjects, 802,743 Casualties).** The author sent the manuscript (`Case_0233_The_Obliging_Sky_2026-11-08_0659AM_GMT_7.md`, revision 6), the publication-prep file (`The_Obliging_Sky_publication.MD`, "for context"), the cover and 17 character sheets, with "add Case 0233 : Only a Little". Branch `case-0233-only-a-little`, as a pull request. None of the text files or the original images are committed (the repo is public). The full write-up and the judgment calls are in the Book block in §6; this is the short version.
- **One `0233` `BOOKS` dict** (coming-soon, cover `images/covers/0233.jpg`, `catalyst` The Thirteen-Arrow Bow, `envoy` Observer 506, 17 `characters`, no scenes at that point) and a `PRINCIPALS` row (ketevan, observer-506, mzia, zurab, guaram, lomi). `pages`, `genre` and `synopsis_html` are still `EDITOR_*` placeholders. **Yield Score 73 (Strong)** and **Casualties 7,360 direct / 156,360 total** were copied as printed from the manuscript's header and closing Archival Log, never computed.
- **Lore prose:** one sentence each added to the Cultivator page (the fletcher), the Catalyst page (the bow) and the Threefold Crown page (Samaghvto, its three temples and the Concordat of the Quiver, with links to Mzia and Ketevan). The Cultivator and Catalyst rosters list 0233 automatically, and its page shows the automatic Related Cases cards (same Mythic catalyst class, shared Threefold Crown).
- **Counts.** Sitewide **27 cases, 574 subjects (was 557), 227 records**; the **Casualties counter reads 802,743 "from 27 cases"** (646,383 plus 156,360); `sitemap.xml` 845 addresses (was 827); `characters/` has 17 more redirect stubs. Built on top of the Case 0000B update above (PR #36). Footer-stamp-only pages were not committed.

**Update (2026-11-19, Case 0000B batch two: 18 more subjects, a redrawn Verrin and the Plinth Hall gazetteer; home Subjects count 574 -> 592).** The author sent 20 more sheets ("Batch two, continue"), built on `main` after PR #36 (the first 0000B batch) and PR #37 (Case 0233) merged. The manuscript (revision 2) and pack from the first batch were reused; neither is committed. Branch `case-0000b-batch-two`, as a pull request. In `tools/build_site.py` + images:
- **18 new subjects** appended after `junior-corvane-auditor`, in manuscript order: `yorbulans-sons`, `the-senior-priest`, `the-knight-of-the-eastern-gate`, `the-girl-not-quite-three`, `the-girls-mother`, `the-thief`, `the-grieving-mother`, `the-soldier-of-the-ninth-siege`, `the-scholar-of-the-vigil`, `the-three-keepers`, `keeper-who-pressed-gently`, `keeper-earliest-rotation`, `keeper-of-the-wedding-loaf`, `newly-assigned-keeper`, `senior-keeper-after-the-rout`, `the-founder-of-the-vigil`, `keeper-who-found-her`, `junior-observer-0000b`. Same pattern as the first batch: what the manuscript gives, then what the sheet draws, ages and looks marked as the sheet's, culture line quoted only where a sheet prints one. The Senior Priest is named "(Second Century)" after the pack; the rest use the sheet titles. `junior-observer-0000b` is suffixed because Observer slugs recur across cases (compare `corse-0000b`). Images are `images/characters/<slug>.jpg` (980w) and `-thumb.jpg` (320w), progressive Q85; the PNG originals are not kept. The sheets were matched to slugs from a contact sheet of title strips.
- **Pull-quotes** only where a sheet voices one: the Earliest-Rotation Keeper ("The morning humming, again.") and the Founder ("To witness is to keep the world honest."). Yorbulan's Sons and the Keeper Who Pressed Gently also print a quoted line, but it is a one-line summary of the manuscript, not a spoken line, so no pull-quote.
- **Verrin redrawn.** The 20th sheet is a new Hask Verrin at 46, the pack's age, so `images/characters/verrin.jpg` and `-thumb.jpg` were replaced and his entry rewritten. The old entry had no manuscript content and a 5'11" look; the new one gives what the manuscript says (the tenth of the eleven, hired with Rovain's coin, the only one who never technically lays siege, the false retreat, the plan to return alone by night) and what the new sheet draws (stocky, 5'9", broken nose, cropped tawny hair, hoop earring, left little-finger tip missing, faded river-blue and iron-grey company colours). Eight of the nine older sheets still print the old ages and looks: Vasarion, Aimeric, Ganeth, Kest, Massinen, Dorenzo, Branimir, Coren.
- *(Superseded 2026-11-23, see the Update after the 3312 one below: the author said the Plinth Hall is a Case 0000B subject, and it was moved. This bullet is the history.)* **The Plinth Hall** (the pack's "second most important element") is a place sheet, not a character, so it was filed as a **Gazetteer** (`archive/plinth-hall-of-ardenwake.html`, with a `lore/` redirect stub; image `images/maps/plinth-hall-of-ardenwake.jpg` 1024w and `-thumb.jpg` 450w) and not as a subject or record. Twelve places, each drawn from the manuscript and saying so where it is silent: the Plinth, Nave, Spire, Gate Inscription, Pilgrim Steps, Pilgrim's Entrance, Empty Hand, Final Appeal, Anchorite's Cell, North Face, After the Eleventh Siege, and the Southern Transept (named in the manuscript, not drawn). Its `appears_html` links only Case 0000B, so only that case page shows the Gazetteer card. One small code change: `gazetteer_body` now reads optional `about_heading` and `caption` from `map` (see the Gazetteers section).
- **One link edit** in an existing bio: Yorbulan's now ends "His sons afterward insist that one more week would have been enough," linking `yorbulans-sons`. Related Subjects changed on the Aimeric and Dying Kam pages as a result.
- **Counts.** Sitewide **27 cases, 592 subjects (was 574), 227 records**; Case 0000B has 55 own subjects (was 37) plus the gazetteer; `sitemap.xml` 864 addresses (was 845); `characters/` has 18 more redirect stubs. The Casualties counter is untouched. Every local link on the 47 new and changed pages resolves (2,539 checked).
- **Sheets that disagree with the manuscript** (the bios describe each as drawn, and the author should check): (1) the Keeper Who Found Her is "he" in the manuscript but drawn as an old woman, and the sheet's captions say "she"; (2) the Junior Observer is "she" in the manuscript but the figure reads as a young man; (3) the Newly Assigned Keeper's panel "Apologizing to the anchorite" draws a hooded, white-bearded man where the Anchorite is a woman of about thirty; (4) the Keeper of the Wedding-Loaf's last panel draws the Anchorite out in the open at a festival, where the manuscript has her enclosed; (5) the Thief's panels are captioned "On the Keep's Wall" and "In the Keep", where the manuscript's setting is the cathedral. The Junior Observer and Founder pages also say the appearance is the sheet's own.
- **Still without a sheet** (Part 2 entries not on the site): the Old Keeper, the Senior Keeper (Aveline's Visit) and the Original Filer. Xu Lian still has no 0000B sheet. No placeholder pages were made.

**Update (2026-11-19, Case 0233 batches two and three: 27 more subjects; home Subjects count 592 -> 619).** The author sent 27 more Case 0233 sheets in two lots ("this is batch 2 for 0233 / add to repo", 20 sheets; "this is final bacth, continue", 7 sheets). Branch `case-0233-batch-2`, as a pull request, built on `main` after PR #38. The manuscript and publication file from the first lot were reused; neither is committed. In `tools/build_site.py` + images:
- **27 new subjects** appended after `mesvana-mill-shrine-keeper` in this order: `gurgen`, `otar-0233`, `sandro-0233`, `archil`, `tamaz`, `revaz`, `shalva`, `bidzina`, `giorgi`, `nestan`, `tsitela`, `yellow-dog-of-tsitelas-line`, `davit`, `medea`, `potboy-of-the-fourth-cup`, `steward-of-ormeli`, `ketevans-ledger`, `archivist-of-ormeli`, `eliso`, `vache`, `shio`, `mirdat`, `palace-cook`, `corps-clerk`, `the-thirteen-arrow-bow`, `vintner-of-mesvana`, `mesvanas-hound`. `sandro` and `otar` were taken by other cases (subject slugs are one global namespace), so those two carry `-0233`. 54 images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w) and 27 redirect stubs in `characters/`.
- **The Bow has a page.** `catalyst` now points at `subjects/the-thirteen-arrow-bow.html` and `characters/the-thirteen-arrow-bow-thumb.jpg`, as the Dragon's Tear does. The Bow's entry has no `quote` and two story paragraphs, like other Catalyst pages. `images/covers/0233-bow-thumb.jpg` is now unused; it was left in place.
- **Sheet-only characters.** `vintner-of-mesvana` and `mesvanas-hound` have no figure in the manuscript (greps for sheepdog, hound and a straggler climbing to ask the Little Asker find nothing). Their bios say so in the first sentence, give only the manuscript's own hooks (the Elara host's survivors going home by the mule roads, Mesvana of the river-mills, the mill-shrine and the fog arrow, the clay bowl and the king's dog), and label every sheet detail. Their pull-quotes are manuscript lines about Mesvana, not about them.
- **Bio rules, as before.** Plot from the manuscript only; the last paragraph says what is the manuscript's and what is the sheet's. Pull-quotes are verbatim contiguous manuscript text (a speech split by a tag is written as two quoted halves with the tag kept). Where a sheet prints a line the manuscript does not have, the page says so (Otar, the Potboy, Vache, the Bow). Where the sheet condenses a manuscript sentence (Shalva, Giorgi, Bidzina, Tamaz, Tsitela, Revaz) the page says "condenses" or "paraphrase" rather than "follows". Ethnicity labels printed on sheets are not carried over. Every quoted or italicised phrase was run against the manuscript by script; a few were spliced across narration and were fixed. A separate reader then checked every bio's story claims against the manuscript and found 13 slips (Bidzina's "that night", Eliso's "centuries later" and the Wine Gate stall, the Palace Cook's "third month", the Receiver's-log / Envoy's-note labels, the Steward's "that same week", the Mirdat blanket habit, the spoon's timing, Otar's court, Archil's burning hours, the Vintner's "same dry sky"); all were checked and fixed. **One older error was corrected:** the Queen Tinatin's epithet said she dies in the first week of Averin "of the thirteenth year"; Averin opens the year (the Uncounted Day falls between Mavren and Averin) and her death follows the autumn of year 13, so it is the fourteenth (the manuscript's "eighteen since his mother's death" at the end of year 32 agrees).
- **Older bios relinked.** The nine "has no sheet in this case and so no page here" sentences in Ketevan, Mzia, Zurab, Lomi, Orvan, Levan of Kharzeni, Bakar, Gela and the Nakuri woman were removed or reworded, and the plain-text names (Davit, Gurgen, Nestan, Mirdat, Shio, Shalva, Archil, Tamaz, the potboy, Medea, Giorgi) became links. The Threefold Crown lore sentence links Gurgen and Otar (`otar-0233`). The Mesvana's Hound bio links Tsitela and the Yellow Dog.
- **Counts.** Sitewide **27 cases, 619 subjects (was 592), 227 records**; Case 0233 now has 44 own subjects ("38 additional subjects documented" under the six principals); `sitemap.xml` 891 addresses (was 864); `characters/` has 27 more redirect stubs. Casualties counter untouched. Every local link resolves (35,103 checked); the 27 new pages and the case page were opened in Chromium at desktop and phone width (no broken images, no overflow). `the-physician` appears twice in `build_site.py` already on `main`; it is not from this change.
- **Sheets that differ from the manuscript, or print lines it lacks** (each said on its page): Shio's scene is captioned "Killed by the first stones" where the manuscript has the second stone strike him; Vache's printed line ("The Mother's Afternoon shall cleanse us all...") and the Potboy's ("Ha! Medea does not laugh at?") and Otar's printed line are not in the manuscript; the Bow's "Thirteen for the world. One for the Receiver." is not either (the manuscript's quiver holds thirteen in all); the Vintner's rope is still on his shoulder where the manuscript has the survivors throwing theirs down; Mirdat's "At the Fall of the Fourth Crown" scene is the sheet's own; the Steward of Ormeli is drawn as one man of 50 where the manuscript says only "her steward" across forty years.
- **Still open for the author:** the Case 0233 `PRINCIPALS` row (first six) may want Mirdat or Nestan now; the Vintner and Hound are sheet-only; `pages`, `genre` and `synopsis_html` remain placeholders.

**Update (2026-11-20, Case 0233 records: 14 paintings; home Records count 227 -> 241).** The author sent 14 painted scene images with "this is the records, continue". Same branch and pull request as the previous update (`case-0233-batch-2`, PR #39). The images arrived unnamed and unordered, so **the slugs, titles, order and captions are mine, not the author's**; each painting was matched to its scene by reading it against the manuscript.
- **14 scene dicts** in Case 0233's `"scenes"` (the last key of the entry), in manuscript order: `a-fletcher-who-asked-only-for-bread` (ch. 1), `a-rain-for-tsitela` (2), `asked-a-little-given-a-little` (2, the night's ledger entry), `the-unclaimed-cup` (6), `the-smallest-ladle` (7), `the-mercy-vote` (8), `the-king-on-the-wall` (11), `picked-by-the-sky` (11), `the-best-sleep-of-his-life` (12), `otias-bread` (13), `three-arrows-not-asked` (14), `counting-them-in` (15), `the-loveliest-sky-in-orvaneti` (17), `a-plain-arrow-at-noon` (18). Each has a `title` (so the two- or three-sentence caption prints as a paragraph on its record page, as in Case 1268), an `alt` that describes the painting only, and a `caption_html` that follows the manuscript (dates, numbers and quoted phrases are the manuscript's). Images are `images/scenes/<slug>.jpg` (1000 px long edge) and `-grid.jpg` (450 px), made from PNGs of 1024-1672 px; the originals are not committed. Scene slugs share one global namespace: checked, no duplicates.
- **Subjects** come from the links in each caption, except `asked-a-little-given-a-little`, which has an explicit list (Ketevan, her ledger, Nestan, Tsitela, the Bow) because the painting shows the girl and the dog in the doorway, which the text does not place. `picked-by-the-sky` and `the-loveliest-sky-in-orvaneti` have no subject (a crowd and a street; nobody named).
- **Where a painting differs from the manuscript, the caption follows the manuscript** and the difference appears only in the `alt`: the fletcher carries a round sack, not a long bundle; the Fourth Cup's serving woman is an adult (Medea is fifteen in that chapter) and a young man carries a tray (the manuscript's potboy is only said to laugh); the forge arrows have feather fletching (the manuscript's vanes are "not feathers"); at the Mercy Vote the mastiff stands beside the king (the text puts the dog at his heels an hour before the shot); on the wall a mailed man stands behind the king and the host marches close behind the herald (the text has Guaram beside the king after the shot and the herald climbing alone); in `counting-them-in` a broad-shouldered figure in a fur cap carries two small children (the text has Nestan carrying the infants; the caption does not name the figure); the sleeping-sentry painting adds a man falling from the ledge (the 210 lost).
- **Counts.** Sitewide 27 cases, 619 subjects, **241 records (was 227)**; Case 0233 has 14 records; `sitemap.xml` 905 addresses (was 891). The home Records counter, the Records page and the search page counts changed; `records/<slug>.html` pages are generated, with no stubs. Checked after the rebuild: 35,769 local links, none broken; all 14 records are in the sitemap and the search index; the case page's Records carousel shows 14 images; the case page and six record pages were opened in Chromium at desktop and phone width with no broken images and no horizontal overflow.
- **Still open for the author:** confirm or rename the 14 records and their order; say whether any record should carry more subjects (Lomi at the Mercy Vote, Guaram on the wall, Nestan in `counting-them-in` were left unattached); plus the previous update's list.

**Update (2026-11-21, Case 3312: 19 subjects; home Subjects count 619 -> 638).** The author sent 19 character sheets and the publication package `The_Unclouded_publication.MD` (not committed; the repo is public) with "read repo, add this dossier of 3312". Branch `case-3312-dossiers`, as a pull request, built on `main` after PR #39. Case 3312 was a cover-only stub; it now has a roster, like 0000B did. In `tools/build_site.py` + images:
- **19 subjects** in the 3312 dict's `"characters"`, in this order: `moritane`, `norimasa`, `ennen`, `sadatomo`, `observer-3312`, `genzos-eldest-son`, `head-gardener-of-kagetani`, `the-drummer-boy-of-takashiro`, `the-man-who-laid-the-first-notched-stick`, `older-brother-of-the-boy-at-the-field-shrine`, `junior-brother-of-jakuen-ji`, `steward-who-announces-the-extension`, `man-from-a-neighboring-village`, `sachis-brother`, `the-magistrate-sent-by-the-overlord`, `overlord-three-provinces-off`, `minister-of-the-left-3312`, `minister-of-the-right-3312`, `boy-sovereign-of-himuro-3312`. 38 images (`images/characters/<slug>.jpg` 980w progressive and `-thumb.jpg` 320w, made from the sheets) and 19 redirect stubs in `characters/`. The sheets arrived as unnamed images; each was matched to its character by the name printed on it, and the match was checked on a contact sheet.
- **`PRINCIPALS["3312"]`** is new: Moritane, Norimasa, Ennen, Sadatomo, the Observer and Genzo's eldest son. That is my choice, not the author's; when Isamu, Chiyo, Kiyo or Tadaie arrive it will want revising. The case page now shows "Principal Subjects" and "Additional Case Records".
- **Bio rules, as in 0000B and 0233.** The story part is from the package's character bible and Part 5 synopsis only (the full manuscript was not sent); the last paragraph says what is the sheet's (ages, looks, panel names, scene captions, printed lines). Every quoted or italicised phrase presented as the book's or the pack's was run against the package by script. Pull-quotes: Moritane's and Ennen's are the package's own narration (Moritane's about the yes to the eastward terraces, Ennen's about Jakuen-ji's mercy), and each bio says whose line it is. Ages are the pack's except the drummer's 16, which is the manuscript's.
- **The Himuro court is kept separate from Case 2231.** The Minister of the Left, the Minister of the Right and the Boy-Sovereign each have a `-3312` slug and a closing note pointing at `arikuni`, `sukenori` and `boy-sovereign-of-himuro` (2231's), saying the site keeps them apart because the 3312 sheets give different ages (62 / 58 / 12 against 66 / about 62 / 14) and the pack does not say they are the same people. They are not folded together and no `ALSO_IN` row was added.
- **Sheet-only details, labelled on their pages:** "Himuro no Miya" (the Boy-Sovereign sheet's title; the manuscript gives no name) and "The garden remembers." (printed under the Head Gardener; the manuscript does not give it to him).
- **Where the sheet and the manuscript part:** the Notched-Stick man's last scene is captioned "He laid the notched stick among the others", with the pile already built, where the manuscript has him start it (said on his page). The Drummer sheet's trait list has one garbled label (not carried over). The Observer sheet's blanket scene shows a sleeper of unclear age; the page says the sheet does not say who. The Observer is called "it" by the Interludes and "the old monk" in Interlude I; the page follows both. The pack gives the Observer no terrarium number or archetype, so the page has none. Sachi's gender is the pack's choice (the manuscript never gives it), which the brother's page says.
- **Counts.** Sitewide **27 cases, 638 subjects (was 619), 241 records**; Case 3312 has 19 own subjects; `sitemap.xml` +19 addresses; the home Subjects counter, the search page count and the Subjects page changed. Casualties and Yield for 3312 were already set (45 Marginal; 10 direct / 193 total) and are untouched. Every local link on the 42 changed pages resolves (2,374 checked); all 19 pages are in the sitemap and the search index; the case page and sample subject pages were opened in Chromium. Footer-stamp-only pages were not committed.
- **Still open for the author:** (a) are the 3312 Ministers and Boy-Sovereign the same people as 2231's Arikuni, Sukenori and Boy-Sovereign? (b) the site's title ("The Debt Is Settled") and hook ("Eleven. Collateral. Recalculated. Unfalling. Cold.") differ from the manuscript's ("The Unclouded") and the package's cover words (`doubt. debt. blossom. eleven. ash.`); (c) 13 characters still have no sheet (listed in §7), and the package's Part 7 (cartographer's gazetteer and map brief) was not attached; (d) which steward the Junior Brother fetches is not settled by the text, so he is not linked to either steward page; (e) `pages`, `genre` and `synopsis_html` for 3312 remain placeholders, and there are no scenes, records, catalyst or envoy record.

**Update (2026-11-21, Case 0000B's last subject and fifteen gazetteers; home Subjects count 638 -> 639).** The author sent 16 images with "the last dossier 0000B / gazetter of 0113 0157 0188 0233 0277 1153 1268 2114 2140 3001 3115 3312 3887 4099 4438": the last 0000B character sheet and fifteen maps. Branch `case-0000b-last-and-gazetteers`, as a pull request, built on `main` after PR #40 (3ea30be). The 0000B manuscript and pack are the ones from the earlier batches (not committed; the repo is public). In `tools/build_site.py` + images, data only, no code change:
- **`senior-keeper-avelines-visit`** (new subject, "The Senior Keeper (Aveline's Visit)", 55 by his sheet) is inserted before `keeper-who-found-her` in 0000B's `"characters"`. The manuscript gives the visit and his one private-journal line; the sheet gives the age and looks, and says it draws a different man from the 58-year-old of the Senior Keeper (After the Rout) sheet. `senior-keeper-after-the-rout` gets one reciprocal sentence ("does not say whether he is the senior keeper who writes a line about Empress Aveline's visit"). 2 images and 1 redirect stub. 0000B's page: "additional subjects" 49 -> 50.
- **15 gazetteers** appended to `LORE` after `sable-skin` (they were first appended after `plinth-hall-of-ardenwake`, which has since become a subject), in the author's order: `danjeri` (0113), `golden-catacomb` (0157), `amritavana` (0188), `obliging-sky` (0233), `uncounted-variable` (0277), `eleven-fingered-mercy` (1153), `aldemark` (1268), `evaren` (2114), `divine-mill` (2140), `uncounted-dinar` (3001), `qinghe` (3115), `unclouded` (3312), `star-beneath-the-mountain` (3887), `ledger-of-a-single-sweetness` (4099), `yan-empire` (4438). Same format as the earlier ones (`map` with `file` and `alt`, `definition_html`, `places`, `appears_html` linking `../cases/<slug>.html`). Images: `images/maps/<slug>.jpg` (1024w, progressive Q85) and `-thumb.jpg` (450w), made from the author's images (nothing was cropped). 15 `lore/` redirect stubs and 15 `archive/` pages. The maps arrived as unnamed images; each was matched to its case by reading the title and labels on it, and then to the author's list order.
- **How a place note is written.** Every label the map prints gets a note drawn from the case's files (subject bios and the case page), with links to `../subjects/<slug>.html` and a check by script that each linked subject belongs to the gazetteer's case; a place the files do not describe says "Marked on the map; no case file describes it yet." (or "no case file names it" where nothing in the files uses the name). Each page also lists what the map draws without a label, and says where the files use a word the map does not (for 3312: the pavilion, the field shrine, the market town; for 0233: the files' *Nakuri* against the map's *Nakuru*). **2114 (Evaren) and 3887 (Star Beneath the Mountain) have no subjects on the site yet, so those two gazetteers are place lists and say so**; revise them when those cases get subjects. 3312 was a place list too until PR #40 landed, and was rewritten from its 19 subjects (it still names Isamu, Genzo, Chiyo, Kiyo, Sachi and Tadaie without links, since their sheets are not in yet).
- **Cross-case echoes, said in the text and not asserted.** The Yan Empire map prints "Shonavati River" and "Govinda's Barley Field", which are Case 0188's river and its farmer Govinda; both the Amritavana and the Yan Empire gazetteers point at each other and say only that the names match. The Yan Empire gazetteer therefore links the 0188 subject `govinda` although its own `appears_html` names Case 4438 (a deliberate exception to the ownership check).
- **Map against files, as the pages state it.** Obliging Sky: the map prints *Nakuru*, the files write *Nakuri*, and *Ormeli* is printed twice (once small above its tower, once larger beneath). Yan Empire: the map puts "the salt marshes" in the north-east, the files put Du Heng's Southern Salt Marshes to the south. Qinghe: Shuang is a bridge on the map and a ford in the files. Aldemark: the ten villages are listed in the files' order, not the map's. Golden Catacomb: the files put the entrance above Har-Peleg and the map draws it across the river to the south (not commented in the text; look at it before reusing).
- **Titles.** Six maps carry the manuscript's own title, which the site does not show: 0157 *The Golden Catacomb* (site *The Stolen Prince War*), 0233 *The Obliging Sky* (*Only a Little*), 1153 *The Eleven-Fingered Mercy* (*The Second Hand*), 2140 *The Divine Mill* (*The Third Grain*), 3312 *The Unclouded* (*The Debt Is Settled*) and 3887 *The Star Beneath the Mountain* (*The Sin of Small Proof*). The pages say which title is which and do not rename any case.
- **Counts.** Sitewide **27 cases, 639 subjects (was 638), 241 records, 20 gazetteers**; `sitemap.xml` 940 addresses (was 924; +15 gazetteers, +1 subject); the home Subjects counter, the search index and the Subjects page changed. Every local link on the site resolves (39,005 checked); the new pages were opened in Chromium at 1280 and 390 px wide with no broken images and no horizontal overflow (the only console errors are external requests blocked by the sandbox's network).
- **Still open for the author:** (a) the Golden Catacomb entrance position above; (b) the Yan Empire / 0188 echo: intended or coincidence? (c) gazetteers for 2114 and 3887 are place lists until those cases have subjects; (d) 0000B: still no image for the Old Keeper, the Original Filer or Xu Lian, and eight of the nine older sheets (Vasarion, Aimeric, Ganeth, Kest, Massinen, Dorenzo, Branimir, Coren) still print the old ages and looks; (e) the earlier 0000B items (the archer's sex, "Case 000" in the pack, placeholder pages/genre/synopsis) and stale PR #31 still stand.

**Update (2026-11-22, Case 3312: the other 13 characters, the Grey Stone and the Garden; home Subjects count 639 -> 654).** The author sent 15 more sheets with "additional dossier for 3312": the 13 characters still missing, the Grey Stone ("A Catalyst") and the Garden of Kagetani. The package `The_Unclouded_publication.MD` was reused (not committed; the repo is public). Branch `case-3312-dossiers-2`, built on `main` after PR #41.
- **15 subjects appended** to the 3312 dict's `"characters"`, after `boy-sovereign-of-himuro-3312`: `isamu`, `chiyo-3312`, `kiyo`, `genzo-3312`, `tadaie`, `sachi`, `the-boy-at-the-field-shrine`, `the-sake-house-keeper`, `carter-from-the-far-valley`, `moritanes-grandmother`, `moritanes-father`, `moritanes-nearest-cousin`, `steward-who-closes-the-accounts`, `the-grey-stone`, `the-garden-of-kagetani`. The case now has 34 subjects, all 32 catalogued characters plus the two story elements. `chiyo` is Case 4099's wet-nurse and `genzo` is Case 0202's steward (not 2231's), so the 3312 slugs carry the suffix and each page has a closing note linking the other. Bios follow the same shape as the first 19: the character bible first, then what the sheet draws, with the sheet's own lines, ages and captions labelled as such. Prompt numbers, part titles and quoted phrases were checked against the package.
- **The Grey Stone is the case's Catalyst.** The 3312 dict has a `"catalyst"` record (`meta`: "High-Concept, Cultural and Social", from the manuscript's closing log). The Lore Catalyst page lists it, and the automatic Related Cases on 3001 and 3115 now point at 3312 ("same catalyst class"). There is **no `envoy` record**: the Observer's sheet gives no terrarium number, and the pack has no class label for the Observer, so none was invented.
- **`PRINCIPALS["3312"]`** is now `moritane`, `norimasa`, `ennen`, `isamu`, `the-grey-stone`, `observer-3312`. Again my choice, not the author's. The home wall for 3312 follows list order, so it still shows the first six of the original 19.
- **Existing pages touched.** Plain-text names in the first 19 bios were turned into links (22 edits, each asserted to occur once). `steward-who-announces-the-extension` no longer says the other steward is "a figure not yet drawn". The Gazetteer of the Unclouded (PR #41) said Isamu, Genzo, Chiyo, Kiyo, Sachi and Tadaie had no sheets and named them without links; its intro and the Kagetani, Plum Terrace and Jakuen-ji notes now link them, the stone and the garden.
- **Counts.** Sitewide **27 cases, 654 subjects (was 639), 241 records, 20 gazetteers**; Case 3312 has 34 own subjects; `sitemap.xml` 955 addresses (was 940); `characters/` has 15 more redirect stubs; the home Subjects counter, the search index and the Subjects page changed. 3312's Yield and Casualties are untouched.
- **Still open for the author:** (a) the Grey Stone sheet's gift scene and its three small scenes (Moritane's Resolve, Ennen's Decision, Isamu's March) do not match the characters' own sheets, and its page says so; (b) the Garden sheet's subtitle reads "ca. 20th year of Moritane's reign" against the manuscript's twenty-second year, and the page does not reconcile them; (c) Sachi holds a sheet of paper in both cart scenes although the manuscript has her read from memory; (d) which steward the junior brother fetches is still unsettled, and the Steward Who Closes the Accounts "takes Kiyo as well" while Kiyo's entry says she was taken with Chiyo; (e) Moritane's Grandmother is drawn beside the boy where the caption says unsupervised, and Moritane's Father's sheet draws the handover where the manuscript has only his portrait; (f) should the Observer get an envoy record; (g) the earlier open items on 3312 (the Himuro court against 2231's, the site's title and hook, placeholder `pages`/`genre`/`synopsis_html`, the package's Part 7 text) still stand.

**Update (2026-11-23, Gazetteers get their own page; the Plinth Hall becomes a Case 0000B subject; home Subjects count 654 -> 655).** The author said the gazetteer list "is long now, and it will becoming too long if every manuscript contribute its gazetter, figure out a way", and that the Plinth Hall of Ardenwake "is not a gazetter, its a subject for 0000B". No new material; existing content moved. Branch `gazetteers-index-plinth-subject`, as a pull request, built on `main` after PR #42 (Case 3312's dossiers); `main` had not moved when this was finished.
- **`gazetteers.html` (new).** `gazetteers()` returns every `LORE` entry that has a `map`; `gazetteers_page_body()` renders them through `filter_page_body` (now with optional `cap`, `empty` and `lede` arguments, defaults unchanged for Subjects and Records) as `recs--maps` rows: thumbnail, name, case tags, teaser. Same search box, case chips, `?case=` link and "show more" as Subjects and Records, cap 24. Nav highlights Archive. CSS: `.recs--maps` and `.rec-note`, in the Gazetteers section of `css/style.css`.
- **The Archive and the home Archive list no longer name every gazetteer.** `lore_index_body` skips the `Gazetteers` group and ends with one line linking `gazetteers.html` ("19 maps"); the home list shows the glossary entries plus "Gazetteers (N maps)". N is `len(gazetteers())`, so **adding a gazetteer changes only its own page, `gazetteers.html`, the search index, the sitemap and the prose counts**, however many there are.
- **A gazetteer page's back-link** is now "← Gazetteers" (to `gazetteers.html`), and its breadcrumb gains a Gazetteers level. Addresses are unchanged (`archive/<slug>.html`).
- **The Plinth Hall is a subject.** The dict moved out of `LORE` into Case 0000B's `"characters"` after `junior-observer-0000b` (so last in the cast; its 12 notes are a `<dl class="places">` in `bio_html`, the 'filed as a gazetteer' paragraph rewritten). Image `images/characters/plinth-hall-of-ardenwake.jpg` (980w) and `-thumb.jpg` (320w), cut from the old map image; `images/maps/plinth-hall-of-ardenwake*.jpg` were removed. `RETIRED_ARCHIVE` makes `archive/` and `lore/plinth-hall-of-ardenwake.html` redirect stubs to `subjects/plinth-hall-of-ardenwake.html` (a `LORE` slug there is asserted against). Case 0000B has no Gazetteer card now (51 additional subjects).
- **Related Subjects side effect.** `related_subjects` (own links, then characters that link back, cap 6) now lists the Plinth Hall on the 8 bios its notes link to (Adouma, the Ardenwake Children, Berant, the Keeper Who Pressed Gently, the Newly Assigned Keeper, the Grieving Mother, the Soldier of the Ninth Siege, the Thief), second or so in the list, pushing out the sixth entry: Aimeric on four, Ganeth on four. That is the existing rule, not a special case; say if a place should be kept out of it.
- **Counts.** Sitewide **27 cases, 655 subjects (was 654), 241 records, 19 gazetteers (was 20)**; `sitemap.xml` 956 addresses (was 955: +`gazetteers.html`, +the subject, -the `archive/` page). 38 pages really changed; the other 923 differed only by the footer stamp and cache-busters and were reverted. Every local link on the changed pages resolves (3,019 checked); `gazetteers.html` and the Plinth Hall page were opened in Chromium at 1280 and 390 px wide: no broken images, no horizontal overflow, no script errors; search 'yan' gave 2, chip 2365 gave 1, `?case=4181` gave 1.
- **Still open for the author:** the Plinth Hall is last in Case 0000B's cast; say if it should sit elsewhere (the case's roster row is untouched).

**Update (2026-11-25, Case 4417: 19 more subjects; home Subjects count 655 -> 674).** The author sent 19 character sheets and the publication package `The_Iron_Stiletto_War_publication.MD` (not committed; the repo is public) with "added dossier for 4417". Branch `case-4417-dossier`, as a pull request, built on `main` after PR #43; `main` had not moved when this was finished. In `tools/build_site.py` + images, data only, no code change:
- **19 subjects** appended to the 4417 dict's `"characters"` after `aurelia`, in the package's alphabetical order: `aldric`, `the-captain-who-held-the-fire`, `the-clerk`, `corvins-cousin`, `costa`, `the-crowned-cousin`, `the-dismissed-cobbler`, `the-envoy-4417`, `the-gate-guard`, `the-jailer`, `the-junior-cleric`, `the-kitchen-girl`, `the-millers-wife`, `perrin`, `the-plaster-dust-captain`, `the-quarryman`, `the-quartermaster`, `rathmore`, `the-second-scalded-soldier`. 38 images (`images/characters/<slug>.jpg` 980w progressive and `-thumb.jpg` 320w) and 19 redirect stubs in `characters/`. The sheets arrived as unnamed images; each was matched to its character by the name printed on it and the match was checked on a contact sheet. `the-envoy-4417` carries the suffix on purpose: he is a prince's envoy, not a Cultivator Envoy (that is Vane), and his epithets say so.
- **Bio shape**, as for 3312: the package's role notes and chapter references first, then what the sheet draws. The package's own appearance notes say the source gives no physical description for most of them ("details invented for consistency"; Perrin, the Quarryman and Costa are partly sourced), so ages and looks are labelled as the sheet's. Cross-links between the new pages are only ones the package states (Chapter Ten's doorway, Interlude I, Chapter Four-C, Chapter Five). Only the Captain has a `quote`.
- **Relinks in existing bios**, each asserted to match exactly once: Corvin (cobbler, clerk, cousin), Vane (miller's wife, quarryman), Ambrose (the burning, the clerk, the junior cleric), Osric (gate guard), Aldous (Rathmore, quartermaster) and Aurelia (a second paragraph: kitchen girl, Aldric, envoy, jailer, crowned cousin). Iset's "a cobbler" is deliberately not linked: the package does not say her network's cobbler is the Dismissed Cobbler. `related_subjects` then re-picked the Related lists on Beatrice, Iset and Wren.
- **The Gazetteer of the Iron Stiletto War** notes for the Stonewic Hills, Ironhold, Solis and the eastern marches now link the new subjects. The Stonewic note says the case file puts the hills on the same ridge as Ironhold; the map prints them in the south.
- **`PRINCIPALS["4417"]`** is unchanged, so the case page's top row and the home wall are as before; the 19 are with the other 8 under Additional Case Records (27).
- **Counts.** Sitewide **27 cases, 674 subjects (was 655), 241 records, 19 gazetteers**; Case 4417 has 32 own subjects; `sitemap.xml` 975 addresses (was 956); the home Subjects counter, the search index, the Subjects page and the search page changed. 4417's Yield and Casualties are untouched.
- **Still open for the author:** (a) sheet-versus-text mismatches, flagged on the pages: the Envoy's scene draws Aurelia with long white hair (the package: chestnut crown-braid); the Kitchen Girl lifts a chest lid (the text: reported untouched); the Quarryman's listener is short brown-haired (it is Vane); the Clerk's scene draws Ambrose in a mitre and dark vestments (the package: pale-grey cassock); the Captain's sheet has no iron cap and a burning street; Costa's doorway panel draws the soldiers in plate. (b) Stonewic Hills: same ridge as Ironhold per the package's culture map, south per the map. (c) the existing Aldous (56) and Wren ("three monarchs") bios disagree with the package (58; two monarchs and buried one), untouched. (d) Wren's "eleven years" is ambiguous in the package. (e) 12 of the package's characters have no sheet yet (§7). (f) who is the tall robed figure in the Junior Cleric's scene?

**Update (2026-11-27, Case 0333 added, *The Choir Beyond the Last Lamp*: new case with 42 subjects and 15 records; home counts 28 cases, 716 subjects, 256 records, 910,943 Casualties).** The author sent the manuscript (`Case_0333_The_Choir_Beyond_the_Last_Lamp_2026-11-19_0444AM_GMT_7.md`, revision 15), the publication-prep file (`The_Choir_Beyond_the_Last_Lamp_publication.MD`), the cover and then three lots of sheets (17, 20 and 5 character sheets) and 15 painted scenes, with "add case 0333 / manuscript, cover, publication and the first batch of the dossier", "batch 2 continue", "batch 3, and 15 records". The two text files are context only and are **not committed** (the repo is public), nor are the original images. Branch `case-0333-choir-beyond-the-last-lamp`, as a pull request, rebuilt on `main` after PR #44 (Case 4417) because main moved while the work was in progress. In `tools/build_site.py` + images:
- **One `0333` `BOOKS` dict**, appended after `0233` (coming-soon, cover `images/covers/0333.jpg`, tagline "lamps. moths. ledgers. echoes. unaccounted." used as the `hook`, `catalyst` **The Responsorial Bloom**, `envoy` **Ubaldo**, the sexton, who is the Custodian, unnumbered), 42 `characters` and 15 `scenes`, plus a `PRINCIPALS["0333"]` row (agata-bellarmina, nicolo-bellarmina, gaudenzio-ferrante, ilario-sartor, ubaldo, the-responsorial-bloom: a first pass; change it if the author wants others). **Yield Score 68 (Standard)** and **Casualties 46,300 direct / 108,200 total** are copied as printed from the manuscript's header and closing Archival Log, never computed. `pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders; the publication file has a description and genre lines, which nobody asked for.
- **42 subjects**: the six principals first, then roughly story order (Stoppino, Anselmo, Ottone, the Lit Ring, Bortolo Zanni, the three flame-keepers Gasparo, Toma and Lucietta, Bruna, Bianca, Alvise, Hega, the High Pontiff, Domenica, Giustina, Ansaldo, Corbelli, Zanetto, Piero, Pazienza, Piovesan, Zorzi, Tita, Almerico, Vico, Serafina, Marin Fasan, Pierina, Soldo, Sabino, Tone, Berto, Fosco, Cesco, Menego, Tonin). 84 images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w) and 42 redirect stubs in `characters/`. `piero-0333` carries the suffix because `piero` is Case 2365's. The Lit Ring (`the-lit-ring`) is a Sacred Doctrine / object sheet, the only subject with no pull-quote. Ubaldo's age is not in the manuscript (55 on his sheet).
- **Bio shape**, as in 0233: the manuscript's story first, with verbatim `<em>` phrases (each italic or quoted phrase and every `quote` was checked against the manuscript by script; the sheet-panel names in the last paragraph are not in the manuscript and were compared with the sheet transcriptions by eye), then a last paragraph saying what the sheet adds and where it differs. The sheets' ethnicity labels are not carried over. Higaide and the Hermit have no sheet in this case, so they are plain text, never links.
- **15 records**, in manuscript order, titles and captions Claude's: `ten-slow-breaths` (Ch. Four B), `the-column-on-the-right` (Ch. One), `halos-on-the-water` (Ch. Two), `wayfarers` (Ch. Three), `the-last-eleven-lamps` (Ch. Four), `thirty-one-seconds` (Ch. Five), `a-bowl-on-the-sill` (Ch. Five B), `for-whoever-is-passing` (Ch. Ten C), `four-hundred-barrels` (Ch. Eleven), `wet-string` (Ch. Twelve), `a-very-fine-thing-to-see` (Ch. Thirteen), `lit-from-a-hundred-kitchens` and `six-hundred-and-forty-one` (Ch. Thirteen B), `the-flower-lets-go` (Ch. Fourteen D) and `a-cup-at-the-bend` (Ch. Sixteen B). The paintings arrived unnamed and unordered, so each was placed by matching its content to a manuscript moment; `alt` text describes only the painting. Images are `images/scenes/<slug>.jpg` (1000 px long edge) and `-grid.jpg` (450 px).
- **Lore prose**: one sentence each on the Cultivator page (the sexton), the Catalyst page (the Bloom) and the Decree of Luminescence page (the Order's Lit Ring rule in the Ducate of Aquilucia, linking Agata). The Cultivator and Catalyst rosters list 0333 automatically; the case page shows the automatic Related Cases cards (shared Decree of Luminescence with Case 2365).
- **Counts.** Sitewide **28 cases (was 27), 716 subjects (was 674), 256 records (was 241), 910,943 Casualties (was 802,743)**; Case 0333 has 42 own subjects and 15 records; `sitemap.xml` 1,033 addresses (was 975: the case page, 42 subjects and 15 records). 12 pages really changed besides the new ones (the home, Cases, Records and Subjects pages, the search page and index, the sitemap, `cases/2365.html`, the Cultivator, Catalyst and Decree archive pages); footer-stamp-only pages were not committed.
- **Still open for the author:** (a) **painting versus manuscript**, each said in the page's text or noted here: the Responsorial Bloom's scene (`the-flower-lets-go`) puts Higaide on a ridge and the Listeners as hatted men with lanterns where the manuscript has him at the fence 140 paces off; the release lasts the better part of a minute in Chapter Fourteen D but about forty seconds in Interlude III, and the caption follows 14D; `four-hundred-barrels` draws a grey-haired man in a surplice playing a pipe where the manuscript has Gaudenzio play the whistle only once, in the lamp-store; `six-hundred-and-forty-one` draws Corbelli young and at dusk where the manuscript has him about fifty, in the morning; `a-very-fine-thing-to-see` has a winged-lion banner the manuscript does not mention, and only the youngest Tribune stands at Domenica's elbow in the text; `wayfarers` has a quay where the manuscript has forty-one hulls on a gravel shelf; `for-whoever-is-passing` is a composite of the nightly rite in Chapter Ten C and the first evening on bare ground (15 Jorren, Chapter Nine B); the runner in `the-last-eleven-lamps` is taken as Ilario (it could be Nico on the first stretch), so Nico is not linked; the woman in `wet-string` is taken as Agata and the kneeling man as Cesco; the one-eared dog in two scenes is probably Soldo but is not linked. (b) **Sheet slips**: the Lit Ring sheet has an inset captioned "The Far Lamp (Lamp Forty-One)" whose plate reads 106; the Lit Ring bio says so. Each other bio flags its own sheet-versus-manuscript differences (ages, titles, scenes the manuscript lacks). (c) **No page**: Higaide (his page is `higaide` in Case 2231, linked from 4181 and 0202; here he is plain text and is not in `ALSO_IN` or `PRINCIPALS["0333"]`), the Hermit, the Hierarchs and the Pontiff's secretary, and the other unsheeted names in the manuscript. Say if Higaide should be linked and added to `ALSO_IN`, the way he is in 4181 and 0202. (d) The manuscript's cast list prints "Nico Bellarmina"; the page is named from his sheet, "Nicol&ograve; Bellarmina", and the bio says the manuscript's name for him is Nico. (e) The manuscript's title is the site's; the cover's five words were used as the `hook`. (f) `pages`, `genre` and `synopsis_html`.

**Update (2026-11-29, Case 4417: the last 12 sheets, including the Catalyst and the Great Concord; home Subjects count 716 -> 728).** The author sent 12 character sheets with "Add this character dossier to 4417": Aldous's Guard, Corvin's Steward, the Laundry Spy, Nella, the Priest Who Resigned, Sera, the Third Rider, the Vanguard Captain, Vell, the Wool Merchant, and two sheets that are not people: **The Chrome Stiletto Heels** (the Catalyst) and **The Great Concord** (the second key element). The package `The_Iron_Stiletto_War_publication.MD` was reused (not committed; the repo is public), nor are the original images. Branch `case-4417-dossier-2`, built on `main` after PR #45 (Case 0333). In `tools/build_site.py` + images, data only, no code change:
- **12 new subjects** appended to Case 4417's `characters` after `the-second-scalded-soldier`: `aldouss-guard`, `corvins-steward`, `the-laundry-spy`, `nella`, `the-priest-who-resigned`, `sera`, `the-third-rider`, `the-vanguard-captain`, `vell`, `the-wool-merchant`, `the-chrome-heels`, `the-great-concord`. Possessives drop the apostrophe ("aldouss-guard"). 24 images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w, a straight proportional resize of the whole sheet) and 12 redirect stubs in `characters/`. Only the heels have a `quote` ("A rhythm too clean for leather, too bright for wood.").
- **The Chrome Heels are now a subject, following Case 3312's Grey Stone and Garden of Kagetani.** The Catalyst dict's `page`/`img` point at `subjects/the-chrome-heels.html` and `characters/the-chrome-heels-thumb.jpg` (they were the case page and the scene image). The Book 4 note below that said the heels had no page is superseded. The record `the-chrome-heels` (the dais painting) stays, and its caption now links the subject. The Great Concord is a subject in the same way (an event/object sheet, no quote).
- **`PRINCIPALS["4417"]` now ends with `the-chrome-heels`** (aurelia, beatrice, vane, corvin, wren, the-chrome-heels), as 3312 and 0333 list their Catalyst. **That is a judgment call by Claude**; delete the last item to go back to five.
- **Bio shape**, as for the 19: paragraph one is the package's facts with chapter references and cross-links (only ones the package states), paragraph two is what the bible says against what the sheet makes of it, with the differences flagged on the page.
- **Relinks in existing bios**, each asserted to match once: Isolde (Vell), Aldous (the Vanguard Captain, his guard, Chapter Eleven), Corvin (the laundry spy; the steward finds him next morning, Chapter Twelve), Aurelia (the heels, the Concord, Nella, the third rider and Vell), Beatrice (the heels, the Concord), Vane (the heels), Ambrose (the priest who resigned, Sera), the Gate Guard (the wool merchant); the gazetteer notes for the Great Hall (the guard), House Vell (Vell, the third rider), the Eastern Marches (the steward) and Ironhold (the Vanguard Captain, the wool merchant, Sera). Isolde's source line holds a literal `\u2014`, so a patch has to build that pattern with a backslash, not an em dash.
- **Counts.** Sitewide **28 cases, 728 subjects (was 716), 256 records, 910,943 Casualties**; Case 4417 has **44 own subjects**; `sitemap.xml` 1,045 addresses (was 1,033). 28 tracked pages really changed besides the 24 new ones (the home, Subjects, Records and search pages, the search index, the sitemap, `cases/4417.html`, the Catalyst and Iron Stiletto War archive pages, and the relinked subjects); the 1,008 footer-stamp-only pages were reverted, not committed. 41,415 local links resolve and there are no duplicate subject slugs. The heels, Nella, the case page and the Catalyst page were opened in Chromium at 1280 px with no missing images.
- **Still open for the author:** (a) the package calls the heels' note six words long, but the line it quotes, and the card on the sheet, run to ten; the page says so. (b) Older text on this site (Vane's page, the Catalyst entry) has the heels vanish when the study closes; the package has them remain with Aurelia and her jailer leaves them on her (Chapter Thirteen-B). The new page follows the package and flags it; the older pages are untouched. (c) Sheet-versus-bible differences are flagged on each page (Nella's scene draws the heel as a dark matte shoe; the sheets give ages and looks the package does not). (d) **Colm and Halric still have no sheet** and no page; Vell's bio says the package reads the "cousin" whose delays Vell countermands (Chapter Ten-C) as Halric but flags it as unresolved, and Halric has no page. (e) The existing Aldous (56) bio still disagrees with the package (58), untouched.

**Update (2026-12-01, Case 4420: 18 new subjects and a redrawn Soren; home Subjects count 728 -> 746).** The author sent 19 character sheets with "add this character dossier to 4420" and the manuscript `THE_THERMAL_VESSEL_WAR_2026-11-14_1938PM_GMT_7.md` (not committed; the repo is public), nor are the original images. Branch `case-4420-dossier`, built on `main` after PR #46. In `tools/build_site.py` + images, data only, no code change:
- **18 new subjects** appended to Case 4420's `characters` after `soren`, in story order: `the-thermal-vessel` (the Catalyst), `the-cook-of-house-skarth`, `the-young-conscript`, `vanes-physician`, `corvuss-servant`, `the-chancellor-to-the-king`, `halden`, `the-varga-elder`, `the-tolvin-elder`, `the-surviving-guard`, `osvard`, `vanes-steward`, `the-kettish-elder`, `maross-courier`, `maross-wife`, `thornfields-lord`, `aefre`, `the-herald-4420` (`the-herald` is Case 3115's). 36 images (980w and 320w, a straight resize of the whole sheet, quality 85 progressive like the others) and 18 redirect stubs. Quotes only for the vessel and Osvard, from their sheets. The Kettish elder's sheet line ("as Aldous kept his word") reads against the manuscript, where Aldous strangled the envoy, so it is quoted and flagged in the bio, not used as his `quote`.
- **Soren was redrawn**: the 19th sheet replaces `soren.jpg`/`soren-thumb.jpg` in the case's watercolour style. Following the author's "the latest update wins" rule (Case 0000B), his epithets now follow the new sheet (42, Ostavian city-guild culture) instead of "38 years old · of Byzantium", and his bio gains a manuscript paragraph (his past, the coins at the burned steading, Chapter 13) and a sheet paragraph that names the old sheet. His quote is kept. Undo by restoring the two images and the epithets from git.
- **The Catalyst now points at a subject page** (`subjects/the-thermal-vessel.html`, `characters/the-thermal-vessel-thumb.jpg`), as for 4417's heels and 3312's Grey Stone, and its card name is now **The Thermal Vessel** (was "The Steel Flask", a name written during the merge), matching the manuscript's header and the sheet. The Book 5 note below is superseded on that point. **`PRINCIPALS["4420"]`** is new: the seven existing subjects plus `the-thermal-vessel` (a judgment call; delete the last item to undo).
- **Relinks**, each asserted to match once: Kaelen (the conscript, the flask), Yvaine (the surviving guard; Osvard's objection at Cindale), Maros (Vane's physician, his wife, the courier), Vane (his steward's intercepted letter, the vessel, the herald at the pike), Corvus (his servant), Observer 814 (the flask), Soren (the vessel); records `soren-with-the-flask` and `the-herald-and-the-coin`; gazetteer notes for Kettish, House Varga, House Tolvin, Cindale, Thornfield, the western march and the lowlands (all from the manuscript).
- **Counts.** Sitewide **28 cases, 746 subjects (was 728), 256 records, 910,943 Casualties**; Case 4420 has **25 own subjects**; `sitemap.xml` 1,063 addresses (was 1,045). 19 tracked pages really changed besides the new ones (the home, Subjects, Records, Principals and search pages, the search index, the sitemap, `cases/4420.html`, the Catalyst and gazetteer archive pages, two records and seven subjects); the 1,029 footer-stamp-only pages were reverted, not committed. 4,875 local links on the 53 changed and new pages resolve, and there are no duplicate subject slugs. The case page, the vessel, Osvard, Soren, the herald and the gazetteer were opened in Chromium at 1280 and 390 px: no broken images, no horizontal overflow.
- **Still open for the author:** (a) **Soren**: confirm the new sheet should replace the old one and that "of Byzantium" can go, since he is a recurring principal. (b) **Sheet versus manuscript**, each flagged on its page: Osvard's last scene burns Cindale, which the manuscript spares; Maros's wife reads his last letter, which was burned before it left camp; the Tolvin elder's handshake is with a crowned man outdoors, not the Varga elder in House Skarth's hall; the Varga scene says "ending the feud" where the manuscript only sets it aside; the cook's scene fills a clear jar held by a boy, and the manuscript itself has Giles fill the flask in Chapter 1 but "the cook" in Chapter 6; Vane's physician examines a young man's foot; the herald's tabard has a griffin where the coin record's cuff has a crown and eagle; the chancellor "seals" the account the clerks sealed under the King's signet. (c) The Kettish elder's Aldous (a southern lord four generations back) is not linked to Case 4417's Duke Aldous; nothing says they are one man. (d) No pages yet for Giles, King Baldemar, Maros's son, or Maros's own physician.

**Update (2026-12-01, Case 4467 added, *The Mouthless Knight*: new case with 35 subjects; home counts 29 cases, 781 subjects, 256 records, 912,742 Casualties).** The author sent the manuscript (`Case_4467_The_Breath_of_the_Grove_2026-11-04_1847PM_GMT_7.md`, revision 6), the publication-prep file (`The_Breath_of_the_Grove_publication.MD`, built from revision 4), the cover (`4467cover.jpg`, titled "The Mouthless Knight", tagline "OATH. SMOKE. MASK. COUNT. RAIN.") and then two lots of character sheets (16 and 20, 36 in all, 35 used), with "read repo / add new case 4467" and "Batch 2 Continue". The two text files are context only and are **not committed** (the repo is public), nor are the original images. Branch `case-4467-the-mouthless-knight`, as a pull request, built on `main` after PR #47 (Case 4420). In `tools/build_site.py` + images:
- **One `4467` `BOOKS` dict**, appended at the end of `BOOKS` (coming-soon, cover `images/covers/4467.jpg` 900x1350 and share image `images/share/cover-4467.jpg` 1200x1200, the cover's tagline "Oath. Smoke. Mask. Count. Rain." used as the `hook`). The `catalyst` is **The Refusal** (Mundane Class; the full-face respiratory mask, which the manuscript's header says the Dainavan priesthood calls "the Refusal"). It has no sheet, so its `page` is `cases/4467.html` and its thumbnail `images/covers/4467-mask-thumb.jpg` is a 320x480 crop of the cover's knight. The `envoy` is **Observer 526**, Custodian of Terrarium 4467, the Pilgrim Guide (`subjects/observer-526.html`, who is a numbered Observer, not unnumbered like 0333's sexton). 35 `characters`, `scenes: []`, plus a `PRINCIPALS["4467"]` row (skirmantas, gedimas, daumantas, laimute, king-tautvilas, vilija: **a first pass by Claude; change it if the author wants others**). Egle has no sheet, so no subject page and no principal card. **Yield Score 64 (Standard)** and **Casualties 812 direct / 1,799 total** are copied as printed from the manuscript's header and closing Archival Log, never computed (checked against both places). `pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.
- **35 subjects**: the six principals first (Skirmantas, Gedimas, Daumantas, Laimute, King Tautvilas, Vilija), then roughly story order: Observer 526, the Fourth King, the Lintel of the Oath-Hall, Pelenas, Egle and Vaidas's Mother, Mantas, Rasa, the Horn-Blowing Boy, the Marshal's Daughter, Ruta, the Charcoal-Burners, the Bucket-Man, the One-Eyed Tavern-Keeper, the King's Daughter, the Reeve, the Cooper of Smilgai, the Young Mother, Mantas's Mother, Kestas, the Roll-Clerk, the Northern Reeve, the Novice, Gudas, the Marshal's Clerk, the Quartermaster, the Quartermaster's Boy, the Drover, the Keeper of the Gate at Ardenwake and the Gatewarden's Daughter. 70 images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w) and 35 redirect stubs in `characters/`. `the-quartermaster-4467` carries the suffix because `the-quartermaster` already belongs to another case (subject slugs are one global namespace).
- **Not used: the Revision-4 sheet "The Woman Who Nursed Egle"** (source file `f520fcf9-image.png`). The manuscript is Revision 6, and from Revision 5 on she is an unnamed hermit, not a nurse, so the sheet describes a person the story no longer has. The hermit, Egle, Vaidas, Zigmas, Granny Ona and Tomas have no sheet in this pack, so they are plain text in the bios, never links.
- **Bio shape**, as in 0333 and 0233: the manuscript's story first, with verbatim `<em>` phrases (each italic or quoted phrase and every `quote` was checked against the manuscript by script; five slips were caught and fixed that way), then a last paragraph saying what the sheet adds (age, build, costume, panel names, scenes) and where it differs from the manuscript. The sheets' ethnicity labels are not carried over. Pull-quotes are verbatim, contiguous manuscript text. Where a sheet and the latest manuscript disagree, the page follows the manuscript.
- **Lore prose**: one sentence each on the Cultivator page (the pilgrim guide), the Catalyst page (the mask), the Faith of Ardwen page (the Vigil's seat at Ardenwake, the keeper at the gate and the gatewarden's daughter) and the Threefold Crown page (the Hall of Three Seats and the Rite of the Open Mouth, linking Gedimas, Daumantas and Laimute). The Cultivator and Catalyst rosters list 4467 automatically. The automatic Related Cases cards on cases 1268, 4099, 4417, 4420 and 4438 now include 4467 (shared Threefold Crown / Faith of Ardwen), each **displacing one older card** because the panel holds six; that is the generator's rule, not a hand edit.
- **Counts.** Sitewide **29 cases (was 28), 781 subjects (was 746), 256 records, 912,742 Casualties (was 910,943)**; Case 4467 has 35 own subjects and no records; `sitemap.xml` 1,099 addresses (was 1,063: the case page and 35 subjects). 15 tracked pages really changed besides the new ones (the home, Cases and Subjects pages, the search page and index, the sitemap, `cases/{1268,4099,4417,4420,4438}.html` and the Cultivator, Catalyst, Faith of Ardwen and Threefold Crown archive pages); 1,051 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (43,532 local links checked, 0 broken) and a duplicate-slug check are clean; the case page, the Subjects page, Observer 526, the Reeve and the Gatewarden's Daughter were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling.
- **Still open for the author:** (a) **Title.** The cover says *The Mouthless Knight*; the manuscript and the publication file say *The Breath of the Grove*. The site uses the cover's title and the cover's five words as the `hook`. Say if the manuscript title should win. (b) **Revisions.** The publication file is Revision 4 and the manuscript Revision 6; nothing was taken from the publication file (its description and genre lines were not asked for), so `pages`, `genre` and `synopsis_html` are still placeholders. (c) **No sheet / no page:** Egle, Vaidas, Zigmas, Granny Ona, Tomas and the hermit; and the Revision-4 "Woman Who Nursed Egle" sheet is left out. Say if any should get a page. (d) **Sheet versus manuscript**, each said on the page: the King's Daughter's sheet gives her the lark, which is the king's; Ruta's sheet has the bucket, which is Vaidas's; the Quartermaster's horn is drawn at carrying size, not nine feet; the Horn-Blowing Boy's mask has eye openings; the Novice is drawn as a boy of 17, but the manuscript gives no sex or age; the Keeper's sheet draws Egle with long auburn hair; Kestas is drawn walking, but he was carried; the Young Mother's sheet draws her "found dead" with her children; Mantas's Mother's scene has a man at her bedside; the Reeve's sheet has a spired church where Smilgai has a wooden shrine; the Northern Reeve's sheet has a snowy village and a paraphrased quote; the Charcoal-Burners' sheet gives "about a dozen" men aged 22-55; the One-Eyed Tavern-Keeper's sheet gives 56 where the manuscript says "unrevealed"; Gudas's sheet has a scar and a tally-stick; the Roll-Clerk's sheet has token No. 14; the Gatewarden's Daughter's age of 17 is a sum on the sheet. (e) **Manuscript wrinkles**, flagged on the pages and not fixed: Ruta is "the one exception" in Chapter 7 but "this one in particular" in Chapter 14; Mantas's mother is "in the next house" in Chapter 10 but "four doors down the green" in Chapter 3; Kestas's sentence "of four words" is five as printed ("Each parish its own breath"); the Northern Reeve's "said again, in the same words" is followed by a longer speech; Egle's cord is called her mother's. (f) **Identities the manuscript does not settle**, noted on the pages: the Roll-Clerk versus the Marshal's Clerk; the Quartermaster's Boy versus the horn quartermaster; the Novice versus the novice who wipes the Veil window. (g) The `PRINCIPALS` row (above).

**Update (2026-12-02, Case 4467 records: 15 painted scenes added; home Records counter 256 -> 271).** The author sent 15 painted scenes as unnamed, unordered PNGs with "add the records". The originals are **not committed** (the repo is public). Branch `case-4467-records`, as a pull request, built on `main` after PR #48 (Case 4467). In `tools/build_site.py` + images:
- **15 `scenes`** in the `4467` dict (it had `scenes: []`), in manuscript order, titles and captions Claude's: `for-the-dust-of-the-road` (Ch. 2), `every-one-of-them-had` (Ch. 3), `a-fishs-face` (Ch. 3), `the-horn-of-the-wood` (Ch. 4), `identical-oak-chairs` (Ch. 6), `nine-hundred-pitchers` (Ch. 8), `the-same-air-twice` (Ch. 9), `let-no-hearth-be-left-unkept` (Ch. 10), `absent` (Ch. 11), `a-mouthful-of-brown-fire` (Ch. 12), `fifty-five-small-tight-knots` (Ch. 13), `it-had-not-marked` (Ch. 15), `the-smoke-was-smoke` (Ch. 16), `he-counted-them` (Ch. 17) and `the-loaf-through-the-slot` (Epilogue iv). The paintings carry no names, so each was placed by matching what it shows (props, people, setting) to a manuscript moment and checking the character sheets. `alt` text describes only the painting; each caption follows the manuscript, and its italic phrases are verbatim (checked by script). Titles and alts use plain apostrophes, captions use entities, as in the other cases. Images are `images/scenes/<slug>.jpg` (800x1000, 1000 px long edge) and `-grid.jpg` (360x450, 450 px), progressive JPEG; the record pages are generated, with no stubs.
- **`subjects` per record** (the people the painting shows who have a sheet): `for-the-dust-of-the-road` (Observer 526, Pelenas), `a-fishs-face` (Pelenas), `the-horn-of-the-wood` (the Horn-Blowing Boy), `identical-oak-chairs` (Gedimas, Daumantas, Laimute), `nine-hundred-pitchers` (Vilija, King Tautvilas, the King's Daughter), `the-same-air-twice` (the One-Eyed Tavern-Keeper, the Bucket-Man), `let-no-hearth-be-left-unkept` (the Reeve), `absent` (Skirmantas), `a-mouthful-of-brown-fire` and `fifty-five-small-tight-knots` (Pelenas), `it-had-not-marked` (Daumantas, Gedimas, Skirmantas), `the-smoke-was-smoke` (Laimute), `he-counted-them` (King Tautvilas, Pelenas) and `the-loaf-through-the-slot` (the Keeper of the Gate at Ardenwake, the Gatewarden's Daughter). `every-one-of-them-had` has none, since nobody in it has a sheet. Egle, Vaidas, Zigmas and the rest have no page, so they stay plain text. Subject pages list a record when the caption links them, so **16 subject pages gain a "Related Records" block** (Observer 526, Pelenas, Rasa, the Horn-Blowing Boy, Gedimas, Daumantas, Laimute, Vilija, King Tautvilas, the King's Daughter, the Bucket-Man, the One-Eyed Tavern-Keeper, the Reeve, Skirmantas, the Keeper of the Gate at Ardenwake and the Gatewarden's Daughter). Rasa is linked in the caption of `a-fishs-face` only (she speaks the line; she is not in the painting), and Gedimas in the caption of `the-horn-of-the-wood` only.
- **Counts.** Sitewide **29 cases, 781 subjects, 271 records (was 256), 912,742 Casualties** (only the records count moved); Case 4467 has 35 own subjects and 15 records; `sitemap.xml` 1,114 addresses (was 1,099: the 15 records). 23 tracked files really changed: `tools/build_site.py`, `cases/4467.html` (the gallery), the home, Records and search pages, the search index, the sitemap and the 16 subject pages; the 1,080 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (44,185 local links checked, 0 broken) and a duplicate-slug check (271 record pages, no duplicates) are clean; 22 of the changed and new pages were opened in Chromium at 1280 and 390 px with every image forced to load (427 images, none broken, no sideways scrolling).
- **Still open for the author:** (a) **Titles, order and captions** are Claude's, since the paintings arrived unnamed and unordered; retitle or reorder as wanted. (b) **Painting versus manuscript.** The captions follow the manuscript and the `alt` text the painting, so these differences are said here and not on the pages: `for-the-dust-of-the-road` covers the pilgrim guide's face with a smooth grey mask, where the manuscript gives his face as "neither old nor young"; `every-one-of-them-had` hangs about nine bells on the birch where the text has seven, and the swinging girl looks older than six; `the-horn-of-the-wood` draws the blower as a young man of about 20 with brown curls, where his sheet is a 15-year-old with fair hair, and the horn is carrying size, not nine feet; `the-same-air-twice` has the bucket-man hold a cup and the tavern-keeper stand in the doorway with folded arms, where the text has her refill his cup; `absent` carves the numerals I to XI on the lintel, where the manuscript has eleven words; `a-mouthful-of-brown-fire` has Vaidas wear the mask himself while carrying a child on his back, where the text puts the mask on the person carried, and the village behind him burns with a church tower, where Smilgai is smoke-filled and has a wooden shrine; `fifty-five-small-tight-knots` rests the hound's head on Vaidas's shoulder, where the text has it move its chin from Egle's foot to his; `it-had-not-marked` shows the prisoner seated with no visible chains, where the text has him in chains with a stool; `the-smoke-was-smoke` seats Laimute on a stone slab with the mask on, where the manuscript has her stand; `he-counted-them` carves the crown sign on the oak's trunk, where the text puts it on a branch on the east side. (c) **Identifications inferred from the paintings** (the subject links may be soft): in `it-had-not-marked` the grey-cloaked bearded man is taken as Skirmantas (listed as a subject but not linked in the caption), the white-robed reader as Gedimas and the red-robed man with the lamp as Daumantas; the dark-cloaked reader in `let-no-hearth-be-left-unkept` is taken as the Reeve, not Gedimas (whose sheet has pale robes); the hound is taken as Pelenas in five scenes. (d) `pages`, `genre` and `synopsis_html` are still placeholders, as before.

**Update (2026-12-03, Case 4467: the remaining 13 character sheets, and the 15 records linked to them; home Subjects count 781 -> 794).** The author sent 13 more sheets with "add the rest of the dossier to 4467" and the manuscript `Case_4467_The_Breath_of_the_Grove_2026-12-01_1154AM_GMT_7.md` (**Revision 7**, not committed, nor are the original images; the repo is public). Branch `case-4467-dossier-2`, as a pull request, built on `main` after PR #49 (the 15 records). Revision 7's header still prints **Yield Score 64 (Standard)** and **Casualties 812 direct / 1,799 total**, so the data values did not change; only the comment above them now says revision 7. In `tools/build_site.py` + images:
- **13 new subjects** appended to Case 4467's `characters` after `the-gatewardens-daughter`, in this order: `vaidas`, `egle`, `the-refusal` (the Catalyst), `the-eleven-pilgrims`, `the-young-lieutenant`, `the-third-king`, `zigmas`, `granny-ona`, `tomas`, `the-reeves-youngest-son`, `the-woman-whose-husband-died`, `the-reeves-wife`, `the-kings-rider`. 26 new images (`images/characters/<slug>.jpg` 980w and `-thumb.jpg` 320w) and 13 redirect stubs in `characters/`. Case 4467 now has **48 own subjects**. Only **the hermit** is still plain text (no sheet).
- **The Catalyst now points at a subject page**, as for 3312's Grey Stone, 4417's heels and 4420's vessel: its `page`/`img` are `subjects/the-refusal.html` and `characters/the-refusal-thumb.jpg`. `images/covers/4467-mask-thumb.jpg` is now **unused** (left in place; delete it if the author wants).
- **`PRINCIPALS["4467"]` is now 9 entries**: `vaidas`, `egle` (added at the front, as the knight and the woman the story turns on), the original six, then `the-refusal` last (as 3312, 4417 and 0333 list their Catalyst). **That is a judgment call by Claude**; the other cases show 6 to 8, so trim it if the author wants fewer.
- **Bio shape**, as for the first 35: the manuscript's story first, with verbatim `<em>` phrases (every italic or quoted phrase and every `quote` was checked against the manuscript by script; what did not match are the sheets' own panel and scene names, which the last paragraph labels as the sheet's), then a last paragraph saying what the manuscript gives against what the sheet adds, with differences flagged. The page follows the manuscript where they disagree. The sheets' labels for the people are not carried over. Egle's pull-quote joins two sentences either side of "she said" in Chapter 10.
- **Relinks in existing bios**, each asserted to match once, at the first plain-text mention: Skirmantas, Pelenas, Mantas, Ruta, the Charcoal-Burners, the Roll-Clerk, the Lintel, Observer 526 (Vaidas); Skirmantas, Pelenas, Egle and Vaidas's Mother, Mantas, Rasa, the Reeve, the Young Mother, Mantas's Mother, the Drover, the Keeper of the Gate and the Gatewarden's Daughter (Egle); Skirmantas, Daumantas, Laimute, Pelenas, the Quartermaster's Boy and Observer 526 (the Refusal, the mask, the linen-wrapped thing); Mantas (Tomas and the Reeve's youngest son); the Charcoal-Burners and the Bucket-Man (Zigmas); Observer 526 (the eleven pilgrims); Kestas (the king's rider); Pelenas and Rasa (the Reeve's wife); the Reeve (his wife and youngest son). The "Related subjects" lists on those pages and on a few others (Gudas, King Tautvilas, the Cooper, the Fourth King, the Horn-Blowing Boy, the King's Daughter, the Marshal's Clerk, the Marshal's Daughter, the Northern Reeve, the Novice, the One-Eyed Tavern-Keeper, Vilija) change because the generator derives them from the cross-links.
- **The 15 records were already on `main`** (PR #49, the 2026-12-02 update above). The author sent the same 15 paintings again on 2026-12-04, with the publication file (`The_Breath_of_the_Grove_publication.MD`, still built from Revision 4; its Part 3 holds the 15 prompts the paintings came from) and "add the scene too"; the images match the ones #49 added pixel for pixel, so none were added twice. What changed is that Vaidas, Egle, Zigmas, the Refusal and the Eleven Pilgrims now have pages, so ten records got first-mention links into them (at plain text only, never inside `<em>` or a quotation) and their `subjects` lists (the people or object the painting shows) grew: `for-the-dust-of-the-road` (links Vaidas and the eleven pilgrims; subjects +Vaidas, +the Eleven Pilgrims), `every-one-of-them-had` (links Egle and Vaidas, who are not in the painting), `a-fishs-face` (links Vaidas, Egle, the mask; subjects +Egle, +Vaidas, +the Refusal), `the-same-air-twice` (Zigmas), `a-mouthful-of-brown-fire` (Vaidas, the mask; subjects +Vaidas, +the Refusal), `fifty-five-small-tight-knots` (Egle, Vaidas; subjects +both), `it-had-not-marked` (Vaidas, the mask; subjects +Vaidas, +the Refusal), `the-smoke-was-smoke` (the Refusal), `he-counted-them` (Vaidas) and `the-loaf-through-the-slot` (links Egle, who is in the cell and not drawn). `absent` is unchanged (Vaidas is only in the quoted roll-call). The subject pages' "Related Records" blocks come from the caption links, not from `subjects` (the generator matches on the link), so Vaidas, Egle, Zigmas, the Refusal and the Eleven Pilgrims now show their records.
- **Counts.** Sitewide **29 cases, 794 subjects (was 781), 271 records, 912,742 Casualties (unchanged)**; Case 4467 has **48 own subjects** (its page says "39 additional subjects documented" under the 9 principals); `sitemap.xml` 1,127 addresses (was 1,114). 52 tracked pages and files really changed besides the 26 new pages and the three source files (the home, Subjects, Records and search pages, the search index, the sitemap, the Catalyst archive page, `cases/4467.html`, 10 record pages and 34 subject pages); the footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (44,890 local links checked, 0 broken) and a duplicate-slug check are clean; the case page, the Records page, Vaidas, Egle, Zigmas, the Refusal, the Eleven Pilgrims and two record pages were opened in Chromium at 1280 and 390 px with no missing images or sideways scrolling.
- **Still open for the author:** (a) **Revision 7 against the pages.** Revision 7 adds the Chapter 15 four-night tests of the mask (green lime, a chest of smouldering bark, a port-scribe who reads six tongues); the Refusal's page carries them, but **Daumantas's page (written from Revision 6) does not** and was left unchanged. The other earlier pages were not re-read against Revision 7 either. (b) **The hermit** has no sheet and no page. (c) **Sheet versus manuscript**, each said on the page: Vaidas's scene shows him from behind leading hooded villagers toward a ruined archway, where the manuscript has a road of sand and burnt bracken to a ridge of pines; Egle's sheet gives her the same long braid at every age, where the manuscript cuts her hair to the neck from the road to the wall; the Refusal's In the Village scene has a town of spires (Smilgai has a wooden shrine) and its Pilgrims' Gate scene has a masked figure giving it to hooded onlookers (the guide is bare-faced and gives it, in linen, to one knight), and its size (26 x 21 x 24 cm, about 350 g) is the sheet's; the Eleven Pilgrims' Gate is a ruined stone arch (the manuscript has a gap in a black-oak palisade); the Young Lieutenant's scene adds mounted knights and a banner; Zigmas has a ginger fringe under a hat (the manuscript's is bald); Granny Ona lies on her side (the manuscript has her found with eyes open, head tilted, listening); Tomas kneels before a bearded man in a fur-trimmed coat (the manuscript has Vaidas crouched by a cookfire); the Reeve's youngest son's grave is on a hilltop under a cross, and the Reeve's wife's is under a stone cross (the manuscript has a grave in the pine-needles, no marker), and her hound is white, tan and brown (grey-brown), and her sheet line "who still keeps her promise" has no promise behind it in the manuscript; the woman whose husband died is drawn at a wooden gallows with nooses (the manuscript has one sword-stroke at the muster-oak); the King's Rider's full figure carries a scroll (the manuscript has a wax tablet) and his second scene has a stone archway and a helmeted guard (the village green). (d) **Manuscript wrinkles**, not fixed: the woman whose husband died is given a sixteenth day "three days before the knight arrived", but he arrives after 23 days; the third king's avenue is "tended six hundred years" but the fourth king's law is 380 years old; Egle's cord is her own in Chapters 10 and 13 but "her mother's waxed cord" in Epilogue i, and is "eighty-nine knots and the ninetieth tied twice over" in one place and "ninety knots" in another; Epilogue iii's barge-manifest date (the twentieth of Lorren in the first year of Prince Gudas) is, in the manuscript's own words, "a reckoning supplied here and flagged for the author", so the Refusal's page gives no date. (e) **The `PRINCIPALS` row** (above). (f) **Title** is still the cover's *The Mouthless Knight*; the manuscript file is still *The Breath of the Grove*. (g) **Granny Ona in the birch painting.** `every-one-of-them-had` shows an old woman on a stool by a door, whom the publication prompt (eighty-four, white-kerchiefed, head tilted to listen) matches to Granny Ona; the manuscript seats her at the north door of the green only from the proclamation on (Chapter 10), and the caption is for Chapter 3, so she is **not linked** and has no record on her page. Say if the caption should name her.


**Update (2026-12-04, Case 0813 added: *13 Waves*; home Cases 29 -> 30, Subjects 794 -> 811, Casualties 912,742 -> 921,642).** The author sent the Case 0813 manuscript (`Case_0813_The_Iron_That_Would_Not_Fall_...md`, **Revision 9**, about 13,600 words), the publication-prep file (`The_Iron_That_Would_Not_Fall_publication.MD`, still built from Revision 6), the cover `0813cover.jpg` and 17 character sheets, with "add the case 0813 : 13 waves". Branch `case-0813-13-waves`, delivered as a pull request. **The manuscript, the publication file and the original sheets are not committed** (the repo is public).
- **The `0813` entry** sits at the end of `BOOKS`, after 4467: `coming-soon`, `case_tag` "Case 0813", hook "Rice. Grievance. Iron. Debt. Thirteen." (the cover's own tagline), `cover_file` `0813.jpg`, **Yield Score 55 (Standard)** and **Casualties 8,900 direct / 8,900 total**, all copied as printed from the manuscript header and Archival Log (Revision 9 changes none of them). **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** The publication file carries a description and a genre line that can be dropped in on request.
- **Title.** The cover reads *13 Waves*; the manuscript is *The Iron That Would Not Fall*. The page uses the cover's title, as with 4467's *The Mouthless Knight*; the manuscript's title is not shown on the site.
- **17 subjects**, in this order: `kirana`, `wirandaka`, `observer-731`, `wredhatama`, `the-servant-of-wirandaka`, `the-palace-steward`, `girindras-father`, `the-rival-claimant`, `the-retired-court-guardsman`, `the-soothsayers`, `girindras-cousin`, `the-grain-seller`, `the-guard-of-the-warung`, `girindras-rider`, `the-charcoal-burner`, `the-baker`, `the-maharajas-buried-son`. Each has `images/characters/<slug>.jpg` (980 px wide) and `-thumb.jpg` (320 px), a `subjects/` page and a `characters/` redirect stub. Bios follow the 4467 shape: the manuscript's story first with verbatim `<em>` phrases and `quote`, then a closing paragraph saying what the sheet adds and where it differs.
- **Catalyst and Envoy.** The Catalyst card is **The Ember Fang** ("Mythic Class", **Claude's inference**: no source file names a class, but every other 0xxx case on the site that carries a class label (0000, 0113, 0156, 0157, 0188, 0233, 0247, 0277) is Mythic), linked to `cases/0813.html` with `images/covers/0813-kris-thumb.jpg`, a crop of the cover showing the kris, because the Catalyst has no sheet of its own. **(Superseded 2026-12-07: the Ember Fang now has a sheet and a subject page, the card links to it, and the cover crop was deleted.)** The Envoy card is **Observer 731** (`subjects/observer-731.html`). Both lore rosters (Cultivator, Catalyst) therefore list 0813. One hand-written sentence each was added to the Cultivator and Catalyst definitions; no `RELATED_THEMES` row, no `ALSO_IN` entry, no map and no gazetteer. No records (`scenes: []`). **(Superseded 2026-12-07: 15 records.)**
- **`PRINCIPALS["0813"]`** is `kirana`, `wirandaka`, `observer-731`, `wredhatama`. **(Superseded 2026-12-07: see the next update.)** **That is a judgment call by Claude** (the investigator, the empu, the Envoy and the house whose grievance drives the war). The case turns on Baskara, Girindra and the Maharaja, none of whom has a sheet yet, so expect the list to change when those arrive.
- **Observer number.** The sheet for the Scavenger prints **617**; the manuscript's Revision 8 changed it to **731** "at author direction" so the case no longer shares an Envoy with Case 1150. The page, slug and cover card use **731**; the sheet's plate still says 617 and the page says so.
- **Sheet slips.** The retired court guardsman's sheet has the heading "Wirandaka" printed over the guardsman's dossier; the page is named from the dossier's role and the slip is flagged on it. The servant's sheet draws a bearded scavenger on temple steps, the soothsayers' sheet shows them proclaiming before the court, the guard's sheet quote is the sheet's own wording, and the Wredhatama caption states as fact what is only the house's own belief; each is flagged in the bio's last paragraph.
- **Kirana's pull-quote** is joined across the attribution (the manuscript splits the sentence around "she said"); the words are verbatim, the join is Claude's.
- **(Superseded 2026-12-07: all dossier entries now have pages; the dossier lists 39 entries, not 37, and 22 were open, not 20.) Only 17 of the dossier entries had sheets at this point.** Still plain text, no page: Baskara, Girindra, Dyah Wisesa, Ranti, Dirgajaya, Dirgajaya's son, Yudanegara, Prawira, Mbok Ratri, Sekar and her descendants, the Ember Fang (as a person-sized entry), Kyai Hening, the dalang's assistant, Girindra's youngest daughter, the Head of House Wirakusuma, the Kitchen boy, the Lord of House Sindhuraja, the Maharaja's late wife and nephew, the Palace sweeper and the Scout.
- **Image tooling.** `tools/make_share_images.py` writes `images/share/cover-0813.jpg` (committed). Run on its own it also writes 15 map share images that were never committed (a gap that predates this change); those were left out, and the tracked share images were restored after the run.
- **Counts.** Sitewide **30 cases (was 29), 811 subjects (was 794), 271 records, 921,642 Casualties (was 912,742), 20 books awaiting release (was 19)**; `sitemap.xml` 1,145 addresses (was 1,127). Besides the new pages (`books/0813.html`, `cases/0813.html`, 17 in `subjects/` and 17 in `characters/`) and the images, 9 tracked files really changed: `tools/build_site.py`, `index.html`, `cases.html`, `subjects.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `archive/cultivator.html` and `archive/catalyst.html`; the 1,122 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check and a duplicate-slug check are clean.
- **Still open for the author:** (a) **Revision 9 against the publication file** (built from Revision 6): the description and genre should be re-checked against Revision 9 before they are used. (b) **Principals**, once the Baskara, Girindra and Maharaja sheets arrive. (c) **The Ember Fang's class** (Mythic is inferred). (d) **Page count, genre, synopsis, purchase link, map and records** for 0813.
**Update (2026-12-05, Timeline page: `timeline.html`; branch `timeline-page`).** The author asked for the timeline to be included in the repo. The source is the author's timeline workbook, **T.E_v8** (Google Sheets, Chronology tab, read 2026-12-04), a working draft kept by the author's 18 writing agents. Its notes column holds unreleased plot detail and open conflicts, so **none of that was copied**; the author chose a curated page of the cases already on the site.
- **Data is `TIMELINE` in `tools/build_site.py`** (just above the JSON-LD section): one tuple per case, `(case number, year, grid culture label, "grid" or "proposed")`. `year` is the workbook's AV column, years after the Founding War of Case 0000 (Case 0000 is year 0). **Only the 50-year band is printed (`TIMELINE_BAND`), never the year**, because the workbook says its years are estimates, not canon, and inside a row nothing is in sequence; cases sit in a band in case-number order. `"grid"` covers the workbook's GRID, ANCHOR and FITS rows ; `"proposed"` is its PROPOSED rows (an agent placed them from a constraint). The culture labels are the grid's own column names, with "Not stated" where the workbook gives none. **(Superseded 2026-12-05: neither the culture label nor the grid/proposed flag is shown on the page any more; see the last Timeline update.)**
- **The page is built by `timeline_body()` and written with `page(..., path="timeline.html")`**, so it has the canonical link, Open Graph tags and a `sitemap.xml` entry. It reuses the `.recs` / `.rec` / `.case-head` styles: **no CSS or JS changed**. **(Superseded 2026-12-05: Timeline is now the tenth nav item, see the next update.) There was no tenth nav item at first, on purpose**: a new `NAV` entry would restamp every page (about 1,130 files) and the header is already tight (see the Principals note above). The page is reached from one sentence each on `cases.html` and `archive.html`, and it passes `active_file="cases.html"` so the Cases nav item is lit. Add a nav item only if the author wants one.
- **Guards:** the build stops if `TIMELINE` names a case that is not in `BOOKS` or lists one twice. A site case missing from `TIMELINE` shows under "Not yet placed", so a new case is never silently dropped; **when a case is added, add its `TIMELINE` row** (the workbook is where its placement comes from). The 30 cases on the site are all placed (22 author's, 8 proposed); 0813 (*13 Waves*, Java, year 550, a GRID row in the workbook) was added when this branch was merged with `main` after PR #51.
- **Deliberately not shown:** cases in the workbook that are not on the site (dozens more rows, most of them unreleased), the workbook's calendar-year column, its notes, conflicts and the agents' names, and its own flags (TBD, FLAG). The workbook's row for Case 1153 appears twice (the case and "The Lesser Bill (Soren)"); the first, row 24, is used. Do not add the unreleased cases without the author.
- **Counts.** Sitewide counts unchanged by this page (30 cases, 811 subjects, 271 records, as after Case 0813); `sitemap.xml` 1,146 addresses (was 1,145: +`timeline.html`); `cases.html` and `archive.html` changed by one sentence each. About 1,145 other pages differed only by the footer stamp and cache-busters and were reverted. Every local link resolves (45,589 checked); no duplicate slugs.
- **Still open for the author:** (a) whether the Timeline should be a nav item (when a case lands on `main` first, as 0813 did, the merge only conflicts in `cases.html` and this file: take `main`'s `cases.html`, rebuild, and add the `TIMELINE` row); (b) whether to show the unreleased cases once they go live (the `TIMELINE` rows for them can be added as each one is published); (c) the eight "Proposed placement" cases (4555, 4438, 4467, 4442, 4099, 4417, 4181, 3887) are the agents' reading, not yet the author's confirmation; (d) the workbook is a Google Sheet and will move on, so `TIMELINE` is a snapshot of 2026-12-04, not a live link.

**Update (2026-12-05, Timeline: covers and a nav item; branch `timeline-covers-nav`).** The author asked for the Timeline to show each book's cover and to sit in the main nav after Records and before Archive. Built on `main` after PR #52 (the Timeline page) merged.
- **Nav.** `NAV` (top of the script) is now ten items: Home, Cases, Subjects, Principals, Records, **Timeline**, Archive, About, Contact, Search. Every generated page changes in a build (nav item, footer stamp, cache-busters), so this diff touches 1,147 HTML pages plus `css/style.css` and `tools/build_site.py`; that is expected for a nav change (see the Principals note). Each page differs from `main` only by the one nav line and the stamp, except `timeline.html`. The page is written with `active_file="timeline.html"`, so its own item is lit. The one sentence each on `cases.html` and `archive.html` that links to the page was kept.
- **Header CSS (the end of section 16 in `css/style.css`).** Ten items no longer fit one row at the wide-desktop spacing: the header wrapped to two rows at every width above 1056px, where nine items had fit. The tight spacing that used to apply only from 48.01rem to 66rem now applies at every desktop width (`.header-inner` column-gap 1rem, `.site-nav ul` column-gap 0.95rem, `.site-nav a` letter-spacing 0.1em and font-size 0.7rem, down from 0.72rem). Measured in headless Chromium (system Lora, not the web font): one row (63px) from 980px up; between 769 and 970px the nav drops to its own row under the title (103px), as it did below about 955px with nine items; the phone menu (48rem and below) is unchanged. **An eleventh item will not fit**: re-measure, or fold items into the phone-style menu, before adding one.
- **Covers.** The page now uses the same cover cards as the Cases page (`case_grid_html`, `.case-card`): cover, case number, title, then (at that time) two `case-why` lines, the culture label and the placement flag. **(Superseded 2026-12-05: the cards show the one-line hook again, as on the Cases page.)** Cards for cases awaiting release are muted by the existing `case-card--muted` rule (20 of the 30), and the intro says so. No new card CSS.
- **Checked.** Generator run from `tools/`; 46,766 local links resolve; no duplicate slugs; the redirect-stub check is clean; `sitemap.xml` unchanged (1,146 addresses). Opened in Chromium: the nav order and the lit Timeline item, 30 of 30 covers loaded, no page errors, no horizontal overflow on the Timeline at 1280px or 390px.
- **Not caused by this change:** the home page measures 403px wide in a 390px viewport, on `main` too (no element was found sticking out, and the system font may be the cause). Left alone.
- **Still open for the author:** (a) the nav text is slightly tighter than before at every desktop width; if that is not wanted, the alternative is to fold the last items (About, Contact) into a "More" menu; (b) the eight "Proposed placement" cases, as in the previous note.

**Update (2026-12-05, Timeline: the page text is for readers; branch `timeline-reader-text`).** The author said the Timeline's description was internal and no reader should see it. The intro, the page description and the card lines all came from the working notes, so they were rewritten in the site's own voice. Only `tools/build_site.py` and `timeline.html` changed (the other ~1,146 pages differed only by the footer stamp and were reverted).
- **Intro now says only what a reader needs:** every case is filed where it falls in the history of the setting; each stands alone, so it shows when, not what to read first; years count forward from the Founding War of *The Sword of Valeria* (year 0) in fifty-year bands; within a band cases are listed by number, not in order of events; where a case falls is approximate and may be refined as more cases are released; muted covers are cases awaiting release; more cases are added as they are filed. The count line reads "30 cases" (was "30 cases placed"). The meta description reads "Where each case falls in the history of the setting, in fifty-year bands counted from the Founding War of The Sword of Valeria."
- **Cards show cover, case number, title and the one-line hook**, exactly as on the Cases page. The culture label and the "Author's placement" / "Proposed placement" line are gone: they were the workbook's own working data, and **the culture labels appear nowhere else on the public site** (checked: no hits on the case pages or the indexes). The two fields stay in each `TIMELINE` row for the author but are not printed. The heading for a site case with no row is now "Not yet dated" (was "Not yet placed").
- **Rule for future edits:** nothing on `timeline.html` may use workbook, grid, draft, proposed, provisional, "working" or agent wording, and no culture label or placement flag may be added to the cards without the author. Checked by script after the build: no such words in the visible text, the title or any meta tag.
- **Still open for the author:** whether the culture labels should be shown after all (they are in `TIMELINE` and can be printed with one line in `timeline_body()`); the eight cases whose placement is still a proposal (4555, 4438, 4467, 4442, 4099, 4417, 4181, 3887) are indistinguishable from the others on the page, so the page's "approximate" sentence is the only signal; confirm them before the page is treated as settled.
**Update (2026-12-07, Case 0813: the remaining 22 character sheets and the 15 records; home Subjects 811 -> 833, Records 271 -> 286; branch `case-0813-dossier-2`).** The author sent 20 more sheets on 2026-12-04 ("2nd batch of character dossier"), then on 2026-12-06 two more sheets and 15 painted scenes ("final batch of char dossier, and records"). With them every entry in the manuscript's dossier has a page. (The 2026-12-04 update's "17 of 37" and "20 still need sheets" were a miscount: the dossier lists 39 entries and 22 were open.)
- **22 new subjects**, appended after the first 17, in roughly story order: `baskara`, `girindra`, `dyah-wisesa`, `the-ember-fang`, `kyai-hening`, `sekar`, `sekars-daughters-and-granddaughters`, `ranti`, `mbok-ratri`, `yudanegara`, `dirgajaya`, `dirgajayas-son`, `prawira`, `the-scout`, `the-lord-of-house-sindhuraja`, `the-head-of-house-wirakusuma`, `the-maharajas-late-wife`, `the-maharajas-nephew`, `girindras-youngest-daughter`, `the-palace-sweeper`, `the-kitchen-boy-0813` (display name "The Kitchen Boy"), `the-dalangs-assistant`. Case 0813 now has **39 own subjects**. Same shape as before: the manuscript's story first with verbatim `<em>` phrases and `quote`, then a last paragraph on what the sheet adds and where it differs. Every `<em>` phrase and `quote` in the 22 bios and 15 captions (122 phrases in the bios, plus the captions' quotes) was checked by script against the manuscript text with entities normalised: 0 misses.
- **Slug collision.** `the-kitchen-boy` already belongs to another case, so the 0813 boy is `the-kitchen-boy-0813`. The sheet converter overwrote `images/characters/the-kitchen-boy.jpg` and `-thumb.jpg` once; they were restored with `git checkout`. **Check a new slug against `images/characters/` before converting any sheet.**
- **The Ember Fang is now a subject** (`subjects/the-ember-fang.html`) and the Catalyst card links to it with `characters/the-ember-fang-thumb.jpg`; `images/covers/0813-kris-thumb.jpg` was unreferenced and was deleted. The class is still **Mythic by inference** (see the 2026-12-04 update). The page records the manuscript's three names for the blade: Kyai Baratala (the header), the Ember Fang of Baratala (the court's) and the Naga Baratala (the villages'); Kyai Hening is its own page.
- **`PRINCIPALS["0813"]`** is now `baskara`, `girindra`, `kirana`, `wirandaka`, `dyah-wisesa`, `the-ember-fang`, `observer-731` (7; `wredhatama` moved to the additional subjects, so the case page says "32 additional subjects documented"). **Still a judgment call by Claude**: the apprentice, the war's lord, the investigator, the empu, the throne, the Catalyst and the Envoy.
- **15 records** (`scenes`), in story order: `a-mornings-rice`, `only-his-sandals`, `one-two-three-five-eight-thirteen`, `a-wager-not-a-plea`, `pretended-not-to-see-it`, `a-startled-horse`, `deferred-pending-further-evidence`, `to-watch-her-breathe`, `simply-rude`, `stakes-along-the-gravel-bar`, `to-carry-the-record`, `nothing-sharper-than-boiling-water`, `an-hour-bought-at-the-breach`, `a-single-row-of-staked-pepper-plants`, `nothing-to-push-against`. The paintings arrived as unnamed, unordered PNGs; Claude matched each to a manuscript phrase by looking at contact sheets, and the titles are those phrases. Images are `images/scenes/<slug>.jpg` (1000 px long edge) and `-grid.jpg` (450 px); alt text describes the painting, and captions quote the manuscript. **Painting versus manuscript** (said in the caption): *A wager, not a plea* seats a king on the dais (the manuscript says only that the trial is before the full court); *Deferred pending further evidence* adds a woman in green at the Maharaja's side (the manuscript names no one there); *An hour bought at the breach* shows two spear-bearers while the manuscript does not describe the last stand.
- **Older bios relinked.** First plain-text mentions of Baskara, Girindra, Ranti, Sekar, the Ember Fang, Dyah Wisesa and Mbok Ratri in the first 17 bios (23 links), plus Kyai Hening in the Catalyst card text, now link to the new pages. Mentions inside `<em>` quotes, panel names and epithets were left as plain text.
- **Sheet versus manuscript** (each flagged in the bio's last paragraph): the Maharaja's sheet says "the ninth trial" (the manuscript counts attempts); the Ember Fang's last caption, "The Blade That Removes Wirandaka", is the sheet's wording; Kyai Hening's "Rested after battle" state does not occur (the blade is destroyed at the contact); Dirgajaya's second caption says he holds the ford two days (the garrison loses it within an afternoon); Girindra's sheet draws straight-bladed swords; the Head of House Wirakusuma's "Examining Ranti's Ledger" scene is not in the manuscript; the late wife's mouth panel is labeled "Kirana's", which makes her Kirana's mother (the manuscript is silent); the Scout's allegiance ("Ranusegara Scout") and Ranti's unnamed long case are the sheet's own. Ages, heights, builds and dress come from the sheets throughout.
- **Counts.** Sitewide **30 cases, 833 subjects (was 811), 286 records (was 271), 921,642 Casualties (unchanged)**; Case 0813 has 7 principals plus 32 additional subjects and 15 records; `sitemap.xml` 1,183 addresses (was 1,146: 22 subjects + 15 records). Besides the 59 new pages (22 each in `subjects/` and `characters/`, 15 in `records/`) and the images, 26 tracked files really changed: `tools/build_site.py`, `index.html`, `subjects.html`, `records.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `archive/catalyst.html`, `cases/0813.html` and 17 subject pages (the 0813 bios that gained links and the records' subject lists); the 1,124 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (48,544 local links, 0 broken, query strings stripped) and a duplicate-slug check are clean; 14 pages (the case page, 5 subjects, 3 records, the Catalyst archive, Subjects, Records and search) were opened in Chromium at 1280 and 390 px with every image forced to load and no missing images, page errors or sideways scrolling.
- **Still open for the author:** (a) Revision 9 against the publication file; (b) the Ember Fang's class (Mythic is inferred); (c) page count, genre, synopsis, purchase link, map and gazetteer for 0813; (d) whether the Maharaja's late wife is Kirana's mother (only the sheet says so); (e) the 15 map share images that `tools/make_share_images.py` generates are missing for older cases (a gap that predates this change; not committed).

**Update (2026-12-12, Case 2112 added: *The Reclaiming*; home Cases 30 -> 31, Subjects 833 -> 901, Casualties 921,642 -> 969,828; branch `case-2112-the-reclaiming`).** The author sent the Case 2112 manuscript (`Case_2112_The_Bone_of_the_Sky_Serpent_2026-12-01_0547AM_GMT_7.md`, **Revision 7**), the publication-prep file (`The_Bone_of_the_Sky_Serpent_publication.MD`), the cover `2112cover.jpg` and 17 character sheets with "ADD CASE 2112 : The Reclaiming" on 2026-12-10, then 20 more ("batch 2", the same day), 20 more ("Batch 3", 2026-12-11) and the last 11 ("last batch", 2026-12-11): **68 sheets** in all. Delivered as one pull request. **The manuscript, the publication file and the original images are not committed** (the repo is public).
- **The `2112` entry** sits at the end of `BOOKS`, after 0813: `coming-soon`, `case_tag` "Case 2112", hook "Custody. Dilution. Blood. Silence. Reclaimed." (the cover's own tagline), `cover_file` `2112.jpg` (900x1350) and `images/share/cover-2112.jpg` (1200x1200), **Yield Score 72 (Strong)** and **Casualties 41,386 direct / 48,186 total**, copied as printed from the manuscript header and Archival Log (10,406 of the dead are at the terrace-field). **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders**; `scenes` is empty (no painted scenes were sent). **(Superseded 2026-12-13: 15 records.)** The publication file's description and genre lines were not asked for and were not used.
- **Title.** The cover reads *The Reclaiming*; the manuscript is still titled *The Bone of the Sky Serpent* (the publication file lists "The Reclaiming" as title option 5). The page uses the cover's title, as with 4467 and 0813.
- **68 subjects**, in this order (the first nine are the principals, the rest follow the sheet batches): `the-bone-of-the-sky-serpent`, `pek`, `the-temple-runner`, `chuen`, `kinich`, `kinichs-grandson`, `ah-ben`, `ah-tok`, `ahkin-muluk`, `the-honest-scribe`, `kanuls-clerk`, `ah-tzak`, `the-watch-priest`, `ix-naab`, `tzunun`, `ah-bens-grandson`, `ixtals-cousin-in-law`, `chan-eks-daughter`, `kanahal-border-patrol`, `the-yaxumal-scribe`, `the-yaxumal-officer`, `the-former-acolyte`, `kinichs-body-servant`, `chan-ek`, `kutamok`, `ix-mo`, `the-soldiers-widow`, `ohtal`, `ix-tuun`, `bone-steel-campaign-cuirass`, `nine-volunteers-of-yaxbek`, `kayom`, `ochil`, `the-eleven-thousand`, `ahkin-ixchan`, `tuup`, `captives-of-the-slaving-column`, `the-commanding-captain`, `the-porter`, `the-junior-ahkin`, `kanahal-terrace-elders`, `ixtals-grandmother`, `the-elderly-temple-scribe`, `kan-ek`, `kanul`, `ix-kabs-niece`, `ixtal`, `the-old-weaver`, `the-last-pek`, `ix-ohl`, `ix-ohls-granddaughter`, `ixtals-mother`, `the-junior-smith`, `ix-kabs-eldest-daughter`, `ix-kumun`, `the-plaza-crowd-of-yaxumal`, `the-elderly-attendant`, `observer-574`, `ah-bens-great-grandson`, `ah-kin-bahlam`, `ah-bens-son`, `balam`, `the-replica-forger`, `the-younger-watch-priest`, `ix-kab`, `the-retired-captain`, `kutamok-the-second`, `peks-descendants`. Each has `images/characters/<slug>.jpg` (980 px wide) and `-thumb.jpg` (320 px), a `subjects/` page and a `characters/` redirect stub. Bios follow the 4467 / 0813 shape: the manuscript's story first, with verbatim `<em>` phrases and a verbatim `quote` (each checked against the manuscript by script), cross-links only to slugs that exist, then a closing paragraph saying what the sheet adds and where it differs. The sheets' real-world ethnicity labels are not carried over. Possessive apostrophes in names are `&rsquo;`, glottal stops are the literal U+02BC.
- **Catalyst and Envoy.** The Catalyst card is **The Bone of the Sky Serpent**, with the manuscript's own description as its meta, "A 12-meter structural steel H-beam", linked to `subjects/the-bone-of-the-sky-serpent.html`. **The manuscript names no class**, so there is no "Mundane Class" / "Mythic Class" label (the header says Maya-coded culture and the Ahkin Synod of Kʼukumal; no religion lore entry was added for it). The Envoy card is **Observer 574, "the Carver"** (`subjects/observer-574.html`). Both lore rosters (Cultivator, Catalyst) therefore list 2112, and one hand-written sentence each was added to the Cultivator and Catalyst definitions. No `RELATED_THEMES` row, no `ALSO_IN` entry, no map, no gazetteer.
- **Observer number.** The sheet for the Carver prints **551** (the publication file still says 551); the manuscript renumbered him **574** in Revision 7 on the author's ruling of 2026-11-22. The page, slug and cover card use 574 and the page says the sheet reads 551.
- **`PRINCIPALS["2112"]`** is `kutamok`, `chuen`, `ah-ben`, `balam`, `tzunun`, `ix-kab`, `ixtal`, `the-bone-of-the-sky-serpent`, `observer-574` (9; the case page says "59 additional subjects documented"). **A judgment call by Claude**: the founding Nakom, the High Ahkin, the smith, the second ruler, the third, the treasury keeper who counts the debt, the war-leader, the Catalyst and the Envoy. Edit the row to change it.
- **Timeline.** `TIMELINE` gains `("2112", 50, "Mayan", "grid")`, read (read-only) from the author's T.E_v8 workbook, Chronology row 9 (Seq 4, grid AN14, estimated year 50, calendar year 200, GRID). The case sits in the "Years 50-99" band beside 2365.
- **Sheet versus manuscript** (each is flagged in the bio's last paragraph): Kʼayom's "six words" are eight in the text; Chapter 13 says Ix Kʼab's daughter reached the calculation "her aunt" had, but Ix Kʼab is her mother; the Elderly Attendant is a girl at the Nine-Tenths, but her sheet says 74; the Commanding Captain is "refusing" on the sheet, "omitted" in the text; Kan Ek decides "not to sell", the sheet "which goat to sell" and draws ox and cow; the Junior Smith's sheet makes blood the theft, where the manuscript has a quench accident and the theft is against the master's stores; the Plaza Crowd's sheet carves a stela, the text has an unforged remnant pillar with sharp flanges; Ochil's sheet has "With His Sons" and a survival panel (no sons are named; he dies in the third rank); Ix Ohl's Granddaughter is 22 on the sheet, though the cooperative is founded forty years later; the Cuirass sheet prints "c. 10th Century" (not carried over); the Captives' sheet draws chains; several sheets' backdrops show non-Maya architecture; Ixtal's cousin-in-law is drawn female (the text has a man); Kutamok's "Finds the Bone", Ah Tzʼak's death, the Soldier's Widow's direct quote, Chan Ek's Daughter "names the bells", the Honest Scribe "misquotes", Ah Bʼen "three fingers shorter" and the storeroom-bricker in Ix Moʼ's page are each the sheet's own or ambiguous in the text. The Bone is 12 m in the header and the Log, but Chapter 1's "longer than four men laid end to end" reads shorter; both are left as printed. **Ix Tuun** (named in Chapter 3) is not in the manuscript's Cast List of 27; she has a page here.
- **Kʼinich / Ah Bʼen quote.** The pull-quote on one of the two joins the two halves of one spoken sentence across an interruption; the words are verbatim, the join is Claude's (the only check the script reports).
- **Image tooling.** `tools/make_share_images.py` writes `images/share/cover-2112.jpg` (committed). Run on its own it also writes 15 map share images that were never committed (a gap that predates this); they were left out. Before converting any sheet, every new slug was checked against `images/characters/` and `build_site.py` (no collisions).
- **Counts.** Sitewide **31 cases (was 30), 901 subjects (was 833), 286 records, 969,828 Casualties (was 921,642), 21 books awaiting release (was 20)**; `sitemap.xml` 1,252 addresses (was 1,183: the case page and 68 subjects). Besides the new pages (`books/2112.html`, `cases/2112.html`, 68 in `subjects/` and 68 in `characters/`) and the images, 10 tracked files really changed: `tools/build_site.py`, `index.html`, `cases.html`, `subjects.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `timeline.html`, `archive/cultivator.html` and `archive/catalyst.html`; the 1,177 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (5,241 links on the changed and new pages) and a duplicate-slug check are clean; the case page and two subject pages were opened in Chromium.
- **Still open for the author:** (a) the title (*The Reclaiming* vs the manuscript's *The Bone of the Sky Serpent*); (b) Observer 551 vs 574 on the sheet and the publication file; (c) the Catalyst's class (none stated); (d) the nine principals; (e) page count, genre, synopsis, purchase link and map for 2112 (records done 2026-12-13); (f) the sheet-versus-manuscript differences above, which are flagged on the pages and not resolved.

**Update (2026-12-13, Case 2112 records: 15 painted scenes added; home Records counter 286 -> 301; branch `case-2112-records`).** On 2026-12-12 (16:17 GMT+7) the author sent the publication-prep file again (`The_Bone_of_the_Sky_Serpent_publication.MD`; its Part 3 holds 15 image-generation prompts) and 15 painted PNGs, with "add record for 2112". The paintings carry no names and arrived in no order. The originals and the publication file are **not committed** (the repo is public). Branch `case-2112-records`, as a pull request, built on `main` after PR #56 (Case 2112). In `tools/build_site.py` + images:
- **15 `scenes`** in the `2112` dict (it had `scenes: []`), in manuscript order, titles and captions Claude's: `one-of-the-boys-touched-it` and `look-at-everything-twice` (Ch. 1), `a-single-sustained-unmusical-note` (Ch. 3), `one-shell-and-then-one-more` (Ch. 4), `a-river-which-changes-course` (Ch. 6), `nine-volunteers-to-hold-the-stair` (Ch. 6-B), `the-metal-wept-faintly` (Ch. 7), `by-wingbeat-alone` (Ch. 9), `flat-careful-and-audibly-tired` (Ch. 10), `ritual-consecration-of-new-metal-stock` (Ch. 11), `rang-wrong-on-the-second-strike` (Ch. 14), `dozens-of-small-and-separate-catastrophes` (Ch. 16), `it-simply-lay-where-it-landed` (Ch. 17), `the-metal-had-broken-itself` (Epilogue v) and `on-foot-on-the-twentieth-night` (Epilogue vi). Every title is a verbatim manuscript phrase (the publication file's prompt titles, such as "The Quench" and "The Charge", are **not** used). Each painting was matched to its prompt by the scene it shows (checked on a contact sheet), and the prompt's description of the people was used to link subjects. In the pack's order the shard (prompt 13) precedes the pillar (14); here the pillar comes first because the manuscript tells it first (Ch. 17, then Epilogue v). `alt` text describes only the painting; each caption follows the manuscript, and its italic phrases are verbatim (checked by script against the manuscript with entities normalised: 0 misses). Titles and alts use plain apostrophes (none occur), captions use entities; **alts carry no trailing full stop**, because the record page adds one. Images are `images/scenes/<slug>.jpg` (1000 px long edge: 800x1000, 884x1000, 823x1000, 1000x800 or 1000x667) and `-grid.jpg` (450 px long edge), progressive JPEG at quality 80; the record pages are generated, with no stubs.
- **`subjects` per record**: `one-of-the-boys-touched-it` (the Watch-Priest, the Younger Watch-Priest, the Bone), `look-at-everything-twice` (Kutamok, Pek, the Temple Runner), `a-single-sustained-unmusical-note` (Ah Bʼen, the Bone), `one-shell-and-then-one-more` (Ix Naab, Kutamok, Balam as the toddler, Pek), `a-river-which-changes-course` (Ix Kumun, Balam), `nine-volunteers-to-hold-the-stair` (Ah Kʼin Bahlam, the Nine Volunteers of Yaxbek), `the-metal-wept-faintly` (the Porter, the Soldier's Widow, the Old Weaver), `by-wingbeat-alone` (Tzunun), `flat-careful-and-audibly-tired` (Tzunun, the Bone as the pillar), `ritual-consecration-of-new-metal-stock` (Ahkin Ixchan), `rang-wrong-on-the-second-strike` (Ah Tzʼak), `dozens-of-small-and-separate-catastrophes` (Kan Ek, the Eleven Thousand), `it-simply-lay-where-it-landed` (Kutamok the Second, the Plaza Crowd of Yaxumal, the Bone as the pillar), `the-metal-had-broken-itself` (Ixtal, Tuup) and `on-foot-on-the-twentieth-night` (Ix Kʼab, Pek). Subject pages list a record when the caption links them, so **26 subject pages gain a "Related Records" block**. Linked in a caption but not shown in the painting: the Elderly Temple Scribe (in `flat-careful-and-audibly-tired`). Not linked: the attendant who weeds beside Tzunun, the journeyman smith at the quench, the soldier in the shard painting and the apprentices (none has a page; the Junior Smith is the man of the accidental blood-quench, not the journeyman shown here).
- **Counts.** Sitewide **31 cases, 901 subjects, 301 records (was 286), 969,828 Casualties** (only the records count moved); Case 2112 has 68 subjects and 15 records; `sitemap.xml` 1,267 addresses (was 1,252: the 15 records). 33 tracked files really changed: `tools/build_site.py`, `cases/2112.html` (the gallery), the home, Records and search pages, the search index, the sitemap and 26 subject pages; the 1,223 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (every `href`, `src` and `data-full` on the 45 new and changed HTML pages, 0 missing) and a duplicate-slug check (301 record pages, no duplicates) are clean; a record page at 1280 and 390 px and Ixtal's subject page at 1280 px were opened in Chromium with no missing images.
- **Still open for the author:** (a) **Titles, order and captions** are Claude's; retitle or reorder as wanted. (b) **Painting versus manuscript.** Said in the captions: the seated acolyte reaches toward the beam (the text does not say which boy touched it); a temple runner waits in the plaza at the Nakom's side (in the text he has already gone to wake the household); the forge scene joins the chiselling and the furnace (the text puts the first attempts in the plaza testing-yard and the sliver after two days of fire); the toddler is awake and reaching for the cord while Kutamok stands in the doorway (the text has him asleep by then); Balam and his officers stand on a delta causeway (no place is given); no captive appears at the quench; two apprentices hold lamps for Ah Tzʼak; Kan Ek is at the front, not in the ninth rank; the Second Kutamok walks alone, where the text has him arrive at the head of his broken army; Tuup stands at Ixtal's shoulder at the moment, where the text has her speak to the nearest elder and Tuup ask for the shard afterward. **Not said on the pages:** at Yaxbek the nine volunteers are drawn on the wall above Ah Kʼin Bahlam rather than on the stair, and a dark doorway opens beside the stair (the text does not place the tunnel); the Ch. 9 garden painting shows Tzunun in mid-life, while the text's garden passages run across her reign; the weaver at the Broken Cup is drawn listening with her chin on her hand, where the text gives her a theory she tells anyone who will listen. (c) **Identification.** The people in the paintings were identified from the publication file's prompts, which name them, and from the manuscript; their faces were **not** compared with the character sheets, so a subject link could be wrong (the least certain: the Younger Watch-Priest, the Plaza Crowd, the Eleven Thousand). (d) **A quirk of the template**: a record page ends its description with a full stop after the `alt`, so an `alt` that already ends in one prints "..". The 15 Case 0813 records have this (their alts end in full stops); the 2112 records were written without it. It was not changed here (it would alter 0813's `alt` text and its image `alt` attributes).

**Update (2026-12-19, Case 4352 added: *The Ball Does Not Lie*; home Cases 31 -> 32, Subjects 901 -> 917, Records 301 -> 302, Casualties 969,828 -> 997,028; branch `case-4352-the-ball-does-not-lie`).** On 2026-12-18 (16:14 GMT+7) the author sent the Case 4352 manuscript (`Case_4352_The_Honest_Ball_2026-12-16_0751AM_GMT_7.md`, **Revision 9**), the publication-prep file (`The_Honest_Ball_publication.MD`), the cover `4352cover.jpg`, 16 character sheets and one painted scene, with "add 4352 : The Ball Does Not Lie". On 2026-12-19 a second lot ("that's the dossier batch 2") was announced as a Google Drive folder link; it was private at first and was added afterwards, together with a third lot, in a second pull request (see the batches 2 and 3 update below). The manuscript, the publication file and the original images are **not committed** (the repo is public).
- **The `4352` entry** sits at the end of `BOOKS`, after 2112: `coming-soon`, `case_tag` "Case 4352", hook "Thumbnail. Verdict. Breath. Ledger. Moss." (the cover's own tagline), `cover_file` `4352.jpg` (900x1350) and `images/share/cover-4352.jpg`, **Yield Score 78 (Strong)** and **Casualties 6,200 direct / 27,200 total**, copied as printed from the manuscript header and Archival Log. `pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders. The publication file's description and genre lines were not used.
- **Title.** The cover reads *The Ball Does Not Lie*; the manuscript is titled *The Honest Ball* (the publication file lists "The Ball Does Not Lie" as title option 1). The page uses the cover's title, and the Catalyst is still called the Honest Ball.
- **16 subjects**, in this order: `the-honest-ball` (the Catalyst), `balam-tun`, `chuen-4352`, `ix-sak`, `lakam-tok`, `chak-ek`, `yax-pasah`, `the-weepers`, `the-jaguar-nine`, `kinam`, `the-maize-cake-seller`, `pop-tun`, `the-senior-reader`, `the-oldest-woman-of-ti-ha`, `chak`, `the-palm-ball-boy`. **`chuen` was already taken by Case 2112's High Ahkin, so the spider monkey is `chuen-4352`** (page title "Chuen"). Each has `images/characters/<slug>.jpg` (980 px) and `-thumb.jpg` (320 px), a `subjects/` page and a `characters/` redirect stub. Bios follow the 2112 shape: the manuscript's story with verbatim `<em>` phrases (every italic phrase and pull-quote checked against the manuscript by script, 79 of 79 found), then a last paragraph on what the sheet adds and where it differs. Apostrophes are `&rsquo;` throughout (the manuscript prints Ch'ak Ek', Ti' Ha', K'an Kuy with the ASCII glyph); the 2112 pages use U+02BC, which was not changed. Slugs drop the apostrophe.
- **Catalyst and Envoy.** The Catalyst card is **The Honest Ball**, "Mundane Class" (the manuscript states it twice: Interlude I "Mundane Class, 4,352" and the Log "Mundane (4000-4999)"), linked to `subjects/the-honest-ball.html`. **At batch 1 there was no `envoy` key** (Observer 318, "the Salt Porter", had no sheet yet); batch 2 added the Envoy card, his `observer-318` page and the Cultivator-page sentence (`roster_html` skips a case whose `envoy` key is absent). One hand-written sentence was added to the Catalyst definition ("Another is a hollow white-and-black match football ..."). The automatic "Related cases" now lists 4352 on the Mundane-class Case 4420's page, which is why `cases/4420.html` changed. No `RELATED_THEMES` row, no `ALSO_IN` entry, no map, no gazetteer.
- **`PRINCIPALS["4352"]`** is `the-honest-ball`, `balam-tun`, `chuen-4352`, `chak-ek`, `lakam-tok`, `yax-pasah` (6 at batch 1; batch 2 made it 10, see below). **A judgment call by Claude**: the Catalyst, the High Reader, the monkey, the farmer-captain who wins the water, the lord who petitions for it and the lord who marches against it. Edit the row to change it. Ix Mucuy, Yuk Chan and K'an Kuy, the obvious leads, had no page of their own until batch 2.
- **Timeline.** `TIMELINE` gains `("4352", 200, "Mayan", "proposed")`, read (read-only) from the author's T.E_v8 workbook, Chronology row 79 (Seq 75, grid row 17, "MAYAN - column AN", estimated year 200, calendar year 350, **PROPOSED**). It sits in the "Years 200-249" band. The manuscript's Revision 8 calls the placement after 2112 the working one ("PROPOSED, not canon").
- **Ties to Case 2112 (Revision 8).** Chapter 1 says the pyramid that gives Yaxmul its name was within living memory a provincial seat of the Unbroken Coil (Yaxumal), the dominion of Case 2112, and Epilogue i makes the Salt Coast pan-villages' forebears the lagoon council of Kaybal, which the Coil took in nineteen days. **Neither appears on the site yet**: the synopsis is a placeholder and the character bios do not use them.
- **1 record: `a-lamp-burning-in-daylight`** (the painted scene of Yax Pasah among the stumps of his orchard). The title is a verbatim phrase from the end of Chapter 17. The painting merges two moments the manuscript keeps apart (the march of the four hundred on 3 Jorren, a column of spearmen on a road behind him, and the stumps of the fourth winter) and gives him black hair, where his sheet is grey-haired and sixty; the caption says so, and the bowl with a single seed is the painting's own. The painting carries no name and was matched by eye and by the publication file's prompt (#14, "The dying orchard").
- **Sheet versus manuscript** (each is flagged in the bio's last paragraph): the Honest Ball's valve is drawn in the middle of a black pentagon (the text: between two white panels) and its "carried by a monkey" panel shows a brown macaque-like monkey walking upright (the text: a black spider monkey, one-armed); the Weepers sheet draws only women, with white gloves even on the young (the text: men and women; the "glove" is only Mucuy's latex-aged skin); Yax Pasah's "He speaks to the trees" shows a living tree (the text: dying or dead); Lakam Tok's last-walk panel has green stalks and no attacker (dead stalks, a spear); Pop Tun's "At Work" carves large nested chevrons (the text: one small chevron added per glyph); Kinam's "Crying the Dead" and "Heralding the Verdict" are labelled "(After the Siege)" (he dies on the 62nd morning of the siege) and one caption is garbled; the Jaguar Nine sheet draws a jaguar pelt at the hip for the text's "small, solemn animal" (it is the yoke's padding); the Maize-Cake Seller's quote has her hear the Reader weeping herself (the text: her sister's husband); the Senior Reader's caption says "with Reed Pen" but he holds a staff; Ch'ak Ek''s blockade scene looks down on a walled city (the text: roads and a ford outside it); Balam Tun's 13th-of-Iverin panel has a lantern (not in the text); Ix Sak's sheet age is 14 (the planting; the text's own ages for her, 9, 12, 11 and 14, do not all line up); Ix Sak is drawn kneeling before a temple (the text: a clearing above a river bend). Ages and heights, where the text gives none, come from the sheets. Real-world ethnicity labels printed on the sheets (one with a typo) were not carried over.
- **Cast List against sheets.** The manuscript's Cast List has 20 names; **11 had no sheet at batch 1**: Yuk Chan, Ix Mucuy, Nicte', K'an Kuy, the Salt Porter, Mex, Tz'unun, Ix Kuk, Kab', Kan Be' and Och Kan. Batches 2 and 3 supplied sheets for all ten (Mex's came in batch 3) and the first mentions were linked.
- **Image tooling.** `tools/make_share_images.py` writes `images/share/cover-4352.jpg` (committed); the 15 map share images it also writes were never committed (a gap that predates this) and were left out.
- **Counts.** Sitewide **32 cases (was 31), 917 subjects (was 901), 302 records (was 301), 997,028 Casualties (was 969,828), 22 books awaiting release (was 21)**; `sitemap.xml` 1,285 addresses (was 1,267: the case page, 16 subjects and 1 record). Besides the new pages (`books/4352.html`, `cases/4352.html`, 16 in `subjects/` and 16 in `characters/`, 1 in `records/`) and the images, 11 tracked files really changed: `tools/build_site.py`, `index.html`, `cases.html`, `subjects.html`, `records.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `timeline.html`, `archive/catalyst.html` and `cases/4420.html`; the 1,260 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (5,429 links on the 43 changed and new pages, 0 broken) and a duplicate-slug check are clean; the case page, two subject pages and the record were opened in Chromium at 1280 px.
- **Still open for the author:** (a) batches 2 and 3 (since added, see below); (b) the title (*The Ball Does Not Lie* vs *The Honest Ball*); (c) Observer 318's Envoy card (since added with batch 2); (d) the principals; (e) the Timeline row (a proposed placement) and whether the Revision 8 ties to 2112 should be shown; (f) page count, genre, synopsis, purchase link and map; (g) the sheet-versus-manuscript differences, flagged on the pages and not resolved; (h) the record's title and caption are Claude's.

**Update (2026-12-20, Case 4352 batches 2 and 3: 23 more character sheets; Subjects 917 -> 940; branch `case-4352-batches-2-3`).** On 2026-12-19 (13:51 GMT+7) the author announced "the dossier batch 2" as the Google Drive folder "B2" (20 PNG sheets with UUID file names). It was private until it was shared with the Drive account connected to Claude; the sheets were then fetched through the Drive connector (bash `curl` to Drive is blocked). On 2026-12-20 the author asked for "the batch 3 folder too" without a link; it was found as **"B3"**, a sibling of B2 inside a folder called "char" (which also holds "B1", whose 17 files match the batch-1 uploads byte for byte, so nothing there is missing), and holds **3 more sheets**. **PR #58 (batch 1) had already been merged**, so batches 2 and 3 are one **second pull request**, from `main` at `9b571f2e`. The originals are not committed (the repo is public). Counts below are for this branch alone: cases 32, records 302 and Casualties 997,028 are unchanged.
- **The 23 sheets and their slugs**: *B2*: The Stair of Tallies `the-stair-of-tallies`; Yuk Chan `yuk-chan`; Tz'unun `tzunun-4352` (**`tzunun` is Case 2112's**; he is not the same person); The Tappers' Children `the-tappers-children`; The Tapper Who Found Chuen `the-tapper-who-found-chuen`; The Spear-Boy of the Orchard Villages `the-spear-boy`; The Shrine Priests `the-shrine-priests`; Observer 318 `observer-318`; The Retainers `the-retainers`; The Orchard-Lords `the-orchard-lords`; Och Kan `och-kan`; Nicte' `nicte`; K'an Kuy `kan-kuy`; Kan Be' `kan-be`; Kab' `kab`; Ix Mucuy `ix-mucuy`; Ix Kuk `ix-kuk`; The Grandsons of Lakam Tok' `the-grandsons-of-lakam-tok`; The Founder `the-founder`; The Five of Ti' Ha' `the-five-of-ti-ha`. *B3*: The Strangled High Reader `the-strangled-high-reader`; Nicte's Mother `nictes-mother`; Mex `mex`. Each has `images/characters/<slug>.jpg` (980 px) and `-thumb.jpg` (320 px), a `subjects/` page and a `characters/` stub (92 new files with the pages). The sheets carry no names in their file names; they were matched by eye against the manuscript.
- **Shape decisions (Claude's)**: the group sheets (`the-tappers-children`, `the-retainers`, `the-orchard-lords`, `the-shrine-priests`, `the-five-of-ti-ha`, `the-grandsons-of-lakam-tok`) are **group subjects**, like `the-weepers`; the Stair of Tallies is an **object subject**, like the Honest Ball; **Observer 318 is the Envoy**: the 4352 entry now has an `envoy` key (card "Observer 318", meta "the Salt Porter, a mute long-distance bearer of salt and cotton", linking `subjects/observer-318.html`) and the Cultivator page has one new sentence ("Another, a mute salt porter on a coastal road, ...") placed before the clockmaker sentence. The Envoy card is also why `archive/cultivator.html` changed. The two B3 sheets of people who barely appear (the Strangled High Reader, Nicte's Mother) are unnamed offstage figures with one or two sentences each in the manuscript; their pages say so. **With Mex's sheet in B3, every name on the manuscript's Cast List now has a page.**
- **Bios** follow the batch 1 shape: the manuscript's story with verbatim `<em>` phrases, then a last paragraph on what the sheet adds and where it differs. Every italic phrase and pull-quote in the whole 4352 entry was checked against the manuscript by script (**212 of 212 found**; a deliberately false phrase is flagged, so the checker works). `tools/build_site.py` was patched by replacing the batch-1 block with a regenerated one, so the diff against `main` shows the 23 new entries, the `envoy` key, the principals row, the lore sentence and the links below.
- **First-mention links** (26) were added: 20 to **13 of the 16 batch-1 bios** (the first plain-text mention, outside `<em>` and quotes, of Yuk Chan, Ix Mucuy / Mucuy, Nicte', K'an Kuy, Tz'unun (to `tzunun-4352`), the Salt Porter (to `observer-318`) and "the Stair" (to the Stair of Tallies)), and 6 more for B3: Balam Tun's great-grandfather and the Founder's mention of him (to `the-strangled-high-reader`), Mucuy's only daughter in Nicte''s bio (to `nictes-mother`) and Mex in the Tappers' Children and Kinam bios (to `mex`); the Tappers' Children bio no longer says Mex has no sheet. Och Kan, Ix Kuk, Kab' and Kan Be' are not named in any batch-1 bio, so they gained no link. The other three batch-1 pages (`the-maize-cake-seller`, `the-senior-reader`, `yax-pasah`) changed only through the "related subjects" lists.
- **`PRINCIPALS["4352"]`** is now `the-honest-ball`, `ix-mucuy`, `yuk-chan`, `balam-tun`, `kan-kuy`, `chuen-4352`, `chak-ek`, `lakam-tok`, `yax-pasah`, `observer-318` (10, the longest row on the site by one; Observer 318 is listed because 2112 and 0813 list their Envoys). **Claude's pick again**: the batch-1 six plus the three obvious leads and the Envoy. Edit the row to change it.
- **Sheet versus manuscript** (each is in the bio's last paragraph): Yuk Chan's header quote is not in the manuscript and his "Deathbed" panel sets him in a bed (he dies in the Court); Nicte's scene seats an old white-haired woman on the wall where the Mistress stands; K'an Kuy's header quote ("The sun falls, and we walk on") is not in the text; Ix Kuk's second scene is captioned "Burn the Ledger of Tunings" (no such command; she burns the volumes on the road) and her header quote is the sheet's wording; Kab''s header quote rewords Chapter 10 and has him pay more than once; Kab''s House of the Long Bench scene is outdoors; Ix Mucuy's hand panel says "latex-like" (the glove) where the lowland temple paints her bare-handed; Tz'unun's beach scene is the Epilogue's old man with the young man's face; the Tapper's third scene (showing Chuen the ball) is not in the text; the Spear-Boy's caption "The Field Will Be Mine" is the sheet's paraphrase; the Shrine Priests' ball sits on a stone pedestal under a canopy (the text: a cushion of red cotton); the Grandsons are called brothers, "one lost" (the text does not say); the Founder's pyramid is drawn clean (the text: moss and strangler-fig); the Five of Ti' Ha' header puts the captain beside the five (the text: he is one of them); **the Stair of Tallies' tagline "A thousand verdicts" (the text: 214), its "Third Era" and the castle at the top have no counterpart in the manuscript**; Observer 318's two scenes differ from the text (he sets the ball down by a stack of stones; the fortieth-riser scene is beside a pillar of piled stones) and his header line ends in a stray quotation mark; **the Tappers' Children sheet says "the four besides Mex"**, where the manuscript recruits four children and does not say Mex is outside them; Kan Be''s last trait lines are smudged and were not transcribed. *B3*: the Strangled High Reader's header quote ("A verdict is a bridge. A house, its shadow.") is not in the text, and the sheet gives him an ink-stained thumb and cheek (the text gives the thumb to Balam Tun); Nicte's Mother is almost wholly the sheet's invention (age 28, latex-roughened hands, Weeper's mantle), as its own line "Never on the page; seen only as an absence" says, and its header misprints Nicte'; Mex's sheet matches the text (the pebble wager and the bark strips) and gives his ages (10, then about 12). Ages and heights, where the text gives none, come from the sheets.
- **Ties to Case 2112** (Revision 8, the Unbroken Coil / Kaybal): the Founder's bio carries the manuscript's own prose about the pyramid and the Coil; nothing on the site links the two cases yet (no `RELATED_THEMES` row), as before.
- **Counts and files**: **940 subjects (was 917)**; `sitemap.xml` 1,285 -> **1,308** addresses (23 subjects). New: 23 pages in `subjects/`, 23 stubs in `characters/`, 46 images. **24 tracked files really changed**: `tools/build_site.py`, `index.html` (Subjects counter), `subjects.html`, `search.html`, `js/search-index.js`, `sitemap.xml`, `cases/4352.html`, `archive/cultivator.html` and the 16 batch-1 subject pages (plus these two docs); the 1,265 footer-stamp-only pages were reverted with `git checkout`, and the 15 map share images that `make_share_images.py` writes were deleted (never committed, as before). Self-check (§10): the build is clean; the local-link check (3,969 links on the 67 changed and new pages) found 0 broken; no duplicate slugs (964 `subject` entries in `build_site.py`, was 941). `subjects/observer-318.html` was opened in Chromium at 1280 and 390 px, and `yuk-chan`, `the-stair-of-tallies`, `the-tappers-children`, `mex`, `nictes-mother`, `the-strangled-high-reader` and `cases/4352.html` at 1280 px.
- **Still open for the author:** (a) the ten principals (Claude's pick); (b) the title, the Timeline row and the placeholders (`pages`, `genre`, `synopsis_html`), unchanged from batch 1; (c) the sheet-versus-manuscript differences above, flagged and not resolved; (d) whether more lots follow (the "char" folder has only B1, B2 and B3).

**Update (2026-12-20, Case 4352 records: 12 painted scenes added; home Records counter 302 -> 314; branch `case-4352-records`).** On 2026-12-20 (10:10 GMT+7) the author wrote "Now the record, still in the prompweb folder". The Drive folder PROMPTWEB (shared with the account connected to Claude) holds `char` (the dossier lots), `4352cover.jpg` and a folder **`scene` with 12 painted PNGs** (UUID file names, all modified 2026-12-12); they were fetched through the Drive connector (byte sizes equal the Drive sizes). The originals and the publication file are **not committed** (the repo is public). Branch `case-4352-records`, as a pull request, built on `main` after PR #59 (batches 2 and 3). In `tools/build_site.py` + images:
- **Which prompts have a painting.** The publication file's Part 3 has 15 image-generation prompts. Each painting was matched to its prompt by what it shows (viewed one by one). Painted: 1 the ridge-city at dusk, 2 the parapet at dawn, 3 the cairn at the last bend, 4 the bean rows, 5 the vault on the eve, 6 the match at sunset, 7 the locked courtyard, 10 the shrine, 11 the beans on the floor, 12 the sand, 13 the Reader on the sand, 15 the sea; prompt 14 (the dying orchard) is the record already live (`a-lamp-burning-in-daylight`, batch 1). **No painting for prompt 8 (the Keeper counting) or prompt 9 (the carver's arch)**, so Case 4352 has **13 records of a possible 15**. No scene duplicates the orchard one.
- **12 new `scenes`** (the entry now has 13, in manuscript order, titles and captions Claude's): `a-ridge-city-of-white-limestone-and-red-stucco` (Ch. 1), `the-whole-of-her-reply` (3), `no-one-saw-it-arrive-but-a-monkey` (4), `picking-up-a-held-breath` (4), `the-cold-breath-of-the-cenote` (5), `off-the-top-of-the-foot` (7), `the-particular-dislike-one-feels-for-a-witness` (8), `like-a-child-drawing-itself-up` (12), `the-dry-rattle-of-a-sudden-rain` (13), `a-mechanism-failing` (14), `upright-with-his-hands-on-his-knees` (16), then the existing `a-lamp-burning-in-daylight`, then `a-field-of-moving-glass` (Epilogue i). Every title is a verbatim manuscript phrase (the publication file's prompt titles are not used). `alt` describes only the painting and has no trailing full stop (the page adds one); captions follow the manuscript and each italic phrase and quote is verbatim (**46 of 46 found** by script, plus the one quoted line, checked by a one-off script; a deliberately false phrase is flagged).
- **`subjects` per record** (every one is also linked in the caption, which is what puts the record on the subject page): ridge-city (the Stair of Tallies), the vault (Balam Tun, Ix Mucuy), the cairn (Observer 318, Chuen), the bean rows (Nicte', Chuen, the Tappers' Children, Mex), the parapet (Ix Mucuy, Tz'unun, Chuen), the match (Ch'ak Ek', K'an Kuy, Kinam, the Jaguar Nine, Observer 318), the courtyard (Yuk Chan), the shrine (Tz'unun), the beans on the floor (Lakam Tok', Yuk Chan, the Grandsons of Lakam Tok'), the sand (Tz'unun, K'an Kuy, Ch'ak Ek', the Jaguar Nine, Kinam), the Reader on the sand (Balam Tun, Chak, Yuk Chan, Ix Mucuy, Nicte') and the sea (Ix Mucuy, Nicte', Ix Sak, Chuen). **18 subject pages gain a "Related Records" block.** Identification came from the publication file's prompts and the manuscript; the figures' faces were **not** compared with the character sheets, so a link could be wrong (the least certain: Mex as the scowling boy, and which champion is K'an Kuy).
- **Painting versus manuscript** (each is said in the caption): the ridge-city painting stands the crowd in an open plaza, where the text seats it on the 89 risers of a sunken alley; the vault shelf shows five volumes, the text six; the cairn painting has the monkey in the tree beside the cairn (the field note says thirteen meters); the bean-rows painting has the children already in the row and Mex already keeping score, and Nicte' lifts the ball in one hand; the parapet painting has Chuen on the wall before the ball falls and Tz'unun at the head of the line (the text puts him at the end); the courtyard painting draws Yuk Chan with his eyes lowered, almost shut; the shrine painting shows the ball already inflated and Tz'unun's face lit gold, not white; the cacao painting shows both gifts at once, in a clay jar rather than a gourd; the sand painting shows no sickness and a Herald with his mouth open; the Reader painting seats him on the stair, gives Chak a coil of cord (no instrument is named), has the Mistress raise an open hand where the text folds them, and adds Nicte' (in the text the child watches from the kitchen bench); the sea painting shows a leafed seedling and more than the seven children the text counts. **Not said on the pages:** none left over.
- **Images** are `images/scenes/<slug>.jpg` (1000 px long edge: 1000x667, 667x1000, 800x1000, 1000x800 or 1000x563) and `-grid.jpg` (450 px long edge), progressive JPEG at quality 80, as for the 2112 records; the record pages are generated, with no stubs. The existing record page now reads "Record 12 of 13" and carries previous/next links.
- **Counts.** Sitewide **32 cases, 940 subjects, 314 records (was 302), 997,028 Casualties** (only the records count moved); Case 4352 has 39 subjects and 13 records; `sitemap.xml` 1,320 addresses (was 1,308: the 12 records). 28 tracked files really changed: `tools/build_site.py`, `cases/4352.html` (the gallery), the home, Records and search pages, the search index, the sitemap, the old record's page, 18 subject pages, `AI-HANDOFF.md` and `README.md`; the 1,286 footer-stamp-only pages were reverted with `git checkout` and are not committed. Self-check (§10): the build, a local-link check (3,915 links on the 35 new and changed HTML pages, 0 broken), a duplicate-slug check (964 subject slugs, 314 record pages, no duplicates and no clash between the two) and a leftover-markup scan are clean; a record page at 1280 px, another at 390 px, the case page's Records carousel and Nicte's subject page were opened in Chromium with no missing images.
- **Still open for the author:** (a) **Titles, order and captions** are Claude's; retitle or reorder as wanted. (b) **Prompts 8 and 9** (the Keeper counting the seeds, the carver tapping the chevron) have no painting; send them and they become records 14 and 15. (c) **Identification** as above. (d) The `a-lamp-burning-in-daylight` record was not touched except for its position in the list.

**Update (2026-12-21, home page restructure, "PR-A"; branch `pr-a-home-restructure`).** The author asked to "Do PR-A" after Claude's plan for an outside review of the site (the review's file was `Dzulfaraaghaini-site-improvements.md`; its "structured data is absent" claim was wrong, as JSON-LD exists, and its "no first book" and `noimageindex` complaints are deliberate rules, both kept). **Only the home page changes**: `index.html`, `tools/build_site.py` and `css/style.css`; the home HTML went from **42,974 to 23,112 bytes**, and the other 1,320 pages are unchanged (footer-stamp-only pages were not committed).
- **One cases section.** "Published Cases" and "Where to begin" are merged into `published_home_html()` (see the §2 bullet): card = cover, case tag, title, `hook`, genre, **Read** and **Open case**; 4 columns on desktop, a one-column list with a small cover on phones (the hook now shows on phones, where the old grid hid it). `case_card_home_html()` hides the cover link from keyboards and screen readers (it duplicates the title link). The old `begin_html()` and the `.begin-*` CSS are gone; `published_section_html(depth)` (used by `cases.html`) lost its `teaser` argument.
- **Hero.** Three buttons: Enter the archive, Where to begin (now `#published`), **Read on Royal Road** (`ROYAL_ROAD_PROFILE`, taken from `SOCIALS`). It points at the **author profile**, the only Royal Road address that is site-wide (only Case 0000 has a fiction link); the label does not say "free". **The author should confirm what is actually readable on that profile**, and whether the button should say more.
- **Subjects wall** is a teaser: `HOME_SUBJECTS_PER_CASE = 2` principals (`principals_of(b)[0]`) of every published case, in case order, with a thumbnail, de-duplicated: **20 faces instead of 174**, then "View all 940 subjects →" (the count is generated). A newly published case adds its two principals; change the constant to show more or fewer. Folded to 12 on phones (`data-cap="12"`).
- **Records strip.** Each tile now opens **the record** (`records/<slug>.html`, not the case), has the record's own alt text, a caption (record title, clamped to two lines) and the case tag. Only **published** cases appear (`home_scenes_html()` skips the rest): the unreleased Case 0188 tile was replaced in `HOME_SCENES` by Case 2365's *The first Judgment*, so there are **eight tiles, two even rows of four** (tiles are square crops, `object-fit: cover`; the record page keeps the full painting). Folded to 4 on phones (`data-cap="4"`).
- **Not changed**, on purpose: `noimageindex`, the right-click/drag blocking, the Twitter-card rule, the nav, JSON-LD. Later steps of the same plan (not requested yet): PR-B metadata (large Twitter card for 3:2 record images, `alternateName`), PR-C a newsletter form (needs a service chosen), PR-D nav grouping.

**Update (2026-12-21, metadata, "PR-B"; branch `pr-b-metadata`).** The author said "Do PR B" and, asked whether the name should be tied to the site, answered "Sure do Dzul Faraaghaini". Built on `main` after PR #61 (the home restructure). No visible change on the site except one sentence on About.
- **Large X/Twitter card for landscape records.** The threshold in `head_html()` is now `LARGE_CARD_MIN_RATIO = 1.45` (was 1.5): the **67 record pages whose painting is 1000x667** go from `summary` to `summary_large_image` (the 8 that are 1000x563 already had it). Verified over all 1,320 pages: the card matches the image ratio on every one (107 large, 1,213 small).
- **Default link preview.** `DEFAULT_OG_IMAGE` is `images/share/site.jpg`, a 1200x630 crop of the hero painting (spires and fortress wall; 102 KB), made by `make_site_card()` in `tools/make_share_images.py` (the tool's `main()` now also makes it; **run on its own the tool still also writes the 15 map share images that were never committed, so for this file call `make_site_card()` directly or delete the extra files**). It is used by the 23 pages that have no image of their own (home, Cases, Subjects, Principals, Records, Timeline, Gazetteers, Contact, About, Archive and its 13 entries); they were on `hero.jpg` (1290x1116, small card) and now get the large card.
- **`alternateName`.** `person_jsonld()` now carries `"alternateName": ["Dzul Faraaghaini"]` (`ALTERNATE_NAMES`, next to `AUTHOR`), so it is on the home page, all 32 case pages and About. **About** gains one sentence in `BIOGRAPHY_PARAGRAPHS` ("The name is also written Dzul Faraaghaini, with a space; both are the same author.") and its own structured data (`about_jsonld()`: an `AboutPage` whose `mainEntity` is the same Person). The wording of the sentence is Claude's.
- **Not changed**, on purpose: `noimageindex`, the right-click/drag blocking, the nav, the covers' square share images. Still not requested: PR-C (newsletter form, waits for a service) and PR-D (nav grouping).

Everything visual is CSS custom properties at the top of `css/style.css`
(`:root { ... }`) — change a value there, it updates everywhere.

- **Palette is deliberately cool grey, not warm parchment.** This was a
  direct fix: the author's illustrated cover/character art is
  warm-toned/aged-paper-colored, and an early warm-parchment page
  background made covers blend into the page instead of standing out. All four
  covers on the site now (and all 86 character portraits) are warm/sepia
  watercolor-style art, so this contrast is doing real work — don't revert
  it without checking current art first.
  - `--paper: #e3e6e7` / `--paper-deep: #d3d7d8` (backgrounds)
  - `--ink: #202225` / `--ink-soft: #5b6266` (text)
  - `--accent: #33436e` / `--accent-deep: #202c49` (links, the one accent
    color used sitewide — deliberately just one)
  - `--rule: #b7bcbe` (hairline borders)
- **Type:** Fraunces (Google Fonts, headings/display only — one family,
  loaded once) + a system-serif stack for body text (`Charter`, `Georgia`,
  etc. — zero network cost).
- **Visual language:** "archive/ledger," not "SaaS card kit." Listings
  (`.catalog-list` / `.entry`) are bibliography-style rows with hairline
  dividers, not boxed cards with drop shadows. Sharp corners throughout
  (no `border-radius` anywhere) — a deliberate "cut paper / index card"
  choice.
- **Character portraits are never forced into a fixed crop.** Early on,
  `.character-portrait` had a hardcoded `aspect-ratio`, copied from the
  Sword of Valeria art's own proportions. When the Ledger cast arrived with
  noticeably different natural ratios per image (some much squarer, one
  much taller), that hardcoded ratio would have cropped several of them.
  It was removed — portraits now size naturally (`width` fixed, `height:
  auto`), same as the Scenes gallery already did. Don't reintroduce a
  forced ratio there.
- **Motion is slight, on purpose, requested explicitly by the author.**
  Hover states, a staggered hero entrance on page load, scroll-reveal on
  catalog rows, and lightbox open/close/navigate all animate gently
  (≤ 0.6s, small distances, no bounce/spring). **Everything must degrade
  to zero motion under `prefers-reduced-motion: reduce`** — already wired
  up and should stay that way for anything new.
- No image ever gets forced into a cropped aspect ratio unless it's a
  small fixed-size thumbnail in a list row (covers, character-list
  thumbnails). Larger displays keep each image's natural proportions.

**Update (2026-12-25, Case 0987 added: *The Head She Asked For*; home Cases 32 -> 33, Subjects 940 -> 1001, Records 314 -> 329, Casualties 997,028 -> 998,625; branch `case-0987-the-head-she-asked-for`).** The author sent a Google Drive link to the PROMPTWEB folder with "insert the case into the repo". It held the manuscript (`Case_0987_The_Head_She_Asked_For_2026-12-22_1623PM_GMT+7.md`, **revision 8**), the publication-prep file (`The_Head_She_Asked_For_publication.MD`), the cover `0987cover.jpg`, a folder `char` with **64 character sheets** and a folder `record` with **15 painted scenes**. The manuscript, the publication file and the original images are **not committed** (the repo is public).
- **The cover is a stand-in.** `0987cover.jpg` is 14.5 MB, over the Drive connector's 10 MB download limit. `images/covers/0987.jpg` (900x1350) is a 2:3 slice of record 01 (`the-bell-of-stannick`, the creature at dusk), with no lettering. **To replace it:** overwrite that file, run `python3 tools/make_share_images.py --force` or delete `images/share/cover-0987.jpg` first, then build.
- **The `0987` entry** is last in `BOOKS`: `coming-soon`, `case_tag` "Case 0987", hook "Courtesy. Bell. Arithmetic. Willow. Lie." (the publication file's cover words), Yield Score 60 (Standard), Casualties 174 direct / 1,597 total, as printed in the manuscript. `pages`, `genre` and `synopsis_html` are `EDITOR_*` placeholders. Catalyst **The Dragon of the Eastern Marches** (a single Therizinosaurus; the manuscript states no class); Envoy **Observer 521**.
- **61 new subjects, 15 records.** The dragon has two sheets: its dict carries the new `"extra_sheets"` key (subject pages stack the portraits). The Stannick bell's sheet is an object subject, `the-founders-house-bell`. `livia-0987` and `the-duke-of-ironhold-0987` carry the suffix because those names are in use. Bios follow the 4352 shape; every `<em>` phrase and pull-quote was checked against the manuscript by script.
- **Aurelia and Wren are not new pages.** The manuscript's revision log ties them to Cases 4417 and 0442, so under the one-person-one-page rule they stay under 4417 with `ALSO_IN` rows for 0987, and their 4417 bios gain an "In Case 0987" section. New table **`ALSO_IN_SHEETS`** gives a shared subject a different portrait (and the `ALSO_IN` role line in place of the later epithets) on another case's page: `aurelia-0987`, `wren-0987`. This supersedes the 2026-11-04 note "Soren and Aurelia show only their one on-site case each" for Aurelia. **If the author means them as different people,** remove the two `ALSO_IN` and `ALSO_IN_SHEETS` rows and the two bio sections and file new slugs.
- **`PRINCIPALS["0987"]`** (Claude's pick, 10): `aurelia`, `bram`, `prince-amaury`, `odo-fenn`, `gautier`, `the-dragon-of-the-eastern-marches`, `shen-yao`, `sabin`, `burr`, `observer-521`.
- **Also:** one `RELATED_THEMES` row (0987 / 4417); one sentence each on the Cultivator, Catalyst and Threefold Crown pages. No lore entry for the Faith of the Hundred and Eight Seats. **No `TIMELINE` row**, so the case sits under "Not yet dated". No map or gazetteer; no `CONNECTED_CASES` row.
- **Counts and files:** `sitemap.xml` 1,320 -> 1,397 addresses. 139 new pages and stubs, 160 new images. Footer-stamp-only pages were reverted, and the 15 map share images `make_share_images.py` writes were deleted. Self-check: clean build, 8,659 local links on the 152 new and changed pages with 0 broken, no duplicate search addresses; the case page, Aurelia, the dragon, the bell and one record opened in Chrome at 1280 and 390 px with no missing images or sideways scroll.
- **Still open for the author:** (a) the cover; (b) Aurelia / Wren; (c) the principals; (d) page count, genre, synopsis, purchase link, map, Timeline placement; (e) record titles and captions are Claude's; (f) **two things to check in the material**: manuscript Chapter Nineteen opens "In the month of Eldren of the year four hundred" where Chapter Eighteen and Epilogue iii point to 395, and King Aubric's sheet has a panel of him killed at his desk, where the manuscript has him die of illness in 401. Neither was changed; the Aubric page says so.

**Update (2026-12-26, Case 0987: the real cover, a Timeline row, and one gazetteer shared with Case 4417; branch `case-0987-cover-timeline-gazetteer`).** The author: "i update the cover, its in the folder, and give 0987 the timeline, check the timeline also there is a gazetter too in the folder, it also applied to 4417 gazetter, so delete 4417 current gazetter".
- **Cover.** The new `0987@0.5x.jpg` (2048x3072) is under the connector's limit; `images/covers/0987.jpg` and its share image are remade from it. The stand-in noted on 2026-12-25 is gone.
- **Timeline, re-read from T.E_v8 (Chronology tab) on 2026-12-26.** `0987` added at year 737, proposed (band 700-749). Two other rows had moved in the workbook and were brought in line: `4442` 675 -> **740** (band 650 -> 700) and `3001` 850 -> **750** (band 850 -> 750). `4417` 775 -> 753 (same band). `0987` is no longer under "Not yet dated". The workbook's second `1153` row (a continuation not on the site) was again ignored.
- **Gazetteer.** `iron-stiletto-war` (entry, two map images, share image) is **deleted**; the new entry `solis-and-the-six-provinces` ("Gazetteer of Solis and the Six Provinces", 1254x1254 map) covers Cases 4417 and 0987 and shows a card on both. `archive/` and `lore/` `iron-stiletto-war.html` are now redirect stubs to it.
- **Place notes** (21, one per label on the map) use only the 4417 pages and the 0987 manuscript. **Nothing on file yet** for: the northern and eastern passes, the northern marches, the Wood, the Six Provinces, the Western Shire, the river parishes, Sedge, Red Stone, Ashmere, the salt coast and Silent Valley. Each says no case filed here describes it.
- **From the old gazetteer:** its Ironhold, Stonewic and Solis text is carried over; House Vell and the Great Hall are not printed on the new map, so what happens there is now a sentence in the Solis note. "Unknown Lands" and the Greywater crossing are not on the new map and are dropped.
- **Judgment call to confirm:** the "open marches" note treats the eastern marches of Case 0987 as that open country, and mentions 4417's Corvin, Baron of the Eastern Marches, there. The map prints no "eastern marches".

**Update (2026-12-31, Case 5314 added: *It Is Only Wrapping*; home Cases 33 -> 34, Subjects 1001 -> 1074, Records 329 -> 344, Casualties 998,625 -> 1,003,316; branch `case-5314-it-is-only-wrapping`).** The author sent a Google Drive folder with "insert the case into the repo". It held `char/` (73 sheets), `scene/` (15 paintings), the cover `5314@0.5x.jpg`, the manuscript (`Case_5314_The_Weight_of_Wrapping_2026-12-22_1648PM_GMT_7.md`, **revision 7**) and `The_Weight_of_Wrapping_publication.MD`. None of the originals or texts is committed. (The same message's new Case 0333 cover went in separately, PR #65.)
- **Title.** The manuscript and the canon guide call it *The Weight of Wrapping*; the cover and option 1 of the publication file say **It Is Only Wrapping**, which the site uses. The publication file notes that its other parts keep the old title "because no other has been chosen".
- **The `5314` entry** is last in `BOOKS`: `coming-soon`, hook "Honesty. Rubbish. Gold. Oath. Ice." (the cover words), Yield Score 84 (Strong), Casualties 1,828 direct / 4,691 total, as printed. `pages`, `genre` and `synopsis_html` are `EDITOR_*` placeholders. Catalyst **The Gold-Bright Sheets** (Trash Class); Envoy **Observer 1087** (cover name Tervo).
- **73 subjects, 15 records.** `the-pilgrims-5314` carries the suffix to keep the generic slug free. Bios give the manuscript first, then what the sheet draws, with looks and unprinted ages marked as the sheet's; every `<em>` phrase taken from the story, every pull-quote and every record title was checked against the manuscript by script (the two `<em>` lines on Kaisa and Hilja's mother are the sheets' own and say so).
- **`PRINCIPALS["5314"]`** (Claude's pick, 9): `hilja`, `ahti`, `osmo`, `aili`, `kaisa`, `lauri`, `heikki`, `the-gold-bright-sheets`, `observer-1087`.
- **Timeline.** Year 250, `proposed`, culture "Finnic tribes", from the Chronology tab of T.E_v8 (v8, 2026-12-30).
- **Lore sentences.** One sentence each on the Cultivator and Catalyst pages.
- **No** lore entry for the Faith of the Unspoiled or the Kinfire, no map, no `RELATED_THEMES` or `ALSO_IN` row (nothing on the site shares a subject with it; Case 4902, the other stream of the faith, is not on the site).
- **Record titles, captions and order are Claude's.** Two paintings depart from the text and their captions or alts say what is drawn: record "Two fingers on the shoulder" gives Hilja a fringed golden shawl, not the cloak; "The fourth telling" has a man pouring, where the keeper of the Hearth is a woman.
- **For the author to check, in the material:** the manuscript's Chapter Five has "a priest of the old ancestor-rites" and Chapter Eleven says the Kinfire "had no priest" (the priest's sheet prints this itself). Neighbour's sheet says he stole the first sheet from the keepers; in the story he flies down off the ridge with it. Ahti's sheet has Musti wait at the shore until spring; in the story the hound dies six days after him. Kaisa and her mother are drawn much younger than 44, as is Pekka's wife for 40.
- **Drafting text visible on sheets** (images were not edited): Heikki's Keeper "for the rest of the text"; the Lake-Head of the North prints an "Appearance Notes" production note; Heikki's Servant "(Age) 20"; "Proifle" (Tervo, Osmo's Mother); "Remenbance" (Osmo's Mother); "unfaraid" (Pekka's Wife); "silence with is" (Pekka); "Paitent" (Tapio); "She lay two fingers" (Child at the Sealing); stray or missing quotation marks (Aili, the Boy Who Coughed, the Clerks, the Four Mothers, Kaisa's Father).

## 4. Site map

Nav (same on every page): **Home / Cases / Subjects / Principals / Records / Archive / About / Contact / Search.**
(Principals, `principals.html`, was added 2026-11-04; see §3.)
Since 2026-11-03 the page addresses match: `cases.html`, `subjects.html`, `records.html`, `archive.html`
(the old `books.html`, `characters.html`, `scenes.html`, `lore.html` and the `books/`, `characters/`, `lore/`
folders are redirect stubs; see §3). The site map below was written before the rename and lists the new addresses.

```
/index.html            Homepage — hero (with a counts line), every book, a cast wall, a scene band, a lore teaser
/cases.html             Full book list (currently twenty-seven entries: ten published, seventeen coming-soon — see §6)
/cases/0000.html          The Sword of Valeria's full page
/cases/4099.html          The Ledger of a Single Sweetness's full page
/cases/0157.html          The Stolen Prince War's full page
/cases/4417.html          The Iron Stiletto War's full page
/archive.html               Glossary index (plain list on top, then a "Religion"
                            heading over the three faiths, then one "Gazetteers" line linking `gazetteers.html`; the maps themselves are not listed here — §8)
/gazetteers.html             Every gazetteer as a map thumbnail, searchable and filterable by case (24 shown at a time)
/archive/<slug>.html          One page per term (cultivator, catalyst, faith-of-ardwen,
                            threefold-crown, decree-of-luminescence, and one page per
                            gazetteer (19, listed on gazetteers.html);
                            lore/catalyst-tier.html is only a redirect stub to
                            catalyst.html)
/subjects/<slug>.html    One page per character (716 total — 10 for
                            Valeria, 28 for the Ledger, 35 for the Stolen
                            Prince War, 13 for the Iron Stiletto War, 7 for
                            the Vessel of the Betrayed Host, 12 for the
                            Vessel of Unmediated Grace, 12 for the Songs
                            Never Mention the Cats, 15 for the Third Grain,
                            24 for the Listening Water, 19 for the Heavenly
                            Thunder-Serpent, 26 for the Purging of
                            Charsianon, 55 for the Empty Hand, 24 for the Decree of Luminescence, 58 for the Stone of the Clean Hand, 17 for the Tear of the Dragon, 19 for the Second Hand, 11 for Independent Observation, 26 for Fossa (Vara is filed under 0277 and shared into 0202), 47 for the Uncounted Dinar, 54 for the Sable Skin, 21 for the Uncounted Variable, 42 for the Dog Is Not in It, 17 for Only a Little; see §6)
/principals.html          The recurring principal figures (Vara, Higaide, Hildegund, Soren, Aurelia), one card each;
                            cases derived from CHAR_INDEX + ALSO_IN, "Shares a case with" computed (§3, 2026-11-04)
/subjects/vara-0277.html  Redirect stub to vara.html (a retired slug; see §3, 2026-11-04)
/about.html               Biography only
/contact.html              Royal Road / Instagram / Threads (real; no email, by the author's choice)
```

### 4a. Anatomy of a book detail page
In order: back-link → cover + title + status tags → Book Info (pages,
genre, synopsis) → **Characters** (a `catalog-list` of every character in
*that* book, links to their own page) → **Scenes** (a *horizontal slider*
if the book has any scene art, or a plain "not yet added" note if it
doesn't — see §7 for which is which right now) → a **Gazetteer** card, only on a
case that shares a map (2365, 4555, 4417, 4420; see §6) → a boxed "Read This Book"
purchase panel.

The Characters vs. Scenes layout difference (vertical list vs. horizontal
slider) was a deliberate, discussed decision — see §8.

## 5. Interactive features (all in `js/site.js`, one small vanilla file)

**Lightbox.** Any image wrapped in `<a class="lightbox-link" href="full-
size.jpg">` opens full-size in a fading/scaling overlay on click. If the
link also has `data-group="covers"` / `"characters"` / `"scenes"`, the
overlay gains Next/Prev navigation (buttons, arrow keys, swipe on touch)
that cycles through every other `lightbox-link` sharing that group *on the
current page* — it wraps around at each end, and shows "3 of 10 —
description." Groups naturally stay scoped correctly per book without any
extra work: a book's characters only ever appear in the DOM on that book's
own page, so `data-group="characters"` on the Ledger's page can only ever
cycle through the Ledger's 28, never Valeria's 10, the Stolen Prince
War's 35, or the Iron Stiletto War's 13. The one group that
*does* span across books is `"covers"` on `books.html`/`index.html`,
where clicking any book's cover lets you page between all of them.

**Image protection (deterrent only).** Every lightbox link is
`<a class="lightbox-link" href="#" data-full="…">`: the full-size path lives in
`data-full`, not `href`, so middle-click / "open in new tab" / "save link as"
no longer land on the file. `site.js` also blocks the context menu and
dragging on images, CSS turns off `user-drag`, `user-select` and iOS
`touch-callout` on `img`, the lightbox image has `pointer-events: none`, and
every page carries `<meta name="robots" content="noimageindex">`. None of this
is a real lock — a browser must receive an image to show it, so dev tools,
screenshots and the network tab still work; don't promise the author more.
New lightbox links must use `href="#" data-full="…"`, never a bare `href`.

**Scene slider.** `.scene-gallery` is a natively horizontally-scrollable
`<ul>` (`overflow-x: auto`, scroll-snap). The `‹ ›` buttons next to the
"Scenes" heading call `scrollBy()` by one item-width and disable
themselves at each end. Only rendered at all if the book's `"scenes"` list
is non-empty; otherwise the section just shows a plain placeholder
paragraph and none of the slider markup/JS targets exist on that page.

**Scroll reveal.** `.catalog-list .entry` rows fade/rise into view via
`IntersectionObserver` — entirely skipped (not just visually disabled) for
`prefers-reduced-motion`.

## 6. The story so far — established canon, don't contradict

**Author:** Dzulfaraaghaini (he/him). Real biography, used verbatim on
`/about.html`:

> Dzulfaraaghaini is a writer of speculative fiction concerned with the
> fragility of human systems. His novels explore the rise and collapse of
> kingdoms, the evolution of faiths, and the unintended consequences of
> ordinary objects placed in extraordinary circumstances. Rather than
> focusing on heroes and villains, his work examines the institutions,
> beliefs, and social structures that govern entire societies — and the
> small moments of pride, fear, vanity, or misunderstanding that can bring
> those structures down. He is particularly interested in the relationship
> between history and memory: the gap between events as they occurred, and
> the stories later generations tell about them.

### The Cultivator mechanic (the thread connecting every book)

All five books share a confirmed, explicit meta-narrative device: a loose
organization called **the Cultivators** (originally just "observers")
selects a subject in some world, delivers a **Catalyst** — an item or
event with real power — directly into that subject's hands (or, in Case
0157, into a hillside for someone to find), then quietly files a numbered
**Case** report on what happens next. Field agents work disguised, through
numbered "deployment archetypes." Cases are classified by **numbered range
and by a named Class** — confirmed directly in the Ledger manuscript: Case
4099 falls under "**Mundane Class**" (4000–4999); Case 4417, the Iron
Stiletto War, sits in the same numbered range, a second data point for it.
The Stolen Prince War manuscript confirms a second Class directly: Case
0157 is filed as "**Mythic Class**," without a numbered range given on the
page. What separates the two Classes, what else exists between or beyond
them, and where Case 0000 (an actual sentient sword) falls by comparison,
is *not* established on the site — don't invent it. The lore page is now
**Catalyst** (renamed from Catalyst Tier at the author's request): it describes
what a Catalyst *is*, not the tier system, and each catalyst row just shows its
class (Mundane / Mythic) in its meta line.

**Lore rosters.** Every book dict carries a `"catalyst"` and an `"envoy"`
record (`name`, `meta`, `page`, `img`, `html`). `lore/cultivator.html` lists one
Envoy row per book and `lore/catalyst.html` one Catalyst row per book,
automatically. The author's rule: **every Envoy goes on lore/cultivator and
every Catalyst on lore/catalyst** — a new book's dict must include both records
when it is merged. Listed there: every book whose dict actually carries a
`catalyst` and/or `envoy` record — the eight published books (4438 and 2365 included), plus 0188 (both
records), 2140 (envoy only — see §6), 3115 (both records — see §6), 0156 (both records — see §6), 2231 (both records — see §6) and 0247, 1268, 0202 and 3001 (both records each — see §6) now that their rosters have been merged in. Canon-guide cases
with no book dict on the site at all (4425) or only an empty coming-soon
stub or a cast with no catalyst/envoy record (3887, 4442, 0000B, 2114, 4181) are not. Case 3312 is listed on the Catalyst page only (the Grey Stone); it has no envoy record.

**Important:** the Observer/Envoy in each book is a *different individual*.
Ardwen (Sword of Valeria), the unnamed Observer (the Ledger), the Observer
at the bottom of the Golden Catacomb (the Stolen Prince War), and Vane (the
Iron Stiletto War) are four separate people — different appearance,
different disguise, different case. The Ledger's Observer has personally
logged "eleven thousand and one" cases by the time his closes; Ardwen is
specifically "Observer 000"; Vane is "the Wanderer," deployed as a hermit.
**Case 0157 breaks the delivery pattern rather than extending it:** nobody
hands its Catalyst to anyone — the Golden Catacomb is found, not given —
and its Observer is a stationary, unnamed old man seated at Level 101
(page: `observer-0157`), who hands Nairi her brother's recovered armor
without a word and apparently files the closing Custodian Diagnostic Log
himself. He has no name or number on the page; don't invent either, and
don't merge him with any other Observer.

### Book 1: *The Sword of Valeria* (Case 0000)

102 pages, published, real Google Books link in the script
(`BOOKS[0]["google_books_url"]`). Genre: Epic Fantasy · War & Military
Fiction (chosen by Claude at the author's instruction; no "suggested" label). Full synopsis is in the script and on the page —
not reproduced here for length. Ten characters: **the Boy** (protagonist,
deliberately unnamed, only epithets — one of which, "the Reckoner," is
*also* used by a completely different character in this same book, a
masked assassin — a flagged, unresolved naming collision, not an error on
this site's part), **Ardwen** (Observer 000, delivers the sword),
**Valeria** (the sword itself, written as a character), **Old Ren**
(raises the Boy), **Maren** (princess, later empress, believes in him),
**King Wendric** (fails to lift the sword, dies later still doubting his
legitimacy), **Corse** (Wendric's steward), **King Ossory** (false-flag
war conspiracy), **Cadmon** (later King of Ossory, the war's real
architect), and **the Reckoner (Assassin)** (hired to kill the Boy, spares
him). Eight scenes in chronological order (Claude's inference, not
author-confirmed) — see the script's `"scenes"` list on this book for the
exact order and captions.

### Book 2: *The Ledger of a Single Sweetness* (Case 4099)

Status: **Published**, with a confirmed Google Books link (`google_books_url`,
same field/pattern as Book 1) — no longer Coming Soon. Pages: **99**
(confirmed). Genre: **Literary Fiction &middot; Historical Fantasy &middot;
War & Military Fiction** — three real BISAC-style categories from the
author directly, not a guess, so the old single-genre `editor-note` wrapper
was dropped for this book. Cover file is literally named `Forty_Two_Entries`
by the author, which lines up exactly with the book's own core image:
**forty-two named casualties**, reconstructed one by one in the
manuscript's closing section. That "forty-two" is the actual organizing
device of the whole story — it's in the synopsis and the hook ("Forty-two
names, and the sweetness that cost them.") on purpose.

The premise: a Cultivator field agent enters a Heian-court-flavored society
disguised as a traveling confectioner and introduces a glass jar of pink
candy. The **Principal Handmaid** — the court's sole, absolute authority
on social rank — starts handing pieces out as rewards for small graces.
Receiving one turns out to be dangerous: most recipients die, are exiled,
or are executed over the course of the story, as court jealousy curdles
into an organized retaliation once the Handmaid's **Second Handmaid**,
Suzuriko, is passed over one time too many. Twenty-eight characters have
pages (26 individuals, one collective entry, and the catalyst itself):

| Slug | Name | One-line role |
|---|---|---|
| `tsuguo` | Tsuguo | Gambler; wins at dice against three ministers, becomes a target |
| `yorinaga` | Yorinaga | Falconer; dies in an "accident" after a hawk brings back a warm hare |
| `nariyuki` | Nariyuki | Poet; pushed from a balcony after a stone is deliberately swept |
| `kotone` | Kotone | 11-year attendant; executed on forged treason evidence |
| `principal-handmaid` | The Principal Handmaid | Court's sole rank-arbiter; the case's primary subject; dies in the tower fire |
| `rin` | Rin | Calligrapher; later "one of the season's casualties" |
| `michiko` | Michiko | Provincial cousin; a kindness from the capital ends her life |
| `emi` | Emi | Tutor; exiled over a resemblance in handwriting, dies in winter |
| `ai` | Ai | Court artisan; dies of an alleged fever with her partner Nozomi |
| `kaoru` | Kaoru | Twin gardener (with Fuyu); dies in the retaliatory campaign |
| `nozomi` | Nozomi | Court artisan; dies of an alleged fever with her partner Ai |
| `fuyu` | Fuyu | Twin gardener (with Kaoru); survives, grieving |
| `observer-4099` | The Observer | The Cultivator field agent running this case (see above — not Ardwen) |
| `suzuriko` | Suzuriko | Second Handmaid; architect of the retaliation; survives 31 years after |
| `nine-threads` | The Nine Threads | The retaliatory faction Suzuriko organizes — a collective entry, not one person; 5 named roles (Strategist, Forger, Poisoner, Broker, Keeper), 4 more "debts" left unnamed |
| `fujiko` | Fujiko | Court lady; a too-precise compliment gets her caught up in the reckoning |
| `tomoe` | Tomoe | Seamstress; later "one of the season's casualties" |
| `yuki` | Yuki | Lady-in-waiting; one of three rewarded for presence alone, becomes a casualty |
| `chiyo` | Chiyo | Wet-nurse; calms an infant prince, poisoned in the same porridge she made for others |
| `norikuni` | Norikuni | Court physician, advisor to the Handmaid; tries to warn her, dies of the poisoning he'd learned to diagnose |
| `the-sweets` | The Sweets | The jar of pink candy itself, treated as a character in its own right (cf. Valeria in Book 1) |
| `chika` | Chika | Lady-in-waiting; the second of the "three," rewarded for presence alone, becomes a casualty |
| `hana` | Hana | Calligraphy student, later instructor; keeps her own private ledger of bead recipients; survives |
| `sukeko` | Sukeko | Chrysanthemum expert; identifies eleven varieties in one afternoon, writes to her betrothed |
| `tadamori` | Tadamori | Kemari player; a 400-kick run earns a bead and, soon after, invented debts and a staged death |
| `obaa` | Obaa | Elderly seamstress supervisor; dressed three Handmaids before this one, becomes a casualty |
| `saemon` | Saemon | Minor scribe; a flawless sutra copy earns a bead, doesn't survive "the Harvest" |
| `nightingale` | Nightingale | Biwa player; a mourning song earns a bead, her hands are ruined in a staged "accident" |

**Hana** and **Norikuni** were the two names flagged in an earlier revision
of this file as real figures missing pages "because the author's own list
for this batch didn't include them yet." That batch has now arrived (this
revision) and both are added above — treat that flag as resolved, not as
an open item anymore.

One gap of the same kind is now open: Chika's own sheet describes her as
one of **three** ladies-in-waiting rewarded for presence and a correctly
timed smile, and Yuki's sheet shows her among the same group — but only
two of the three (Yuki, Chika) have been named and given pages so far. If
a third lady-in-waiting shows up in a future batch, add her the same way;
don't invent her in the meantime.

The book's cover file (`images/covers/4099.jpg`) already carries the same
"四十二の記 / FORTY TWO ENTRIES" calligraphy treatment as a standalone
title-card image the author has since sent separately — visually the same
piece, not a different or replacement cover. It wasn't wired in anywhere
new on this pass; there's currently no template slot on this site for a
freestanding title/divider card outside of a book cover.

Nineteen scenes now exist (the Ledger had none before this revision) — see
the script's `"scenes"` list on this book for the exact order and captions.
A few are worth flagging because they name or confirm plot mechanics not
spelled out anywhere else on the site: one scene shows a member of the
**Nine Threads** studying rows of handwriting samples labeled "Kotone"
under a heading of "SECRET INSTRUCTIONS" — direct visual confirmation of
*how* Kotone's forged treason evidence (§6 table, above) was actually
produced, not just that it existed. Another shows the Principal Handmaid
with three physical rows of beads labeled "Confirmed Dead," "Suspected
Victims," and "Unproven Names" — the clearest on-page depiction of what
"the Ledger" in the book's own title literally is. Two separate scenes
depict "the Nine Threads" — one the group itself (five women, fans raised,
plotting together) and one just their emblem (a blackened hand with nine
red threads tied to its fingertips) — kept as two distinct scene entries
rather than merged, since the manuscript batch supplied them as two
different images.

### Book 3: *The Stolen Prince War* (Case 0157)

96 pages, published, real Google Play Books link in the script
(`BOOKS[2]["google_books_url"]`) — treated as "published" on the same
basis as Book 1 (real cover, real synopsis, working purchase link, author-
confirmed page count), not as a guess. Genre: Epic Fantasy · Dungeon Fantasy · War &
Military Fiction (chosen by Claude at the author's instruction). Scene 17 of 19
(`the-weaver-falls`, file slug kept for continuity) depicts **the Nursemaid**, not
the Weaver Who Outlived Her Thread — corrected at the author's request.
Classification is confirmed, unusually: the manuscript's own
opening line reads "*Classification: Mythic Class. Archive: Cultivator
Terrarium Studies.*" — see the Cultivator-mechanic note above.

The manuscript's own title is "CASE 0157 — THE GOLDEN CATACOMB," and it
calls the war itself "the War of the Stolen Prince" in-text; the cover art
and the author both use "The Stolen Prince War," which is what's live on
the site. Both refer to the same book — not a title change mid-project,
just two names for the same thing (this is also why the source manuscript
file is named `Case_0157_The_Golden_Catacomb-FINAL.md` rather than
matching the cover).

The premise: a debt-poor kingdom, Ashkevar, finds a hundred-level dungeon
(the Catalyst, delivered as a discovery rather than handed to anyone) on a
hillside above the town of Har-Peleg. A neighboring highland kingdom,
Vantashen, sends its own delvers down — including a prince, Vartaz. Vartaz
dies when two rival parties collide in a guarded hall (the Ember Judge's
chamber, Level 40) and the room's own grace-count mechanism — built to
clear six fighters, not judge between two kingdoms — triggers on
schedule. Vantashen's king, Torvash, chooses war anyway, deliberately
pushed there by his son's own tutor, the hierarch Doreth, who tells
himself he's building the dead boy a monument rather than a lie. Three
years of war end in a negotiated "White Peace" and a dynastic marriage
(Nairi of Vantashen to Boaz of Ashkevar) that quietly unites both crowns.
Years later, Nairi leads twelve delvers — including Vahan and a hired
porter, Peled — back down to Level 101, where the Observer (the dungeon's
builder, a Cultivator field agent presenting as an ordinary old man) hands
her Vartaz's recovered, fire-damaged armor without explanation: literal
proof the death was mechanical, not martial. She chooses not to correct
the official record anyway.

**Previously flagged, now resolved:** an earlier pass on this book noted
that Vartaz, Doreth, Nairi, Ezra, Netzer, Berel, Shira, Tamir, Amitai, the
Ember Judge, the Widow (of the Tenth Hall), and the Weaver Who Outlived
Her Thread were all confirmed in the manuscript but had no art and
weren't on the site. A second batch of 18 sheets has since arrived
covering essentially every named figure and guardian left in the
manuscript, including several this file hadn't even surfaced yet (Boaz,
the Observer, the Hundred-Handed Reckoner, the Nursemaid, the Level 71
Guardian). All 18 are now on the site. Treat that flag as resolved the
same way Book 2's Hana/Norikuni gap was — if a *new* named figure shows up
in a future batch, add them the same way; don't invent one in the
meantime.

Thirty-five characters have pages now, covering the full cast the author
has sent art for. In addition to the seventeen from the first pass
(Hovan, Tirtzah, Vahan, Oren, the White Draught, Yudith, the Golden
Catacomb, the Magistrate of Empty Chairs, Sentinel of Dust, Elad, Vasak,
Torvash, Doron, the Multitude, Araxi, Ammiel, the Tide That Forgot the
Sea), the second batch added: **Peled** (porter, Nairi's Level 101
expedition), **the Weaver Who Outlived Her Thread** (Level 85 guardian,
paired with the Widow), **Doreth** (Hierarch of Solan, Vartaz's tutor and
the war's real architect), **the Ember Judge** (Level 40 guardian, kills
Vartaz), **the Hundred-Handed Reckoner** (Level 100, the last guardian
before 101), **the Widow of the Tenth Hall** (Level 10 guardian —
formal name for the guardian Chapter 4, "The Widow Who Would Not Be
Buried," is about), **the Nursemaid** (Level 54 guardian, guards the
approach to the heat-hallucination anomaly at 55), **Vartaz** (Prince of
Vantashen, Torvash's son), **Tamir** (founding five, breaks the first
guardian's arm with a mattock), **Boaz** (King Ammiel's second grandson,
later Nairi's husband and co-ruler), **the Observer** (slug
`observer-0157` — the Cultivator field agent who built and runs the
Catacomb; disambiguated from Book 2's `observer-4099` the same way),
**Berel** (founding five, proposes the first expedition, owns the "old
ruins kept old gold" line — see correction below), **Level 71 Guardian**
(a chorus of screaming carved faces; no fancier in-manuscript name was
given, so none was invented), **Netzer** (the shepherd who finds the
entrance), **Ezra** (Tirtzah's student, the guild's foremost theorist),
**Shira** (founding five, later captain, present at both the Widow's
discovery and Vartaz's death), **Nairi** (Vartaz's sister, later sole
ruler of both kingdoms), and **Amitai** (the court scribe who records
Nairi's account). Nineteen scenes were added in a later pass — see the
script's `"scenes"` list on this book for the exact order and captions, and
§7 for how they're ordered.

Quick reference — all 35 (the first 17 in the order they were added, then the
second batch; one-line roles are the site's own teasers):

| Slug | Name | One-line role |
|---|---|---|
| `hovan` | Hovan | Vantashen levy soldier; killed at a river crossing by a panicked shot |
| `tirtzah` | Tirtzah | Guild guide; dies testing her student Ezra's theory about a guarded hall |
| `vahan` | Vahan | Vantashen guard captain, Torvash's old captain; one of Nairi's twelve on the Level 101 expedition; shown a dead sister's face by the cold-corridor anomaly |
| `oren` | Oren | Delving captain; dies sealing Har-Peleg's wall breach with the fire that saves it |
| `the-white-draught` | The White Draught | The dungeon's rare healing vial, treated as its own entry |
| `yudith` | Yudith | Keeper of the Vigil of Ardwen; objects to the dungeon on doctrinal grounds, proven right too late |
| `the-golden-catacomb` | The Golden Catacomb | The Catalyst itself — the hundred-level structure, treated as a character (cf. Valeria, the Sweets) |
| `the-magistrate-of-empty-chairs` | The Magistrate of Empty Chairs | Guardian, Level 65 — a courtroom that refills with copies of defeated guardians |
| `sentinel-of-dust` | Sentinel of Dust | Guardian, Level 5 — the dungeon's first named guardian, kills Doron |
| `elad` | Elad | Har-Peleg baker's apprentice; kills Hovan by accident, learns his name 11 years later |
| `vasak` | Vasak | Vantashen general/councilor; argued against the war for a year and was right |
| `torvash` | Torvash | King of Vantashen; grief over his son's death drives him to war, abdicates after |
| `doron` | Doron | Founding Five delver; survives the founding party's first guardian but dies to the Sentinel of Dust on Level 5 |
| `the-multitude` | The Multitude | Guardian anomaly, appears off the normal every-fifth-level pattern |
| `araxi` | Araxi | Miller's daughter, engaged to Hovan the night before he's mustered |
| `ammiel` | Ammiel | King of Ashkevar; manages the diplomatic fallout, elevates his grandson Boaz to heir |
| `the-tide-that-forgot-the-sea` | The Tide That Forgot the Sea | Guardian, Level 20 — an environmental flood guardian, no body or source |
| `peled` | Peled | A porter hired to carry what the rest of the party can't — and to complain about it with real eloquence. |
| `the-weaver-who-outlived-her-thread` | The Weaver Who Outlived Her Thread | A guardian who weaves a single chamber-spanning thread before combat begins — and it doesn't break until you do. |
| `doreth` | Doreth | Prince Vartaz's tutor of eleven years, who turns his own grief for the boy into a war he tells himself is a monument. |
| `the-ember-judge` | The Ember Judge | The guardian whose floor-vent mechanism, triggered by two overlapping parties, kills Prince Vartaz. |
| `the-hundred-handed-reckoner` | The Hundred-Handed Reckoner | Not a being. A ledger made flesh, armed with a stylus, a scale, a blade, and a tally plate. |
| `the-widow-of-the-tenth-hall` | The Widow of the Tenth Hall | A veiled guardian who weeps a corrosive mist when struck — and turns out to be no widow at all. |
| `the-nursemaid` | The Nursemaid | A gentle, maternal guardian whose anatomy grows steadily, deliberately wrong the longer you look at it. |
| `vartaz` | Vartaz | A prince who travels to Ashkevar in disguise to prove himself — and dies to a mechanism, not a rival. |
| `tamir` | Tamir | A farmhand who breaks the dungeon's first skeleton apart with nothing but his own mattock. |
| `boaz` | Boaz | A coppersmith's apprentice turned second-in-line heir, who reads every clause twice before he'll sign it. |
| `observer-0157` | The Observer | The old man at the bottom of the hole, who built every level of it and remembers everything anyone ever left behind. |
| `berel` | Berel | The one who first says the doorway is worth opening — and spends the rest of his life letting the legends grow. |
| `level-71-guardian` | Level 71 Guardian | Dozens of carved stone faces, all screaming in perfect silence, all at once. |
| `netzer` | Netzer | A shepherd who goes looking for free firewood to pay a debt, and finds a hundred-level dungeon instead. |
| `ezra` | Ezra | The guild's foremost theorist of the dungeon, who never again tests an unproven idea on anyone but himself. |
| `shira` | Shira | Present at the founding, present at the Widow's discovery, present at Vartaz's death — and the one who mentors Nairi. |
| `nairi` | Nairi | Vartaz's own sister, who eventually holds the literal proof of how he died in her own two hands — and says nothing. |
| `amitai` | Amitai | The literal-minded scribe trusted to record Nairi's account — who can't quite leave a silence unexplained. |

**Two corrections made to the first batch once the second batch arrived:**
Doron's reference sheet had included the line "carries the guilt for
eleven years before learning the dead man's name," which contradicted his
own confirmed death at Level 5 and duplicated Elad's arc almost verbatim —
flagged rather than used the first time. Berel's own sheet (second batch)
directly attributes "Old ruins kept old gold" to himself, with the
manuscript agreeing, which confirms that line was never Doron's to begin
with; it's been moved to Berel's entry and dropped from Doron's (now
`"quote": None`). Separately, the manuscript is explicit that **Tamir**,
not Doron, lands the founding party's one real blow (breaking the first
skeleton's arm with a farm mattock) — Doron's bio no longer claims a
"first blow" that was never his. Both fixes are content corrections, not
just flags; no further action needed unless the author disagrees.

### Book 4: *The Iron Stiletto War* (Case 4417)

Status: **Published**, with a Google Books link supplied by the author
(`google_books_url` on this book's dict, `BOOKS[3]`) — wired in without
being opened, since Google blocks automated fetches, so it's worth one
click to confirm it lands on the right book. Pages: **109** (author-confirmed). Genre: Epic Fantasy · Political
Intrigue · War & Military Fiction (chosen by Claude at the author's
instruction; no "suggested" label).

The premise: **Vane** ("the Wanderer"), a Cultivator field agent disguised
as a hermit, delivers a pair of indestructible chrome stiletto heels to
**Queen Aurelia** of Solis as Case 4417 — inside the Mundane Class range (4000–4999),
a second data point for that range alongside Case 4099. Aurelia
wears them to the Great Concord; **Duchess Beatrice** of Ironhold is
publicly humiliated by them and refuses to let it go. What starts as
wounded vanity escalates into a full war between Solis and Ironhold: the
Order of the Pale Cloth (High Cleric **Ambrose**) declares the heels
heretical, **Baron Corvin** plays both sides for his own gain while
extracting intelligence from **Isolde** (wife of peace-favoring **Lord
Fenric**), the siege reaches Solis, and **Duke Aldous** is killed by
Aurelia's own heel in the Great Hall. Aurelia is deposed shortly after.
Chancellor **Wren** — who has Corvin quietly poisoned once his scheming is
proven — ends up ruling both crowns for eleven years afterward, and the
novel is partly framed as his own private, unburned letters looking back
on it. Thirteen characters have pages: **Osric** (Ironhold's steward),
**Wren**, **Ophelia** (Aurelia's messenger), **Iset** (Beatrice's
spymaster), **Fenric**, **Beatrice**, **Corvin**, **Aldous**, **Vane**,
**Isolde**, **Ballard** (Solis's army commander), **Ambrose**, and
**Aurelia**. Nineteen more were added on 2026-11-25 (32 in all; see the §3 update of that date).

The chrome heels were first filed only as a scene (`the-chrome-heels`, the dais painting), because
the first batch had no character-sheet portrait of them. **On 2026-11-29 the author sent the sheet, "The Chrome
Stiletto Heels (The Catalyst)", and the heels became subject `the-chrome-heels`**, with the Great Concord as
`the-great-concord` (see the §3 update of that date); the scene stays and links to the subject. 44 subjects now
have pages; only Colm and Halric from the package lack sheets.

Eleven scenes exist, all in a distinct thick, palette-knife painterly
style that's different from the 13 watercolor character sheets: the
original four were Vane delivering the heels, the heels alone on a dais,
Corvin and Isolde by a fireplace, and Ophelia delivering Aurelia's refusal
to Beatrice; the latest merge (§8) added seven more that master had been
missing — Vane alone by candlelight, Aurelia at the Great Concord, Aurelia
crossing the hall, Aurelia enthroned, Corvin presenting Isolde with dyed
silks, Ophelia glancing back down a corridor, and Beatrice's prison visit
to the deposed Aurelia. Scene order and captions for the original four are
Claude's inference from the art plus the manuscript's own outline and
chapter titles, not author-confirmed; the later seven were taken exactly
as the SLAVE-4417 staging copy had them, interleaved into the existing
sequence rather than re-derived. The manuscript itself (a complete,
"Revision 4 (Final)" draft) was read only for these facts — it hasn't had
any editorial/proofreading pass.

### Book 5: *The Vessel of the Betrayed Host* (Case 4420)

**Renamed from *The Thermal Vessel War*, at the author's request.** The old
title survives nowhere on the site or in this script — every reference
(title field, the inline `<em>` mention inside the synopsis, nav/roster/
cast-wall auto-links) now reads *The Vessel of the Betrayed Host*, which
was already the in-story name the synopsis gives the relic once Yvaine
cases it in silver ("renamed the Vessel of the Betrayed Host"). The book's
own title now simply matches the object's own in-fiction name, the same
way *The Vessel of Unmediated Grace* (Case 4555) is object-named rather
than war-named. Don't reintroduce the old title from memory.

Status: **Published**, with a Google Books link supplied in the
SLAVE-4420 staging copy (`google_books_url` on `BOOKS[4]`) — wired in
without being opened, same caveat as Book 4's. Pages/genre are still that
copy's own unconfirmed estimate (`~123` pages, suggested genre, both
still carrying the `editor-note` span) — unlike Books 1–4, nobody had
confirmed these for real yet. **Superseded 2026-10-17: the author gave 130 pages and the genre
*Fiction / Fantasy / Epic*, and both now stand without the `editor-note` span.**

The premise: House Skarth has carried one steel flask for four centuries
without asking where it came from — family legend says it came down from
the dragon who keeps Mount Skahr, and it never lets its contents go cold.
When **Duke Maros**, humiliated by a rival's gift of a stag's head, drags
a royal hunt two hundred miles into the northern tundra to answer it,
**Baron Kaelen** of House Skarth joins on guest-right alone. Eleven nights
in, starving and out of other food, Kaelen finally opens the flask to
feed the King — the broth hits the cold air as a white cloud, and **Sir
Corvus**, a royal guard still reliving a spore-cave that nearly killed him
eleven months earlier, kills Kaelen on reflex before the cup arrives. The
Crown's own account is accurate in every clause and never mentions broth;
House Skarth reads it as a signed confession. Kaelen's twin, **Yvaine**,
cuts her hair, takes his mail, climbs the mountain for a blessing, and
leads the northern clans south with the flask — now cased in silver and
renamed the Vessel of the Betrayed Host — at the front of the column.
**Duke Vane** of the Southern March (a different man from Book 4's Vane
the Wanderer; the bio flags this explicitly, and the site file uses the
`vane-4420` slug to keep the two pages apart) sells a broken Maros his
rescue at ruinous cost, hires the thief **Soren** to steal the relic back,
and dies never understanding what he actually fought over. No southern
chronicle will name the war honestly; it comes down in the histories as
the Great Winter Pestilence. Seven characters had pages at first: **Kaelen**,
**Yvaine**, **Maros**, **Corvus**, **Vane** (`vane-4420`), **Soren**, and
the Envoy, **Observer 814**; the 2026-12-01 update (§3) added 18 more,
including the flask itself as **The Thermal Vessel**, and redrew Soren.

Like the chrome heels in Book 4, the flask itself has no dedicated
character page — the roster thumbnail on the Catalyst lore page points at
a scene image (`soren-with-the-flask`) instead, the same pattern, for the
same reason (no standalone portrait of the object came with this batch).
`BOOKS[4]`'s `catalyst`/`envoy` summary dicts didn't exist yet in the
SLAVE-4420 copy — that field was added to master's schema after this
staging copy forked — so both were written fresh during the merge:
catalyst **The Steel Flask** (Mundane Class, matching Case 4099 and Case
4417 in that range) and envoy **Observer 814**, &ldquo;the
Dragon-Speaker,&rdquo; so Book 5 doesn't silently drop out of either
roster (see below, &ldquo;Rosters&rdquo;). Seventeen scenes exist, in the
same palette-knife painterly style as Book 4's; order and captions came
from the SLAVE-4420 copy as authored and were not independently
re-verified against a manuscript by this session.

### Books with a roster but no synopsis yet: 0188 and 2140

Two more `BOOKS` entries now carry a full cast even though `status` is
still `["coming-soon"]` — don't read "coming-soon" as "no content." 0188
has a real synopsis with estimated page count and suggested genre; 2140
still has the bare `EDITOR_*` placeholders for all three. Don't flip
either to `published` without the author confirming the details first.

**Case 0188, *The Songs Never Mention the Cats*.** Merged in from a
staging copy (SLAVE-0188) that forked from master and filled in a full
synopsis, a 12-character cast, a 12-scene gallery, and both a `catalyst`
(**The Eternal-Grief Lily**, Mythic Class) and `envoy` (**Somadatta**,
Envoy Archetype 03) record — so, unusually for a coming-soon book, it
already carries a real synopsis and both roster records. Its `~40` pages
and suggested genre are the staging copy's own unconfirmed values, with
the same `editor-note` spans Book 5 has, and the status tag is still
coming-soon. Cast: Dharmasena, Chandralekha,
Haridasa, Somadatta, the Eternal-Grief Lily, Vaidyanatha, Kamalini, Dhumra
(Kamalini's cat), Govinda, Bhadraka, Dhanapala, Ravisena.

**Case 2140, *The Third Grain*.** Merged in from a separate staging copy
(SLAVE-2140) that added a 15-character cast only — `pages`, `genre`, and
`synopsis_html` are still the bare `EDITOR_*` placeholders, unlike 0188.
Cast: Garibald, Observer 419, Teudis, Garibald's Mother, Landulf, Gisela,
Ansfrid, Grimoald, Gisulf, Grimoald's Father, Grimoald's Wife, Adelrada,
Vitalis, Ranulf, the Eldest Witness of the Writ. The staging copy had no
`envoy`/`catalyst` records either (it forked before this schema field
existed on stub books, the same gap Book 5 had — see §8); an `envoy`
record for **Observer 419** ("Itinerant Clockmaker") was written fresh
during the merge, from his own character bio, so 2140 isn't silently
absent from `lore/cultivator.html`. **No `catalyst` record was added** —
the precision bearing itself has no character portrait and no scene image
to point a roster thumbnail at (2140's `scenes` list is still empty), so
inventing one would mean a broken `<img>` on the Catalyst lore page. Add
it once real art exists for the bearing itself or a scene depicting it.

### Book: *The Listening Water* (Case 3115)

Status: **Coming soon** — not yet published. This pass added only the
character roster (24 pages, plus fresh `catalyst`/`envoy` summary dicts)
from a batch called `WEB CHANGE 3`, which included 24 character-sheet
portraits and the complete manuscript (used for context only, per the
author's own instruction: &ldquo;add 3115 char, i include the manuscript
draft for context&rdquo;). `pages`, `genre`, `synopsis_html`, and `status`
are untouched and still the `EDITOR_*` placeholders; no scene art has
arrived yet either. (Note: this file has no dedicated write-up for Book
6, Case 4555, *The Vessel of Unmediated Grace* — it was merged in a
session that didn't update this doc. Its data is complete and live on the
site; only this handoff's own notes are behind. Worth a future pass
filling that gap in separately.)

The premise, reconstructed from the manuscript for this write-up (not
author-confirmed as final jacket copy): the Threefold Crown faith's
Father's Reckoning makes whoever a ceremony declares a father to be the
*legal* father, regardless of blood — precedent: the **Duke of Yanshui's
Third Son** inherits over two blood cousins. King **Huairen** of Qinghe
is 79 and dying, slowly poisoned by his own Queen's steward, **Cao**, on
Chancellor **Jian**'s orders. Nine years earlier, Queen **Meilan** had an
affair with the King's own half-brother, **Huaiyu** (March-Lord of
Beiyan); their son, Prince Jiyun, was sealed to the throne as Huairen's
own by **Warden Peizhi**'s Reckoning. The whole plot turns on a
Cultivator Catalyst: **the Listening Water**, a stoppered bottle of 5
sips smuggled into Qinghe as ordinary trade stock by **Observer 471**
(&ldquo;the Salt-Root Woman&rdquo;), sold on by **the Under-Steward** of
the palace kitchens. A sip grants 15 minutes of a nearby animal's own
perception. Maid **Suyin** drinks one by accident via the Queen's caged
finch and learns the truth about Jiyun's parentage; she's found dead days
later (**the Kitchen Boy** finds the body; **the Physician**, deliberately
not **Mingxuan**, rules it an accidental fall) after court poet
**Yancheng** unwittingly tips off the household through his beloved
**Chunhui**. Mingxuan (the King's own alchemist) becomes the story's
investigator, eventually using the Water himself, tracing the King's
poisoning through the King's own lapdog **Xiaobao**'s fear of Cao's step,
and getting smuggled out of Jinlu by chamberlain **Duan** once Jian
recasts his own investigation as a coup. War follows Huairen's death;
General **Zhuo** shelters the loyalists at Wanling, his own standing
order gets Yancheng killed by young officer **Rao** (who confesses to
Mingxuan 11 months later), and Huaiyu himself dies at the Shuang ford,
shot by **the Soldier Who Killed Huaiyu**, never knowing the boy he was
fighting over was his own son. It ends on the Jinlu Concord, and an
epilogue beat decades later: **the Scribe's Apprentice** asks an old
Mingxuan the one true question anyone in Qinghe ever asks him outright,
and neither of them writes down his answer.

Twenty-four characters have pages, added in this one batch: **Huairen**,
**Meilan**, **Huaiyu**, **the Listening Water** (the Catalyst, treated as
a character per The Sweets' precedent), **Suyin**, **Mingxuan**, **Cao**,
**Duan**, **Jian**, **Peizhi**, **Yancheng**, **Chunhui**, **the
Physician**, **the Kitchen Boy**, **the Custodian** (Cultivator oversight
staff — distinct from a field Envoy, no disguise or ground presence, just
audits terrarium records), **Zhuo**, **Rao**, **the Soldier Who Killed
Huaiyu**, **the Herald** (`the-herald`), **the Under-Steward**, **the
Scribe's Apprentice** (`the-scribes-apprentice`), **Duke of Yanshui's
Third Son** (`yanshuis-third-son`), **Xiaobao**, and the Envoy, **Observer
471** (`observer-471`). No slug collisions with the existing 132
characters, so none needed disambiguation. Cultivator and Catalyst lore
prose each picked up one new line for this data point, the same way Case
4420's did.

The reference-sheet art for this batch is a different in-house style from
earlier books' character portraits: each sheet is itself a dense, labeled
design document (name, role, age, a physical-traits list, an in-world
quote where the author chose to give one, small captioned story-moment
vignettes), not just a single portrait plus a detail crop. Nothing about
the schema needed to change for it — full/thumb images are still a
straight proportional resize of the whole sheet (980w / 320w, same as
every other character), and the `alt` text template (&ldquo;Character
reference sheet for %s&rdquo;) turns out to describe this whole site's
character art exactly, not just this batch's.

### Book: *The Heavenly Thunder-Serpent* (Case 4438)

Status: **Published** (Google Books). Added straight into master (no staging
copy) from a batch containing the cover, the complete manuscript
(`Case_4438_The_Heavenly_Thunder-Serpent_2026-09-14_1215PM_GMT_7_FINAL.md`), a
zip of 19 character reference sheets and 15 scene paintings, and the Google
Books link `https://play.google.com/store/books/details?id=hRoSEgAAQBAJ`
(not opened by an AI: Google blocks automated fetches, the same gap as the
4417 and 4420 links). **`pages` was the `EDITOR_PAGES` placeholder when first merged; the author has since given it as 82** (Oct 2026 update) &mdash;
the Google page itself still could not be read. Genre
(*Historical Fantasy &middot; Political Intrigue &middot; Tragedy*) is Claude's call
(§8). The synopsis, character bios and scene captions were written from the
manuscript and the sheets; they are not author-confirmed jacket copy.

The premise: a fisherman, **Ren Duo**, is shocked by something black under a
fallen lintel in the flooded ruins below Nine Bends and does the honest
thing &mdash; tells the magistrate. The Yan court takes the creature alive (six
men drown securing the transport), the Chief Alchemist **Zhou Xuan** names its
water the Nectar of the Thunder Dao, and court Reckoner **Mei Suwen** keeps the
only accurate ledger of its discharge intervals. The **Yongkang Emperor**,
raised on a prophecy that Heaven owes him a debt, enters the water in full
ceremonial armor at the Solstice Trial and dies; his son **Prince Yue**, the
one man who understood Mei Suwen's numbers, turns the Second Trial into a
purge &mdash; twelve ranking officials enter the basin, eleven die, the eleventh
man to enter survives because the eel has nothing left. A southern warlord,
**Du Heng**, takes Yujing, has the basin filled with stone, and the chronicles
record that the Fetus of the Chaos Epoch departed the world of its own accord.
The Cultivator's own log: Case Study 4,438, Mundane Class, **Elder Peng**
(Observer 403) having entered the unauthorized phrase &ldquo;rounding error&rdquo;
eleven times.

Nineteen characters have pages, in this order (the first six feed the
homepage cast wall): `mei-suwen`, `yue`, `yongkang-emperor`, `ren-duo`,
`the-heavenly-thunder-serpent` (the Catalyst, treated as a character per the
Listening Water precedent), `elder-peng` (the Envoy), `wan-er`, `sun-lin`,
`kang-yi`, `zhou-xuan`, `fu-baishi`, `physician-kao`, `zheng-kui`,
`meng-kuo`, `pei-rong`, `du-heng`, `master-bai`, `zhuo-sheng`, `yun-wei`. No
slug collisions with the existing 156. Fifteen scenes, in story order (first
`the-net-meets-the-serpent`, last `the-teahouse`); the homepage scene band
gets the eighth entry `the-solstice-ascension`. Catalyst record: the eel
(Mundane Class), pointing at its character page; Envoy record: Observer 403
(&ldquo;the Hermit of Nine Bends&rdquo;), pointing at Elder Peng's page. Cultivator
and Catalyst lore prose each picked up one new line, as with 4420 and 3115.

Judgment calls worth knowing: (1) **Kang Yi's sheet contradicts itself** &mdash;
it says both &ldquo;25 years of service&rdquo; and &ldquo;nineteen years,&rdquo; and lists
&ldquo;25 years old&rdquo;; the manuscript says nineteen, so the page says nineteen and
gives no age. (2) **Observer 403** and the **141 local years** come from
Elder Peng's sheet only; the manuscript never numbers him. Master Bai's age
(66), the name &ldquo;Heaven-Shattering Thunder Strike&rdquo; and Pei Rong's being the
*second* to enter the water likewise come from the sheets. (3) One scene
(`the-eleventh-entrant`) shows an unnamed man standing unharmed in the basin;
it is captioned as the survivor of the Second Trial from the image alone &mdash;
change the caption if the author meant someone else. (4) &ldquo;The Reckoner&rdquo; is
Mei Suwen's title here, a third use alongside the Boy's epithet and the
assassin's contract-name in Case 0000 (see that book's naming-collision note
above); they are different characters, and no slug collides. (5) The canon
guide lists a **Case 0333 &ldquo;Thunder-Serpent Eel&rdquo; (Mythic Class)**; this
manuscript is **Case 4438, Mundane Class** and never mentions 0333, so the
site follows the manuscript. Whether they are the same story is the author's
call.

Images: cover 900w; character sheets 980w / 320w thumb; scenes 1000px long
edge / 450px grid &mdash; the same specs as every other book. The Case 4420 cover
was replaced in the same pass (new file, same name `4420.jpg`, same 900x1350).

### Book: *The Purging of Charsianon* (Case 0156)

Status: **Coming soon** (awaiting release; the author's word was &ldquo;not published&rdquo;). Added
straight into master from a batch of: the cover (`0156_0_5x.jpg`, titled **The Purging of
Charsianon**, tagline &ldquo;Ledger. Unhastening. Reconstruction. Arithmetic. Filed.&rdquo;),
26 character reference sheets, 14 scene paintings, and the manuscript
`Case_0156_The_Vault_of_the_Carbon_Echo_2026-10-01_0444AM_GMT_7.md` (revision 3, about 14,700
words), which arrived in a follow-up message. **`pages`, `genre` and `synopsis_html` are
untouched `EDITOR_*` placeholders** (the 3115 precedent: manuscript used for context only).

**Title:** the site follows the cover, *The Purging of Charsianon*. The manuscript's own title is
*The Vault of the Carbon Echo*, and the manuscript's epilogue says the surviving chronicles
remember the affair as &ldquo;the Purging of Charsianon&rdquo; &mdash; so the cover title is the in-world
chronicle name. (Same pattern as 0000B, whose cover title differs from its manuscript's.) If the
author would rather have *The Vault of the Carbon Echo* as the site title, it is one string in the `0156` dict.

The premise, from the manuscript (not author-confirmed jacket copy): a goatherd, **Georgios**,
chasing a nanny goat, leans across the threshold of a buried, dormant bio-reconstruction beacon
under Hemiakmon Ridge (**the Carbon Echo**; Mythic Class, 0000 Series) and notices nothing. Six
years on, its containment faults climb (13, 21, 34, 55, 89) and the valley hears a keening it calls a
demon. **Lord Bardas** of Charsianon, who hears an unbalanced ledger rather than a ghost story,
rides up with twelve knights; the chamber takes a full accounting of all thirteen, discards the
originals, and returns exact copies, flawless in everything measurable and flattened in affect. Bardas
forgives debts, loses all use for favor and fear, and becomes perfectly, unbearably just. His wife
**Theodora** is the first to name the absence. **Keeper Photios** of the Dorylaion Vigil names it the
Doctrine of the Stolen Vessel (and wants the tithes of Charsianon's own House of Vigil back),
**Lord Leo** supplies a forty-acre grudge and a speech, **Lord Constantine** and **Lady Anastasia**
join for fishing rights and a marriage, and the mercenary **Melias** commands 1,100 spears and 400
horse. Bardas does the arithmetic and walks out of his own gate unarmed with the Twelve; all thirteen
are executed, Bardas last by **Loukas**, who asks for last words and is given a lecture on the
blade's metallurgy. The resulting panic burns the countryside. The Custodian's log (the **Quiet One**,
a child-shaped Observer who has watched four generations and may only record) flags Bardas's
voluntary self-termination as a calculation no standing model predicted.

Twenty-six characters have pages, in this order (the first six feed the homepage cast wall and are
the case's principals): `bardas`, `theodora`, `the-carbon-echo` (the Catalyst, treated as a
character per The Sweets' precedent), `the-quiet-one` (the Envoy), `keeper-photios`, `lord-leo`,
`kyr-symeon`, `kyr-niketas`, `kyr-andronikos`, `loukas`, `melias`, `brother-ignatios`,
`georgios`, `petros`, `basileios`, `artavasdos`, `marina`, `zoe`, `stephanos`, `ioannes`,
`theoktistos`, `kassia`, `isidoros`, `lord-constantine`, `lady-anastasia`, `ardwen-0156`. Fourteen
scenes in story order (first `the-goatherd-and-the-fissure`, last `the-burning`). Catalyst record:
the Carbon Echo (&ldquo;Mythic Class&rdquo;, which also makes 0000 and 0157 its automatic related cases);
Envoy record: the Quiet One (&ldquo;Custodian Observer&rdquo;, no observer number given anywhere).
Cultivator and Catalyst lore prose each picked up one new line, and the Faith of Ardwen's
`appears_html` gained a sentence naming 0156, so the faith-sharing logic now relates it to 0000 and 0157.

Judgment calls worth knowing: (1) **`ardwen` was taken** (Case 0000's Observer 000), so this goddess is
`ardwen-0156`; her page links back to the 0000 page. Her sheet is *traditional iconography* (crown, tear,
white lily, &ldquo;Mother of Mercy&rdquo;) while the manuscript says Houses of Vigil are unadorned by any
image; the page reports both and does not reconcile them. (2) **Photios**: the sheet says *Bishop of
Dorylaion*, but manuscript revision 2 deliberately changed bishop to **Keeper** (Ardwen-world
vocabulary), so the page says Keeper and the slug is `keeper-photios`. (3) The Carbon Echo's
sheet says &ldquo;memory rewritten&rdquo;; the manuscript says memory was copied faithfully in everything
measurable. The page uses the manuscript and quotes only the sheet's limbic-resonance / affect notes.
(4) The analyst note in the Archival Log calls its subject &ldquo;Subject B. (primary reconstruction)&rdquo;;
Bardas's page treats that as him, which is an inference. (5) **Scene captions are written from the
images and the manuscript.** `the-valley-listens` is the vaguest (a night village under a swirling sky
beside the ridge); `the-chamber-takes-its-count` shows thirteen figures before a column of light in a
crystalline hall, captioned as the chamber scene rather than the undercroft council; `a-justice-without-warmth`
is captioned from chapter 8 (Bardas reviewing judgments). Change any that miss. (6) Isidoros's &ldquo;ages
unusually slowly&rdquo; is from his sheet only; the manuscript only has a villager wondering about him once.

Images: cover 900x1350; character sheets 980w / 320w thumb; scenes 1000px long edge / 450px grid &mdash;
the same specs as every other book.

### Book: *The Decree of Luminescence* (Case 2365)

Status: **Published** (2026-10-10), with `pages` "88" and a Google Play Books link
(`https://play.google.com/store/books/details?id=spIXEgAAQBAJ`; the link has not been opened by an AI),
both sent by the author in chat, which is the confirmation to publish. It was merged into `main` as
coming-soon on 2026-10-09 via pull request #1. **`synopsis_html` was written on 2026-10-12** (three
paragraphs, in the house style of the other published cases, drafted by Claude from manuscript revision 3
at the author's request; it is not author-confirmed jacket copy, so the author may want to rewrite it).
**`genre` is still an `EDITOR_*` placeholder**, so the page shows an empty genre spot until the author sends it. Built on
branch `case-2365-stub` from: the cover
(`images/covers/2365.jpg`, tagline "Ash. Roll. Residue. Append. Nil."), 24 character reference
sheets (two batches), 15 scene paintings, and the manuscript
`Case_2365_The_Decree_of_Luminescence_Final.md` (revision 3). **`genre` and
`synopsis_html` were originally left as untouched `EDITOR_*` placeholders** (the 0156 / 3115 precedent: the manuscript
was used for the bios and captions only); the synopsis was filled in later, as noted above, and the author gave the genre on 2026-10-17 (*Fiction / Fantasy / Historical*). The case was first committed as a cover-only stub, then
filled in.

The premise, from the manuscript (not author-confirmed jacket copy): Vallombra, a terraced kingdom
that rules by arithmetic and keeps the Concord of the Year (the sky shows up on the dates in the
Table), is buried in ash when the Ashduct hills breathe. Its Reckoner, **Severin**, extends the
year's grace from three days to a season and, on the morning of the third spring's First Furrow,
states a false figure: the sun will stand over the Round at the sixth hour. He is **Observer 117**,
Custodian of record for a dormant aperture unit (**the Round-Bed**) beneath the tower; he activates
it and the ash parts in a hard-edged column, the Standing Noon, held open for 421 days. His senior
apprentice **Piero** compiles the Roll of the Lit, from which a copyist's guttering lamp drops 311
names of the Saltway Quarter. Hungry Verrenhal marches south under **Sigrid** (the Staff-Keeper, who
says on the first day that the light has an edge, so someone is holding it); a herald's mistranslation
of "the low hour" sends four thousand uncovered northerners across the line into noon, and the
wardens of **Rufio**'s Edge loose for eleven minutes (2,304 dead, six of the Order). **Faustin**
the king dies of the soup he ladles. **Marcello** finds the omitted column and the forged names, and
he and Piero vow to correct it in the open on the day **Livia** is twenty-one, a promise deferred for
three centuries. Piero's scaffold hardens into the Decree of Luminescence, Vallombra becomes
Illumaria, and the Order writes one word, *Nil*, every evening. The Corps' closing audit files it all.
It is the founding of the faith that the lore page and Case 4555 already describe.

Twenty-four characters have pages, in this order (the first six feed the homepage cast wall and are the
case's principals, a first pass): `piero`, `severin` (the Envoy), `marcello`, `livia`, `faustin`,
`sigrid`, then `arne`, `ragnvald`, `fulvio`, `rufio`, `nardo`, `costanza`, `aldo`, `lino`, `nina`,
`tito`, `the-goldsmith`, `anselmo`, `the-granary-physician`, `the-tanners-widow`, `the-nameless-girl`,
`the-senior-clerk-of-the-hall`, `the-interpreter`, `the-herald-2365`. Fifteen scenes in story order:
`the-share-breaks`, `the-standing-noon-opens`, `the-crowds-come-to-the-light`, `piero-reads-the-gold`,
`the-reckoner-is-taken-up`, `the-lamp-that-guttered`, `the-host-crosses-the-pass`,
`sigrid-reads-the-edge`, `the-parley-at-the-saltway-gate`, `the-blinding`, `the-king-ladles-the-soup`,
`marcello-reconciles-the-roll`, `the-child-queen-is-crowned`, `the-grand-basilica`,
`the-first-judgment`. Roster records: Catalyst **The Round-Bed**, Envoy **Observer 117** ("the
Reckoner", page `severin`). Cultivator and Catalyst lore prose each picked up one sentence; the Decree
of Luminescence `appears_html` now names this case, so the faith-sharing logic relates 2365 and 4555.

Judgment calls worth knowing: (1) **The Catalyst has no character sheet**, so its roster row links to
the case page and borrows a scene image (`the-standing-noon-opens-grid.jpg`), the same way Case 4417's
chrome heels do. The name is the manuscript's own designation ("the Round-bed", Interlude II). Its
`meta` reads "Atmospheric aperture unit" because the manuscript gives no Class for 2365 (only the
number, 2,365); don't invent one. If a sheet arrives, add a `the-round-bed` character page and repoint
the record. (2) **`the-herald-2365`**: `the-herald` is Case 3115's. No other slug collided. (3) The
**Marcello** sheet calls him "senior apprentice alongside Piero" while the manuscript calls Piero the
senior of the seven; the page follows the sheet and keeps both. (4) **Scene art versus text.** The
parley painting puts Piero's party on the lit side but a helmeted soldier and a book-holder on
Sigrid's (the text has Rufio and Marcello with Piero) and a blindfolded figure on the lit side, so the
caption names only Piero and Sigrid. `the-reckoner-is-taken-up` shows a stair and a boy where the text
has the parapet and a 24-year-old; the caption follows the text. `the-host-crosses-the-pass` shows the
gold glow far below, so it sits at Chapter 10 rather than the Chapter 4 departure. (5) The
Interpreter, the Nameless Girl and the Granary Physician's looks are the sheets' own inventions, and
their bios say so. Costanza's "holds her pen still" and Anselmo's glass-dust hands and cough are from
the sheets too and are labelled as such. (6) Nina is never shown alive; her sheet draws her only as
remembered. (7) Images: cover 900x1350; sheets 980w / 320w thumb; scenes 1000px long edge / 450px
grid, the same specs as every other book. Every portrait and scene was checked against its name
on a contact sheet of the files as built.

### Book: *The Stone of the Clean Hand* (Case 2231)

Status: **Coming soon** (awaiting release; no purchase link was supplied). Added straight into
`main`, the cover-and-sheets pass in one go, from: the cover (`images/covers/2231.jpg`, tagline
"Cat. Hand. Stone. Signature. Omitted."), 18 character-dossier sheets, and the manuscript
`Case_2231_The_Stone_of_the_Clean_Hand_2026-10-08_1630PM_GMT+7.md` (revision 7). **`pages`, `genre`
and `synopsis_html` are untouched `EDITOR_*` placeholders**, and there are **no scenes** yet
(`scenes: []` in that first pass; the 14 records and 25 more Subjects came later, see the update
paragraph at the end of this section). The manuscript was used for the bios only.

The premise, from the manuscript (not author-confirmed jacket copy): the subject world is 812-G.
Himuro, the Japanese side, is the successor population of the court of Case 4099 (hence the
`RELATED_THEMES` row linking the two). Vilarnau and Castelmaur are in Auvarre, under the Threefold
Crown. **Observer 618**, a mute stonecutter, is the Dumb Mason of a pair of matched one-way
matter-transit stones, the **Kiyote Pair**: one stands in a shrine, the other on a village green.
A cat, the Fifth Article, the Stone's tally, the Hearth Weighing and distraint, a night of torches,
the quarry gate, Lasserra and a nineteen-year wait are the beats; the ending is open. By the
author's Revision 6, **Higaide** is not dead, and returns after Cases 0202, 1414, 0333 and 0456.
In the Threefold Crown's lore, a hearth-priest's honest report of a stranger's bow to Solan's Fire
and refusal of the feast-pig reaches Hierarch **Odilo** at Castelmaur, who lays the temple's interdict
on a whole lane until its idol is cast down. That is the sentence the lore page now carries.

In the first pass eighteen characters had pages, in this order: `observer-618` (the Envoy), `shizuka`, `jokei`
(Jōkei, written with ō on the page), `sadamune`, `kanemichi`, `kurige`, `bureau-officers`,
`bertran`, `gersenda`, `bernat`, `brunissen`, `villagers-of-vilarnau`, `masons-of-castelmaur`,
`castelmaur-men-at-arms`, `folquet`, `odilo`, `guilhem`, `jaume`. The `PRINCIPALS` entry (the six who
feed the homepage cast wall, a first pass) is `observer-618`, `shizuka`, `jokei`, `sadamune`,
`bertran`, `gersenda`. Roster records: Catalyst **The Kiyote Pair** ("Matched one-way matter-transit
stones", page `books/2231.html`), Envoy **Observer 618** ("the Dumb Mason", page `observer-618`).
Cultivator and Catalyst lore prose each picked up one sentence, and the Threefold Crown's
`appears_html` now names this case (it also changed "And in" to "In" at the start of the 2140 sentence
before it, so that "And in" only opens the last sentence).

**Only characters with a sheet have pages** (18 in the first pass, 43, then 58; see below). Higaide (the
protagonist), Arikuni, Yasutsugu, Tamenaga, Narimune, Peire and Guiraut all have pages now (the 15-subject
update below). Don't invent anyone else; add people when art arrives, and add them to the roster in story order.

Judgment calls worth knowing: (1) **The Catalyst's roster image** was first
`covers/2231-stone-thumb.jpg`, a 2:3 crop of the cover (the hand, the green vein and the
notches, no title text). A Kiyote Pair sheet then arrived and the roster row's page pointed to it, but the
image stayed the cover crop; the author said that thumbnail "is not right", and it is now the Pair's own
sheet thumb, `characters/the-kiyote-pair-thumb.jpg`, like every other Catalyst card
(`covers/2231-stone-thumb.jpg` is no longer used). (2) The `hook` is the cover's own tagline,
verbatim. (3) Observer 618's "thirty-one years" as a quarry-hand is 12 + 19 (the manuscript gives the
two figures separately); don't re-derive it differently. (4) Details that come from the *sheets* and
not the manuscript are labelled as such in the bios: Kurige's age (7) and white sock, the Bureau
Officers, Jaume. (5) 2231 shares the Threefold Crown with 0157, 4417 and 2140, so the faith-sharing
logic relates them automatically. (6) Slugs: `jokei` and the rest did not collide with any existing
slug; character slugs are one global namespace (checked). (7) **Lesson from this run:** the first
draft of the bios was written before the manuscript had been read, and it contained errors (an
invented Bureau-Officers bow, a wrong order of Observer 618's dust, bow and bread-heel sequence, a
misattributed "four for four" line, and a few wrong details for Bernat, the Masons, the men-at-arms,
Odilo and Gersenda). All of them were corrected against the manuscript, and a script then checked
every capitalised name and number in the bios against the manuscript text. Read the manuscript
before writing a bio, not after. (8) Images: cover 900x1350; sheets 980w / 320w thumb, the same
specs as every other book; every portrait was identified by looking at its title strip, never by
the order of the attachments.

**Update: 25 more Subjects and 14 Records (branch `case-2231-records-v2`, pull request, 2026-10-13).**
The author sent 14 scene paintings and 25 character sheets in two messages and said the manuscript
(revision 7) was context, and that the work belonged on the GitHub site, not in the manuscript. Case 2231
now has **43 Subjects and 14 Records**. New Subjects, in roster order: `the-kiyote-pair` (the Catalyst,
as an object), `tsuru`, `three-senior-priests`, `sukenori`, `deputy-minister-of-the-left`,
`bureau-clerk`, `kaneyoshi`, `kiyomaro`, `azuki`, `kinji`, `rider-from-the-north`,
`old-master-one-eye`, `new-left-minister`, `boy-sovereign-of-himuro`, `bertrans-sister`,
`ermengarda`, `smiths-son`, `weighers-widow`, `gaucelm`, `sicard`, `arnaut`, `aimeric-2231`, `ors`,
`count-raimon`, `basque-guard-of-rocafort`; the full roster order is in `build_site.py`. **Slug note:**
`aimeric` already belongs to Case 0000B's Duke of Vosmark, so the Baron of Castelmaur is
`aimeric-2231` (display name "Aimeric of Castelmaur"). Records, in story order:
the-cat-at-the-starting-line, was-my-thumb-right, the-warmed-cushion, the-sparrow-examiner,
the-night-before, dawn-at-mikusa, the-stranger-at-the-doorstone, the-weighing, solans-fire, the-barn,
the-stone-holds-a-man, the-bridge-at-the-lower-race, the-quarry-gate, the-eleven-sheets; their order and
captions are Claude's, from the paintings and the manuscript, not author-confirmed.

Judgment calls: (a) several new sheets are for people the manuscript hardly describes (the Deputy
Minister of the Left, the Bureau Clerk, Kinji, the Rider, the Basque Guard, Bertran's Sister, the
Weigher's Widow, the Three Senior Priests). Those bios stay inside the manuscript's own sentences, say
when it is silent, and give ages as "by his/her sheet" in the epithets; where the manuscript states an
age (Kiyomaro 9, Tsuru 6, Aimeric 50, Arnaut 45, Bertran 38 and so on) it is plain. (b) The Old Master is
"a one-eyed veteran", "his old master" and "old One-Eye" in the text, never stated to be one man; the
sheet takes them as one and the entry says so. (c) The manuscript puts Sicard both at the head of the
men on the mill ladder and outside holding the horses; his entry reports both and does not reconcile
them. (d) The paintings differ from the text in places and the captions follow the text: the Mikusa
Stone is painted as an upright pillar, not the knee-high block of chapter 5, and fewer than the nine
witnesses are visible. (e) Higaide, Arikuni, Yasutsugu, Tamenaga, Narimune, Peire, Guiraut, Pons,
Lady Adalaïs and others had no sheet and so no page, and their names were plain text in the bios and
captions (all but Pons now have pages and are linked; see the next update). (f) The Kiyote Pair page describes the pair as the manuscript does (Interlude I
and the dust in Epilogue iii) and labels the colour notes as the sheet's. Images: sheets 980w / 320w
thumb, scenes long side 1000 with a 0.45x grid image, identified by looking at each sheet's title.
Checks run after rebuilding: 18,419 local links all resolve, no duplicate character or scene slugs,
sitemap 490 -> 529, key pages opened in Chromium with no broken images. Totals: characters 298 -> 323,
records 158 -> 172.

**Update: 15 more Subjects and the Catalyst thumbnail (branch `case-2231-more-subjects`, pull request, 2026-10-22/23).** The author said the Kiyote Pair's thumbnail on the Catalyst page "is not
right" and sent 15 more character sheets, with the manuscript (revision 7) "for context". Case 2231 now has **58
Subjects and 14 Records**. New Subjects, in roster order: `higaide` (the protagonist, placed right after the Kiyote
Pair), `priests-boys-of-mikusa`, `arikuni`, `yasutsugu`, `tamenaga`, `the-examiners-report` (an object, the Bureau's
eleven sheets), `soroku`, `plum-gate-patrons`, `narimune`, `miller-of-vilarnau`, `peire-2231`, `lo-rog`, `guiraut`,
`adalais`, and `elis` last. **Slug note:** `peire` already belongs to Case 4181's Peire, so Case 2231's is `peire-2231`
(display name "Peire (Higa the Younger)"). `PRINCIPALS["2231"]` gained `higaide` at the front (seven now). The
manuscript was used for every bio; each says which details are "the sheet's own", and each quoted line was checked
against the manuscript by script (the exceptions are Tamenaga's "I thought it would be a mercy", where the manuscript
gives indirect speech, and Adalaïs's "A quiet mind sees more than a loud heart", which the sheet supplies; both bios say so).

*Cross-links.* The new names were linked at first mention in every existing 2231 bio and caption, about 45 links to the
new pages in the 2231 text plus the same for Higaide, Elis, Lo Rog and Guiraut in Case 0202. In Case 4181 every
`books/2231.html` link on Higaide's name (26) now points to `characters/higaide.html`, plain mentions are linked at
first mention, and the Gazetteer's Castelmaur, Vilarnau and Lasserra places link him. Ansbert's "no page of his own"
sentence says his page is in 2231. Brun's bio and the bowing record link `lo-rog`. The 4181 `peire` bio now links
`peire-2231` (the 2231 manuscript agrees with the age of 27 and the walk to the boundary-stone).

Judgment calls and discrepancies, all stated on the pages: (a) **Higaide's departure.** His sheet has him go east "in
Brayen of the twentieth year"; the manuscript text and revision log say the nineteenth. The page reports both. (b) **Peire
differs across cases.** The 4181 sheet gives grey eyes and no scar; the 2231 sheet gives hazel eyes and a scar through the
left eyebrow (the manuscript's cracked skull). Two pages, each saying it takes the two to be one man. (c) **Elis and the
great-grandmother.** The 0202 page ("Elis's Mother") has Elis, six, in the same year; neither case reconciles which woman
of Ermengarda's line is the great-grandmother. (d) **The Examiner's report** is on its shelf "the better part of two
decades" and also opened by Arikuni in the fifth winter; the page takes both to be so. (e) **Sheet panels that name no
one:** the second man in Sōroku's "Twelve Bolts of Silk" panel, and the fourth man in the Plum Gate panel; neither is
identified. (f) **The Priests' Boys.** The manuscript's nine witnesses include one boy, yet the sentence about sickness
speaks of "boys in the priests' row"; the page reports both. (g) Ages: Higaide 34 at the opening and 53 at the close,
Arikuni 66 and 71, Tamenaga about 75 and 80 at death, Narimune 40 and 42, are the manuscript's; the rest are the sheets'.
(h) The earlier hand-edited text in the 4181 block that said Higaide, the Boy-Sovereign, the Child of Himuro, the Hired
Witness, the Two Ministers and the Miller's Widow had "no sheet, so no page" was wrong about the last five: they are
2231's `boy-sovereign-of-himuro`, `kiyomaro`, `soroku`, `arikuni` and `sukenori`, and `ermengarda`; corrected in the
4181 block below. Images: `images/characters/<slug>.jpg` (980w) and `-thumb.jpg` (320w), progressive JPEG Q85, each
identified by its title strip. Recount after merging `main` (which had gained Case 0277) and rebuilding: characters 449 -> 464, records 227 and
cases 25 (unchanged), sitemap 717 -> 732; every local link resolves (26,870 checked), no duplicate slugs; Higaide's, the Catalyst, the case, a record and Peire's pages
were opened in Chromium at desktop and phone width with no horizontal overflow. `pages`, `genre` and `synopsis_html` are
still `EDITOR_*` placeholders.

### Book: *The Tear of the Dragon* (Case 0247)

Status: **Coming soon** (awaiting release; no purchase link was supplied). Added on branch
`case-0247` (opened as a pull request, not pushed to `main`, so that another session working on the
repo is not disturbed), the cover-and-sheets pass and then the records, from: the cover
(`images/covers/0247.jpg`, tagline "Copied. Borrowed. Ledger. Unwilling. Hollow.", used verbatim as the
`hook`), 17 reference sheets, 11 record paintings, and the manuscript
`Case_0247_The_Tear_of_the_Dragon_2026-10-07_0411AM_GMT_7.md` (revision 5), which was used for the
bios, the two roster records and the record captions only and is **not committed** (the repo is
public). **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** The case has
**11 records** (scenes), in story order, in the palette-knife painterly style of Books 4 and 5; their
order and captions are Claude's inference from the art and the manuscript, not author-confirmed.

The premise, from the manuscript (not author-confirmed jacket copy): the culture is Tang Chinese
(inferred from naming, not stated in-text), no religion is named, and the setting is Mount Qingxuan.
**Kuang Zhi**, 71, founder of the Hollow Pine Sect, climbs alone to the **Dragon's Tear**, a spring
that copies the complete memory and skill of the last person to touch its waters into the next person
who drinks, and deposits forty years of technique there with seven drops of blood and his whole face
under the water; he dies before dawn with **the Hollow Hermit** (the Envoy, a Custodian of
"Terrarium Designation Qingxuan") sitting three feet away. Eighty-nine hours later three shepherds,
Chen Wu, Fang and **Bai Rong**, drink at the screened southern grazing bank, and Bai Rong, drinking
last and longest, receives it. Kuang Zhi's heir **Shen Lie**, back from an errand two days south,
tracks him through **Old Cao**, who sells the same location to the Xuanwu Sect for a second fee. A
strand of Kuang Zhi's undyed hemp mourning cord, snapped from Shen Lie's wrist in the ambush, is read
by the Xuanwu searchers as proof of an assassin; **Xuanwu Kai**, whose only son died in the clearing,
invokes the founding oath's clause and declares war. The war lasts forty-one days and kills perhaps
sixty to avenge one. Bai Rong survives a second submersion and Shen Lie receives a compound deposit,
and rebuilds Hollow Pine on the same mountain. The chronicles call it the War of the Stolen Style.

**Connections.** Revision 5 of the manuscript names the Xuanwu Sect's founder as General **Kang Yi**,
last Grand Marshal of the Yan's northern garrisons, which is the existing `kang-yi` page of Case 4438;
Xuanwu Kai's bio links to it and `RELATED_THEMES` has a row linking 0247 to 4438. Its closing log files
it under Mythic Class "alongside Case 0000 for deposit-mechanism similarity", and its Catalyst's
`meta` is "Mythic Class", so the automatic same-class links relate it to 0000, 0157 and 0188. Don't
state more about the Yan than the manuscript and 4438 already say.

Seventeen characters have pages, in this order: `the-hollow-hermit` (the Envoy), `the-dragons-tear`
(the Catalyst), `kuang-zhi`, `shen-lie`, `bai-rong`, `xuanwu-kai`, `chen-wu`, `fang`, `widow-bai`,
`deputy-song`, `old-cao`, `xuanwu-kais-son`, `wei-bo`, `the-mourning-cord`, `chen-rui`, `old-fen`, `bo`.
Roster records: Catalyst **The Dragon's Tear** ("Mythic Class", page `the-dragons-tear`; it has a
sheet, so unlike 2231 it needed no cover crop), Envoy **The Hollow Hermit** ("Custodian, Terrarium
Designation Qingxuan", page `the-hollow-hermit`). The manuscript gives him no personal or archetype
number; don't invent one. The `PRINCIPALS` entry is `bai-rong`, `shen-lie`, `kuang-zhi`, `xuanwu-kai`,
`the-dragons-tear`, `the-hollow-hermit`, a first pass. **The home cast wall takes the first six
subjects in list order, not `PRINCIPALS`**, so those same six were put first in the list and the rest
follow in story order.

Judgment calls worth knowing: (1) Two sheets are things, not people: the Dragon's Tear (the Catalyst
as a character, as with the Sweets and the Golden Catacomb) and the Mourning Cord (a relic of its own).
(2) The heir has no name in the manuscript, so his slug is `xuanwu-kais-son`; `fang` and `bo` collided
with nothing (checked; slugs are one global namespace). (3) Ages: the manuscript gives Bai Rong 31, the
young master 22 and Bo "perhaps fourteen"; every other age comes from a sheet and is labelled "by his
sheet" in the epithet (Kuang Zhi's sheet says 71, and the manuscript only says he reached his
conclusion "somewhere in his sixty-eighth year"). (4) The Dragon's Tear's sheet shows the water
unnaturally cold for Kuang Zhi and unnaturally warm for Bai Rong; the manuscript says only that the
second time it was not as cold as water at that altitude had any right to be, so the bio labels the
colder/warmer detail as the sheet's. The Hollow Hermit's and Shen Lie's sheets say outright that their
appearance is invented. (5) **The Xuanwu Kai's Son sheet has a garbled second "Physical Traits" block
(nonsense text)**; the bio uses only the manuscript and the sheet's first block. Replace the sheet if a
clean one arrives. (6) **A manuscript inconsistency, not resolved in the bios:** Chapters Seven and
Nine have Widow Bai waiting with the herd in the hollow (frightened, half a mile off; later selling
cheese to a trader), while Chapter Twelve has her three valleys away buying salt on the morning of the
ambush and told by a note to wait at her sister's house. Her bio follows the Chapter Seven/Nine and
Epilogue version and leaves the salt and the note out. (7) No sheet exists for Deputy Song's junior,
Kuang Zhi's two seniors, the provincial governor or the retired soldier of the six hundred, so none
has a page; don't invent them. (8) Images: cover 900x1350 (from a 1717x2576 upload); sheets 980w with a
320w thumb, except the Mourning Cord (941w source, not upscaled). The order of the attachments matched
the order shown (checked at the two odd-sized sheets, the Mourning Cord and the Dragon's Tear), and
every sheet was confirmed from a contact sheet of its title strip before it was filed. (9) The bios
were written after reading the manuscript, then every word and number in them was checked against it by
script; what the script could not find is sheet-sourced appearance detail, labelled as such.

The 11 records, in story order: `not-the-first` (Ch. 1), `three-shepherds-at-the-southern-bank` (Ch. 2),
`shen-lie-finds-the-body` (Ch. 3), `bai-rong-at-the-gate` and `widow-bai-watches-his-hands` (Ch. 4),
`old-cao-counts-the-coins` (Ch. 5), `the-fire-in-the-hollow` (Ch. 6), `the-shepherds-reckoning` (Ch. 7),
`the-oath-is-invoked` (Ch. 8), `back-up-the-mountain` (Ch. 9), `the-second-emptying` (Ch. 10). Judgment
calls: (a) **`the-oath-is-invoked` is read as Xuanwu Kai** (the grey-robed students, blue banners and
the black and silver robe match his sheet and Chapter 8), but the painting gives him long white hair
where his sheet says black streaked with grey; it could be a different Grandmaster, so the author
should confirm. Its caption names no hair colour. (b) In `three-shepherds-at-the-southern-bank` the
caption does not say which of the two shepherds is Chen Wu and which is Fang. (c) The unnamed distant
figure with a staff in `shen-lie-finds-the-body` is not named in the caption. (d) Scene slugs share one
namespace across books (checked: none collide). (e) No record was added for Chapter 11 or 12 or the
epilogue; there is no painting for them.

### Book: *The Second Hand* (Case 1153)

Status: **Published** since 2026-10-14, when the author reported it live on Google Books and gave the link (`status` is `["published", "google-books"]` and `google_books_url` is `https://play.google.com/store/books/details?id=3IYZEgAAQBAJ`; Google blocks automated fetches, so the link has not been opened by an AI). **`pages` (77), `genre` (*Fiction / Fantasy / Epic*) and `synopsis_html` were filled in on 2026-10-17** (the author gave the first two and pasted the manuscript for the synopsis); they were `EDITOR_*` placeholders before that. It was added, while still coming-soon, on branch `case-1153`, as a pull
request rather than straight into `main`, from: the cover (`images/covers/1153.jpg`, tagline "Hand.
Debt. Doctrine. Mercy. Exile."), 20 character-dossier sheets (19 used), 13 scene paintings and the
manuscript `Case_1153_The_Eleven-Fingered_Mercy_2026-10-07_1737PM_GMT_7.md`. **`pages`, `genre` and
`synopsis_html` are untouched `EDITOR_*` placeholders.** The manuscript was read in full before the
bios were written, and used for the bios and the scene captions.

**Title discrepancy:** the cover says *The Second Hand*; the manuscript file and its heading say *The
Eleven-Fingered Mercy*. The site uses the cover's title, because that is what the author called it
("the cover of 1153 : The Second Hand"). Ask the author if the manuscript title is meant to replace it.

The premise, from the manuscript (not author-confirmed jacket copy): the kingdom of Sarkveti, whose
royal city is Tavgora, keeps the Threefold Crown. At a sanctioned ritual combat exercise, the Proving, a
re-buckled strap gives way and cuts the left hand of **Levan**, the king's son. **Observer 419**, posted
to Tavgora as a clockmaker, fits him over three nights with a grafted prosthetic left hand, **the
eleven-fingered hand** (two opposed thumbs and two folding rows of fingers). The Hierarch **Demna** rules,
on the old **Doctrine of the Unbroken Hand**, that a hand which hides its absence is no hand; the king
**Guram**'s nephew **Bagrat** cannot bear to owe his cousin an arm; a civil war follows, and **Otar** and
eleven former patients carry Levan out of the falling city to **Otsane**, a hidden Vigil-of-Ardwen
theocracy, where he lives as "Mikel". The Ardenwake thread (a pilgrim rumor reaching the cathedral where
the sword **Valeria** stands) is cited secondhand.

Nineteen characters have pages, in this order: `levan`, `bagrat`, `guram`, `vazha`, `demna`,
`observer-419-1153` (the Envoy), `the-eleven-fingered-hand` (the Catalyst), `the-doctrine-of-the-unbroken-hand`,
`sandro`, `otar`, `eka`, `sulqan`, `dato`, `gia`, `beso`, `amets`, `xu-lian`, `anchorite-of-ardenwake`,
`the-founding-wielder`. The `PRINCIPALS` entry is `levan`, `bagrat`, `vazha`, `demna`,
`observer-419-1153`, `the-eleven-fingered-hand` (a first pass; edit freely). Roster records: Catalyst
**The Eleven-Fingered Hand** ("Grafted prosthetic left hand", page `the-eleven-fingered-hand`), Envoy
**Observer 419** (`&ldquo;the clockmaker&rdquo; &middot; also the Envoy of Case 2140`, page `observer-419-1153`).
The catalyst `meta` is my wording, and the `hook` was the cover's tagline until 2026-10-16, when it was rewritten as a one-sentence line for Where to begin; the `meta` is
the thing the "same catalyst class" relation keys on, so it is unique on purpose.

Thirteen records, in this order: `the-proving-strap-gives`, `the-king-on-the-northern-wall`,
`the-clockmaker-at-his-stall`, `the-graft-over-three-nights`, `levan-counts-his-fingers`,
`demna-before-the-ruling`, `the-vashtir-snow`, `the-king-in-the-corridor`, `the-outer-wall-falls`,
`the-eastern-breach`, `the-keeper-meets-the-stranger`, `levan-at-the-workbench-in-otsane`,
`one-attempt-on-valeria`. Every painting was identified by viewing it; the captions come from the
manuscript. The last one names no one (the kneeling figure is unnamed in the painting and the
manuscript's ritual is only "the Empty Hand"), so its caption links only Valeria.

**Cross-links the author asked for.** Xu Lian is also in Case 0000B; the 0000B Anchorite bio now links his
page. The anchorite on the sheet is the main protagonist of 0000B, and `anchorite-of-ardenwake` is a
separate page here (cited secondhand, with the sheet's "adds no new physical detail" respected) that links
back to `the-anchorite`. `the-founding-wielder` is the boy of Case 0000 and links to `the-boy`, whose bio
links forward. Observer 419 is the same agent as Case 2140's, so **`observer-419-1153` is a second page**,
not a reuse of `observer-419` (character slugs are one global namespace, and each page belongs to one
case); the two bios link to each other, the Cultivator lore text allows the one exception to "no two are
the same person", and a `RELATED_THEMES` row relates 1153 to 2140, to 0000B and to 0000.

Judgment calls worth knowing: (1) **Levan has two sheets**; the one used is the second one sent
(sheet B); the other is unused. (2) **Vazha's sheet gives an age that cannot be squared with the manuscript**
(he outlives the war by nearly thirty years), so no age is stated and the bio says so. (3) **Bagrat's sheet
footnote says he reigns twenty-seven years; the manuscript (revision 4, the latest) says twenty-six
everywhere**, so the site says 26. (4) Details that come from the *sheets* and not the manuscript are
labelled as such in the bios ("The sheet draws him…"); Eka's and Beso's looks are said, on the
sheets themselves, to be invented or reconstructed. (5) The Doctrine of the Unbroken Hand and the Hand have sheets, so both are
character pages rather than lore. (6) The manuscript gives Observer 419's watching as both seventeen and eighteen years;
the bios use eighteen, matching Levan's eighteen years and the night the city falls. (7) 1153 shares the Threefold Crown and the
Faith of Ardwen, so the faith relations pick up 0157, 4417, 2140 and 2231 (Crown) and 0000,
0157 and 0156 (Ardwen) automatically; the two `appears_html` paragraphs name the case. (8) **Lesson, repeated from 2231:** the
scene images were first written under working names that did not match the slugs in the data, which the
link check caught; rename the files or the data before the check, never after. (9) A record's
Subject line comes from the characters its caption links, so *The Outer Wall Falls* lists Bagrat and Vazha
although neither is in the picture (it shows the burning city and the siege engines); it was left that way
because the record is about their act, and an empty `"subjects"` list falls back to the caption links.
(10) Images: cover 900x1350; sheets 980w / 320w thumb; scenes 1000px long edge / 450px grid; maps as
supplied (1024x1536, 575 KB) plus a 450w thumb, the same specs as every other book. Originals were not
committed.

### Book: *Independent Observation* (Case 1268)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-1268`, as a pull request
rather than straight into `main`, from: the cover (`images/covers/1268.jpg`, tagline "Altitude. Round. Audit.
Dormant. Unhastening.", used verbatim as the `hook`), 11 character sheets and the manuscript
`Case_1268_The_Eleventh_Astral_Dream_2026-10-01_0518AM_GMT_7.md` (revision 1), which was used for the bios only
and is **not committed** (the repo is public). **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*`
placeholders.** No scene paintings came with it at first; 15 were added later (see "Records added to Case 1268"
below).

**Title discrepancy** (the same shape as 1153): the cover says *Independent Observation*, which is also what the
author called it ("Case 1268 : Independent Observation") and is the manuscript's Chapter III heading; the manuscript
file and its heading say *The Eleventh Astral Dream*. The site uses the cover's title. Ask the author if the
manuscript title is meant to appear anywhere.

The premise, from the manuscript (not author-confirmed jacket copy): **Aldemark**, a Frankish-rooted theocracy "circa
the turn of the ninth century", is governed by the Threefold Crown, whose three Triarchs are **Ansovald** (Auron's
seat), **Adaltrude** (Elara's) and **Sigward** (Solan's). A network of dormant probes seeded generations earlier
begins, on a schedule fixed before the seeding, to give the sleeping people of one village at a time an unmediated
vantage above their world: eleven days of visitation, eleven months of silence. Halstead is first (**Ymma** dreams
first; the farmhand **Otker** reports the world is round and will not recant), and Warden **Hraban**, sent from
Ansdorf, asks for guidance before he asks for punishment. The Crown purges Halstead (forty-one dead), and nine
villages in all burn or purge themselves, while one unaffiliated Ardwenist **Anchorite** is present at every
burning. Aschendale's elders decline the tithe, which turns the dreaming into an audit of the Crown; the eleventh
selection falls on the capital, Dornhal, and on the Triarchs themselves, who split three ways. The Crown survives as a
faith rather than a government, Elara's seat absorbs the temple's civil authority, Hraban breaks, resigns and lives
thirteen more years, and the Anchorite, who had asked the sky to let her come and reached a dormant presence that
answers to the Sky-Answerer and the Unhastening, goes back to the road. The Custodian log counts 1,211 dead.

Eleven characters have pages, in this order: `hraban`, `anchorite-of-ardwen`, `otker`, `adaltrude`, `ansovald`,
`sigward` (the six principals), then `ymma`, `the-probe-network` (the Catalyst), `cultivator-observer`, `solan`,
`elara`. The `PRINCIPALS` entry is those first six, a first pass; **the home cast wall takes the first six
subjects in list order, so they are first in the list too.** Roster records: Catalyst **The Probe Network**
(`meta` "Distributed autonomous celestial probe network", unique on purpose so no automatic same-class link is
invented), Envoy **Cultivator Observer** (see judgment call 1).

Judgment calls worth knowing: (1) **No Envoy, but an Observer sheet.** The manuscript header says "None assigned
&mdash; autonomous network; no Envoy delivers or observes in person", yet one sheet is titled "Cultivator Observer /
Observer / Case 1268 / Custodian-Office Analytical Authority". The `envoy` roster record is that sheet, labelled "no
Envoy posted in person", so the case still appears in the Cultivator roster; the Cultivator lore now says "Nearly every
case has its own" and gained one sentence. The sheet gives no gender and the bio uses no pronoun. If the author wants
the case to have no Envoy at all, delete the `envoy` dict and the page. (2) **The Case 0000 link is an inference.** The
dormant presence in the Anchorite's ascent answers to "the Sky-Answerer, the Unhastening"; the Archival Log speaks of a
designation filed under "a name that had once belonged to a sword", of a valley watched through "one boy's natural
life" and of at least six earlier sealed case files. That matches Case 0000's Ardwen (Observer 000), the sword Valeria
and the boy, but the manuscript never names Case 0000. The Anchorite's bio says the echoes "point toward" Ardwen and
links the `ardwen` page, and a `RELATED_THEMES` row relates 1268 to 0000; the Ardwen page itself was **not** edited.
Ask the author before saying more. (3) **Sheet pull-quotes that are not in the manuscript:** Hraban, Adaltrude, Sigward
and the Cultivator Observer each carry one, and each bio says so. Otker's, Ansovald's and the Anchorite's quotes are the
manuscript's. (4) **Adaltrude's vestment colours disagree with Elara's sheet.** Her sheet says "Elara's traditional
colors" and draws blue and ivory ("Elara blue" in its palette); the Elara sheet is deep red and cream (and Solan's flame
red and white). Both are given as drawn; the author should say which is right. (5) **Sigward's age:** the manuscript
calls him "a young man defending an old institution"; his sheet's trait list says middle-aged to older adult, while its
caption says "a younger man in the service of an old institution". Left as it stands. (6) **Years:** Adaltrude is
twenty-six years in office at the Aschendale vote and twenty-eight at the eleventh dream (read as two moments);
Ansovald's nineteen years governing the defense and twenty-eight of clerical career match his sheet; Hraban is
seventeen years by his file and twenty-six by the Custodian log, which says the file was never revised. (7) **Solan and
Elara are temple iconography**, their sheets say so and their bios say the gods take no part in the events. **There is
no Auron sheet, so no Auron page; don't invent one.** (8) **Ymma's fate is not in the manuscript**, so her bio does not
say. **The Anchorite is never named**, and the manuscript gives no name to the junior Warden, the Inquisitor, the
Tallyman, the woman of Ansdorf who told no one, the spearman at Reinfeld or the blacksmith of Faldrun; none has a sheet,
so none has a page. (9) **Counts:** the manuscript says "nine burnings" although ten villages were selected (Aschendale
was never purged; Wulfsholt and Stonewick purged themselves); the bios say "nine burnings" as it does. The log counts
1,104 dead across ten selections and 1,211 after the eleventh (107 more from riot, reprisal and clergy who could not bear
what they had seen); Halstead is 41. (10) Images: cover 900x1350 (from a 1717x2576 upload); sheets 980w with a 320w thumb;
every sheet was identified from a contact sheet of its title strip before it was filed (the upload order was not the
display order). Originals were not committed. (11) The bios were written after reading the manuscript in full, then every
number and quoted phrase in them was checked against it by script; what the script could not find is sheet-sourced
detail (labelled as such), "Case 0000", and one spoken line the manuscript splits in two.

**Records added to Case 1268 (15).** The author sent 15 paintings in one batch ("case 1268 update records"),
unnamed and unordered. Each was identified by looking at it against the subject sheets and the bios already on the
site (nothing was read from the manuscript, which is not in the repo), then filed in the order the bios tell the
story: `ymma-wakes-before-dawn`, `a-dreamer-drifts-toward-the-moon`, `the-world-seen-from-the-moon`,
`hraban-questions-otker`, `a-village-after-the-purge`, `the-anchorite-kneels-in-halstead`,
`the-singing-at-grenmoor`, `the-iron-globe-at-faldrun`, `the-boundary-stone-at-aschendale`,
`the-anchorite-is-taken-at-reinfeld`, `the-anchorite-asks-to-come`, `the-anchorite-rises-above-aldemark`,
`the-dormant-figure`, `the-eleventh-dream-over-dornhal`, `hraban-finds-the-anchorite`. Each has a short `"title"`
(§3) and a one- to three-sentence caption written only from what the bios say and what the painting shows.
Judgment calls: (1) **Three records name no subject on purpose.** The two moon paintings (a barefoot dreamer
drifting toward the moon; a young man on it looking back at the world) could be Ymma, Otker or neither (Ymma's own
sheet shows her floating toward a full moon), and the burned village with one man under a torn banner could be
Halstead or another village and Hraban or another man. Ask the author who they are. (2) **The three Triarchs in the
Dornhal painting are named by vestment colour:** the figures in black and gold, crimson and ivory, and pale blue
match Ansovald's, Sigward's and Adaltrude's sheets, so the caption links all three without saying which is which.
(3) **Settings come from the bios, not from the art alone:** the shrine of fieldstone and unbleached cloth is
Grenmoor's (the Star-Walkers), the iron globe is Faldrun's, the stone with the sunburst is Aschendale's boundary
stone, the arrest is Reinfeld's, the grey-coated man at the crossroads shrine is Hraban after his resignation and the
two hollows in the ash are the Anchorite's knees in Halstead. If the author says a painting shows something else,
change its caption. (4) The tall pale figure with black hair and red eyes is drawn as the bios describe the dormant
presence; the Case 0000 link is still not stated anywhere on the site. (5) Images: full image long edge 1000 px,
grid 450 px, as everywhere (178-259 KB each); originals were not committed. (6) Records 172 -> 187.

### Book: *Fossa* (Case 0202)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0202-fossa`, as a pull request
rather than straight into `main`, from: the cover (`images/covers/0202.jpg`, titled FOSSA, tagline "Swarm. Ditch.
Signature. Tithe. Miracle.", used verbatim as the `hook`), 27 character sheets (17 in the author's "first batch", then
10 more), 10 scene paintings, the manuscript `Case_0202_The_Sun-Turned_Harvest_2026-10-08_1035AM_GMT_7.md`
(revision 4) and a publication package (`The_Sun-Turned_Harvest_publication.MD`). The manuscript and the package were
used for the bios and records only and are **not committed** (the repo is public). **`pages`, `genre` and
`synopsis_html` are untouched `EDITOR_*` placeholders.** The package contains a drafted synopsis and genre
suggestion, which can be adopted on request. The author called the upload "first batch of the char", so **more
characters are expected**.

**Title discrepancy** (the same shape as 1153 and 1268): the author, the cover and one of the package's title options
say *Fossa*; the manuscript file and the package's working title say *The Sun-Turned Harvest*. The site uses *Fossa*.
Ask the author if the working title is meant to appear anywhere.

The premise, from the manuscript (not author-confirmed jacket copy): **Auvarre**, a small Occitan-flavoured Frankish
kingdom of the Lauze valley, in the barony of Castelmaur (the village of **Vilarnau**, the Mill of the Two Weirs, the
Throat gorge and its Dawn Wall). On the eleventh of Garren the Cultivator Envoy **Observer 551**, in the guise of the
rat-catcher Ratièr, breaks one clay bait-pot of **Strain H-202** in the roosting scrub ahead of a migrating swarm of
red grasshoppers. The infected swarm turns to the sun at first light and dies on the east-facing cliff with a
thirty-three-band collar (1, 1, 2, 3, 5, 8, 13), and the dead are edible. The stranger of Case 2231, **Tomobe no
Higaide**, who has been displaced onto the Stone at Vilarnau, says one word on the green (`fossa`, which in the dialect
means a long trench, a grave and a plague-pit) and heads the digging of the three ranks of trench in the Narrow of the
Throat that hold the swarm. The three altars (Hierarch **Odilo** of the Threefold Crown, the Provost of the Last Order,
Decree of Luminescence, here **Ottavio Brandi**, and the Keeper **Alazaïs** of the Faith of Ardwen) then claim the harvest
under **the Accord of Montclar**, the charter of the Right of First Naming; the Keeper says she does not know. After
the duel at the Edge on the third of Iverin (**Bertran** loses it for the Threefold), Odilo declares the Accord void
on the fifth of Iverin and is believed by eleven of the realm's seventeen barons; the Last Order calls the crown's
loan; King Ramon III signs, on the ninth of Lorren in the third winter, an instrument that divides Auvarre into two
countries, the Lit Reach and the Baronies. It is called the War of the Tithe and lasts thirty-three months. Vilarnau
is burned, a stone is left standing in the ashes, and the histories call the whole thing "the gift of the three crowns"
with no ditch and no stranger in it. Higaide's own end is **not** in this case: the manuscript says he returns "after
Cases 0202, 1414, 0333 and 0456" (see the 2231 write-up).

Twenty-seven pages, in this order: `observer-551` (the Envoy), `strain-h-202` (the Catalyst), `the-accord-of-montclar`,
`king-ramon-iii`, `pons`, `ibrahim-ibn-nasr`, `ottavio-brandi`, `matteo`, `alazais`, `joan`, `paciencia`,
`bertran-0202`, `baron-of-saint-aventin`, `the-provosts-daughter`, `the-provosts-sister`, `smith-of-vilarnau`,
`smiths-wife`, `arnal`, `bernat-the-younger`, `bernat-the-youngers-wife`, `sergeant-of-the-levy`,
`corporal-of-the-order`, `goose`, `elis-mother`, `vara`, `genzo`, `yo-su`. The `PRINCIPALS` entry is
`alazais`, `ottavio-brandi`, `bertran-0202`, `king-ramon-iii`, `strain-h-202`, `observer-551` (a first pass; the rest
sit behind "21 additional subjects documented"). Roster records: Catalyst **Strain H-202**, Envoy **Observer 551**.
Ten records, in manuscript order: `the-news-from-the-south`, `the-stone-at-mikusa`, `the-bowl-on-the-green`,
`the-lesson-at-the-mill`, `what-the-tavern-knew`, `the-fire-in-the-ditch`, `the-dawn-wall`, `the-long-graves`,
`the-cairn-on-the-ridge`, `the-hermit-of-val-muta`. Each carries a short `"title"` (§3) and a caption of 41-53 words
(the site median is about 32; the long captions the first draft had were cut). The old woman with the wooden spoon
appears only in `the-bowl-on-the-green`. The cover also has a square link-preview image,
`images/share/cover-0202.jpg`, made with `tools/make_share_images.py`.

**Characters shared with Case 2231** (the author said some appear in both). Where a person is the same man in both
cases but the two manuscripts do not agree, he has a **separate, cross-linked page**, as with `aimeric-2231`:
`bertran-0202` sits beside 2231's `bertran`. Others who appear in both (Arnaut, Brunissen, Gaucelm, Gersenda,
Kaneyoshi, the Kiyote pair, the villagers of Vilarnau, Observer 618) already had pages and are linked from the
0202 pages rather than duplicated. A `RELATED_THEMES` row relates 0202 with 2231. Reciprocal sentences were added to
2231's `bertran`, `observer-618`, `villagers-of-vilarnau`, `the-kiyote-pair` and `kaneyoshi` pages, and to the
Cultivator, Catalyst, Faith of Ardwen, Threefold Crown and Decree of Luminescence lore (each carries a link to
`books/0202.html`, which is also what puts 0202 in that faith's "Appears in" list and related cases).

Judgment calls worth knowing: (1) **Bertran's age is not reconciled.** 0202 says he is 41, 2231 says 38; both pages say
so. (2) **Kaneyoshi's stay in the smith's loft** is 11 days in 0202 and 3 days in 2231; both pages say the files are
not reconciled. (3) **The Stone's last use is told two ways.** In 0202 Vara kneels at it; in 2231 the Custodian
reduces the western stone to dust. The Kiyote-pair page now says the two files tell its end differently; nothing was
harmonised. (4) **Vara's hair:** the 0202 sheet drew white-silver; the publication package's notes say dark brown.
Since 2026-11-04 Vara has one page (filed under 0277, §3) showing the 0277 sheet, which also draws white hair, and
the 0202 sheet's description was dropped from the bio; the author should still say which is right. (5) **Sheet-only detail** (pull-quotes,
ages, palettes) is labelled "the sheet's ... are its own" in the bios; the Baron of Saint-Aventin's quotation "No
creditor in grey shall take our grain" is the sheet's gloss, not the manuscript's. (6) **No sheet, no page.** The
manuscript has Elis, Elis's great-grandmother, Peire, Lo Rog, the old woman with the wooden spoon (she is in the
`the-bowl-on-the-green` record only), the Sergeant Who Lost His Truncheon, Gersenda's family and more; none came
with a sheet, so none has a page and none appears as a link. **Don't invent pages for them**; they appear as plain
text where a bio needs them. (7) **Odd-shaped sheets:** Matteo's and Elis's Mother's sheets are not 2:3; they were
resized with the others and load, but check how their roster tiles crop if anyone complains. (8) **Scene order** is
manuscript order, not the upload order. (9) **Numbers:** the seventeen barons, the eleven who believe the
Accord void and the date of the fifth of Iverin are the manuscript's; Ottavio's "Arnaut's compromise paper" is the
paper on unsealing barns, not a partition paper. (10) Images: cover 900x1350; 27 sheets 980w with a 320w thumb;
10 scenes at 1000px long edge with a `-grid.jpg`; all progressive JPEG; each sheet and painting was identified from
a contact sheet before it was filed (the upload order was not the display order). Originals were not committed.
(11) The bios were written after reading the manuscript in full; every number and quoted phrase was then checked
against it by script, and the wording the check flagged (the corporal, the goose, Genzo, the Baron, the sister,
Bernat's wife) was cut back to what the manuscript supports.

### Book: *The Uncounted Dinar* (Case 3001)

Status: **Published** since 2026-10-23, when the author reported it live on Google Books (65 pages; `status` is
`["published", "google-books"]` and `google_books_url` is `https://play.google.com/store/books/details?id=KwobEgAAQBAJ`,
not opened from the build environment). It was first added coming-soon on branch `case-3001`, as a pull request rather
than straight into `main`, from: the cover (`images/covers/3001.jpg`, tagline "Rice. Grievance. Ledger.
Stillness. Vindication.", used as the placeholder `hook` until publication, when it was replaced by a one-sentence
promise in the shape of the other published cases), 13 character sheets and the manuscript
`Case_3001_The_Uncounted_Dinar_2026-10-14_1712PM_GMT_7.md` (revision 6), which was used for the bios only and is
**not committed** (the repo is public). **On 2026-10-23 `pages`, `google_books_url`, `hook` and `synopsis_html` were
set (the three-paragraph synopsis is written from manuscript revision 6; the author asked for the synopsis and
the "Where to begin" line, and the home page's "Where to begin" entry is generated from the `hook`). `genre` was
set later the same day, when the author chose it (*Fiction / Fantasy / Epic*); it also shows in the home page's
"Where to begin" entry.** No scene paintings came with it, so `"scenes"` is empty. The cover and the manuscript agree on the
title.

The premise, from the manuscript (not author-confirmed jacket copy): a Cultivator Envoy, **Observer 1140** ("the
Empty-Handed"), is fed a poor shepherd's last meal and leaves him a single gold dinar that returns to its most
recently and legitimately established owner the morning after it is spent. **Malik ibn Sabir** of the Banu
Kathir spends it, notches it, and gives it to **Amina bint Rashid** of the Banu Harith in the marriage akad (the
coin's rule: a witnessed akad transfers it; absent one, an owner's death gives it to whoever's hand next closes
around it). Amina leaves him, is murdered by the thief **Zaid**, and the Banu Harith under **Sulayman ibn
Ghanim**, her uncle, seize Malik, doubting the case but unable to be seen doing nothing. A war of some three
hundred lives follows; Zaid dies of excess in a river-city wine-house after confessing to **Nur**, who takes the
coin and, nearly two years later, passes it by akad to the scholar **Qasim al-Fahmi**. He sends the truth north,
melts the coin and scatters it in the dunes; Malik is released, and the archive files the war as the *Grazing
Rights Dispute of the Two Confederations*. Culture per the manuscript header: Central Arabian Bedouin
confederations (Banu Kathir, Banu Harith), plus Andalusi Arabs for the trader Ibrahim ibn Nasr; religion none
named, so no lore page was touched.

Thirteen characters have pages, in this order: `malik-ibn-sabir`, `amina-bint-rashid`, `sulayman-ibn-ghanim`,
`nur`, `qasim-al-fahmi`, `the-dinar` (the six principals; the `PRINCIPALS` entry is those six, a first pass, and the
home cast wall takes the first six subjects in list order), then `observer-1140`, `hammad`, `maliks-cousin`,
`the-smith-of-the-dunes`, `the-sentry-of-banu-kathir`, `the-witnessed-akad`, `the-provincial-archive-clerk`.
Roster records: Catalyst **The Dinar** (`meta` "High-Concept, Cultural and Social", which is the manuscript
header's class and is also Case 3115's, so the two cases relate automatically as "same catalyst class"), Envoy
**Observer 1140**.

Judgment calls worth knowing: (1) **The cover's tagline reads "RICE."** The manuscript never uses the word, and
"price" occurs eight times in it, so this is probably a typo for "Price" on the cover. The `hook` follows the cover
verbatim, as for every other case; ask the author whether to fix the cover or the hook. (2) **Owner counts.** The
Nur sheet calls her the dinar's "third legitimate owner" and the Qasim sheet calls him "Fourth Owner". The
manuscript has five holders in five transfers (Malik, Amina, Zaid, Nur, Qasim) and says Zaid became "exactly as
legitimate an owner as a shepherd's bride", so the bios say fourth and fifth and quote the sheet labels. Ask the
author if the sheets are meant to stand. (3) **Sulayman's private visit.** His sheet (one panel and one line of
text) puts it with "a Banu Kathir family his raiders had wronged"; the manuscript's family is a Banu Harith family
whose stored grain the Banu Kathir burned. The bio follows the manuscript and says so. (4) **Qasim's scar.** The
manuscript says he scored the coin's *face*; the Dinar sheet draws a testing scar on the rim beside Malik's notch.
The Dinar's bio says so. (5) **The Smith.** The manuscript says Qasim melted the coin "in a smith's forge he paid
for" and does not say who worked the metal; the sheet shows the smith melting it over three labelled days, in a
palm-ringed town, and gives him an age of about forty. Those are the sheet's and the bio says so. His trait list
says "dark incurious eyes" while an expression panel reads "Curiosity (Suppressed)", so the bio says only "dark
eyes". (6) **Malik's flock.** The sheet draws a large flock of sheep behind him; the manuscript gives him four
goats, later six. His bio notes it. (7) **Pull-quotes.** Amina's is the manuscript's narration of her, not a line
she speaks (her bio says so); the first sentence of Hammad's is the manuscript's and the rest is the sheet's;
the Sentry's is the sheet's own; Observer 1140's and the Akad's are the manuscript's. Observer 1140's quote is
one line the manuscript splits around "the stranger said". (8) **The Witnessed Akad is an institution, not a
person.** It is filed as a Subject, the way the Golden Catacomb and the Nine Threads are, because its sheet
came with the cast; it could instead be an Archive entry. Ask the author. (9) **No sheet, so no page, so don't
invent one:** Zaid (the murderer, who is named in the bios in plain text without a link), the garrison captain,
the boy Salim, the Banu Harith rider the Sentry kills, the caravan's chief factor. (10) **Case 0202 and Ibrahim
ibn Nasr.** The trader reappears thirty-four years later in Case 0202 (*Fossa*, Observer 551), which landed on
`main` while this branch was open and already has an `ibrahim-ibn-nasr` page. Amina's bio links that page;
Observer 1140's closing bio links Ibrahim, `books/0202.html` and `characters/observer-551.html`; and a
`RELATED_THEMES` row ("Same trader: Ibrahim ibn Nasr ...") ties 3001 to 0202. `books/3001.html` shows both 3115
(same catalyst class) and 0202 as related cases. `books/0202.html` does **not** show 3001, because
`related_cases()` caps at six and ranks by number of reasons, so a one-reason match sits behind 0202's
two-reason cards; that is the existing six-card cap, not a bug, and the site logic was left alone. **Age
mismatch to raise with the author:** the 0202 sheet gives Ibrahim as 38, but the 3001 manuscript has him
twenty-one in his first season and riding north thirty-four years later (about 55). Neither page was edited. (11) **Ages are the sheets'** (Sulayman 58-62, Hammad
57-60, Malik early-to-mid twenties, Amina 23, Nur late twenties, Qasim 27-29, the Sentry 15-17, the Cousin
mid-to-late twenties, the Smith about forty, the Clerk 35-45); the manuscript gives only Amina's twenty-two, "nineteen
years" for Sulayman and "half his age" for the Sentry. The Cousin's gender is the sheet's too. (12) Dates: Amina
is murdered on the twenty-sixth of Deyren and Zaid dies on the nineteenth of Havren, as in the manuscript's
thirteen-month calendar. (13) Images: cover 900x1350 (from a 1717x2576 upload); sheets 980w with a 320w thumb
(Hammad's is shorter, 980x1170); every sheet was identified from a contact sheet of its title strip before it was
filed (the upload order was not the display order). Originals were not committed. (14) The bios were written
after reading the manuscript in full, then every italicised or quoted phrase in them was checked against it by
script; what the script could not find is sheet-sourced and labelled as such.

### Book: *The Sable Skin* (Case 4181)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-4181-sable-skin`, as a pull
request rather than straight into `main`, from: the cover (`images/covers/4181.jpg`, tagline "Oath. Dust. Doorless.
Uncounted. Mare.", used verbatim as the `hook`), 17 character sheets, one map (the Gazetteer) and the manuscript
`Case_4181_The_Sable_Skin_2026-10-13_1415PM_GMT_7.md`, which was used for the bios only and is **not committed**
(the repo is public). The author's brief was "add 4181 / gazetteer / the main character are higaide from 2231 so
make sure to link him to 4181 and vice versa / 17 characters dossier attached / and last a cover". **`pages`,
`genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** The first drop had no scene paintings; 15 came
later and are now `"scenes"` (see "Subjects and records added to Case 4181 (37 + 15)" below). The cover and the
manuscript agree on the title.

The premise, from the manuscript (not author-confirmed jacket copy): an Observer, **614** ("the Black-Salt
Peddler"), sells a journeyman smith in the Low Market of Marnholt, capital of the kingdom of Austrenne, a linen sack
of black powder (2.16 kg, 144 horn-scoop measures, "black salt") for his last nine pennies. **Ansbert** of the Low
Forge, his wife Hiltrude and his apprentice Lantfrid find that a scoop in the crucible makes a sword that does not
break under the Hammer-Oath Guild's Third Stroke; the Guild dies, the Duke of Tarnwald's steward **Odilo** buys the
swords and, with the King's Chancellor **Ricbert**, the clerk Marl's count of them, King **Theudebald** dies leaving a succession written with an
ambiguous pronoun, and at the Ordeal two sound blades leave the Law with no verdict. The war ends on the Uncounted
Day, the one unwritten day of the year, when a mercenary company of eighty sits down in the road and the Duke dies
at the crown of the Nine Arches after a captain bars the great gate on a word it was never meant to carry.
**Tomobe no Higaide**, the survivor of Case 2231 (a sword-captain of Himuro who touched the Stone and came out at
Vilarnau), walks into the case as an "uncontrolled variable" (the Observer's own words) and ends entered on the
Order's roll twice, as "Higa" and "idem". Religion: the Threefold Crown. The manuscript header says World 812-G is
shared with Case 2,231 and is "the same world as Case 4,099, a different population".

The first drop gave seventeen characters pages, the six principals first and then the rest in story order: `ansbert`, `wolfram`,
`brun`, `wido`, `sigebert-marl`, `theudebald`, `rich-merchants-son`, `carters-wife`, `old-sot-by-the-fire`,
`ruodhard`, `waldradas-nephew`, `ricbert`, `nailer`, `boy-with-the-basin`, `the-dukes-pages`, `sexton`, `gerold`.
37 more were added later (54 in all, listed below). The `PRINCIPALS` entry is those first six, a first pass, and the
home cast wall takes the first six subjects in list order, so it still shows the same six; the other 48 sit under
"Additional Case Records".
**There is no `catalyst` or `envoy` record**, because neither the sack nor Observer 614 came with a sheet, so
neither the Cultivator nor the Catalyst roster lists 4181, and `catalyst`/`envoy` are simply omitted from the dict
(`_class_of` and the roster code use `.get`, so this is safe).

**How Higaide is linked, both ways.** (Updated 2026-10-23: he now has a page, `characters/higaide.html`, in Case
2231, and every link below points to it; the paragraph is kept as first written.) He had no sheet and therefore no page, so the link was case-level and in
prose. (a) `RELATED_THEMES` row `("4181", "2231", "Same stranger: ...")`: each case page shows the other as a
Related Case with that reason. (b) The bios of `ansbert`, `brun`, `carters-wife`, `waldradas-nephew`, `wolfram` and
`wido` link him, in plain text, to `books/2231.html` (and Ansbert's links the Stone to
`characters/the-kiyote-pair.html`). (c) Two reciprocal sentences were added to 2231 bios: `observer-618` (Observer
614 files him as "the surviving subject of Case 2,231, closed in the previous season by a different Custodian") and
`the-kiyote-pair` (the Stone's end as he remembers it). (d) The Gazetteer's `appears_html` names both
`books/4181.html` and `books/2231.html`, so its card shows on both case pages; the map draws Castelmaur, Vilarnau
and Lasserra, which are 2231's places. (e) The Threefold Crown's `appears_html` gained a 4181 sentence that also
points back at 2231 (Rothari's "He was merely early"). **Higaide's sheet has since arrived and he has a page; all of these
links now point to it.**

Judgment calls worth knowing: (1) **Who is the main character.** The author calls Higaide the main character; the
manuscript files him as an uncontrolled variable and builds the case around Ansbert's household. The pages follow
the author where they use a word ("protagonist" in the RELATED_THEMES row and the Gazetteer), and otherwise
describe what the manuscript shows. (2) **No sheet, so no page, so don't invent one:** Observer 614, the sack
(Catalyst) and Higaide in the first drop, and with them Hiltrude, Lantfrid, Gundobad Rotger the Guildmaster, Odilo
the steward, Duke Waldo, Adalgund, Rothari, Hagen Brandt, Theodard, Ragnulf, Berthar and the one-eyed Lombard, all of
whom have pages now (the 37 + 15 block below). Observer 614 and the sack still have none (Higaide has a page in 2231, linked from here). (3) **Brun's age.** The sheet says "about 19 at the opening"; the manuscript has him walking the wheel
for about three years, six more after the war, then dying "in his twenty-sixth year", which does not add up. The
bio reports both. (4) **The copper penny.** Chapter 7 has Higaide give a copper penny to Waldrada's nephew for the
news of a sermon; chapters 14 and 16 have the same penny in Lantfrid's left sleeve and returned by Hiltrude "as the
coin he had once given a boy for the news of a sermon". Nothing says how it passed. The nephew's bio reports both.
(5) **The map against the manuscript.** The map prints Marnholt apart at the cliff top and the High Town, Middle
Town and Low Market as separate names; the manuscript makes Marnholt the whole city and the three its parts. The
mountains and glacier at the head of the map are not in the manuscript. A bridge with a gate-tower, a forge with
smoke and a hamlet with salt-pans are drawn without labels; the manuscript has a nine-arch bridge, the Low Forge and
the Salt Landing. The Gazetteer reports all this in its text and does not say the unlabelled drawings are those
places. (6) **Two sextons, one sheet.** The manuscript has a bell-loft sexton who tolls midnight and a "Hierarch's
sexton" in the almonry yard who feeds Brun oats; the sheet draws one man and captions him both ways. The page joins
them and says the manuscript does not. (7) **Two Odilos.** The steward of Tarnwald in this case shares a name with
the Hierarch Odilo of 2231 and 0202; Gerold's bio says they are different men and links the Hierarch. (8) **Ages
and looks are the sheets'** unless the manuscript gives them (Ansbert 41, Marl 35, Wolfram 33/34, Wido 23, Ricbert's
thirty years in practice, Theudebald 63/64, the two pages' 15, the basin boy's 11); each bio says which is which.
(9) **Theudebald's reign.** Chapter 1 has him ruling thirty-one years, chapter 12 and the sheet thirty-three. The bio
says so. (10) **Higaide's chronology follows 2231's** (three months at Vilarnau, nineteen years at Lasserra, the Stone
gone on the first morning of Averin); Case 0202 tells the end of the Stone differently and is already flagged as
unreconciled on the Kiyote Pair's page. 4181 was **not** tied to 0202 or to 4099 on the site, although the manuscript
says the same world as 4099; 4181 does share the Threefold Crown with 0202 and shows it as a Related Case there.
Ask the author whether to add either link. (11) **"Sisuka."** The manuscript's dawn-word is a woman's name, and 2231's
Shizuka is not connected to it anywhere; no page makes the connection. (12) **Pull-quotes** are all the manuscript's
own words (checked by script; three differ only in trailing punctuation: "I will think," "Feed the ox," and "I
thought of it three times,"), except where a bio says it is the sheet's. (13) **Principals** are a first pass, picked by how much of the
plot each carries; the author may want a different six. (14) Images: cover 900x1350; sheets and a
thumb for each of the 17 slugs; map `images/maps/sable-skin.jpg` with a 450w thumb; share images
`images/share/cover-4181.jpg` and `map-sable-skin.jpg`; every sheet was identified from its title strip before it
was filed (the upload order was not the display order). Originals were not committed. (15) The bios were written
after reading the manuscript in full, then every quoted or italicised phrase in them was checked against it by
script; what the script could not find is sheet-sourced and labelled as such.

**Subjects and records added to Case 4181 (37 + 15).** Branch `case-4181-more-subjects`, pull request. The author
sent, in three drops: 20 more character sheets ("additional character dossier for 4181 / add to repo"), 17 more
("second batch of character dossier for 4181 / continue"), and then 15 scene paintings with the publication-prep file
`The_Sable_Skin_publication.MD` ("this is the scene for 4181, and publication file for context / continue").
4181 goes from 17 subjects to 54 and from no records to 15; the site goes from 391 to 428 subjects and from 197 to
212 records. **Neither the manuscript nor the publication file was to hand for the bios**, which say so ("Written from
the sheet, from what the other Case 4181 pages already say, and from the character notes in the case's
publication-prep file; the manuscript itself was not to hand."), and state what is "the sheet's own". The
publication file (Part 2, a character bible with chapter-referenced Role notes; Part 3, the 15 image prompts) is
**not committed** (the repo is public), nor are the original images. `pages`, `genre` and `synopsis_html` are still
`EDITOR_*` placeholders; Part 4/5 of the publication file has material for them if the author wants it.

*Subjects.* Batch 1 (20): `hiltrude`, `gisalbert`, `journeyman-cooper`, `waldrada`, `girl-behind-the-bar`, `donkey`,
`abbess-of-the-vineyard-convent`, `the-mended-stirrup`, `sunnhild`, `one-eyed-lombard`, `ragnulf`, `berthar`,
`young-levy-archer`, `nurse-of-waldo`, `eschwin-aunt`, `carpenter`, `sacristan`, `rothari`, `theodard-of-lorrenne`,
`chlodio`. Batch 2 (17): `adalgund`, `waldo`, `gundobad-rotger`, `lantfrid`, `hagen-brandt`, `odilo-4181`, `aldemar`,
`ebbo-of-eschwin`, `peire`, `landings-priest`, `prior`, `berthars-two-sons`, `sentry-at-the-river-gate`,
`boy-with-the-cracked-knife`, `barge-hand`, `carter`, `drover-from-the-north`. All sit after `gerold` in the list.
Character slugs are one global namespace, so Odilo the steward of Tarnwald is `odilo-4181`, not `odilo` (the Hierarch of
2231 and 0202). Sheets are 980w with a 320w `-thumb`, progressive JPEG Q85, as before.

*Records.* 15, in chapter order, each with a `"title"` (sentence case, from Part 3 of the publication file), `alt` and a
`caption_html` that links the character pages: `the-black-salt-peddlers-trestle` (Ch. 2),
`one-hundred-and-forty-four-heaps` (2), `the-man-who-bowed-to-the-ox` (3), `the-broom-and-the-crucible` (4),
`the-third-stroke-in-the-proof-hall` (5), `prior-and-the-bow` (5), `what-the-taverns-called-it` (6),
`the-end-of-the-shingle` (7), `yoake-breaks` (8), `the-doorless-armory` (9), `the-bedchamber-with-no-door` (12),
`thirteen-strokes-at-the-altar-of-oaths` (13), `we-are-nobodys-and-we-are-sitting` (15), `the-nine-arches` (16),
`the-sable-skin-in-the-hall` (18). Images are `images/scenes/<slug>.jpg` (1000 px long edge) and `-grid.jpg` (450 px).
The uploads came in no particular order; each was matched to its prompt from a contact sheet before it was filed.
Where Higaide is in a scene he is linked to `characters/higaide.html` (first written as `books/2231.html`, before his page existed).

*Cross-links.* About 45 edits across the 17 older 4181 bios (Ansbert's "no sheet in this batch" sentence now links
Hiltrude, Lantfrid and Gundobad; the Duke's Pages gained a Sacristan sentence; Waldrada's Nephew gained "The
apprentice's own sheet draws the penny at his left cuff."), and the `sable-skin` Gazetteer and `threefold-crown`
lore now link the drover, Waldrada, Theudebald, Adalgund, Peire and Rothari, and the Landing's Priest's verdict.
`RELATED_THEMES`, `CONNECTED_CASES` and `PRINCIPALS` were not touched.

*What the publication notes settled* (and the bios now say): Prior is a female goose; Yoake is Higaide's broken
sword; the thirteen strokes are the crossings of the Ordeal between Theodard and Ebbo; the carpenter takes the
bedchamber door; the Landing's Priest's verdict of "forsworn" is the one Rothari declares void.

*Still hedged on the pages, and why:* the Countess's steward is taken to be Aldemar; the sentry's "boy from the
forge" and the Young Levy Archer's running figure are not asserted to be Lantfrid; the old man in the Boy with the
Cracked Knife's sheet is presumably Gundobad, but the beard differs; the Sacristan's goose is presumably Prior;
Berthar's "steward" is presumably Odilo; the Lombard's ox is presumably Brun; Peire is taken to be the boy of 2231
grown (hedged; the `peire-2231` page and the 2231 manuscript now agree on the age). **Discrepancies to ask the author about:** the Eschwin Aunt's sheet draws the Countess as a fair young
woman in blue, against Adalgund's own sheet; Brun's age (already item 3); Rothari's bedding stair (his sheet draws it
going down, the notes put it up the almonry stair); the carter in the notes may be two carters merged.

*Still no sheet, so no page:* Observer 614 and the sack. The Himuro and Vilarnau figures the publication notes list (the
Boy-Sovereign, the Child of Himuro, the Hired Witness, the Two Ministers, the Miller's Widow) are pages in Case 2231
(`boy-sovereign-of-himuro`, `kiyomaro`, `soroku`, `arikuni`, `sukenori`, `ermengarda`), and Higaide has one too
(`higaide`, 2231).

### Book: *The Uncounted Variable* (Case 0277)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0277`, as a pull request rather
than straight into `main`, from: the cover (`images/covers/0277.jpg`, tagline "Arithmetic. Shrimp. Unimportance.
Twenty-One. Chancellor.", used verbatim as the `hook`), 18 character sheets, then (a second drop) 3 more sheets and a
re-rendered Vara, 12 scene paintings and `character_reference.md`, then (a third drop) 5 more scene paintings, and the
manuscript `Case_0277_The_Uncounted_Variable_2026-10-17_0648AM_GMT7.md` (revision 4), which was used for the bios and
is **not committed** (the repo is public), nor are the original images. The author's briefs were "ADD CASE 0277 : THE
UNCOUNTED VARIABLE", "more character dossier for 0277 and scene / add MD file for context / continue" and "second
batch of the scene, continue". The reference file was used for context only (what a sheet draws) and is **not
committed**. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** The cover and the
manuscript agree on the title.

The premise, from the manuscript (not author-confirmed jacket copy): Vahlreth falls over eleven days (the 9th to the
19th of Havren) to the duke **Otwin**, three months after King **Sigward** was poisoned. His daughter **Hildegund**,
seventeen and unanointed, is the one obstacle under Vahlreth's own law, the Unbroken Blood, which voids a ducal claim
while a drop of the king's line breathes uncrowned. Her blood carries a "thinness" (the Catalyst, **The Hereditary
Marker**, class Mythic): in great fright it strikes through every branch that ends with her dead and leaves her the
one number remaining. It wakes in a burning corridor; the manuscript counts five confirmed activations. She flees
with the guard **Reinolt** to a pale hermit, **Vara**, who looks thirty, eats salted river shrimp and kills twenty
men at a ford and twelve in a clearing without ever giving anyone a true number. She reaches her uncle **Ulrich**'s
Hartenmark, spends nine years learning to rule through ledgers (from a windowless room off the treasury), survives
seven attempts (arrow, ford, clearing, wine, flagstone, carriage wheel, the Hush) and is recognised by six
chancellories and crowned. The Envoy is **The Auditor** ("Terrarium 0277-Vahlreth"), who never makes contact, files
three unfiled working notes and a closing log, and cannot categorise the variable. Religion: the Faith of Ardwen (the
Vigil) and, through Otwin, the Threefold Crown.

The cast: 21 subjects, in this order, the six principals first: `hildegund`, `vara` (was `vara-0277` until 2026-11-04), `otwin`, `reinolt`, `frida`,
`ulrich`, `sigward-0277`, `gero`, `adalger`, `hagen`, `gertrud`, `oderic`, `osgerd`, `baldric`, `the-under-cook`,
`emmerich`, `rosalind`, `erchanbald`, `the-hush`, `the-hereditary-marker`, `the-auditor`. The `PRINCIPALS` entry
is `hildegund`, `vara`, `otwin`, `reinolt`, `the-hereditary-marker`, `the-auditor`, a first pass. The Catalyst
and the Envoy both have records, so the Cultivator and Catalyst rosters list 0277 and their lore text gained one
sentence each. **Records:** 15, in chapter order, each with a `title` (sentence case), an `alt` that describes the
painting and a 41-53 word `caption_html` that links the subject pages: `the-second-stair`, `the-corridor-at-vahlreth`,
`the-second-river`, `the-low-table`, `a-bowl-of-unshelled-peas`, `twenty-men-at-the-ford`, `the-gate-of-hartenmark`,
`before-the-questions`, `tea-before-chairs`, `twelve-who-did-not-walk-back`, `a-wrongness-in-the-wine`,
`the-window-three-floors-up`, `behind-the-old-armory`, `a-cup-of-hot-water`, `are-you-the-queen-now`. Images are
`images/scenes/<slug>.jpg` (1000 px long edge) and `-grid.jpg` (450 px); sheets are 980w with a 320w `-thumb`; the
cover is 900x1350 and the square share image is `images/share/cover-0277.jpg`.

Cross-links: `RELATED_THEMES` row `("0277", "0202", "Same hermit: ...")`; a reciprocal paragraph on the
0202 `vara` bio (`characters/vara.html`; since 2026-11-04 the two Vara pages are one page and that paragraph is gone, §3); one sentence each in the `cultivator`, `catalyst`, `faith-of-ardwen` and
`threefold-crown` lore (Emmerich, the Keeper of Hartenmark's "sign worth remembering", Otwin's "unmarried cousin" of
a faith); and the automatic Related Cases (same catalyst class or faith) now show 0277 on `books/0000`, `0156`,
`0157`, `0188`, `0247`, `1153` and `1268`.

Judgment calls worth knowing: (1) **Vara of 0277 and Vara of 0202 are one person, as the author confirmed on 2026-11-04.** Both
pages, the Principals card and the `RELATED_THEMES` row now say so; before that they called it an inference from the
name, the pale thirty-looking man, the river shrimp and the matching sheets. The two pages were folded into one the same day
(`vara`, filed here, with 0202 in `ALSO_IN`, as `higaide` is); see the 2026-11-04 note in §3. (2) **Vara's sheets.** The first drop's sheet (with a staff) was replaced by the re-rendered sheet from the
second drop; the first was not kept. The author chose this 0277 sheet's portrait for the single Vara page; the
Case 0202 Vara sheet is no longer shown (its files are unused, §3). (3) **Slug collisions** (character slugs are one global namespace):
`sigward-0277` (the Triarch Sigward of Case 1268 is `sigward`; the bio says they are different men) and
`vara-0277` (0202's was `vara`; the two Varas are one man, so the slug `vara-0277` was retired and is now only a
redirect stub, §3). Hagen is `hagen`, not Hagen Brandt of 4181 (`hagen-brandt`). (4) **Hagen is Sigward's
poisoner.** The manuscript's revision note says so, Chapter 13 has the supplier "once in a king's cup and once on a
riverbank" and Chapter 23 "a riverbank poisoner named Hagen"; the bios read the chapters together. (5) **The Hush.**
The sheet calls the night "the fifth and final attempt"; the manuscript's own tally is seven, with the Hush last.
His appearance is unknown in-universe, the sheet says so, and his page says the sheet's face is not a likeness. (6)
**Frida:** the sheet says "lady's maid", the Cast List says chambermaid (the page uses the manuscript's word and
says the other is the sheet's); her sheet age is 26. **Adalger:** the sheet says royal guard, the Cast List says
soldier. **Reinolt:** the Cast List says "Guard" (only Gero is "Royal Guard"); his sheet labels a forearm scar
"poisoned-arrow", where the manuscript puts the arrow in his shoulder and the cut on his forearm at the ford. (7)
**Paintings against the manuscript.** The low-table painting shows Reinolt with a bandaged forearm, which the
manuscript gives him only later, at the ford. The ford painting shows Reinolt crouched with Hildegund, where the
manuscript has him fighting beside Vara; the "twelve" painting shows Hildegund and Frida crouched behind a shield,
which the manuscript does not stage. The captions follow the manuscript and the `alt` text describes the picture.
(8) **The Auditor** has no pronoun and no body in the manuscript, and the page follows it; the sheet's grey humanoid is
labelled the sheet's. The manuscript has **three** "Auditor's working note" interludes and the closing "Interlude
IV - Archival Log" (which holds the Custodian Diagnostic Log), so the pages say three working notes and a closing log.
(9) **Gero's pull-quote** ("Time takes the body, not the oath.") is the sheet's, not the manuscript's, and his page
says so. (10) **No sheet, so no page:** Wendel and Berthold (the two men-at-arms), the serving girl and the
carriage driver. (11) **Ages and looks are the sheets'** unless the manuscript gives them (Hildegund 17 at the fall,
26 at the shack visit and about 30 at the crowning are the manuscript's); each bio says which is which. (12)
**Quotes:** every quoted or italicised phrase in the bios and captions was checked against the manuscript by script;
the only three not found are the sheet's own ("lady's maid", "poisoned-arrow", Gero's line) and are labelled. (13)
**A fact-check by a separate reader** against the manuscript, after the first build, found 15 slips (for example
"four working notes", "the only child of Sigward", the Unbroken Blood "on his side", Reinolt "watching" the ford,
a "treasury clerk" Oderic, Frida "within four years"); all were fixed and the pages rebuilt. A few borderline
phrasings were left: Hildegund's bio says Gero "has already decided to stay" at the second stair, which follows
Chapter 1's "already decided ... that the arithmetic of his own life had come out roughly even". (14) **Principals**
are a first pass; the author may want a different six. (15) While this was being built `main` moved (the extra Case
4181 subjects merged), so the work was rebased onto it and rebuilt; the only conflict was in the Threefold Crown
lore sentence, resolved by keeping both.

### Book: *The Dog Is Not in It* (Case 0113)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0113-the-dog-is-not-in-it`, as a
pull request rather than straight into `main`, from: the cover (`images/covers/0113.jpg`, tagline "Warmth. Sign. Debt.
War. Unentered.", used verbatim as the `hook`), 42 character sheets (17, then 20, then 5, in three batches), the
manuscript `Case_0113_The_War_the_Dog_Never_Fought_2026-10-11_1705PM_GMT_7.md` and the publication-prep file
`The_War_the_Dog_Never_Fought_publication.MD`, both used for context and **not committed** (the repo is public), nor are
the original images. The author's briefs were "add case 0113 : The Dog is not in it ... include the description on the
page too", "batch 2 of the dossier / continue" and "batch 3, becareful of conflict because other ai instance have
access to the repo too". **`pages` is an untouched `EDITOR_*` placeholder; `genre` and `synopsis_html` are set (see 2 and
3 below).**

The premise, from the manuscript: Danjeri is a river kingdom (Soninke-coded West Africa) whose kings are made by the
Weighing, a rite that in four hundred years had never produced an unambiguous sign. The Envoy **Sana** (Observer 640),
disguised as a healer, requisitions an Immortal Cell (Mythic class, no larger than a date pit) for a dying boy, the
prince **Damba**, and loses it to his own dog, **Doni**, which then does not age for fifty years. Doni warms cold feet;
at the Weighing of the two sons it crosses the court and sits on the left foot of the second prince, **Sekou**, and a
young Recounter, **Mansa**, cries that the long debt is paid. The Chief Recounter **Fode** answers at the Second Asking
with "The account stands. The dog is not in it.", a spear kills the youngest prince, **Bakary**, and a war of two sons
follows (two years and five months in the manuscript; the Bantaran riders take the Ghelo salt-pans and the ford of the
Second Road). Fode pays the poisoner **Sira** four hundred weights to kill the dog on the Uncounted Day, the one day on
which nothing is entered anywhere; the second Observer, 1,451 (field name Yandé), arrives eleven minutes late.
Religion: the Kept Account.

The cast: 42 subjects, the six principals first, then roughly story order: `kolo`, `fode`, `doni`, `sana`, `sekou`,
`alassane`, `founding-ancestor`, `caravan-master`, `soriba`, `damba`, `tiemoko`, `household-recounter`, `balla`,
`sitting-elders`, `treasury-clerk-first-entry`, `awa`, `binta`, `sata`, `bakary`, `hawa`, `dembele`,
`bantaran-horse-lords`, `wardens-of-the-road-stations`, `treasury-clerk-household-accounts`, `nyeleni`,
`bantaran-poet`, `mansa`, `tuma`, `boy-at-the-market-gate`, `kassa`, `kassas-servant`, `mory`, `spear-thrower`,
`ghelo-pan-workers`, `captains-council`, `awas-riders`, `bocar`, `bocars-daughter`, `hawas-delivery-boy`, `sira`,
`awas-nephew`, `hawas-granddaughter`. The `PRINCIPALS` entry is the first six, a first pass. The book has a `catalyst`
record (**The Immortal Cell**, Mythic Class) and an `envoy` record (**Observer 640**, "Sana"); both cards link to a
character page that exists (the Cell to `characters/doni.html`, because the Cell has no page of its own; the Envoy to
`characters/sana.html`), so the Cultivator and Catalyst rosters list 0113 and Case 0188 shows a new automatic Related
Cases card ("Same catalyst class: Mythic"). No `RELATED_THEMES` row, lore sentence or other hand-written cross-link was
added. **There are no scenes** (`scenes: []`), no map and no gazetteer; none were sent. Images: the cover is 900x1350,
the square share image is `images/share/cover-0113.jpg`, and the sheets are 980w with a 320w `-thumb` (84 files).

Judgment calls worth knowing: (1) **Two titles.** The manuscript and the publication file are titled "The War the Dog
Never Fought"; the cover and the author's brief say "The Dog Is Not in It", and the site uses the cover title. The
manuscript's title does not appear on the page. "The dog is not in it" is Fode's sentence in Chapter Twelve, and his page
says it is the one the cover title takes. (2) **The description.** The author asked for the description on the page. It
is `synopsis_html` (four paragraphs, from the publication file), with two edits: its opening title "THE WAR THE DOG NEVER
FOUGHT" is replaced by the cover title in italics, and its closing line "Case 0113 in the Case Study archive." is
omitted (no other case carries one, and the case tag says so). Both are easy to reverse. (3) **Genre and pages.**
`genre` is "Fiction / Fantasy / Historical", the file's first BISAC choice (FIC009030). The file's other two, FIC028000
Science Fiction / General (matched on a third-party lookup, "confirm in Partner Center") and FIC009000 Fantasy /
General, were not chosen and nothing is confirmed. `pages` is still the placeholder. (4) **Status** is coming-soon with
no purchase link: the publication file is prep text, not a release. (5) **Slugs** are all new (character slugs are one
global namespace; no collisions). The two treasury clerks are `treasury-clerk-first-entry` (sheet age 26) and
`treasury-clerk-household-accounts` (34); the manuscript does not say whether they are one man, and both pages say so.
(6) **No sheet, so no page:** Observer 1,451 (Yandé, a major figure in Chapters Eight to Fifteen and the Interludes),
Queen consort Yarissa, the caravan-master Yero, Captain Wuro, Sory (Sata's brother, hanged), the woman who sells sleep,
the widow with the sandals and the other unsheeted extras. Where a bio needs them they appear as plain text and the
bio says they have no page. (7) **Provenance in the bios.** Plot comes only from the manuscript; every detail that only
the sheet gives (age, build, face, clothing, panel names, scene captions, printed lines) is introduced as "the sheet's"
and the last paragraph of each bio says which is which. Several sheets carry text that is not in the manuscript and is
labelled as the sheet's (Soriba's and Balla's pull-quotes, Alassane's "eldest surviving son", the Founding Ancestor's and
Awa's Nephew's "appearance invented"). (8) **Sheets against the manuscript**, all flagged on the pages: Binta's three
scenes draw Sekou as a small boy, which fits only the last; the Captains' Council sheet draws a dog beside the table
though the manuscript does not place it at the vote; Bakary's sheet has him kneeling; Sana's sheet draws a pale golden
dog where the manuscript says sand-coloured; Hawa's Delivery Boy's sheet scene is the kennel's back door where the
manuscript's one meeting is the back door of the Weighmaster's Table; Nyeleni has no pronoun in the manuscript, and the
page follows it though the sheet draws a bearded man. (9) **"Wardens"** is used for two bodies of men (the wardens on
the kennel wall, and Sekou's thousand called up from the road-stations); the sheet merges them, so there is one page and
it says the manuscript does not say they are the same men. (10) **Manuscript inconsistencies noticed, not "fixed".**
Reported on the pages: Sekou "at seven, on a cold night" teaching the dog (Chapter Twelve) against the dog choosing his
feet by itself (Chapter Six); Alassane's fish remembered after thirty-one years (Chapter Six) and thirty (Chapter Ten).
Only here: Kolo's age ("eleven or twelve" in Chapter Two, "twelve" in Chapters Eight and Fourteen; he dies at 79, eighteen
years after the dog, which makes 61 at its death, against twelve plus fifty); Sekou sits "thirty-one months" on the
stool (Chapter Thirteen) although the war is "two years and five months"; Chapter Fifteen puts Observer 1,451's appointment on "the twenty-sixth of Mavren" while the Uncounted Day
follows the last night of Mavren, and Sira meets the delivery boy on the twenty-eighth. The author may want to
reconcile these in the next revision. (11) **Fact-check.** Every quoted or italicised phrase attributed to the manuscript
was checked against it by script (all found; the phrases the script cannot find are the sheets' own titles, captions and
lines, which are labelled). All 42 bios were then read against the manuscript in full, by the session that wrote them:
separate-reader agents were tried several times over two days and each returned nothing, because of a usage limit. That read found 17
slips and all were fixed (for example a millet price stated backwards, a "first dose" the manuscript does not give, an
invented "breath he draws before he speaks", "the end of Chapter Fourteen" for its start, a teaser calling a dark ale
her grandmother's when the bio says the manuscript does not say so). **An independent reader has not checked them** and one would be
worthwhile. (12) **Length.** Sekou's and Fode's bios are long (about 800 and 730 words) because they carry most of the
plot; they could be trimmed. (13) **Principals** are a first pass; the author may want a different six. (14) While this
was built `main` moved three times; the branch had no commits yet, so it was fast-forwarded each time and checked
again for slug and image collisions (none).

### Gazetteers (new Archive group, 2365 + 4555 and 4417)

The author sent two map images and asked for them to go "into something else", not into the subjects or
records: *Illumaria* (shared by Cases 2365 and 4555) and *The Iron Stiletto War — Gazetteer* (Case 4417).
They are two new `LORE` entries (`illumaria`, `iron-stiletto-war`; the second was replaced on 2026-12-26 by `solis-and-the-six-provinces`, shared with Case 0987) in a new `group: "Gazetteers"`, so
they are listed on `gazetteers.html` (the Archive and the home page carry one link to it, not the maps). A
gazetteer entry carries two extra fields: **`map`** (`file`, the image slug under `images/maps/`, and
`alt`) and **`places`** (a list of `(name, note_html)` pairs). `lore_detail_body` hands any entry with a
`map` to **`gazetteer_body`**: the map (opens in the lightbox, group `maps`) beside "About the Map",
"Places" and "Appears In", then the usual "Cases Where This Appears". `lore_cases` still reads the case
slugs out of `appears_html`, so that paragraph must link `../cases/<slug>.html`. A case page whose slug
appears there gets a **Gazetteer** card (`gazetteer_cards_html`, `#gazetteer`) between Records and the
purchase panel. CSS is the "Gazetteers" section at the end of `css/style.css`. **A gazetteer's image need not be a map:** `map` also takes optional `about_heading` and `caption` (defaults "About the Map" and "Select the map to enlarge it."). No gazetteer sets them now: the one that did, `plinth-hall-of-ardenwake`, became a Case 0000B subject on 2026-11-23, so the fields are spare. **To add a gazetteer:** append a `LORE` entry with `group: "Gazetteers"`, `map` and `places`; the Gazetteers page, the Archive and home links, the search index and the case card all follow from it.

**The Case 2365 / 4555 link.** The author said they are the same kingdom, 2365 the founding of its
religion and 4555 many years after it. Recorded in four places: the Illumaria map page (which prints both
names, as the map does: *Vallombra / Illumaria*), a `RELATED_THEMES` row ("Same kingdom: Case 2365 is the
founding of its religion, Case 4555 is set many years after"), the Decree of Luminescence lore (which
points at the map), and the map's own "Appears In". Livia's epithet already read "Princess of Vallombra,
then Queen of Illumaria". The lore says "Three centuries on" while Observer 902's bio says "four centuries
of reports"; that disagreement was there already and has not been resolved.

**Place notes use only what the case files say.** Every note was written from the existing bios and
captions; a place the files never mention says "Marked on the map; no case file describes it yet" (Tanners'
Row, Furrow reserve, Round-bed, the Greywater and the Greywater crossing; the Stonewic Hills had the same line until Rathmore got a page, and its note now draws on him). Don't fill
those in from imagination; add a sentence when a manuscript names them. "Unknown Lands" is noted as such.
Two labels on the 4417 map are damaged and were left as printed (the eastern marches carries a doubled
"the"; the western "Lands" label is cropped by the margin); they are not mentioned on the site.

### Gazetteer of the Vessel of the Betrayed Host (Case 4420)

A third map, for Case 4420, is `LORE` entry `vessel-of-the-betrayed-host` (`group: "Gazetteers"`, image
`images/maps/vessel-of-the-betrayed-host.jpg` plus its `-thumb`), in the same shape as the other two, so the Archive
index, the home page's Archive list, the sitemap and a Gazetteer card on `books/4420.html` came with it.
**The map's printed banner still reads the old title, *The Thermal Vessel War*,** which Book 5 above says the author
renamed away from. The page title, slug, alt text and every other word of the site use *The Vessel of the Betrayed
Host*; the image was filed exactly as the author sent it. If the author wants the banner changed, replace
`images/maps/vessel-of-the-betrayed-host.jpg` (and the `-thumb`) under the same names and run
`python3 tools/make_share_images.py --force`. Printed on the map: Mount Skahr, House Skarth, Kettish, House Varga,
House Tolvin, the Broken Glacier, Cindale, Thornfield, Sumne, and the labels tundra, ice line, northern marches,
western march, southern marches and lowlands. Notes use only the case file: Mount Skahr (Observer 814, the
Dragon-Speaker, and Yvaine's climb), House Skarth, the Broken Glacier (Maros's hunt, and the existing record), Cindale
(the holdfast Yvaine spares), Sumne (Soren leaves it within the month), the tundra, the ice line (the black-fletched
arrow record) and the northern and southern marches (Maros's and Vane's countries). **Unfiled, and said so on the
page:** Kettish, House Varga, House Tolvin, Thornfield, the western march and the lowlands. The map does not label
Karhold Keep or Vane Keep, and the page says so rather than choosing a drawn castle for either; it does not say Sumne
is where Vane sits, only what the file says.

### Cast added to Case 0000B (*Sword of Valeria: The Empty Hand*)

Nineteen character reference sheets (`char.zip`) were added to the `0000b` stub. **No manuscript came with
them**, so `pages`, `genre` and `synopsis_html` are still `EDITOR_*`, there is no `catalyst`/`envoy`
record, and the bios use only what the sheets print. The sheets' setting: Ardenwake, a holy city besieged
eleven times; **Valeria** (the sword) is lifted at the eleventh siege by **the Anchorite** of the Vigil of
Ardwen after five centuries of failed attempts; the sheets' world includes Pax Aldrovana, the Corvane
Imperium, Rovain, Solvarre, Vosmark, Cassoria, Belnograd, Velmoro, the Sarnak Horde and the Tazenna
Reach. The inference that 0000B is the published form of the canon guide's *Pax Aldrovana* continuation
(see below) is now supported by the sheets themselves, which say &ldquo;Aldrovan (Pax Aldrovana)&rdquo; on
several of them.

In order: `the-anchorite`, `aveline`, `halvard`, `vasarion`, `aimeric`, `ganeth` (the six principals, and the
homepage wall), then `kest`, `massinen`, `berant`, `dorenzo`, `corse-0000b`, `wendrics-wife`, `wendrics-son`,
`yorbulan`, `branimir`, `coren`, `verrin`, `the-wounded-archer`, `the-vault-guard`. The principals are a first
pass, edit them freely. Judgment calls: (1) **`corse` was taken** by Case 0000's steward to King Wendric;
this sheet's Corse has the same office and the same king, so it is `corse-0000b` and links back to the
0000 page, but whether they are literally the same man is the author's call. (2) `wendric`, `valeria`
and `ardwen` are Case 0000 pages and are linked rather than duplicated; there is no 0000B sheet for Wendric
himself. (3) Verrin's and the Anchorite's sheets say outright that their appearance details are invented.
(4) The Anchorite's sheet names a second protagonist, **Xu Lian**, who had no page here. The author has since said the Anchorite is the main protagonist of 0000B; the bio now says so, and links Xu Lian's page, which was filed under Case 1153 (`xu-lian`). Xu Lian is **not** in the 0000B roster, since no 0000B sheet or manuscript describes him; add one when that material arrives. (5) Several
sheets show scenes (e.g. the Vault Guard's &ldquo;Witnessing&rdquo; panel) that the pages describe only by caption;
the bios deliberately stop where the sheets stop.

### Book: *Only a Little* (Case 0233)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0233-only-a-little`, as a pull
request rather than straight into `main`, from: the cover (`images/covers/0233.jpg`, tagline "Asked. Pictured. Obeyed.
Billed. Unclaimed.", used verbatim as the `hook`), 17 character sheets, the manuscript
`Case_0233_The_Obliging_Sky_2026-11-08_0659AM_GMT_7.md` (revision 6) and the publication-prep file
`The_Obliging_Sky_publication.MD`, the last two for context and **not committed** (the repo is public), nor are the
original images. The author's brief was "add Case 0233 : Only a Little". Main moved (PR #36, Case 0000B) while the work
was in progress, so the build was redone on the new `main` and the figures below are counted there. **`pages`, `genre`
and `synopsis_html` are untouched `EDITOR_*` placeholders**: nobody asked for the description on the page, and the
publication file's genre line (Fiction / Fantasy / Epic, Historical, Dark Fantasy) was not entered.

The premise, from the manuscript: Vashkeni is a mountain country of thirteen valleys, each held by a Warden, whose Threefold
Crown keeps three temples (Auron, Elara, Solan) and a Triple Synod at Samaghvto, the Place of the Gods. The Envoy, **Observer 506**
(field name Besarion the Fletcher), a thin, grey-eyed, slightly lame itinerant, asks **Ketevan**, Warden of the poorest
valley, Ormeli, for bread and leaves the Catalyst with her as a guest's courtesy: a grown, living bow (Mythic class) with
thirteen single-use arrows, worked by an unseen Receiver in the sky that returns the weather the archer's picture,
taken literally, requires and settles the difference against the nearest air no live request has claimed. Her
nine-year-old daughter Nestan takes it down and asks it for a little rain for her dog (the Nakuri pilgrim woman names
her the Little Asker). The Concordat of the Quiver then shares the twelve living arrows among the three gods, and the
dead thirteenth goes to Ketevan with the thirteenth seat's casting voice, as a joke. Every later request is larger
than the first: Zurab of Bakviri pours the Mother's cup out empty and a war follows; Guaram commands the Sword's
garrison at Samaghvto; the mastiff Lomi sleeps under the throne of a prince, later king, Mirdat; Observer 506 keeps a
stall of plain ash arrows at the Wine Gate for more than thirty years and, under the Directive, withholds one true
sentence. "Only a little" is the closing phrase of the rite the college speaks in unison at the moment of release,
and, in the Epilogue, the phrase said over the Fourth Cup. Religion: the Threefold Crown.

The cast (first lot): 17 subjects, the six principals first, then roughly story order (batches two and three added 27 more, see the §3 update of 2026-11-19; the cast is now 44): `ketevan`, `observer-506`, `mzia`, `zurab`,
`guaram`, `lomi`, `orvan`, `tinatin`, `levan-0233`, `rati`, `the-old-bow-tender`, `bakar`, `otia`, `gela`, `ioseb`,
`nakuri-pilgrim-woman`, `mesvana-mill-shrine-keeper`. The `PRINCIPALS` entry is the first six, a first pass; change it
if the author wants others. The book has a `catalyst` record (**The Thirteen-Arrow Bow**, Mythic Class) and an `envoy`
record (**Observer 506**, "Besarion the Fletcher"). The Bow had no page in the first lot, so its card linked to
`cases/0233.html` with a crop of the cover (`images/covers/0233-bow-thumb.jpg`); since batch three it links to
`subjects/the-thirteen-arrow-bow.html`. The Envoy's card links to `subjects/observer-506.html`. So the Cultivator and Catalyst rosters list 0233, and the case page
shows automatic Related Cases cards (same Mythic class, shared Threefold Crown). **Hand-written additions:** one
sentence each on the Cultivator, Catalyst and Threefold Crown pages (the Crown one links to Mzia and Ketevan). No
`RELATED_THEMES` row was added (none seemed justified). **There were no scenes at first; the 14 records came later (§3, update of 2026-11-20)**; there is no map and no gazetteer. Images: the
cover is 900x1350, the square share image is `images/share/cover-0233.jpg`, and the sheets are 980w with a 320w `-thumb`
(34 files).

Judgment calls worth knowing: (1) **Two titles.** The manuscript and the publication file are titled *The Obliging Sky*;
the cover and the author's brief say *Only a Little*, and the site uses the cover title. The manuscript's title does not
appear on the pages; it is named only in a code comment in `tools/build_site.py`. (2) **Scores of record.** Yield Score
**73 (Strong)** and Casualties **7,360 direct / 156,360 total** are copied as printed in the manuscript's header and
closing Archival Log, as the author asked for every case; the home counter picked them up (802,743 from 27 cases).
(3) **Slugs.** The sheet for Levan of Kharzeni is `levan-0233`, because `levan` is already taken (subject slugs share one
global namespace); his display name is "Levan of Kharzeni". The other 16 are new. (4) **No sheet, so no page** (16 of the
manuscript's named cast in the first lot): Nestan, Tsitela, Vache, Eliso, Gurgen, Otar, Sandro, Medea, Mirdat, Archil, Revaz, Bidzina,
Shio, Giorgi, Shalva and Tamaz. **All sixteen now have sheets and pages** (batches two and three); the plain-text mentions were relinked.
(5) **Provenance in the bios.** Plot comes only from the manuscript; every detail that only the sheet gives (age, build,
face, clothing, panel names, scene captions, printed lines) is introduced as "the sheet's", and each bio's last
paragraph says which is which. Pull-quotes are verbatim manuscript text, except where a sheet prints a line of its own
(Orvan, Zurab, Otia, Tinatin, the Mesvana keeper, the Old Bow-Tender), which is labelled as the sheet's. (6) **Sheets that
differ from the manuscript**, each said on its page: Mzia's age line (*44 at the Concordat; 73 at her last autumn*) folds
into one autumn what the manuscript spreads over two; Zurab's scene draws a crowned king on a throne where the manuscript
has an arrow laid on a table in a captured hall; Ioseb's sheet prints a fee schedule of flat prices where the manuscript
has a fifth plus expenses, and draws him sorting many shafts where the manuscript has him take one arrow; the Nakuri
woman's sheet puts a small child in her arms on a snowy hillside where the manuscript has the naming in the tower yard in
the dry summer; Otia's death at his wheel is the sheet's reading of what the manuscript leaves open; Guaram's two scenes
draw a king handing him a paper where the manuscript has the order in speech before dawn. (7) **A wrinkle in the
manuscript:** the Envoy's note says the first request is "the only one to have cost nothing", and Interlude III says the
three arrows burned in a forge are "the only arrows in the study to have cost nothing"; the Closing Note reconciles them
(the first request and the three burned arrows), and the pages follow the Closing Note.

### Book: *The Choir Beyond the Last Lamp* (Case 0333)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0333-choir-beyond-the-last-lamp`, as a pull request, from: the cover (`images/covers/0333.jpg`), 42 character sheets in three lots, 15 painted scenes, the manuscript (revision 15, about 69,000 words) and the publication-prep file, the last two for context and **not committed** (the repo is public), nor are the original images. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** Culture lines in the manuscript: Italy (Venetian precursors) and, for one carried-over subject, Court Heian Aristocracy (Japan). Religion: the Decree of Luminescence, with the Faith of Ardwen by reference only.

The premise, from the manuscript: the Ducate of Aquilucia is three hundred islands lit from the Great Beacon at Torrelume under the Decree of Luminescence, whose Lit Ring rule bounds a settlement with lamps, one every forty paces, and calls the ground beyond not evil but unaccounted for. **Agata Bellarmina**, Reckoner of Focolare, counts the overfull island and the Order moves the parish ("the Translation") to the hollow of Val Muta, where the Custodian, **Ubaldo**, a sexton cover, keeps a fence and a graveyard and the Catalyst, **The Responsorial Bloom**, an anomalous flora in a round pit of black stone, opens at dusk, takes whoever bends toward its warmth in about half a minute and sings them back the next evening in their own voices. The settlers light a Ring of one hundred and six lamps; it takes Ilario Sartor, a probationer of the lamplighters, on the twenty-first of Iverin, and Agata's brother Nico, a lamplighter, is buried at the sexton's fence; Gaudenzio Ferrante is the Legate; a foreigner with two swords tied shut, Higaide (carried over from Cases 2231, 0202 and 4181, no sheet here), asks the dead for their names; the Council of Nine Shoals, through its Tribune Domenica Ardizzon, asks what the Order is owed. The closing log gives seventy ingestions in the settlement period, **Yield Score 68 (Standard)** and **Casualties 46,300 direct / 108,200 total**, copied as printed.

The cast: the six principals (`agata-bellarmina`, `nicolo-bellarmina`, `gaudenzio-ferrante`, `ilario-sartor`, `ubaldo`, `the-responsorial-bloom`), then 36 more in roughly story order, as listed in the §3 update of 2026-11-27. `piero-0333` (the sheet prints "Piero") has the suffix because `piero` is Case 2365's. The `catalyst` card links to `subjects/the-responsorial-bloom.html`, the `envoy` card to `subjects/ubaldo.html`, so the Cultivator and Catalyst rosters list 0333. 15 records (§3). No map, no gazetteer. **Hand-written additions:** one sentence each on the Cultivator, Catalyst and Decree of Luminescence pages; no `RELATED_THEMES` row and no `ALSO_IN` entry (Higaide and Vara are not added; see the open questions in §3).

Judgment calls worth knowing: (1) **Sheet-versus-manuscript**: every bio's last paragraph says what the sheet adds (build, clothes, panel names, scenes) and where it differs; where a sheet prints an age the manuscript does not give, the page says so. (2) **Spellings**: the manuscript's cast list prints "Tom&agrave;" and "Nico Bellarmina"; the sheet for Nico prints "Nicol&ograve; Bellarmina", which the page uses as his name, and the slugs are `toma` and `nicolo-bellarmina`. (3) **The Lit Ring** is a doctrine sheet, filed as a subject; its plate slip (106 on an inset captioned Lamp Forty-One) is flagged on its page. (4) **Casualties** moved the home counter to 910,943.

### Book: *The Mouthless Knight* (Case 4467)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-4467-the-mouthless-knight`, as a pull request, from: the cover (`images/covers/4467.jpg`), 35 character sheets in two lots (36 sent, one left out, see §3), the manuscript (revision 6, about 34,000 words) and the publication-prep file (revision 4), the last two for context and **not committed** (the repo is public), nor are the original images. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** Culture lines in the manuscript: Baltic tribes and, for the Epilogue only, Anglo-Saxons (Aldrovan). Religion: the Faith of the Threefold Crown and, for the Epilogue only, the Faith of Ardwen. Mundane Class (4000-4999).

The premise, from the manuscript's Archival Log: the variable under test was a sworn priority, **the Law of the Standing Wood**, which put a kingdom's levy under the defence of a single grove before the crown and before its own farmers, and which for three hundred and eighty years had never been asked to carry a real cost. The Catalyst, a full-face respiratory mask of consumer grade from the surplus inventory of a younger civilisation (the priesthood of the Wood calls it **the Refusal**), "did not cause the collapse"; it introduced one alternative, "a means by which one man could stand between a village and a fire for the price of his lungs", and the law, applied to the letter, declined it on the thirty-fourth day of the fire. **Observer 526**, Custodian of a terrarium with no Observer for sixty years, hands the mask to a knight at the Pilgrims' Gate. The knight carries the basin village of Smilgai out of the Mother's smoke (144 survive: 55 carried, one to a trip, and 89 on their own feet once their Reeve gave leave, a distinction the village did not keep) and is executed on the fifteenth of Jorren by the Lord-Marshal **Skirmantas**, the sentence the successor kingdom's histories call "the Oath-Offering". The three hearths of the Threefold Crown (**Gedimas**, **Daumantas** and **Laimute**) proclaim the Rite of the Open Mouth, and the Mother-Warden signs it. The rain that ends the fire that night is an ordinary autumn front (the Closing Note); the kingdom is annexed in the third year after the fire, and the Epilogue ends behind a cathedral wall at Ardenwake with a cord of ninety knots. The log gives **Yield Score 64 (Standard)** and **Casualties 812 direct / 1,799 total**, copied as printed.

The cast: the six principals (`skirmantas`, `gedimas`, `daumantas`, `laimute`, `king-tautvilas`, `vilija`), then 29 more in roughly story order, as listed in the §3 update of 2026-12-01, and since 2026-12-03 thirteen more from the last sheets (Vaidas, Egle, the Refusal, the Eleven Pilgrims, the Young Lieutenant, the Third King, Zigmas, Granny Ona, Tomas, the Reeve's Youngest Son, the Woman Whose Husband Died, the Reeve's Wife, the King's Rider), 48 in all; the manuscript is now Revision 7 (§3 update of 2026-12-03). `the-quartermaster-4467` has the suffix because `the-quartermaster` is another case's. The `catalyst` card links to `subjects/the-refusal.html` (the mask got a sheet on 2026-12-03; before that it linked to `cases/4467.html` with a crop of the cover as its thumbnail, `images/covers/4467-mask-thumb.jpg`, now unused), the `envoy` card to `subjects/observer-526.html`, so the Cultivator and Catalyst rosters list 4467. **15 records** (the painted scenes, added 2026-12-02; titles, order and captions are Claude's, not the author's; see §3), no map and no gazetteer. **Hand-written additions:** one sentence each on the Cultivator, Catalyst, Faith of Ardwen and Threefold Crown pages; no `RELATED_THEMES` row and no `ALSO_IN` entry.

Judgment calls worth knowing: (1) **Title**: the cover's *The Mouthless Knight*, not the manuscript's *The Breath of the Grove*. (2) **Sheet versus manuscript**: every bio's last paragraph says what the sheet adds and where it differs; the differences are listed in §3. (3) **Manuscript wrinkles** (Ruta's "one exception", Mantas's mother's house, Kestas's "four words", the Northern Reeve's repeated sentence, Egle's cord) are flagged on the pages and left as printed. (4) **Casualties** moved the home counter to 912,742. (5) **Unsheeted people**: only the hermit is still plain text (Egle, Vaidas, Zigmas, Granny Ona and Tomas got pages on 2026-12-03).

### Book: *13 Waves* (Case 0813)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-0813-13-waves`, as a pull request, from: the cover (`images/covers/0813.jpg`), 17 character sheets (22 more sheets and 15 painted scenes followed on `case-0813-dossier-2`), the manuscript (**Revision 9**, titled *The Iron That Would Not Fall*, about 13,600 words) and the publication-prep file (built from Revision 6), the last two for context and **not committed** (the repo is public), nor are the original images. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** Culture line in the manuscript: Javanese (Sailendra). Religion: none named. Class: Mythic Class on the Catalyst card, **inferred** from the 0xxx pattern (no source file names a class; see §3).

The premise, from the manuscript: at the dry end of the season a mute itinerant scavenger, **Observer 731** (the Envoy; his number was 617 until Revision 8), sets one grey ingot of alien reflexive-lattice alloy at the gate of the empu **Wirandaka** and is paid a morning's rice. The alloy, **the Ember Fang's** metal, returns force in proportion to the force put in, keeps the account on the hand that put it there, and settles the whole balance on that hand the moment a contact leaves it nothing to push against. Wirandaka forges it into Kyai Baratala (thirteen waves, warm in the hand); his apprentice later forges the offcuts into Kyai Hening (thirteen waves, cool). The investigator **Kirana** spends a year building the case against Ranti, a hundred-and-thirty-year family grievance drives Girindra to war, the siege lasts thirteen days at the gate, and the final duel is thirteen exchanges. Both kris are destroyed together, in mutual discharge, at the door of the throne hall; Girindra dies and Baskara does not. The Observer files two interludes and a closing note, and on three mornings after the smithy stands empty he feeds a cat that was never his to feed. The log gives **Yield Score 55 (Standard)** and **Casualties 8,900 direct / 8,900 total**, copied as printed.

The cast: seven principals (`baskara`, `girindra`, `kirana`, `wirandaka`, `dyah-wisesa`, `the-ember-fang`, `observer-731`; a judgment call, see §3), then 32 more in roughly story order, 39 in all, as listed in the §3 updates of 2026-12-04 and 2026-12-07; every entry in the manuscript's dossier has a page. The `catalyst` card links to `subjects/the-ember-fang.html`; the `envoy` card links to `subjects/observer-731.html`. So the Cultivator and Catalyst rosters list 0813. **15 records** (the painted scenes, §3 update of 2026-12-07); no map and no gazetteer. **Hand-written additions:** one sentence each on the Cultivator and Catalyst pages; no `RELATED_THEMES` row and no `ALSO_IN` entry.

Judgment calls worth knowing: (1) **Title**: the cover's *13 Waves*, not the manuscript's *The Iron That Would Not Fall*. (2) **Observer 731, not the sheet's 617**: the newest manuscript wins over the older sheet. (3) **Sheet versus manuscript**: every bio's last paragraph says what the sheet adds and where it differs; the differences are listed in §3. (4) **The guardsman sheet's misprinted heading** ("Wirandaka") is flagged on the page. (5) **Casualties** moved the home counter to 921,642. (6) **Principals**: the seven are Claude's pick, not the author's. (7) **Painted scenes**: matched to manuscript phrases by Claude; the three places where a painting differs from the manuscript are said in the captions (§3).

### Book: *The Reclaiming* (Case 2112)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-2112-the-reclaiming`, as a pull request, from: the cover (`images/covers/2112.jpg`), 68 character sheets in four lots, the manuscript (**Revision 7**, titled *The Bone of the Sky Serpent*) and the publication-prep file, the last two for context and **not committed** (the repo is public), nor are the original images. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** Culture line in the manuscript: Maya-coded (Yaxumal / the Unbroken Coil; the Kʼanahal highland coalition). Religion: the Ahkin Synod of Kʼukumal (no lore entry on the site). **No class is stated** for the Catalyst.

The premise, from the manuscript: a 12-meter structural steel H-beam falls in the plaza of Yaxumal on a night of storm and is named **the Bone of the Sky Serpent**. Its one property is a refusal to be changed by flame. A custody dispute between the Nakom and the High Ahkin is never really settled; the smiths part the beam with wedges, from the second ruler's third year "sow" it through ordinary ore-iron, and by the campaign four generations later it is the diluted lineage, not the original mass, that fails. The consecration rite the Synod adopts changes nothing in the metal. **Observer 574, "the Carver"**, an itinerant jade-carver who carves his animals' eyes shut, watches it and files three unsubmitted notes.

The cast: nine principals (`kutamok`, `chuen`, `ah-ben`, `balam`, `tzunun`, `ix-kab`, `ixtal`, `the-bone-of-the-sky-serpent`, `observer-574`; a judgment call, see §3), then 59 more, 68 in all, as listed in the §3 update of 2026-12-12. The `catalyst` card links to `subjects/the-bone-of-the-sky-serpent.html`, the `envoy` card to `subjects/observer-574.html`, so the Cultivator and Catalyst rosters list 2112. **15 records (added 2026-12-13; §3), no map, no gazetteer.** **Hand-written additions:** one sentence each on the Cultivator and Catalyst pages; no `RELATED_THEMES` row, no `ALSO_IN` entry. `TIMELINE` has `("2112", 50, "Mayan", "grid")`.

Judgment calls worth knowing: (1) **Title**: the cover's *The Reclaiming*, not the manuscript's *The Bone of the Sky Serpent*. (2) **Observer 574, not the sheet's 551**: the newest manuscript wins over the older sheet. (3) **Sheet versus manuscript**: every bio's last paragraph says what the sheet adds and where it differs; the differences are listed in §3. (4) **Casualties** moved the home counter to 969,828. (5) **Principals**: the nine are Claude's pick, not the author's. (6) **No class label** on the Catalyst card, since none is stated. (7) **Records**: the 15 paintings arrived unnamed and unordered; titles (verbatim manuscript phrases), captions and order are Claude's, and the paintings were matched to manuscript moments by the publication file's image prompts and checked by eye. Where a painting differs from the manuscript the caption says so, or §3 does.

### Book: *The Ball Does Not Lie* (Case 4352)

Status: **Coming soon** (awaiting release; no purchase link). Added on branch `case-4352-the-ball-does-not-lie`, as a pull request, from: the cover (`images/covers/4352.jpg`), 16 character sheets and one painted scene (and, in a second pull request on `case-4352-batches-2-3`, 23 more sheets), the manuscript (**Revision 9**, titled *The Honest Ball*) and the publication-prep file, the last two for context and **not committed** (the repo is public), nor are the original images. **`pages`, `genre` and `synopsis_html` are untouched `EDITOR_*` placeholders.** Culture in the manuscript: Maya (the kingdom of Yaxmul, the Green Mound; Ti' Ha'). Religion: the Covenant of the Rolling Sun (no lore entry on the site). Catalyst class: **Mundane**, stated in the manuscript.

The premise, from the manuscript: the kingdom's whole judicial apparatus rests on the doctrine that *the ball does not lie*, while for a hundred years the House that winds the verdict balls has leaned every one a thumbnail toward the crown (the Ledger of Tunings keeps the record). A hollow, pressurized synthetic football, released by Observer 318 into a ditch at the last bend of the Salt Road, is carried home by the Weeping House's spider monkey, played with by a child, and presented at the Year-End Verdict in place of the crown's ball, which the monkey has dropped into the Mouth. It has no lean. The farmers of Ti' Ha' beat the champions of the crown 9-6, the Keeper of the Stair counts the Stair (211 crown wins of 214), the Reader falsifies it and later pays with his life, and the ball, kept alive by one journeyman's breath, is killed by a bone-awl splinter in the Replay. No ball the kingdom can make is believed again; a war over three aguadas destroys the water it was fought for, and the capital is abandoned in Year 5. **Observer 318, "the Salt Porter"**, watches from the fortieth riser and files three field notes.

The cast: ten principals (`the-honest-ball`, `ix-mucuy`, `yuk-chan`, `balam-tun`, `kan-kuy`, `chuen-4352`, `chak-ek`, `lakam-tok`, `yax-pasah`, `observer-318`; a judgment call, see §3), then 29 more, 39 in all (16 from the first lot, 20 from batch 2 and 3 from batch 3, as listed in the §3 updates of 2026-12-19 and 2026-12-20). The `catalyst` card links to `subjects/the-honest-ball.html`, so the Catalyst roster lists 4352; the `envoy` card is **Observer 318** (`subjects/observer-318.html`), so the Cultivator roster lists it too. **13 records** (`a-lamp-burning-in-daylight` from the first lot and 12 painted scenes added 2026-12-20; no painting yet for publication prompts 8 and 9; see the §3 update of 2026-12-20), no map, no gazetteer. **Hand-written additions:** one sentence on the Catalyst page and one on the Cultivator page (Observer 318); no `RELATED_THEMES` row, no `ALSO_IN` entry. `TIMELINE` has `("4352", 200, "Mayan", "proposed")`.

Judgment calls worth knowing: (1) **Title**: the cover's *The Ball Does Not Lie*, not the manuscript's *The Honest Ball*. (2) **The monkey is `chuen-4352`**, because `chuen` is Case 2112's High Ahkin. (3) **Sheet versus manuscript**: every bio's last paragraph says what the sheet adds and where it differs; the differences are listed in §3. (4) **Casualties** moved the home counter to 997,028. (5) **Principals**: the ten are Claude's pick, not the author's. (6) **Envoy**: Observer 318 has a card, a page and a Cultivator sentence since batch 2. (7) **Record**: the title is a verbatim manuscript phrase; the caption and the match to the manuscript moment are Claude's. (8) **Batches 2 and 3** (Drive folders B2 and B3, 20 + 3 sheets) are folded in; the Drive folder "char" holds only B1 (batch 1), B2 and B3.

### Cover-only entries added with it: Case 0000B and Case 2114

Both are `coming-soon` stubs in the same shape as 3312 / 3887 / 4442: cover,
`case_tag`, a one-line `hook` taken from the cover's own tagline, and the
bare `EDITOR_*` placeholders for pages, genre and synopsis; no cast, scenes,
`catalyst` or `envoy` record (so neither appears in the lore rosters). They
sit at the end of `BOOKS`, in the order the author listed them.

- **`0000b` &mdash; *Sword of Valeria: The Empty Hand*** (Case 0000B). The slug is
  lowercase on purpose (GitHub Pages URLs are case-sensitive); the on-page tag
  reads &ldquo;Case 0000B.&rdquo; Cover tagline: &ldquo;Want. Reflex. Ledger. Exception.
  Unrecorded.&rdquo; It appears to be the published form of the canon guide's
  *Pax Aldrovana* continuation of Case 0000 (guide &sect;6.1) &mdash; an inference
  from the tagline and the title, not something the author has said.
- **`2114` &mdash; *A Fraction of an Inch*** (Case 2114). Cover tagline:
  &ldquo;Arithmetic. Regalia. Convergence. Warning. Still uncounted.&rdquo; Nothing else
  is known about it here, and the canon guide has no entry for Case 2114.

### Book: *The Head She Asked For* (Case 0987)

Status: **Coming soon** (no purchase link). Added on branch `case-0987-the-head-she-asked-for` from 64 sheets, 15 paintings, the manuscript (revision 8) and the publication file; none of the originals or texts is committed. Religions in the manuscript: the Faith of the Threefold Crown (lore page) and the Faith of the Hundred and Eight Seats (no lore entry).

The premise, from the manuscript: a feathered browser strayed from a seeded colony is taken for a dragon, because every bell of the eastern marches happens to give the call of males of its line. Princess Aurelia of Solis, asked for in marriage before two hundred witnesses, asks Prince Amaury of Lisarre for its head; the hunt loses 377 of 610 men, mostly not to the animal. The cast is 63 subjects (61 filed here, plus Aurelia and Wren from Case 4417), 15 records. See the §3 update of 2026-12-25 for the judgment calls and open questions, and 2026-12-26 for the cover, the Timeline row and the gazetteer shared with Case 4417.

### Book: *It Is Only Wrapping* (Case 5314)

Status: **Coming soon** (no purchase link). Added on branch `case-5314-it-is-only-wrapping` from 73 sheets, 15 paintings, the cover, the manuscript (revision 7) and the publication file; none of the originals or texts is committed. Religions in the manuscript: the Wrapping (northern stream of the Faith of the Unspoiled) and the Kinfire; neither has a lore entry.

The premise, from the manuscript: an Envoy's sack of ration wrappers blows away, and a keeper of a measure-stone who has never said anything she did not believe sews 144 of them to her old cloak to keep the wind out. Because she cannot be lying, the lake-country takes her plain "it is a coat" for modesty, swears its oaths on the cloak and then on the Hall's brass copies, and comes apart when the ice breaks. 73 subjects, 15 records. See the §3 update of 2026-12-31 for the judgment calls and the points to check.

## 7. What's placeholder / incomplete right now

- Genres and page counts are settled for Books 1–4: 102 / 99 / 96 / 109
  pages, none carrying an unconfirmed-genre `editor-note` (chosen by
  Claude at the author's instruction). **Book 5 is the exception** — its
  `~123` pages and suggested genre were the SLAVE-4420 staging
  copy's own unconfirmed estimate, `editor-note` span and all; **resolved 2026-10-17**
  (130 pages, *Fiction / Fantasy / Epic*, given by the author).
- **0188 and 2140 are roster-only** (§6). Both are still `coming-soon`;
  0188's pages/genre are unconfirmed estimates, and 2140 has no synopsis,
  page count, or genre at all, no scene art (so its Scenes slider shows the
  "not yet added" placeholder), and no `catalyst` record. Wait for the
  author's confirmation before flipping either to `published`.
- The Iron Stiletto War's and The Vessel of the Betrayed Host's Google Books links
  both came in on their staging copies and haven't been opened by an AI
  (Google blocks automated fetches) — one click each confirms them.
- Every book now has a Scenes slider (8 / 19 / 19 / 11 / 17 images for
  Books 1–5), so the "not yet added" placeholder no longer shows on any
  page — it stays in the generator for any future book added without
  scene art. The
  Stolen Prince War's scenes are ordered chronologically by story event
  (discovery → founding-five deaths → the Widow → the Ember Judge →
  Vartaz's death → the war years → Nairi's Level 101 expedition), not by
  the order the art arrived in — if more scene art comes in later, slot it
  in by where the moment falls in the story, not just appended to the end.
- The chrome heels (Case 4417's Catalyst) have had a subject page since 2026-11-29 (`the-chrome-heels`); see §6, Book 4.
- The lore entry formerly called Catalyst Tier is now **Catalyst** (see §6, "Lore
  rosters"). The six classes and their case-number ranges are now listed on the
  Cultivator page as the weights of the Yield Score (§3, 2026-11-03); what separates
  the classes is still not described on the site beyond their names.
- The Stolen Prince War's manuscript cast is fully illustrated (35
  characters — see §6). If a genuinely new named figure turns up in the
  manuscript later, add them the same way; don't invent one in the
  meantime.
- Doron's quote and "first blow" claim were corrected once Berel's and
  Tamir's own sheets arrived and confirmed those details belonged to them,
  not him — see §6 for what changed and why.
- Contact page is real: Royal Road (author profile 1068950), Instagram
  @killythirsk, Threads @killythirsk (`SOCIALS` in the script, also used by the
  footer). There is deliberately **no email** — don't add one.
- The four earlier placeholder-only books (Ghost, Aldemark, Illumaria,
  Carbon Echo Beacon) that existed at one point are still not on the site.
  "More than a dozen novels" total were mentioned early on — only eight are
  live, plus 0188, 2140 and 3115 with a roster but no synopsis yet (§6).
- **Case 4438** (*The Heavenly Thunder-Serpent*) is live with a full cast,
  scene gallery, both roster records, its Google Books link and a confirmed
  page count (82); the link hasn't been opened by an AI. **Case 2114** is a
  cover-only coming-soon stub, **Case 0000B** is coming-soon with a 19-character
  cast but no pages, genre, synopsis or catalyst/envoy record, and **Case 0156**
  (*The Purging of Charsianon*) is coming-soon with a 26-character cast, 14
  scenes and both roster records but no pages, genre or synopsis (§6).
- **Case 3312** (*The Unclouded* in the manuscript; *The Debt Is Settled* on the site) is
  coming-soon with a 34-subject cast (all 32 of the manuscript's catalogued characters, plus
  the Grey Stone and the Garden of Kagetani), a catalyst record (the Grey Stone, on the Lore
  Catalyst page), a gazetteer, and no pages, genre or synopsis, no scenes or records, and no
  envoy record. Genzo and Chiyo carry `-3312` slugs because `genzo` and `chiyo` are other cases'
  people.
- **Case 4417** (*The Iron Stiletto War*) is published with a 44-subject cast (the package's characters, the
  Catalyst and the Great Concord). Two of the package's characters still have no sheet and no page: Colm and
  Halric. Nella (19, the servant girl with the poker, Chapter Four-B) is not the Kitchen Girl (15, Chapter Three-B).
- **Case 2365** (*The Decree of Luminescence*) is **published**: a 24-character
  cast, 15 scenes, both roster records, 88 pages and a Google Play Books link
  (not opened by an AI), merged via PR #1 and published on 2026-10-10. Its
  `synopsis_html` was drafted on 2026-10-12 (Claude, from the manuscript; not
  author-confirmed), its `genre` is still a placeholder, and its Catalyst has no
  sheet (§6).
- **Case 2231** (*The Stone of the Clean Hand*) is coming-soon with a
  58-character cast (the Catalyst has its own page, `the-kiyote-pair`, and its roster thumbnail is the
  Pair's own sheet), 14 records and both roster records, but no page count, genre or synopsis. Higaide,
  Arikuni, Yasutsugu and the rest of the principals have pages (§6).
- **Case 0247** (*The Tear of the Dragon*) is coming-soon with a 17-character
  cast, 11 records and both roster records but no pages, genre or synopsis (§6). The
  Xuanwu Kai's Son sheet has a garbled second traits block, and the manuscript contradicts itself on
  where Widow Bai was during the ambush.
- **Case 1153** (*The Second Hand*) is **published** (the author reported it live
  on Google Books on 2026-10-14 and gave the link; not opened by an AI), with a
  19-character cast, 13 records and both roster records; page count, genre and synopsis
  were added 2026-10-17 (§3). The manuscript title
  differs from the cover title (*The Eleven-Fingered
  Mercy*). Vazha, Bagrat and the unnamed kneeling figure are flagged in §6.
  The people the manuscript names with a real part to play all
  have pages; groups such as the three court doctors, the eleven escorts and the Vashtir
  raiders do not, and shouldn't be invented one by one.
- **Case 0277** (*The Uncounted Variable*) is coming-soon with a 21-subject cast, 15 records, a Catalyst and an Envoy
  record (so both lore rosters list it), but no page count, genre, synopsis or purchase link (§6). The Vara of this case
  is the Vara of Case 0202 (author-confirmed 2026-11-04); the Hush's "fifth" attempt, Frida's lady's-maid label, the
  low-table painting's bandaged forearm and the ford painting's Reinolt differ from the manuscript; all flagged in §6.
- **Case 0113** (*The Dog Is Not in It*) is coming-soon with a 42-subject cast, a Catalyst and an Envoy record (so both
  lore rosters list it), a description and a Fantasy / Historical genre taken from the publication file, but no page
  count, purchase link, scenes, map or gazetteer (§6). The manuscript is titled *The War the Dog Never Fought*. Observer
  1,451 (Yandé) and Queen Yarissa have no sheet, so no page; "wardens" names two bodies of men in the manuscript
  and has one page; several sheets differ from the manuscript and the manuscript has a few date slips; all flagged in §6.
- **Case 0233** (*Only a Little*) is coming-soon with a 44-subject cast, 14 records (titles, order and captions are
  Claude's, not the author's), a Catalyst and an Envoy record (so both lore
  rosters list it), but no page count, genre, synopsis, purchase link, map or gazetteer (§6). The manuscript is
  titled *The Obliging Sky*. The Vintner of Mesvana and Mesvana's Hound are sheet-only (not in the manuscript); several
  sheets differ from the manuscript; all flagged in §3 and §6.
- **Case 0333** (*The Choir Beyond the Last Lamp*) is coming-soon with a 42-subject cast, 15 records (titles, order and captions are
  Claude's, not the author's), a Catalyst and an Envoy record (so both lore rosters list it), but no page count, genre,
  synopsis, purchase link, map or gazetteer (§6). Higaide, the Hermit and the Hierarchs have no page here; several
  paintings and sheets differ from the manuscript, all flagged in §3 and §6.
- **Case 4467** (*The Mouthless Knight*) is coming-soon with a 48-subject cast, a Catalyst and an Envoy record (so both lore
  rosters list it), a cover and 15 records (titles, order and captions are Claude's, not the author's), but no page count, genre,
  synopsis, purchase link, map or gazetteer (§6). The title is the
  cover's, not the manuscript's *The Breath of the Grove*. Only the hermit has no page here;
  several sheets and paintings differ from the manuscript; all flagged in §3 and §6.
- **Case 0813** (*13 Waves*) is coming-soon with a 39-subject cast, 15 records, a Catalyst card (the Ember Fang, linked to
  its subject page) and an Envoy card (Observer 731, so both lore rosters list it), a cover, but no page
  count, genre, synopsis, purchase link, map or gazetteer (§6). The title is the cover's, not the manuscript's
  *The Iron That Would Not Fall*. Every dossier entry has a
  page; the principals are Claude's pick; all flagged in §3 and §6.
- **Case 2112** (*The Reclaiming*) is coming-soon with a 68-subject cast, 15 records, a Catalyst card (the Bone of the Sky Serpent, linked to its subject page, **no class stated**), the Envoy Observer 574 and a Timeline row (year 50), but no map or gazetteer. `pages`, `genre` and `synopsis_html` are placeholders; the principals (9) and the title are open.
- **Case 4352** (*The Ball Does Not Lie*) is coming-soon with a 39-subject cast (16 + 20 + 3), 13 records, a Catalyst card (the Honest Ball, Mundane Class), an Envoy card (Observer 318, the Salt Porter) and a Timeline row (year 200, proposed), but no map and no gazetteer. `pages`, `genre` and `synopsis_html` are placeholders; the principals (10) and the title are open.
- **Case 0987** (*The Head She Asked For*) is coming-soon with 61 subjects (plus Aurelia and Wren from 4417), 15 records, a Catalyst and an Envoy card. It has the author's cover, a Timeline row (year 737, proposed) and the gazetteer shared with Case 4417 (2026-12-26). `pages`, `genre` and `synopsis_html` are placeholders.
- **Case 4181** (*The Sable Skin*) is coming-soon with a 54-subject cast, 15 records and a gazetteer, but no catalyst
  or envoy record, page count, genre, synopsis or purchase link (§6). Higaide is the protagonist per the
  author; his page is `higaide` in Case 2231, linked from here and back (§6). Observer 614 and the
  sack have no sheet, so no page. The map's Marnholt differs from the manuscript's, Brun's
  sheet age does not fit the manuscript, and the copper penny is told two ways; all flagged in §6.
- **Case 3001** (*The Uncounted Dinar*) is published (Google Books, 65 pages; synopsis and hook written
  2026-10-23) with a 13-character cast and both roster records, and its genre (*Fiction / Fantasy / Epic*, given by the author), but no records (§6). The cover's tagline
  reads "Rice", probably a typo for "Price"; the sheets' owner counts for Nur and Qasim, Sulayman's
  private visit, Qasim's scar and the Akad's filing as a Subject are flagged in §6. Zaid has no
  sheet, so no page; Ibrahim ibn Nasr's page comes from Case 0202, and his age there (38) does not match
  3001 (about 55).
- **Case 1268** (*Independent Observation*) is coming-soon with an 11-character cast
  and both roster records and 15 records, but no page count, genre, synopsis or purchase link
  (§6). The manuscript title differs from the cover title (*The Eleventh Astral
  Dream*); the Cultivator Observer's place on the Envoys roster, the Case 0000
  echo, Adaltrude's vestment colours and Sigward's age are flagged in §6. There is
  no Auron sheet.
- **Case 0202** (*Fossa*) is coming-soon with a 27-character cast, both roster
  records and ten records (scene paintings), but no `pages`, `genre`, `synopsis_html`
  or purchase link (§6). The title on the manuscript differs from the cover (*The
  Sun-Turned Harvest*); more characters are expected from the author. Bertran's age,
  Kaneyoshi's days in the loft and the Stone's last use disagree with Case 2231 and
  are flagged on the pages and in §6; Vara's hair colour (sheet vs. package notes)
  is open.
- **Gazetteer of Solis and the Six Provinces** (4417 and 0987): 12 of its 21 places are unfiled (§3, 2026-12-26).
- **Gazetteers** (`illumaria`, and `iron-stiletto-war` until it was replaced on 2026-12-26): six places on these two maps had no
  case-file text yet (§6); add notes as manuscripts name them. The 4420 map's six unfiled places
  (Kettish, House Varga, House Tolvin, Thornfield, the western march, the lowlands) were filled
  from the manuscript on 2026-12-01 (§3). The 4420 map's banner still prints the old title (§6).
- **Case 3115** (*The Listening Water*) now has its full 24-character
  cast and fresh `catalyst`/`envoy` records (see the Book write-up above),
  but is still `coming-soon`: no confirmed `pages`, `genre`, or
  `synopsis_html`, and no scene art yet. Resolve the same way Books 1–4
  were once the author sends more.

## 8. Decisions already made — please don't relitigate these without cause

- **Book entries stack on phones.** At ≤ 36rem, `.entry--book` (books list and
  homepage) puts the cover above the title, tags and blurb, like a card, instead
  of cover-left/text-right. Character rows keep the side-by-side layout.
- **Images are deterred, not locked** — see §5. Full-size URLs stay in
  `data-full`. The author asked for images to be non-downloadable; the honest
  limit was explained to them.
- **Genres are Claude's call**, shown plainly with no "suggested" marker.
- **No email address anywhere on the site.**
- **Rosters** on lore/cultivator and lore/catalyst are generated from each
  book's `envoy` / `catalyst` record — see §6.
- **Homepage fullness:** a counts line, a cast wall (first six characters of
  each book) and a scene band (`HOME_SCENES`) were added because the site read
  as empty to a visitor; they draw only on existing images.
- **No login/CMS/upload feature.** Explicitly turned down as not
  achievable with any real security on a static site; GitHub repo access
  already *is* the access control. Agreed workflow: keep sending images
  through chat for someone with code execution to wire in.
- **Characters stay a vertical list; only Scenes slides horizontally**,
  and only for books that actually have scene art. This contrast was
  deliberate, discussed directly with the author.
- **Uploaded images are always resized/compressed before use**, never
  committed at original resolution (originals often run 3–6MB each; site
  copies run well under 1MB). Keep doing this for any new art.
- **Character portraits never get forced into a uniform crop** — see §3.
  This was a real bug found and fixed when the Ledger cast's more varied
  image proportions exposed a hardcoded ratio that had gone unnoticed with
  Valeria's more uniform set.
- **Always run `tools/build_site.py` from inside the `tools/` folder.**
  The script computes its own project root as two directories up from its
  own file location. Running a stray copy of the script from elsewhere
  (e.g. a copy left sitting one level up) silently writes output to the
  wrong place with no error — this happened once during development and
  had to be cleaned up. If output ever looks like it didn't update
  anything, check *where* the script actually wrote to before assuming the
  content itself is wrong.
- **Staging copies get merged into master, not swapped for it.** New books
  are built in a separate staging ("slave") copy of the site, named by case
  number (`0157.zip`, `4417.zip`), and then merged into `master.zip`. A
  staging copy is a fork of master from one moment in time, so it can come
  back *behind* master on everything else — the 0157 copy had no Ledger
  scenes or link, no Royal Road link and no clickable status tags; the 4417
  copy had no 0157 at all. Never overwrite master with one. Instead: take
  master as the base, splice in only the new book's dict (plus any lore
  text it changes), union the new image files (checking that no same-named
  file differs), regenerate, then diff the regenerated HTML against the
  previous master's — only the new pages and the pages the new book
  legitimately touches (`index.html`, `books.html`, the lore pages,
  cross-linked characters) should change.
- **Latest update (Case 0113 added — branch `case-0113-the-dog-is-not-in-it`, pull request, 2026-10-22/28).**
  The author sent the cover, the manuscript and the publication file "for context", and 17 character sheets ("add
  case 0113 : The Dog is not in it ... include the description on the page too"), then 20 more ("batch 2 of the dossier
  / continue") and 5 more ("batch 3, becareful of conflict because other ai instance have access to the repo too").
  Done: a full `0113` dict (42 `characters`, `catalyst` The Immortal Cell, `envoy` Observer 640, the author's
  description as `synopsis_html`, genre Fiction / Fantasy / Historical; `pages` left as the `EDITOR_*` placeholder; no
  scenes), a `PRINCIPALS` entry, and nothing else by hand. Images: 1 cover, 1 share image, 84 character files. Recount
  after rebuilding: cases 25 -> 26, characters 464 -> 506, records 227 (unchanged), sitemap 732 -> 775, awaiting-release
  15 -> 16; every local link resolves (28,428 checked), no duplicate character slugs, every quoted phrase checked
  against the manuscript by script, all 42 bios read against the manuscript (17 slips fixed), and the new and changed
  pages opened in Chromium at desktop and phone width. Only files that really changed were committed; the footer-stamp-only
  pages were left alone. The manuscript, the publication file and the original images were not committed. `main` was
  fetched before the work and before the push; the branch needed no merge. **Open questions for the author** are the
  numbered judgment calls in §6: the title on the page (cover title, not the manuscript's), the omitted "Case 0113 in the
  Case Study archive." line, the genre, the page count, and the manuscript's date slips.
- **Earlier update (more subjects for Case 2231 and the Kiyote Pair thumbnail — branch `case-2231-more-subjects`, pull
  request, 2026-10-22/23).** The author wrote "2231 / add the kiyote pair thumbnail
  is not right / add these dossier to 2231 please / manuscript added for context", with a screenshot of the Pair's
  card and 15 character sheets. Done: the Catalyst roster image is now `characters/the-kiyote-pair-thumb.jpg`; 15 new
  `characters` in the `2231` dict (Higaide first, after the Kiyote Pair), `higaide` added to `PRINCIPALS["2231"]`, new
  names linked at first mention across the 2231 and 0202 text, Higaide's `books/2231.html` links in the 4181 block repointed to his page,
  a rewritten 4181 `peire` second paragraph, Lo Rog links in Brun's bio and a record caption, and the wrong "no sheet"
  sentences in the 4181 block corrected. Images: 30 character files. Recount after merging `main` (which had
  gained Case 0277) and rebuilding: characters 449 -> 464, records 227 and cases 25 (unchanged), sitemap 717 -> 732; every
  local link resolves (26,870 checked), no duplicate slugs, key pages opened in Chromium at desktop and phone width.
  Only files that really changed were committed; the footer-stamp-only pages were left alone. The manuscript and the
  original images were not committed. **Open questions for the author** are the discrepancies in the 15-subject block in
  §6: Higaide's departure year, Peire's two sheets, Elis's lineage, the Examiner's report's shelf-time, the two unlabelled
  men on the Sōroku and Plum Gate sheets, and the Priests' Boys count.
- **Earlier update (Case 0277 added — branch `case-0277`, pull request, 2026-10-21/23).**
  The author sent the cover, the manuscript (revision 4) and 18 character sheets ("ADD CASE 0277 : THE UNCOUNTED
  VARIABLE"), then 4 more sheets, 12 scene paintings and a character-reference file ("more character dossier for
  0277 and scene / add MD file for context / continue"), then 5 more scene paintings ("second batch of the scene,
  continue"). Done: a full `0277` dict (21 `characters`, 15 `scenes`, `catalyst` The Hereditary Marker, `envoy` The
  Auditor; `pages`, `genre` and `synopsis_html` left as the `EDITOR_*` placeholders), a `PRINCIPALS` entry, one
  `RELATED_THEMES` row (0277 with 0202, same hermit), one sentence each in the Cultivator, Catalyst,
  Faith of Ardwen and Threefold Crown lore, and a reciprocal paragraph on the 0202 `vara` bio. Images: 1 cover, 1
  share image, 42 character files, 30 scene files. Recount after rebasing onto `main` (which had gained the extra
  4181 subjects) and rebuilding: cases 24 -> 25, characters 428 -> 449, records 212 -> 227, sitemap 680 -> 717; every
  local link resolves (26,007 checked), no duplicate character slugs, every quoted phrase checked against the
  manuscript by script, a separate reader's 15 corrections applied, and the new and changed pages opened in Chromium
  at desktop and phone width. Only files that really changed were committed; the footer-stamp-only pages were left
  alone. The manuscript, the character-reference file and the original images were not committed. **Open questions
  for the author** are the numbered judgment calls in §6, first among them whether the two Varas are one person.
- **Earlier update (more subjects and records for Case 4181 — branch `case-4181-more-subjects`, pull request, 2026-10-21/22).**
  The author sent 20 and then 17 more character sheets for 4181, then 15 scene paintings and the case's
  publication-prep file ("this is the scene for 4181, and publication file for context / continue"). Done: 37 new
  `characters` and 15 `scenes` in the `4181` dict (after `gerold`; `PRINCIPALS`, `RELATED_THEMES`, `pages`, `genre`
  and `synopsis_html` untouched), about 45 cross-link edits in the 17 older bios, and links added in the `sable-skin`
  and `threefold-crown` lore. Images: 74 character files and 30 scene files. Recount after rebuilding: cases 24
  (unchanged), characters 391 -> 428, records 197 -> 212, sitemap 628 -> 680; every local link resolves (25,901
  checked), no duplicate character slugs, and the new and changed pages were opened in Chromium at desktop and phone
  width. Only files that really changed were committed; the footer-stamp-only pages were left alone. The publication
  file, the manuscript and the original images were not committed. **Open questions for the author** are in the
  "37 + 15" block in §6: the Eschwin Aunt's Countess, Brun's age, Rothari's stair, the two carters, and the still-hedged
  identifications.
- **Earlier update (Case 4181 added — branch `case-4181-sable-skin`, pull request, 2026-10-17/18).**
  The author sent the cover (`41810_5x.jpg`), the manuscript, one map and 17 character sheets, with "add 4181 /
  gazetter / the main character are higaide from 2231 so make sure to link him to 4181 and vice versa / 17
  characters dossier attached / and last a cover". Done: a full `4181` dict (17 `characters`, no `catalyst` or
  `envoy`, no scenes; `pages`, `genre` and `synopsis_html` left as the `EDITOR_*` placeholders), a `PRINCIPALS`
  entry, one `RELATED_THEMES` row (4181 with 2231, same stranger), a new `sable-skin` Gazetteer `LORE` entry, one
  sentence in the Threefold Crown lore, and two reciprocal sentences on 2231 bios (`observer-618`,
  `the-kiyote-pair`). Images: 1 cover, 34 character files, the map and its thumb, 2 share images. Recount after
  rebuilding: cases 23 -> 24, characters 374 -> 391, records 197 (unchanged), sitemap 609 -> 628; every local link
  resolves (22,086 checked), no duplicate character slugs, and the new and changed pages were opened in Chromium at
  desktop and phone width with no horizontal overflow. Only files that really changed were committed; the
  footer-stamp-only pages were left alone, as before. The manuscript and the original images were not committed.
  **Open questions for the author** are the numbered judgment calls in §6, first among them whether Higaide gets a
  sheet of his own, and the three that touch the manuscript (Brun's age, the copper penny, the map's Marnholt).
- **Earlier update (Case 3001 added — branch `case-3001`, pull request, 2026-10-15).**
  The author sent the cover (`30010_5x.jpg`), the manuscript (revision 6) and 13 character sheets, with "read
  repo, add 3001". Done: a full `3001` dict (13 `characters`, `catalyst` The Dinar, `envoy` Observer 1140, no
  scenes; `pages`, `genre` and `synopsis_html` left as the `EDITOR_*` placeholders), a `PRINCIPALS` entry and one `RELATED_THEMES` row (3001 with 0202, same
  trader); no
  lore text changed (the Cultivator and Catalyst rosters pick the case up automatically, and Case 3115 gains a
  Related Cases card because both share a catalyst class). Images: 1 cover, 26 character files, 1 share image.
  Recount after rebasing onto `main` (which now holds 0202) and rebuilding: cases 22 -> 23, characters 361 -> 374,
  records 197 (unchanged), sitemap 595 -> 609; every local link resolves (21,391 checked) and the new and changed pages were opened in Chromium at desktop
  and phone width with no broken images (the home page's 13px horizontal overflow at 390px wide is on `main`
  too and was not touched). Only files that really changed were committed (the script, the new pages and
  images, `books.html`, `books/3115.html`, `characters.html`, `index.html`, the two lore rosters,
  `sitemap.xml` and these two docs); the footer-stamp-only pages were left alone, as before. The manuscript
  was not committed. **Open questions for the author** are the numbered judgment calls in §6, first among them
  the cover's "Rice." and the sheets' owner counts.
- **Earlier update (Case 0202 added — branch `case-0202-fossa`, pull request, 2026-10-15).**
  The author asked to add "Case 0202 : Fossa", a publication for the characters, said some also appear in
  2231, attached the manuscript, and sent the cast in two rounds ("first batch of the char : 17 char", then
  10 more characters and 10 scene paintings). Done: a full `0202` dict (27 `characters`, `catalyst` Strain
  H-202, `envoy` Observer 551, 10 `scenes`, `status` coming-soon, placeholders for `pages` / `genre` /
  `synopsis_html`), a `PRINCIPALS` entry, one `RELATED_THEMES` row (0202 with 2231), one sentence each in
  the Cultivator, Catalyst, Faith of Ardwen, Threefold Crown and Decree of Luminescence lore, and five
  reciprocal sentences on 2231 pages (`bertran`, `observer-618`, `villagers-of-vilarnau`,
  `the-kiyote-pair`, `kaneyoshi`). The 10 `scenes` carry the short `"title"` that PR #8 introduced. Images: 1 cover, its square
  `images/share/cover-0202.jpg`, 54 character files (27 slugs x full + thumb) and 20 scene
  files (10 x full + grid). `main` moved (Case 1268, PR #7, then Case 1268 records and the 4420 gazetteer, PR #8) while this was prepared, so the branch was rebased
  onto it twice and the counts re-measured after the second rebase: cases 21 -> 22, characters 334 -> 361, records 187 ->
  197, sitemap 557 -> 595; every local link resolves (20,865 checked) and the new and changed pages were opened in Chromium with no
  broken images or script errors. Shared-person rule: a man who is the same in both cases but told differently
  gets a separate cross-linked page (`bertran-0202`, like `aimeric-2231`). The manuscript and the publication
  package were not committed. `HOME_SCENES` was not changed. Only files that really changed were committed; the
  footer-stamp-only pages were left alone, as before.
- **Earlier update (Case 1268 records, Case 4420 gazetteer, gazetteer sharing and square link previews — branch `case-1268-records-4420-gazetteer`, pull request, 2026-10-14).**
  The author sent 15 scene paintings for Case 1268 and one map for Case 4420, and asked for the 1268 records, the
  4420 gazetteer, the gazetteers to be shareable like subjects, and book and gazetteer links to show a thumbnail on
  other platforms the way subject links do. Done: 15 `scenes` on the `1268` dict (each with an optional short
  `"title"`, §3); a `vessel-of-the-betrayed-host` `LORE` entry; a Share button on gazetteer pages; square preview
  images (`images/share/`, 24 files) wired into book and gazetteer pages through `share_image()`, with
  `tools/make_share_images.py` to make them; 15 x 2 record images and the map plus its thumb. Recount after
  rebuilding: cases 21 (unchanged), characters 334 (unchanged), records 172 -> 187, sitemap 541 -> 557; every local
  link resolves; the new and changed pages were opened in Chromium with no broken images. Only files that really
  changed were committed (the footer-stamp-only pages were left alone, as before). **Open questions for the author:**
  who the dreamer in the two moon paintings is, who the man in the burned village is, and whether the 4420 map's
  banner should keep the old title (§6). Link previews could not be tested on the live platforms from here.
- **Earlier update (Case 1268 added, Case 1153 published — branch `case-1268`, pull request, 2026-10-14).**
  The author sent the cover (titled *Independent Observation*), the manuscript
  (`Case_1268_The_Eleventh_Astral_Dream_2026-10-01_0518AM_GMT_7.md`, revision 1) and 11 character
  sheets, with "char included, manuscript included", and said Case 1153 is live on Google Books
  (`https://play.google.com/store/books/details?id=3IYZEgAAQBAJ`). Done: 1153 `status` is now
  `["published", "google-books"]` with its `google_books_url` (page count, genre and synopsis still
  placeholders); a full `1268` dict (11 characters, `catalyst` The Probe Network, `envoy` Cultivator
  Observer, no scenes) with a `PRINCIPALS` entry and one `RELATED_THEMES` row (1268 with 0000); one
  new sentence each in the Cultivator, Catalyst, Threefold Crown and Faith of Ardwen lore (the
  Cultivator lore also now says "Nearly every case has its own" Envoy). Images: 1 cover and 22
  character files (11 slugs x full + thumb). Recount after rebuilding: cases 20 -> 21, characters
  323 -> 334, records 172 unchanged, sitemap 529 -> 541; every local link resolves (18,881 checked)
  and the new and changed pages were opened in Chromium at desktop and phone width with no broken
  images (the home page's 13px horizontal overflow at 390px wide is on `main` too and was not
  touched). Publishing 1153 also changed its 19 character pages and 13 record pages (its case card
  is no longer muted; each record page gains a Read link) and the related-case blocks of 0000,
  0000B, 0156, 0157, 2140, 2231 and 4417. The manuscript was not committed. `HOME_SCENES` was not
  changed. Only files that really changed were committed; the footer-stamp-only pages (482) were left
  alone, as before.
- **Earlier update (Case 2231 — 25 more Subjects and 14 Records, branch `case-2231-records-v2`, pull request, 2026-10-13).**
  The author sent 14 scene paintings and 25 character sheets in two rounds, told us other AIs use the
  repo too, and asked us to watch the Subject and Record counts. `main` moved while this was prepared
  (0247 and 1153 were merged, then the Case 2365 synopsis), so the branch was brought up to date before the
  final rebuild and the counts re-measured: characters 298 -> 323, records 158 -> 172, sitemap
  490 -> 529; Case 2231 is now 43 Subjects and 14 Records. The 2231 dict gained 25 `characters` entries,
  14 `scenes` and a Catalyst roster `page` pointing at the new `the-kiyote-pair` page; `aimeric-2231` is a
  new slug because `aimeric` is taken (§6 has the full list and the judgment calls). Only the files that
  really changed were committed (the script, the new pages and images, `books/2231.html`, `characters.html`,
  `scenes.html`, `index.html`, `sitemap.xml`, `lore/catalyst.html`, 15 existing 2231 character pages and
  these two docs); the footer-stamp-only pages were left alone. Every local link resolves (18,419 checked).
- **Earlier update (Case 2365 synopsis — branch `case-2365-synopsis`, 2026-10-12).** The author asked
  for the missing synopsis of Case 2365 to be written from the manuscript (revision 3, re-attached in chat;
  the repo itself holds no manuscript files). Done: `synopsis_html` on the `2365` dict in
  `tools/build_site.py` is now three paragraphs in the house style (premise, the Roll and the Saltway,
  the Decree and the Corps' closing log), linking Severin, Faustin, Piero, Sigrid, Marcello and Livia;
  every figure in it was checked against the manuscript. `genre` is still a placeholder. The site was
  regenerated, but a rebuild restamps the build time and cache-bust query on all ~490 pages, so only the
  three files that actually changed were committed (`tools/build_site.py`, `books/2365.html`, this file);
  the next full rebuild will refresh the stamps everywhere.
- **Earlier update (Case 1153 + two gazetteers + the 2365 / 4555 link — branch `case-1153`, pull request).** The
  author sent the cover, the manuscript and 20 character sheets (19 used, one a duplicate) and 13 scene
  paintings for Case 1153, a re-send of the Case 2365 manuscript (the same revision 3), and two map images.
  They also said 2365 and 4555 are the same kingdom, that Xu Lian is in 0000B, that Observer 419 is also
  Case 2140's Observer, that the founding wielder is the boy of Case 0000, and that the Anchorite is the
  main protagonist of 0000B. Done: a full `1153` dict (19 characters, 13 scenes, `catalyst`, `envoy`) with
  a `PRINCIPALS` entry and four `RELATED_THEMES` rows; two gazetteer `LORE` entries and the `gazetteer_body`
  / `gazetteer_cards_html` code and CSS (§6); cross-link edits to the 0000B Anchorite, 0000 Boy and 2140
  Observer 419 bios; sentences in the Cultivator, Catalyst, Faith of Ardwen, Threefold Crown and Decree of
  Luminescence lore. Images: 1 cover, 38 character files, 26 scene files, 4 map files. Recount after
  rebuilding (against `main` after Case 0247 was merged in): cases 19 -> 20, characters 279 -> 298, records
  145 -> 158, sitemap 455 -> 490; every local link in every page resolves (16,945 checked), and the new pages were opened in Chromium at desktop and
  phone width with no overflow or broken images. `HOME_SCENES` was not changed.
- **Earlier update (Case 0247 — on branch `case-0247`, as a pull request).** The author sent the cover,
  the manuscript and 17 reference sheets for Case 0247 in one message, asking for the cover and then
  the cast, and then, in a second message, 11 record paintings, with an instruction to be mindful of
  other AIs working on the repo and of the subject and record counts. Done: a full `0247` dict (17
  characters, 11 scenes, `catalyst`, `envoy`) with a `PRINCIPALS` entry, a `RELATED_THEMES` row
  linking 0247 to 4438 through the Xuanwu Sect's founder Kang Yi, and one new sentence each in the
  Cultivator and Catalyst lore prose. Images: 1 cover, 34 character files (17 slugs x full + thumb), 22
  scene files (11 slugs x full + grid; full is 1000px on the long side, grid 450px, as in the existing
  scenes). Recount after rebuilding: cases 18 -> 19, characters 262 -> 279, records 134 -> 145 (the
  11 new records, and nothing else), sitemap 426 -> 455; every local link in every page resolves
  (16,582 checked). The manuscript was not committed. `HOME_SCENES` was not changed. Because another
  session may be working on `main`, this was not pushed there: `origin/main` was checked before the
  work started and again before the push (see the README entry), and every generated page, the
  sitemap and the counts are rebuilt from the script, so if `main` has moved, rebase the branch,
  re-run `tools/build_site.py` and take the regenerated pages rather than hand-merging them. Lessons
  kept: bios written after reading the manuscript and checked against it by script; every sheet and
  every painting identified from a contact sheet, not by position; the home cast wall is the first six
  subjects in list order; a record's Subject line comes from the characters its caption links, so a
  caption that names someone who is not in the picture needs an explicit `"subjects"` list (the
  Second Emptying and the Shepherd's Reckoning have one).
- **Earlier update (Case 2231 + Case 2365 link and pages — straight into `main`).** The author
  sent the cover, the manuscript and 18 character-dossier sheets for Case 2231, then, for Case 2365,
  the Google Play Books link and "88 page". Done: a full `2231` dict (18 characters, `catalyst`,
  `envoy`, no scenes) with a `PRINCIPALS` entry, a `RELATED_THEMES` row linking 2231 to 4099, one new
  sentence each in the Cultivator and Catalyst lore prose, and one in the Threefold Crown's
  `appears_html`; and `status`, `pages` and `google_books_url` for 2365, which makes it published
  (the author's link and page count are the confirmation). Images: 2 covers (the cover and the
  Catalyst thumb), 36 character files (18 slugs x full + thumb). Recount after rebuilding: cases
  17 -> 18, characters 244 -> 262, records 134 unchanged, sitemap 407 -> 426; every local link in
  every page resolves (15,393 checked), and the new and changed pages were opened in Chromium with no
  broken images. `HOME_SCENES` was not changed. Lessons: read the manuscript before writing the bios
  (the first draft had errors, now corrected and checked by script), and identify sheets by looking
  at them.
- **Earlier update (Case 2365 — on branch `case-2365-stub`, merged into `main` on 2026-10-09 via PR #1).** The author sent
  the cover, then 24 character sheets and 15 scene paintings in two batches through chat, plus the
  manuscript. Done: a full `2365` dict (24 characters, 15 scenes, `catalyst`, `envoy`) with a
  `PRINCIPALS` entry, one new sentence each in the Cultivator and Catalyst lore prose, and the Decree
  of Luminescence `appears_html` naming the case. Images: 1 cover, 48 character files (24 slugs x
  full + thumb), 30 scene files (15 slugs x full + grid). Recount after rebuilding: cases 16 -> 17,
  characters 220 -> 244, scenes 119 -> 134, sitemap 367 -> 407; every local link in every page
  resolves (14,685 checked), and the new pages were opened in Chromium. `HOME_SCENES` was not changed.
  Lesson from this run: the order of attached files does not necessarily match the order the images
  are displayed in, so identify each image by looking at it (a contact sheet), never by position.
- **Earlier update (4438 page count, 0000B cast, new Case 0156 — straight into master).**
  The author sent the whole site as `Dzulfaraaghaini.zip` plus `char.zip` (0000B),
  `0156.zip` + the cover + the manuscript, and the line &ldquo;4438 page number is 82&rdquo;.
  Done: `pages` for 4438 set to `"82"`; 19 characters added to the `0000b` stub and a
  `PRINCIPALS` entry; a full new `0156` dict (26 characters, 14 scenes, `catalyst`, `envoy`)
  placed after 3115, with a `PRINCIPALS` entry; one new sentence each in the Cultivator and
  Catalyst lore prose; one new sentence in the Faith of Ardwen's `appears_html`. Images: 1 cover,
  90 character files (45 slugs x full + thumb), 28 scene files (14 slugs x full + grid). Recount
  after rebuilding: cases 15 -> 16, characters 175 -> 220, scenes 105 -> 119; every local link in
  every page resolves. `HOME_SCENES` was not changed (no 0156 scene on the homepage band).
- **Earlier merge (Case 4438 + two stubs, straight into master).** No staging
  copy this time: the author sent the files with the request. Added: the full
  Case 4438 dict (synopsis, 19 characters, 15 scenes, `catalyst`, `envoy`,
  Google Books link), placed after 4555 so the published books stay grouped;
  two coming-soon stubs (`0000b`, `2114`) appended after 4442; an eighth
  `HOME_SCENES` entry (`the-solstice-ascension`); one new sentence each
  in the Cultivator and Catalyst lore prose. Images: 4 covers (three new, and
  `4420.jpg` replaced in place), 38 character files (19 slugs x full + thumb),
  30 scene files (15 slugs x full + grid). Case 4420's old cover was not
  otherwise touched. Recount after rebuilding: cases 12 -> 15, characters
  156 -> 175, scenes 90 -> 105; every local link in every page resolves.
- **Earlier merge (Case 3115 characters into master).** From a batch
  called `WEB CHANGE 3` (24 character-sheet portraits, plus the complete
  manuscript supplied only for context, per the author's own one-line
  instruction): the previously-empty Book, Case 3115 (*The Listening
  Water*), got its full 24-character cast — see the Book write-up in §6
  above for the complete list and plot summary — plus fresh
  `catalyst`/`envoy` summary dicts (**The Listening Water**, High-Concept/
  Cultural-and-Social; **Observer 471**, &ldquo;the Salt-Root
  Woman&rdquo;), written fresh the same way Book 5's were, so this book
  doesn't silently drop out of either lore roster. Cultivator and Catalyst
  lore prose each picked up one new line, the same pattern as the Case
  4420 merge. `pages`, `genre`, `synopsis_html`, and `status` were left
  untouched (still `coming-soon`) — this batch was characters only, no
  scene art and no publish-readiness signal from the author. No slug
  collisions with the existing cast, so nothing needed disambiguating.
  Images were a pure addition (48 new files, 24 slugs × full + thumb);
  after regenerating, only `books/3115.html`, `index.html`,
  `lore/cultivator.html`, `lore/catalyst.html`, and the 24 new character
  pages changed (the footer build stamp, which every rebuild refreshes on all
  pages, aside) — confirmed by diffing against the pre-merge master.
- **Earlier merge (0188 + 2140 rosters into master), plus revisions.** Two
  staging copies came back at once, both clean forks of master whose only
  differences were additions — checked with a full diff of `build_site.py`
  and a byte-compare of every shared image (no same-named file differed,
  and the two copies' new files didn't overlap). From the first
  (SLAVE-0188): the full Case 0188 dict (synopsis, 12 characters, 12
  scenes, `catalyst`, `envoy`) replaced master's empty stub, its 48 new
  images came across (24 character, 24 scene), and `HOME_SCENES` got a
  seventh entry (`the-granary-of-rats`). From the second (SLAVE-2140): the
  15-character cast replaced master's empty `characters` list for Case
  2140, plus 30 new character images (it had no scene art) — nothing else:
  no synopsis, no `catalyst`/`envoy`, no scenes. An `envoy` record for
  Observer 419 was written fresh (§6); a `catalyst` record deliberately
  was not, for lack of any art to point at. Both books stay `coming-soon`.
  The two large dict splices were done by script from the staging files
  rather than retyped, so the prose is byte-identical to them.
- **Retitle: *The Thermal Vessel War* → *The Vessel of the Betrayed Host*
  (Case 4420).** Author's request. One title field plus the single inline
  `<em>` mention in the synopsis; everything else follows from the title
  field on rebuild. No occurrence of the old title remains in the
  generated site or the script (it survives only in this file's history
  notes, marked as such).
- **Build timestamp in every footer.** `BUILD_TIME` (top of
  `build_site.py`) is computed with `datetime.now()` in GMT+7 each time
  the script runs and printed as "Site last built …" under the footer of
  every page (`footer_html`, styled by `.build-info`). It is never
  hand-edited or stored: it is simply when this version was generated,
  and because a revision on a static site only takes effect once it is
  rebuilt, it doubles as the "last revised" marker. The format matches the
  canon guide's own (`YYYY-MM-DD, HH:MMAM/PM GMT+7`). Note that
  `import build_site` from Python regenerates the whole site as a side
  effect (the script has no `__main__` guard), which also refreshes it.
- **Religion added to the lore.** Three new `LORE` entries — *The Faith of
  Ardwen* (`faith-of-ardwen`), *The Threefold Crown* (`threefold-crown`),
  *The Decree of Luminescence* (`decree-of-luminescence`) — drawn from the
  author's canon guide and written in the same glossary voice as
  Cultivator/Catalyst. They are the first entries to use `appears_html`
  (hand-written "Appears In" prose) rather than a `roster`, because a
  faith isn't one-per-book (Case 0157 alone carries two). Each carries
  `"group": "Religion"`, which `lore_index_html` uses to list them under
  their own **Religion** heading on `lore.html`; entries with no `group`
  (Cultivator, Catalyst) stay in the plain list above it. The Ardwen slug
  is `faith-of-ardwen`, not `ardwen`, so it can't be mistaken for the
  character page of the same name. The pages stick to what believers
  themselves would say: none states the Cultivator connection behind a
  faith's founding, since each book's own page is where that belongs and a
  glossary entry is where a new visitor lands first. Cross-links go to
  existing pages only (Ardwen, Valeria, Yudith, Doreth, the Ember Judge,
  Ambrose, the Third Grain courtroom judge, Aethelgard, Sarel, Fenn, the
  Drowned Road anchorite).
- **Earlier merge (4420 + 4417 scenes into master).** From the SLAVE-4420
  copy: an entirely new Book 5, then titled *The Thermal Vessel War*
  (Case 4420, since renamed — see Book 5 above) — 7
  characters (Yvaine, Kaelen, Maros, Corvus, Soren, Observer 814, and
  Duke Vane, disambiguated to the `vane-4420` slug since it's a different
  character from Book 4's own Vane) and a 17-scene gallery, published
  with the staging copy's own cover and Google Books link. That copy
  forked before master's `catalyst`/`envoy` roster-summary fields
  existed, so both were written fresh for this book (catalyst: **The
  Steel Flask**; envoy: **Observer 814**, &ldquo;the
  Dragon-Speaker&rdquo;) so Book 5 doesn't silently drop out of the
  lore rosters below. From the SLAVE-4417 copy: the **7 scenes Book 4's
  own dict was still missing** (`vane-by-candlelight`, `aurelia-at-the-
  great-concord`, `aurelia-crosses-the-hall`, `aurelia-on-the-throne`,
  `corvin-brings-the-dye`, `ophelia-in-the-corridor`,
  `beatrice-visits-aurelia`) — master had somehow been left at 4 despite
  SLAVE-4417 itself always having had 11; Book 4 is now the full gallery.
  Cultivator and Catalyst lore prose each picked up one new line for the
  Case 4420 data point, and `HOME_SCENES` got a fifth entry
  (`yvaine-in-the-south`). Images were a pure union, no conflicts. Book
  5's pages/genre are still the staging copy's own estimated/suggested
  values — unconfirmed, unlike Books 1–4 (see §7).
- **Earlier merge (0157 scene gallery into master).** The 0157 copy came
  back with one thing master lacked: the Stolen Prince War's 19-scene
  gallery. Its characters, synopsis, cover, page count and lore text were
  identical to master's (or behind it — no Ledger scenes or link, no Royal
  Road link, no clickable status tags, no Book 4), so only the 19-entry
  `"scenes"` list on the 0157 dict and its 38 image files (`<slug>.jpg` +
  `<slug>-grid.jpg` per scene) were taken. Images were a pure union with no
  conflicts, and after regenerating, `books/0157.html` was the only page
  that changed.
- **Earlier merge (0157 + 4417 into master).** From the 0157 copy: 18 new
  Stolen Prince War characters, newer text for five existing ones (Doron,
  Tirtzah, Vahan, the White Draught, the Golden Catacomb), and the synopsis
  wording that names Vartaz and Nairi. From the 4417 copy: Book 4 (13
  characters, 4 scenes, cover `4417.jpg`), published with the
  author-supplied Google Books link. The two lore pages' book
  cross-references were merged by hand. Images were a pure union with no
  conflicts.

## 9. Deployment

- Repo must be named `<username>.github.io` for GitHub Pages to auto-
  serve it at the root domain.
- **Upload the *contents* of this folder to the repo root — not this
  folder nested one level deeper.** This tripped the author up once
  already. `README.md` has the detailed steps.
- `.nojekyll` is already present at the root; keep it.
- Moving to Cloudflare Pages later: connect the repo, leave the build
  command empty, set output directory to the repo root. Nothing else
  changes.

## 10. Quick self-check after making changes

From inside the `tools/` folder:

```bash
python3 build_site.py
```

Then, from the project root, this catches the most common mistakes
(broken relative links) before you hand anything back (the old `books/`, `characters/` and `lore/`
folders hold redirect stubs; their links resolve like any other):

```bash
python3 - << 'EOF'
import re, os
problems, checked = [], 0
for dp, _, fs in os.walk("."):
    for f in fs:
        if not f.endswith(".html"): continue
        hf = os.path.join(dp, f)
        content = open(hf, encoding="utf-8").read()
        for m in re.finditer(r'(?:href|src)="([^"]+)"', content):
            url = m.group(1)
            if url.startswith(("http://", "https://", "mailto:", "#")): continue
            checked += 1
            target = os.path.normpath(os.path.join(dp, url))
            if not os.path.isfile(target):
                problems.append((hf, url))
print(f"checked {checked} local links:", "all OK" if not problems else problems)
EOF
```

And this catches duplicate character slugs, which the generator would
otherwise resolve silently by overwriting a page (it also matches the two
lore slugs; that's harmless):

```bash
python3 - << 'EOF'
import re, collections
src = open("tools/build_site.py", encoding="utf-8").read()
slugs = re.findall(r'"slug": "([^"]+)", "name":', src)
print([s for s, n in collections.Counter(slugs).items() if n > 1] or "no duplicate character slugs")
EOF
```

If you have a real browser available (e.g. Playwright), it's worth
actually clicking through anything you change rather than just reasoning
about the CSS/JS — that's how the flex-stretch image distortion bug, the
forced-aspect-ratio crop bug, and the wrong-output-directory bug all got
caught during this build, well before the author ever saw them.

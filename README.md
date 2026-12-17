# Μάθε Μπριτζ – learn.heraklion-bridge.gr

Learning material of the Heraklion Bridge Club (Όμιλος Μπριτζ Ηρακλείου): lecture slides and interactive quizzes, all in Greek. It is a plain static site (HTML/CSS/JS, no build step) served by GitHub Pages at **https://learn.heraklion-bridge.gr**. The club's main website (www.heraklion-bridge.gr) stays on WordPress and links here.

## Contents

The site has the same left sidebar and footer as the club's homepage (logo and name linking to www.heraklion-bridge.gr, «Αρχική σελίδα Ομίλου», Μάθε Μπριτζ, Μαθήματα, Quiz, Για παίκτες, theme button; icons only below 1180px, a top bar with a menu button on phones), white cards on an off-white background, and a «Υλικό» sidebar with counts and search on every page.

| URL | What | Files |
|---|---|---|
| `/` | home page: rows for Μαθήματα, Quiz and Για παίκτες | `index.html` |
| `/lectures/` | central menu **Μαθήματα**: lists the lesson cycles (Α, Β and Γ) with their unit counts | `lectures/index.html` |
| `/lectures/a-kyklos/` | **Α κύκλος Μαθημάτων**: the eight units with their slide counts | `lectures/a-kyklos/index.html` |
| `/lectures/b-kyklos/` | **Β κύκλος Μαθημάτων**: the eight units with their slide counts (`empas`, `antam-amyna`, `agorastika-ergaleia`, `anoigmata-fragmou`, `apli-paremvoli`, `alles-morfes-synagonismou`, `synagonismos-fragmou-1nt`, `pliros-synagonistikes-agores`) | `lectures/b-kyklos/index.html` |
| `/lectures/c-kyklos/` | **Γ κύκλος Μαθημάτων**: its units with their slide counts (so far `kontr`, `stayman-transfer`, `dynata-anoigmata`, `agora-slem`, `veltionontas-tin-krisi`, `prochorimena-agorastika`) | `lectures/c-kyklos/index.html` |
| `/lectures/<unit>/` | lecture slides ([reveal.js](https://revealjs.com) 5.1.0, stored in `lectures/vendor/reveal/`) | `lectures/<unit>/index.html`, `lectures/deck.css`, `lectures/deck.js` |
| `/quiz/` | central menu **Quiz**: lists the cycles with their unit counts | `quiz/index.html` |
| `/quiz/a-kyklos/` | **Quiz Α' Κύκλου Μαθημάτων**: the eight quizzes with their question counts | `quiz/a-kyklos/index.html` |
| `/quiz/b-kyklos/` | **Quiz Β' Κύκλου Μαθημάτων**: the eight quizzes with their question counts (`empas`, `antam-amyna`, `agorastika-ergaleia`, `anoigmata-fragmou`, `apli-paremvoli`, `alles-morfes-synagonismou`, `synagonismos-fragmou-1nt`, `pliros-synagonistikes-agores`) | `quiz/b-kyklos/index.html` |
| `/quiz/c-kyklos/` | **Quiz Γ' Κύκλου Μαθημάτων**: its quizzes with their question counts (so far `kontr`, `stayman-transfer`, `dynata-anoigmata`, `agora-slem`, `veltionontas-tin-krisi`, `prochorimena-agorastika`) | `quiz/c-kyklos/index.html` |
| `/quiz/<unit>/` | one quiz per unit | `quiz/<unit>/{index.html,questions.js}` |
| `/paiktes/symvaseis/`, `/paiktes/symvaseis/<ομάδα>/<σύμβαση>/` | **Συμβάσεις** (a sub-menu of «Για παίκτες», so `noindex`; the old `/symvaseis/…` URLs are redirect stubs): one list of all conventions (a `.sub-head` heading with a line per group; the sidebar shows the conventions without the groups; `/paiktes/symvaseis/<ομάδα>/` is a redirect stub to the list), each with the bidding tree (read-only `<details>` tree, `assets/ctree.js` adds «Σύμπτυξη/Ανάπτυξη όλων»), the replies in tables and two worked examples with all four hands (`.deal`) and the auction (`.auction`, dealer North). Now: «Μετά από άνοιγμα 1NT» with Stayman, Jacoby transfer and Lebensohl. To add a convention, copy a page under `paiktes/symvaseis/meta-anoigma-1nt/`, add it to `SITE.conventions` in `assets/site.js` (sidebar and search), and to the list page under its group heading (not to `sitemap.xml`: `/paiktes/` is not indexed) | `paiktes/symvaseis/**/index.html` |
| `/paiktes/` | hub for players who finished the lessons or play already. Διανομές, Συμβάσεις, Κουίζ and Υλικό are greyed out as «Σύντομα»; the page is `noindex` and not in the sitemap | `paiktes/index.html` |
| `/paiktes/karta-symvaseon/` | **Κάρτα συμβάσεων**: a printable convention card builder (form, live preview, print / PDF). No server: it saves in the browser (localStorage), can be saved as a `.json` file, opened from a file or shared as a link (the card is encoded after the `#`, so nothing is sent anywhere). Defaults button, suit symbols (`!s !h !d !c`) and user-added conventions are built in | `paiktes/karta-symvaseon/{index.html,convention-card.js}` |
| `/paiktes/systimata/` | **Συστήματα**: a bidding-system editor (tree of calls with their meanings and replies, table view, print / PDF). Same approach as the card: saved in the browser, `.json` file or share link (up to 500 calls) | `paiktes/systimata/{index.html,systimata.js}` |
| `/mathites/`, `/lectures/mathima-1/`, `/lectures/mathima-2/`, `/quiz/mathima-1/`, `/quiz/mathima-2/`, `/quiz/mathima-5/`, `/quiz/mathima-6/` | old addresses that only redirect (links to them were shared); they must stay | `mathites/index.html`, `lectures/mathima-*/`, `quiz/mathima-*/` |

Units are named by topic and numbered in teaching order, **restarting at 01 in each cycle** (Α: 01–08, Β: 01 `empas`, 02 `antam-amyna`, 03 `agorastika-ergaleia`, 04 `anoigmata-fragmou`, 05 `apli-paremvoli`, 06 `alles-morfes-synagonismou`, 07 `synagonismos-fragmou-1nt`, 08 `pliros-synagonistikes-agores`, Γ: 01 `kontr`, 02 `stayman-transfer`, 03 `dynata-anoigmata`, 04 `agora-slem`, 05 `veltionontas-tin-krisi`, 06 `prochorimena-agorastika`, …) (shown as «Ενότητα NN» in titles and list rows; URLs have no numbers): `vasika-tou-mpritz`, `kanones-agoras`, `epilogi-symvolaiou`, `anoigma-1xa`, `technikes-ektelesis`, `anoigma-1-mazer`, `xemplokarisma-chromatista`, `anoigma-1-miner`; cycle Β: `empas`, `antam-amyna`, `agorastika-ergaleia`, `anoigmata-fragmou`, `apli-paremvoli`, `alles-morfes-synagonismou`, `synagonismos-fragmou-1nt`, `pliros-synagonistikes-agores`; cycle Γ: `kontr`, `stayman-transfer`, `dynata-anoigmata`, `agora-slem`, `veltionontas-tin-krisi`, `prochorimena-agorastika`.

Shared parts: `assets/site.js` (rail, «Υλικό» sidebar, search, footer: **edit `SITE` at the top**), `assets/style.css`, `assets/quiz.js` (the quiz engine), `assets/stats.js` (statistics, see below). The slide decks use only `lectures/deck.css` / `deck.js` and have no rail.

## Editing

- **Units and cycles:** the sidebar («Μαθήματα → Α κύκλος», «Quiz → Α' κύκλος») and the search are built from `SITE.cycles` at the top of `assets/site.js`. The list pages are plain HTML rows: `<a class="res" href="../<unit>/">` with a CSS thumbnail (`<span class="thumb">` with `<span class="tc">` cards), a `<p class="meta">`, `<h3>`, description and `<span class="go">`. A new *cycle* = a new entry in `SITE.cycles`, a folder like `lectures/b-kyklos/` and `quiz/b-kyklos/` (copy the Α pages), and one row in each central menu. A quiz's result screen links back to its cycle's quiz list through `back` at the top of its `questions.js` (default: Α' κύκλος).
- **Players' area (`/paiktes/`):** rows with `class="res soon"` are placeholders; turn one into `<a class="res" href="…">`, create the folder (`paiktes/<section>/…`) and add it to `SITE.players` in `assets/site.js` (`pages` = pages directly under «Για παίκτες», `sections` = sub-menus with a list of pages). The finished Συμβάσεις (20 pages, with their CSS: `.seq` tables, `.conv-list`, `.level-tag`) and Υλικό pages are kept on the git branch `paiktes-content` (written for the previous design; bring them in with `git checkout paiktes-content -- paiktes`, merge the CSS by hand and adapt the markup to the `res` rows).
- **Light / dark theme:** the moon/sun button at the bottom of the left sidebar (`.theme-btn`, built in `assets/site.js`). The choice is kept in `localStorage` (`theme`); without a choice the device's `prefers-color-scheme` is used. The dark palette is `:root[data-theme="dark"]` in `assets/style.css` (screen only, printing stays light); use the colour tokens (`--surface`, `--soft`, `--border`, `--text2`, `--link`…) instead of hex colours in new rules. Cards and the felt table (`.tc`, `.pcard`, `.deal`) stay white/blue in both themes. The head script `document.documentElement.className+=' js'…` sets `data-theme` before the first paint, keep it in new pages. The lecture decks (reveal.js, `lectures/deck.css`) are light only.
- **Sidebar and footer:** `SITE.rail`, `SITE.club` (the way back to the club's homepage: logo and the first button) and `SITE.footer` in `assets/site.js`; keep them in step with `SITE.footer` in the homepage's `assets/site.js`. Addresses starting with `https://` are used as they are (links to the club's site).
- **Quiz questions:** plain text in `quiz/<unit>/questions.js` (instructions at the top of the file). The page picks changes up automatically.
- **New quiz:** copy `quiz/epilogi-symvolaiou/` to `quiz/<topic-slug>/`, edit `questions.js` and the texts in `index.html`, then add a row to `quiz/a-kyklos/index.html`, an entry to `SITE.cycles` and the address to `sitemap.xml`. Set `next` in the previous quiz's `questions.js` to `{ label: '…', href: 'quiz/<topic-slug>/' }`.
- **Slides:** each slide is a `<section>…</section>` in `lectures/<unit>/index.html` (units are numbered 01, 02, 03… in teaching order). Building blocks (styled in `lectures/deck.css`): `<div class="example">`, `class="fragment"`, playing cards `<span class="pc">♠K</span>` (add `red` for ♥ ♦). **New deck:** copy `lectures/vasika-tou-mpritz/`, replace the slides, add a row in `lectures/a-kyklos/index.html`, an entry in `SITE.cycles` and the page in `sitemap.xml`. The project skill `lecture-from-summary` (`.claude/skills/`) does all of this from a summary PDF and checks it with `check.py`.
  Shortcuts while viewing: arrows/Space = next/previous, **Esc** = overview, **F** = full screen, **?** = help; add `?print-pdf` to the address to print or save as PDF.
- **Convention card fields:** the form fields, the list of conventions and the «τυπικές τιμές» (defaults) are the `SECTIONS`, `CONV_GROUPS` and `DEFAULTS` lists at the top of `paiktes/karta-symvaseon/convention-card.js`.
- **Suit symbols:** `assets/suits.js` gives the card and the systems tool a small palette (♠ ♥ ♦ ♣ NT) under the focused text field, Greek replacement by the first two letters plus a space (σπ ♣, κα ♦, κο ♥, μπ ♠, χα/ντ NT, πα PASS), the English `!s !h !d !c`, and quick bids such as `1s` → 1♠ in the «Δήλωση» field of Συστήματα, and `HBSuits.help()`: one short line plus a hidden «?» with detailed examples.
- **Backup reminder and undo:** `assets/backup.js` shows a notice with «Λήψη αρχείου» when changes exist that were never downloaded as a file (data lives only in the browser); the systems tool also has «Αναίρεση / Επανάληψη».
- **PDF:** the card and the systems tool build their PDFs in the browser with `assets/pdf.js` (jsPDF and a DejaVu Sans subset in `assets/vendor/pdf/`, loaded only when a PDF is requested).

## Preview on your computer

```bash
python3 -m http.server 8000
```
then open http://localhost:8000.

## Publishing (GitHub Pages + `learn.heraklion-bridge.gr`)

1. Repository → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `(root)`.
2. DNS for `heraklion-bridge.gr`: add a **CNAME** record `learn` → `heraklion-bridge.github.io` (the GitHub organization `heraklion-bridge`) (in Cloudflare set it to *DNS only*).
3. **Settings → Pages → Custom domain**: `learn.heraklion-bridge.gr` (the `CNAME` file in this repo already says so), then tick **Enforce HTTPS** once it is offered.

## Credits

Quiz questions and slides are based on lesson summaries of the first cycle. reveal.js is MIT-licensed (`lectures/vendor/reveal/LICENSE`).

## Statistics

Anonymous, cookie-free usage statistics via [GoatCounter](https://www.goatcounter.com): dashboard at https://heraklionbridge.goatcounter.com (log in with the club's account). `assets/stats.js` injects the script; it is loaded by `assets/site.js` (all normal pages) and `lectures/deck.js` (slides). Page views give visits per page. Custom events (paths in the dashboard): `quiz-start/<unit>` (first answer given), `quiz-finish/<unit>` (result screen reached), `quiz-score/<unit>/<correct>-of-<total>` (score histogram) and `deck-end/<unit>` (last slide reached). Localhost is ignored by GoatCounter. To remove the statistics, delete `assets/stats.js` and the `loadStats` call in `site.js` / the block in `deck.js`.

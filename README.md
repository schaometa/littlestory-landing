# LittleStory — Landing Page

Static marketing landing page for the LittleStory Android app
(`com.littlestory.app`), built from the app's own source code rather than a
PRD summary. No build step, no framework, **zero JavaScript** — one HTML file
plus pre-optimised imagery.

Target: `https://littlestory.readbuddyapp.com/`

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The whole page. Critical CSS is inlined in `<head>`; no external CSS/JS. |
| `assets/` | WebP screenshots (`620px` wide, 2× for a ~310px slot), illustration style art, icons, `og-cover.jpg` (1200×630). |
| `robots.txt` | Allows everything except `/tools/`; points at the sitemap. |
| `sitemap.xml` | Home + the two live legal pages, with image sitemap entries. |
| `site.webmanifest` | PWA-ish metadata + `theme-color`. |
| `tools/gen_assets.py` | Regenerates every image in `assets/` from the real device screenshots in `PIC/宣传图素材/手机截图/` and the app's icon assets. |
| `tools/validate.js` | Serves the folder, audits the rendered page (meta, JSON-LD, heading order, image alt/intrinsic size, overflow) and writes `tools/preview-*.jpg`. |
| `tools/shots.js` | Captures viewport-sized screenshots down the whole page, for layout review. |

## Preview locally

```bash
cd D:/littlestory/littlestory-app   # for the local Playwright + Chrome
NODE_PATH="D:/littlestory/littlestory-app/node_modules" \
  "C:/Users/dong/.workbuddy/binaries/node/versions/22.22.2-2/node.exe" \
  D:/littlestory/littlestory-landing/tools/validate.js
```

`validate.js` exits non-zero and prints the offending element when anything
fails. Regenerate imagery with:

```bash
"C:/Users/dong/.workbuddy/binaries/python/versions/3.13.12/python.exe" tools/gen_assets.py
```

## SEO implementation notes

- **Title / description** lead with the highest-volume exact phrase
  (`bedtime stories for kids`) and carry the differentiator (`in a parent's voice`).- **One `h1`**, then `h2` per section and `h3` per card — a logical outline,
  not a stack of styled `div`s.
- **Structured data** (`@graph`): `Organization`, `WebSite`, `MobileApplication`
  with `featureList` + three `Offer`s, and `FAQPage` mirroring the on-page FAQ.
  No `aggregateRating` — no real reviews exist yet, and inventing them would be
  both dishonest and a guideline violation.
- **Keyword placement**: hero `h1`, hero lede, every section `h2`, image `alt`
  text and the FAQ answers all use natural variants (`personalized stories for
  children`, `read aloud`, `kids' story library`, `voice cloning`, `toddler
  bedtime stories`) — no stuffing, no hidden text.
- **Crawlability**: `canonical`, `robots` with `max-image-preview:large`,
  internal anchor links from the header/footer, `sitemap.xml` + `robots.txt`.
- **Social**: absolute `og:image` (1200×630, declared width/height), full
  Twitter card set.

## Performance / a11y notes

- Zero JS; one inline stylesheet; hero WebP is `preload`ed with
  `fetchpriority="high"` (it is the LCP element). Everything below the fold is
  `loading="lazy" decoding="async"`.
- Every `<img>` carries explicit `width`/`height`, so there is no layout shift.
- Fonts load non-blocking (`media="print"` + `onload`) with a `<noscript>`
  fallback and a system-font stack behind them.
- Verified: no horizontal overflow at 14 viewport widths from 320px to 1920px.
- Contrast: body copy 12.1:1, secondary copy 5.7:1, accent text 5.9:1. The CTA
  keeps the **app's own** `#F43B8A → #D946EF` gradient — it clears WCAG AA
  because the button label is 19.2px bold, which qualifies as large text (3:1
  threshold). Do not shrink that label below 18.66px bold, or the gradient stops
  being compliant and would have to be deepened.
- Skip link, semantic landmarks, visible focus rings, `aria-label`s on every
  icon-only control, decorative images marked `alt=""`, and a
  `prefers-reduced-motion` guard.

## Visual language

The page has to look like the product it is selling. Screenshots are the
strongest asset on the page, so the page borrows **the app's own palette** and
lets the artwork supply the colour:

- **Ground**: `#FFF9F0` cream plus soft pastel section tints drawn from the
  app's own theme options — blush `#FFF1F7`, lilac `#F5F0FF`, mint `#EFFBF5`,
  sky `#EFF7FF`. One tint per section, never a decorative gradient wash.
- **Ink**: plum `#3D2B4F` (the app's text colour) with `#6E5C80` secondary, and
  the app's rose as the single accent. No neon, no second hue.
- **Type**: Fredoka (display) + Nunito (body) — both rounded, matching the app's
  rounded UI type. Two families, no more.
- **Screenshots** are mounted in **white rounded frames** (11px padding, 30px
  radius, 21px inner radius) with a single soft shadow tier — the same way the
  app presents its own cards. Every image on the page gets this treatment.
- **Layout** is what keeps it from reading as a template: left-aligned numbered
  section heads, a hairline **ledger** for feature lists instead of an
  icon-card grid, a pull-quote, and captions with plate numbers.

⚠️ **Rejected direction — do not repeat.** A Stripe-Press-style "warm editorial"
  pass (bone paper, ink near-black, serif type, hard 0-radius edges, no frames)
  was built and thrown away: for a children's bedtime product it reads
  *antique*, and the ink-on-bone neutrals actively clash with the pastel app
  screenshots. Editorial restraint is the right move for a publishing or B2B
  brand, not for this one.

⚠️ Still avoided (the user's original brief): template gradients and neon, the
  uniform white-card grid with an icon square at the top, capsule/badge rows,
  centred display headings, and shadow stacking (exactly one shadow tier for
  artwork, one for buttons).

## Deploy checklist

0. **Strip the local preview editor's annotations** (the IDE preview panel adds
   `data-page-node-id="…"` attributes to the file while it is open — inert, but
   they should not ship):

   ```bash
   python -c "import re,pathlib;p=pathlib.Path('index.html');s=p.read_text(encoding='utf-8');p.write_text(re.sub(r'\s+data-page-node-id=\"[^\"]*\"','',s),encoding='utf-8')"
   ```

1. Upload `index.html`, `assets/`, `robots.txt`, `sitemap.xml`,
   `site.webmanifest` to the web root for `littlestory.readbuddyapp.com`
   (**not** `tools/`).
2. Ensure `/privacy` and `/delete-account` still resolve — the backend already
   serves them (`littlestory-backend/static/`), and the footer links to them.
3. Enable gzip/brotli and a long `Cache-Control` on `/assets/*` (the filenames
   are stable; add a hash if you switch to per-deploy cache-busting).
4. Confirm the Google Play listing is live before pointing the CTAs at
   `https://play.google.com/store/apps/details?id=com.littlestory.app`.
5. Submit `https://littlestory.readbuddyapp.com/sitemap.xml` in Google Search
   Console and request indexing for the homepage.

## Copy conventions

- **No "AI" framing anywhere** (user decision, 2026-09-10). The page never says
  the app is "AI-powered" or that "the AI does X" — that reads like a spec sheet.
  Say what happens instead: *"LittleStory writes the tale, illustrates it page by
  page, and reads it aloud"*, *"LittleStory reads the photo"*, *"the scene
  becomes part of the tale"*.
  **Single exception: the `<title>` tag**, where the search term is worth keeping —
  `LittleStory: AI Bedtime Stories for Kids in a Parent's Voice` (exactly 60
  characters, so Google does not truncate it). Everything else — body copy, meta
  description, OG/Twitter titles, meta keywords and JSON-LD — stays AI-free, so
  `\bAI\b` matches exactly once in the whole file. Do not let it spread back into
  the visible copy.
- **No capsule/badge/pill rows.** The user explicitly rejected tag rows as
  "boxy and meaningless". Concrete option lists belong in the card that owns
  them (e.g. the five theme artworks sit inside the "Five story themes" card).


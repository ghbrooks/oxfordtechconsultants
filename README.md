# Oxford Tech Consulting — website

A single-page, hyper-fast static site. No build step, no framework. Inline CSS, tiny vanilla JS.

## Files

```
index.html               the site (HTML + inlined CSS + JS)
404.html                 branded not-found page
CNAME                    GitHub Pages custom-domain marker
robots.txt               search-engine directives
sitemap.xml              single-URL sitemap
favicon.svg              the Spire mark
og-image.jpg             social share card (1200×630)
george-hero.jpg          hero background (landscape crop)
george-portrait*.jpg     About-section portrait (JPEG, 600w + 1200w)
george-portrait*.webp    same portrait as WebP (served preferentially)
```

## Deploy

Currently hosted on **GitHub Pages** from `master` at
`github.com/ghbrooks/oxfordtechconsultants`, with `CNAME` mapping the
domain. Push to `master` = deploy. No build step.

Local preview: `npx serve .`

## Analytics & Search Console

- **Google Search Console** — domain verified via DNS TXT record. Data
  appears at `search.google.com/search-console`. Search-side data only
  (queries, impressions, clicks). No on-site tracking, no cookies.
- **On-site analytics** — none currently. The Plausible snippet in
  `<head>` is commented out awaiting a Plausible account (or swap for
  a free alternative like GoatCounter / Umami). Uncomment lines 86–88
  of `index.html` once you have one, or delete the block if you
  don't want on-site analytics at all.

## Contact form

Wired to a Google Form (form ID
`1FAIpQLSeB1wcxL0DhRsuORsZgkkP3OAZEw9t_alezEM0UC9W8rGnyIA`).
Submissions land in the Form's responses spreadsheet. Test once after
any deploy. If the Form is ever recreated, re-extract the four
`entry.NNNNNN` IDs from `FB_PUBLIC_LOAD_DATA_` in the Form's viewform
HTML and update the `<form>` in `index.html`.

The phone number in the contact aside is JavaScript-assembled at
runtime from two obfuscated `data-*` attributes so scrapers regexing
the raw HTML can't find a phone-shaped digit run. The `<a>` becomes a
real `tel:+447777705108` link after DOM ready.

## SEO — already in place

- Title, meta description, canonical, `robots.txt`, `sitemap.xml`
- Open Graph + Twitter card with `og-image.jpg`
- JSON-LD `ProfessionalService` + `Person` (areaServed: Oxford,
  Oxfordshire, UK; sameAs: LinkedIn, GitHub)
- JSON-LD `FAQPage` (eligible for FAQ rich results in Google)
- Semantic HTML, single `<h1>`, alt text, `width`/`height` on all
  images (no cumulative layout shift)

**Optional last 1%**: self-host the three Google Fonts as WOFF2 to
remove the two `fonts.googleapis.com` requests. Small perf win.

## Domain

Canonical: **oxfordtechconsultants.com** (plural — matches the GitHub
repo name and the email address). Referenced in `<link rel=canonical>`,
Open Graph, JSON-LD, and every internal absolute URL.

## Brand quick-reference

- **Oxford Blue** `#002147` · **Ink** `#12161D` · **Paper** `#F6F4EE`
- **Orange** `#C2410C` for text/buttons (WCAG-AA on light);
  `#FB6107` (brighter) reserved for the logo mark, favicon, share image
- **Display** Bricolage Grotesque · **Body** Hanken Grotesk ·
  **Mono** JetBrains Mono
- **Mark** The Spire (`favicon.svg`)

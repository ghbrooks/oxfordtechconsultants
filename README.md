# Oxford Tech Consulting — website

A single-page, hyper-fast static site. No build step, no framework. Lighthouse should land ~95–100 once fonts are self-hosted (optional).

## Files
```
index.html        the whole site (HTML + inlined CSS + tiny vanilla JS)
george-hero.jpg   hero / about photo (greyscale, 1500px, ~165 KB)
og-image.jpg      social share card (1200×630)
favicon.svg       the Spire mark
robots.txt        search-engine directives
sitemap.xml       one-URL sitemap (update <lastmod> when you edit)
```
Keep them all in the same folder.

## Deploy (pick one — all free)
- **Cloudflare Pages / Netlify / Vercel:** drag the folder in, or connect a Git repo. No build command; output dir = the folder. Then point oxfordtechconsulting.com at it (the domain is registered but currently parked).
- **Locally:** `npx serve .`

## Before you go live — replace these (all quick)
1. **Contact form** — `action` is `https://formspree.io/f/your-form-id`. Make a free Formspree form and paste your endpoint. Until then the form shows a demo "thanks" rather than sending. (Prefer Netlify Forms or Cloudflare? Say so and I'll switch it.)
2. **Email** — `george@oxfordtechconsulting.com` (contact card, footer, mailto fallback). Confirm or change.
3. **Book-a-call link** — `https://cal.com/your-handle` → your real Cal.com / Calendly URL.
4. **Analytics** — a Plausible snippet is in the `<head>`, commented out. Uncomment it, or enable free Cloudflare Web Analytics if you deploy there.
5. **Testimonials** — the page ships with an honest "why one person, not an agency" section instead of fake quotes. When you have real testimonials, there's a ready-to-paste template in an HTML comment just above that section — swap it in (real quotes convert best).
6. **Trust-strip numbers** — "15+ yrs", "10,000+ customers" are truthful from your background but now public claims; confirm you're happy with them.
7. **Map** — keyless Google Maps embed of the Oxford area (no exact address). Swap to a pin or a Google Reviews widget if you prefer.

## Domain
Checked live: **oxfordtechconsulting.com** is registered (currently a parking page); **oxfordtechconsultants.com** does not resolve. Canonical, Open Graph and schema all use oxfordtechconsulting.com.

## SEO — already done
- Title, meta description, canonical, robots.txt, sitemap.xml
- Open Graph + Twitter card with share image
- JSON-LD `ProfessionalService` + `Person` (areaServed: Oxford / Oxfordshire / UK; sameAs: LinkedIn, GitHub)
- JSON-LD `FAQPage` (eligible for FAQ rich results in Google)
- Semantic HTML, single `<h1>`, alt text, width/height on images (no layout shift)
- Keyword-aware copy: senior software / AI / product consultant, Oxford, fractional CTO, due diligence, technical SEO

**Optional last 1%:** self-host the three fonts as WOFF2 to remove the Google Fonts request.

## Brand quick-reference
- Oxford Blue `#002147` · Ink `#12161D` · Paper `#F6F4EE`
- Orange: `#C2410C` for text, buttons & UI accents (WCAG-AA on light); `#FB6107` (brighter) reserved for the logo mark / favicon / share image
- Display: Bricolage Grotesque · Body: Hanken Grotesk · Mono: JetBrains Mono
- Mark: the Spire (`favicon.svg`)

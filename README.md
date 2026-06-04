# Silver River Landscaping — Website

A modern, elegant, fully responsive marketing website for **Silver River Landscaping** — a family-owned estate-garden and landscaping company serving Oakville & Burlington, Ontario for 24 years.

Built by **Digital FrameWorks** as a static site — pure HTML, CSS and vanilla JavaScript. No build step, no dependencies, deploys anywhere.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — hero, services, owners' story, stats, approach, portfolio preview, testimonials, service area, CTA |
| `services.html` | All seven services in detail (anchored sections) |
| `about.html` | Story (Elizabeth & Jason), values, stats, FAQ |
| `gallery.html` | Portfolio grid — gardens, hardscape, stonework, planters, plant studies |
| `contact.html` | Contact details + consultation request form |

## Brand & design

- **Identity** — refined, editorial estate-garden aesthetic distinct from a typical contractor site: botanical sage/garden-green palette with a brass accent, **Cormorant Garamond** (display serif) + **Mulish** (body).
- **Mobile-first & responsive** — breakpoints at 1024 / 860 / 480px.
- **Performance** — no frameworks, lazy-loaded images, system-font fallbacks, minimal JS.
- **SEO-ready** — semantic HTML, unique meta titles/descriptions, Open Graph, canonicals, `sitemap.xml`, `robots.txt`, and JSON-LD `LandscapingBusiness` schema (with founders & founding date) on the home page.
- **Accessibility** — ARIA labels, keyboard-operable nav & FAQ, `prefers-reduced-motion`, sufficient contrast, focus styles.
- **Interactions** — sticky header, scroll-reveals, animated stat counters, accordion FAQ, mobile menu.

## Content

All copy is drawn from the client's real business details — owners **Elizabeth & Jason Blakely**, 24 years in business, the verbatim About statement, the seven services, Oakville/Burlington service area, phone **905.333.1276** and email **eablakely@silverriverlandscaping.com**.

> **Testimonials:** the live site directs visitors to its Google Business Profile rather than listing quotes, so the three reviews here are representative placeholders. Replace them with real Google reviews before launch.

## Images

All photography is the client's **own real photos**, downloaded from silverriverlandscaping.com (their WordPress media library) and stored locally in [`images/`](images) — 31 files covering gardens, pools & hardscape, stonework, planters, the owners' family photo, and their signature plant studies (irises, daisies, pollinators).

> Optional optimization: a few originals are large (1–3 MB). For best Lighthouse scores, convert to WebP and resize (~1600px heroes / ~800px cards) — the markup picks them up as long as filenames match.

## Customization checklist

- **Contact form** — `js/main.js` simulates submission client-side. Wire `#quote-form` to a real handler before launch ([Formspree](https://formspree.io) / [Web3Forms](https://web3forms.com), a serverless function, or Netlify Forms) so enquiries reach `eablakely@silverriverlandscaping.com`.
- **Testimonials** — swap in verified Google reviews.
- **Hours** — placeholder business hours are listed on the contact page; confirm and adjust.

## Deployment

Static site — host on Netlify, Vercel, Cloudflare Pages, GitHub Pages, or any traditional host over **HTTPS**. Point `silverriverlandscaping.com` at your chosen host.

### Local preview

```bash
cd silver-river-landscaping
python3 -m http.server 8092
# open http://localhost:8092
```

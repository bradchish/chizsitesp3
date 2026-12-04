# chizsites.com - martial arts edition

Plain HTML, CSS and a little JavaScript. No build step. Push to GitHub and Netlify deploys it.

## What changed
- New charcoal / crimson / gold colour scheme (edit the variables at the top of `style.css`).
- Homepage, About, Our work and Photos rewritten for martial arts clubs, with a note that other small businesses are welcome.
- Custom website design at an affordable rate replaces the old flat rate. No prices are listed anywhere; every job is quoted.
- New pages: `martial-arts-website-design.html`, `karate-club-website-design.html`.
- New `sitemap.html`: a visitor-facing site map that lists your claims and leads people to the main page. Linked from every footer.
- Remote clients are mentioned on the homepage, About page and martial arts FAQ.
- New private pages: `client-intake.html` (project questionnaire) and `intake-thanks.html`. Both are noindex.
- Quote form has a "Martial art or style" field and martial arts options.

## SEO
Kept as before: title tags, meta descriptions, canonical URLs, Open Graph/Twitter tags, schema.org data, the three Coffs Harbour keyword pages, robots.txt rules.

Added: updated `sitemap.xml` (10 indexable pages, including the visitor-friendly `sitemap.html`), hreflang tags (en-AU), BreadcrumbList and FAQPage schema on the new pages, `knowsAbout` in the business schema, noindex headers for private pages, new social preview image and icons.

After deploying:
1. Add the site in Google Search Console and submit `https://chizsites.com/sitemap.xml`.
2. Claim and complete your Google Business Profile.
3. Ask happy clients for Google reviews, then add them in `reviews.js`.

### Adding a new page to the sitemap
Copy one `<url>` block in `sitemap.xml`, change the address, and update `<lastmod>`. Do not add `thanks.html`, `intake-thanks.html`, `client-intake.html` or `404.html`.

## Client questionnaire
`/client-intake.html` is a Netlify Form named `client-intake`. Submissions appear under Forms in the Netlify dashboard (add an email notification there). File uploads are limited to about 8MB per submission. Send the link to prospects after they request a quote.

## Still to do
- Real photos on the Photos page (see the comment in `photos.html`).
- Social links in the footer (commented placeholder in each page).
- Your Google review link in `reviews.js`.

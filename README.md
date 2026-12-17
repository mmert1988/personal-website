# personal-website

Personal website of Mehmed Mert, Senior Mobile Developer (Android & Flutter), in four languages: English, German, Turkish and Bulgarian.

Plain static HTML and CSS, no build step. Upload the folder to any static host (GitHub Pages, Netlify, Cloudflare Pages, a normal web host).

## Structure

- `index.html`: picks the visitor's language from the browser and redirects to it
- `en/`, `de/`, `tr/`, `bg/`: home page, imprint and privacy page for each language
- `assets/site.css`: all styles
- `assets/fonts/`: self-hosted fonts (Unbounded, Onest; SIL Open Font License), so no data goes to Google Fonts

## Still to fill in

- Email address: replace `hello@example.com` in every `index.html` and `imprint.html`
- Current job: `[Current employer]`, `[Start]`, `[City]` and the role description
- Products: `[Product name]`, the one-line description and the link
- Imprint: address, phone, VAT ID (if any)
- Privacy page: hosting provider and how long server logs are kept

The imprint and privacy texts are drafts; have them checked before going live.

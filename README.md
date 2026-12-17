# personal-website

Personal website of Mehmed Mert, Senior Mobile Developer (Android & Flutter), in four languages: English, German, Turkish and Bulgarian. Meant to run at https://mehmedmert.com.

Plain static HTML and CSS, no build step.

## Structure

- `index.html`: picks the visitor's language from the browser and redirects to it
- `en/`, `de/`, `tr/`, `bg/`: home page, imprint and privacy page for each language
- `assets/site.css`: all styles
- `assets/fonts/`: self-hosted fonts (Unbounded, Onest; SIL Open Font License), so no data goes to Google Fonts
- `sitemap.xml`, `robots.txt`: for search engines (URLs use https://mehmedmert.com)
- `CNAME`: custom domain for GitHub Pages (other hosts ignore it)

## Legal pages

Imprint and privacy texts are drafts written for hosting on GitHub Pages; have them checked before going live.

## Deployment

Served by GitHub Pages from branch `main`, folder `/ (root)`, with custom domain `mehmedmert.com` (see `CNAME`). Every push to `main` updates the live site.

DNS at the domain registrar (Strato):
- `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- optional `AAAA` records for `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
- `CNAME` for `www`: `mmert1988.github.io`

Once DNS works, tick "Enforce HTTPS" under Settings → Pages.

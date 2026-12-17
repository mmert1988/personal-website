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

## Still to fill in

- Imprint (`*/imprint.html`): street and postcode (an address where you can actually receive post; not a PO box)
- Privacy page (`*/privacy.html`): hosting provider with address, and how many days server logs are kept

The imprint and privacy texts are drafts; have them checked before going live.

## Deploying to mehmedmert.com

**Option A: Strato webspace.** Upload everything except `README.md`, `CNAME` and `.git` to the webspace root by SFTP, and switch on the SSL certificate for the domain in the Strato customer area.

**Option B: GitHub Pages.** Needs a public repo (or a paid GitHub plan). Settings → Pages → deploy from branch `main`, folder `/ (root)`, custom domain `mehmedmert.com`, then tick "Enforce HTTPS". In Strato's DNS settings for the domain:
- `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `CNAME` for `www`: `mmert1988.github.io`

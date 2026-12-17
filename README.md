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

Imprint and privacy texts are drafts written for hosting at STRATO; have them checked before going live, and make sure the data processing agreement (AVV) with STRATO is in place (customer login → Kundendaten → Auftragsverarbeitung; included automatically for contracts since 18 July 2022).

## Deploying to mehmedmert.com

**Strato webspace (current choice).** Upload everything except `README.md`, `CNAME` and `.git` to the webspace root by SFTP, and switch on the SSL certificate for the domain in the Strato customer area.

**Alternative: GitHub Pages.** If you switch, update the hosting section of the privacy pages. Needs a public repo (or a paid GitHub plan). Settings → Pages → deploy from branch `main`, folder `/ (root)`, custom domain `mehmedmert.com`, then tick "Enforce HTTPS". In Strato's DNS settings for the domain:
- `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- `CNAME` for `www`: `mmert1988.github.io`

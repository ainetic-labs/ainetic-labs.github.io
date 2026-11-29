# Ainetic Labs website

Plain static site: HTML, one CSS file, a little vanilla JS. No build step.

## Files
- `index.html`: home (hero, what we do, how we work, selected work, about, contact)
- `work/*.html`: three case studies (CoachingDesk, Hisab, OrderDesk)
- `404.html`: not-found page (uses root-absolute links, so keep the site at a domain root)
- `styles.css`: all styles and colour tokens (light and dark via `prefers-color-scheme`)
- `main.js`: mobile menu, copy-email button, current year
- `favicon.svg`, `og-image.svg`, `og-image.png` (1200x630 social card), `robots.txt`, `sitemap.xml`

## Edit
Open the files and change the text. Colours and fonts are CSS variables at the top of `styles.css`.
To preview locally: `npx serve .` or `python -m http.server`, then open http://localhost:3000 or :8000.
The case-study previews are drawn in HTML/CSS, with sample data. Keep the sample data honest.

## Deploy (free, GitHub Pages)
1. Repo name must be `ainetic-labs.github.io` inside the `ainetic-labs` org.
2. Push this folder to the `main` branch.
3. Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site is live at https://ainetic-labs.github.io

## Add a custom domain later
1. Create a file named `CNAME` in the repo root containing only the domain, for example `ainetic.com`.
2. At the DNS provider: `A` records for the apex to 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153, and a `CNAME` for `www` to `ainetic-labs.github.io`.
3. Settings > Pages > Custom domain, tick "Enforce HTTPS".
4. Replace `https://ainetic-labs.github.io` with the new domain in every page's canonical and Open Graph tags, in `sitemap.xml`, `robots.txt` and the JSON-LD in `index.html`.

## Credits
Design rules adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.
Fonts: IBM Plex Sans and IBM Plex Mono via Google Fonts.

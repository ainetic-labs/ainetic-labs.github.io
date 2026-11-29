# Ainetic Labs site rules

Read this before editing. Keep it under 80 lines.

## What it is
Static site for Ainetic Labs, a product + engineering studio. Plain HTML, CSS and one small `main.js`. No build step.
Hosted on GitHub Pages from `main` at the root: https://ainetic-labs.github.io (repo `ainetic-labs/ainetic-labs.github.io`).

## Files
- `index.html`: hero (phase plan), What we do, How we work, Selected work, Engagements, About, Contact
- `work/coachingdesk.html`, `work/hisab.html`, `work/orderdesk.html`: case studies with drawn previews
- `404.html`: root-absolute links, so it only works at a domain root
- `styles.css` holds every token and component. `main.js` covers the mobile nav, Copy email and the year.
- `sitemap.xml`, `robots.txt`, `favicon.svg`, `og-image.svg/.png`, `.nojekyll`

## Direction
- **Character:** precise, calm, plain-spoken.
- **World:** the engineering drawing sheet and phase plan: graph grid, title block, ink-dark band.
- **Moments:** the hero phase plan, and the drawn product previews (work cards and case studies). There is one bright element per page.
- **Signature:** the title block, a set of Sheet / Scale / Rev cells. Use it only in the hero, on work cards and at the top of each case study.
- **Different from the founder's other sites:** no warm paper with terracotta, no teal with Geist, no khata red.

## Tokens (`styles.css` :root)
| Token | Light | Dark |
| --- | --- | --- |
| --bg | #f1f2ee | #0c1015 |
| --card | #fafaf7 | #121820 |
| --raised | #e7e9e2 | #1a222c |
| --text | #14181c | #e9edf2 |
| --text-2 | #444c55 | #a9b3c0 |
| --muted | #5d6670 | #8893a2 |
| --accent (cobalt) | #2347c5 | #86a2ff |
The hero band is ink `#0b1220` in both themes. Hairlines and grid lines are mixed from `--text`.
- **Fonts:** IBM Plex Sans (400/500) for text and IBM Plex Mono for labels and data, from Google Fonts with display=swap.
- **Layout:** 4px spacing grid, `--gutter` 16px on phones, `--max` 1120px. No horizontal scroll at 360px.
- **Shadows:** none in dark mode, and a single soft shadow token in light mode.
- **Motion:** transform and opacity only. One draw-in on the hero. Everything stays still under prefers-reduced-motion.

## Copy rules
- Plain, specific, short sentences. No "!", no emoji. Don't use: seamless, cutting-edge, supercharge, unlock, revolutionary, "Welcome to", "Trusted by".
- **Honesty:** never invent clients, testimonials, logos, team members or numbers. Sample data in previews must be labelled ("sample data", "Example, not a quote").
- Case studies never link code; the repos are private.

## Contact (keep reachable)
- "Start a project" sits in the header of every page, including on mobile.
- The contact section has a mailto with the subject "Project enquiry — Ainetic Labs", a Copy email button, the LinkedIn and Facebook pages and "We reply within one working day".
- Every footer has the email, the response line, LinkedIn and Facebook.
- Email: aineticlabs@gmail.com. LinkedIn: https://www.linkedin.com/company/ainetic-labs/. Facebook: https://www.facebook.com/profile.php?id=61582511668714

## Workflow
- Check with a local static server, then check every internal link and anchor and run a 360/390px overflow check. Take one browser look before pushing.
- Commit as Mohammad Fakhrul Islam with no AI attribution. Push to `main` to deploy; Pages rebuilds in about 1 minute.
- **Custom domain later:** add a `CNAME` file containing the domain, set the DNS records, then update canonical URLs, `sitemap.xml` and `og:url`.

Design rules adapted from unslop by Damir Sokolovsky (@heydamir), CC BY 4.0.

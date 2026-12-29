# vrinda-portfolio — static site

**Live:** https://vrindasaluja18.github.io/vrinda-portfolio/

A plain, no-build static site (HTML + CSS + KaTeX from a CDN). No framework, no `npm install`,
no domain required. Served by GitHub Pages from the `gh-pages` branch; the same files deploy to
Vercel unchanged, and `vrinda.space` can be attached later.

```
index.html                    home (hero, stats, open source, contact)
open-source/index.html        merged / adopted / open contributions
projects/index.html           all projects
projects/spectral-floor.html  one-page explanation (KaTeX math)
projects/photon-ring.html     photon-ring page with the repo's GIFs
essays/index.html             essays
reading/index.html            reading list (KaTeX math)
assets/style.css              the whole design
assets/site.js                reveal, counters, copy-email, nav
assets/favicon.svg            the V mark
assets/Vrinda-Saluja-Resume.pdf
vercel.json                   clean URLs
```

## Brand surface

- Name, availability line, resume, GitHub, LinkedIn and email are in the hero, the contact
  section and the footer.
- Open source is a first-class page: Drake (merged), Tianshou (merged), Jittor (adopted),
  LeRobot (open), with the numbers and the links.
- Motion is progressive: scroll reveals, count-up stats, a drifting hero glow, an orbiting
  monogram, hover lift, and a scroll-progress bar. `prefers-reduced-motion` turns all of it off.
- Update the copy in `index.html` and `open-source/index.html`; the rest is one stylesheet.


## Preview locally (no installs)

```bash
cd vrinda-site
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy free on Vercel — option A: GitHub + dashboard (easiest)

1. Create a new GitHub repo, e.g. `vrindasaluja18/site`.
2. Upload this folder's contents (or `git push`).
3. Go to <https://vercel.com> → sign in with GitHub → **Add New… → Project**.
4. Import the repo. Framework preset: **Other**. Build command: none. Output: `.` (default).
5. Click **Deploy**. You get `https://<project>.vercel.app` in ~20 seconds.
6. Every future `git push` redeploys automatically; every pull request gets its own preview URL.

## Deploy free on Vercel — option B: CLI

```bash
npm i -g vercel      # once
cd vrinda-site
vercel               # preview deploy
vercel --prod        # production deploy
```

## Later: attach vrinda.space (do nothing now)

When you buy the domain (₹90 first year) and transfer DNS to Cloudflare at day 60:

1. Vercel → Project → **Settings → Domains** → add `vrinda.space` and `www.vrinda.space`.
2. Vercel shows the DNS values. In Cloudflare DNS add:
   - `A`  `@`   → `76.76.21.21`
   - `CNAME` `www` → `cname.vercel-dns.com`
3. HTTPS is issued automatically.

## Notes

- Vercel Hobby is free for personal/non-commercial sites; this is one.
- If a preview URL shows a login wall, set **Settings → Deployment Protection → Disabled**
  (or “Only Production Deployments”) so links are public.
- Content is drawn from the repositories; keep claims as cautious as the repos themselves
  (the caveat stays next to the result).

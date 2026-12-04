# Mihir Patel — personal site

One page, built with Vite and React, hosted on Cloudflare Workers as static assets. `wrangler.jsonc` in this folder tells Cloudflare to serve the built `dist/` folder.

## Run locally

```bash
npm ci
npm run dev
```

## Check and build

```bash
npm run typecheck
npm run lint
npm run build
```

`dist/` holds `index.html`, `404.html`, the stylesheet, one small script and `_headers`.

## Deploy on Cloudflare

### First-time setup (Cloudflare dashboard, Git integration)

1. In the Cloudflare dashboard go to **Workers & Pages → Create → Import a repository** and pick this GitHub repository.
2. Set these build settings:
   - **Production branch:** the branch that holds this setup
   - **Root directory (path):** `website-update`
   - **Build command:** `npm run build`
   - **Deploy command:** `npx wrangler deploy`
3. Save and deploy. The site comes up at `mihir-patel-site.<your-subdomain>.workers.dev`, and every later push to the production branch redeploys it. Pushes to other branches get preview URLs.
4. Custom domain: in the Worker's **Settings → Domains & Routes**, add your domain (it must be on Cloudflare DNS).
5. Optional analytics: turn on **Web Analytics** for the Worker or domain in the dashboard; no code change is needed.

### Deploy from your own machine instead

```bash
npx wrangler login
npm run deploy
```

`npm run preview:cf` builds and serves the site locally in Cloudflare's runtime at http://localhost:8787.

### What the config does

- `wrangler.jsonc` serves `dist/` with no Worker script; unknown paths get `404.html` with a 404 status.
- `public/_headers` adds security headers to every response and long-lived caching to the fingerprinted files in `/assets/`.
- `.node-version` pins Node 22 for Cloudflare's build.

## Where things live

- `src/content/` is the only place copy and lists change: `site.ts` (greeting, about, section leads, updated date), `projects.ts` (finished projects and the in-progress Mycroft suite), `experience.ts`, `coursework.ts`, `reading.ts`.
- `src/pages/Index.tsx` lays the content out. `src/styles/paper.css` holds the design tokens and every style.
- `src/components/ThemeToggle.tsx` is the Dark / Light link in the footer. The page follows the system theme until a choice is saved under `mihir-portfolio-theme` in local storage; `index.html` applies the saved choice before first paint.
- `public/` has the favicon, the portrait (also the social preview image) and `robots.txt`.

## Design

Paper: a document. White page, Source Serif 4, deep-navy text and one blue (`#1a4fd6`) for links, the header rule and the email button; a navy page with a lighter blue in dark mode. One centred column: a greeting and first-person about, then Projects as a two-column grid with an In progress list, Experience as short prose per role, Writing, Now and Contact. No cards, icons, motion or component library. The tokens and the reasoning are in the "Mihir Patel Site Redesign" design system.

## Browser checks

Both themes, the saved theme after reload, 320px width, keyboard focus on every link and the toggle, reduced motion, and `/404.html`.

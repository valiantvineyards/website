# CLAUDE.md

Astro + Svelte static site for Valiant Vineyards, hosted on Cloudflare Pages. No test suite; verify changes with `npm run build`.

## Deploys & Git

- Merging to `main` deploys production immediately. Push feature branches freely (they get preview URLs), but don't open a PR until I say it's ready to go live. Never merge PRs yourself.
- Never commit directly to `main`.
- No "Co-Authored-By" lines in commits; no Claude attribution in PR descriptions.
- Local npm is 11, CI uses npm 10, which is stricter about the lockfile. After any change to `package-lock.json`, run `npx -y npm@10 install --package-lock-only` then `npx -y npm@10 ci`, and commit anything that adds.

## Content

- Events, stories, and jobs are MDX in `src/content/`; schemas are in `src/content.config.ts`. Start new entries from each folder's `0-TEMPLATE.mdx`.
- Hours, contact info, address, and social links live only in `src/data/site-info.ts`.
- `public/downloads/banquet-menu.pdf` is linked externally: replace the file in place, never rename it.

## Gotchas

- `.prose` styles in `EventLayout.astro` and `StoryLayout.astro` must stay inside `@layer components {}`, or they override Tailwind utilities (buttons in MDX content get gold-on-gold text).

## Environment

Secrets are set in the Cloudflare Pages dashboard, not a local `.env`: `RESEND_API_KEY`, `EMAILOCTOPUS_API_KEY`, `TURNSTILE_SECRET_KEY`, `TURNSTILE_SUBSCRIBE_SECRET_KEY`, `MAPBOX_ACCESS_TOKEN` (optional).

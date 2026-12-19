# AGENTS.md — Astro website template

Guide for coding agents working in this template, or in a site made from it.
`CLAUDE.md` is a symlink to this file. [README.md](./README.md) covers setup,
branding, forms, analytics and deployment in full; this file is what to know
before you change something.

## Stack

Astro 7 (static output), Tailwind CSS 4, TypeScript in strict mode, deployed to
Cloudflare Workers as static assets. `bun` is the package manager; don't switch
to npm or yarn.

## Commands

Run `just` to list every recipe.

```bash
just install
just dev            # http://localhost:4321
just check          # build and unit tests: run it before you open a pull request
just preview        # build and deploy an unindexable copy to the staging host
just preview-down   # delete that copy
just deploy         # production
bun run format      # Prettier
```

A production build needs `PUBLIC_POSTHOG_KEY`. Copy `.env.example` to `.env` and
fill it in. A git worktree doesn't carry `.env`, so copy it there too.

## Where things are

| Change | File |
| --- | --- |
| Site name, contact details, default SEO | `src/data/site.json` |
| Navigation | `src/data/navigation.json` |
| Colours and type | the `@theme` block in `src/styles/global.css` |
| Fonts | `astro.config.mjs` (downloaded at build time and self-hosted) |
| Blog posts | `src/content/blog/`, schema in `src/content.config.ts` |
| Page head, canonical URL, structured data | `src/layouts/BaseLayout.astro` |
| Contact form | `src/components/common/ContactForm.astro`, setup in `docs/FORM_SETUP.md` |
| Analytics events | `src/lib/posthog-tracking.ts`, `src/lib/flow-tracking.ts` |
| Security headers | `public/_headers` |
| Hosts and Worker names | `wrangler.toml` |

## Rules

- **Deploy only through `just`.** A bare `wrangler deploy` skips the checks that
  keep previews out of search and stop a site shipping without analytics.
- **Deploys are manual.** Pushing to `main` changes nothing on the live site.
- **Take previews down** when you're done. One left running is a second copy of
  the site.
- **Previews record no analytics.** Check tracking on the production site.
- **Every page uses `BaseLayout`** and sets its own title and description.
- **URLs end in a slash** (`trailingSlash: "always"`). Internal links must too.
- **Keep it static.** Add client-side JavaScript only where a page can't work
  without it.
- **New third-party host?** Add it to the content security policy in
  `public/_headers`, or the browser will block it.

## Before you finish

- [ ] `just check` passes.
- [ ] The page works at phone, tablet and desktop widths.
- [ ] Title, description and structured data are right in the built HTML.
- [ ] Forms submit, and show an error when the request fails.
- [ ] Images have width, height and alt text.

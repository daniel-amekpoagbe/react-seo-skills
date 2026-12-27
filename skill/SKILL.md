---
name: react-seo-skills
description: >
  Guides SEO and AI-search visibility for Next.js and React apps in Cursor,
  Claude Code, Codex, and OpenCode. Use when setting up metadata, Open Graph,
  Twitter cards, Schema.org JSON-LD, sitemaps, robots.txt, keyword research,
  clustering, auditing SEO, Google AI Overviews and AI Mode visibility, AI
  crawler policy, agent-friendly pages, optional llms.txt, or improving
  discoverability. Covers Next.js App Router, Next.js Pages Router, and Vite +
  React. Matches JavaScript or TypeScript to the project language.
---

# React SEO Skills

SEO and AI-search visibility for Next.js and React (including Vite)
applications. Works in Cursor, Claude Code, Codex, and OpenCode via native skill
discovery.

_Last verified: 2026-12-26. Checked against Next.js 16.5 docs, React 19.3,
Google Search documentation (AI optimization guide, updated 2 Dec 2026),
Search Console AI controls and reports, Bing Webmaster Tools AI Performance, and
Lighthouse 13.3. If the project uses newer versions, re-check official docs
before implementing._

<!-- BEGIN:react-seo-skills -->

> **This may NOT be the Next.js, React, Vite, or react-helmet-async you know.**
>
> Frameworks ship breaking changes — APIs, conventions, and file structures in
> the target codebase may differ from your training data. Before implementing
> any SEO or GEO work:
>
> 1. **Read the codebase first.** Check the installed versions in `package.json`
>    and the lockfile, the folder structure, and the project's existing
>    conventions.
> 2. **Verify against current documentation.** If the installed version is newer
>    than what you are confident about, look up the official docs for that exact
>    version. Never implement from memory when versions disagree.
> 3. **Implement against what the project actually uses** — not what you
>    remember. Example: `params` in `generateMetadata` is a plain object in
>    Next.js 14 but a `Promise` in Next.js 15+. Next.js 16 also made
>    `params` async in `opengraph-image`, `twitter-image`, and `icon`, and
>    made `sitemap({ id })` receive a `Promise`.

<!-- END:react-seo-skills -->

---

## Rules

1. **Detect language before anything else.** JavaScript project → write `.js`/`.jsx`
   with no types. TypeScript project → write `.ts`/`.tsx` with types. See
   [language.md](references/language.md).
2. **Detect the stack before writing code.** Support Next.js App Router,
   Next.js Pages Router, and Vite + React. Only these stacks are in scope.
3. **Verify framework versions before writing code.** Check `package.json` for
   the installed versions of `next`, `react`, `vite`, and
   `react-helmet-async` if present. Current majors at last verification:
   Next.js 16.5.x, React 19.3.x, Vite 8.x. Consult the installed version's
   official docs when it is newer than this file.
4. **Ask for real project details — never guess or invent them.** Before writing
   metadata, ask the developer for: site name, production domain, default OG
   image URL, social handles, contact details, locale(s), and target keywords.
   All `example.com` / `Site Name` values in the reference files are
   placeholders. If you must proceed without an answer, mark every placeholder
   with a `TODO` comment and list them for the developer at the end.
5. **Never repeat SEO code.** Define metadata once in a shared, reusable place —
   a `SEO` component (Pages Router, Vite), root-layout defaults plus
   `title.template` (App Router), or schema builder helpers for JSON-LD. If the
   same meta block appears on more than one page, extract it before continuing.
6. **Start with keywords** for full SEO setups. See [keywords.md](references/keywords.md)
   before writing meta tags. Where available, use Search Console AI query groups
   and Bing AI Performance grounding queries as demand signals, and never create
   separate pages for every AI query fan-out variation.
7. **Apply foundational SEO first, including for AI search.** Google's AI
   features (AI Overviews, AI Mode, Discover AI features) are grounded in core
   Search ranking and quality systems. Google Search does not require special AI
   schema, `llms.txt`, content chunking, or an AI-only writing style; see
   [geo.md](references/geo.md) for the current official guidance.
8. **Make crawl and AI access policy deliberate.** Distinguish training
   crawlers, search and citation crawlers, user-triggered fetchers, and browser
   agents. Use `robots.txt` for crawlers that honor it, the Search Console
   "Search generative AI" control for Google Search AI features, and page
   controls (`noindex`, `nosnippet`, `max-snippet`, `data-nosnippet`) where
   appropriate. Do not assume every AI bot should be allowed or blocked.
9. **Choose the React metadata approach deliberately.** React 19 can hoist
   `<title>`, `<meta>`, and `<link>` from rendered JSX. Use
   `react-helmet-async` v3+ when the project needs its additional API, SSR
   context handling, or React 16–18 support; it also supports React 19 natively,
   so never add it automatically. Never use the deprecated `react-helmet`
   package.
10. **Warn about CSR limitations accurately.** A client-only SPA can update
    metadata after JavaScript runs, but some crawlers, social fetchers, AI
    crawlers, and browser agents may inspect the initial HTML only. Recommend
    prerendering, SSR, or static generation when indexable route content and
    metadata must be present in the initial response.
11. **Use framework conventions.** Do not invent custom abstractions unless asked.
12. **Do not over-tag.** Prioritize title, description, canonical, OG, and JSON-LD.
    Add robots and sitemap controls deliberately, not by default.
13. **Flag performance and agent-readiness issues** that affect ranking or
    usability: unoptimized images, render-blocking scripts, poor LCP or INP,
    layout shift, missing accessible names. See the performance quick checks in
    [validation.md](references/validation.md).
14. **Validate every implementation.** Point the developer to
    [validation.md](references/validation.md). For AI visibility, use first-party
    reports (Search Console generative AI performance, Bing AI Performance) and
    repeat manual checks, because AI answers vary between runs.

---

## Detection Order

Always run in this sequence:

| Step | Check                                                          | Reference                             |
| ---- | -------------------------------------------------------------- | ------------------------------------- |
| 1    | **Language** — JS or TS?                                       | [language.md](references/language.md) |
| 2    | **Stack** — Next.js App/Pages or Vite/React?                   | Table below                           |
| 3    | **Implementation**                                             | Stack reference file                  |

### Stack Detection

| Signal                                                              | Stack                         | Reference                                     |
| ------------------------------------------------------------------- | ----------------------------- | --------------------------------------------- |
| `app/layout.tsx`, `app/layout.jsx`, or `app/layout.js`            | Next.js App Router            | [app-router.md](references/app-router.md)     |
| `pages/_app.tsx`, `pages/_app.jsx`, or `pages/_app.js`            | Next.js Pages Router          | [pages-router.md](references/pages-router.md) |
| `vite.config.ts`, `.js`, `.mjs`, `.mts`, or `vite` dependency    | Vite + React                  | [react-vite.md](references/react-vite.md)     |
| `react-scripts` in `package.json` dependencies                    | Legacy CRA (treat as Vite)    | [react-vite.md](references/react-vite.md)     |

If both `app/` and `pages/` exist, App Router takes precedence in Next.js 13+.

### Version Notes (December 2026)

| Package             | Current major | Notes                                                                                                         |
| ------------------- | ------------- | ------------------------------------------------------------------------------------------------------------- |
| Next.js             | 16.5.x        | Next 15.5.x is maintenance LTS. Next 17 makes Cache Components the default.                                   |
| React               | 19.3.x        | Native document metadata hoisting.                                                                            |
| Vite                | 8.x           | Check the project's installed version before using version-specific config.                                  |
| react-helmet-async  | 3.2.x         | Supports React 16–19. Optional; prefer native metadata in React 19+ unless its API or SSR context is needed.  |

---

## Implementation Order

| Step | Topic                                        | Reference                                           |
| ---- | -------------------------------------------- | --------------------------------------------------- |
| 0    | Language (JS / TS)                           | [language.md](references/language.md)               |
| 1    | Keyword clustering, validation, AI demand    | [keywords.md](references/keywords.md)               |
| 2    | Metadata & Open Graph                        | Stack reference file                                |
| 3    | Structured data (JSON-LD)                    | [structured-data.md](references/structured-data.md) |
| 4    | Sitemap & robots                             | Stack reference file, [geo.md](references/geo.md)   |
| 5    | AI search visibility, controls, reporting    | [geo.md](references/geo.md)                         |
| 6    | Validation, agent readiness                  | [validation.md](references/validation.md)           |

Adapt all code to the detected language before implementing.

---

## SEO Audit Mode

1. **Detect language** — are SEO files using the correct extensions and syntax?
2. **Detect stack** using the table above.
3. **Keywords** — keyword map? Distinct intents per page? Any AI query groups or
   grounding queries to cover? No page-per-variation spam.
4. **Metadata** — title, description, canonical, OG, Twitter on key routes.
5. **Structured data** — JSON-LD present? Correct `@type`? Absolute URLs?
   Still using retired patterns such as sitelinks search box or FAQ markup for
   Google rich results?
6. **Sitemap & robots** — exists and reflects the site's crawl policy?
7. **AI controls and reporting** — Search Console "Search generative AI" setting
   set? AI crawler rules intentional? Generative AI performance report and Bing
   AI Performance reviewed if available? See [geo.md](references/geo.md).
8. **Stack-specific rendering** — metadata and per-route coverage match the
   detected stack. On Next.js 15.2+/16, check streaming metadata and
   `htmlLimitedBots` if HTML-limited bots matter.
9. **CSR/SSR check** — are important content and metadata present in the initial
   HTML?
10. **Performance and agent readiness** — Core Web Vitals, accessible names,
    layout stability.
11. **Report** as Critical / Suggestion / OK.

---

## Stack Quick Reference

| Feature       | App Router                                        | Pages Router                | Vite + React                         |
| ------------- | ------------------------------------------------- | --------------------------- | ------------------------------------ |
| Metadata API  | `metadata` / `generateMetadata` (streams on dynamic routes) | `next/head`     | React 19 JSX or `react-helmet-async` |
| Sitemap       | `app/sitemap.ts` or `.js` (`generateSitemaps` for large sites) | API route or `next-sitemap` | `public/sitemap.xml` or build script |
| Robots        | `app/robots.ts` or `.js`                        | `public/robots.txt` or API route | `public/robots.txt`            |
| JSON-LD       | Page `<script>`                                  | Page `<script>`             | Page `<script>` or `SEO` component |
| AI controls   | Search Console setting + robots + meta robots     | Same                        | Same                                 |
| File ext (TS) | `.tsx`, `.ts`                                    | `.tsx`, `.ts`              | `.tsx`, `.ts`                       |
| File ext (JS) | `.jsx`, `.js`                                    | `.jsx`, `.js`              | `.jsx`, `.js`                       |

---

## General Principles

- Present options and trade-offs. Recommend one path only when asked.
- Performance is SEO — Core Web Vitals affect ranking.
- AI-search visibility builds on foundational SEO. Use Search Console and Bing
  AI reports as first-party signals instead of judging from one AI chatbot
  screenshot.
- Treat GEO tactics as hypotheses. Current research shows high variance and
  conditional effects; measure repeatedly and do not promise citations.
- Use the guidance in [geo.md](references/geo.md) when the project's audience or
  distribution channels make AI search visibility relevant.

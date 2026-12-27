# Changelog

All notable changes to this project are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-12-26

### Added

- **2026 AI search guidance in `geo.md`**: Google's "Optimizing your website for
  generative AI features" guide and query fan-out, Search Console "Search
  generative AI" control and generative AI performance report, Insights AI query
  groups and impression share, platform properties, Bing Webmaster Tools AI
  Performance report, Google Favorites (formerly Preferred sources), Lighthouse
  13.3 Agentic Browsing and WebMCP, the AIPREF
  `user-agent: __usage_ai-training` training preference signal, Cloudflare
  Content Signals, and Markdown for Agents.
- Expanded AI crawler and fetcher table with roles (training, search/citation,
  user-triggered fetch, browser agent) and robots.txt behavior for Google,
  OpenAI, Anthropic, Perplexity, Microsoft, Apple, and others.
- AI measurement guidance using first-party Search Console and Bing reports,
  plus a repeated manual-check methodology with the 2026 GEO research caveats
  (arXiv:2607.14035) and the 2026 Ahrefs llms.txt study data.
- `structured-data.md`: Organization + WebSite `@graph` template with `@id`
  linking and site name properties, Article `@id`/`isPartOf`, ProfilePage
  guidance, and snippet/AI controls (`nosnippet`, `max-snippet`,
  `data-nosnippet`, `noindex`).
- `app-router.md`: Next.js 16.5 guidance on streaming metadata,
  `htmlLimitedBots`, Cache Components with `generateMetadata`, file-based OG
  image async params, `generateSitemaps` async `id`, `viewport` export,
  `proxy.ts` redirects, and redirect/migration checks.
- `validation.md`: AI-visibility checks, Search Console and Bing reporting,
  Lighthouse Agentic Browsing, curl checks for HTML-limited bots and Markdown
  negotiation, redirect verification, and an updated failure table.
- "Last verified" freshness line in skill files and a version notes table in
  `SKILL.md`.
- README freshness section, new example prompts, and updated capabilities.

### Changed

- `SKILL.md`: added rules on AI search being foundational SEO, deliberate AI
  crawl policy, and first-party AI measurement; expanded audit mode for AI
  controls, streaming metadata, performance, and agent readiness.
- `keywords.md`: added AI demand research from Search Console AI query groups
  and Bing grounding queries; removed FAQ-schema-for-rich-results mapping; added
  an AI prompt column and no-page-per-variation guardrail.
- `react-vite.md`: updated for React 19.3 and Vite 8.x, native React 19
  metadata, and `react-helmet-async` 3.x including a complete `HelmetProvider`
  + `SEO` example and raw-HTML verification.
- `pages-router.md`: removed the allow-list AI bot example, added Next.js 16
  notes and a pointer to `geo.md`.
- Removed reliance on retired Google sitelinks search box and FAQ rich-result
  patterns in guidance and validation.

### Fixed

- Broken reference from `language.md` to the removed `react-helmet-async.md`.
- Stack detection now recognizes `app/layout.js`, `pages/_app.js`, and
  `.mjs`/`.mts`/`.cts` Vite configs, plus legacy CRA via `react-scripts`.
- Changelog history and roadmap now reflect the 0.6.x installer releases and the
  current release.

## [0.6.4] - 2026-10-04

### Changed

- Focused skill guidance on Next.js and Vite + React; removed the Astro and
  react-helmet-async reference files.
- 0.6.x installer series: automatic agent detection (shared `.agents/skills`
  fallback), OpenCode support, `--dry-run`, trusted npm publishing, and terminal
  UI refresh.

## [0.3.0] - 2026-09-08

### Updated

- Audited SEO and AI-search guidance against current Next.js, React 19,
  react-helmet-async, Google Search, and llms.txt documentation.
- Corrected App Router metadata API guidance and made React metadata choices
  version-aware.
- Made `llms.txt`, `/ai`, and service-specific AI crawler rules optional instead
  of universal requirements.
- Removed the implication that FAQ structured data guarantees a Google rich
  result.

## [0.0.8] - 2026-06-12

### Added

- Training-data warning block in `SKILL.md`: frameworks may have shipped
  breaking changes since the agent's training cut-off, so it must read the
  installed versions and current docs before implementing.
- New core rules in `SKILL.md`: verify framework versions before writing code,
  ask the developer for real project details (site name, domain, OG image,
  social handles, locales, keywords) instead of guessing, and keep SEO code
  DRY via shared `SEO` components, layout-level defaults, and schema helpers.

### Fixed

- CRA detection now checks for `react-scripts` in dependencies (the previous
  `create-react-app` signal never matched real CRA projects).
- App Router dynamic metadata example: `params` is typed as
  `Promise<{ slug: string }>` to match Next.js 15+, with explicit guidance for
  Next.js 14 and earlier.
- All JSON-LD serialization examples escape `<` via
  `JSON.stringify(...).replace(/</g, '\\u003c')` to prevent `</script>`
  breakout (XSS) from CMS- or user-provided data, with a matching rule in
  `structured-data.md` and `react-helmet-async.md`.
- `prioritizeSeoTags` rule reworded to match the shared `SEO` component
  (always include it — no-op on CSR and React 19).
- Removed an unused variable from the JavaScript `SEO` example in `language.md`.

### Changed

- Added SEO-relevant performance quick checks (LCP, lazy-loading,
  render-blocking scripts) to `validation.md`, referenced from `SKILL.md`.
- Replaced version- and date-pinned `react-helmet-async` claims with `v3+`
  and removed a dated keyword example.

## [0.0.7] - 2026-06-12

### Added

- README callout clarifying that this is a CLI installer, not a runtime
  dependency: run `npx react-seo-skills`, do not `npm install` it.

## [0.0.6] - 2026-06-12

### Added

- Contributor infrastructure (`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  `CHANGELOG.md`, GitHub issue/PR templates, and CI).
- Installer test suite (`node --test`) and `npm test` / `prepublishOnly` scripts.
- README badges, a "How agent skills work" section, a roadmap, and a
  `--dry-run` flag with a Node.js version guard.
- Redesigned installer terminal UI and zero-dependency installer.

## [0.0.5] - 2026-06-12

### Added

- Initial public release of the `react-seo-skills` agent skill.
- `SKILL.md` entry point with language detection, stack detection, implementation
  order, SEO audit mode, and quick-reference tables.
- Reference files: `language.md`, `keywords.md`, `app-router.md`,
  `pages-router.md`, `react-vite.md`, `structured-data.md`, `geo.md`,
  `validation.md`.
- Zero-dependency installer (`bin/install.js`) supporting Cursor, Claude Code,
  and Codex, with `--global` and `--force` options.

## Roadmap (planned)

TanStack Start support is planned for a future minor release:
`skill/references/tanstack-start.md` covering route-level `head()` metadata,
server routes for sitemap/robots, and JSON-LD. Track or claim it via a GitHub
issue before starting — see [CONTRIBUTING.md](CONTRIBUTING.md).

[Unreleased]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.7.0...HEAD
[0.7.0]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.6.4...v0.7.0
[0.6.4]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.3.0...v0.6.4
[0.3.0]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.0.8...v0.3.0
[0.0.8]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/daniel-amekpoagbe/react-seo-skills/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/daniel-amekpoagbe/react-seo-skills/releases/tag/v0.0.5

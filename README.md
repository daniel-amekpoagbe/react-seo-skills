# React SEO Skills

<a href="https://www.npmjs.com/package/react-seo-skills" target="_blank" rel="noopener noreferrer"><img src="https://img.shields.io/npm/v/react-seo-skills?color=cb3837&logo=npm" alt="npm version"></a>
[![license](https://img.shields.io/npm/l/react-seo-skills?color=blue)](LICENSE)

An agent skill that helps AI coding agents implement SEO and improve AI-search
visibility in **Next.js** and **React with Vite** apps.

It covers the full workflow — keyword strategy, metadata, Open Graph, Schema.org
JSON-LD, sitemaps, `robots.txt`, `llms.txt`, AI crawler policy, Google AI
Overviews and AI Mode controls, and agent-friendly page checks — with patterns
tailored to your stack: Next.js App Router, Pages Router, or Vite + React.

> [!NOTE]
> **Last verified: 26 December 2026** against Next.js 16.5, React 19.3, Vite
> 8.x, react-helmet-async 3.2.x, Google Search documentation (AI optimization
> guide updated 2 Dec 2026), Search Console AI controls and reporting, Bing
> Webmaster Tools AI Performance, and Lighthouse 13.3. See
> [Freshness and verification](#freshness-and-verification).

> [!IMPORTANT]
> **This is a CLI installer, not a runtime dependency.**
> Run `npx react-seo-skills` — do **not** run `npm install react-seo-skills`.
> `npm install` only downloads the package; it never copies the skill into your
> agent's directory, so nothing will appear to happen. If you added it to your
> dependencies by mistake, remove it with `npm uninstall react-seo-skills` and
> run `npx react-seo-skills` instead.

```bash
npx react-seo-skills
```

---

## Contents

- [How agent skills work](#how-agent-skills-work)
- [Why this exists](#why-this-exists)
- [Quick start](#quick-start)
- [CLI reference](#cli-reference)
- [Where it installs](#where-it-installs)
- [Updating](#updating)
- [Freshness and verification](#freshness-and-verification)
- [What the agent learns](#what-the-agent-learns)
- [Supported stacks](#supported-stacks)
- [Example prompts](#example-prompts)
- [Skill structure](#skill-structure)
- [Requirements](#requirements)
- [Roadmap](CHANGELOG.md#roadmap-planned)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## How agent skills work

This package does not add a runtime dependency to your app. It installs a set of
Markdown files — an _agent skill_ — into your AI coding agent's skill directory.
When you ask the agent an SEO question, it discovers the skill from the
`description` in `SKILL.md` and reads the relevant reference files on demand.

In short, you are installing **knowledge, not a library**. Nothing is imported
into your code and nothing ships to production. This is also why you run it with
`npx` (which executes the installer) instead of `npm install` (which would only
download the files without copying them into place).

---

## Why this exists

Most SEO advice is generic and stack-agnostic. This skill is built around the
metadata and rendering conventions used by modern React, Vite, and Next.js apps:

- **Language-aware.** Detects JavaScript vs TypeScript and writes code in the
  matching language — no stray types in a JS project, no missing types in a TS one.
- **Stack-aware.** Detects Next.js App Router, Pages Router, and Vite + React,
  then applies the correct APIs for each. It never mixes framework
  patterns between stacks.
- **AI-search aware (2026).** Applies foundational SEO to Google AI Overviews,
  AI Mode, ChatGPT search, Copilot, Claude, and Perplexity; covers the Search
  Console "Search generative AI" control, generative AI performance report, Bing
  AI Performance, crawler roles, Favorites, and agentic readiness. Treats
  `llms.txt` and other emerging conventions as optional rather than ranking
  requirements.
- **Evidence-aware.** Distinguishes what Google documents, what the 2026 GEO
  research supports, and what is heuristic. It tells the agent not to promise
  rankings or citations in AI answers.
- **Version-aware.** Tells the agent its training data may be stale — it must
  check the installed framework versions and current docs before writing code,
  instead of implementing from memory.
- **Asks, doesn't guess.** The agent asks for your real site name, domain, OG
  image, and social handles — placeholder values never slip silently into your
  codebase.
- **DRY by design.** Metadata is defined once — through a shared `SEO` component,
  layout-level defaults, or schema helpers — never copy-pasted across pages.
- **Rendering-aware.** Chooses React 19 native metadata or
  [`react-helmet-async`](https://www.npmjs.com/package/react-helmet-async) 3.x
  when appropriate, explains Next.js streaming metadata and `htmlLimitedBots`,
  and covers the SEO implications of client rendering, prerendering, static
  output, and SSR.
- **Audit-capable.** Includes a structured SEO audit workflow the agent can run
  against an existing project and report back as Critical / Suggestion / OK,
  covering technical SEO, AI controls, reporting, and agent readiness.

---

## Quick start

Run from your project root:

```bash
npx react-seo-skills
```

The installer detects the agent in your current environment/project. If no agent
is detected, it uses the shared project-level `.agents/skills/` directory. No
agent-specific flag is needed.

---

## CLI reference

```bash
npx react-seo-skills [options]
```

| Option      | Description                                            |
| ----------- | ------------------------------------------------------ |
| _(none)_    | Auto-detect the agent and install the skill            |
| `--global`  | Install to the detected agent's user-level directory   |
| `--force`   | Overwrite an existing installation                     |
| `--dry-run` | Show what would be installed without writing any files |
| `--help`    | Show usage information                                 |

You can combine the installation flags:

```bash
npx react-seo-skills --global              # available globally for detected/selected agent
npx react-seo-skills --force               # reinstall, overwriting existing files
npx react-seo-skills --dry-run             # preview the changes first
```

---

## Where it installs

| Agent       | Project path                         | Global path (`--global`)                      |
| ----------- | ------------------------------------ | --------------------------------------------- |
| Agents      | `.agents/skills/react-seo-skills/`   | `~/.agents/skills/react-seo-skills/`          |
| Cursor      | `.cursor/skills/react-seo-skills/`   | `~/.cursor/skills/react-seo-skills/`          |
| Claude Code | `.claude/skills/react-seo-skills/`   | `~/.claude/skills/react-seo-skills/`          |
| Codex       | `.agents/skills/react-seo-skills/`   | `~/.codex/skills/react-seo-skills/`           |
| OpenCode    | `.opencode/skills/react-seo-skills/` | `~/.config/opencode/skills/react-seo-skills/` |

When no agent is detected, the installer uses the shared Agents target at
`.agents/skills/react-seo-skills/` for a project install or
`~/.agents/skills/react-seo-skills/` with `--global`.

After installing, restart your coding agent if the skill does not appear. Agents
rescan their skill directories on startup.

---

## Updating

To pull the latest version into an existing install, re-run with `@latest` and
`--force`:

```bash
npx react-seo-skills@latest --force
```

| Goal                     | Command                                        |
| ------------------------ | ---------------------------------------------- |
| Update a project install | `npx react-seo-skills@latest --force`          |
| Update a global install  | `npx react-seo-skills@latest --global --force` |

- **`@latest`** bypasses the `npx` cache. A plain `npx react-seo-skills` may
  re-run an older cached copy without checking the registry.
- **`--force`** overwrites the existing skill files — without it the installer
  detects the current install and skips with "already exists."

After updating, restart your coding agent if the skill does not appear. Agents
rescan their skill directories on startup.

---

## Freshness and verification

| Area                    | Verified against (26 Dec 2026)                                                                 |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| Next.js App Router      | Next.js 16.5 docs: `generateMetadata`, streaming metadata and `htmlLimitedBots`, Cache Components, async OG image params, `generateSitemaps` async `id`, `proxy.ts` |
| React and Vite          | React 19.3.x, Vite 8.x, react-helmet-async 3.2.x                                                |
| Google Search AI search | "Optimizing your website for generative AI features" (updated 2 Dec 2026), "Control how your content is used for generative AI" (Nov 2026) |
| Google Search Console   | Search generative AI control and generative AI performance report (global rollout 31 Aug 2026), AI query groups and impression share (Dec 2026), platform properties and API data |
| Bing                    | Bing Webmaster Tools AI Performance public preview (10 Feb 2026)                                |
| Other                   | Google Favorites (renamed 1 Dec 2026), Lighthouse 13.3 Agentic Browsing (May 2026), AIPREF `__usage_ai-training` draft (30 Oct 2026), 2026 GEO survey (arXiv:2607.14035), Ahrefs llms.txt study (May 2026) |

The skill tells agents to verify installed framework versions and current official
docs before writing code. Framework and search guidance change; re-audit the
reference files when Next.js, React, or Google Search documentation changes.

---

## What the agent learns

| Area                     | What it covers                                                                                                        |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| **Keywords**             | Ideation, search-intent clustering, validation, cannibalization checks, Search Console AI query groups, Bing grounding queries, no page-per-AI-variation spam |
| **Metadata**             | Title, description, canonical, Open Graph, Twitter cards, hreflang, viewport, Next.js streaming metadata and `htmlLimitedBots` |
| **Structured data**      | Schema.org JSON-LD with `@id` graphs, Organization, WebSite, Article, LocalBusiness, BreadcrumbList, retired-pattern warnings (sitelinks search box, FAQ rich results) |
| **Sitemap & robots**     | `sitemap.ts` / `sitemap.xml`, `generateSitemaps`, `robots.ts` / `robots.txt`, deliberate crawl and AI crawler policy |
| **AI-search visibility** | Google AI Overviews and AI Mode guidance, query fan-out, Search generative AI control and report, Bing AI Performance, Favorites, optional `llms.txt`, agentic readiness (Lighthouse Agentic Browsing) |
| **Vite / SPA**           | React 19 native metadata or `react-helmet-async`, CSR warnings, raw-HTML verification, prerendering guidance |

---

## Supported stacks

| Stack                | Reference                          | Status    |
| -------------------- | ---------------------------------- | --------- |
| Next.js App Router   | `skill/references/app-router.md`   | Available |
| Next.js Pages Router | `skill/references/pages-router.md` | Available |
| Vite + React         | `skill/references/react-vite.md`   | Available |

See the [roadmap](CHANGELOG.md#roadmap-planned) for details on planned stacks.

---

## Example prompts

Once the skill is installed, ask your agent things like:

- "Set up SEO metadata for my Next.js app."
- "Audit the SEO on this project and report what's missing."
- "Add Schema.org JSON-LD to my blog posts."
- "Should this site have an `llms.txt`, and what should it contain?"
- "My Vite SPA isn't ranking — what should I do?"
- "Set up a sitemap and `robots.txt` that match this site's crawl policy."
- "Audit my AI-search visibility: Search Console AI controls, AI crawlers, and Bing AI Performance."
- "Why does my page rank in Google Search but not appear in AI Mode?"
- "Review my site for 2026 GEO and agent readiness."

---

## Skill structure

```text
skill/
├── SKILL.md                       Entry point — rules, detection order, audit workflow
└── references/
    ├── language.md                JavaScript vs TypeScript detection
    ├── keywords.md                Keyword clustering, validation, AI demand signals
    ├── app-router.md              Next.js App Router (Next 16 streaming metadata, Cache Components)
    ├── pages-router.md            Next.js Pages Router
    ├── react-vite.md              Vite / SPA workflow, React 19 metadata, Helmet
    ├── structured-data.md         Schema.org JSON-LD, @id graphs, snippet controls
    ├── geo.md                     AI search (GEO), crawler policy, AI controls and reporting
    └── validation.md              Checks, AI reporting tools, redirects, agent readiness
```

## Requirements

- **Node.js 18 or newer** to run the installer

## Contributing

Contributions are welcome — content corrections and installer improvements.
Start with [CONTRIBUTING.md](CONTRIBUTING.md) and please read the
[Code of Conduct](CODE_OF_CONDUCT.md).

```bash
git clone https://github.com/daniel-amekpoagbe/react-seo-skills.git
cd react-seo-skills
npm test
```

---

## Author

**[Daniel Amekpoagbe](https://www.amekpoagbe.com/)** — Full-Stack Developer, Accra, Ghana.

Building fast, SEO-ready React, Vite, and Next.js apps. Portfolio at
[amekpoagbe.com](https://www.amekpoagbe.com/).

---

## License

[MIT](LICENSE) — Copyright (c) 2026 Daniel Amekpoagbe

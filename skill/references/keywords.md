# Keyword Clustering & Validation

Keyword strategy must happen before any metadata or structured data is written.
It determines page titles, descriptions, content hierarchy, URL slugs, and
schema types.

_Last verified: 2026-12-26 against Google Search's AI optimization guide and
current Search Console / Bing Webmaster Tools reporting._

---

## Rules

1. **Match project language** for any code output — see [language.md](language.md).
2. **One primary keyword per page.** Never target two competing intents on one URL.
3. **Cluster by search intent**, not topic similarity alone.
4. **Validate before committing** — check volume, difficulty, and SERP competition.
5. **Check cannibalization** — no two pages on the same site share a primary keyword.
6. **Map clusters to implementation** — primary keyword → title/H1, secondary → description/body.
7. **Treat AI search as demand research, not a new keyword religion.** Use Search
   Console AI query groups and Bing Webmaster Tools grounding queries to see what
   people actually ask and what AI systems retrieve. Do not create a page for
   every query fan-out variation; improve the page that already serves the topic
   first (see [geo.md](geo.md)).
8. **Do not map long-tail queries to FAQ schema for rich results.** Google
   removed FAQ rich results in May 2026. Cover useful questions in body copy and
   a visible FAQ section if it helps readers; add `FAQPage` markup only for
   genuine visible Q&A, with no expectation of a Google rich result.

---

## Step 1 — Ideation

Gather seed keywords using a combination of:

- **The product/service itself**: what does it do, who is it for, what problem
  does it solve?
- **User language**: how would a non-technical user search for this? How would
  they ask an AI assistant about it in a full sentence?
- **Competitor analysis**: what terms do ranking and cited competitors cover?
  (Use Ahrefs, Semrush, or free tools like Ubersuggest.)
- **Google autocomplete & "People also ask"**: real query patterns, zero cost.
- **Search Console** (if the site already has traffic):
  - Performance report: filter by impressions to find queries the site almost
    ranks for.
  - Insights report AI query groups: query themes that led to the site appearing
    in AI Overviews and AI Mode, and trending groups.
- **Bing Webmaster Tools AI Performance**: grounding queries used when AI
  systems retrieved content, if the site is connected.
- **AI assistant checks (manual)**: ask ChatGPT, Copilot, Claude, Perplexity,
  and Gemini the questions a buyer would ask. Record who gets cited; repeat
  later because answers vary.

Prompt the developer to answer:
1. Who is the primary user persona?
2. What is the one action they want the user to take?
3. What city/region/language is the target audience in?
4. Are there seasonal or event-driven search patterns?
5. What does the business want to be the obvious answer for in AI answers?

---

## Step 2 — Clustering

Group keywords by **search intent**, not just topic similarity.

| Intent | Description | Example |
|---|---|---|
| Informational | User wants to learn | "what is server side rendering" |
| Navigational | User wants a specific site/page | "Next.js docs routing" |
| Commercial | User is researching before buying | "best Next.js hosting" |
| Transactional | User is ready to act | "hire Next.js developer Ghana" |

**Clustering rules:**
- One primary keyword per page. Do not target two competing intents on one page.
- Group supporting (secondary) keywords that share the same intent around the
  primary keyword for that page.
- Long-tail keywords (3+ words, lower volume, higher conversion) should anchor
  service/product pages. Short-tail keywords (1-2 words, high volume, high
  competition) are for blog/educational content where you build authority over
  time.
- Local modifiers (city, country, region) go on location-specific pages, not
  sitewide.
- Where AI search is relevant, add an "AI prompt" column with the conversational
  questions the page should answer. Keep it separate from the keyword map so one
  page is not duplicated across every variation.

**Cluster format to produce:**

```
Page: /services/nextjs-development
Primary keyword: "Next.js developer for hire"
Secondary keywords:
  - "hire Next.js developer"
  - "Next.js web development services"
  - "freelance Next.js developer"
AI prompts to satisfy on this page:
  - "how much does a Next.js developer cost in Ghana?"
  - "who can build a Next.js ecommerce site?"
Intent: Transactional
Schema type: Service
```

---

## Step 3 — Validation

Before committing a keyword to a page, validate it:

### Volume & Difficulty
- Use **Google Keyword Planner**, **Ahrefs**, **Semrush**, or **Ubersuggest**.
- For new sites: target keywords with KD (keyword difficulty) below 30.
- For established sites: you can compete for KD 30–60 with strong content.
- Volume below 100/month is fine for transactional or local keywords — they
  convert better than high-volume informational ones.
- Volume and KD tools are directional in the AI-search era. A low-volume,
  high-intent question that AI assistants answer is still worth covering.

### SERP Analysis
- Search the keyword manually. Look at the top 5 results.
- If the top results are all large authority sites (Wikipedia, major news),
  reconsider. If small/medium sites rank, you can compete.
- Check if the SERP shows a featured snippet, local pack, or People Also Ask
  box — these are opportunities to structure content to win.
- Note whether an AI Overview, AI Mode result, or AI summary appears and which
  domains are cited. AI citations and organic rankings can differ; a page can be
  cited in AI answers without being the top blue link, and vice versa.
- Check whether the page type matches what is being cited (comparison page,
  service page, documentation, forum, video).

### Cannibalization Check
- Ensure no two pages on the site target the same primary keyword.
- Use Search Console > Performance > Pages to spot overlap on existing sites.
- On new sites, maintain a keyword map (a simple spreadsheet: URL | Primary KW
  | Secondary KWs | Intent | AI prompts | Status).

### AI-search validation
- Search Console generative AI performance report: if available, check which
  pages get AI impressions and clicks and at what CTR.
- Bing AI Performance: look at grounding queries and cited pages.
- For manual AI checks, repeat each prompt and paraphrases at least 3 times and
  record variance. Do not promise rankings or citations in AI answers.

---

## Step 4 — Mapping to Implementation

Once clusters are validated, hand them off to metadata and content:

| Cluster output | Where it goes |
|---|---|
| Primary keyword | `<title>`, `og:title`, H1 |
| Secondary keywords | `<meta description>`, body copy subheadings |
| Intent → Schema type | JSON-LD `@type` selection |
| Local modifiers | Page slug, title, LocalBusiness schema |
| Long-tail variations | Body copy, comparison tables, lists, and a visible FAQ section if useful |
| AI prompts | Clear answers in the section they belong to; no per-variation pages |
| AI query groups / grounding queries | Content refresh and internal link ideas |

---

## Tools Reference

| Tool | Free tier | Best for |
|---|---|---|
| Google Keyword Planner | Yes | Volume data |
| Google Search Console | Yes (own site only) | Gap analysis, AI query groups, AI impression share |
| Bing Webmaster Tools | Yes (own site only) | Indexing, AI Performance citations and grounding queries |
| Ubersuggest | Limited | Beginner research |
| Ahrefs | No | Full competitor analysis, AI visibility features |
| Semrush | Limited trial | Full competitor analysis, AI visibility features |
| AnswerThePublic | Limited | Question-based keyword ideation |
| ChatGPT / Copilot / Claude / Perplexity / Gemini | Yes | Manual AI-prompt checks; repeat and record variance |

# GEO and AI Search Visibility

AI visibility (also called GEO or AEO) is how your site appears in AI-powered
search experiences: Google AI Overviews and AI Mode, ChatGPT search, Microsoft
Copilot and Bing AI summaries, Claude, Perplexity, and other generative engines.

_Last verified: 2026-12-26 against Google Search's "Optimizing your website for
generative AI features" guide (updated 2 Dec 2026), "Control how your content
is used for generative AI" (Nov 2026), Search Console AI controls and reports,
Bing Webmaster Tools AI Performance, Google Favorites documentation, Lighthouse
13.3 Agentic Browsing, and the AIPREF training preference draft (Oct 2026)._

---

## Rules

1. **Match project language** for any code files — see [language.md](language.md).
   `robots.ts`/`robots.js`, page components, and routes follow project convention.
2. **Foundational SEO is the foundation.** Google says its generative AI features
   are rooted in core Search ranking and quality systems. Get crawling, indexing,
   metadata, performance, and content right before chasing GEO tactics. See
   [app-router.md](app-router.md), [react-vite.md](react-vite.md), and
   [validation.md](validation.md).
3. **Treat "AEO/GEO" as SEO for Google Search.** Google's guidance says there is
   no special AI schema, `llms.txt` requirement, chunking rule, or AI-only
   writing style. Do not create separate pages for every query fan-out variation
   or every "People also ask" question; Google's scaled content abuse policy
   covers content made primarily to manipulate rankings or AI responses.
4. **Make the crawl and content-use policy deliberate.** Distinguish training
   crawlers, search and citation crawlers, user-triggered fetchers, and browser
   agents. Do not assume every AI bot should be allowed or blocked. `robots.txt`
   is not a security boundary, and user-triggered fetchers often ignore it.
5. **Know the Google controls.** Google Search AI features are controlled mainly
   by the Search Console "Search generative AI" setting, `robots` meta tags, and
   `noindex`. The `Google-Extended` token does not control inclusion in AI
   Overviews or AI Mode; it controls Gemini training and grounding in other
   Google products.
6. **Treat `llms.txt` as optional.** Google Search says it ignores `llms.txt`
   and other special markup for AI features. A 2026 Ahrefs study of 137k
   domains found 97% of `llms.txt` files received zero requests in May 2026.
   Lighthouse 13.3 does audit for it under Agentic Browsing. Add it only when
   the site has a clear documentation or agent use case.
7. **Write factual, non-commodity content** — see "Content for AI citation"
   below. Google says unique, first-hand, expert content matters more than any
   technical trick.
8. **Measure with first-party reports and repeated checks.** Use Search Console's
   generative AI reporting and Bing Webmaster Tools' AI Performance report where
   available. Manual AI-chat checks are noisy; repeat them and record variance.
9. **Do not present GEO tactics as guaranteed wins.** A 2026 survey of 45 GEO
   studies (arXiv:2607.14035) found that published gains are conditional on
   content already being retrieved, that topical relevance and context position
   are the most reproducible levers, and that no reviewed technique showed a
   stable, cross-platform causal effect on organic discoverability.

---

## 1. Crawlers and fetchers: who is who

AI companies use different bots for different jobs. Blocking all of them can
remove your site from AI search answers; allowing all of them may allow model
training you did not intend.

| Operator  | Token / agent                         | Role                                                                 | robots.txt behavior                                                    |
| --------- | ------------------------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Google    | `Googlebot`                          | Google Search index, including AI Overviews, AI Mode, Discover AI     | Respects robots.txt; required for Google Search eligibility            |
| Google    | `Google-Extended`                    | Control token for Gemini training and Gemini app/Vertex grounding     | Set in robots.txt; does not affect Search inclusion                    |
| Google    | `GoogleOther`                        | Non-Search R&D crawls                                                  | Respects robots.txt                                                    |
| Google    | `Google-CloudVertexBot`              | Crawls on website-owner request for Vertex AI Agents                  | Respects robots.txt                                                    |
| Google    | `Google-Agent`                       | Browser agent on Google infrastructure acting for a user              | User-triggered fetcher; generally ignores robots.txt                   |
| Google    | `Google-GeminiNotebook`              | User-triggered fetch of sources added to Gemini Notebook               | Generally ignores robots.txt                                           |
| OpenAI    | `GPTBot`                             | Model training                                                         | Respects robots.txt                                                    |
| OpenAI    | `OAI-SearchBot`                      | ChatGPT search answers                                                 | Opting out means content is not shown in ChatGPT search answers        |
| OpenAI    | `ChatGPT-User`                       | User-triggered fetch in ChatGPT and custom GPTs                        | Robots.txt rules may not apply                                          |
| OpenAI    | `OAI-AdsBot`                         | Safety check for pages submitted as ChatGPT ads                         | No published robots statement                                          |
| Anthropic | `ClaudeBot`                          | Model training                                                         | Respects robots.txt                                                    |
| Anthropic | `Claude-SearchBot`                   | Claude search quality                                                  | Respects robots.txt                                                    |
| Anthropic | `Claude-User`                        | User-triggered fetch in Claude                                         | Respects robots.txt per Anthropic, but treat as user-triggered         |
| Anthropic | `Claude-Agent`                       | Browser agent used to complete tasks                                   | Separate from crawler settings; no robots.txt control stated           |
| Perplexity | `PerplexityBot`                    | Perplexity search results (not foundation-model training)              | Recommended to allow                                                   |
| Perplexity | `Perplexity-User`                  | User-triggered fetch                                                   | Generally ignores robots.txt                                           |
| Microsoft | `Bingbot`                            | Bing Search index (feeds Bing AI summaries and Copilot citations)      | Respects robots.txt                                                    |
| Apple     | `Applebot-Extended`                  | Apple Intelligence training control token                              | Set in robots.txt; does not affect search crawling                     |
| Others    | `CCBot`, `Meta-ExternalAgent`, `Amazonbot`, `Bytespider` | Common Crawl, Meta AI, Amazon, ByteDance crawlers | Verify each vendor's current documentation before writing rules        |

Notes:

- There are also browser agents from OpenAI, Anthropic, and others that act on
  behalf of a signed-in user. Google documents `Google-Agent` as a
  user-triggered fetcher with a published IP list and optional Web Bot Auth
  signing.
- Do not try to control user-triggered fetchers with robots.txt alone. Use rate
  limits, bot management, authentication, or CDN rules if you need to block
  them.
- Vendor user agents and policies change. Check the operator's documentation
  before shipping a crawler rule.

---

## 2. robots.txt and crawl policy

Use `robots.txt` to manage crawling where it applies, not as a security
boundary.

### Next.js App Router (`app/robots.ts`)

```ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: "*", allow: "/", disallow: ["/api/", "/admin/"] },
    ],
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

### Vite / Pages Router (`public/robots.txt`)

```txt
User-agent: *
Allow: /
Disallow: /api/
Disallow: /admin/

Sitemap: https://example.com/sitemap.xml
```

### Example policy: opt out of model training, stay eligible for AI search

This is a policy choice, not a recommendation for every site. It keeps search
and citation crawlers allowed while asking training crawlers to stay out:

```ts
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      { userAgent: "*", allow: "/", disallow: ["/api/", "/admin/"] },
      // Search and citation crawlers: allowed
      { userAgent: "Googlebot", allow: "/" },
      { userAgent: "Bingbot", allow: "/" },
      { userAgent: "OAI-SearchBot", allow: "/" },
      { userAgent: "Claude-SearchBot", allow: "/" },
      { userAgent: "PerplexityBot", allow: "/" },
      // Training crawlers: disallowed
      { userAgent: "GPTBot", disallow: "/" },
      { userAgent: "ClaudeBot", disallow: "/" },
      { userAgent: "Google-Extended", disallow: "/" },
      { userAgent: "Applebot-Extended", disallow: "/" },
      { userAgent: "CCBot", disallow: "/" },
    ],
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

This will not stop user-triggered fetchers or agents, and it does not block
training by companies that do not honor these tokens.

### Emerging preference signals

- **Shared AI training preference signal (AIPREF):** an Internet-Draft
  (`draft-kelley-aipref-training-preference-signal`, 30 Oct 2026) defines a
  robots.txt policy token, `user-agent: __usage_ai-training`. Google says it
  intends to support it in early 2027; Microsoft and OpenAI announced plans to
  honor it. It is not an adopted IETF standard yet.
- **Cloudflare Content Signals:** Cloudflare's policy adds a `Content-Signal`
  line to robots.txt with `search`, `ai-input`, and `ai-train` values, and
  Cloudflare-managed robots.txt rules for known AI crawlers. Support depends on
  the crawler and CDN, so treat it as a signal, not an enforcement mechanism.

Check the site's real policy before adding either. Do not paste both into client
sites by default.

---

## 3. Google Search AI controls

Google lets site owners manage Search generative AI features separately from
model training and separate from regular Search ranking.

| Control                                   | Where to set                                      | What it does                                                                                                                               |
| ----------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Search generative AI control              | Search Console > Settings > Search generative AI  | Includes or excludes the site from AI Overviews, AI Mode, and generative AI features in Discover. Default is include. Global rollout 31 Aug 2026. Not used as a ranking signal for other Search features. |
| `Google-Extended`                        | robots.txt                                         | Controls Gemini model training and grounding in the Gemini app and Vertex AI. Does not affect Search inclusion.                             |
| `nosnippet`, `max-snippet`              | `robots` meta tag, `X-Robots-Tag`                   | Limits snippet previews and can prevent content from being used as direct input for AI Overviews and AI Mode.                              |
| `data-nosnippet`                         | HTML attribute on page elements                    | Marks specific passages as excluded from snippets and AI grounding.                                                                       |
| `noindex`                                | `robots` meta tag, `X-Robots-Tag`                   | Keeps a page out of Google Search, including Search generative AI features.                                                                |
| Paywall markup + `data-nosnippet` / `max-snippet` | Page HTML + structured data                 | Lets paywalled content be eligible for snippets in AI features without exposing the full text.                                             |

Common mistakes:

- Adding `Disallow: /*` to robots.txt and wondering why a page is not in AI
  Overviews. Crawling is blocked.
- Disallowing `Google-Extended` expecting it to remove content from AI
  Overviews. It does not. Use the Search Console control.
- Blocking `OAI-SearchBot` or `Claude-SearchBot` and expecting citations in
  those assistants to continue.
- Blocking an AI bot in robots.txt but leaving the same content public and
  unauthenticated. robots.txt is a preference signal, not access control.

---

## 4. llms.txt, markdown, and `/ai` pages

`llms.txt` is an emerging community proposal (see [llmstxt.org](https://llmstxt.org))
for a curated overview of a site. It is not a Google Search requirement, and
Google says Google Search ignores it.

**Evidence to keep in mind:**

- Google's AI optimization guide says you do not need special AI files, markup,
  or Markdown to appear in Google Search AI features. Google Search ignores
  `llms.txt`.
- Ahrefs studied 137k domains with `llms.txt` files and found 97% got zero
  requests in May 2026. AI retrieval bots were a small share of the remaining
  fetches.
- Lighthouse 13.3 (May 2026) added an Agentic Browsing category that includes an
  `llms.txt` check. That is an agent-readiness signal, not a ranking factor.

**When to add it:** documentation sites, developer products, or API sites with
agents or tools that consume it. Place it at `public/llms.txt` (or serve it
from an app route).

**Format:**

```markdown
# Site Name

> One-sentence summary of what the site or business is.

## About

Brief factual description of the company, product, or service. 2–4 sentences.

## Services / Products

- Service or product name: brief description
- Service or product name: brief description

## Key Pages

- [Home](https://example.com): What the home page covers
- [About](https://example.com/about): Company background and team
- [Services](https://example.com/services): Full service listing

## Contact

- Email: hello@example.com
- Location: City, Country

## Social

- LinkedIn: https://linkedin.com/company/name
```

Notes:

- Keep it factual and concise. `llms-full.txt` is optional and only useful for
  systems that consume it.
- Markdown for Agents: Cloudflare (Feb 2026) converts HTML to Markdown when a
  client sends `Accept: text/markdown`. Next.js docs support the same pattern.
  Treat it as an optional machine-readability improvement, not a ranking lever.
- A dedicated `/ai` knowledge base page is optional. If you create one, give it
  plain factual prose, `AboutPage` or `WebPage` JSON-LD, and list it in the
  sitemap and `llms.txt` if those exist. Do not add it just for Google AI
  features; Google does not require it.

---

## 5. Favorites (formerly Preferred sources)

Google's Favorites feature (renamed from Preferred sources on 1 Dec 2026) lets
readers add a publisher to their favorites in Google Search. Favorited sites are
more likely to appear in Top Stories, and in AI Mode and AI Overviews as a
supporting link with a "Favorite" badge.

Eligibility is domain-level or subdomain-level, and the site must be included in
Search generative AI features in Search Console.

If helpful for your audience, embed the official button:

```html
<script async src="https://news.google.com/swg/js/v1/publisher.js"></script>
<div google-favorites-btn></div>
```

Optional theming: `data-theme="dark"` or `light`. The older
`google-add-preferred-source-btn` attribute still works and now shows the
updated "Add to favorites" label. This is optional; the button is not required
for a site to appear as a favorite.

---

## 6. Measuring AI search visibility

Use first-party data first. Manual AI-chat checks are noisy and vary by run,
location, personalization, and model version.

### Google Search Console

- **Generative AI performance report** (rolled out globally 31 Aug 2026):
  clicks, impressions, and CTR for AI Overviews and AI Mode, by page, country,
  date, and device. Search type includes web text and web multimodal (Lens,
  Circle to Search, uploaded images, Chrome image search). Search Labs
  experiments and the Gemini app are not included; Discover has a separate
  generative AI performance report.
- **Insights report:** AI query groups show top and trending query themes that
  led to your site appearing in AI Overviews and AI Mode. Impression share shows
  how often generative AI responses for a query group included a link to your
  site.
- **Settings > Search generative AI:** confirm the site is included. If the
  property is excluded, AI features will not show links and the generative AI
  report may be empty.
- **Search Console API:** generative AI performance data and platform
  properties are available in the API (Dec 2026).
- **Platform properties:** connect YouTube, Instagram, TikTok, and X properties
  for generative AI reporting for those surfaces, and use property groups for
  combined views.

### Bing Webmaster Tools

- **AI Performance** (public preview 10 Feb 2026): total citations in AI
  answers, average cited pages per day, grounding queries, page-level citation
  activity, and trends across Microsoft Copilot, Bing AI summaries, and partner
  integrations. Use grounding queries as content ideas.

### Optional manual baseline

If you track prompts manually, keep it small and honest:

| Date       | Tool         | Prompt / query                 | Cited? | Citation URL            | Position / prominence | Notes            |
| ---------- | ------------ | ------------------------------ | ------ | ----------------------- | --------------------- | ---------------- |
| 2026-12-26 | ChatGPT      | "best [service] in [city]"     | no     |                         |                       | Paraphrase run 2 |

Rules for manual tracking:

- Repeat each prompt 3 times and include 2 paraphrases. Report rates, not one
  screenshot.
- Record the answer's date and model/tool version if shown.
- Do not claim a causal win from a single snapshot. AI answers are stochastic.
- For database tracking, any table with these columns works. Supabase is one
  option:

```sql
create table geo_baseline (
  id uuid primary key default gen_random_uuid(),
  checked_at timestamptz default now(),
  query text not null,
  ai_tool text not null,
  cited boolean not null,
  citation_url text,
  position text,
  notes text
);
```

---

## 7. Content for AI citation

Google's 2026 AI optimization guide and the 2026 GEO research survey point to
the same durable levers:

- **Topical relevance is the most reproducible lever.** Be the best page on the
  topic you actually serve. Do not spin up thin pages for every fan-out query.
- **Unique, non-commodity content.** First-hand experience, original data,
  original analysis, and expert perspective stand out. Summaries of common
  knowledge are commodity content.
- **Accuracy and freshness.** Fix factual errors, keep dates and facts current,
  and align visible dates with `dateModified` in structured data.
- **Clear structure for humans.** Descriptive headings, short focused sections,
  direct answers near the top of sections, tables and lists where they help,
  specific numbers, names, dates, and places.
- **Cite your sources.** Link to primary sources and show authorship. Avoid
  vague superlatives ("world-class", "best-in-class").
- **High-quality media.** Relevant images and video can appear in generative AI
  search features. Follow image and video SEO basics.
- **Author and entity clarity.** Consistent business name, NAP, `sameAs`
  profiles, author bylines, and a real about page help people and machines know
  who is responsible for the content.

What Google explicitly says not to overdo:

- Chunking content into tiny pieces for AI. Google says there is no requirement
  to do this.
- Writing a special AI style or covering every long-tail variation. Google
  understands synonyms and meaning.
- Seeking inauthentic "mentions" across the web. Google's ranking systems and
  spam systems apply to generative AI features too.
- Adding special AI schema. Structured data can help rich results and entity
  clarity, but there is no special AI schema.

### Query fan-out

Google's AI features use query fan-out: one user prompt spawns concurrent
related queries. That does not mean one page per fan-out query. It means your
site should cover the topic well enough that one strong page can satisfy
several related sub-queries. Use Search Console AI query groups and Bing
grounding queries to find gaps, then improve existing pages before creating new
ones.

---

## 8. Agentic readiness

Browser agents use screenshots, raw HTML, and the accessibility tree. The same
foundations that make a site crawlable and usable help agents complete tasks.

Lighthouse 13.3's Agentic Browsing category (May 2026) checks:

- **WebMCP** tool registration (declarative HTML tools and imperative JS tools)
- **Agent-centric accessibility**: accessible names and labels, valid roles and
  tree relationships, and interactive content that is not hidden from the
  accessibility tree
- **Stability**: Cumulative Layout Shift
- **Discoverability**: presence of `llms.txt`

Practical steps:

- Use semantic HTML and proper labels on every interactive element.
- Keep layouts stable; avoid shifting controls and overlays over form fields.
- Give forms clear labels, predictable names, and visible error states.
- Serve content in the initial HTML where practical; agents may not wait for
  heavy client-side rendering.
- Consider WebMCP for agent-facing actions only where it fits the product. It is
  emerging and not a Google ranking requirement.
- Keep an eye on emerging agentic commerce protocols such as Google's Universal
  Commerce Protocol (UCP). Do not build core SEO around them yet.

---

## 9. GEO research caveats

The 2026 critical survey of 45 studies (arXiv:2607.14035, July 2026) is a useful
reality check:

- The original GEO paper's gains were measured with sources already present in
  the model's context. They do not prove gains in organic discoverability or
  durable traffic.
- Topical relevance and context position are the most reproducible levers.
- Generic heuristics transfer poorly; competition can erode individual gains;
  citation-oriented rewrites can hurt retrieval.
- Commercial AI-visibility audits show low source overlap between runs,
  substantial run-to-run variability, and fidelity gaps.

Translate that into practice:

- Prioritise being crawlable, indexable, authoritative, and genuinely useful.
- Test GEO changes on one template or section with before/after first-party
  data over enough time.
- Report AI visibility ranges and caveats, never guarantees.

---

## GEO Checklist

- [ ] Foundational SEO in place (crawlable, indexable, metadata, sitemap,
      performance)
- [ ] Search Console property verified and "Search generative AI" control set
      intentionally
- [ ] AI crawler policy decided: training versus search/citation versus
      user-triggered versus agents
- [ ] `robots.txt` / `robots.ts` reflects that policy; no accidental blocking of
      Googlebot, Bingbot, or desired AI search crawlers
- [ ] Page-level controls (`noindex`, `nosnippet`, `max-snippet`,
      `data-nosnippet`) used deliberately if needed
- [ ] `llms.txt` added only if there is a real use case, and accessible if present
- [ ] Structured data matches visible content and uses stable `@id` references
      where helpful; no retired sitelinks search box or FAQ rich-result chasing
- [ ] Generative AI performance report and Insights checked in Search Console
      (where available)
- [ ] Bing Webmaster Tools AI Performance checked (where available)
- [ ] Favorites button added if relevant to the audience
- [ ] Major pages have factual, well-structured, non-commodity content with
      clear headings and first-hand value
- [ ] Agent readiness basics covered: semantic HTML, accessible names, stable
      layout
- [ ] Baseline recorded with repeated checks and caveats if tracking manual AI
      prompts

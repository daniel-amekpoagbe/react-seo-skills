# Validation Tools and Checks

Run these after every SEO or AI-search implementation. Never assume output is
correct without checking.

_Last verified: 2026-12-26 against Google Search documentation, Search Console
AI reporting, Bing Webmaster Tools AI Performance, Lighthouse 13.3, and current
Next.js metadata behavior._

---

## Checklist

- [ ] SEO code uses the project's language (JS or TS) and matching file extensions
- [ ] Title and meta description present on every indexable route
- [ ] Canonical URL is absolute and matches the live URL
- [ ] Open Graph image resolves (1200×630 recommended) and has alt text
- [ ] JSON-LD matches visible content and passes the relevant validator;
      rich-result eligibility depends on the schema type and current Search
      feature availability (FAQ rich results removed May 2026, sitelinks search
      box removed 2024)
- [ ] `sitemap.xml` is accessible, lists all public routes, and uses real
      `lastmod` dates
- [ ] `robots.txt` is accessible, references the sitemap, and matches the
      intended crawl policy
- [ ] AI crawler policy is intentional: training, search/citation,
      user-triggered fetchers, and agents handled as intended
- [ ] Search Console "Search generative AI" control checked (Settings >
      Search generative AI); site is included unless exclusion is deliberate
- [ ] Google Search Console generative AI performance report checked if traffic
      is available
- [ ] Bing Webmaster Tools AI Performance checked if the site is submitted there
- [ ] Metadata is present in the initial HTML for bots that do not execute
      JavaScript (test with curl or the platform's preview tool). For Next.js
      15.2+, review streaming metadata and `htmlLimitedBots` if HTML-limited
      bots matter
- [ ] `llms.txt` is accessible only if the project intentionally adopts that
      convention
- [ ] Lighthouse / PageSpeed Insights checked; Agentic Browsing category
      reviewed if agents matter to the audience
- [ ] Redirects are one hop, return 301 or 308 for permanent moves, and
      canonicals/sitemap entries are updated

---

## Tools

| What                              | Tool                                                                 | Notes                                                                                      |
| --------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Meta tags & Open Graph            | https://www.opengraph.xyz                                            | Also test with each platform's own debugger/preview tool                                    |
| Structured data                   | https://search.google.com/test/rich-results                          | FAQ support removed in 2026; still useful for eligible rich results                        |
| Schema.org syntax                 | https://validator.schema.org                                         | Catches JSON-LD syntax and property issues                                                  |
| Search performance and AI traffic | https://search.google.com/search-console                             | Generative AI performance report, Insights AI query groups, Search generative AI control  |
| Bing indexing and AI citations    | https://www.bing.com/webmasters                                      | AI Performance report, indexing, sitemaps, IndexNow                                         |
| Crawl and indexing issues         | Search Console and Bing Webmaster Tools                              | Check coverage, sitemaps, robots.txt, and manual actions                                    |
| Lighthouse                        | Chrome DevTools > Lighthouse, https://pagespeed.web.dev              | Includes SEO, performance, accessibility, and the Agentic Browsing category                |
| Raw HTML for bots                 | `curl -s -A "<bot user agent>" https://example.com/page`             | Compare Googlebot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, and Bingbot if relevant  |
| Markdown for agents               | `curl -s -H "Accept: text/markdown" https://example.com/page`        | Only if the site or CDN implements content negotiation                                      |
| Sitemap XML                       | https://www.xml-sitemaps.com/validate-xml-sitemap.html               | Ensure valid XML, correct absolute URLs, and no noindex/blocked URLs in the sitemap          |
| IndexNow (optional)               | Bing Webmaster Tools / IndexNow                                      | Bing, Yandex, Seznam, and Naver participate; Google does not                                |

---

## AI-Visibility Checks in Detail

### Google Search Console

1. **Settings > Search generative AI**: confirm "Include my site's links and
   content in Search generative AI features" is selected. Default is include.
   Excluding removes the site from AI Overviews, AI Mode, and generative AI
   features in Discover and is not a ranking signal for other Search features.
2. **Generative AI performance report**: check clicks, impressions, and CTR for
   AI Overviews and AI Mode by page, country, device, and date. Available for all
   properties worldwide since 31 Aug 2026 where there is enough data. If the
   report is missing, check whether the property is excluded or has too few
   impressions.
3. **Insights report**: review AI query groups and impression share for topics
   that matter to the business.
4. **Platform properties**: connect YouTube, Instagram, TikTok, and X properties
   for generative AI reporting, and use property groups for combined views.
5. **API**: generative AI performance data and platform properties are available
   in the Search Console API (Dec 2026) for automated reporting.

### Bing Webmaster Tools

- **AI Performance report**: total citations, average cited pages, grounding
  queries, page-level citation activity, and trends for Microsoft Copilot, Bing
  AI summaries, and partner integrations. Use grounding queries for content
  ideas. Submit the site and sitemap and consider IndexNow for faster discovery
  of new URLs.

### Manual AI-chat checks

- Repeat each prompt at least 3 times and paraphrase it. Report rates and note
  the date, tool, and model if visible.
- Do not treat a single citation or a single miss as proof. AI answers are
  stochastic and differ by user, location, and time.
- Record results in the optional baseline table in [geo.md](geo.md).

---

## Performance Quick Checks

Core Web Vitals affect ranking. After SEO work, also check:

- [ ] Hero / LCP image is **not** lazy-loaded and uses a modern format
      (`next/image` in Next.js; explicit `width`/`height` elsewhere)
- [ ] LCP target: 2.5s or less
- [ ] INP target: 200ms or less. Watch heavy hydration, long tasks, and
      third-party scripts
- [ ] CLS target: 0.1 or less. Reserve space for images, embeds, and banners
- [ ] Images below the fold are lazy-loaded (`loading="lazy"`)
- [ ] No render-blocking third-party scripts in `<head>` — use `defer`, `async`,
      or `next/script` with an appropriate strategy
- [ ] Interactive elements have accessible names and labels; layout is stable
      for agents that use the accessibility tree
- [ ] Run [PageSpeed Insights](https://pagespeed.web.dev) and Lighthouse; review
      SEO, Performance, Accessibility, and Agentic Browsing (if relevant)

---

## Redirects and Migrations

- Use 301 or 308 for permanent moves; 302/307 for temporary moves only.
- Redirect to the final destination in one hop. No chains or loops.
- After a domain or URL change, update canonical URLs, sitemap entries, internal
  links, Open Graph URLs, and structured data `@id`/`url` values.
- Verify the old URL returns the redirect header and the new URL returns 200.
- Update `lastModified` for changed URLs and request indexing in Search Console
  and Bing Webmaster Tools where useful.

---

## Common Failures

| Symptom                                      | Likely cause                                                                                              |
| -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| OG image missing                             | Relative URL without `metadataBase` (Next.js) or missing absolute URL                                      |
| Meta tags missing in raw HTML                | CSR-only SPA, or Next.js streaming metadata reaching a bot that only reads the initial HTML                 |
| JSON-LD errors                               | Missing required fields, wrong `@type`, relative `url` or `image`, or bare `JSON.stringify` without escaping |
| No FAQ rich result                           | Expected: Google removed FAQ rich results in May 2026; `FAQPage` now only helps entity clarity              |
| Sitelinks search box missing                 | Expected: Google retired it in 2024; remove `SearchAction` markup if it was added only for Google            |
| Sitemap 404                                  | File not in `public/` (Vite) or missing `app/sitemap.ts` (Next.js)                                          |
| Sitemap has 50k+ URLs but is truncated       | Use `generateSitemaps` or a sitemap index                                                                  |
| Site not showing in AI Overviews / AI Mode   | Check Search Console "Search generative AI" setting, Googlebot access, `noindex`, and content eligibility   |
| AI chat does not cite the site               | Not necessarily a technical fault. Check crawl access for that platform's crawler, content quality, and run repeated checks |
| AI crawler blocked after robots update       | Too-broad user-agent groups or accidental disallow; validate with the vendor's robots.txt tester            |
| Duplicate titles                             | Missing per-route metadata on dynamic routes                                                                |

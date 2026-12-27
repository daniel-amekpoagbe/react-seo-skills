# Structured Data — Schema.org JSON-LD

JSON-LD is the recommended format for structured data by Google and all major
search engines. It is injected as a `<script type="application/ld+json">` tag
and does not interfere with page markup.

_Last verified: 2026-12-26 against Google Search structured data documentation.
Google removed FAQ rich results in May 2026 and retired the sitelinks search box
in 2024._

---

## Rules

1. **Match project language** — see [language.md](language.md). `.ts` helpers in
   TS projects, `.js` in JS projects.
2. Use JSON-LD — not Microdata or RDFa unless the project already uses them.
3. Always use absolute URLs in `url`, `image`, and `@id` fields.
4. Match `@type` to actual page content — never use `FAQPage` without real,
   visible question and answer content. Since May 2026, FAQ markup no longer
   produces a Google FAQ rich result.
5. Place the script in the page component body (App Router, Vite) or page
   component (Pages Router). Both render in the DOM for crawlers.
6. **Escape `<` when serializing JSON-LD.** Always write
   `JSON.stringify(jsonLd).replace(/</g, '\\u003c')` — never a bare
   `JSON.stringify(jsonLd)`. A `</script>` sequence inside CMS- or user-provided
   data would otherwise break out of the script tag (XSS). Apply this in every
   pattern below.
7. **Link entities with stable `@id` values.** When a page publishes more than
   one node, use an `@graph` (or cross-references) with stable IDs such as
   `https://example.com/#organization` and
   `https://example.com/blog/post#article`. Use the same `sameAs` profiles
   everywhere.
8. **Do not add removed or unsupported patterns for Google.** The sitelinks
   search box (`WebSite` + `SearchAction`) was retired in 2024. FAQ rich
   results were removed in May 2026. HowTo rich results were retired in 2023.
   Google also says there is no special schema for AI Overviews, AI Mode, or
   other generative AI features. Use structured data for rich results and
   entity clarity.
9. Validate with the Rich Results Test and Schema Markup Validator after every
   change. Rich-result availability changes; the Rich Results Test also drops
   support when Google retires a feature (FAQ support was removed in 2026).

---

## Choosing the Right Schema Type

Match schema type to page purpose:

| Page type            | Schema type                                                       |
| -------------------- | ----------------------------------------------------------------- |
| Home / business      | `Organization`, `LocalBusiness`, `WebSite` (site name entity)      |
| Service page         | `Service`                                                         |
| Product page         | `Product` (product snippet; merchant listing where eligible)       |
| Blog post / article  | `Article`, `BlogPosting`                                         |
| FAQ page             | `FAQPage` only when visible FAQ content exists (no Google rich result since 2026) |
| Person / portfolio   | `Person`, `ProfilePage`                                          |
| Event                | `Event`                                                           |
| Review               | `Review`, `AggregateRating` (Google does not show self-serving reviews for rich results) |
| Breadcrumbs          | `BreadcrumbList`                                                  |
| Video                | `VideoObject`                                                     |
| Job posting          | `JobPosting`                                                      |

Multiple schema types can appear on the same page (e.g., `Article` +
`BreadcrumbList`, or a single `@graph` linking `Organization`, `WebSite`, and
`BlogPosting`).

---

## Implementation Patterns

### App Router

Inject JSON-LD directly in the page component as a script tag. Do not use
the metadata API for structured data — it doesn't support it.

```tsx
// app/about/page.tsx
export default function AboutPage() {
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Organization",
    "@id": "https://example.com/#organization",
    name: "Company Name",
    url: "https://example.com",
    logo: "https://example.com/logo.png",
    contactPoint: {
      "@type": "ContactPoint",
      telephone: "+1-000-000-0000",
      contactType: "customer service",
    },
    sameAs: ["https://twitter.com/handle", "https://linkedin.com/company/name"],
  };

  return (
    <>
      <script
        type="application/ld+json"
        // .replace() prevents </script> breakout from untrusted data
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c"),
        }}
      />
      {/* page content */}
    </>
  );
}
```

### Pages Router

Inject in the page component body (preferred) or via a shared SEO component.

```tsx
// pages/about.tsx
export default function AboutPage() {
  const jsonLd = {
    "@context": "https://schema.org",
    "@type": "Organization",
    "@id": "https://example.com/#organization",
    name: "Company Name",
    url: "https://example.com",
  };

  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{
          __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c"),
        }}
      />
      {/* page content */}
    </>
  );
}
```

### React (Vite/SPA)

If the project uses Helmet, install `react-helmet-async` v3+ first. Pass JSON-LD through `<Helmet>`
or the `SEO` component:

```tsx
// src/pages/About.tsx
import { SEO } from "../components/SEO";

export default function AboutPage() {
  return (
    <>
      <SEO
        title="About Us"
        description="Learn about our team."
        canonical="https://example.com/about"
        jsonLd={{
          "@context": "https://schema.org",
          "@type": "Organization",
          "@id": "https://example.com/#organization",
          name: "Company Name",
          url: "https://example.com",
        }}
      />
      <main>{/* page content */}</main>
    </>
  );
}
```

See [react-vite.md](react-vite.md) for the full `SEO` component pattern.

---

## Common Schema Templates

### Organization + WebSite entity graph

Use a graph when the organization and website need to be linked. `WebSite`
`name` and `alternateName` help Google understand the site name. Do not include
a `SearchAction`; the sitelinks search box was retired in 2024.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://example.com/#organization",
      "name": "Company Name",
      "url": "https://example.com",
      "logo": {
        "@type": "ImageObject",
        "url": "https://example.com/logo.png"
      },
      "sameAs": [
        "https://www.linkedin.com/company/name",
        "https://twitter.com/handle"
      ],
      "contactPoint": {
        "@type": "ContactPoint",
        "telephone": "+1-000-000-0000",
        "contactType": "customer service"
      }
    },
    {
      "@type": "WebSite",
      "@id": "https://example.com/#website",
      "url": "https://example.com",
      "name": "Site Name",
      "alternateName": "Short Name",
      "publisher": { "@id": "https://example.com/#organization" }
    }
  ]
}
```

### LocalBusiness

```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "@id": "https://example.com/#localbusiness",
  "name": "Business Name",
  "image": "https://example.com/photo.jpg",
  "url": "https://example.com",
  "telephone": "+1-000-000-0000",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "123 Main St",
    "addressLocality": "City",
    "addressRegion": "Region",
    "postalCode": "00000",
    "addressCountry": "GH"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": 5.6037,
    "longitude": -0.187
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "09:00",
      "closes": "17:00"
    }
  ]
}
```

### Article / BlogPosting

```json
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "@id": "https://example.com/blog/post-slug#article",
  "headline": "Post Title",
  "description": "Post excerpt or summary.",
  "image": "https://example.com/blog/cover.jpg",
  "url": "https://example.com/blog/post-slug",
  "author": {
    "@type": "Person",
    "name": "Author Name",
    "url": "https://example.com/authors/name"
  },
  "publisher": {
    "@type": "Organization",
    "@id": "https://example.com/#organization",
    "name": "Site Name",
    "logo": {
      "@type": "ImageObject",
      "url": "https://example.com/logo.png"
    }
  },
  "datePublished": "2026-01-01T00:00:00Z",
  "dateModified": "2026-06-01T00:00:00Z",
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://example.com/blog/post-slug"
  },
  "isPartOf": { "@id": "https://example.com/#website" }
}
```

### FAQPage

Optional. Use `FAQPage` only when the page contains genuine, visible
question-and-answer content. It no longer produces a Google FAQ rich result
(removed May 2026) and is not required for AI search. Do not add it just for
markup's sake.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What is the question?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The answer to the question."
      }
    },
    {
      "@type": "Question",
      "name": "Another question?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The answer."
      }
    }
  ]
}
```

### BreadcrumbList

```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Blog",
      "item": "https://example.com/blog"
    },
    {
      "@type": "ListItem",
      "position": 3,
      "name": "Post Title",
      "item": "https://example.com/blog/post-slug"
    }
  ]
}
```

---

## Controls That Affect Snippets and AI Features

Structured data is not the only way to control what appears in Search and AI
features. If the client wants to limit snippets or AI grounding, these controls
are handled outside JSON-LD:

| Control                                   | Where to set                              | Effect                                                                       |
| ----------------------------------------- | ----------------------------------------- | ---------------------------------------------------------------------------- |
| `nosnippet`                               | `robots` meta tag / `X-Robots-Tag`         | No text snippet or preview for the page; can also prevent use as direct AI input |
| `max-snippet:[number]`                   | `robots` meta tag / `X-Robots-Tag`         | Limits snippet length; can also prevent use as direct AI input                |
| `data-nosnippet`                          | HTML attribute on an element              | Excludes that passage from snippets and AI grounding                          |
| `noindex`                                 | `robots` meta tag / `X-Robots-Tag`         | Page is excluded from Google Search, including Search AI features             |
| Paywall markup + `data-nosnippet`         | Page HTML + JSON-LD                       | Makes paywalled content eligible for snippets without exposing full text      |

See [geo.md](geo.md) and Google's "Control how your content is used for
generative AI" documentation for the combination that matches the client's goal.

---

## Dynamic JSON-LD Helper

For apps with many schema types, use a shared helper. Match file extension to
project language.

### TypeScript (`lib/structured-data.ts`)

```ts
export function buildArticleSchema(post: {
  title: string;
  excerpt: string;
  coverImage: string;
  author: string;
  publishedAt: string;
  updatedAt: string;
  slug: string;
}) {
  return {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    "@id": `https://example.com/blog/${post.slug}#article`,
    headline: post.title,
    description: post.excerpt,
    image: post.coverImage,
    url: `https://example.com/blog/${post.slug}`,
    author: { "@type": "Person", name: post.author },
    datePublished: post.publishedAt,
    dateModified: post.updatedAt,
    mainEntityOfPage: {
      "@type": "WebPage",
      "@id": `https://example.com/blog/${post.slug}`,
    },
  };
}
```

### JavaScript (`lib/structured-data.js`)

```js
export function buildArticleSchema(post) {
  return {
    "@context": "https://schema.org",
    "@type": "BlogPosting",
    "@id": `https://example.com/blog/${post.slug}#article`,
    headline: post.title,
    description: post.excerpt,
    image: post.coverImage,
    url: `https://example.com/blog/${post.slug}`,
    author: { "@type": "Person", name: post.author },
    datePublished: post.publishedAt,
    dateModified: post.updatedAt,
    mainEntityOfPage: {
      "@type": "WebPage",
      "@id": `https://example.com/blog/${post.slug}`,
    },
  };
}
```

---

## Validation

See [validation.md](validation.md).

Common errors to check:

- Missing required fields (e.g., `headline` for Article)
- Wrong `@type` for the content
- Relative URLs instead of absolute URLs in `image`, `url`, `@id` fields
- `datePublished` not in ISO 8601 format
- Bare `JSON.stringify` without the `.replace(/</g, '\\u003c')` escape (XSS risk)
- Still using retired Google patterns: `WebSite` + `SearchAction` for sitelinks
  search box, FAQ markup for rich results, or HowTo markup
- `@id` values that do not match the canonical URL or change between builds

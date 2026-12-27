# React + Vite — Metadata, Sitemap & Robots

Applies to Vite + React apps with `vite.config.ts`, `.js`, `.mjs`, `.mts`, or
`.cts` (or `vite` in `package.json`). Match file extensions to the project
language; see [language.md](language.md).

_Last verified: 2026-12-26 against React 19.3, Vite 8.x, and react-helmet-async
3.2.x._

## Rules

1. Match the project's language and file extensions.
2. Never suggest Next.js metadata exports, `generateMetadata`, `sitemap.ts`,
   or `robots.ts` for a Vite app.
3. **Choose the React metadata approach deliberately.**
   - **React 19+:** prefer native document metadata in JSX (`<title>`, `<meta>`,
     `<link>`), which React hoists into the document head.
   - **React 16–18, SSR, or projects already using Helmet:** use
     `react-helmet-async` 3.x. It also supports React 19 natively, so keep it if
     the project already uses its API to avoid churn.
   - Never use the deprecated `react-helmet` package.
   - In a client-only SPA, metadata is applied after JavaScript runs. React 19
     hoisting does not change that.
4. Place static crawl files in `public/`: `robots.txt` and `sitemap.xml`.
5. Warn about CSR limitations. Metadata can update after JavaScript executes,
   but the initial HTML may be empty for non-JavaScript consumers. Crawlers,
   social fetchers, AI crawlers, and browser agents may inspect only the initial
   HTML. Recommend prerendering, SSG, or SSR when route indexing matters.
6. Match dependency versions before writing code: check `react`, `react-dom`,
   `vite`, and `react-helmet-async` in `package.json`. Current majors at last
   verification: React 19.3.x, Vite 8.x, react-helmet-async 3.2.x.

## Agent Workflow

1. Detect language, React version, Vite version, and the package manager from
   the lockfile.
2. Choose native React metadata or `react-helmet-async` based on the React
   version, existing dependencies, and rendering needs.
3. If using Helmet, wrap the app root in `HelmetProvider` and create a shared
   `SEO` component for indexable routes.
4. Add site-wide defaults in `index.html` and route-level metadata using the
   chosen approach.
5. Create `public/robots.txt` and `public/sitemap.xml` when applicable.
6. Add `public/llms.txt` only when the project has a deliberate use case for it.
7. Verify what is present in the raw initial HTML (view source or curl), not
   just in the browser DOM after hydration.
8. Warn when the app is CSR-only and initial HTML or indexable route content
   matters.

## index.html Defaults

Keep fallback tags for the home route and non-JavaScript consumers. Per-route
metadata can override them through React or the chosen metadata library.

```html
<title>Site Name</title>
<meta name="description" content="Site-wide fallback description." />
<link rel="canonical" href="https://example.com/" />
<meta property="og:title" content="Site Name" />
<meta property="og:description" content="Site-wide fallback description." />
<meta property="og:image" content="https://example.com/og/default.png" />
```

## sitemap.xml and robots.txt

Create `public/sitemap.xml` with absolute URLs for every public route and
`public/robots.txt` with an intentional crawl policy and sitemap reference:

```txt
User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

For generated sitemaps, write the file during the build or use the project's
existing build tooling. Do not use Next.js route conventions in Vite. For
AI crawler rules, see [geo.md](geo.md); keep `public/robots.txt` aligned with
the site's documented policy.

## React Metadata Pattern

### React 19+ native metadata

Put document metadata in the route component. React hoists it to `<head>`.

```tsx
export default function AboutPage() {
  return (
    <>
      <title>About Us - Site Name</title>
      <meta name="description" content="Learn about our team." />
      <link rel="canonical" href="https://example.com/about" />
      <meta property="og:title" content="About Us - Site Name" />
      <meta property="og:description" content="Learn about our team." />
      <meta property="og:image" content="https://example.com/og/about.png" />
      <main>{/* page content */}</main>
    </>
  );
}
```

### react-helmet-async (React 16–18, SSR, or existing Helmet projects)

Wrap the app root once:

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { HelmetProvider } from "react-helmet-async";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <HelmetProvider>
      <App />
    </HelmetProvider>
  </StrictMode>,
);
```

Create one reusable `SEO` component and pass route-specific values rather than
repeating metadata blocks:

```tsx
// src/components/SEO.tsx
import type { ReactNode } from "react";
import { Helmet } from "react-helmet-async";

type SEOProps = {
  title: string;
  description: string;
  canonical: string;
  ogImage?: string;
  ogType?: "website" | "article";
  noIndex?: boolean;
  jsonLd?: Record<string, unknown>;
  children?: ReactNode;
};

export function SEO({
  title,
  description,
  canonical,
  ogImage = "https://example.com/og/default.png",
  ogType = "website",
  noIndex = false,
  jsonLd,
  children,
}: SEOProps) {
  return (
    <Helmet prioritizeSeoTags>
      <title>{title}</title>
      <meta name="description" content={description} />
      <link rel="canonical" href={canonical} />
      {noIndex ? <meta name="robots" content="noindex, nofollow" /> : null}

      <meta property="og:title" content={title} />
      <meta property="og:description" content={description} />
      <meta property="og:url" content={canonical} />
      <meta property="og:image" content={ogImage} />
      <meta property="og:type" content={ogType} />
      <meta name="twitter:card" content="summary_large_image" />
      <meta name="twitter:title" content={title} />
      <meta name="twitter:description" content={description} />
      <meta name="twitter:image" content={ogImage} />

      {jsonLd ? (
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{
            __html: JSON.stringify(jsonLd).replace(/</g, "\\u003c"),
          }}
        />
      ) : null}
      {children}
    </Helmet>
  );
}
```

JSON-LD is easier to validate when it describes the visible page content; see
[structured-data.md](structured-data.md).

## CSR and Prerendering

A default Vite SPA may render only an empty root element in the initial HTML.
Some crawlers, social fetchers, AI crawlers, and link unfurlers may not execute
JavaScript. Recommend prerendering, SSG, or SSR when indexable route content and
metadata must be present in the initial response. Do not imply that a metadata
library makes a client-only SPA server-rendered.

Options depend on the project: Vite SSR/prerender tooling, React Router framework
mode, or moving the marketing pages to a server-rendered stack. Present the
trade-offs instead of prescribing a migration.

## GEO

| Asset            | Location                                    |
| ---------------- | ------------------------------------------- |
| `llms.txt`       | `public/llms.txt` when deliberately adopted |
| AI crawler rules | `public/robots.txt`                         |
| JSON-LD          | Route component or shared SEO component     |

See [geo.md](geo.md) for crawler policy, Google AI controls, measurement, and
content guidance, and [validation.md](validation.md) for verification.

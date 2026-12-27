# App Router — Metadata, Sitemap & Robots

Applies to Next.js 13.2+ with the `app/` directory. Current release at last
verification: Next.js 16.5.x (December 2026). Next.js 15.5.x is maintenance LTS.

**Do not use this file for Vite or plain React apps.** Handle React metadata
according to the rendering strategy of that project.

_Last verified: 2026-12-26 against Next.js 16.5 documentation (generateMetadata,
htmlLimitedBots, sitemap, generating static params, metadata and OG images)._

---

## Rules

1. **Match project language** — see [language.md](language.md). Use `.tsx`/`.ts`
   in TypeScript projects, `.jsx`/`.js` in JavaScript projects.
2. Export `metadata` or `generateMetadata` from Server Components — never use
   `next/head` in App Router. Import the `Metadata` type from `next`.
3. Set `metadataBase` in the root layout for absolute OG image URLs.
4. Inject JSON-LD in page components — the metadata API does not support it.
5. Place `sitemap.ts` / `sitemap.js` and `robots.ts` / `robots.js` in `app/`.
6. **Check the Next.js version before writing dynamic metadata.** Next.js 16
   removed synchronous access to `params`, `searchParams`, `cookies`,
   `headers`, and `draftMode`. `params` is a `Promise` in `generateMetadata`
   and page components. In `opengraph-image`, `twitter-image`, `icon`, and
   `apple-icon`, both `params` and `generateImageMetadata`'s `id` are now
   `Promise`s. With `generateSitemaps`, `sitemap({ id })` now receives `id` as a
   `Promise`. Next.js 14 and earlier still use plain objects.
7. **Understand streaming metadata (Next.js 15.2+).** For dynamically rendered
   pages, Next.js can stream the initial UI without waiting for
   `generateMetadata`; the metadata tags are appended to the `<body>` once ready.
   Googlebot is verified to read streamed metadata. HTML-limited bots (Next's
   default regex includes Bingbot, Twitterbot, Slackbot, and similar) wait for
   `generateMetadata` so tags land in `<head>`. You can override detection with
   `htmlLimitedBots`, but do not add Googlebot. If AI or social crawlers matter
   to the site, confirm their user agent is covered or test with their preview
   tool. See "Streaming metadata" below.
8. **Account for Cache Components (Next.js 16.4+).** Cache Components are
   recommended from 16.4, enabled by default in new `create-next-app` apps, and
   become the default in Next.js 17. When `cacheComponents` is enabled,
   `generateMetadata` follows the same rules as other components. If metadata
   reads runtime data or uncached data, it defers to request time; if the page is
   otherwise fully prerenderable, Next.js raises an error until you cache the
   data with `'use cache'` or add a dynamic marker. See "Cache Components"
   below.
9. **Use `proxy.ts`, not `middleware.ts`, on Next.js 16.** Middleware was
   renamed to Proxy. Keep permanent redirects in `next.config` redirects or
   `proxy.ts`, avoid redirect chains, and update canonicals and sitemap URLs
   after URL changes.

---

## Metadata API

Next.js App Router provides two ways to set metadata.

### Static Metadata

Use when the page content is fixed (home, about, services).

```tsx
// app/page.tsx or app/about/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Page Title — Site Name",
  description: "A clear, helpful description under 160 characters.",
  authors: [{ name: "Author Name" }],
  robots: "index, follow",
  alternates: {
    canonical: "https://example.com/page-slug",
  },
  openGraph: {
    title: "Page Title — Site Name",
    description: "Same or slightly different from the meta description.",
    url: "https://example.com/page-slug",
    siteName: "Site Name",
    images: [
      {
        url: "https://example.com/og/page-slug.png",
        width: 1200,
        height: 630,
        alt: "Descriptive alt text for the OG image",
      },
    ],
    locale: "en_US",
    type: "website", // or 'article' for blog posts
  },
  twitter: {
    card: "summary_large_image",
    title: "Page Title — Site Name",
    description: "Twitter-specific description (can be shorter).",
    images: ["https://example.com/og/page-slug.png"],
    creator: "@twitterhandle",
  },
};
```

### Dynamic Metadata

Use when the page is driven by data (blog posts, product pages, user profiles).

```tsx
// app/blog/[slug]/page.tsx
import type { Metadata } from "next";

type Props = {
  params: Promise<{ slug: string }>;
};

export async function generateMetadata({ params }: Props): Promise<Metadata> {
  const { slug } = await params;
  const post = await fetchPost(slug);

  return {
    title: `${post.title} — Blog`,
    description: post.excerpt,
    alternates: {
      canonical: `https://example.com/blog/${slug}`,
    },
    openGraph: {
      title: post.title,
      description: post.excerpt,
      type: "article",
      publishedTime: post.publishedAt,
      modifiedTime: post.updatedAt,
      authors: [post.author],
      images: [{ url: post.coverImage, width: 1200, height: 630 }],
    },
  };
}
```

**Check the project's `next` version in `package.json` before writing this code:**

- **Next.js 15+:** `params` is a `Promise`. Type it as `Promise<{ slug: string }>`
  and `await` it (as shown above). Next.js 16 removed synchronous access.
- **Next.js 14 and earlier:** `params` is a plain object. Type it as
  `{ slug: string }` and do not `await` it.

### Default Metadata in layout.tsx

Set site-wide fallback metadata in the root layout. Page-level metadata merges
and overrides these values.

```tsx
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://example.com"), // required for absolute OG URLs
  title: {
    default: "Site Name",
    template: "%s — Site Name", // page titles render as "Page Title — Site Name"
  },
  description: "Site-wide fallback description.",
  openGraph: {
    siteName: "Site Name",
    locale: "en_US",
    type: "website",
  },
};
```

`viewport` and `themeColor` are separate from `metadata` in Next.js 14+:

```tsx
import type { Viewport } from "next";

export const viewport: Viewport = {
  width: "device-width",
  initialScale: 1,
  themeColor: "#0a0a0a",
};
```

### hreflang (Multilingual)

```tsx
export const metadata: Metadata = {
  alternates: {
    canonical: "https://example.com/about",
    languages: {
      en: "https://example.com/about",
      fr: "https://example.com/fr/about",
      "x-default": "https://example.com/about",
    },
  },
};
```

---

## Streaming metadata and htmlLimitedBots

On dynamically rendered pages, Next.js streams metadata after the initial UI and
appends the tags to the `<body>`. This reduces TTFB and can help LCP. Bots that
execute JavaScript and inspect the full DOM (Googlebot is verified) read it.
Bots that only read the initial HTML need metadata in `<head>`.

Next.js detects HTML-limited bots by User-Agent. The default list covers common
bots such as Bingbot, Twitterbot, and Slackbot. Only override it when a bot you
need is missing from the default list and is known to require metadata in the
initial HTML:

```ts
// next.config.ts
import type { NextConfig } from "next";

const config: NextConfig = {
  // Replaces the default list entirely. Add only bots that truly need it.
  // BAD: do not add Googlebot; Next.js verified Googlebot reads streamed metadata.
  // The documented list of default bots is in the Next.js docs.
  htmlLimitedBots: /MyMissingMetadataBot|AnotherSimpleCrawler/,
};

export default config;
```

To force metadata into the initial `<head>` for every request (disables
streaming), Next.js documents `htmlLimitedBots: /.*/`. Expect slower responses.

For AI search visibility, check whether the AI crawlers you care about
(Googlebot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, Bingbot) receive
title and description in the raw HTML. Use `curl -A "<bot user agent>"` or the
vendor's URL inspection/preview tooling. Do not assume every AI crawler executes
JavaScript.

---

## Cache Components and generateMetadata (Next.js 16.4+)

Enable Cache Components in `next.config.ts`:

```ts
const nextConfig = {
  cacheComponents: true,
  partialPrefetching: true,
};
export default nextConfig;
```

When Cache Components are enabled:

- If `generateMetadata` accesses runtime data (`cookies()`, `headers()`,
  `params`, `searchParams`) or performs uncached data fetching, it defers to
  request time.
- If other parts of the page also defer, prerendering produces a static shell
  and metadata streams with the deferred content.
- If the page or layout is otherwise fully prerenderable, Next.js raises a build
  error. Choose one: cache data that does not depend on runtime data, or add an
  explicit dynamic marker.

```tsx
// app/page.tsx — cache metadata that fetches external data
export async function generateMetadata() {
  "use cache";
  const { title, description } = await db.query("site-metadata");
  return { title, description };
}
```

For metadata that truly needs runtime data, add an intentional dynamic marker
component (from the Next.js docs):

```tsx
import { Suspense } from "react";
import { connection } from "next/server";

const DynamicMarker = async () => {
  await connection();
  return null;
};

export default function Page() {
  return (
    <>
      <article>Static content</article>
      <Suspense fallback={null}>
        <DynamicMarker />
      </Suspense>
    </>
  );
}
```

Next.js 16.4 also adds `ensureStatic` for routes that must stay static:

```tsx
export const ensureStatic = "navigation"; // or "prefetch" or "shell"
```

---

## File-based OG images (Next.js 16+)

In `opengraph-image`, `twitter-image`, `icon`, and `apple-icon`, Next.js 16 made
`params` and `id` `Promise`s in the default image-generating function.
`generateImageMetadata` still receives synchronous `params` and returns
metadata objects with `id` values.

```tsx
// app/shop/[slug]/opengraph-image.tsx
import { ImageResponse } from "next/og";

export async function generateImageMetadata({
  params,
}: {
  params: { slug: string };
}) {
  const { slug } = params;
  return [
    { id: "1", alt: `${slug} product image`, size: { width: 1200, height: 630 } },
  ];
}

export default async function Image({
  params,
  id,
}: {
  params: Promise<{ slug: string }>;
  id: Promise<string>;
}) {
  const { slug } = await params;
  const imageId = await id;

  return new ImageResponse(
    (
      <div
        style={{
          display: "flex",
          fontSize: 64,
          background: "white",
          width: "100%",
          height: "100%",
        }}
      >
        {slug} ({imageId})
      </div>
    ),
    { width: 1200, height: 630 },
  );
}
```

Check the installed Next.js version: in Next.js 15 and earlier these values were
not Promises.

---

## sitemap.ts

Place at `app/sitemap.ts`. Next.js generates `/sitemap.xml` automatically.

Note: Google largely ignores `changeFrequency` and `priority`. Use real
`lastModified` dates when content changes; do not set `lastModified` to
`new Date()` on every build.

### Static sitemap

```ts
// app/sitemap.ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: "https://example.com",
      lastModified: new Date("2026-12-01"),
      changeFrequency: "monthly",
      priority: 1,
    },
    {
      url: "https://example.com/about",
      lastModified: new Date("2026-11-15"),
      changeFrequency: "yearly",
      priority: 0.8,
    },
  ];
}
```

### Dynamic sitemap

```ts
// app/sitemap.ts
import type { MetadataRoute } from "next";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
  const posts = await fetchAllPosts(); // your data fetching

  const postEntries: MetadataRoute.Sitemap = posts.map((post) => ({
    url: `https://example.com/blog/${post.slug}`,
    lastModified: new Date(post.updatedAt),
    changeFrequency: "weekly",
    priority: 0.7,
  }));

  return [
    { url: "https://example.com", lastModified: new Date("2026-12-01"), priority: 1 },
    ...postEntries,
  ];
}
```

### Large sites with generateSitemaps

For sites above the sitemap URL limit (50,000 URLs or 50 MB uncompressed), use
`generateSitemaps`. In Next.js 16, the `id` passed to `sitemap` is a `Promise`.

```ts
// app/products/sitemap.ts
import type { MetadataRoute } from "next";

export async function generateSitemaps() {
  return [{ id: 0 }, { id: 1 }, { id: 2 }];
}

export default async function sitemap({
  id,
}: {
  id: Promise<number>;
}): Promise<MetadataRoute.Sitemap> {
  const resolvedId = await id; // Next.js 16: await the id; earlier versions pass a number
  const offset = resolvedId * 50000;
  const products = await fetchProducts({ offset, limit: 50000 });

  return products.map((product) => ({
    url: `https://example.com/products/${product.slug}`,
    lastModified: new Date(product.updatedAt),
  }));
}
```

Submit the sitemap in Google Search Console and Bing Webmaster Tools. Google does
not use IndexNow; Bing, Yandex, Seznam, and Naver do. See [validation.md](validation.md).

---

## robots.ts

Place at `app/robots.ts`. Next.js generates `/robots.txt` automatically.

```ts
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [
      {
        userAgent: "*",
        allow: "/",
        disallow: ["/api/", "/admin/", "/private/"],
      },
    ],
    sitemap: "https://example.com/sitemap.xml",
  };
}
```

Only add service-specific or AI crawler rules when the site has a documented
crawl policy. Distinguish training crawlers from search and citation crawlers,
and note that user-triggered fetchers may ignore robots.txt. `Google-Extended`
does not control AI Overviews or AI Mode; use the Search Console "Search
generative AI" control for that. See [geo.md](geo.md) for the crawler table,
example policies, and Google's controls.

---

## Redirects

On Next.js 16, `middleware.ts` was renamed to `proxy.ts`. Permanent redirects
can live in `next.config.ts` (`redirects()`, with `permanent: true` for 308 or
a custom status code for 301) or in `proxy.ts`. After a URL change, verify one
hop per redirect, no chains, updated canonicals, and updated sitemap entries.
See the redirect guidance in [validation.md](validation.md).

---

## Validation

See [validation.md](validation.md).

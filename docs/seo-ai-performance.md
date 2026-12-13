# SEO, AI search and performance: what's implemented

What bhuvneshverma.dev currently does for search engines, AI assistants (AEO/GEO), performance, accessibility and security. Only features that still exist are listed. Things that were removed along with the system design notes (TechArticle/BlogPosting schema, breadcrumbs, RSS) are left out.

## SEO (classic search)

| What | Where |
|---|---|
| Name-first home title (`Bhuvnesh Verma \| Product Engineer, …`); other pages use `Page \| Site` | `src/components/BaseHead.astro` |
| Keyword-targeted meta descriptions on every page (name, role, Nagpur, India, system design roadmap) | `src/pages/index.astro`, `src/pages/system-design-roadmap.astro` |
| Canonical URL on every page (built from `site`, query strings dropped) | `BaseHead.astro` |
| Robots meta: `index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1` | `BaseHead.astro` |
| `noindex, follow` on 404, 500 and the placeholder `design-patterns` page | `src/pages/404.astro`, `500.astro`, `design-patterns.astro` |
| XML sitemap that leaves out the noindex pages | `astro.config.mjs` (`@astrojs/sitemap` filter) |
| `robots.txt` with a sitemap pointer | `public/robots.txt` |
| One `<h1>` per page; real section headings | components |
| Consistent trailing-slash URLs | `wrangler.jsonc` (`auto-trailing-slash`) |
| 301 redirects for removed URLs (old notes → roadmap, `/rss.xml` → `/`, old OG image) | `public/_redirects` |
| Third-person bio, the same role line used everywhere | `src/data/site-config.ts` |
| `author` meta | `BaseHead.astro` |

## Social sharing

| What | Where |
|---|---|
| Open Graph: type, url, title, description, image, image alt | `BaseHead.astro` |
| Twitter/X `summary_large_image` card | `BaseHead.astro` |
| Generated 1200×630 OG card; renamed to `og-v2.png` to clear cached previews | `public/`, `_redirects` |

## Structured data (JSON-LD)

| What | Where |
|---|---|
| Site-wide `@graph` on every page: **Person** (name, jobTitle, description, image, Nagpur address, alumniOf Ramdeobaba University, `knowsAbout` skills list, `sameAs` GitHub/LinkedIn/Instagram) + **WebSite** | `BaseHead.astro` |
| Home: **ProfilePage** with `mainEntity` → Person, plus `dateModified` | `src/pages/index.astro` |
| Roadmap: **WebPage** schema | `src/pages/system-design-roadmap.astro` |

## AI search: AEO / GEO

| What | Where |
|---|---|
| Explicit allow-list for AI crawlers: GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended, Bingbot | `public/robots.txt` |
| `/llms.txt`: a plain-Markdown map of the site (bio, links, pages, sitemap) for AI assistants, generated at build time | `src/pages/llms.txt.ts` |
| Entity-rich Person schema (`sameAs`, `knowsAbout`, `alumniOf`, location) so AI engines connect the name to the profiles | `BaseHead.astro` |
| Clean accessibility tree for AI agents (Lighthouse "Agentic Browsing"): labeled skill icons, no unlabeled `role="img"` | `src/components/Skills.astro` |

## Performance

| What | Where |
|---|---|
| All CSS inlined into the HTML (no render-blocking stylesheet request) | `astro.config.mjs` (`inlineStylesheets: 'always'`) |
| Theme script inlined in `<head>`: no flash of the wrong theme, no extra request | `src/layouts/BaseLayout.astro` |
| **No client-side router:** Astro `ClientRouter` replaced with native CSS `@view-transition` (removes a 6 KB JS file from the critical path) | `BaseLayout.astro`, `src/styles/global.css` |
| Self-hosted DM Sans (latin subset only), `font-display: swap`, main weight preloaded | `BaseLayout.astro`, `BaseHead.astro` |
| LCP avatar: 3 KB WebP, `fetchpriority="high"`, fixed width/height, initials fallback | `src/components/Profile.astro` |
| Other images lazy-loaded and async-decoded by default | `src/components/CustomImage.astro` |
| Unused KaTeX stylesheet removed | commit `68f710d` |
| Content-hashed `/_astro/*` assets cached for 1 year, `immutable` | `public/_headers` |
| CSS-only motion (staggered load-in, scroll-driven reveals with `animation-timeline: view()`) | `global.css` |
| Zero layout shift (CLS 0) | — |
| Static output served from Cloudflare's edge (Workers static assets) | `wrangler.jsonc` |

## Accessibility

| What | Where |
|---|---|
| Animations turned off for `prefers-reduced-motion` | `global.css` |
| Decorative icons `aria-hidden`; meaningful icons labeled | components |
| Mobile menu: `aria-expanded`, `inert` when closed, Escape to close | `src/components/Nav.astro` |
| `lang="en"`, `theme-color` for light and dark | `BaseLayout.astro`, `BaseHead.astro` |

## Security headers (also count toward Lighthouse Best Practices)

`public/_headers`: HSTS (1 year, includeSubDomains), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy` (camera, mic, geolocation, payment, usb off), CSP (`frame-ancestors 'none'`, `base-uri 'self'`, `object-src 'none'`, `upgrade-insecure-requests`), `Cross-Origin-Opener-Policy: same-origin`.

## PWA basics

Web app manifest with 192/512 and maskable icons; favicon pack (ico, 16, 32, apple-touch). Files: `public/site.webmanifest`, `public/`.

## Still open

- **Cloudflare Web Analytics beacon:** Cloudflare adds it to the page, so it's not in this repo. It sits on the critical path and Lighthouse flags it as legacy JS. If you don't use the analytics, turn it off in the Cloudflare dashboard.
- **Measure in Incognito:** the earlier score of 88 included ad-blocker extension scripts.
- **Leftover KaTeX / remark-math plugins and `.katex` CSS rules:** unused since the notes were removed; small, but could be deleted.

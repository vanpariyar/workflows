---
name: blog-seo-readability
description: >-
  Audits and optimizes blog architecture, WordPress setup, on-page HTML structure,
  internal/outbound linking, typography, and page speed. Use when configuring a blog
  platform, reviewing theme templates, or optimizing posts for search and readability.
---

# Blog SEO and Readability

Apply this technical and on-page checklist when setting up a blog or auditing post templates and content structure.

## Platform & Site Architecture

- **Own the platform:** Prefer self-hosted WordPress over locked-in hosted services (e.g., Blogger, Tumblr) for full crawl control, ownership, and longevity.
- **Keep crawl depth shallow:** Provide an HTML sitemap so every article stays within 2–3 clicks of the homepage, and add breadcrumb navigation.
- **Maintain link hygiene:** Routinely check for 404 errors and outdated links; fix broken URLs or redirect them to relevant pages.

## On-Page Content Structure

1. **Headings & anchors:** Organize long articles under clear subheadings with anchored IDs (Wikipedia-style) for direct section linking.
2. **Manual excerpts:** Write a custom excerpt/meta description for every post rather than auto-generating from leading text, since it powers search snippets and social feeds.
3. **Internal linking:** Link to relevant older archive posts so both readers and crawlers discover deep content.
4. **Authoritative outbound links:** Cite primary sources and link to credible alternative perspectives to add depth and build search trust.

## Layout, Typography & Speed

- **Source order:** Place the main `<article>` content above sidebars, navigation, and footers in the HTML source.
- **Typography & mobile:** Use legible web typography (e.g., clean sans-serif fonts on desktop and mobile) and verify responsive rendering.
- **Performance:** Load ads asynchronously, strip unnecessary third-party JavaScript widgets, and keep pages fast.

## Audit Verification

- [ ] Custom excerpt written (not auto-truncated).
- [ ] Subheadings have anchor IDs and logical hierarchy (`h2` -> `h3`).
- [ ] Internal links to archives and credible external citations included.
- [ ] Main content appears before sidebar/footer in HTML; mobile layout and page speed checked; zero broken links.

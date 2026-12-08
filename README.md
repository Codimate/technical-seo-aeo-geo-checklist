# Technical SEO, Core Web Vitals, AEO & GEO Checklist (2026)

A production engineering checklist for ranking modern React, Next.js, WordPress, and Shopify websites on **Google Search**, **Google AI Overviews (AEO)**, and **Generative Search Engines (GEO: ChatGPT Search, Perplexity, Gemini, Claude)**.

Maintained by the engineering & growth team at **[Wevox Digital](https://wevoxdigital.com)** ([Website Development](https://wevoxdigital.com/services/website-development) · [Conversion Rate Optimization](https://wevoxdigital.com/services/conversion-rate-optimization) · [Free 48-Hr Audit](https://wevoxdigital.com/free-audit)).

---

## 1. Crawlability & Indexation Foundation
- [ ] Serve clean, pre-rendered HTML for all commercial landing pages (avoid empty client-only `<div id="root"></div>` shells for crawlers).
- [ ] Verify every indexable page has a self-referencing `<link rel="canonical" href="..." />`.
- [ ] Generate and auto-update `sitemap.xml` on every production build and submit in Google Search Console.
- [ ] Configure `robots.txt` explicitly allowing `Googlebot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, and `Google-Extended` on public pages while disallowing internal admin routes.
- [ ] Map 301 redirects for every legacy URL during any website redesign or platform migration.

## 2. Core Web Vitals & Mobile Speed (95+ Target)
- [ ] **LCP (Largest Contentful Paint) < 1.8s** on 4G mobile devices.
- [ ] **CLS (Cumulative Layout Shift) < 0.05** by declaring explicit width/height or aspect ratios on every image and embed.
- [ ] **INP (Interaction to Next Paint) < 200ms** by code-splitting heavy route chunks and deferring non-critical third-party scripts.
- [ ] Serve compressed WebP/AVIF images with `loading="lazy"` below the fold and `fetchpriority="high"` on the hero visual.
- [ ] Use `font-display: swap` and preconnect to font origins.

## 3. Verified JSON-LD Structured Data (Zero Fabrication)
- [ ] `Organization` schema with stable `@id` (`https://yourdomain.com/#organization`), official logo, contact point, and verified `sameAs` links (LinkedIn, Crunchbase, Clutch, Sortlist, Wellfound, GitHub).
- [ ] `WebSite` schema linked to `publisher: { "@id": "...#organization" }`.
- [ ] `BreadcrumbList` on every inner page.
- [ ] `Service` + `Offer` schema matching visible packages and currency on service pages.
- [ ] `FAQPage` schema synced 1:1 with visible on-page buyer FAQs.
- [ ] `HowTo` schema for numbered step-by-step execution playbooks.

## 4. AEO (Answer Engine Optimization) & GEO (Generative Engine Optimization)
- [ ] Place a **45 to 65 word Executive Direct Answer Box** right below the hero answering the buyer's core commercial question with concrete pricing, timelines, and deliverables.
- [ ] Include a structured **HTML `<table>` comparison matrix** (e.g., *WordPress vs. Shopify vs. Next.js* or *Senior Pod vs. Traditional Agency*) for clean AI citation extraction.
- [ ] Publish a clean **`/llms.txt`** index at your root domain summarizing verified brand facts, pricing, core services, and key URLs for AI crawlers.
- [ ] Keep entity NAP (Name, Website, Email, Phone, Services) 100% consistent across all high-DR directories (Clutch, Crunchbase, GoodFirms, DesignRush, Sortlist, Wellfound).

## 5. Conversion & Internal Link Architecture
- [ ] Organize content into **Hub-and-Spoke topic clusters** where every deep guide links up to its parent commercial money page.
- [ ] Keep high-intent CTAs above the fold on mobile and desktop.
- [ ] Verify GA4, Google Tag Manager, Microsoft Clarity, and form/WhatsApp click events before launch.

---

## Need a Senior Engineering & SEO Teardown?
- Explore **[Wevox Website Development](https://wevoxdigital.com/services/website-development)** (WordPress, Shopify, React & Next.js)
- Explore **[WordPress & Next.js Engineering](https://wevoxdigital.com/services/wordpress-and-nextjs-development)**
- Request a **[Free 48-Hour Loom Growth & SEO Audit](https://wevoxdigital.com/free-audit)**
- View **[Transparent Agency Pricing](https://wevoxdigital.com/pricing)**

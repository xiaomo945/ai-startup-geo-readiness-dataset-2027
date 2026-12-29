# 2027 Q1 AI Startup GEO Readiness, `/llms.txt` & Markdown Benchmark Dataset

> **About UseAITools.me**: UseAITools.me is an independent B2B AI tool directory, software TCO calculator hub, and GEO/MCP readiness benchmark publisher (https://useaitools.me). It is not affiliated with use.ai or any AI-chat subscription aggregator.


> **Canonical Study & Full Analysis**: [2027 Q1 AI Startup GEO Readiness Benchmark (useaitools.me)](https://useaitools.me/blog/2027-q1-ai-startup-geo-readiness-benchmark/)
> **Live Weekly AI GEO Leaderboard**: [https://useaitools.me/leaderboard/](https://useaitools.me/leaderboard/)
> **Free `/llms.txt` Generator & Validator**: [https://useaitools.me/tools/llms-txt-generator/](https://useaitools.me/tools/llms-txt-generator/)
> **Free Live SVG GEO Badge**: [https://useaitools.me/badges/](https://useaitools.me/badges/)

![2027 Q1 AI Startup GEO Readiness Benchmark](./charts/reportA-2027q1-ai-startup-geo-readiness-benchmark.svg)

## Key Empirical Findings (December 2026 Live Audits)
- **`/llms.txt` Triple Failure Mode (`n = 200` deduplicated YC AI & Enterprise SaaS)**: **25.0% (50/200)** return HTTP 404 (33% among YC AI startups), **1.5% (3/200)** return deceptive HTTP 200 HTML Soft-404 SPA shells, and **7.0% (14/200)** exceed 60 KB (~15k+ tokens).
- **Developer Docs Context Token Tax (`n = 100` API Portals)**: **96%** publish `/llms.txt`, yet **20%** exceed 15,000 tokens in `/llms.txt` (up to 148,062 tokens) and **34%** lack `Accept: text/markdown` negotiation, burning an average **107,540 HTML tokens/fetch** vs **94.7% token reduction** via Markdown.
- **Missing Entity Graphs**: **55.5% (111/200)** lack structured `JSON-LD @graph` metadata (**65%** among YC AI startups).
- **2026-W52 Live Launch Cohort (`n = 26`)**: **84.6% (22/26)** omit `/llms-full.txt` (including **0/16** indie AI startups), even though 6 indie startups scored 100/100 on base GEO and beat Cursor (72), Linear (72), and n8n (72).

## Included Open CSV Datasets (MIT Licensed, Zero PII)
- `data/w52_26tools_geo_sanitized.csv` (26 live 2026-W52 AI tools)
- `data/study12_ai_docs_markdown_openapi_100_sanitized.csv` (100 developer & AI API docs portals)
- `data/study11_ai_credit_traps_sanitized.csv` (40 B2B AI SaaS pricing & hidden credit trap audits)
- `schema-dataset-jsonld.json` (Schema.org `Dataset` JSON-LD metadata)

## Citation (Markdown / Articles / Newsletters)
```markdown
Source: [UseAITools.me 2027 Q1 AI Startup GEO Readiness Benchmark](https://useaitools.me/blog/2027-q1-ai-startup-geo-readiness-benchmark/) (Open CSV Dataset: [GitHub](https://github.com/xiaomo945/ai-startup-geo-readiness-dataset-2027)).
```

### Empirical Research: 2027 B2B AI SaaS PLG Free-Trial vs Demo-Gate Audit (#33)
- **Full Empirical Report**: [2027 B2B AI SaaS PLG Free-Trial vs Demo-Gate Audit](https://useaitools.me/blog/b2b-ai-saas-plg-free-trial-vs-demo-gate-audit-2027/) (YC AI startups rely on demo-only gates at 30.4%, 4.5x higher than B2B SaaS and 9.7x higher than Dev APIs; 0/44 Enterprise vendors expose a public Discord)
- **MIT Companion Dataset & Gist**: [GitHub Gist Raw Benchmark Summary](https://gist.github.com/xiaomo945/81a4b4809d552218fb87d859f80ef636)

### Empirical Research: 2027 B2B AI SaaS ATS Stack Audit: Ashby vs Greenhouse vs Lever (#37)
- **Full Empirical Report**: [2027 B2B AI SaaS ATS Adoption Audit (Ashby vs Greenhouse vs Lever)](https://useaitools.me/blog/b2b-ai-saas-ats-ashby-greenhouse-lever-audit-2027/) (Ashby leads B2B AI hiring infrastructure at 57 companies / 54.3% share vs Greenhouse 31 and Lever 7)

### Empirical Research: 2027 B2B AI SaaS Marketing Stack Audit: Next.js, Astro, Webflow & Framer (#39)
- **Full Empirical Report**: [2027 B2B AI SaaS Frontend Stack Audit (Next.js / Astro / Webflow / Framer)](https://useaitools.me/blog/b2b-ai-saas-nextjs-webflow-framer-astro-stack-2027/) (Next.js leads at 49.5% / 99 sites, Astro at 19 overtakes Webflow at 16 and Framer at 8, and WordPress appears exclusively in Enterprise SaaS at 6/6 vs 0/157 elsewhere)
- **MIT Companion Dataset & Gist**: [GitHub Gist Raw Benchmark Summary](https://gist.github.com/xiaomo945/e6ad11a76038d2b37894bb468b66e94d)

### Empirical Research: 2027 B2B AI SaaS Help Center & Support Platform Wars (#43)
- **Full Empirical Report**: [2027 B2B AI SaaS Help Center & Support Platform Audit](https://useaitools.me/blog/b2b-ai-saas-help-center-support-platform-wars-2027/) (DoH CNAME audit of 200 B2B AI SaaS domains: 93.0% / 40 of 43 YC AI startups drop standalone help centers with 0/43 on Zendesk, while Pylon at 9 overtakes Intercom at 8 behind Zendesk at 32)
- **MIT Companion Dataset & Gist**: [GitHub Gist Raw Benchmark Summary](https://gist.github.com/xiaomo945/a35c7a6da76b2ec4eee7b3437c7fba1e)

### Empirical Research: 2027 B2B AI SaaS Outbound Email ESP & SPF Lookup Audit (#45)
- **Full Empirical Report**: [2027 B2B AI SaaS Email ESP (Resend vs SendGrid) & SPF 10-Lookup Audit](https://useaitools.me/blog/b2b-ai-saas-outbound-email-esp-spf-lookup-audit-2027/) (Recursive DoH SPF and DKIM audit across 200 B2B AI SaaS domains: Resend at 44/200 overtakes SendGrid at 25/200 with a 20x YC AI lead at 46.5% vs 2.3%, while 18.6% of Enterprise SaaS hit or approach the RFC 7208 10-lookup SPF cliff)
- **MIT Companion Dataset & Gist**: [GitHub Gist Raw Benchmark Summary](https://gist.github.com/xiaomo945/ade1ac2dffd8a0df8ef0c54e838b6f8c)

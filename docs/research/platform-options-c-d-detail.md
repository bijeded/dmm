# Platform research: Options C & D — headless CMS + custom front end, and full custom app

Research date: **2026-08-05**. Issue: bijeded/dmm#2.
All pages fetched 2026-08-05. Prices as displayed, taxes excluded unless noted.

This document covers **Options C and D only**. Options A (WordPress) and B (site builders) are covered separately.

---

## OPTION C — Headless CMS + custom front end

### C1. CMS pricing & localization gating

| CMS | Free tier | First paid tier | i18n / locales |
|---|---|---|---|
| **Sanity** | Free $0 — 20 seats, 10,000 docs, 2 datasets, 1M CDN + 250K API req/mo, 100GB bandwidth, 2,000 unique attributes/dataset | Growth **$15 USD/seat/month** — 50 seats, 25,000 docs, 10,000 attributes | **Not gated.** Page states you can create as many locales as you want at no extra charge; only bounded by unique-attribute count. ([sanity.io/pricing](https://www.sanity.io/pricing)) |
| **Storyblok** | Starter $0 — **2 locales, no additional locales purchasable** | Growth **$99 USD/mo** ($90.75/mo billed annually); Growth Plus $349/mo | Internationalization listed on all self-serve tiers, but free tier hard-capped at 2 locales; paid tiers charge **$20 USD/month per additional locale**. ES+EN fits the free 2-locale cap exactly. ([storyblok.com/pricing](https://www.storyblok.com/pricing)) |
| **Contentful** | Free $0 — **2 locales**, 1 Starter Space | Lite **$300 USD/mo** — 3 locales | Locale count is the gating mechanism. ES+EN fits free tier. ([contentful.com/pricing](https://www.contentful.com/pricing/)) |
| **Strapi** | Self-hosted Community — i18n documented as **"Free feature," available but disabled by default** (Strapi 5). Only *AI-powered* translation needs Growth. | Strapi Cloud **Starter $35 USD/mo per project** (100k API req, 50GB storage+bandwidth); Pro $90/mo; Business $450/mo; ~17% off yearly | Field/content-type level, 500+ preset locales, one default. Caveat: "content can only be managed one locale at a time." ([docs.strapi.io/cms/features/internationalization](https://docs.strapi.io/cms/features/internationalization), [strapi.io/pricing-cloud](https://strapi.io/pricing-cloud)) |
| **Payload** | Fully free & open source, self-hosted | **Payload Cloud pricing NOT VERIFIABLE** — `payloadcms.com/pricing` returns 404; `payloadcms.com/cloud-pricing` renders no prices, only "No pricing changes are currently planned for Cloud customers." Note the page attributes stewardship to **Figma** ("Figma is committed to maintaining and investing in Payload's open source core"). | Free, field-level `localized: true`; config `locales` / `defaultLocale` / `fallback` (default true); query via `?locale=es&fallback-locale=none`. ([docs](https://payloadcms.com/docs/configuration/localization)) |
| **Directus** | Core **$0/mo** self-hosted — **3 user seats hard limit**, 25 collections | Team **$499/mo annual / $599/mo monthly**. Cloud hosting $99/mo for Core and Team. **Open Innovation Grant**: fully permissive free self-hosted for orgs under $5M revenue & <50 employees — a solo agency qualifies. ([directus.com/pricing](https://directus.com/pricing), note directus.io 301→directus.com) |

Not separately verified: whether Sanity's Free plan permits commercial use, and Strapi Cloud's exact i18n parity.

### C2. i18n in the front end

**Next.js (docs at v16.3.0, page updated 2026-06-10)** — [nextjs.org/docs/app/guides/internationalization](https://nextjs.org/docs/app/guides/internationalization). No built-in i18n routing in App Router; the `i18n` key in `next.config` remains Pages-Router-only. Official pattern is manual: locale detection via `Accept-Language` (`@formatjs/intl-localematcher` + `negotiator`), redirect in **`proxy.js`** — note Next 16 renamed middleware to **Proxy** — and nest everything under `app/[lang]/`. Dictionaries are plain JSON loaded server-side (zero client bundle cost). New in 16: `next/root-params` exposes `lang()` to any Server Component without prop-drilling. `generateStaticParams` on the `[lang]` layout gives fully static per-locale builds. Docs recommend third-party libs (`next-intl`, `next-international`, `paraglide-next`, `lingui`) for anything beyond this.

**Astro** — [docs.astro.build/en/guides/internationalization](https://docs.astro.build/en/guides/internationalization/). Built-in i18n routing since **Astro 3.5.0**: `defaultLocale`, `locales`, `prefixDefaultLocale`, `fallback` + `fallbackType` (v4.15+), `routing: "manual"` (v4.6+), `domains` (v4.9+). Runtime helpers `Astro.currentLocale`, `Astro.preferredLocale`, `Astro.preferredLocaleList`. For ES-primary, `prefixDefaultLocale: false` yields `/` for Spanish and `/en/…` for English out of the box.

**hreflang/sitemap:**
- Next.js `app/sitemap.ts` supports `alternates.languages` → emits `<xhtml:link rel="alternate" hreflang="…">`. Added in **v14.2.0**; `generateSitemaps` for splitting; image/video sitemap support. ([sitemap API ref](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap))
- Astro: first-party **`@astrojs/sitemap`** has an `i18n` option (`defaultLocale` + `locales` map) producing the same `xhtml:link` alternates, per Google's localized-sitemap guidance. ([docs](https://docs.astro.build/en/guides/integrations-guide/sitemap/)) The i18n *routing* guide itself does not cover hreflang — that lives in the sitemap integration.

### C3. Blog & SEO

Both frameworks cover SSG/SSR. Next.js App Router: static by default with `generateStaticParams`, plus `sitemap.(ts|xml)`, `robots`, and file-convention Metadata API; sitemap route is cached unless it uses a request-time API. Astro: static-first with an official sitemap integration. Either satisfies blog + SEO; the differentiator is JS payload (Astro ships none by default) vs. Next's ISR/on-demand revalidation for CMS-driven updates.

### C4. Quote generator + datastore

Persisted quotes need a real datastore; a headless CMS is a poor fit for high-write app data (Sanity meters API requests and caps documents at 10k free/25k Growth; Storyblok/Contentful are read-optimized).

- **Neon**: Free $0/mo — 0.5 GB storage/project, 100 CU-hours/project, 5 GB egress, 100 projects, 10 branches/project. **Scale-to-zero after 5 min inactivity**; compute also suspends when monthly limits are hit. Launch/Scale are pay-as-you-go, metered hourly, **no monthly minimum**; extra branches $1.50/branch-month. ([neon.com/pricing](https://neon.com/pricing)) Cold starts are the practical concern for a quote-submit endpoint.
- **Supabase**: Free $0 — 500 MB DB/project, max 2 active projects, and **free projects are paused after 1 week of inactivity** (a real risk for a low-traffic quote form). Pro **$25 USD/mo** per org, 8 GB DB then $0.125/GB, includes $10/mo compute credits (covers one Micro instance); spend caps on by default. Team $599/mo. ([supabase.com/pricing](https://supabase.com/pricing))

For Option C the pragmatic shape is: CMS holds marketing/blog content; Postgres (Neon or Supabase) holds `quotes` rows keyed by a UUID, with the emailed HTML quote linking to `/quote/<uuid>` for retrieval.

### C5. Hosting fit — Ionos / Hostinger / edge platforms

- **IONOS Deploy Now** explicitly supports "static websites based on static site generators or SPAs, and PHP applications." Auto-detected frameworks include **Astro, NextJS, Nuxt, React, Svelte, Vue, Laravel, Symfony**. But: "**Static projects in Deploy Now only support server-side HTML and CSS**" — no Node runtime, hence **no Next.js SSR/API routes**. DB: MariaDB only. No SFTP/WebspaceExplorer. ([ionos.com/help](https://www.ionos.com/help/hosting/deploy-now/deploy-now-supported-technologies-and-scope-of-customer-service/)) Verdict: fine for a **static Astro** build; not viable for Next.js server features or Payload. Running Node on IONOS otherwise means a VPS with an Apache `proxy`/`proxy_http` reverse proxy, done by hand. **NOT VERIFIED**: IONOS VPS current price list.
- **Hostinger**: Node.js is supported on **Business web hosting plans and any Cloud plan** — deploy from a GitHub repo or file upload, pick the Node version from the dashboard. **VPS** with the CloudPanel template gives root and full control. **Agency plans host Node projects as static front-ends only — no persistent server-side process.** ([support article](https://www.hostinger.com/support/node-js-hosting-options-at-hostinger/)) Advertised entry points: managed Node.js from **$3.79**, VPS from **$8.79**. VPS list (USD, ex-VAT, promo pricing, renews at regular price on 2-year terms): **KVM 1 $6.49/mo promo → $11.99 regular** (1 vCPU, 4GB RAM, 50GB NVMe, 4TB), KVM 2 $8.79→$14.99, KVM 4 $12.99→$28.99, KVM 8 $25.99→$49.99. ([hostinger.com/vps-hosting](https://www.hostinger.com/vps-hosting)) So an existing **Hostinger Business/Cloud plan can host Next.js**; an IONOS webhosting plan effectively cannot.
- **Vercel**: Hobby $0 — "**personal, non-commercial use only**" (disqualifying for an agency site), 1M function invocations/mo, CDN, WAF, unlimited deploys. **Pro $20 USD/user/month** incl. $20 usage credit, 10M edge requests, 1TB transfer, 1M API ops. ([vercel.com/pricing](https://vercel.com/pricing))
- **Netlify**: Free $0 (300-credit limit, deploy previews, custom domains+SSL, functions/DB/blobs), **Personal $9 USD/mo** (1,000 credits), Pro $20/mo unlimited members. ([netlify.com/pricing](https://www.netlify.com/pricing/))
- **Cloudflare Workers**: Free $0 — 100,000 req/day, 10 ms CPU per invocation; **requests to static assets are free and unlimited on both plans**. Workers Paid **$5 USD/mo minimum** — 10M req/mo (+$0.30/M), 30M CPU-ms (+$0.02/M), up to 5-min CPU per invocation. ([developers.cloudflare.com/workers/platform/pricing](https://developers.cloudflare.com/workers/platform/pricing/))

### C6. Running cost (Option C, illustrative floors)

Astro static on already-paid IONOS/Hostinger + Sanity Free/Storyblok Starter (2 locales) + Neon Free + Resend Free ⇒ **~$0/mo incremental**, plus Stripe per-transaction. Adding Vercel Pro ($20) and/or Supabase Pro ($25) and/or Storyblok Growth ($99) is where it escalates. Storyblok's $20/locale and Contentful's $300 Lite are the sharp cliffs if a third locale ever appears.

### C7. Solo maintenance burden

Next.js docs are at **16.3.0**; there are dedicated upgrade guides for v14, v15, and v16 — i.e. roughly annual majors, each with codemods (`next upgrade`). Next 16 also renamed middleware→Proxy and made `generateSitemaps`' `id` a Promise, both breaking. **NOT VERIFIED**: no official page found stating an LTS/security-support window per major. Astro's i18n API has accreted options across 3.5/4.6/4.9/4.15, implying similar minor-version churn. Payload requires Next **15.2.9+/15.3.9+/15.4.11+/16.2.6+** and Node **20.9.0+**, so it couples your upgrade cadence to Next's.

---

## OPTION D — Full custom app with embedded/integrated CMS

### D1. Payload CMS 3.x+ embedded in Next.js

[payloadcms.com/docs/getting-started/installation](https://payloadcms.com/docs/getting-started/installation): fully ESM; **Node 20.9.0+**; Next **15.2.9+ / 15.3.9+ / 15.4.11+ / 16.2.6+**; pnpm preferred. Scaffold with `create-payload-app`, or manual install into an existing Next app in five steps (install packages → copy Payload files into `/app` → add `withPayload` to next.config → create the config file → run dev). Architecture: Payload lives in the Next `/app` directory under a **`(payload)` route group**, your front end in a sibling group like `(frontend)` — **one deployable, one repo**. DB adapters: **MongoDB, Postgres, SQLite**. Localization as in C1 (field-level, free). Self-hosted is free and open source; the docs note it "can be deployed anywhere you can run a Next.js application." Payload Cloud pricing unverifiable (see C1).

### D2. Directus self-hosted

Self-hosting free on Core; **3 seats hard limit, 25 collections** — tight if quotes/blog/pages/services each need collections, though 25 is likely enough here. The **Open Innovation Grant** (under $5M revenue, <50 employees) grants "fully permissive access at no cost for self-hosted deployments," which a solo agency meets — worth confirming the application process, which the pricing page doesn't detail. Directus wraps an existing SQL database. ([directus.com/pricing](https://directus.com/pricing)) **NOT VERIFIED**: Directus's specific i18n/translations field implementation.

### D3. KeystoneJS

[keystonejs.com/docs](https://keystonejs.com/docs): current line is **Keystone 6** (Keystone 5 archived), a migration guide for "8.0.0" is present. Supports **Postgres, MySQL and SQLite**. **No built-in localization/i18n is documented** — you'd model locale fields yourself. Maintained by Thinkmill; no maintenance-mode notice on the docs homepage, but **no explicit statement of active release cadence** — flag before committing.

### D4. Astro + Keystatic / Decap (git-based)

- **Keystatic** ([keystatic.com/docs/introduction](https://keystatic.com/docs/introduction)): CMS that runs inside Next.js *or* Astro (also Remix); storage modes **local filesystem, GitHub, or both**, plus Keystatic Cloud. Open source. **Localization support NOT VERIFIED** — the introduction page doesn't address it, and no Keystatic Cloud pricing is published there.
- **Decap CMS** ([decapcms.org/docs/i18n](https://decapcms.org/docs/i18n/)): MIT-licensed, git-based. i18n configured at three levels (top: structure + locales; collection: enable; field: `i18n: true` / `duplicate` / omit). Three file structures: `multiple_folders`, `multiple_files`, `single_file`. Which backends support i18n isn't stated on that page — **NOT VERIFIED**.
- Critical gap for this brief: git-based CMSes give **no database**, so persisted quotes need a separate datastore (see C4) and a server runtime for the quote endpoint. Pure-static + git CMS does not satisfy the quote-persistence requirement alone.

### D5. PHP route — Laravel + Filament

[filamentphp.com/docs/4.x/introduction/installation](https://filamentphp.com/docs/4.x/introduction/installation): **Filament 4.x** requires **PHP 8.2+, Laravel v11.28+, Tailwind CSS v4.1+**. Install: `composer require filament/filament:"^4.0"` then `php artisan filament:install --panels`; creates `AdminPanelProvider.php`, panel at `/admin`, users via `php artisan make:filament-user`. **License/cost not stated on the installation page — NOT VERIFIED** (widely MIT, but not confirmed from a primary page). **Content translation NOT VERIFIED** — assume a third-party plugin (e.g. spatie/laravel-translatable) is needed rather than a built-in. Django admin i18n also **NOT VERIFIED**.

The hosting argument for PHP is real: **IONOS Deploy Now explicitly supports PHP applications and auto-detects Laravel and Symfony**, and provides MariaDB — so a Laravel+Filament app fits the already-paid IONOS hosting where a Node app does not. This is the single strongest cost argument in Option D.

### D6. Quote persistence

Native in all D variants (except the git-based route): you own the DB. Payload → Mongo/Postgres/SQLite; Keystone → Postgres/MySQL/SQLite; Directus → your SQL DB; Laravel → MySQL/MariaDB/Postgres/SQLite. A `quotes` collection/table with the configurator inputs, computed price, locale, Stripe payment-link ID and status is a first-class model with an admin UI for free — no second vendor, no second bill.

### D7. Blog & SEO

Payload-in-Next inherits everything in C2/C3 (same `sitemap.ts` with `alternates.languages`, same `[lang]` routing, same static/ISR options) while the content lives in your own DB. Laravel/Filament gives server-rendered HTML; sitemap/hreflang must be hand-rolled or via a package — **NOT VERIFIED** which official mechanism exists.

### D8. Running cost & solo maintenance burden

Cost floor is the lowest of all options: one VPS or one already-paid plan, one DB, no CMS SaaS bill. Hostinger **KVM 1 at $6.49/mo promo / $11.99/mo regular** (USD, ex-VAT, 2-year term) hosts a Payload+Postgres or Laravel+MariaDB stack. IONOS existing hosting covers Laravel at $0 incremental.

The trade is that you own OS patching, TLS renewal, DB backups (Hostinger advertises free weekly VPS backups — weekly granularity may be insufficient for quote data), process supervision, and restores. Payload additionally pins you to Next.js's ~annual major cadence *and* Payload's own; Laravel/Filament requires PHP 8.2+ and Laravel 11.28+ with its own upgrade path. Directus Core's 3-seat cap and Keystone's undocumented i18n are the sharper structural risks.

---

## Cross-cutting

### Stripe — unique payment link per quote

**Yes, fully programmatic.** `POST /v1/payment_links` with `line_items[0][price]` + `quantity`, or with **`line_items[0][price_data]`** (`product_data[name]`, `product_data[description]`, `currency`, `unit_amount`) to **create the product and price inline at link-creation time** — exactly the ad-hoc-amount case a quote generator needs, no pre-existing Price object required. Up to **20 line items** for flat-rate prices. Also available: `payment_method_types[]`, `subscription_data`, and `payment_link.created`/`payment_link.updated` events. A payment link "can be shared and used multiple times" — so to make a quote single-use you must handle that yourself (deactivate via `POST /v1/payment_links/:id` on `checkout.session.completed`). Opening a link opens a **Checkout Session**, so track fulfilment with `checkout.session.completed`. Adaptive Pricing is always enabled on Payment Links. Sources: [docs.stripe.com/api/payment-link](https://docs.stripe.com/api/payment-link), [docs.stripe.com/payment-links/api](https://docs.stripe.com/payment-links/api).

### Stripe fees, Spain (EUR) — [stripe.com/es/pricing](https://stripe.com/es/pricing)

- EEA standard cards: **1,5 % + 0,25 €**
- EEA premium cards: **2,8 % + 0,25 €**
- UK cards: **2,5 % + 0,25 €**
- International cards: **3,15 % + 0,25 €**
- Currency conversion: **+2 %**; SEPA Direct Debit **0,35 €**; chargeback **20,00 €**; 3D Secure included with standard Payments.
- No setup fee, no monthly fee. Payment Links and Checkout are included in standard Payments pricing.

### Transactional HTML email

| Provider | Free tier | First paid tier | Notes |
|---|---|---|---|
| **Resend** | $0 — **3,000 emails/mo, 100/day cap**, 1 domain, 30-day retention, 10,000 automation runs | Pro **$20 USD/mo** (50,000/mo) up to $35 (100,000/mo), 10 domains, 100 AI credits; overage $0.90/1,000. Scale $90–$1,150 | 30-day data retention on Free/Pro/Scale. ([resend.com/pricing](https://resend.com/pricing)) |
| **Postmark** | $0 — **100 emails/mo**, never expires, no credit card | **Basic $15 USD/mo** (10,000/mo, $1.80 per extra 1,000); Pro $16.50; Platform $18 | Monthly billing only; no rollover. Dedicated IP +$50/mo (300K+ vol), custom retention from $5/mo, DMARC monitoring from $14/mo/domain. ([postmarkapp.com/pricing](https://postmarkapp.com/pricing)) |
| **Amazon SES** | **No 62,000/mo free tier on the current page** — instead new AWS accounts get up to **$200 in Free Tier credits**, 6-month credit period, 12-month expiry | **$0.16–$0.23 per 1,000 emails** (0–10M/mo), tiering down above 100M | +**$0.12/GB** for attachment data; EC2 egress extra. Cheapest at volume, most setup work. ([aws.amazon.com/ses/pricing](https://aws.amazon.com/ses/pricing/)) |
| **SendGrid** | **NOT VERIFIED** | **NOT VERIFIED** | sendgrid.com/pricing and /en-us/pricing both 301 to twilio.com/en-us/sendgrid, which displays no pricing tiers — only a free-trial CTA and a notice that SendGrid has merged into Twilio.com. Could not retrieve current plans from a primary source. |

For a quote-generator's volume, Resend Free (3,000/mo, 100/day) or Postmark Basic ($15) both clear the bar; Postmark's 100/mo free tier does not realistically.

---

## Explicitly NOT verified (do not treat as known)

1. SendGrid plan names, prices, free-tier volume — no reachable primary pricing page.
2. Payload Cloud plan names and prices — `/pricing` 404s, `/cloud-pricing` shows no numbers.
3. IONOS VPS pricing, and whether any IONOS webhosting tier offers a Node runtime (only Deploy Now's exclusion was confirmed).
4. Filament's license and its content-translation story; Django admin i18n entirely.
5. Keystatic's localization support and Keystatic Cloud pricing.
6. Which Decap backends support i18n.
7. Directus's i18n/translations field implementation.
8. Any official Next.js LTS / security-support window per major version.
9. Whether Sanity's Free plan permits commercial use.
10. Contentful Lite's space/entry allowances beyond the 3-locale figure.
